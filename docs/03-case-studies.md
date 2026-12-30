# 03 — Engineering Case Studies

Selected debugging and architecture postmortems from **Mrs Butter Wants to Fly**, written as **Problem → Root Cause → Solution → Trade-off**.

---

## 1. Cloudflare GZIP Double-Decompression Failure on HTML5 Exports

- **Problem:** Online leaderboard requests succeeded in desktop Godot builds, but HTML5 exports on itch.io failed consistently with `RESULT_REQUEST_FAILED` (code `8`) inside `stream_peer_gzip.cpp:117`.
- **Root Cause:** In web exports, Supabase sits behind Cloudflare's gzipped HTTP responses. Setting a custom `Accept-Encoding: identity` header is forbidden by browser fetch restrictions, causing both the browser transport layer and Godot's C++ `StreamPeerGZIP` peer to attempt decompression on the same payload.
- **Solution:** Set `http.accept_gzip = false` directly on the `HTTPRequest` node in `leaderboard_manager.gd`, preventing Godot from requesting or double-decoding compressed payloads in the web build.
- **Trade-off:** Responses transfer uncompressed over HTTPS. For compact leaderboard JSON payloads this adds negligible bandwidth overhead while completely eliminating cross-browser web crashes.

---

## 2. Coyote Time & Jump Buffering for a Slingshot Platformer

- **Problem:** Adding standard platformer grace windows (coyote time and jump buffering) to a click-drag slingshot game risked coupling FSM states together, double-applying launch velocity on fall momentum, breaking slice-cost rules (ground vs. sticky wall), and silently dropping launch feedback on buffered jumps.
- **Root Cause:**
  1. Direct state-to-state checks create brittle FSM coupling and risk self-transition flicker when jumping from inside `AirborneState`.
  2. Early-return buffered launches inside `AirborneState.physics_update()` never entered `AimingState` and never fired `fsm.transitioned`. That left `"Jump"` SFX, `ButterTrail`, and butter stains completely untriggered—and during debugging, an accidental duplicate `if player.is_on_floor():` block silently shadowed the second copy that passed `floor_normal`, causing audio to fire without a stain.
- **Solution:**
  - Placed `CoyoteTimer` and `JumpBufferTimer` directly under `Player` as one-shot `Timer` nodes and exposed clean helper methods (`start_coyote`, `can_coyote_jump`, `buffer_launch`, `consume_buffered_launch`, `clear_all_timers`) so states only talk to `owner as Player`.
  - Tracked `coyote_from_floor` so floor coyote jumps still slice butter while wall coyote jumps follow wall rules, and cancelling a coyote aim returns to `AirborneState` with `initial_velocity` instead of stalling midair.
  - Supported **two** buffer intents: pressing and holding `aim_click` into landing (auto-enters `AimingState`), and releasing a pre-aimed flick just before landing (fires immediately via `Player.launch()`).
  - Centralized `velocity = Vector2.ZERO` reset, `"Jump"` SFX, `ButterTrail` activation, speedrun timer start, and `launched(launch_vector, surface_normal)` inside `Player.launch()`. `ButterJuice` listens to `player.launched` directly, ensuring normal, coyote, and buffered jumps share one feedback path (and skipping stain spawning when `surface_normal == Vector2.ZERO` on midair coyote launches).
  - Removed the shadowed duplicate `is_on_floor()` block and added a `Vector2.UP` normal fallback on floor buffered launches.
- **Trade-off:** Aiming and airborne states hold small transient drag flags (`started_from_coyote`, `is_air_dragging`), and cancelling a normal sticky-wall aim still re-enters `WallStuckState.enter()` (kept intentionally—see [05 — Tech Debt](./05-tech-debt-roadmap.md)). In exchange, zero sibling-state references exist anywhere in the player FSM.

![Coyote time and buffered jump chaining with instant butter stain and trail feedback](./assets/coyote-buffer-chain.gif)
*Chained buffered launch triggering `"Jump"` SFX, `ButterTrail`, and surface butter stain on the exact contact frame via `Player.launched`.*

---

## 3. Hitch-Free Scene Transitions on Web via Threaded `ResourceLoader`

- **Problem:** Calling `get_tree().change_scene_to_file()` after the iris-out wipe froze the web build mid-transition while scene files, textures, and nodes loaded synchronously—causing visible hitches before the iris reopened.
- **Root Cause:** Synchronous scene loading stalls the main thread inside the same frame loop running UI tweens and shader uniforms, especially noticeable in WASM/HTML5 exports.
- **Solution:** Rewrote `TransitionManager.change_level()` (and routed `reload_level()` through it) to keep the screen masked at `circle_size = 0.0` while `_load_scene_async()` calls `ResourceLoader.load_threaded_request()` and polls `load_threaded_get_status()` every `process_frame`. Once `THREAD_LOAD_LOADED` returns, it swaps scenes with `change_scene_to_packed()` (falling back to `change_scene_to_file()` on failure), awaits one `process_frame` so `_ready()` runs, computes the new spawn focus automatically, and only then animates `play_iris_in()`.
- **Trade-off:** Adds a few frames of invisible loading behind the black iris and requires a fallback path if a scene path isn't registered or threaded loading fails, but eliminates mid-animation freezes and guarantees accurate spawn-point iris centering.

![Threaded ResourceLoader scene transition masked behind focus-aware iris shader](./assets/iris-transition.gif)
*Web build transition: `ResourceLoader.load_threaded_request()` finishes behind the closed iris before reopening centered on the new spawn point.*

---

## 4. Deterministic Tie-Breaking & Duplicate Usernames on the Leaderboard

- **Problem:** Repeated submissions from the same player cluttered rankings, identical completion times sorted unpredictably, and two players choosing the same handle collided—hiding the slower local player's run completely.
- **Root Cause:** Querying raw inserts without deduplication or secondary sort keys produces noisy, non-deterministic results; enforcing `UNIQUE(player_name)` would block casual arcade-style handle entry without account creation.
- **Solution:**
  - Defined a PostgreSQL view (`public.best_scores`) using `DISTINCT ON (LOWER(player_name))` ordered by `total_time ASC, created_at ASC`, giving one canonical row per case-insensitive handle and breaking ties in favor of the earliest submission.
  - On the client (`leaderboard_menu.gd`), matched and highlighted the local runner with gold styling and a `(YOU)` suffix, mirrored it to `$YourScore`, and injected the local run into its chronological rank position whenever a faster server entry shared the same name.
- **Trade-off:** Avoids authentication friction for an itch.io speedrun game, at the cost of allowing handle impersonation or unverified submissions—acceptable for a lightweight jam/indie leaderboard, and documented under scaling/anti-cheat upgrades.

---

## 5. UI Click-Through & Phantom Butter Stain After Intro Cutscene

- **Problem:** Two subtle live-ops regressions affected UX on the first frame and around HUD controls:
  1. Clicking **Pause** or **Restart** aimed/launched Mrs Butter and immediately started the speedrun timer.
  2. Completing the `ButtercupStart` intro cutscene on a first-time level visit spawned a butter stain beneath Mrs Butter before the player touched any input.
- **Root Cause:**
  1. `IdleState`, `WallStuckState`, and `AirborneState` polled global `Input.is_action_just_pressed("aim_click")` (ignoring UI button consumption), while `LevelManager._input()` ran ahead of UI controls and started the timer on button release.
  2. In Godot 4, `CharacterBody2D.is_on_floor()` stays `false` until `move_and_slide()` runs. Because `IdleState.physics_update()` checked `if not player.is_on_floor():` *before* calling `move_and_slide()`, re-enabling the player after the intro caused a 1-frame `IdleState -> AirborneState -> IdleState` hop. Inside `ButterJuice.trigger_impact_squash()`, `throw_butter_stain()` ran *above* the `if impact_speed < 50.0:` check, so even a zero-speed settle spawned a stain.
- **Solution:**
  - Added `Player.is_pointer_over_ui()` (`gui_get_hovered_control() is BaseButton`) and guarded `aim_click` presses in `IdleState`, `WallStuckState`, and `AirborneState`—while moving `TimeManager.start_level_timer(false)` out of `LevelManager._input()` and into `Player.launch()`.
  - Reordered `IdleState.physics_update()` to call `move_and_slide()` before testing `is_on_floor()`.
  - Moved `throw_butter_stain()` below the `impact_speed < 50.0` guard in `ButterJuice` and added a one-shot `awaiting_spawn_settle` flag (cleared on either initial `AirborneState -> IdleState` settle or first `player.launch()`).
- **Trade-off:** `gui_get_hovered_control()` is mouse-centric (touch/mobile upgrades noted in Tech Debt), and `awaiting_spawn_settle` suppresses FX on the very first landing if a player somehow slides off the starting ledge before jumping.
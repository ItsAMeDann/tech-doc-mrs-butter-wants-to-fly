# 05 — Tech Debt, Known Quirks & Roadmap

An honest inventory of current limitations, intentional compromises, and recommended upgrades for anyone extending **Mrs Butter Wants to Fly**.

---

## 1. Known Gameplay & Transition Quirks

| Issue | Location | Status & Mitigation |
| :--- | :--- | :--- |
| **Sticky-wall aim cancel slices again** | `aiming_state.gd` → `wall_stuck_state.gd` | Cancelling an aim against a sticky wall transitions back to `WallStuckState.enter()`, which calls `player.slice_butter()` again. Intentionally left as-is since it hasn't disrupted play; if changing later, pass a skip-slice flag or track re-entry before calling `slice_butter()`. |
| **Unprotected re-entrant transitions** | `transition_manager.gd` | `reload_level()` and `change_level()` do not early-return if `is_transitioning` is already `true`. Rapid double-clicks on Restart can queue overlapping transitions/tweens—consider guarding entry with `if is_transitioning: return`. |
| **Initial spawn settle skips one landing FX** | `butter_juice.gd` | `awaiting_spawn_settle` prevents phantom intro stains cleanly, though if a level ever spawns the player right next to a ledge and they slide off without jumping first, that single landing's stain/SFX is skipped. |
| **Commented transient slice spawner** | `player.gd` | `_spawn_transient_slice()` is stubbed/commented out while visual slice feedback is handled via frame updates, trails, and butter stains. Remove dead export `butter_slice_scene` (if unused) or finish the transient slice prefab. |
| **Hardcoded 1s death delay & `inital_` typo** | `player.gd`, `aiming_state.gd` | `die()` uses `get_tree().create_timer(1)` instead of an `@export` duration, and `inital_x_velocity_from_ground` is missing an `i` (cosmetic only). |

---

## 2. Structural Couplings & Ergonomics

- **Mouse-driven UI click guard:** `Player.is_pointer_over_ui()` checks `get_viewport().gui_get_hovered_control() is BaseButton`. This works reliably for desktop/web mouse users (and prevents transparent HUD containers from swallowing clicks), but is less reliable for mobile/touch web builds.
  - *Upgrade path:* Set non-button HUD containers to `mouse_filter = MOUSE_FILTER_IGNORE` and move `aim_click` press handling into `Player._unhandled_input(event)`.
- **Hardcoded node names & constants across scenes:**
  - `LevelManager` forces `camera_2d.zoom = Vector2.ONE * 0.75` in code instead of exposing an `@export`.
  - `ButterSpill` assumes the player has child nodes named `Camera2D` and `ButterTrail`, hardcodes `eye_sprite.frame = 12` on refill, and divides by `17.0` instead of reading `player.max_slices - 1` (currently synced with `max_slices = 18`).
  - `ButterJuice` matches FSM state names as raw strings (`"AimingState"`, `"AirborneState"`, `"IdleState"`, `"WallStuckState"`) and awaits one `process_frame` in `_ready()`.
  - `SaveManager` total-time summation and Level Select unlock logic assume exactly **5 levels** (`level_01`–`level_05`).
- **Undocumented scripts to audit next:** `Game/ButterKiller/butter_killer.gd` and `Game/ButterCup/butter_cup.gd` (`goal_end` finisher) are present in the private repo tree but do not yet have full contract rows in `01-architecture.md`.

---

## 3. Backend, Security & Scaling Notes

> **Clarification on the client-side key:** Storing `SUPABASE_ANON_KEY` in client GDScript is **not** a secret leak—any itch.io HTML5 build exposes its `anon` key in browser network requests regardless of where it is loaded from. Security relies on **PostgreSQL Row Level Security (RLS)** (see [04 — Contributor Guide](./04-contributor-guide.md)), ensuring only `anon` is used and never a `service_role` key.

| Area | Current State | Upgrade Path |
| :--- | :--- | :--- |
| **Backend status** | Original Supabase project is currently **paused/inactive**; live itch.io builds show an empty/error leaderboard state until reactivated. | Reactivate (after auditing RLS & confirming `anon` key) or spin up a fresh project using the SQL in `04-contributor-guide.md`. |
| **Credential ergonomics** | `SUPABASE_URL` and `SUPABASE_ANON_KEY` are hardcoded constants in `leaderboard_manager.gd`. | Load from a local/export config file (gitignored in the private repo) if managing staging vs. production backends. |
| **Leaderboard scaling** | Client queries all rows from `best_scores` (`limit = 0`). Fine for hundreds of players, slow once entries reach several thousand. | Replace full fetch with a Supabase Postgres **RPC function** returning the Top $N$ rows plus the requesting player's exact rank. |
| **Anti-cheat & rate limiting** | Public `INSERT` policy checks only non-empty `player_name` and `total_time > 0`. Client-submitted times and names are trusted. | Add minimum plausible time checks (per level and total), profanity filtering, and Supabase Edge Function / rate-limit gating if turning competitive. |

---

## 4. Suggested Roadmap

1. **Docs & Portfolio Polish (Pass 4):** Record muted GIFs (core loop, buffer chain, `ButterSpill` celup, iris wipe), capture annotated scene-tree PNGs (`Player`, `ButterSpill`, `LevelLimits`), and add a populated leaderboard screenshot alongside the paused-backend notice in `README.md`.
2. **Input & Transition Hardening:** Add `if is_transitioning: return` to `TransitionManager`, and migrate `aim_click` presses to `_unhandled_input()` if expanding to mobile web.
3. **Config-Driven Level Count:** Replace hardcoded `level_01`–`level_05` loops with a single exported level manifest array so shipping `level_06+` takes minutes.
4. **Backend Upgrade (When Reactivating Live Ops):** Verify RLS policies, switch leaderboard reads to a paginated rank RPC, and add server-side run-time sanity bounds.
5. **Complete Scene Contracts:** Audit `butter_killer.gd` and `butter_cup.gd` and add their contracts to `01-architecture.md`.
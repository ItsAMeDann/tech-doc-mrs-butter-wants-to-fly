# 02 — Core Systems Deep Dive

This document explains how each runtime subsystem works internally—state transitions, data flow, tuning constants, and key design decisions. For node-name and signal contracts, see [01 — System Architecture](./01-architecture.md).

---

## 1. Player Controller & Decoupled FSM

**Key files:** `res://Game/Player/player.gd`, `res://Game/Player/States/` (`idle_state.gd`, `aiming_state.gd`, `airborne_state.gd`, `wall_stuck_state.gd`) 
**Plugin:** **FiniteStateMachine** by **iamyoki** (`res://addons/finite_state_machine/`)

### Architectural Rule: `Player` as the Central Hub
Individual states never reference sibling states. `Player` owns:
- **Slice/hitbox health (`max_slices = 18`):** Frame `0` (thickest, `200×100`) through frame `17` (thinnest, `24×27`) mapped via `COLLISION_SIZES`. Calling `slice_butter()` while already at frame `17` triggers death FX, `ImpactRegular`, and `die()` (which clears timers, disables the FSM, clears the trajectory line, hides the sprite, disables collision via `set_deferred`, waits `1.0s`, and emits `died`).
- **State-independent grace timers:** Direct child `Timer` nodes `CoyoteTimer` (one-shot, recommended `0.1s`) and `JumpBufferTimer` (one-shot, recommended `0.15s`), forced to `one_shot = true` in `_ready()`.
- **Unified launch entry point:** `launch(launch_vector, surface_normal = Vector2.ZERO)` starts the speedrun timer (if not running), hard-resets `velocity` before assigning `launch_vector`, plays `"Jump"` SFX once, enables `ButterTrail`, and emits `launched(launch_vector, surface_normal)`.
- **UI click guard:** `is_pointer_over_ui()` returns `get_viewport().gui_get_hovered_control() is BaseButton`, preventing Pause/Restart/Resume clicks from initiating aims or air buffers.

### FSM & Input Flow Diagram

```mermaid
stateDiagram-v2
    [*] --> IdleState

    IdleState --> AimingState: aim_click pressed (not over UI)
    IdleState --> AirborneState: not is_on_floor after move_and_slide / start_coyote(floor)

    WallStuckState --> AimingState: aim_click pressed (not over UI)
    WallStuckState --> AirborneState: not is_on_wall / start_coyote(wall)

    AirborneState --> AimingState: aim_click pressed while coyote active
    AirborneState --> AimingState: buffered aim held on floor or sticky wall
    AirborneState --> IdleState: is_on_floor (no valid buffer)
    AirborneState --> WallStuckState: is_on_wall StickyWall (no valid buffer)
    AirborneState --> AirborneState: buffered launch consumed / early return

    AimingState --> AirborneState: release >= drag_deadzone / player.launch()
    AimingState --> AirborneState: cancel_aim or < deadzone (started_from_coyote)
    AimingState --> IdleState: cancel_aim or < deadzone (was_on_floor)
    AimingState --> WallStuckState: cancel_aim or < deadzone (wall)
```

### State Breakdown

| State | Key Exports / Defaults | Core Behavior |
| :--- | :--- | :--- |
| **`IdleState`** | Fallback deceleration `99999.0` | Decelerates `velocity.x` via `GroundFloor.get_deceleration()`, applies `velocity.y = 50.0` for floor snap, runs `move_and_slide()` **before** testing `is_on_floor()` (prevents phantom spawn bounce), then calls `start_coyote(true)` if airborne. |
| **`AimingState`** | `trajectory_line_steps = 20` (sim step `0.05s`) | Computes slingshot vector `drag_start_pos - mouse_pos` clamped to `max_drag_radius` (`150.0`), previewed with `get_gravity()`. Consumes coyote state on `enter()` so `was_on_floor` stays accurate for ground-only slicing. On release `>= drag_deadzone` (`15.0`), clears all timers, passes surface normal (`Vector2.ZERO` for midair coyote), slices if `was_on_floor`, and calls `player.launch()`. |
| **`AirborneState`** | `non_sticky_pause_duration = 0.1`, `bounce_away_force = 30.0`, `max_fall_speed = 1600.0` | Applies gravity and clamps fall speed. While airborne, pressing `aim_click` either enters `AimingState` (if coyote active) or starts an aim buffer; releasing a drag `>= drag_deadzone` stores a buffered launch vector. On floor or `"StickyWall"` contact, buffered launches reset non-sticky pause flags, apply slice rules, and call `player.launch(vec, normal)` directly without a 1-frame stick flicker. Non-sticky walls pause motion, play `"ImpactNonStickyWall"` + `"Poof"`, trigger impact squash + `ButterEyes.trigger_dizzy()`, then push away along `wall_normal.x * bounce_away_force`. |
| **`WallStuckState`** | `pause_duration_on_sticky_wall = 0.1`, `slide_transition_time = 0.3`, `slide_speed = 200.0` | Plays `"ImpactStickyWall"` and calls `slice_butter()` (unless `infinite_wall_jump`). Pushes gently into the wall (`-wall_normal`) during the initial pause, then lerps vertical slide speed from `0.0` to `slide_speed`. Calls `start_coyote(false)` when sliding off the bottom edge. |

### Movement Tuning Constants (`player.gd`)
- `launch_multiplier = 13.0`
- `max_drag_radius = 120.0`
- `drag_deadzone = 20.0`

---

## 2. Game Feel, Juice & VFX Pipeline

**Key files:** `res://Game/Player/butter_juice.gd`, `res://Singleton/juice_manager.gd`, `res://VFX/Particles/`

### Event-Driven Visual Hooks
`ButterJuice` sits inside the `Player` scene (`owner as Player`) and never modifies gameplay physics:
- **`player.launched(launch_vector, surface_normal)`:** Disarms `awaiting_spawn_settle`, kills any active tween, resets transform, spawns a butter stain via `throw_butter_stain(surface_normal)` when `surface_normal != Vector2.ZERO`, and re-enables `butter_trail.emitting`.
- **`player.fsm.transitioned(from, to)`:** Handles landing impacts (`AirborneState -> IdleState` plays `"ImpactRegular"`, `AirborneState -> WallStuckState` squashes against wall normal), skips the first `AirborneState -> IdleState` settle while `awaiting_spawn_settle` is `true`, cancels active tweens on entering `AimingState`, and toggles `butter_trail.emitting`.
- **`player.died`:** Hides `butter_trail`.

*(In `_ready()`, `butter_trail.process_material` is duplicated so runtime trail tweaks cannot bleed across instances.)*

### Deformation, Shake & Hit-Stop Settings

| Effect | Parameters | Trigger / Behavior |
| :--- | :--- | :--- |
| **Aiming Squash** | `max_aim_squash = 0.25` | Compresses horizontally against wall normal (wall aim) or vertically anchored to floor bottom (ground aim) proportionally to drag ratio. |
| **Flight Stretch** | `max_speed_reference = 1300.0`, `max_flight_stretch = 0.35`, `flight_lerp_speed = 12.0` | Elongates along X, preserves volume (`stretch_y = 1.0 / stretch_x`), and tilts up to `±30°` based on horizontal velocity. |
| **Impact Squash & Stain** | `max_squash_force = 0.40`, `recovery_duration = 0.35` | Below `50.0` px/s: resets instantly with **no** stain. Above `50.0`: spawns surface stain and plays elastic squash/rebound tween. Above `250.0`: triggers camera shake (`1.5–6.0`). Above `850.0`: triggers `JuiceManager.hit_stop(0.04, 0.05)`. |

### Self-Cleaning One-Shot Particle Pattern
Transient VFX prefabs (butter stains, death bursts, impact FX) in `res://VFX/Particles/` follow a self-contained lifecycle:
- Root **`Node2D`** instantiated under the active level's `particle_holder` (world space, unaffected by player movement or death).
- Child particle emitter (`one_shot = true`).
- Child **`AnimationPlayer`** that runs the burst and invokes `queue_free()` on the root `Node2D` via a Call Method Track after timeout.

`JuiceManager` only spawns and positions these prefabs—no active-FX pools or manual lifetime tracking required. The persistent `ButterTrail` on `Player` is the sole exception.

---

## 3. Level Flow & Interactive Set Pieces

**Key files:** `res://Game/Level/level_manager.gd`, `res://Game/ButterSpill/butter_spill.gd`, `res://Game/ButterCup/buttercup_start.gd`, `res://Game/ButterCup/butter_cup.gd`

### `LevelManager` Orchestration
On `_ready()`, `LevelManager`:
1. Calls `AudioManager.play_bgm_gameplay()`, registers `particle_holder` and `camera_2d` with `JuiceManager`, and sets `camera_2d.zoom = Vector2.ONE * 0.75`.
2. Places `player` at `spawn_point.global_position` and connects `player.died`, `goal_area.body_entered`, `goal_area.level_completed`, and `buttercup_start.intro_completed`.
3. Computes `Camera2D` limits automatically in `setup_camera_limits()` by reading `WorldBoundaryShape2D` normals on children of `level_limits` (`RIGHT` → `limit_left`, `LEFT` → `limit_right`, `DOWN` → `limit_top`, `UP` → `limit_bottom`).
4. Runs `_setup_level_start_sequence()`:
   - **First visit** (`not TimeManager.has_completed_intro(level_id)` and `buttercup_start` assigned): disables player (`visible = false`, `PROCESS_MODE_DISABLED`), awaits `TransitionManager.iris_in_completed`, then calls `buttercup_start.play_intro()`. Completion marks the intro done for the session and enables the player.
   - **Restart** (intro already completed in session, or no `buttercup_start`): disables player while visible, awaits `iris_in_completed`, and enables the player immediately for fast speedrun iteration.

Speedrun timing no longer hooks `_input()` in `LevelManager`; instead, `Player.launch()` starts the timer on the first real jump.

### `ButterSpill` Refill Cutscene (`butter_spill.gd`)
Entering a `ButterSpill` `Area2D` triggers an animated restoration launchpad ("celup" dip):
1. Guards against re-entry (`is_refilling`), calls `body.clear_all_timers()`, freezes/hides the player (`fsm.disabled = true`, `velocity = Vector2.ZERO`, `visible = false`), and temporarily reparents `ButterTrail` onto the spill with `emitting = false`.
2. Copies the player's transform and current slice frame onto `DummyButterSprite` (scaling/offsetting `EyeSprite` by `frame_index / 17.0`) and pans the player's `Camera2D` toward `EndPoint` over `0.5s`.
3. Tweens an arc jump into `CelupPoint` (`dip_duration = 0.35`, `min_jump_height = 90.0`), plays `"InterButterBowlDrop"`, waits `0.5s`, resets `dummy_butter_sprite.frame = 0` (`eye_sprite.frame = 12`, scale `Vector2.ONE`, position `Vector2.ZERO`), and plays `"InterButterBowlHeal"`.
4. Tweens an exit arc to `EndPoint` (`launch_duration = 0.55`), then restores player position/rotation, resets `set_slice_index(0)`, re-centers `Camera2D`, reparents `ButterTrail` back (guarded against `null`), re-enables the FSM, and clears `is_refilling`.

![ButterSpill celup refill animation restoring Mrs Butter from depleted slice to frame 0](./assets/butter-spill-celup.gif)
*`ButterSpill` celup sequence: freezes player, reparents `ButterTrail`, animates `DummyButterSprite` into `CelupPoint`, resets slice frame to `0`, and launches to `EndPoint`.*

---

## 4. Transitions & Timekeeping

**Key files:** `res://Singleton/transition_manager.gd`, `res://Singleton/time_manager.gd`

### Asynchronous Iris Wipe (`TransitionManager`)
- **Iris shader animation:** `play_iris_out()` sets `color_rect.mouse_filter = MOUSE_FILTER_STOP` (blocking clicks), maps world focus coordinates to UV space (`Vector2.INF` centers on screen), and tweens `shader_parameter/circle_size` to `0.0` (`TRANS_CUBIC`, `EASE_IN`). `play_iris_in()` expands to `MAX_CIRCLE_SIZE` (`EASE_OUT`) and restores `MOUSE_FILTER_IGNORE`.
- **Threaded scene swap:** `change_level()` closes the iris to black, resets `Engine.time_scale = 1.0`, stops/resets `TimeManager`, and calls `_load_scene_async()`. That helper kicks off `ResourceLoader.load_threaded_request()` and polls `load_threaded_get_status()` each `process_frame` while keeping the screen black. Once loaded, it swaps via `change_scene_to_packed()` (falling back to `change_scene_to_file()` if threaded load fails), waits one `process_frame` so the new scene's `_ready()` executes, resolves the new spawn focus if defaulted, and plays `play_iris_in()`.
- **Level reload:** `reload_level()` extracts `get_tree().current_scene.scene_file_path` and routes through `change_level()`, falling back to `reload_current_scene()` if the path is empty.

### Speedrun Timer & Intro Cache (`TimeManager`)
- Stays at `00:00.00` during loads, iris wipes, intro cutscenes, and UI clicks; starts only on `Player.launch()`.
- Formats times as `MM:SS.ms` and caches `personal_bests` per level ID.
- Tracks session intro flags; returning to the Main Menu resets them via `reset_session_intros()`.

---

## 5. Persistence & Online Leaderboard

**Key files:** `res://Singleton/save_manager.gd`, `res://Singleton/leaderboard_manager.gd`, `res://Game/UI/Menu/leaderboard_menu.gd`

### End-to-End Score Flow

```mermaid
sequenceDiagram
    participant P as Player / Level 5
    participant SM as SaveManager (ConfigFile / IndexedDB)
    participant LM as LeaderboardManager (HTTPRequest)
    participant DB as Supabase PostgREST
    participant UI as LeaderboardMenu

    P->>SM: Save level PB & player_name (user://save_data.dat)
    P->>LM: POST speedrun_leaderboard (accept_gzip = false)
    LM->>DB: Insert {player_name, total_time, level_times}
    DB-->>LM: 201 Created
    UI->>LM: Request leaderboard (GET best_scores)
    LM->>DB: Select ranked, tie-broken rows
    DB-->>LM: JSON array ordered by total_time ASC, created_at ASC
    LM-->>UI: leaderboard_loaded(entries)
    UI->>SM: Read local handle & total_time
    UI->>UI: Highlight (YOU) in gold, inject duplicate-name score, populate $YourScore
```

### Local Persistence (`SaveManager`)
- Uses native Godot `ConfigFile` at `user://save_data.dat` (maps automatically to browser **IndexedDB** on HTML5 / itch.io exports).
- Stores `player_name` (default `"ButterRunner"`), `personal_bests` for `level_01`–`level_05`, and computes total run time as $\sum_{i=1}^{5} \text{PB}_i$.
- Level Select buttons unlock level $N$ only when level $N-1$ exists in `TimeManager.personal_bests`.

### Remote Leaderboard (`LeaderboardManager` & `LeaderboardMenu`)
- Communicates with Supabase PostgREST over HTTPS via `HTTPRequest`, with `http.accept_gzip = false` to prevent web GZIP double-decompression failures.
- Queries the PostgreSQL view `public.best_scores`, which uses `DISTINCT ON (LOWER(player_name))` ordered by `total_time ASC, created_at ASC` so each player name keeps only their fastest run and identical times break deterministically by earliest submission.
- **Client-side highlighting & duplicate names:** `LeaderboardMenu` highlights the local player's row in gold with a `(YOU)` suffix and mirrors it into the `$YourScore` banner. If a faster runner on the server shares the same name, the client injects the local player's score at its chronological rank position so their personal run remains visible.
- **Current status:** The live Supabase instance is currently paused/inactive; SQL setup and RLS policies live in [04 — Contributor Guide](./04-contributor-guide.md).

# 01 — System Architecture & Scene Contracts

This document maps how **Mrs Butter Wants to Fly** is structured at runtime and lists every implicit contract between scripts, scene trees, physics groups, signals, and autoload singletons. Read this before adding levels, states, or interactive props.

> **Design rule:** Gameplay states never reference each other directly. Shared data, grace timers, and launch execution live on `Player`, while cross-scene orchestration lives in autoload singletons and `LevelManager`.

---

## 1. System & Autoload Map

The game uses **six autoload singletons** coordinating scene-level managers, player systems, local storage, and the remote leaderboard.

```mermaid
flowchart TB
    subgraph Autoloads["Autoload Singletons"]
        TM["TimeManager<br/>(timer, intro flags, PBs)"]
        SM["SaveManager<br/>(user://save_data.dat)"]
        TRM["TransitionManager<br/>(iris shader, threaded load)"]
        LM["LeaderboardManager<br/>(Supabase REST client)"]
        JM["JuiceManager<br/>(stains, death FX, shake, hit-stop)"]
        AM["AudioManager<br/>(BGM & SFX)"]
    end

    subgraph External["External / Storage"]
        DISK["ConfigFile / IndexedDB<br/>(user://save_data.dat)"]
        SUPA["Supabase PostgREST<br/>(best_scores / speedrun_leaderboard)"]
    end

    subgraph LevelScene["Active Level Scene"]
        LVL["LevelManager"]
        INTRO["ButtercupStart"]
        GOAL["GoalArea"]
        WIN["LevelWinLayer"]
        SPILL["ButterSpill"]
        CAM["Camera2D & ParticleHolder"]

        subgraph PlayerRig["Player Scene"]
            PLR["Player (Hub + Timers)"]
            FSM["FiniteStateMachine<br/>(Idle / Aiming / Airborne / WallStuck)"]
            JUICE["ButterJuice + ButterEyes<br/>+ ButterTrail"]
        end
    end

    subgraph MenuScene["Menu / Leaderboard Scene"]
        LBUI["LeaderboardMenu"]
    end

    LVL --> INTRO
    LVL --> GOAL
    LVL --> WIN
    LVL --> CAM
    LVL --> JM
    LVL --> AM
    LVL --> TM
    LVL --> TRM
    LVL --> PLR

    PLR --> FSM
    PLR --> JUICE
    PLR --> TM
    PLR --> JM
    PLR --> AM
    JUICE --> JM
    JUICE --> AM
    SPILL --> PLR
    SPILL --> AM

    LBUI --> LM
    LBUI --> SM
    LBUI --> TM
    LBUI --> TRM

    SM <--> DISK
    LM <--> SUPA
```

### Autoload Responsibilities

| Autoload | Script | Primary Responsibility |
| :--- | :--- | :--- |
| `TimeManager` | `time_manager.gd` | Speedrun timer state (`is_level_timer_running`, `current_level_time`), session intro-completion flags, personal best cache, time formatting (`MM:SS.ms`) |
| `SaveManager` | `save_manager.gd` | Reads/writes `ConfigFile` at `user://save_data.dat` (browser IndexedDB on itch.io), stores `player_name` and PBs, computes total run time across levels 1–5 |
| `TransitionManager` | `transition_manager.gd` | Focus-aware GLSL iris-out / iris-in wipes and background threaded scene swaps via `ResourceLoader.load_threaded_request()` |
| `LeaderboardManager` | `leaderboard_manager.gd` | Supabase HTTPS REST client (`accept_gzip = false` for HTML5), `POST` score submission, `GET` leaderboard queries, emits `leaderboard_loaded` |
| `JuiceManager` | `juice_manager.gd` | Registers active `particle_holder` and `Camera2D`; spawns butter stains and death FX; triggers screen shake and hit-stop |
| `AudioManager` | `audio_manager.gd` | Plays gameplay BGM and pitch-varied/stoppable SFX cues |

---

## 2. Level Lifecycle Flow

A level behaves differently on **first entry** (plays `ButtercupStart` intro) versus **restart** (skips intro for fast speedrun iteration). The speedrun timer stays paused at `00:00.00` until the player's first executed `launch()`.

```mermaid
flowchart LR
    A["TransitionManager<br/>loads scene behind iris-out"] --> B["LevelManager._ready()<br/>registers JuiceManager, positions Player,<br/>computes Camera2D limits"]
    B --> C{"Intro completed<br/>this session?<br/>(or no ButtercupStart)"}
    C -- No --> D["Disable Player<br/>Await iris_in_completed<br/>Play ButtercupStart intro"]
    D --> E["intro_completed signal<br/>TimeManager.mark_intro_completed()<br/>Enable Player"]
    C -- Yes --> F["Disable Player (visible)<br/>Await iris_in_completed<br/>Enable Player"]
    E --> G["Active Play<br/>First Player.launch() starts timer"]
    F --> G
    G -- "player.died" --> H["Stop timer<br/>TransitionManager.reload_level(death_pos)"]
    G -- "goal_area.body_entered" --> I["Cache time/PB, record completion<br/>Disable Player"]
    I -- "goal_area.level_completed" --> J["LevelWinLayer.show_win_screen()"]
    J --> K["Next level / Menu<br/>(Menu resets session intro flags)"]
```

---

## 3. Implicit Scene Contracts

> **Read this before duplicating a scene or renaming a node.** Several scripts resolve children by exact name, owner, physics group, or script class rather than `@export` references.

### `Player` (`player.gd` — `CharacterBody2D`, `class_name Player`)

| Requirement | Type / Name | Used By | Notes |
| :--- | :--- | :--- | :--- |
| `ButterSprite` | `Sprite2D` (`ButterJuice`) | `Player`, `AirborneState`, `ButterSpill` | `frame` updated across `0..max_slices - 1` (`max_slices = 18`) |
| `ButterSprite/EyeSprite` | `ButterEyes` | `AirborneState` | Called via `trigger_dizzy()` on non-sticky wall impact |
| `CollisionShape2D` | `CollisionShape2D` (`RectangleShape2D`) | `Player`, `AimingState`, `AirborneState`, `ButterJuice` | Resized dynamically from `COLLISION_SIZES` (18 entries, frames `0–17`) |
| `TrajectoryLine` | `Line2D` | `Player`, `AimingState` | Cleared on aim exit and player death |
| `FiniteStateMachine` | `FiniteStateMachine` | `Player`, `ButterJuice`, `ButterSpill` | Must expose `disabled`, `current_state`, and signal `transitioned(from, to)` |
| `CoyoteTimer` | `Timer` (one-shot) | `Player` | Direct child; forced `one_shot = true` in `Player._ready()` |
| `JumpBufferTimer` | `Timer` (one-shot) | `Player` | Direct child; forced `one_shot = true` in `Player._ready()` |
| `ButterTrail` *(optional)* | `GPUParticles2D` | `Player`, `ButterJuice`, `ButterSpill` | Resolved via `get_node_or_null("ButterTrail")`; reparented temporarily during `ButterSpill` refill |
| `Camera2D` | `Camera2D` | `ButterSpill` | Looked up via `find_child("Camera2D")` / `get_node_or_null("Camera2D")` |
| `State` child names | `IdleState`, `AimingState`, `AirborneState`, `WallStuckState` | `ButterJuice`, state transitions | Matched by exact string name in `ButterJuice._physics_process()` and `_on_fsm_transitioned()` |
| `ButterJuice.owner` | `Player` | `ButterJuice` | Uses `owner as Player`; `ButterJuice` must live inside the `Player` scene |
| `FiniteStateMachine` | `FiniteStateMachine` (`addons/finite_state_machine/`) | `Player`, `ButterJuice`, `ButterSpill` | Third-party Godot plugin **FiniteStateMachine by iamyoki**; must expose `disabled`, `current_state`, and signal `transitioned(from, to)` |

![Player scene tree showing FiniteStateMachine, grace timers, and ButterJuice hierarchy](./assets/tree-player.png)

*`Player` scene tree: `CoyoteTimer` and `JumpBufferTimer` sit directly under `Player` so state scripts stay decoupled from each other.*

### `LevelManager` (`level_manager.gd` — `Node2D`, `class_name LevelManager`)

| Requirement | Type / Name | Notes |
| :--- | :--- | :--- |
| Exported refs | `player`, `spawn_point` (`Marker2D`), `goal_area` (`Area2D`), `buttercup_start` (`ButtercupStart`), `camera_2d` (`Camera2D`), `particle_holder` (`Node2D`), `level_win_layer` (`LevelWinLayer`), `level_limits` (`Node2D`) | Assigned per level in the Inspector |
| `level_limits` children | Each child contains a `CollisionShape2D` with a `WorldBoundaryShape2D` | Normals map automatically to camera bounds: `RIGHT` → `limit_left`, `LEFT` → `limit_right`, `DOWN` → `limit_top`, `UP` → `limit_bottom` |
| Camera zoom | Forced in `_ready()` | `camera_2d.zoom = Vector2.ONE * 0.75` |
| Spawn guard | `spawn_point` placement | `ButterJuice` suppresses stain/squash/SFX on initial spawn settle via `awaiting_spawn_settle` |

![LevelLimits node setup mapping WorldBoundaryShape2D normals to Camera2D limits](./assets/tree-level-limits.png)
*Automatic `Camera2D` bounds derived from the four `WorldBoundaryShape2D` normals inside `LevelLimits`.*

### `ButterSpill` (`butter_spill.gd` — `Area2D`)

| Requirement | Type / Name | Notes |
| :--- | :--- | :--- |
| `DummyButterSprite` | `Sprite2D` | Hidden in `_ready()`, animated along dip and exit arcs |
| `DummyButterSprite/EyeSprite` | `Sprite2D` | Scaled/offset using `frame_index / 17.0` (must stay synced with `max_slices - 1`) |
| `CelupPoint` | `Marker2D` | Target dip position and rotation inside the butter spill |
| `EndPoint` | `Marker2D` | Exit position and rotation where control returns to `Player` |

![ButterSpill scene tree with DummyButterSprite, CelupPoint, and EndPoint](./assets/tree-butter-spill.png)
*`ButterSpill` node contract used for the dip-and-arc refill sequence.*

### `LeaderboardMenu` (`LeaderboardMenu.gd` — `Control`)

| Requirement | Type / Name | Notes |
| :--- | :--- | :--- |
| `VBoxContainer/StatusLabel` | `Label` | Displays fetch status, rank summary, or empty message |
| `VBoxContainer/ScrollContainer/EntriesContainer` | `VBoxContainer` | Populated dynamically with `HBoxContainer` score rows |
| `VBoxContainer/BackButton` | `Button` | Navigates to `MAIN_MENU_PATH` (`res://Scenes/MainMenu.tscn`) |
| `YourScore` | `Control` | Dedicated banner duplicating the highlighted local player row |

### One-Shot VFX Particle Prefabs (`res://VFX/Particles/`)

Transient particles (butter stains, death bursts, impact FX) are **not** bare `GPUParticles2D` nodes. Each prefab is a self-cleaning `Node2D` scene:

- **Root:** `Node2D` (spawned and positioned by `JuiceManager` under the level's `particle_holder`)
- **Particle child:** One-shot particle node (`one_shot = true`, e.g., `GPUParticles2D`)
- **Lifecycle child:** `AnimationPlayer` that triggers/times the burst and calls `queue_free()` on the root `Node2D` after the timeout

Because each prefab owns its own cleanup via `AnimationPlayer`, `JuiceManager` only instantiates and transforms it without polling particle lifetimes or holding references. *(The persistent `ButterTrail` on `Player` is the exception—it stays attached and toggles `emitting`.)*

![One-shot VFX particle prefab tree showing Node2D root, one-shot emitter, and AnimationPlayer queue_free track](./assets/tree-particle-prefab.png)
*Self-cleaning VFX prefab layout in `res://VFX/Particles/`: `AnimationPlayer` calls `queue_free()` on the root `Node2D` after emission ends.*

---

## 4. Signals, Groups, Input Actions & Audio Cues

### Signals Contract

| Emitter | Signal | Consumers / Purpose |
| :--- | :--- | :--- |
| `Player` | `died` | `LevelManager` stops timer and calls `TransitionManager.reload_level()`; `ButterJuice` hides `ButterTrail` |
| `Player` | `slice_changed(new_index: int)` | Emitted on `set_slice_index()` for HUD/feedback listeners |
| `Player` | `launched(launch_vector: Vector2, surface_normal: Vector2)` | `ButterJuice` resets tween, spawns launch butter stain (if `surface_normal != Vector2.ZERO`), enables `ButterTrail` |
| `FiniteStateMachine` | `transitioned(from: State, to: State)` | `ButterJuice` handles impact squash/SFX, spawn-settle skip, and trail toggling |
| `goal_area` | `body_entered(body)` / `level_completed` | `LevelManager` caches/records PB, disables player, then opens `LevelWinLayer` |
| `buttercup_start` | `intro_completed` | `LevelManager` marks session intro complete and enables player |
| `TransitionManager` | `iris_out_completed` / `iris_in_completed` | Gates `LevelManager` intro start and player enablement |
| `LeaderboardManager` | `leaderboard_loaded(entries: Array)` | `LeaderboardMenu` renders ranked rows, handles duplicate-name injection, updates `$YourScore` |

### Physics Groups & Surface Classes

- **Group `"StickyWall"`:** Any wall collider in this group lets Mrs Butter latch into `WallStuckState` (and consumes buffered wall aims/launches). Walls outside this group trigger the non-sticky pause, bounce-away push, squash, and dizzy eye reaction.
- **Class `GroundFloor`:** Floor colliders extending `GroundFloor` expose `get_deceleration() -> float` for surface friction in `IdleState`. Non-`GroundFloor` colliders fall back to `99999.0` (instant stop).

### Input Map Actions

| Action | Trigger | Behavior |
| :--- | :--- | :--- |
| `aim_click` | Press / Release | Starts aiming (or air aim buffer) unless `player.is_pointer_over_ui()` returns `true` (`hovered is BaseButton`); release launches or buffers a flick vector |
| `cancel_aim` | Just Pressed | Cancels active aim (returning to previous state) or clears active air jump buffer |

### Audio Cues (`AudioManager`)

- **BGM:** `play_bgm_gameplay()`
- **SFX keys referenced in code:** `"Jump"`, `"Poof"`, `"ImpactRegular"`, `"ImpactStickyWall"`, `"ImpactNonStickyWall"`, `"InterButterBowlDrop"`, `"InterButterBowlHeal"`

---

## 5. Private Repository Layout Conventions

```text
res://
├── Game/
│   ├── ButterCup/          # buttercup_start.gd/.tscn, butter_cup.gd/.tscn
│   ├── ButterKiller/       # butter_killer.gd/.tscn
│   ├── ButterSpill/        # butter_spill.gd/.tscn
│   ├── Floor/              # floor.gd
│   ├── Level/              # level_arena.tscn, level_manager.gd
│   │   └── LevelScene/     # level_01 .. level_05 scenes
│   ├── Main/               # main_menu.tscn, main_menu.gd
│   ├── Player/             # player.gd, butter_juice.gd
│   │   ├── Components/
│   │   └── States/         # idle_state, aiming_state, airborne_state, wall_stuck_state
│   ├── Testings/
│   └── UI/
│       ├── In Game/        # HUD, WinLayer, pause/restart UI
│       └── Menu/           # LevelSelectButton, LeaderboardMenu
├── Singleton/              # time_manager, save_manager, transition_manager,
│                           # leaderboard_manager, juice_manager, audio_manager
├── addons/
│   └── finite_state_machine/ # FiniteStateMachine plugin by iamyoki
├── VFX/
│   ├── Particles/          # Self-cleaning Node2D one-shot particle prefabs
│   ├── Script/
│   └── Shader/             # Iris transition shader
├── Asset/                  # Private art & animations (excluded from public repo)
└── Audio/                  # Private BGM & SFX (excluded from public repo)
    ├── BGM/
    └── SFX/
```

# 04 — Contributor Guide & Operations Runbook

Everything needed to clone the private game repository, configure a fresh Supabase leaderboard backend, add new content, test safely, and deploy to itch.io. Read [01 — System Architecture](./01-architecture.md) first for node-name and signal contracts.

---

## 1. Local Setup

### Prerequisites
- **Engine:** Godot 4.7.1 (with matching **Web / HTML5** export templates installed for itch.io builds)
- **Access:** Member invite to the private game repository (contains `res://Asset/`, `res://Audio/`, and source scripts)
- **Included Addon:** **FiniteStateMachine** by **iamyoki** (`res://addons/finite_state_machine/`) — committed inside the private repo and enabled under **Project → Project Settings → Plugins**. Do not replace it without preserving `disabled`, `current_state`, and the `transitioned(from, to)` signal expected by `Player`, `ButterJuice`, and `ButterSpill`.

### Project Settings Checklist
Verify these entries are intact if recreating settings or importing into a new project:

| Setting | Required Value | Notes |
| :--- | :--- | :--- |
| **Input Map** | `aim_click`, `cancel_aim` | `aim_click` handles press-drag-release aiming and buffering; `cancel_aim` aborts aim or clears air buffer |
| **Autoloads** (`res://Singleton/`) | `TimeManager`, `SaveManager`, `TransitionManager`, `LeaderboardManager`, `JuiceManager`, `AudioManager` | Must match exact singleton names referenced across scripts |
| **Physics Group** | `"StickyWall"` | Assigned to walls Mrs Butter can stick to and wall-jump off |
| **Audio Keys** (`AudioManager`) | `play_bgm_gameplay()`, `"Jump"`, `"Poof"`, `"ImpactRegular"`, `"ImpactStickyWall"`, `"ImpactNonStickyWall"`, `"InterButterBowlDrop"`, `"InterButterBowlHeal"` | Missing keys break audio feedback across states and `ButterSpill` |

---

## 2. Backend Provisioning (Supabase)

> **Public Repo Safety:** Never commit real project URLs or keys to this documentation repository. Replace `YOUR_SUPABASE_URL` and `YOUR_SUPABASE_ANON_KEY` only inside the private project's `res://Singleton/leaderboard_manager.gd`.

### Security Model (RLS, Not Key Secrecy)
Because itch.io HTML5 exports run in the player's browser, the Supabase **`anon`** key is always visible in client network traffic. Security relies on **Row Level Security (RLS)** restricting what `anon` can read and write:
- Never bundle or commit a **`service_role`** key in the Godot client or repo.
- Allow `anon` to **insert** new runs and **read** the ranked leaderboard view—no `UPDATE` or `DELETE` policies.

### Step 1: Create Table, View & RLS Policies
Run this SQL in the Supabase **SQL Editor** on a fresh project:

```sql
-- 1. Raw score submissions table
CREATE TABLE public.speedrun_leaderboard (
    id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
    created_at TIMESTAMPTZ DEFAULT now() NOT NULL,
    player_name TEXT NOT NULL,
    total_time FLOAT8 NOT NULL,
    level_times JSONB NOT NULL
);

-- 2. Deduplicated tie-breaking view (case-insensitive player name)
-- Earliest created_at wins ties for identical total_time
CREATE OR REPLACE VIEW public.best_scores AS
WITH ranked_scores AS (
    SELECT DISTINCT ON (LOWER(player_name))
        id,
        created_at,
        player_name,
        total_time,
        level_times
    FROM public.speedrun_leaderboard
    ORDER BY LOWER(player_name), total_time ASC, created_at ASC
)
SELECT * FROM ranked_scores
ORDER BY total_time ASC, created_at ASC;

-- 3. Row Level Security
ALTER TABLE public.speedrun_leaderboard ENABLE ROW LEVEL SECURITY;

-- Allow anonymous clients to submit runs (with basic non-empty/positive checks)
CREATE POLICY "Allow public score inserts"
ON public.speedrun_leaderboard
FOR INSERT
TO anon
WITH CHECK (
    char_length(trim(player_name)) > 0
    AND total_time > 0
);

-- Allow reading the ranked view
GRANT SELECT ON public.best_scores TO anon;
```

> **Note on `security_invoker`:** By default in PostgreSQL, a view executes with the permissions of the view owner, so `anon` can read `best_scores` without direct `SELECT` access on raw `speedrun_leaderboard` rows. If your Supabase template sets `WITH (security_invoker = true)` on views, also add a `FOR SELECT TO anon USING (true)` policy on `speedrun_leaderboard` (otherwise `GET /rest/v1/best_scores` will return an empty array).

### Step 2: Configure the Godot Client
In `res://Singleton/leaderboard_manager.gd`, point the constants to your project:

```gdscript
const SUPABASE_URL := "YOUR_SUPABASE_URL"
const SUPABASE_ANON_KEY := "YOUR_SUPABASE_ANON_KEY"
```

Keep `http.accept_gzip = false` on all `HTTPRequest` nodes in `leaderboard_manager.gd`. Removing it causes Cloudflare + browser + Godot C++ GZIP double-decompression failures (`RESULT_REQUEST_FAILED`) on HTML5 exports.

### Reactivating the Existing Paused Instance
Before unpausing the original backend for live ops:
1. Verify the committed key in the private repo is the **`anon`** key (if a `service_role` key was ever committed, rotate it immediately).
2. Confirm RLS is enabled on `public.speedrun_leaderboard` with insert-only permissions for `anon` (no `UPDATE`/`DELETE`).
3. Run the post-deploy smoke test in Section 5.

---

## 3. Content Playbooks

### Adding a New Level (e.g., `level_06`)
1. Duplicate an existing scene in `res://Game/Level/LevelScene/` and save it as your new level (e.g., `level_06.tscn`).
2. Select the `LevelManager` node (`res://Game/Level/level_manager.gd`) and update **Level Config**:
   - `level_id`: unique key (e.g., `"level_06"`)
   - `next_level_path`: path to the next level scene (or leave empty/route to win flow on the final level)
3. Verify every **Node Reference** export on `LevelManager`:
   - `player`, `spawn_point` (`Marker2D`), `goal_area` (`Area2D`), `buttercup_start` (optional—if omitted, the intro is skipped), `camera_2d`, `particle_holder` (`Node2D`), `level_win_layer`, and `level_limits` (`Node2D`).
4. Update the four `LevelLimits` children so each has a `CollisionShape2D` with a `WorldBoundaryShape2D` pointing inward:
   - `Vector2.RIGHT` → `limit_left`
   - `Vector2.LEFT` → `limit_right`
   - `Vector2.DOWN` → `limit_top`
   - `Vector2.UP` → `limit_bottom`
5. Set the previous level's `next_level_path` to your new scene.
6. Update **Level Select** unlocking and **`SaveManager`** total-time summation (currently hardcoded to levels 1–5 / `level_01`–`level_05`).
7. Confirm any end-of-game leaderboard submission trigger moves to the new final level.

### Adding a New Surface Type
- **Sticky Wall (latch & wall-jump):** Add the wall's collider node to the **`"StickyWall"`** physics group. No script changes required.
- **Non-Sticky Wall (pause, bounce, dizzy eyes):** Leave the wall collider out of `"StickyWall"`. `AirborneState` handles the impact pause, push-away force, squash, and `ButterEyes.trigger_dizzy()` automatically.
- **Custom Floor Friction:** Use or extend `GroundFloor` (`res://Game/Floor/floor.gd`) and override `get_deceleration() -> float`. Floors not extending `GroundFloor` fall back to `99999.0` (instant stop).

### Adding a New Player State
1. Create a script under `res://Game/Player/States/` extending `State` (from `addons/finite_state_machine/`).
2. Add it as a child node under `Player/FiniteStateMachine`.
3. Follow the **no cross-state coupling** rule:
   - Read shared data and call helpers on `owner as Player` (`player.launch()`, `player.start_coyote()`, `player.clear_all_timers()`, `player.is_pointer_over_ui()`).
   - Never grab sibling states directly (`get_node("../AirborneState")`).
   - Guard any `Input.is_action_just_pressed("aim_click")` check with `and not player.is_pointer_over_ui()` so Pause/Restart buttons never start aiming or launch the player.
   - Do **not** trigger launch audio or butter stains manually in the state—always go through `player.launch(launch_vector, surface_normal)` so `ButterJuice` stays synchronized.
4. If `ButterJuice` needs custom animations or FX for the new state, match its exact node name inside `butter_juice.gd` (`_physics_process` and `_on_fsm_transitioned`).

### Adding a New One-Shot VFX Particle Prefab
Transient particles in `res://VFX/Particles/` self-destruct so `JuiceManager` never tracks active FX nodes:

1. Create a new scene with a **`Node2D`** root.
2. Add your particle emitter child (e.g., `GPUParticles2D`) with **`one_shot = true`**.
3. Add an **`AnimationPlayer`** child with a single auto-played (or triggered) animation that:
   - Starts emission (e.g., sets `emitting = true` at `t = 0.0`).
   - Lasts at least as long as the particle `lifetime` (+ buffer).
   - Calls `queue_free` on the root `Node2D` via a **Call Method Track** at the end of the animation.
4. Instantiate it through `JuiceManager` as a child of the active level's `particle_holder` (not as a child of `Player`, so moving/reloading/dying doesn't clip world-space stains).

> **Keep `max_slices` synced:** If you ever change `Player.max_slices` from `18` (frames `0–17`), update both `Player.COLLISION_SIZES` and the `17.0` eye-scaling divisor inside `res://Game/ButterSpill/butter_spill.gd` (and double-check `goal_end` if it uses the same divisor).

---

## 4. Debug Tools & Inspector Flags

Select the `Player` node in the Inspector under **Debug Mode**:

| Flag | Effect | Use Case |
| :--- | :--- | :--- |
| `infinite_slice` | `slice_butter()` returns early (never loses slices or dies from slicing) | Level blockout & trajectory testing |
| `infinite_wall_jump` | Skips `slice_butter()` when latching onto sticky walls | Practicing vertical routes |
| `undying_but_small` | Keeps slicing down to frame `17`, spawns death FX at limit, but skips `die()` | Testing thinnest-hitbox edge cases |

> **Before shipping:** Confirm all three debug flags are `false` on the saved `Player` scene (and note that `undying_but_small` still triggers death FX/sound at the minimum slice).

### Useful Runtime Notes
- **`WallStuckState` aim-cancel behavior:** Cancelling an aim while on a sticky wall re-enters `WallStuckState.enter()`, which slices again. Leave as-is unless intentionally refactoring (tracked in [05 — Tech Debt & Roadmap](./05-tech-debt-roadmap.md)).
- **Console tags:** Watch Godot's Output panel (or browser DevTools Console on web) for `"Player has died"`, `TransitionManager:` load errors, and `[LeaderboardManager]` HTTP logs when diagnosing runtime issues.
- **Clearing local saves during testing:** Delete `user://save_data.dat` on desktop, or clear Site Data / IndexedDB for the itch.io origin in browser DevTools.

---

## 5. HTML5 / itch.io Build & Deploy Checklist

### Export Setup
1. Open **Project → Export** and select the **Web** preset.
2. Export `index.html` (plus `.wasm`, `.pck`, `.js` siblings) into a clean build folder and zip the contents with `index.html` at the **root** of the archive.
3. Upload to an **unlisted / Draft** itch.io page first and test via the secret link before flipping public.
4. Keep itch.io's **SharedArrayBuffer** setting matched to whether your Godot Web export uses threads (non-threaded web builds avoid COOP/COEP header issues and work reliably across browsers).

### Web-Specific Caveats
- **IndexedDB persistence:** `user://save_data.dat` maps to browser IndexedDB. Incognito windows, strict cookie/storage blockers, or clearing site data wipe local PBs and player name.
- **Touch / mobile web:** `player.is_pointer_over_ui()` relies on `get_viewport().gui_get_hovered_control() is BaseButton`, which is optimized for mouse input; test mobile browsers explicitly if targeting touch players.

### Post-Deploy Smoke Test (Live-Ops Checklist)
- [ ] Fresh load on itch.io plays `ButtercupStart` intro with **no** phantom butter stain or landing SFX on spawn settle.
- [ ] Speedrun timer stays at `00:00.00` until the first executed launch (not on UI click or intro finish).
- [ ] Clicking **Pause**, **Resume**, and **Restart** does **not** trigger aiming, launch the player, or start the timer.
- [ ] Coyote jump off both floor and sticky wall edges works without velocity glitches; aim-cancel in midair resumes normal fall.
- [ ] Ground and sticky-wall **buffered launches** both play `"Jump"` SFX, emit `ButterTrail`, and spawn butter stains.
- [ ] `ButterSpill` celup refill resets slice frame to `0`, restores `ButterTrail`, and clears queued timers.
- [ ] Level reload / next-level iris transition loads smoothly via `ResourceLoader` with zero visible hitch.
- [ ] Death triggers reload and clears `CoyoteTimer` / `JumpBufferTimer`.
- [ ] *(When Supabase is active)* Completing level 5 submits a score, returns `201` without GZIP errors, highlights `(YOU)`, and populates `$YourScore`.
- [ ] Returning to Main Menu resets session intro flags and preserves PBs after a browser refresh.

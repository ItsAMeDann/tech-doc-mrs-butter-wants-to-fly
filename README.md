# Mrs Butter Wants to Fly — Technical Documentation

> **Portfolio & Engineering Handoff Repository**
> The full Godot project and art/audio assets live in a private repository. This public repo is the single source of truth for the game's architecture, subsystem specs, engineering postmortems, and contributor playbooks.

![Mrs Butter Wants to Fly gameplay preview](./docs/assets/hero-gameplay.gif)
*<!-- Replace with a 3–5s muted GIF showing: slingshot launch → sticky wall slide → ButterSpill refill → iris transition -->*

**Quick Links:** [Play on itch.io](https://itsamedann.itch.io/mrs-butter-wants-to-fly) · [System Architecture](./docs/01-architecture.md)

> **Backend Status Note:** The live Supabase leaderboard instance is currently **paused/inactive** while the project is outside active live-ops. In the web build, leaderboard requests will show an empty/error state until reactivated. See a capture of the populated board in [Engineering Case Studies](./docs/03-case-studies.md) (or `./docs/assets/leaderboard-live.jpeg`).

![Populated Supabase leaderboard capture showing (YOU) highlight and YourScore banner](./docs/assets/leaderboard-live.jpeg)

---

## Start Here

- **Reviewing this as a portfolio?** Start with [Engineering Case Studies](./docs/03-case-studies.md) for root-cause write-ups, then skim [System Architecture](./docs/01-architecture.md).
- **Continuing development on the private repo?** Start with [System Architecture](./docs/01-architecture.md) (especially the Implicit Scene Contracts table), then follow the [Contributor Guide](./docs/04-contributor-guide.md).

---

## Overview

**Mrs Butter Wants to Fly** is a 2D precision speedrun platformer built in Godot 4. Players control a sentient stick of butter chasing a magical butterfly across five vertical levels using aim-and-shoot slingshot movement, sticky and non-sticky wall interactions, slice-based health (18 depletion frames), interactive butter-spill refills, and competitive timing backed by a global leaderboard.

### Tech Stack

| Layer | Technology | Role |
| :--- | :--- | :--- |
| **Engine & Language** | Godot 4 (4.7.1) · GDScript | Core physics, FSM, shaders, scene orchestration |
| **Target Platforms** | Web (HTML5 / itch.io) · Desktop | Primary live-ops web release with PC support |
| **Local Persistence** | `ConfigFile` (`user://save_data.dat`) | Personal bests & handle (maps to IndexedDB on web) |
| **Backend & Leaderboard** | Supabase REST API (PostgreSQL) | Score ingestion & `best_scores` tie-breaking view |
| **Transitions & Polish** | Custom GLSL Iris Shader · `GPUParticles2D` | Threaded scene loading, squash/stretch, butter trails |
| **Finite State Machine preset** | Godot plugin by iamyoki | Ready-to-use State class full with its transition, default, etc |

---

## Engineering Highlights

1. **Coyote Time & Jump Buffering for Slingshot Movement:** Added forgiving edge grace windows and pre-land input/flick buffering without cross-state coupling, double-impulse velocity spikes, or missing audio/stain feedback. → [Read case study](./docs/03-case-studies.md)
2. **Hitch-Free Threaded Web Transitions:** Replaced blocking scene swaps with `ResourceLoader.load_threaded_request()` masked behind a focus-aware iris shader wipe. → [Read case study](./docs/03-case-studies.md)
3. **HTML5 GZIP Crash Fix (Supabase + Cloudflare):** Diagnosed and resolved Godot 4 web decompression failures (`accept_gzip = false`) where browser and engine layers double-decompressed REST payloads. → [Read case study](./docs/03-case-studies.md)

---

## Documentation Index

| Document | Contents |
| :--- | :--- |
| **[01 — Architecture](./docs/01-architecture.md)** | Autoload & subsystem map, level lifecycle, implicit scene contracts, inputs/SFX, folder conventions |
| **[02 — Systems Deep Dive](./docs/02-systems.md)** | Player/FSM state diagram, juice pipeline, `ButterSpill`, transitions, persistence & leaderboard flow |
| **[03 — Case Studies](./docs/03-case-studies.md)** | Engineering postmortems (Problem → Root Cause → Solution → Trade-off) |
| **[04 — Contributor Guide](./docs/04-contributor-guide.md)** | Local setup, Supabase SQL & RLS, adding levels/surfaces/states, debug flags, itch.io deploy checklist |
| **[05 — Tech Debt & Roadmap](./docs/05-tech-debt-roadmap.md)** | Known quirks, architectural limits, scaling considerations, next upgrades |

---

## License & Assets

Documentation text and diagrams in this repository are © `ItsAMeDann`. Game art, audio, fonts, and source assets remain **All Rights Reserved** in the private game repository and are not redistributed here.

# Live Scoring Soccer — Lego Soccer Mania 3D

Interactive 3D live football match monitor and visualizer built with **Three.js**, **TypeScript**, and **Vite**, inspired by the classic *Lego Soccer Mania* aesthetic. Designed as a second-screen experience with a dark-mode monitoring HUD, articulated 3D minifigure players, 360° POV cameras, and pluggable live/simulated match event feeds.

> **Disclaimer:** This is an independent fan concept / prototype project for educational and portfolio purposes. It is **not** affiliated with, endorsed by, or associated with The LEGO Group or any official football league/broadcaster.

---

## Features

* **3D Brick Baseplate Stadium**: Green Lego-style baseplate pitch with stud textures, crisp field markings, brick-built goals with net ripple effects, corner flags, tiered grandstands, LED perimeter boards, and corner floodlights.
* **Articulated 3D Minifigures**: Multi-part joint hierarchy (pivoted shoulders, hips, legs, arms, head, and C-grip hands) with procedural team jersey textures, numbers, and facial expressions.
* **Multi-POV 360° Camera System**: Smooth damped transitions between *Broadcast*, *Tactical Top-Down*, *Touchline POV*, *Behind-the-Goal*, *Follow Ball*, and *Free Orbit 360°*.
* **Event-Driven Match Engine**:
  * Unified `MatchEvent` schema with deduplication and anti-spoiler delay buffer.
  * Pluggable data adapters (WebSocket/SSE stream, REST polling with backoff, and deterministic autonomous simulation fallback).
* **Broadcast Monitoring HUD**: Glassmorphic scoreboard, live possession bar, shots/passes telemetry, clickable event ticker, and playback/speed controls.
* **VFX & Audio**: Object-pooled 3D brick confetti celebrations on goals and toggleable Web Audio API SFX (brick kicks, referee whistle, crowd swell).

---

## Tech Stack

* **3D Engine**: Three.js (WebGL)
* **Language**: TypeScript / ES Modules
* **Bundler**: Vite
* **Audio**: Web Audio API (procedural synthesis, zero external audio assets)

---

## Project Structure (Target Modular Layout)

```text
Live-Scoring-Soccer-with-Lego-Soccer-Mania/
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
└── src/
    ├── core/
    │   ├── eventSchema.ts      # PITCH_CONFIG, MatchEvent, MatchState
    │   ├── eventBus.ts         # Typed pub/sub bus
    │   └── stateMachine.ts     # Deduplication, clock, delay buffer
    ├── adapters/
    │   ├── simAdapter.ts       # Deterministic fallback simulator
    │   ├── wsAdapter.ts        # WebSocket/SSE live adapter
    │   └── pollAdapter.ts      # REST polling with backoff
    ├── scene/
    │   ├── stadiumBuilder.ts   # Baseplate, studs, stands, floodlights
    │   ├── minifigureRig.ts    # Articulated 3D player factory
    │   ├── ballPhysics.ts      # Spin, arc trajectory, goal detection
    │   ├── steeringController.ts
    │   ├── cameraRig.ts        # 360° Orbit + POV presets
    │   └── vfxSystem.ts        # Pooled brick confetti & overlays
    ├── audio/
    │   └── synthAudio.ts       # Procedural Web Audio SFX
    ├── ui/
    │   └── hudController.ts    # Scoreboard, stats drawer, dock
    └── main.ts                 # App lifecycle & error boundary
```

---

## Getting Started

### Prerequisites

* Node.js (v18+ recommended)
* npm

### Installation & Local Development

```bash
# 1. Clone the repository
git clone https://github.com/devara-chrs/Live-Scoring-Soccer-with-Lego-Soccer-Mania.git
cd Live-Scoring-Soccer-with-Lego-Soccer-Mania

# 2. Install dependencies
npm install

# 3. Run the development server
npm run dev
```

### Build for Production

```bash
npm run build
npm run preview
```

---

## Roadmap

* \[x\] Initial Vite + TypeScript + Three.js repository setup
* \[ \] Reconcile modular `src/` files and clean `.gitignore` (`node_modules/`, `dist/`, `.vite/`)
* \[ \] Complete articulated 3D minifigure rig & 360° stadium lighting pass
* \[ \] Connect real-time live match event API via proxy/cache backend
* \[ \] Add anti-spoiler delay slider & replay timeline scrubber

---

## License

MIT License — feel free to fork and learn from it.

# Aether Vanguard

A high-graphics, zero-dependency **WebGL2 3D flight combat & canyon-run HTML game** packed into a single self-contained file with procedural PBR textures, dynamic shadows, volumetric-style clouds, reflective ocean water, HDR bloom, ACES tone mapping, **100 campaign levels**, **multi-visitor pilot profiles & leaderboard**, synthesized Web Audio, automatic **horizontal (landscape) mode**, **Fullscreen mode**, and modern multi-input controls.

## Play Live
Once GitHub Pages is enabled on `main` (`/`), the game launches at:
`https://kavisocialcom-oss.github.io/aether-vanguard/`

## Features
- **Custom WebGL2 PBR Engine:** Cook-Torrance GGX shading, Fresnel reflections, PCF soft directional shadows, HDR bloom, ACES filmic tone mapping, Rayleigh/Mie atmospheric sky & 2-layer FBM clouds (**Golden Hour**, **High Noon**, **Dusk Storm**), and reflective animated ocean with shallow-water turquoise absorption & shoreline foam.
- **100 Campaign Levels (`1–100`):** Escalating Intercept missions, **Gate Blitz** ring courses (every 4th level), and **Leviathan Dreadnought** Boss battles (every 5th level, culminating in **Level 100 — Aether Sovereign**). Includes star ratings (`1–3★`), XP rewards, and an optional `UNLOCK ALL` toggle.
- **Visitor Pilot Profiles & Leaderboard:** Persistent per-browser player profiles (`localStorage`) with custom callsigns, 8 aerospace emblems, visit counter, XP rank progression (`Cadet` → `Apex Legend`), multi-profile switching, device leaderboard, and JSON backup Export/Import.
- **Modern Horizontal & Fullscreen Controls:**
  - **Fixed-anchor Touch Steering Pad** (never drifts over other controls) + `SPD +` / `SPD -` throttle rocker + ergonomic arc `FIRE`, `MSL`, `BOOST`, and `ROLL` buttons.
  - Automatic 90° horizontal rotation on portrait phones + manual `HORIZ`/`PORT` toggle.
  - Fullscreen toggle (`FULL` button / `Alt+Enter`) with landscape orientation lock on supported mobile browsers.
  - Full **Keyboard + Mouse** (optional Pointer Lock) and **Gamepad API** support.

## Controls
| Input | Action |
|---|---|
| `Mouse` / `STEER` Pad / Sticks | Aim & Steer |
| `W / S` · `SPD + / -` | Throttle / Airbrake |
| `A / D` (`← / →`) | Roll & Bank Turn |
| `Q / E` · `ROLL` | Evasive Barrel Roll |
| `LMB` / `Space` / `FIRE` | Dual Plasma Cannons |
| `RMB` / `F` / `MSL` (hold → release) | Lock-On Homing Missiles |
| `Shift` / `BOOST` | Afterburner Boost |
| `V` / `CAM` | Chase / Tactical / Cockpit Camera |
| `Alt + Enter` / `FULL` | Toggle Fullscreen |
| `M` / `P` / `Esc` | Mute Audio / Pause Menu |

## Run Locally
Open `index.html` directly in any modern browser, or run a local server:
```bash
python3 -m http.server 8000
```

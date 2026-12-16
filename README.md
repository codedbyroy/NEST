<div align="center">

<!-- Animated Typing Header -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=28&duration=3000&pause=1000&color=10B981&center=true&vCenter=true&width=700&lines=NEST+%E2%80%94+Smart+Classroom+Energy+Control;ESP32+%2B+PIR+Occupancy+Engine+%2B+Digital+Twin;Simulated+4-Floor+Dashboard+on+Cloudflare+Workers" alt="NEST Animated Header" />

<br />

[![Live Dashboard](https://img.shields.io/badge/Live_Dashboard-nest--dashboard--roy.workers.dev-F38020?style=for-the-badge&logo=cloudflareworkers&logoColor=white)](https://nest-dashboard-roy.leggeth069.workers.dev/)
[![Firmware](https://img.shields.io/badge/ESP32-C%2B%2B_Core-00599C?style=for-the-badge&logo=espressif&logoColor=white)](firmware/nest_node/)
[![JavaScript Twin](https://img.shields.io/badge/Digital_Twin-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=000)](tools/twin/)
[![Tests](https://img.shields.io/badge/Checks-937_Passing-10B981?style=for-the-badge)](#-verified-test-results)

<p>
  <strong>Occupancy-aware classroom lighting &amp; fan automation</strong> using local ESP32 PIR sensing, a portable C++ decision engine, and a live browser-based building simulation + payback dashboard.
</p>

<p><em>Final-year project · Department of ISE, Cambridge Institute of Technology, Bengaluru</em></p>

</div>

---

## Why I Built This (Fresher Developer Story)

College classrooms frequently leave lights and fans running in empty rooms. Instead of building a cloud-dependent IoT demo that breaks when campus Wi-Fi drops, I designed **NEST** around **edge-first reliability**:

- **Zero cloud dependency for control:** Every ESP32 node reads two PIR sensors locally, estimates room occupancy, waits through a configurable grace period, and issues a **30-second warning** before opening its relay.
- **Same brain in C++ and JavaScript:** The decision engine (`firmware/nest_node/src/core/`) is written in pure C++ with host unit tests (ASan/UBSan) and ported to JavaScript (`tools/twin/pn_core.js`) so the browser dashboard runs the exact same logic.
- **Honest engineering & safety:** Firmware defaults to **dry-run mode (`PN_DRY_RUN=1`)** so relay pins stay safe on the 5 V prototype until mains commissioning (`docs/COMMISSIONING.md`), and all dashboard energy/payback figures are clearly labeled as simulations rather than metered kWh.

---

## Live Demo & What's Included

> **Try the Live Building & Classroom Digital Twin:** [nest-dashboard-roy.leggeth069.workers.dev](https://nest-dashboard-roy.leggeth069.workers.dev/)

| Module | Location | What It Does |
| :--- | :--- | :--- |
| **ESP32 Node Firmware** | `firmware/nest_node/` | Reads 2× HC-SR501 PIR, DHT22, LDR; drives 4-channel relay, OLED, buzzer & LED (`PN_DRY_RUN=1` by default). Emits CSV telemetry that the dashboard treats as read-only. |
| **Portable C++ Core** | `firmware/nest_node/src/core/` | Shared occupancy, grace-period, warning, and thermal/daylight veto logic—tested with ASan/UBSan. |
| **Classroom Digital Twin** | `tools/twin/pn_core.js` | JavaScript port of the C++ core for instant browser simulation and USB Web Serial live node inspection. |
| **Interactive Dashboard** | `tools/dashboard/v2/` | 4-floor simulated building overview, room twin, and installation cost & payback calculator. |
| **Hardware Monitor & 3D Digital Twin** (`#hardware`) | `tools/dashboard/v2/twin3d/` (`NEST.html` + `NEST.glb`) | Over Web Serial at 115200 baud, compatible JSON ESP32 hardware emits newline-delimited JSON telemetry (`nest === 1`) and accepts single-character ASCII control commands (`K/N/P/A/M/F/U/W/X/B/R/T/S`) from the `#hardware` tab. |
| **Simulation Suite (E1–E5)** | `tools/sim/`, `results/simulations/` | Evaluates occupancy traces (Candanedo–Feldheim dataset with synthetic PIR events). |
| **Optional Env Model** | `ml/`, `pn_env_model.*` | TFLite-checked environmental model exported to C (disabled by default). |

---

## System Architecture

```mermaid
flowchart LR
    PIR["2x HC-SR501 PIR + DHT22 + LDR"] --> ESP["ESP32 with bundled nest_node firmware"]
    ESP -->|"Grace Period + 30s Buzzer/LED Warning"| REL["4-Channel Relay (Dry-Run Safe Default)"]
    ESP -->|"CSV telemetry (read-only)"| DASH["Browser Dashboard (Cloudflare Workers)"]
    HW["Compatible JSON ESP32 hardware"] -->|"Newline-delimited JSON telemetry"| DASH
    DASH -->|"Single-character ASCII commands"| HW
    TWIN["JS Port (pn_core.js)"] --> DASH
    SIM["4-Floor Occupancy & Cost Model"] --> DASH
```

---

## Verified Test Results

All core C++ and dashboard verification suites pass locally:

- **C++ Decision Core (`tests/run_tests.sh`, ASan/UBSan):** `26 tests, 833 checks, 0 failures`
- **Dashboard Data & Serial Parser (`tools/dashboard/v2/model_test.js`):** `62 checks, 0 failures`
- **Cost & Payback Model (`tools/dashboard/v2/cost_test.js`):** `42 checks, 0 failures`

---

## Run Locally & Test

### 1. Open or Rebuild the Dashboard
Open `results/nest/NEST_Dashboard.html` in Chrome/Edge (works offline), or rebuild from source:
```zsh
python3 -I tools/dashboard/v2/build.py . results/nest/nest_dashboard_artifact.html
cp results/nest/nest_dashboard_artifact_local.html results/nest/NEST_Dashboard.html
```

For Cloudflare Workers, build from the repo root. `wrangler.jsonc` serves static assets from `./dist`.
```bash
python3 -I tools/dashboard/v2/build.py . dist/nest_v2.html && cp dist/nest_v2_local.html dist/index.html
```

### 2. Run Tests
```zsh
# C++ decision core (requires g++ with ASan/UBSan)
bash tests/run_tests.sh

# Dashboard model & cost/payback tests
node tools/dashboard/v2/model_test.js
node tools/dashboard/v2/cost_test.js

# Browser & motion tests (Playwright)
node tools/dashboard/v2/ui_test.js
node tools/dashboard/v2/savings_serial_test.js
node tools/dashboard/v2/motion_test.js
```

### 3. Compile ESP32 Firmware (Dry-Run Mode)
```zsh
arduino-cli compile --fqbn esp32:esp32:esp32 \
  --build-property "compiler.cpp.extra_flags=-DPN_ROOM_PROFILE=1" firmware/nest_node
```
See `firmware/README.md` for libraries, serial commands, and log format.

---

## Repository Layout

```text
NEST/
├── firmware/nest_node/     # ESP32 Arduino firmware + portable C++ src/core/
├── tests/                  # Host C++ unit & integration tests (ASan/UBSan)
├── tools/
│   ├── dashboard/          # Building simulation & v2 dashboard sources
│   ├── twin/               # JS port of core, replay day & trace verifier
│   ├── sim/                # E1–E5 simulation suite
│   └── host/               # Host CLI for optional environment model
├── ml/                     # Optional environment model export & checks
├── results/                # Built dashboard HTML & simulation outputs
└── docs/                   # Wiring, commissioning, model selection & cost docs
```

---

## Safety Notice

Keep the prototype on its **5 V fan**. Switching 230 V classroom lights and fans requires rated contactors, MCB protection, a closed enclosure separating mains from low-voltage electronics, proper earthing, and inspection by a qualified electrician. Follow `docs/COMMISSIONING.md` before building with `PN_DRY_RUN=0`.

---

<div align="center">
  Built by <a href="https://github.com/codedbyroy"><strong>Ankush Roy</strong></a> · Live Dashboard at <a href="https://nest-dashboard-roy.leggeth069.workers.dev/"><strong>nest-dashboard-roy.leggeth069.workers.dev</strong></a>
</div>

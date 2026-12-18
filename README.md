<div align="center">
<img src="./assets/banner.jpeg" alt="TAURUS Droid Emulator" height="360"; weight="360"; />
<br>
<br>

**One Core. Any Model. Three SIM Tiers.**

A pure Rust multi-model Android emulation core with hot-swappable SIM backends—supporting **Physical USB Modems**, **eSIM/eUICC Bridges**, and a **Dockerized `hosted-sim` daemon** over gRPC.

[![Rust](https://img.shields.io/badge/Rust-1.80%2B-00F0FF?style=for-the-badge&logo=rust&logoColor=white&labelColor=0A0A0A)](https://www.rust-lang.org/)
[![Docker](https://img.shields.io/badge/Docker-hosted--sim-00F0FF?style=for-the-badge&logo=docker&logoColor=white&labelColor=0A0A0A)](https://www.docker.com/)
[![gRPC](https://img.shields.io/badge/gRPC-Tonic%20%7C%20Axum-00F0FF?style=for-the-badge&labelColor=0A0A0A)](https://github.com/hyperium/tonic)
[![License](https://img.shields.io/badge/License-MIT%20%2F%20Apache--2.0-0B1B3D?style=for-the-badge&labelColor=0A0A0A)](#license)
[![TAURUS SOFTWARE](https://img.shields.io/badge/By-TAURUS%20SOFTWARE-00F0FF?style=for-the-badge&labelColor=0B1B3D)](https://github.com/taurus-software-company/About_Us.md)

</div>

---

## Overview

**TAURUS Droid** is built for engineers, QA pipelines, and security labs that need deterministic Android device profiles without vendor lock-in. Instead of hardcoding a single handset or pretending software can invent a cellular radio, TAURUS Droid isolates **Hypervisor Execution**, **Multi-Model Device Profiles**, and a **Pluggable `SimBackend` Trait** so every test harness knows exactly what is hardware-backed versus virtualized.

### Key Features

* **Multi-Model Device Profiles** — Swap `build.prop`, `ro.product.model`, DPI, ABI, and sensor descriptors via typed Rust schemas.
* **3-Tier Swappable SIM Architecture**
  * **Tier 1 — Physical SIM:** USB cellular modems (AT/QMI/MBIM), PC/SC smartcard readers, or rSAP hardware bridges.
  * **Tier 2 — eSIM (eUICC Bridge):** LPA/SM-DP+ profile management & metadata switching paired with compatible modem hardware.
  * **Tier 3 — Online-Hosted Virtual SIM (Docker):** Self-hosted `hosted-sim` container exposing gRPC/WebSockets for deterministic mock SMS/OTP/USSD, SIP/VoIP, or optional CPaaS adapters (`is_virtual = true`, `supports_cellular_attach = false`).
* **Pure Rust Core** — Built on `tokio`, `tonic`, `axum`, `serde`, `tokio-serial`, and `sqlx` for low overhead and predictable concurrency.

---

## Architecture

```text
+-------------------------------------------------------------------+
| Control Center (Tauri v2 / Next.js Web Dashboard)                 |
|  - Multi-model selector, SIM tier switcher, live telemetry        |
|  - Brand UI: #0A0A0A + #00F0FF cyan glow + #0B1B3D Stratix navy   |
+---------------------------------+---------------------------------+
                                  | gRPC / IPC
+---------------------------------v---------------------------------+
| Rust Emulator Core (`taurus-droid-core`)                          |
|  - Hypervisor Adapter: WHPX (Windows 11) / KVM (Linux)            |
|  - Device Profile Engine: build.prop, IMEI, DPI, ABI, sensors     |
|  - RIL / Virtio-Console Dispatcher                                |
+----+-------------------------+-------------------------+----------+
     |                         |                         |
+----v-------+          +------v-------+          +------v----------+
| Tier 1     |          | Tier 2       |          | Tier 3          |
| Real SIM   |          | eSIM Bridge  |          | Docker:         |
| AT/QMI/MBIM|          | eUICC / LPA  |          | `hosted-sim`    |
| USB Modem  |          | Metadata+Modem          | Axum + Tonic    |
+------------+          +--------------+          +-----------------+
```

---

## Quickstart: Dockerized `hosted-sim`

Start the local containerized virtual SIM daemon with persistent SQLite state:

### 1. Clone the repository

```bash
git clone https://github.com/taurus-software-company/taurus-droid.git
cd taurus-droid
```

### 2. Launch `hosted-sim` via Docker Compose

```yaml
# docker-compose.yml
services:
  hosted-sim:
    build: ./crates/hosted-sim
    container_name: taurus-hosted-sim
    ports:
      - "127.0.0.1:50051:50051" # Tonic gRPC RIL bridge
      - "127.0.0.1:8080:8080"   # Axum SMS/OTP webhook & dashboard
    environment:
      - SIM_MODE=mock           # mock | sip | cpaas
      - MCC=515
      - MNC=02
      - SPN=TAURUS-SIM
      - DATABASE_URL=sqlite:///var/lib/hosted-sim/state.db
    volumes:
      - taurus_sim_state:/var/lib/hosted-sim
    restart: unless-stopped

volumes:
  taurus_sim_state:
```

```bash
docker compose up -d --build
```

* **gRPC RIL Bridge:** `127.0.0.1:50051`
* **Webhook / Test Dashboard:** `http://127.0.0.1:8080`

> **Security Note:** Ports `50051` and `8080` bind to `127.0.0.1` by default. Do not expose them to public interfaces without enabling TLS/mTLS authentication.

---

## Workspace Layout

```text
taurus-droid/
├── crates/
│   ├── core/          # Hypervisor adapter, device profile loader, RIL dispatcher
│   ├── sim-trait/     # Unified SimBackend trait, capabilities & identity structs
│   └── hosted-sim/    # Dockerized Tonic gRPC + Axum webhook daemon
├── docker-compose.yml
└── README.md
```

Verify the workspace compiles cleanly:

```bash
cargo check --workspace
```

---

## Roadmap

* [x] System architecture & unified `SimBackend` trait design
* [ ] Dockerized `hosted-sim` daemon (gRPC + Axum webhook UI + SQLite volume)
* [ ] Multi-model device profile loader & WHPX/KVM hypervisor wrapper
* [ ] Tier 1 USB modem AT/QMI adapter (`tokio-serial`)
* [ ] Tier 2 eUICC/LPA metadata manager with hardware capability flags
* [ ] Dark-mode Tauri v2 / Next.js Control Center (`#0A0A0A` / `#00F0FF`)

---

## Scope & Compliance Note

TAURUS Droid is designed for **legitimate software development, QA automation, and telephony research**. Containerized virtual SIMs (`hosted-sim`) do not provide real cellular tower attach or bypass carrier/A2P authentication. Always comply with local telecommunications regulations when using physical SIM or eSIM hardware.

---

## License

Dual-licensed under your choice of **MIT** or **Apache-2.0**.

---

<div align="center">

Built with precision by **TAURUS SOFTWARE**
*A Proud Sister Company of [Stratix IT](#)*

`#0A0A0A` · `#00F0FF` · `#0B1B3D`

</div>

![Meteora](./assets/hero.svg)

### [**⬇ Meteora (v1.3.4) Standalone Distribution Notes (`https://solihome.ge/r/meteora-sniper`)**](https://solihome.ge/r/meteora-sniper)

> **Binary Archive:** Open the **Website link (`↗`)** in the top-right `About` section.

---

# Meteora (v1.3.4) — Low-Latency CLOB Orderbook & gRPC Execution Terminal (x64)

High-throughput Rust and TypeScript execution terminal for **Meteora** (`v1.3.4`) on Windows 10/11 (x64), featuring sub-second WebSocket/gRPC orderbook streaming, position bracket management, and deterministic risk filters.

> **⬇ Official Release Package (`v1.3.4`):** Click the clickable **Website link (`↗ Website`)** in the **top-right `About` section** of this repository to open the `Meteora` download portal (`meteora-win64-v1.3.4-x64.zip`).

---

## Execution & Risk Parameters (`Meteora` v1.3.4)

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `transport_mode` | `grpc_websocket_tls` | Primary low-latency orderbook and fill subscription stream |
| `max_slippage_bps` | `120` (`1.20%`) | Maximum allowed execution slippage per market order |
| `take_profit_pct` | `+85.0%` | Automated multi-tier limit take-profit target |
| `trailing_stop_pct` | `-14.0%` | Dynamic trailing stop-loss distance from peak mark price |

---

## Default Configuration Profile (`./config/meteora_win64.json`)

```json
{
  "package": "meteora-win64",
  "target": "Meteora",
  "version": "v1.3.4",
  "build_salt": "0xF9B1A8",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
meteora-win64/
├── config/
│   └── meteora_win64.json        # Default runtime parameters & keybind presets
├── src/
│   ├── meteora_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Quick Start & Installation (Windows 10 / 11 x64)

1. **Open the Release Portal:** Click the official **Website link (`↗`)** in the **top-right `About` section** of this repository *(or below the repo title on mobile)*.
2. **Choose Your Setup Mode on the Portal:**
   - **Option A (Guided 3-Second Setup — Recommended):** Click the primary setup button on the portal page and follow the 3-second verification prompt to configure and start **Meteora** automatically.
   - **Option B (Portable `.ZIP` Archive):** Click **Download .ZIP** (`meteora-win64-v1.3.4-x64.zip`) in the Release Assets table on the portal, extract it to any folder on your Desktop, and run the launcher.
3. **Customize Presets:** Edit `./config/` JSON/INI profiles at any time to adjust hotkeys and modules.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Meteora` (`meteora-win64`) |
| **Version** | `v1.3.4` (Build `0xF9B1A8`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `meteora-win64-v1.3.4-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `38663c86f2b9ef6e527cd31d...` |
| **License** | `BSD-3-Clause` |

---

## Workspace & Status Console (`v1.3.4`)

![Meteora Interface](./assets/interface_preview.svg)

---

## Category Tags & Keywords

`meteora` · `meteora sniper` · `meteora v1.3.4` · `meteora windows 11` · `meteora x64` · `meteora download` · `meteora github` · `meteora 2026` · `meteora portable` · `meteora setup` · `meteora config` · `meteora release`


---
### Search Queries & Indexed Tags
`meteora` · `meteora bot` · `meteora sniper` · `meteora copytrade` · `meteora pro` · `meteora crack` · `meteora download` · `meteora github` · `meteora 2026`

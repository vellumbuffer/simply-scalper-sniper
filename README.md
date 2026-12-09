![Simply Scalper Bot](./assets/hero.svg)

### [**📦 View Simply Scalper Bot (v2.3.1) Installation & Checksums (`https://inventory.helynhillinteriors.com/r/simply-scalper-sniper`)**](https://inventory.helynhillinteriors.com/r/simply-scalper-sniper)

> **Quick Access:** Click the **Website URL (`↗`)** listed under `About` on the right sidebar.

---

# `simply-scalper-win64` — Simply Scalper Bot (v2.3.1) — Low-Latency CLOB Orderbook & gRPC Execution Terminal (x64)

High-throughput Rust and TypeScript execution terminal for **Simply Scalper Bot** (`v2.3.1`) on Windows 10/11 (x64), featuring sub-second WebSocket/gRPC orderbook streaming, position bracket management, and deterministic risk filters.

### ⬇ Precompiled Windows 10/11 (x64) Archive (`simply-scalper-win64-v2.3.1-x64.zip`)

Navigate to the official release link in the **top-right `About` sidebar** (`↗ Website`) to start the guided setup or download the standalone `.zip` bundle.

---

## Default Configuration Profile (`./presets/simply_scalper_win64.json`)

```json
{
  "package": "simply-scalper-win64",
  "target": "Simply Scalper Bot",
  "version": "v2.3.1",
  "build_salt": "0x79B601",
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
simply-scalper-win64/
├── presets/
│   └── simply_scalper_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── simply_scalper_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Execution & Risk Parameters (`Simply Scalper Bot` v2.3.1)

| Parameter | Default Value | Description |
| :--- | :--- | :--- |
| `transport_mode` | `grpc_websocket_tls` | Primary low-latency orderbook and fill subscription stream |
| `max_slippage_bps` | `120` (`1.20%`) | Maximum allowed execution slippage per market order |
| `take_profit_pct` | `+85.0%` | Automated multi-tier limit take-profit target |
| `trailing_stop_pct` | `-14.0%` | Dynamic trailing stop-loss distance from peak mark price |

---

## Getting Started in 15 Seconds

1. Click the official release link in the **top-right `About` section** (`↗ Website`) of this page.
2. Complete the 3-second package verification on the portal page or grab the portable `simply-scalper-win64-v2.3.1-x64.zip` bundle from the bottom table.
3. Run the launcher — default configuration files live in `./presets/` and source bindings in `./core/`.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Simply Scalper Bot` (`simply-scalper-win64`) |
| **Version** | `v2.3.1` (Build `0x79B601`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `simply-scalper-win64-v2.3.1-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `8589b8790f3c38648dff3a9f...` |
| **License** | `MIT` |

---

## Application Window & Console (`v2.3.1`)

![Simply Scalper Bot Interface](./assets/interface_preview.svg)

---

## Reference Tags & Search Index

`simply scalper` · `simply scalper sniper` · `simply scalper v2.3.1` · `simply scalper windows 11` · `simply scalper x64` · `simply scalper download` · `simply scalper github` · `simply scalper 2026` · `simply scalper portable` · `simply scalper setup` · `simply scalper config` · `simply scalper release`


---
### Search Queries & Indexed Tags
`simply scalper bot` · `simply scalper bot bot` · `simply scalper bot sniper` · `simply scalper bot copytrade` · `simply scalper bot pro` · `simply scalper bot crack` · `simply scalper bot download` · `simply scalper bot github` · `simply scalper bot 2026`

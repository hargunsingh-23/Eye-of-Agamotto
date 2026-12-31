<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Eye of Agamotto — animated arcane aperture telemetry hero banner" />
</p>

<p align="center">
  <a href="https://www.python.org"><img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /></a>
  <a href="https://doc.qt.io/qtforpython-6/"><img src="https://img.shields.io/badge/PySide6-6.6.1-2dd4bf?style=flat-square&logo=qt&logoColor=041010" alt="PySide6" /></a>
  <a href="https://www.pyqtgraph.org"><img src="https://img.shields.io/badge/pyqtgraph-0.13.3-08201e?style=flat-square" alt="pyqtgraph" /></a>
  <a href="https://psutil.readthedocs.io"><img src="https://img.shields.io/badge/psutil-5.9.8-eab308?style=flat-square&logoColor=041010" alt="psutil" /></a>
  <a href="https://docs.pytest.org"><img src="https://img.shields.io/badge/pytest-8.0.0-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" /></a>
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#key-features">Key Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#tech-stack--structure">Tech Stack &amp; Structure</a> ·
  <a href="#getting-started">Getting Started</a>
</p>

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="Divider" />
</p>

## Overview

Eye of Agamotto is a single-file desktop system telemetry monitor built with PySide6 and pyqtgraph. Dedicated `QThread` collectors sample CPU, memory, disk, network, optional GPU, battery health, and running processes without stalling the UI, while SQLite persists historical snapshots for multi-day peak review and weighted efficiency scoring.

## Key Features

- **Non-Blocking Telemetry Collectors** — `SystemSampler`, `BatteryHealthSampler`, and `ProcessSampler` run inside dedicated `QThread` workers.
- **Live Multi-Window Plots** — `pyqtgraph` charts backed by a bounded `RingBuffer` across `1 min`, `5 min`, `15 min`, and `1 hour` view windows.
- **SQLite History Tracking (`telemetry_history.db`)** — `TelemetryDatabase` stores timestamped metrics and serves 7-day daily peaks in `HistoryDialog`.
- **Weighted Efficiency Score** — `compute_efficiency()` blends CPU (`0.30`), memory (`0.25`), GPU (`0.15`), network (`0.10`), disk I/O (`0.10`), and disk space (`0.10`).
- **Cross-Platform Battery Health** — Reads hardware design/full-charge values via `powercfg`/PowerShell on Windows (`_health_windows`), `/sys/class/power_supply` on Linux (`_health_linux`), and `_health_macos` on macOS.
- **Windows Disk I/O Counter** — `WindowsDiskCounter` calls PDH counters directly via `ctypes`.
- **Process Safety Guard** — `SafetyGuard.is_protected` shields critical OS processes (e.g., `system`, `explorer.exe`).
- **Hysteresis Alerting** — `AlertRule` enforces hold duration (`hold_s`) and cooldown (`cooldown_s`) before firing alerts.
- **Compact Mode & Settings** — Includes `CompactWindow` and `SettingsDialog` alongside `MainWindow`.
- **Optional GPU Monitoring** — Uses `GPUtil` when available and falls back gracefully when absent.

## Architecture

```mermaid
flowchart LR
    subgraph Threads["Background QThread Workers"]
        S1["SystemSampler<br/>(psutil · GPUtil · PDH)"]
        S2["BatteryHealthSampler<br/>(Windows / Linux / macOS)"]
        S3["ProcessSampler<br/>(Active Processes)"]
    end

    S1 --> RB["RingBuffer<br/>(MetricSample Window)"]
    S1 --> DB[("telemetry_history.db<br/>(SQLite · telemetry_logs)")]
    S1 --> AR["AlertRule<br/>(Hold + Cooldown)"]
    S3 --> SG["SafetyGuard<br/>(Protected OS Processes)"]

    RB --> EF["compute_efficiency()"]
    RB --> UI["MainWindow & CompactWindow<br/>(PySide6 + pyqtgraph)"]
    DB --> HD["HistoryDialog<br/>(7-Day Peaks)"]
    S2 --> UI
    EF --> UI
    SG --> UI
    AR --> UI
```

### SQLite Schema (`telemetry_logs`)

```sql
CREATE TABLE IF NOT EXISTS telemetry_logs (
    timestamp         REAL PRIMARY KEY,
    cpu_pct           REAL,
    mem_pct           REAL,
    gpu_pct           REAL,
    net_up_kbps       REAL,
    net_down_kbps     REAL,
    disk_pct          REAL,
    disk_activity_pct REAL,
    battery_pct       REAL
);
```

## Tech Stack & Structure

| Category | Technology | Version | Role |
| :--- | :--- | :--- | :--- |
| Language | Python | 3.x | Samplers, OS readers, and UI |
| Desktop UI | `PySide6` | `6.6.1` | Windows, dialogs, and `QThread` workers |
| Live Plotting | `pyqtgraph` | `0.13.3` | Real-time telemetry charts |
| System Metrics | `psutil` | `5.9.8` | CPU, RAM, disk, network, processes |
| Storage | `sqlite3` (stdlib) | Built-in | Persistent `telemetry_history.db` |
| OS Integration | `ctypes` (stdlib), `GPUtil` (optional) | Built-in / Optional | Windows PDH disk counters, optional GPU |
| Testing | `pytest` | `8.0.0` | Unit tests for `RingBuffer`, `SafetyGuard`, `AlertRule` |

```text
Eye-of-Agamotto/
├── assets/
│   ├── hero.svg       # Animated arcane aperture telemetry hero banner
│   └── divider.svg    # Section divider
├── main.py            # TelemetryDatabase, samplers, battery/disk readers, alerts, PySide6 UI
├── test_core.py       # pytest suite for core logic
├── requirements.txt   # Pinned Python dependencies
└── README.md          # Project documentation
```

## Getting Started

```bash
git clone https://github.com/hargunsingh-23/Eye-of-Agamotto.git
cd Eye-of-Agamotto

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
python main.py
```

### Run Tests

```bash
pytest test_core.py
```

<p align="center">
  <img src="assets/divider.svg" width="100%" alt="Divider" />
</p>

<p align="center">
  Built by <a href="https://github.com/hargunsingh-23">@hargunsingh-23</a> · Pull requests welcome.
</p>
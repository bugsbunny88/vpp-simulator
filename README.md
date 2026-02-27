# vpp-sim

Originally forked from [jdhoffa/vpp-sim](https://github.com/jdhoffa/vpp-sim), now an independent project with a different architecture and direction.

A neighborhood-scale Virtual Power Plant simulator written in Rust. Models a local distribution feeder with solar PV, battery storage, EV charging, and demand response — letting you test control strategies and load-shifting decisions before committing capital.

## Architecture

Modular crate layout with feature-gated optional modules:

```
src/
  config.rs          TOML scenario config and preset loading
  forecast.rs        Load and generation forecasting
  devices/           Solar PV (simple + AR(1) cloud model), battery, EV charger, baseload
  sim/               Engine, controller trait, feeder limits, scheduling, KPI, imbalance settlement
  io/                CSV telemetry export
  api/               REST API via Axum (feature: api)
  tui/               Live terminal dashboard via Ratatui (feature: tui)
```

Key design choices:

- **Feature gates** — `api` and `tui` are optional Cargo features, keeping the core sim dependency-free of network/UI crates
- **`lib.rs` separation** — simulation logic is a library; `main.rs` is a thin CLI driver
- **Rust edition 2024**

## Simulation model

- **GreedyController** with forecast-aware battery dispatch (charge during excess solar, discharge into evening peak)
- **Stochastic weather** via AR(1) cloud variability on solar generation
- **Imbalance settlement** costing — tracks deviation from scheduled dispatch
- **Demand response events** with configurable curtailment windows
- **Feeder capacity constraints** (import/export limits)
- **KPI reporting** — RMSE tracking error, curtailment %, feeder peak

## Usage

### Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (stable)

### Run with defaults

```bash
cargo run --release
```

### Run with a scenario preset

```bash
cargo run --release -- --preset high_solar
cargo run --release -- --preset dr_stress
```

### Enable the REST API

```bash
cargo run --release --features api
```

### Enable the live TUI

```bash
cargo run --release --features tui
```

### Custom scenario

```bash
cargo run --release -- --config path/to/scenario.toml
```

See `scenarios/` for example TOML files (`default.toml`, `high_solar.toml`, `dr_stress.toml`).

## Building docs

```bash
cargo doc --open
```

## License

MIT. See [LICENSE](LICENSE).

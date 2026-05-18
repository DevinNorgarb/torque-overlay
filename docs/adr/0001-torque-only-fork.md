# Torque-only product fork

This repository was forked from a drone telemetry overlay toolchain (OpenDroneLog / Flightframe). We are repurposing it for **Torque Pro** users: import a drive-log CSV, configure dial gauges and value cards via layout profiles, and export transparent overlays (composited over dashcam video or overlay-only for NLE compositing).

We chose a **Torque-only** direction rather than supporting drone and automotive audiences in one tree. Drone-specific code (DJI binary import, RC sticks, flight-centric field aliases, legacy fixed speed/height/battery gauge trio, duplicate `flightframe` / `opendronelog_overlay` packages) will be **removed outright**. A single package `torque_overlay` and CLI `torque-overlay` replace them.

## Considered options

- **Dual audience** — keep drone paths and add Torque import. Rejected: two mental models, duplicate render/config surfaces, and ongoing maintenance for a product we are not shipping.
- **Archive drone code** — move to `legacy/`. Rejected for v1: dead code still confuses contributors and agents; git history retains the old implementation.
- **Torque-only (accepted)** — one domain language (`CONTEXT.md`), Torque column map, layout profiles, Streamlit-first configuration.

## Consequences

- Breaking change for anyone expecting DJI / OpenDroneLog CSV and drone field names; migration is “use the pre-fork repo or branch,” not an in-tree compatibility layer.
- Import uses a **canonical field map** (built-in Torque headers + `drive_log.map` overrides); unmapped CSV columns are ignored until the user extends the map.
- Gauge layout is **profile-driven** (`minimal`, `driver`, `track-day`) with deep-merge overrides, not the legacy `gauges.enabled` trio.
- First delivery is a **vertical tracer**: synthetic sample log + video, `driver` profile, composited render end-to-end; Streamlit and overlay-only mode follow on the same foundations.

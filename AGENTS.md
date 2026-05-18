## Learned User Preferences

- Prefer red or otherwise high-contrast gauge needles and accents over cyan or other low-contrast colors on bright outdoor footage.

## Learned Workspace Facts

- Torque-only product direction: Torque Pro drive-log CSV overlays; drone/DJI/OpenDroneLog workflows are out of scope.
- Export modes: Composited render (user video + drive log) and Overlay-only render (CSV-driven alpha timeline, no input video).
- Log time auto-detect order: GPS Time → Device Time → first parseable datetime column; override in config/CLI; all sampling uses normalized `time_s`.
- Import maps Torque CSV headers to canonical fields via a column map; unmapped columns are ignored unless the user extends the map.
- Column map layers: built-in Torque dictionary in-repo, `drive_log.map` YAML overrides, and Streamlit unmapped-header assignment with YAML snippet export.
- Dial and gauge layout uses named layout profiles that expand to a full `components` list (not the legacy fixed speed/height/battery trio).
- v1 layout profiles: `minimal`, `driver`, `track-day`; load `profiles/{name}.yaml`, then deep-merge user `components`, `drive_log`, and `theme`.
- v1 overlay component types: `value_card`, `dial_gauge`, `compass` only (no `rc_sticks` or `sparkline`).
- Python package `torque_overlay` with CLI `torque-overlay`; delete legacy drone/DJI code and duplicate packages.
- Built-in Torque column map covers common default headers (not an exhaustive PID list).
- Streamlit-first configuration (upload, profile picker, column mapping, preview, YAML export); CLI for batch and headless render.
- Display units as logged from Torque CSV; no global metric/imperial conversion in v1.
- Alignment in UI: calibration-event anchor (e.g. first non-zero GPS speed) plus offset slider; persist `telemetry_offset_s` in exported YAML.
- Overlay-only render: duration from log `time_s` (+ pad); FPS inferred from median row Δt with UI/config override.
- SRT export optional in Streamlit (off by default); uses value-card fields, not dial-only channels.
- Dev sample logs: synthetic CSV in-repo for tests; real Torque export for manual validation when available.

## Agent skills

### Issue tracker

GitHub Issues via `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default triage labels (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context (`CONTEXT.md` + `docs/adr/` at repo root). See `docs/agents/domain.md`.

# Torque Overlay

A local-first toolchain for turning **Torque Pro** drive logs (CSV) into video overlays—transparent clips for compositing in an editor, plus optional SRT subtitles.

> **Scope:** Torque-only fork. Drone/DJI/OpenDroneLog workflows are out of scope for this product direction.

## Language

**Overlay component**:
A reusable, positionable overlay element (e.g. a value card, dial gauge, sparkline, or compass) on the transparent output canvas.
_Avoid_: widget (too generic), layer (ambiguous with ordering)

**Canvas**:
The transparent output frame surface that components are positioned on, sized by `transparent_output.width` and `transparent_output.height`.
_Avoid_: screen (ambiguous with device display), viewport (UI-specific)

**Theme**:
A global set of default style values (colors/typography) applied to overlay components unless a component overrides them.
_Avoid_: palette (too narrow), style (too broad)

**Drive log**:
A time series of vehicle/OBD data exported from Torque Pro as CSV, sampled over time.
_Avoid_: telemetry log (retained internally only if needed for code), track file (ambiguous with GPS track geometry)

**Log time**:
The timestamp column chosen from the drive log and normalized to seconds-from-start (`time_s` internally) for sampling.
_Avoid_: device time, GPS time (these are source columns, not the normalized axis)

**PID**:
A single measured channel in the drive log (e.g. engine RPM, coolant temperature), usually one CSV column.
_Avoid_: sensor (too hardware-specific), metric (too generic)

**Canonical field**:
A stable internal key (e.g. `speed`, `engine_rpm`, `coolant_temp`) used in overlay config and dial bindings, mapped from one or more Torque CSV column headers at import.
_Avoid_: field (too generic in code), PID name (ambiguous with Torque’s PID codes)

**Column map**:
The combined built-in plus user-defined rules that assign Torque CSV headers to **Canonical fields** at import.
_Avoid_: schema, alias file (too vague)

**Layout profile**:
A named, reusable package of overlay **components** (dial gauges, value cards, etc.) selected in config and expanded before render.
_Avoid_: preset (too generic), theme (conflicts with visual **Theme**)

**Profile merge**:
Loading a **Layout profile** from `profiles/{name}.yaml`, then deep-merging the user config’s `components`, `drive_log`, and `theme` on top before render.
_Avoid_: inheritance (OOP-flavoured), extends (CSS-flavoured)

**Video timeline**:
The time axis of the exported video, measured in seconds from the first frame.
_Avoid_: playback time

**Alignment**:
Choosing how drive-log time maps onto the video timeline so displayed values match what the viewer sees.
_Avoid_: sync (too vague)

**Telemetry offset**:
A constant number of seconds shifted between drive-log time and video time to achieve **Alignment**.
_Avoid_: delay, lag (ambiguous sign)

**Calibration event**:
A visually identifiable moment in the video used to infer a **Telemetry offset** (e.g. first movement, a known speed on a sign).
_Avoid_: marker (too generic)

**Preview**:
A lightweight render (single frame or short clip) used to validate **Alignment** before a full export.
_Avoid_: test render (sounds like automated testing)

**Composited render**:
An export tied to a user-supplied video file; overlay duration and frame rate follow that video, with **Alignment** applied.
_Avoid_: full render (ambiguous with “including video in the output file”)

**Overlay-only render**:
An export with no source video—alpha timeline length and frame rate come from the **Drive log** (and config), for compositing later in an NLE.
_Avoid_: transparent-only export (doesn’t say “no input video”)

## Relationships

- A **Drive log** is sampled along the **Video timeline** to produce an **Overlay**
- Each **PID** in the drive log maps to at most one **Canonical field** via the import map; overlay components bind to **Canonical fields** only
- **Alignment** is achieved by choosing a **Telemetry offset**
- A **Calibration event** can be used to infer a **Telemetry offset**
- A **Preview** is used to validate **Alignment** before a full export
- A **Composited render** requires a video file and a **Drive log**; an **Overlay-only render** requires only a **Drive log**

## Example dialogue

> **Dev:** "The RPM dial lags the engine sound in the dashcam clip—do I nudge **Telemetry offset** up or down?"
> **Domain expert:** "Line up **GPS Speed** with when the car visibly starts rolling in the video—that **Calibration event** is your anchor."

## Flagged ambiguities

- “sync” vs “align” — resolved: use **Alignment** for the mapping; use **Telemetry offset** for the constant-shift knob.
- Drone-specific concepts (RC sticks, satellites, distance-to-home) — resolved: out of scope for this fork.
- **Drive log** vs reusing **Telemetry log** in code — pending: may keep `time_s` / `TelemetryData` internally while user-facing language uses **Drive log**.
- Export modes — resolved: support both **Composited render** (video + CSV) and **Overlay-only render** (CSV-driven timeline).
- **Log time** selection — resolved: auto-detect (GPS Time → Device Time → first parseable datetime column), overridable in config/CLI; all renders use normalized `time_s`.
- CSV columns → overlay fields — resolved: **canonical map** at import; unmapped columns are ignored unless the user adds them to a custom map.
- Extending the **Column map** — resolved: built-in Torque dictionary in-repo; user overrides in overlay YAML (`drive_log.map`); Streamlit import flow lists unmapped headers and exports a YAML snippet (**D**).
- Dial/gauge configuration — resolved: **Layout profile** expands to a full `components` list; users fork or override profiles rather than using the legacy fixed trio.
- Profile resolution — resolved: **Profile merge** — load `profiles/{name}.yaml`, then deep-merge user `components`, `drive_log`, and `theme` overrides.
- v1 **Layout profiles** shipped — resolved: `minimal` (value card, no dials), `driver` (speed + RPM + coolant dials + compact card), `track-day` (adds throttle, boost, oil temp, gear when mapped).
- Legacy drone code — resolved: delete outright (DJI import, RC sticks, drone field aliases, legacy `gauges` trio, duplicate packages); single Torque-oriented package and CLI.
- Python package — resolved: `torque_overlay` with CLI entrypoint `torque-overlay` (replaces `flightframe` / `opendronelog_overlay`).
- Built-in **Column map** (v1) — resolved: common Torque defaults (profile PIDs plus typical log columns: log time sources, GPS/geo, bearing, intake/MAF/fuel trim/voltage, etc.); not an exhaustive PID encyclopedia.
- Configuration UX — resolved: Streamlit-first (upload drive log + video, profile picker, unmapped-column UI, preview, export YAML); CLI for batch/automation and headless render.
- Units on dials — resolved: **as logged** from Torque CSV / column map metadata; no global metric/imperial conversion in v1.
- **Alignment** in UI — resolved: scrub video to a **Calibration event**, suggest offset (e.g. first non-zero GPS speed), fine-tune with offset control, persist `telemetry_offset_s` in exported YAML for CLI renders.
- **Overlay-only** timing — resolved: duration from log `time_s` (+ pad); FPS inferred from median row Δt with Streamlit/config override (e.g. 24/30/60).
- SRT export — resolved: supported; optional in Streamlit (off by default); subtitles use value-card canonical fields, not dial-only channels.
- v1 **Overlay component** types — resolved: `value_card`, `dial_gauge`, and `compass` (bearing when mapped); no `rc_sticks` or `sparkline` in v1 profiles.
- First implementation slice — resolved: vertical tracer (Torque CSV import + `driver` profile + composited render end-to-end for one sample log).
- Sample **Drive log** for dev/CI — resolved: synthetic CSV in-repo for tests; real Torque export for manual validation when available.
- Tracer composited test video — resolved: synthetic short clip matched to synthetic CSV for CI; swap in user-provided matched video + CSV when available.
- Architecture record — resolved: `docs/adr/0001-torque-only-fork.md` documents the Torque-only fork before implementation.

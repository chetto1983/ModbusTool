# Changelog

Notable changes to ModbusTool, newest first. Each section is also the text of its
[GitHub release](https://github.com/chetto1983/ModbusTool/releases): the Release workflow
publishes the section whose heading matches the pushed `vX.Y.Z` tag. The full history is in git.

## v3.6.3 — 2026-12-29

Security maintenance release: Tauri 2.13 with glib 0.22, closing the glib
Dependabot alert, and the matching @tauri-apps packages. No functional changes.

## v3.6.2 — 2026-12-29

Security and dependency maintenance: cross-spawn, glob and css-what fixes,
TypeScript 7, Svelte and Tauri tooling updates. No functional changes.

## v3.6.1 — 2026-12-21

Security maintenance release: updated Rust dependencies flagged by cargo-audit
(serde_json, url, cookie and serde), no functional changes.

## v3.6.0 — 2026-11-11

Unit 255 for the slave, the unit most Modbus TCP devices answer as.

### Changed

- The slave's unit list, simulations and project files accept unit ids up to 255 (they stopped at
  247). On serial lines 248..255 are reserved by the Modbus specification, so a serial master may
  not address them.

## v3.5.0 — 2026-11-06

Import a device's register map as a dashboard, and record a dashboard's values to file.

### Added

- Register maps: a CSV with the name, table, address and type of each register (and optionally
  byte order, units, decimals and scaling) becomes a dashboard with a table panel that reads them
  all. A table exports the same format. A file with one invalid row is refused whole, with its
  line. Addresses are protocol addresses from 0; the 40001 notation is refused with the reason.
- Recording: Record writes the dashboard's values, scaled, to a CSV file a day in
  `Documents/ModbusTool/recordings` (or `~/ModbusTool/recordings` where there is no Documents
  folder): a local time column, then one column per variable with its units. A row is written for
  each reading, so the recording goes on while the window is hidden; without readings no rows are
  written, and the gap shows in the time column.

## v3.4.0 — 2026-11-06

A colour for every dashboard variable, from the theme or picked freely, and the end-to-end tests
now run on every change, on Linux and Windows.

### Added

- A colour for each dashboard variable: trend line, bar and lamp. Pick one of five theme colours
  that follow the light and dark themes, or any custom colour with a colour picker
  (color-picker-svelte). Without one, the automatic colours stay as before.

### Fixed

- Linux: with the C locale (`LANG=C.UTF-8`, common on WSL2, containers and cloud VMs) the window
  stayed empty, because the webview reported the language "C" and the chart library refused it.
  The webview now gets English when the locale names no language; any other language is kept.
- Dashboards on Modbus TCP or UDP: a block of more than 123 neighbouring registers (3.3.1) was
  refused by the master, so its values never updated. Blocks now stop at 123 registers on TCP/UDP
  and at 125 on the other links, like the polls.

### Changed

- The end-to-end tests against an independent Modbus server run in CI on Linux and Windows. On
  Windows they cover TCP, UDP and RTU over TCP; the serial checks need socat, which Windows lacks.

## v3.3.1 — 2026-11-06

Dashboards read neighbouring variables in one request, far less traffic on the device.

### Changed

- Dashboard variables next to each other (same unit, table and period) are read in one request,
  up to 125 registers or 2000 bits. 20 neighbouring registers read every 200 ms now take 5
  requests a second instead of 100. Addresses that no panel asks for are never read.

### Security

- Development tooling: minimatch raised to 11.0.5 for Stryker and the E2E driver
  (GHSA-g3hv-75wg-m249). The app as shipped had no known vulnerabilities.

## v3.3.0 — 2026-11-06

Dashboards untied from the master's polls: every panel reads its own variables, scaled as SCADA
tags are, and trends choose how their samples are joined.

### Added

- Dashboard trends choose how samples are joined: steps (held value), straight lines or a smooth
  curve. New trends use straight lines; trends saved by 3.2.0 keep their steps.

- Scaling as SCADA tags do it: a variable maps a raw range to an engineering range
  (e.g. 0..27648 to 0..100 %), optionally kept to that range. Every panel shows engineering values,
  and command panels write them back raw, so a setpoint is typed in its own units.

- Gauges drawn with svelte-gauge: a 240° dial with the warning and alarm zones on the arc and the
  range at its ends.

### Fixed

- Zooming a trend by dragging over it no longer jumps back at the next sample: the window holds
  until "Reset zoom", a double click, or until it falls out of the history.

### Changed

- The value panel's scale and offset are replaced by the scaling of its variable; projects that
  used them are converted.
- Dashboards read their own variables and no longer depend on the master's polls. Each panel
  element sets its unit, table, address, type and byte order. The variables are read while the
  master is connected, at a period set for each dashboard. Command panels show the state read
  back from the address they write, or from another variable.
- Projects saved by 3.2.0 are converted when opened: each value taken from a poll becomes the
  variable that poll read.
- The value panel's "Unit" field is now "Unit of measure", so it cannot be confused with the
  Modbus unit id.

## v3.2.0 — 2026-11-06

Dashboards: a mini-SCADA view, Grafana style, with panels that show what the master's polls read
and write values through the master.

### Added

- Dashboard view: several named dashboards, saved in the project file. In edit mode panels are
  added, dragged by their title and resized on a 12-column grid.
- Panels: trend, value (unit, scale, decimals, warning and alarm colours, optional gauge), bars,
  lamp, button (with optional confirmation), switch, selector (options that write their value)
  and number input (a setpoint with optional min and max).
- Writes are disabled while the master is not connected; a failed write shows a notice.

## v3.1.2 — 2026-11-06

Windows: the language menu now changes the interface language, and the app talks to its backend
without the Content Security Policy errors.

### Fixed

- Windows: changing the language had no effect (the choice was saved but the texts stayed in
  English, also after a restart): the build held two copies of the translation runtime.
- Windows: every call to the backend first failed on the Content Security Policy (the IPC channel
  `http://ipc.localhost` was not allowed) and was retried through a slower fallback.

## v3.1.1 — 2026-11-06

Readable drop-down lists on Windows, and unexpected errors shown instead of passing silently. The
first version that 3.1.0 can install by itself.

### Added

- Unexpected errors are shown as a notice instead of passing silently.

### Fixed

- Windows: the open list of every drop-down was white with light text in the dark theme, so
  options were hard to read.

## v3.1.0 — 2026-11-06

Interface in Italian, editors in a dialog, a trend that shows polled values as they are, and the
first version that can update itself. Install it by hand once: 3.0.0 has no updater.

### Added

- Updates: at the first start ModbusTool asks whether to check GitHub for new versions (at start
  and every 6 hours); *Updates* in the sidebar changes that and checks on demand. A new version
  is offered with its notes and installed only on *Install and restart*, after stopping the
  master and the slave. Updates are verified with the project's update key (MSI, .deb, AppImage).
- Interface in English and Italian, chosen in the sidebar and remembered; the first start
  follows the system language. Other languages need only a messages file.

### Changed

- Trend: values are drawn as steps (a polled value holds until the next sample), so square waves
  no longer look like triangles; time window 10 s to 10 min; 24-hour time axis. Each series keeps
  the last 10 minutes instead of the last 600 samples.
- The Connection (master) and Listener (slave) panels fold away by clicking their title.
- Polls and simulation generators are edited in a dialog with Save and Cancel; the sidebar keeps
  a compact list. A running poll restarts once on save, only if what it reads changed.

### Fixed

- Float64 values are shown exactly; the largest ones showed as Infinity.
- Master: the poll editor no longer spills out of the Polls panel when the sidebar is short;
  the sidebar scrolls instead.

## v3.0.0 — 2026-11-05

A rewrite of the C# WinForms tool as one Tauri desktop app for both roles, on Windows and Linux.
Nothing is shared with v2: projects and settings do not carry over, the CSV export of v2 can
be imported.

### New

- Master and slave in one window, over Modbus TCP, UDP, RTU over TCP, RTU serial and ASCII serial.
- Several polls at the same time, each with its own unit, function, range and interval, with
  statistics (requests, errors, timeouts, response time); timeout and retries.
- Slave with several unit ids, broadcast writes, response delay and value generators (sine,
  ramp, random, square).
- Data types UInt16 to Float64 and ASCII with byte orders ABCD, CDAB, BADC, DCBA; labels per
  register.
- Traffic monitor frame by frame with decoded descriptions and CSV export; live trend chart.
- Projects saved as JSON; dark and light theme in the Aura design system.
- Windows installer as an MSI; Linux as .deb and AppImage.

### Known limits

- Over TCP/UDP a read is limited to 123 registers and the slave accepts writes of up to 121
  (the protocol allows 125 and 123): the rmodbus codec caps frames at 255 bytes.
- No FC22/FC23, no device identification (FC 0x2B), no parity mark/space or 1.5 stop bits.
- No macOS installer: build from source with `npx tauri build`.

### Licensing

- MIT, replacing the Apache-2.0 license of the C# code, which v3 does not contain.

# Changelog

All notable changes to Luna SCADA are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.17] - 2026-12-06

### Fixed

- The tray icon shows the Luna SCADA logo again instead of an empty icon. The installed application looked for the icon in a temporary folder and for the embedded icon under the wrong resource ID.

---

## [1.0.16] - 2026-12-06

### Changed

- Anonymous usage statistics are always sent. The statistics section is removed from the settings page, and an opt-out saved by an earlier version no longer applies. Tag names, addresses, values, IP addresses, file paths, user names and license keys are still never sent.

---

## [1.0.15] - 2026-12-06

### Fixed

- **Installed copies always run in production mode.** On a computer with a machine-wide `ASPNETCORE_ENVIRONMENT=Development`, the installed application ran in development mode: usage statistics were not sent and the HTTPS checks were off. The fix in 1.0.14 looked for the installation in the wrong folder and had no effect.
- Usage statistics follow only the setting on the settings page; the "No statistics are sent in Development mode" notice is gone.

---

## [1.0.14] - 2026-12-06

### Added

- **Update check**: Luna SCADA announces new versions and shows when the installed version is no longer supported.
- **Anonymous usage statistics**: which pages are used, session length, version, operating system and unexpected errors. Tag names, addresses, values, IP addresses, file paths, user names and license keys are never sent. Turn it off in the settings; turning it off deletes what was collected.
- **IEC 60870-5-104 control**: breakers and disconnectors are operated through a separate command point, command feedback is confirmed from the feedback tag, and logic programs work with IEC 104 end to end.
- **Modbus register maps** can be exported and imported as CSV, and one address can be read from a running device on demand.
- **Database snapshots**: scheduled, verified with an integrity check, with an optional off-device copy.
- **Full disk protection**: disk writes pause and an alarm is raised when the data volume is almost full.
- **Audit log** now covers sign-ins, users, alarm definitions, configuration, backups and every export.
- Alarm SMS are sent from a separate queue with a short timeout and retries.
- Last known tag values are kept across restarts.

### Changed

- A redesigned interface with one consistent industrial look, HMI symbols redrawn in the ISA-101 style and a focused operator sign-in page.
- HMI elements whose tags are not Good are dimmed, with the reason shown.
- Alarm definitions act as per-point overrides of the tag limits, and shelving suppresses recurrences.
- Authenticator codes are single use, and every API endpoint requires authentication by default.
- A redesigned core configuration page.

### Fixed

- The IEC 104 link stays up when a station confirms interrogation or clock synchronisation.
- MQTT keeps reconnecting after the broker drops the connection.
- Field writes are safe to retry, and device I/O is serialized.
- The tray icon no longer crashes when `logo.ico` is missing.

---

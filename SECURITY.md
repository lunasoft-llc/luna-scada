# Security policy

## Supported versions

Only the [latest release](https://github.com/lunasoft-llc/luna-scada/releases/latest) receives security fixes. Installed copies check for updates and announce new versions.

## Reporting a vulnerability

Please do not open a public issue for a security problem. Report it privately through [GitHub security advisories](https://github.com/lunasoft-llc/luna-scada/security/advisories/new) or by email to info@lunasoft.az.

Include the version, how Luna SCADA is deployed (standalone, node or master; SQLite or PostgreSQL) and the steps to reproduce. Never send passwords, license keys or connection strings.

## Deployment guidance

Luna SCADA is not a safety system and must not be exposed to the internet directly:

- Put controllers and field buses on an OT network and allow only the configured controller addresses and ports.
- Expose the web interface only over HTTPS, and keep the database, LunaLink, Modbus and OPC UA ports off untrusted networks.
- Use a VPN with individual accounts and multi-factor authentication for remote access.

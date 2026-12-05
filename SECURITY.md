# Security policy

## Supported versions

Only the [latest release](https://github.com/lunasoft-llc/luna-erp/releases/latest) receives security fixes.

## Reporting a vulnerability

Please do not open a public issue for a security problem. Report it privately through [GitHub security advisories](https://github.com/lunasoft-llc/luna-erp/security/advisories/new) or by email to info@lunasoft.az.

Include the version, the mode (Standalone, Server or Client), the database (SQLite or PostgreSQL) and the steps to reproduce. Never send passwords, license keys, connection strings or customer data.

## Deployment guidance

- Expose the server only on the local network, over HTTPS with a certificate that every client trusts. Do not publish it to the internet directly.
- Use a VPN with individual accounts for remote access.
- Keep the data folder (`%ProgramData%\LUNASOFT.AZ\ERP`) closed to ordinary users, as the installer sets it up, and keep backups on another device.

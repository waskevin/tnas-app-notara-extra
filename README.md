# Notara for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/DnzzL/notara
- Image: `ghcr.io/dnzzl/notara:0.4.1`
- Container port: 3000
- Required runtime variable: `BETTER_AUTH_SECRET` (generate locally; never commit it)
- Persistent data: `/data` in the `notara-data` volume
- The first browser visit creates the initial account; no default password is included
- Real NAS evidence: `publish/extra100-notara-runtime-20261203.json`
- Submission status: offline_only_not_submitted
- App IDs: `notara-extra-tnas`, `notara-extra-tnas-arm64`
- Package version: `1.0.1`

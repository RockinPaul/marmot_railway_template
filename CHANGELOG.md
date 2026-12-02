# Changelog

## 2026-12-02 — Marmot 0.14.0

- `MARMOT_VERSION` 0.13.0 → 0.14.0 (`ghcr.io/marmotdata/marmot:0.14.0`). The entrypoint is unchanged.
- **Security fixes:** changing your own password now requires `current_password`, so a stolen session token cannot be turned into a permanent account takeover; a password an admin sets for another user forces a new one at that user's next sign-in (0.14.0). Plugin runs no longer store decrypted connection secrets, callers without `ingestion:manage` see only the shared settings, and secrets already stored in run configs are masked at start-up (0.13.1).
- Lineage follows the OpenLineage spec (events, naming, facets, column lineage), and runs record why they failed. Migrations 000084 and 000085 run on the first start.
- The first-boot bootstrap still works without the old password: Marmot's migration seeds `admin:admin` with a forced password change, and a forced change is exempt from the new `current_password` rule.
- The core plugin set is unchanged in size: 71 plugins, 1,765,128 KiB on a fresh linux/amd64 start, below the 5 GiB volume.

### Upgrading an existing deployment

Nothing to change. The admin password, the encryption seed and everything in Postgres carry over. Scripts that call `POST /api/v1/users/update-password` for their own account must now send `current_password`. The first start after the update re-downloads the plugin cache (about 1.7 GiB), because the entrypoint clears it whenever the Marmot version changes.

Verified locally with the template's Dockerfile, entrypoint and a Postgres 18 database: a 0.13.0 deployment with an asset upgraded in place (migrations 000084–000085), the bootstrap took the 401 skip path, `admin:admin` stayed rejected, the generated password signed in and the asset was still there. A voluntary password change without `current_password` answered 400 and with it 200, and after a restart the rotated password was kept and the template's value rejected. A fresh 0.14.0 boot replaced `admin:admin` on first boot. `python3 -m unittest test_bootstrap.py` passes (3 tests).

## 2026-10-16 — Marmot 0.11.1

- `MARMOT_VERSION` 0.11.0 → 0.11.1 (`ghcr.io/marmotdata/marmot:0.11.1`).
- **Security fix: SQL injection through data product rules.** 0.11.0 pasted a rule's metadata field name straight into SQL. Reproduced locally through `POST /api/v1/products/rule-preview` as a signed-in user: a field containing a quote returned the raw Postgres syntax error, and a crafted field turned the rule into one that matched every asset. On 0.11.1 both return an empty match and no database error. The same fix covers label keys in metrics and enrichment queries.
- Also security-related in this release: webhook lookups are scoped to the team, webhook delivery is restricted and no longer follows redirects, and documentation images load through the authenticated API.
- No database migrations, configuration changes or new variables. The core plugin set is the same as 0.11.0.

### Upgrading an existing deployment

Nothing to change. The admin password, the encryption seed and everything in Postgres carry over. Verified locally with the template's entrypoint and variables: a 0.11.0 deployment with two assets upgraded in place, the bootstrap pass kept the existing password, the old login worked and both assets were still there. A fresh 0.11.1 deploy replaces `admin:admin` on first boot as before.

The first start after the update is slow again, like the very first deploy: the entrypoint clears the plugin cache whenever the Marmot version changes and the server downloads its core plugins (about 1.5 GB) from `ghcr.io` once more. 0.11.1 pins the same plugin versions as 0.11.0, so this download is not strictly needed this time, but the entrypoint cannot tell.

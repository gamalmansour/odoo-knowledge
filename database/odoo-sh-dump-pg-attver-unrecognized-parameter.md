# Odoo.sh PostgreSQL Dump Restore Fails on Standard PostgreSQL with `ERROR: unrecognized parameter "pg_attver"`

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | database                                   |
| Odoo Versions | All (verified 19 on PostgreSQL 18.3)       |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-03                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `database`, `postgresql`, `odoo-sh`, `backup`, `restore`, `pg_attver`, `psql`

---

## Problem

When restoring a `dump.sql` downloaded from **Odoo.sh** (including `_test_nofs.zip` or production backups) into a local standard PostgreSQL instance (e.g., Homebrew PostgreSQL 16/17/18 on macOS or stock Ubuntu PostgreSQL), `psql` immediately fails with:

```text
ERROR:  unrecognized parameter "pg_attver"
```

If `-v ON_ERROR_STOP=1` is passed, the restore aborts after the very first table (leaving a broken 1-table database). Without `ON_ERROR_STOP=1`, thousands of `ERROR: unrecognized parameter "pg_attver"` errors spam stderr (~12,000+ lines on a production Odoo 19 database), making it hard to spot real restore failures.

## Root Cause

Odoo.sh runs a custom-patched PostgreSQL server that attaches an internal column option `pg_attver=<integer>` (used by Odoo.sh's schema/upgrade tooling) via:

```sql
ALTER TABLE ONLY public.ir_model_data ALTER COLUMN id SET (pg_attver=12336603071136);
```

Stock PostgreSQL (macOS Homebrew, Debian/Ubuntu packages, Docker official `postgres` images) does not implement the `pg_attver` column storage parameter and rejects every `ALTER TABLE ... SET (pg_attver=...)` statement.

## Solution ✅

Strip ONLY the exact `ALTER TABLE ONLY ... ALTER COLUMN ... SET (pg_attver=<digits>);` DDL lines while streaming `dump.sql` into `psql`, keeping `-v ON_ERROR_STOP=1` enabled so any genuine restore error still halts immediately:

```bash
set -euo pipefail
PG_BIN="/opt/homebrew/Cellar/postgresql@18/18.3/bin"
ZIP_PATH="/path/to/odoo_sh_backup_test_nofs.zip"

# 1. Verify no pg_attver line bundles other valid column options (should output 0)
unzip -p "$ZIP_PATH" dump.sql | grep "pg_attver" \
  | grep -vE '^ALTER TABLE ONLY .* ALTER COLUMN .* SET \(pg_attver=[0-9]+\);$' | wc -l

# 2. Drop & recreate target DB with standard Odoo encoding/locale
"$PG_BIN/dropdb" -h localhost -p 5433 -U odoo --if-exists <db>
"$PG_BIN/createdb" -h localhost -p 5433 -U odoo -T template0 -E UTF8 \
  --lc-collate=C --lc-ctype=en_US.UTF-8 -O odoo <db>

# 3. Stream dump.sql filtering out pg_attver DDL lines with strict error stopping
unzip -p "$ZIP_PATH" dump.sql \
  | LC_ALL=C grep -vE '^ALTER TABLE ONLY .* ALTER COLUMN .* SET \(pg_attver=[0-9]+\);$' \
  | "$PG_BIN/psql" -h localhost -p 5433 -U odoo -d <db> -v ON_ERROR_STOP=1 --quiet
```

After restoring a local developer copy, always regenerate `database.uuid` and `database.secret`, verify `database.is_neutralized = true` (or run `odoo-bin neutralize`), and check if any local custom module version in `__manifest__.py` is ahead of `ir_module_module.latest_version` (requiring `-u <module>` before starting Odoo).

## ⚠️ Pitfalls

- **Never use broad `grep -v "pg_attver"` without anchoring the full DDL line:** An unanchored pattern could accidentally drop a `COPY` data row (e.g., a mail message, log, or KB note mentioning `pg_attver`). Always anchor to `^ALTER TABLE ONLY .* ALTER COLUMN .* SET \(pg_attver=[0-9]+\);$`.
- **Use `LC_ALL=C` with `grep` on macOS (BSD grep):** UTF-8 / binary byte sequences inside large SQL dumps can slow down or error in BSD `grep` unless `LC_ALL=C` is set.
- **Always use `set -euo pipefail` with piped restores:** Without `pipefail`, a failed `psql` earlier in the pipeline can still exit 0 if followed by another command, silently leaving a 1-table database.
- **PostgreSQL `\restrict` meta-command (CVE-2025-8714):** Recent Odoo.sh dumps also start with `\restrict <token>` and end with `\unrestrict <token>`. Ensure `PG_BIN` points to `psql` 16.10+ / 17.6+ / 18+ so `\restrict` is supported natively.

## Verification

```bash
# Confirm zero stderr lines from psql, full table count, and clean Odoo registry load
"$PG_BIN/psql" -h localhost -p 5433 -U odoo -d <db> -c \
  "SELECT pg_size_pretty(pg_database_size('<db>')) AS size,
          (SELECT count(*) FROM information_schema.tables WHERE table_schema='public') AS tables;"
```

## References

- Related file: `setup/odoo19-cli-db-load-nofs-filestore-and-admin-reset.md`
- Related file: `setup/neutralized-test-backup-in-production-reactivate-crons-from-source-defaults.md`

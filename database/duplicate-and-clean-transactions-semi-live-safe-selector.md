# Online Duplicate to Clean Semi-Live DB & Expose Selector Safely Without Database Manager

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | database                                   |
| Odoo Versions | 16, 17, 18, 19                             |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2026-12-17                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `database`, `duplicate`, `semi-live`, `clean-transactions`, `ir_sequence`, `dbfilter`, `nginx`, `selector`

---

## Problem

When transitioning an Odoo client from a configured `test` database to a clean `semi_live` (or `production`) database:
1. Creating a fresh DB and manually importing master data risks losing subtle configurations (`company_dependent` JSONB accounting properties in v18+, `stock.rule`/`routes`, `mrp.bom`, custom views, user ACLs, journal/tax mappings).
2. Duplicating the DB via `createdb -T` fails or disconnects active users on `test`, and naive SQL deletion fails on `RESTRICT` foreign keys (`account_partial_reconcile`) or leaves behind PostgreSQL `ir_sequence_*` counters, duplicate `database.uuid`, or orphaned chatter/attachments.
3. Exposing both `test` and `semi_live` on the same port requires `list_db = True`, which re-exposes destructive `/web/database/manager`, `/backup`, `/drop`, `/create`, and `/xmlrpc/2/db` endpoints if Nginx is not configured selectively.

## Root Cause

- `createdb -T source target` requires zero active connections on `source`, whereas `pg_dump source | psql -d target` runs online without locking live users.
- In Odoo, `ir.sequence` records with `implementation = 'standard'` read from underlying PostgreSQL sequences (`ir_sequence_001`, etc.) rather than `ir_sequence.number_next`, so updating only `number_next = 1` does NOT reset standard sequences.
- Odoo's `Database.selector` controller (`/web/database/selector`) renders `database_manager.qweb.html` with `manage=False` (read-only list of DBs matching `dbfilter`), completely separate from `/web/database/manager` and destructive POST routes.

## Solution ✅

### 1. Online Duplicate (Zero Downtime on Source DB) + Filestore Copy

```bash
su - postgres -c "createdb -O odoo18 semi_live"
su - postgres -c "pg_dump test | psql -v ON_ERROR_STOP=1 -q -d semi_live"
cp -a /var/lib/odoo18/filestore/test /var/lib/odoo18/filestore/semi_live
chown -R odoo18:odoo18 /var/lib/odoo18/filestore/semi_live
```

### 2. Transactional Cleanup & Sequence Reset on `semi_live` (Single ACID Transaction)

Always inspect `pg_stat_user_tables` first to include custom/third-party transactional tables (e.g., `cheque_cheque`, `account_asset_asset`, `stock_landed_cost`). Delete in FK-safe order (`account_partial_reconcile` first due to `RESTRICT`), clean chatter/attachments only for transactional models (preserving product images & company logos), reset BOTH `ir_sequence.number_next` and PostgreSQL `ir_sequence_*` sequences, and regenerate `database.uuid`:

```sql
BEGIN;
DELETE FROM account_partial_reconcile;
DELETE FROM account_full_reconcile;
DELETE FROM account_bank_statement_line;
DELETE FROM account_bank_statement;
DELETE FROM account_payment;
UPDATE res_company SET account_opening_move_id = NULL;
DELETE FROM stock_valuation_adjustment_lines;
DELETE FROM stock_landed_cost_lines;
DELETE FROM stock_landed_cost;
DELETE FROM stock_valuation_layer;
DELETE FROM account_analytic_line;
DELETE FROM account_move_line;
DELETE FROM account_move;
DELETE FROM mrp_workcenter_productivity;
DELETE FROM mrp_workorder;
DELETE FROM mrp_production;
DELETE FROM stock_scrap;
DELETE FROM stock_move_line;
DELETE FROM stock_move;
DELETE FROM stock_picking;
DELETE FROM stock_quant;
DELETE FROM stock_lot;
DELETE FROM procurement_group;
DELETE FROM sale_order_line;
DELETE FROM sale_order;
DELETE FROM purchase_order_line;
DELETE FROM purchase_order;
-- Clean transactional chatter/activities/attachments & mail queue
DELETE FROM mail_mail;
DELETE FROM bus_bus;
-- Reset BOTH no_gap and standard PostgreSQL sequences
UPDATE ir_sequence SET number_next = 1;
UPDATE ir_sequence_date_range SET number_next = 1;
DO $$
DECLARE seq_rec record;
BEGIN
  FOR seq_rec IN
    SELECT sequencename FROM pg_sequences
     WHERE schemaname = 'public' AND sequencename LIKE 'ir_sequence_%'
  LOOP
    EXECUTE format('SELECT setval(%L, 1, false)', seq_rec.sequencename);
  END LOOP;
END $$;
-- Distinct UUID for the cloned DB
UPDATE ir_config_parameter SET value = gen_random_uuid()::text WHERE key = 'database.uuid';
COMMIT;
```

### 3. Expose Selector Safely While Blocking Database Manager & XML-RPC DB

In `/etc/odoo18.conf`:
```ini
list_db = True
dbfilter = ^(test|semi_live)$
```

In Nginx (`/etc/nginx/sites-available/odoo18`):
```nginx
location = /web/database/selector {
    proxy_pass http://odoo18_backend;
    proxy_redirect off;
    proxy_set_header X-Forwarded-Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Real-IP $remote_addr;
    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";
}

location ~* ^/web/database/ {
    return 403;
}

location ~* ^/xmlrpc/2/db {
    return 403;
}
```

## ⚠️ Pitfalls

- **Forgetting `filestore` copy:** Causes 500 `FileNotFoundError` white screen on web assets (see `setup/cloned-db-template-missing-filestore-white-screen.md`).
- **Missing third-party transactional tables:** Always query `pg_stat_user_tables` first (e.g., `cheque_cheque`, `account_asset_asset`, `hr_attendance`) so no stale entries remain linked to deleted moves.
- **Not resetting PostgreSQL `ir_sequence_*` sequences:** Updating only `ir_sequence.number_next = 1` leaves standard sequences continuing from their old numbers.
- **Not regenerating `database.uuid`:** Both databases share the same UUID, causing collisions in IAP, enterprise registration, or external webhooks.
- **Opening `list_db = True` without Nginx `location = /web/database/selector`:** Exposes `/web/database/manager` and `/web/database/backup` to the public internet.

## Verification

```bash
# Selector lists ONLY test and semi_live
curl -s http://<host>:8069/web/database/selector | grep -oE '/odoo\?db=[a-zA-Z0-9_]+'
# Destructive routes must return 403
curl -s -o /dev/null -w "%{http_code}\n" http://<host>:8069/web/database/manager
curl -s -o /dev/null -w "%{http_code}\n" http://<host>:8069/xmlrpc/2/db
```

## References

- Related file: `setup/cloned-db-template-missing-filestore-white-screen.md`
- Related file: `deployment/odoo-18-production-ubuntu-setup-with-nginx-and-systemd.md`

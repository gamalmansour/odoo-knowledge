# Headless `rclone authorize "drive"` Unpadded Base64 Scope Pitfall & Encrypted GFS PostgreSQL Backup to Google Drive

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | deployment                                 |
| Odoo Versions | All                                        |
| Severity      | 🟡 Medium                                  |
| Last Verified | 2027-01-01                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `rclone`, `google-drive`, `postgresql`, `backup`, `gfs`, `encryption`, `smtp`, `cloudflare-email-routing`

---

## Problem

> When configuring off-site encrypted PostgreSQL backups from a headless Ubuntu production server to Google Drive with restricted `drive.file` OAuth scope via `rclone authorize`, passing a standard padded Base64 JSON blob (`{"scope":"drive.file"}` → `eyJzY29wZSI6ImRyaXZlLmZpbGUifQ==`) fails immediately on modern `rclone` (v1.76+):

```
Error: decode simple map: illegal base64 data at input byte 30
```

Additionally, three common production backup pitfalls occur when wiring off-site Drive backups and email alerts:
1. Using default full `drive` scope exposes the entire personal/company Google Drive to a compromised server.
2. Pruning Google Drive files with `rclone deletefile` without `--drive-use-trash=false` silently fills Google Drive Trash instead of freeing quota.
3. Relying on date-based pruning (`find -mtime +7` or `--min-age 7d`) deletes the last remaining good backups if `cron` or Postgres stalls for >7 days.

## Root Cause

1. **`rclone authorize` uses Go `base64.RawURLEncoding` (unpadded):** Trailing `=` padding characters trigger `decode simple map: illegal base64 data`. Also, `rclone authorize` returns a base64-encoded wrapper JSON (`{"client_id":"","client_secret":"","token":"{...}"}`) whose inner `token` JSON string must be extracted into `rclone.conf` for older server `rclone` binaries (e.g., Ubuntu 24.04 `rclone v1.60.1`).
2. **Cloudflare Email Routing is receive/forward-only:** Domains with `route*.mx.cloudflare.net` MX records cannot send outbound SMTP directly; an authenticated outbound SMTP relay (e.g., Gmail App Password on port `587` STARTTLS or transactional SMTP like Resend/Brevo) is required for backup alerts.

## Solution ✅

### 1. Authorize Google Drive on a Browser Machine with `drive.file` Narrow Scope (Unpadded Base64)

```bash
# Unpadded RawURL base64 of {"scope":"drive.file"} = eyJzY29wZSI6ImRyaXZlLmZpbGUifQ
rclone authorize "drive" "eyJzY29wZSI6ImRyaXZlLmZpbGUifQ"
```

Extract the inner `token` field from the returned base64 wrapper into `/root/.config/rclone/rclone.conf` (`chmod 600`):

```ini
[gdrive_sv]
type = drive
scope = drive.file
token = {"access_token":"...","token_type":"Bearer","refresh_token":"...","expiry":"..."}
team_drive =
```

### 2. Encrypt Client-Side, Self-Verify, Sync GFS Tiers (`7 daily / 3 weekly / 3 monthly`), and Count-Based Prune

```bash
# Dump + gzip + AES-256-CBC (PBKDF2 200k) before anything leaves the server
docker exec "$PG_CONTAINER" pg_dump -U "$PG_USER" -d "$PG_DB" \
  | gzip -9 \
  | openssl enc -aes-256-cbc -pbkdf2 -iter 200000 -salt -pass env:BACKUP_KEY -out "$OUT_FILE"

# Self-verify ciphertext decrypts cleanly to valid gzip
openssl enc -d -aes-256-cbc -pbkdf2 -iter 200000 -pass env:BACKUP_KEY -in "$OUT_FILE" | gzip -t

# Permanent count-based prune (never accumulates in Google Drive Trash, never wipes last good copies)
rclone --config /root/.config/rclone/rclone.conf deletefile --drive-use-trash=false \
  "gdrive_sv:SecretVoice_PG_Backups/${TIER}/${OLD_FILE}"
```

### 3. Schedule Daily Backup + Weekly Isolated Restore Drill + Email Alerts (`/etc/cron.d/`)

```cron
0 1 * * * root /opt/secretvoice/scripts/backup_pg.sh >> /var/log/secret-voice-backup.log 2>&1
30 2 * * 0 root /opt/secretvoice/scripts/backup_pg.sh --restore-drill >> /var/log/secret-voice-backup.log 2>&1
```

## ⚠️ Pitfalls

- **Never use `==` padding in `rclone authorize` config blobs:** Always strip trailing `=` (`base64.urlsafe_b64encode(...).rstrip(b'=')`).
- **Always store encryption passphrases (`SV_ENCRYPTION_KEY`) outside BOTH the server and Google Drive:** Keep a copy in an external password manager; otherwise an encrypted off-site backup cannot be decrypted after server loss.
- **Keep `rclone.conf` and scripts `root:root` (`600` / `700`):** `scp`/`rsync` from macOS can leave numeric UID `501:staff` ownership on Linux hosts unless explicitly `chown root:root`.
- **Check `dig +short MX <domain>` before promising domain-native SMTP:** Cloudflare Email Routing (`route*.mx.cloudflare.net`) forwards inbound mail only; verify VPS outbound port `587` (`openssl s_client -starttls smtp -connect smtp.gmail.com:587`) before configuring SMTP alerts.

## Verification

```bash
# 1. Confirm drive.file isolation — root listing must show ONLY the backup folder
rclone --config /root/.config/rclone/rclone.conf lsd gdrive_sv:

# 2. Confirm encrypted files in daily/weekly/monthly
rclone --config /root/.config/rclone/rclone.conf lsl gdrive_sv:SecretVoice_PG_Backups

# 3. Run live isolated restore drill & SMTP email check
/opt/secretvoice/scripts/backup_pg.sh --restore-drill
/opt/secretvoice/scripts/backup_pg.sh --test-email
```

## References

- `odoo stander v2/scripts/backup_pg.sh`
- `odoo stander v2/scripts/backup_notify_email.py`
- `odoo stander v2/tests/test_backup_gfs_and_email.py`

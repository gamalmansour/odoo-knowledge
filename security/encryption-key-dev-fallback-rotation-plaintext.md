# Encryption-at-Rest Key: Silent Public Dev Key, No Rotation, Plaintext Passthrough

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | security                                   |
| Odoo Versions | All (external services storing Odoo API keys) |
| Severity      | 🟡 Medium (🔴 if the dev key is ever active on a server) |
| Last Verified | 2026-12-18                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `security`, `encryption`, `fernet`, `key-rotation`, `api-key`, `least-privilege`

---

## Problem

Customer Odoo API keys are encrypted at rest with Fernet, but:
1. A hard-coded development key is used silently when the env key is missing and a "local testing"
   flag (e.g. `SV_ALLOW_LOCAL_ODOO=1`) is on. One debug session on a server = keys encrypted with a public key.
2. The master key can't be rotated: changing it breaks every stored credential.
3. `decrypt()` returns non-prefixed values as-is, so plaintext rows can sit unnoticed.

## Root Cause

Dev convenience coupled to an unrelated flag, a single-key `Fernet`, and a silent legacy passthrough.

## Solution ✅

- Any persistent DB requires a real key. Only an explicit laptop opt-in
  (`SV_ALLOW_DEV_ENCRYPTION_KEY=1`) allows the dev key, never tied to other flags.
- Use `MultiFernet([new, *old])`: encrypt with the primary, decrypt with any.
  `SV_ENCRYPTION_KEY_PREVIOUS` holds the old key(s) during rotation.
- On startup, re-encrypt rows that are plaintext or old-key (`needs_reencryption`); update with
  `WHERE col = <old value>` so concurrent processes are safe; report counts only, never values.
- Back up the master key OUTSIDE the server (password manager). Losing it forces every client to reconnect.

## ⚠️ Pitfalls

- **Encryption at rest does NOT protect against full server compromise**: the attacker gets the DB, the
  key and the decrypted keys in process memory. It protects DB dumps, leaked backups and DB-only access.
- The real blast-radius control is **least privilege**: ask clients for a dedicated Odoo user's API key
  with limited rights, never the Administrator key. Odoo API keys can be revoked instantly by the client.
- Other services on the same host count: an internet-exposed MongoDB without auth (ransom note
  `READ_ME_TO_RECOVER_YOUR_DATA`) on the same server puts every secret there at risk.

## Verification

```bash
# Counts only, never prints secrets: run inside the app container
PYTHONPATH=. python -c "from secret_voice.app import build_runtime; build_runtime()"   # logs re-encryption summary
```

## References

- [cryptography MultiFernet](https://cryptography.io/en/latest/fernet/#cryptography.fernet.MultiFernet)
- Related: `security/multi-process-cache-staleness-admin-kill-switch.md`

# X-Forwarded-For Spoofing Bypasses Login Brute-Force Rate Limits

| Field         | Value                                      |
|---------------|--------------------------------------------|
| Category      | security                                   |
| Odoo Versions | All (any Python/FastAPI/Odoo controller behind a reverse proxy) |
| Severity      | 🔴 Critical                                |
| Last Verified | 2026-12-18                                 |
| Author        | ENG/Gamal Mansour                          |

**Tags:** `security`, `rate-limit`, `x-forwarded-for`, `reverse-proxy`, `brute-force`, `fastapi`, `nginx`

---

## Problem

The per-IP login limiter (e.g. "5 wrong passwords → 15 min lock") never triggers. An attacker sends a new random `X-Forwarded-For` header with every request, so each attempt looks like a brand-new client and password guessing is unlimited. The same issue affects `X-Forwarded-Proto` (Secure cookie / HSTS decisions).

```python
# Vulnerable pattern
trust = os.environ.get("TRUST_PROXY_HEADERS", "true")  # trusted by default
ip = request.headers["x-forwarded-for"].split(",")[0]   # LEFT-most = client-controlled
```

## Root Cause

1. Forwarded headers were trusted from **any** peer, not only from our own reverse proxy.
2. Nginx (`$proxy_add_x_forwarded_for`) **appends** the real IP to the right of whatever the client sent. The left-most entry is therefore attacker-controlled.

## Solution ✅

- Honor forwarded headers ONLY when the TCP peer (`request.client.host`) is in a trusted-proxy CIDR list (`SV_TRUSTED_PROXIES`, default `127.0.0.1,::1`).
- Walk `X-Forwarded-For` **right-to-left**, skip trusted proxy hops, and return the first untrusted valid IP. Stop on malformed hops.
- Read `X-Forwarded-Proto` right-most, and only from a trusted peer.
- Add a **server-wide** failure cap (e.g. 30 failures / 15 min across all IPs) as a safety net against IP rotation/botnets; do NOT reset it on a successful login.

Reference implementation: `odoo stander v2/secret_voice/core/security/http_hardening.py` (`extract_client_ip`, `is_https_request`) in the Secret Voice ERP repo.

For Odoo itself: keep `proxy_mode = True` ONLY when Odoo is reachable exclusively through your proxy (bind `http_interface = 127.0.0.1`), because werkzeug's ProxyFix then trusts `X-Forwarded-*`.

## ⚠️ Pitfalls

- App in Docker + Nginx on the host: the peer is the Docker bridge gateway (e.g. `172.18.0.1`), not `127.0.0.1`. Add it (`172.16.0.0/12`) to trusted proxies, otherwise all users share one IP and one bad actor can lock out the real admin.
- Starlette `TestClient` default peer is `"testclient"` (not an IP). Tests that simulate a proxy must pass `client=("127.0.0.1", 50000)`.
- Never trust `X-Real-IP` from untrusted peers either.

## Verification

```bash
# From a non-proxy host: rotating XFF must still return 429 after 5 failures
for i in 1 2 3 4 5 6; do curl -s -o /dev/null -w "%{http_code}\n" -H "X-Forwarded-For: 10.0.0.$i" \
  -H "Content-Type: application/json" -d '{"password":"x"}' http://SERVER:8095/api/admin/login; done
```

## References

- [MDN: X-Forwarded-For security concerns](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/X-Forwarded-For#security_and_privacy_concerns)
- Related file: `security/webhook-fail-closed-without-channel-secret-disables-ecommerce.md`

# Troubleshooting

---

## Q: I received a PHP Fatal Error when I installed Bad Behaviour and now my site doesn't work at all! Or, I got the "white screen of death"!

A: This occurs when one or more of Bad Behaviour's files was not uploaded completely or was corrupted during (or after) upload. If you're using FTP, be sure to set your FTP client to upload files with the extensions `.php` and `.ini` in ASCII mode. If this doesn't help, try uploading with a different FTP client, or use SFTP.

If you are using Composer, ensure your autoloader is up to date by running `composer dump-autoload`.

If you still get a fatal error, make a copy of the error message (if you get the white screen of death, the error message is logged on the server; ask your web host for a copy) and then open a bug report on [GitHub](https://github.com/Bad-Behaviour/badbehaviour/issues).

---

## Q: I upgraded to 3.0 and my custom settings are no longer being applied!

A: As of 3.0, configuration format changed from INI to a **PHP array** in `config/bb_config.php`. The old `settings.ini` format is no longer supported. See [Migration](Migration) for the conversion guide, and [Configuration](Configuration) for the new format.

Quick sanity check:

```bash
# Verify the file is being loaded and returns an array
php -r "var_export(require 'config/bb_config.php');"

# Validate PHP syntax
php -l config/bb_config.php
```

Common mistakes:

- File returns `null` or a non-array — must `return [...]`.
- Mixing INI and PHP syntax — 3.0 has no INI parser.
- Putting the file in the wrong directory — `config/bb_config.php` relative to the badbehaviour package root.

---

## Q: I upgraded to 3.0 and my old `bb2_read_settings()` function / globals are no longer being called!

A: As of 3.0, the entire 2.x global-function API has been removed in favor of the OOP `AdapterInterface` and `Configuration` class. There is no `bb2_read_settings()`, no `bb2_db()`, no globals-based override.

**Migration path:** implement `AdapterInterface` (and `CacheInterface` if you need rate-limit/behavioral storage) and pass your adapter to the `BadBehaviour` constructor:

```php
use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;

$adapter = new MyCustomAdapter(/* ... */);
$config  = Configuration::from_array([], $adapter);
$bb      = new BadBehaviour($config);
```

See the [Writing a Custom Adapter](Writing-a-Custom-Adapter) guide.

---

## Q: Bad Behaviour is blocking my CLI scripts or cron jobs!

A: By design, `BadBehaviour::run()` short-circuits and returns `Result::allow()` if `php_sapi_name() === 'cli'`. The detection pipeline doesn't run at all for CLI callers.

If your cron job triggers HTTP requests back to your own web server (e.g., a health-check via `curl localhost`), ensure the script sends legitimate User-Agent and `Accept` headers so it doesn't trip `BlacklistDetector`. Don't pretend to be a browser with `User-Agent: Mozilla/5.0...`; instead use a clearly-internal identifier:

```bash
curl -H "User-Agent: InternalMonitor/1.0" \
     -H "Accept: application/json" \
     http://localhost/health
```

And add it to your whitelist in `config/bb_whitelist.conf`:

```ini
[useragent]
monitoring = "InternalMonitor/1.0"
```

The IP-range feed cron (`bin/update-ip-ranges.php`) is unaffected — it's a CLI script that only writes to its own cache and never makes HTTP calls back through Bad Behaviour.

---

## Q: Bad Behaviour is blocking legitimate users!

A: First, check the error code on the 403 page (e.g., `blocked.fingerprint`, `blocked.malicious_ua`, `blocked.behavioral`, `blocked.bot`). Common causes and fixes:

| Error code | Likely cause | Fix |
|---|---|---|
| `blocked.malicious_ua` | UA matches a malicious-prefix list (sqlmap, nikto, …) or has no Accept header on a traditional request | Whitelist UA or disable blacklist via `strict = false` |
| `blocked.bot` | `BotDetector` matched UA but DNS/IP didn't verify | Whitelist the IP or ASN, or move bot's category out of `blocked[]` |
| `blocked.ai_crawler` | UA claims AI bot (GPTBot etc.) but IP/DNS not from that vendor | Whitelist IP, or add token to `ai_crawlers.allowed[]` |
| `blocked.seo_crawler` | UA claims SEO bot (Ahrefs, Semrush, …) but IP not in vendor range | Whitelist IP, or remove `seo_crawler` from `blocked[]` |
| `blocked.fingerprint` | JA3/H2 fingerprint in your `fingerprints.bad_*` list, or Client Hints brand mismatch | Curate `fingerprints.bad_*` more carefully, or disable `enable_client_hints_validation` |
| `blocked.behavioral` | Rapid requests, rotating UAs, agentic FP, missing Accept-Encoding, etc. | Tune rate limits, disable `enable_agentic_detection`, set `strict = false` |
| `blocked.attack_pattern` | URL/body matched SQLi/XSS/path-traversal pattern | Whitelist URL or form field |
| `blocked.rate_limit` | Per-IP rate limit hit | Increase `rate_limits.global.requests` or whitelist |
| `blocked.dnsbl` / `blocked.httpbl` | IP on Spamhaus/SpamCop/etc. | Whitelist IP or disable DNSBL |
| `blocked.custom_rule` | One of your `custom_rules` matched | Adjust or remove that rule |

**Quick triage workflow:**

1. Note the support key from the 403 page.
2. Find the matching request in your DB table:
   ```sql
   SELECT * FROM bad_behaviour
   WHERE support_key = 'abc-1234-def0'
   ORDER BY id DESC LIMIT 1;
   ```
3. The `status_code` column gives you the `ResultCode::value` (e.g., `blocked.behavioral`). The `bot_category` / `bot_verified` / `bot_name` columns tell you which detector fired.
4. Apply the fix from the table above.

**For Electron apps specifically** (Slack, VS Code, Discord) — these spoof Chrome UA but don't send `Sec-CH-UA` headers, so `ClientHintsDetector` blocks them. Two options:

```ini
; config/bb_whitelist.conf
[useragent]
electron_apps = "^Mozilla/.*Electron/.*Chrome/[\\d.]+$"
```

```php
// or
'enable_client_hints_validation' => false,
```

See [Configuration → Compatibility Matrix](Configuration#compatibility-matrix) for what breaks at each profile level.

---

## Q: Bad Behaviour is blocking my Cloudflare / AWS / GCP / Fastly health probes — my CDN marked my origin as unhealthy!

A: This should **never** happen with a correct 3.0 install. `BotDetector::is_cloud_infrastructure_ip()` runs as the **first check** in the bot pipeline and short-circuits to `ALLOW` for any IP matching a known cloud LB range. If you're seeing this, the static range list is incomplete or your request is coming from a CDN we don't have a definition for.

**Diagnose first:**

```php
use BadBehaviour\Bot\Registry;
use BadBehaviour\Util\IpUtil;

// What does the registry have?
foreach (Registry::cloud_infrastructure() as $id => $def) {
    error_log("[BadBehaviour] cloud bot $id has " . count($def->ip_ranges) . " IP ranges");
}

// Does the request IP match any of them?
$ip = $_SERVER['REMOTE_ADDR'] ?? '';
foreach (Registry::cloud_infrastructure() as $id => $def) {
    if (IpUtil::match_any($ip, $def->ip_ranges)) {
        error_log("[BadBehaviour] $ip matched cloud bot $id");
    }
}
```

**If the IP doesn't match any cloud bot's static ranges**, either:

1. Your CDN added new ranges we haven't shipped yet (Cloudflare does this ~2x/year).
2. You're behind a CDN we don't have a definition for.
3. The request IP you're seeing is actually your edge node's IP, not the CDN's — your `reverse_proxy` config is wrong (see [Reverse proxy not working](#q-reverse-proxy-not-working--real-ips-not-detected)).

**Fix:**

1. Enable [Dynamic IP Range Feeds](Dynamic-IP-Range-Feeds) (`enable_dynamic_ip_ranges = true` + cron). This pulls fresh Cloudflare/AWS/Fastly/GCP ranges from official endpoints.
2. If your CDN isn't in the registry at all, please [open an issue](https://github.com/Bad-Behaviour/badbehaviour/issues) — adding a new cloud provider is a 30-line patch.
3. Add the missing CIDR ranges to your `reverse_proxy.addresses[]` AND/OR to the relevant `cloud_infrastructure` bot's static ranges (via a small custom registry subclass).

**If the IP matches but you're still being blocked**, that's a bug — please open an issue with the support key and the output of the diagnostic script above.

---

## Q: Bad Behaviour isn't blocking known spam!

A: Check the following in order:

1. **`logging` enabled?** Set `'logging' => true` in `bb_config.php`. Without it, blocked requests aren't recorded for analysis.
2. **`logging` writing successfully?** Check DB permissions, error logs, and the `log_table` config. The schema must exist — see [Database errors](#q-database-errors--table-doesnt-exist).
3. **Enable verbose temporarily:**
   ```php
   'logging' => true,
   'verbose' => true,
   ```
   This logs every request, not just blocks. Look for the spammer's IP.
4. **Check if the attacker IP is whitelisted** in `config/bb_whitelist.conf` (e.g., a too-broad ASN allowlist, a CIDR that accidentally covers the attacker).
5. **Check `bot_categories` config** — if you added `seo_crawler` to `blocked[]`, that doesn't help against non-SEO spam. Make sure the right category is targeted.
6. **Check rate limits** — a slow drip attack (1 request every 10 seconds) won't trigger `rate_limits.global` (1000/hour). Consider tighter `per_minute` or `post` limits.
7. **Custom rules** — if you have a `custom_rule` with `action: 'allow'` for the attacker's IP/UA range, that overrides detection. Re-check.
8. Report on [GitHub Issues](https://github.com/Bad-Behaviour/badbehaviour/issues) with verbose log.

---

## Q: Challenge system not working!

A: Check each link in the chain:

1. **`'challenge' => ['enabled' => true]`** in `bb_config.php`.
2. **`'challenge' => ['provider' => '...']`** is one of: `builtin`, `hcaptcha`, `recaptcha`, `turnstile`.
3. **Site/secret keys valid** for external providers (hCaptcha, reCAPTCHA, Turnstile). Test them manually with a `curl` POST to the provider's `/siteverify` endpoint.
4. **`'challenge' => ['secret_key' => '...']`** is set and **not exposed** client-side.
5. **`'challenge' => ['recaptcha_min_score' => 0.5]`** — if set too high (e.g., `0.9`), every legitimate user fails. For reCAPTCHA v3, `0.5` is a sane default.
6. **`'challenge' => ['site_key' => '']`** — if blank with an external provider, the challenge page renders but the captcha widget never loads.

---

## Q: Reverse proxy not working — real IPs not detected!

A: This causes Bad Behaviour to see your **proxy's IP** instead of the real client's, which:

- Breaks IP-based whitelist
- Breaks IP-based rate limiting (one bucket for the whole proxy)
- Breaks IP verification for verified bots
- Breaks `reverse_proxy.addresses[]` validation — without `addresses[]`, the proxy header is ignored

**Fix checklist:**

1. `'reverse_proxy' => ['enabled' => true]` in `bb_config.php`.
2. `'reverse_proxy' => ['header' => '...']` matches your proxy's header:
   - Cloudflare → `CF-Connecting-IP`
   - AWS ALB → `X-Forwarded-For` (default)
   - nginx → `X-Real-IP` or `X-Forwarded-For` (whichever you configured)
   - Generic proxy → `X-Forwarded-For`
3. `'reverse_proxy' => ['addresses' => [...]]` includes **all** CIDR ranges of **all** proxies in front of your app. For Cloudflare, that's ~15 IPv4 ranges + ~12 IPv6 ranges.
4. The proxy is **actually sending the header** (verify with `phpinfo()` or a `var_dump($_SERVER)`).
5. The header is **not stripped** by something between the proxy and your app.

> ⚠️ **Never enable `enabled=true` without `addresses[]`** — allows IP spoofing.

**Quick verify:**

```php
// After a request from a non-proxy IP, this should show the real IP:
echo $_SERVER['REMOTE_ADDR'];
echo $_SERVER['HTTP_X_FORWARDED_FOR'] ?? '(not set)';
echo $_SERVER['HTTP_CF_CONNECTING_IP'] ?? '(not set)';

// With reverse_proxy.enabled = true and addresses[] = correct,
// the package's $ip field should equal HTTP_CF_CONNECTING_IP:
$package = \BadBehaviour\Util\RequestPackage::from_globals([/*...*/]);
echo $package->ip;
```

---

## Q: HeadRequestDetector is blocking legitimate HEAD requests!

A: Three signals fire — adjust the matching one:

| Symptom | Likely signal | Fix |
|---|---|---|
| Single HEAD without Referer blocked | Signal 1: `head_no_referer` | Add path to `head_referer_exempt_paths[]` |
| Per-session HEAD flood blocked | Signal 2: `head_flood` | Raise `head_flood_threshold` or rely on Referer check |
| Per-IP HEAD probing blocked | Signal 3: `head_probing` | Raise `head_probe_threshold` or whitelist monitoring IPs |

If you have a legitimate non-API use case that issues HEAD without Referer, disable the Referer check while keeping the flood/probe signals:

```php
'head_require_referer' => false,
```

This still catches malicious reconnaissance (20+ HEAD requests per session, 50+ per IP per 5 min) without breaking link checkers that skip Referer.

If you're being hit by a known monitoring service, whitelist its IP:

```ini
; config/bb_whitelist.conf
[ip]
monitoring = "203.0.113.0/24"
```

---

## Q: AssetScrapingDetector is blocking legitimate asset traffic!

A: Three signals — same adjustment pattern:

| Symptom | Likely signal | Fix |
|---|---|---|
| Asset URLs without Referer blocked | Signal 1: `asset_no_referer_flood` | Raise `asset_no_referer_threshold`, or whitelist the IP |
| Session with all asset, no HTML blocked | Signal 2: `asset_only_session` | This means the user never loaded an HTML page first; usually scraping. If you have a legitimate use case (CDN prefetch?), raise `asset_only_session_threshold` |
| Sequential asset pattern blocked | Signal 3: `asset_pattern` | Raise `asset_pattern_threshold` or whitelist |

If you're serving assets that legitimate APIs request without Referer (rare — most APIs return JSON, not files), remove that extension from `asset_extensions[]`.

---

## Q: Client Hints validation is blocking Electron apps (Slack, VS Code, Discord)!

A: This is expected. Electron apps spoof Chrome UA but don't send `Sec-CH-UA` headers. Two options:

1. **Whitelist** (recommended):
   ```ini
   ; config/bb_whitelist.conf
   [useragent]
   electron_apps = "^Mozilla/.*Electron/.*Chrome/[\\d.]+$"
   ```
2. **Disable** Client Hints validation:
   ```php
   'enable_client_hints_validation' => false,
   ```

The whitelist is preferred — disabling Client Hints also disables UA spoofing detection for **all** Chromium-based browsers, not just Electron.

---

## Q: Agentic detection is blocking power users / SPA navigation!

A: `AgenticBehaviorDetector` has three pattern checks:

1. **Think-then-fetch** — long pause (>10s) followed by burst of ≥5 assets in <5s.
2. **Non-linear navigation** — 8+ requests across 5+ unrelated top-level sections.
3. **Precision targeting** — >30% of last 20 requests are API/JSON, <5% CSS, <2% fonts, <1% tracking.

False positives are common with:

- **Single-page apps** that fetch JSON from many endpoints.
- **Power users** with rapid tab-switching across sections.
- **Automated testing tools** that visit many distinct pages quickly.
- **CI/CD** infrastructure that hits `/health`, `/api/v1/status`, etc.

**Solutions, in order of preference:**

1. **Wait for session cookies.** Anonymous traffic is skipped entirely. After a user logs in or interacts, their session ID is set, and the detector starts tracking.
2. **Use `custom_rules` with `action: 'allow'`** for known internal IPs (offices, CI runners):
   ```php
   'custom_rules' => [
       ['type' => 'ip', 'value' => '10.0.0.0/8', 'action' => 'allow', 'id' => 'office_lan'],
   ],
   ```
3. **Reduce rollout**: enable selectively after 1–2 weeks of monitoring.
4. **Disable** if FPs persist:
   ```php
   'enable_agentic_detection' => false,
   ```

---

## Q: Dynamic IP ranges are stale!

A: The `enable_dynamic_ip_ranges` feature requires the cron script to run regularly. If you enabled the feature but forgot to set up cron, ranges will be static-only (which still works, just may go out of date).

**Verify cron is running:**

```bash
# Check the log file
tail -f /var/log/badbehaviour-feeds.log

# Should see something like every 6 hours:
# [2026-01-15T10:00:00+00:00] Refreshing 13 feed(s)...
#   [ok]    google: 47 CIDRs
#   ...
#   Cached 1247 unique CIDRs (TTL: 86400s) in 4.32s
#   Success.
```

**Verify the cache is being populated:**

```bash
# File cache (GenericAdapter default)
ls -la /tmp/badbehaviour_cache/bad_behaviour/
# Look for: bb:ip_ranges:merged (or similar) updated within 24h

# Redis (if you've switched to a Redis-backed CacheInterface)
redis-cli KEYS "bb:ip_ranges:*"
redis-cli TTL "bb:ip_ranges:merged"  # Should be close to 86400 right after cron
```

**Set up cron if missing:**

```bash
# /etc/cron.d/badbehaviour-feeds
0 */6 * * * www-data php /path/to/badbehaviour/bin/update-ip-ranges.php >> /var/log/badbehaviour-feeds.log 2>&1
```

For full setup, troubleshooting, and multi-server guidance, see [Dynamic IP Range Feeds](Dynamic-IP-Range-Feeds).

---

## Q: Database errors / Table doesn't exist!

A: The schema is created automatically on the first request — `BadBehaviour::run()` calls `install_once()` internally if `defined('BB2_NO_CREATE') === false`.

If `BB2_NO_CREATE` is defined (some integrations set this for performance), you must create the schema manually. The SQL is generated by your adapter:

```php
echo $adapter->get_table_schema($adapter->get_settings()['log_table']);
```

Run that output against your database. The schema differs slightly between MySQL (`VARBINARY(16)` for IP) and SQLite (VARCHAR). Make sure you're using the right adapter for your DB engine.

For **WackoWiki** specifically, the schema includes multiple indexes and tables — see `WackoWikiAdapter::get_table_schema()` for the SQLite and MySQL variants.

---

## Q: Performance is slow!

A: Common causes and fixes, in order of impact:

1. **`verbose` is on.** Set `'verbose' => false` — verbose logs every request to the DB.
2. **Static extensions not skipping.** Verify:
   ```php
   'performance' => [
       'skip_extensions' => ['css','js','png','jpg','jpeg','gif','ico','svg','woff','woff2','ttf','eot','
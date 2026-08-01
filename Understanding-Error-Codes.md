# Understanding Error Codes

When Bad Behaviour blocks a request, it generates a **semantic result code** (e.g., `blocked.malicious_ua`, `blocked.ai_crawler`). This code is:

- **Logged** in your database (`status_code` column)
- **Displayed** to the blocked user on the 403 error page (when `show_detailed_block_page = true`)
- **Indexed** for fast querying and dashboard aggregation
- **Stable across versions** — codes never change meaning, new ones are added

This page teaches you to **read a result code like a doctor reads a symptom**: it tells you which detector fired, why, and what to do next.

---

## Table of Contents

1. [The Big Picture: Anatomy of a Block](#the-big-picture-anatomy-of-a-block)
2. [Triage Flowchart: "I got blocked / a user got blocked"](#triage-flowchart-i-got-blocked--a-user-got-blocked)
3. [Block Codes (HTTP 403)](#block-codes-http-403)
   - [Bot Detection Codes](#bot-detection-codes)
   - [Attack Detection Codes](#attack-detection-codes)
   - [Reputation Codes](#reputation-codes)
   - [Behavioral Codes](#behavioral-codes)
   - [Fingerprinting Codes](#fingerprinting-codes)
   - [Configuration-Driven Codes](#configuration-driven-codes)
4. [Challenge Codes (HTTP 403)](#challenge-codes-http-403)
5. [Error Codes (HTTP 500)](#error-codes-http-500)
6. [Allowed Code (HTTP 200)](#allowed-code-http-200)
7. [Block Page Display](#block-page-display)
8. [Block Page Examples Per Code](#block-page-examples-per-code)
9. [Diagnostic Queries Cookbook](#diagnostic-queries-cookbook)
10. [Legacy 2.x Code Mapping](#legacy-2x-code-mapping)
11. [See Also](#see-also)

---

## The Big Picture: Anatomy of a Block

Every block produces a `Result` object with these fields:

```php
class Result
{
    public ResultCode $code;          // The semantic code (e.g., BLOCKED_MALICIOUS_UA)
    public string $message;           // Human-readable explanation
    public ?RequestPackage $package;  // The request that was blocked
    public array $metadata;           // Detector-specific context
    public ?string $support_key;      // User-facing reference ID
}
```

The `code` is the canonical identifier. The `metadata` is the diagnostic detail — what's in it varies by detector:

| Detector | Metadata fields |
|---|---|
| BotDetector | `bot_id`, `bot_name`, `bot_category`, `bot_verified` |
| BlacklistDetector | `tier` (raw_uri / always_block / contextual / path_only / credential_leak), `matched` (pattern snippet) |
| ClientHintsDetector | `type` (missing_client_hints / ch_ua_brand_mismatch / ch_ua_version_mismatch / ch_ua_platform_mismatch / ch_ua_mobile_mismatch), `detail` |
| BehavioralDetector | `type` (rapid_requests / rotating_ua / rotating_ip / no_static / enumeration / too_fast_post / browser_no_accept / browser_no_encoding / empty_referer / dnt_contradiction / conn_conflict / xff_too_many / etc.) |
| RateLimitDetector | `limit_name`, `limit`, `window`, `current` |
| AssetScrapingDetector | `type` (asset_no_referer_flood / asset_only_session / asset_pattern), `count` |
| HeadRequestDetector | `type` (head_no_referer / head_flood / head_probing), `count` |
| Custom Rules | `rule_id` |

The **support_key** is generated from the request IP + UA + URI hash. It's your primary correlation ID when users report blocks.

---

## Triage Flowchart: "I got blocked / a user got blocked"

```
User reports: "I'm blocked"
  │
  ├─ Step 1: Get the support key from the user
  │   (shown on the block page as "Reference #abc-1234-def0"
  │    or in the detailed block page as "Your technical support key is: abc-1234-def0")
  │
  ├─ Step 2: Look up the request in your DB
  │   ```sql
  │   SELECT * FROM bad_behaviour
  │   WHERE support_key = 'abc-1234-def0'
  │   ORDER BY log_id DESC LIMIT 1;
  │   ```
  │
  ├─ Step 3: Read the status_code column
  │   ↓
  │   ┌──────────────────────────────────────────────────────────────┐
  │   │ blocked.malicious_ua   → User-Agent matched malicious list   │
  │   │ blocked.attack_pattern → URL/body contains SQLi/XSS/etc.      │
  │   │ blocked.bot            → Known bot, DNS/IP didn't verify      │
  │   │ blocked.ai_crawler     → AI bot UA, not in allowed list      │
  │   │ blocked.seo_crawler    → SEO bot UA, not in blocked list     │
  │   │ blocked.behavioral     → Behavioral anomaly                  │
  │   │ blocked.fingerprint    → JA3/H2/Client-Hints mismatch        │
  │   │ blocked.rate_limit     → Per-IP rate exceeded                │
  │   │ blocked.dnsbl          → IP on Spamhaus/SpamCop/etc.         │
  │   │ blocked.httpbl         → Project Honey Pot match             │
  │   │ blocked.custom_rule    → One of your custom_rules matched    │
  │   │ blocked.geoip          → Country/ASN blocked                 │
  │   │ challenge.required     → Request issued a challenge           │
  │   │ challenge.failed       → User failed PoW/captcha             │
  │   │ error.internal         → Unexpected exception                │
  │   │ error.configuration    → Bad config                          │
  │   └──────────────────────────────────────────────────────────────┘
  │
  ├─ Step 4: Go to the matching section below for resolution steps
  │
  └─ Step 5: After fix, ask the user to reload
       (one reload — Bad Behaviour issues a token on challenge success
        and clears itself on whitelist addition)
```

---

## Block Codes (HTTP 403)

All `blocked.*` codes return **HTTP 403 Forbidden**. The exception is `blocked.rate_limit`, which returns **HTTP 429 Too Many Requests** to signal backoff semantics.

### Bot Detection Codes

These codes are produced by `BotDetector` when a UA matches a known bot in the registry but fails verification (or is in a denied category).

#### `blocked.bot` — Generic bot block

**Meaning**: UA matched a known bot (search engine, social crawler, monitoring, etc.) but **DNS or IP verification failed**. This means the request claims to be from a known bot but is not actually coming from that bot's infrastructure.

**Common causes:**

- **Spoofed UA**: Attacker pretending to be Googlebot / Bingbot / etc. to bypass bot detection
- **Stolen bot**: A bot from a different operator using the same UA fragment
- **Verification failed**: Bot is real but its IP doesn't match the current published ranges (stale static ranges)
- **DNS spoofing**: Reverse DNS lookup failed for an IP that should belong to that bot

**Resolution:**

1. **Check the metadata**: `$result->metadata['bot_id']` tells you which bot they claimed to be.
2. **Verify the IP is legit**: Check if the IP appears in the bot's published IP ranges (e.g., [Googlebot verification](https://developers.google.com/search/docs/crawling-indexing/verifying-googlebot)).
3. **If legit but ranges are stale**: Enable [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds) to pull fresh ranges.
4. **If legitimate user (e.g., real Googlebot)**: Whitelist by IP:
   ```ini
   ; config/bb_whitelist.conf
   [ip]
   google_dns_verified = "66.249.66.1"  ; ← the verified IP
   ```
5. **If malicious impersonation**: No action needed — the block is correct.

#### `blocked.ai_crawler` — AI crawler blocked

**Meaning**: UA matches an AI crawler (GPTBot, ClaudeBot, etc.) but the IP/DNS didn't verify, AND `ai_crawlers.block_unverified = true` is set.

**Common causes:**

- AI scraper impersonating GPTBot / ClaudeBot
- Real AI crawler from a non-published IP
- User opted not to allow AI in `ai_crawlers.allowed[]`

**Resolution:**

1. **Check `metadata.bot_name`**: which AI bot?
2. **If you want to allow this AI crawler**: Add to `ai_crawlers.allowed[]`:
   ```php
   'ai_crawlers' => [
       'allowed' => ['GPTBot', 'ClaudeBot', 'PerplexityBot', /* + the new one */],
   ],
   ```
3. **If you want all AI blocked**: Set `ai_crawlers.strict = true`.
4. **If spoofing**: No action needed.

See [FAQ → AI Crawlers](./FAQ#q-does-bad-behaviour-block-ai-crawlers) for the full AI policy framework.

#### `blocked.seo_crawler` — SEO crawler blocked

**Meaning**: UA matches an SEO crawler (Ahrefs, Semrush, MJ12, etc.) but verification failed. Default action for unverified SEO bots is `BLOCK` (not `CHALLENGE`).

**Common causes:**

- SEO crawler with unverified IP
- You added `'seo_crawler'` to `bot_categories.blocked[]` and they're spoofing
- Real SEO bot from a stale-IP region

**Resolution:**

1. **Check if you want SEO bots blocked at all**: Many sites don't care. Remove `'seo_crawler'` from `bot_categories.blocked[]`:
   ```php
   'bot_categories' => [
       'blocked' => ['malicious'],  // ← remove 'seo_crawler' if not needed
   ],
   ```
2. **If you want to challenge instead of block** (more forgiving): Add to `challenge[]` instead.
3. **If legit but stale**: Enable [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds).

---

### Attack Detection Codes

These codes are produced by `BlacklistDetector` when a request contains patterns matching known attacks.

#### `blocked.malicious_ua` — User-Agent on blacklist

**Meaning**: The User-Agent matches a known malicious prefix or pattern. This is one of the most common blocks.

**Common causes:**

- **Security scanner UA**: `sqlmap`, `nikto`, `acunetix`, `nessus`, `nmap`, etc.
- **Headless browser**: `HeadlessChrome`, `PhantomJS`, `Puppeteer`, `Selenium`
- **Spam tool**: `XRumer`, `ZennoPoster`, `MailBot`, etc.
- **Empty / malformed UA**: less than 5 characters, or just `Bot12345`
- **Attack strings in UA**: `<script>`, `union select`, etc.

**Metadata fields**:

| Field | Meaning |
|---|---|
| `device_type` | The UA parser's classification (`bot`, `http_tool`, `desktop`) |
| `browser` | The UA parser's browser name |

**Resolution:**

1. **Check the UA**: It's in your DB log as `user_agent`.
2. **If it's a security vendor you're working with**: Move `security_scanner` from `bot_categories.log_only[]` to `bot_categories.allowed[]`, OR add the specific UA pattern to `custom_rules` with `action: 'log'`:
   ```php
   'custom_rules' => [
       ['type' => 'ua_contains', 'value' => 'Acunetix', 'action' => 'log', 'id' => 'audit_acunetix'],
   ],
   ```
3. **If it's a legitimate HTTP tool you want to allow** (curl, wget, python-requests): These are **not** flagged by `malicious_prefixes` in 3.0 (they have their own `http_tool` UA category). Verify the UA string — if it really is curl/wget, this code shouldn't fire.
4. **If it's a false positive**: Add to whitelist:
   ```ini
   ; config/bb_whitelist.conf
   [useragent]
   internal_scanner = "^MyInternalScanner/.*$"
   ```
5. **If it's empty UA**: Make sure your HTTP client sends a User-Agent. curl/wget with no `-A` flag send `curl/X.X.X` and `Wget/X.X` which are fine; only truly empty UAs trigger this.

#### `blocked.attack_pattern` — Attack payload detected

**Meaning**: The URL, query string, or form body contains patterns matching SQL injection, XSS, command injection, Log4Shell, path traversal, or other attack signatures.

**Tier levels in metadata.tier**:

| Tier | Pattern type | Example |
|---|---|---|
| `raw_uri` | Unencoded attack in raw URI | `<script>` directly in URL |
| `always_block` | Technical anomaly (null bytes, overlong UTF-8, etc.) | `%00`, `/etc/passwd` |
| `contextual` | SQLi/XSS combined with suspicious context | `1 union select 1` |
| `path_only` | Sensitive endpoint probe | `/wp-login.php`, `/.env`, `/actuator/env` |
| `credential_leak` | High-entropy credential in URL param | `?password=X7y9...&api_key=...` |

**Resolution:**

1. **Check `metadata.matched`**: The pattern snippet that triggered (truncated to 100 chars).
2. **Check `metadata.tier`**: Which tier — `always_block` patterns are unambiguous; `contextual` depends on request context.
3. **If it's a real attack**: No action — block is correct.
4. **If it's a code snippet in a comment / wiki page**: The content field is in the safe list (`body`, `comment`, `code`, `markdown`, etc.) — but maybe a field name you use isn't. Add it:
   ```php
   'body_scan_skip_fields' => [
       'body', 'comment', 'content', 'text', 'message', 'description',
       'code', 'source', 'snippet', 'markdown', 'html', 'wiki', 'post',
       'article', 'page', 'entry', 'reply', 'review', 'feedback',
       'your_custom_field',  // ← add your fields here
   ],
   ```
5. **If it's a JSON API receiving attack payloads in code samples**: The `Content-Type: application/json` body is **not inspected by default** (`inspect_json_body` is `false`). If you're seeing this code with JSON, check that `Content-Type` is actually `application/json` and not `application/x-www-form-urlencoded`.
6. **If it's a known false positive** (e.g., a specific SQL tutorial URL): Whitelist the URL prefix:
   ```ini
   ; config/bb_whitelist.conf
   [url]
   sql_tutorial = "^/tutorials/sql-advanced$"
   ```
7. **If you have a custom application that legitimately uses SQL-like syntax**: See [Configuration → Body Scan](./Configuration#body_scan-body_scan_skip_fields) for the field allowlist patterns.

See [FAQ → AI Crawlers / Code Snippets](./FAQ#q-does-bad-behaviour-block-ai-crawlers) for the wiki/code-share case.

---

### Reputation Codes

These codes come from external reputation services. They mean the IP has been observed doing bad things by other parties.

#### `blocked.dnsbl` — DNSBL match

**Meaning**: The IP is listed on a DNS-based blocklist (Spamhaus, SpamCop, etc.).

**Metadata**: `list` (which DNSBL), `code` (the response code).

**Resolution:**

1. **Look up the IP** on the actual DNSBL to verify: `dig -x <ip> @8.8.8.8 +short` against `zen.spamhaus.org`, etc.
2. **If the IP shouldn't be listed** (false positive — common with shared hosting IPs): Whitelist:
   ```ini
   [ip]
   shared_hosting = "203.0.113.42"
   ```
3. **If the user can clean their IP**: They should contact their ISP or hosting provider. Spamhaus listings expire after the offending activity stops.
4. **If you want to be less aggressive**: Raise the threshold or remove the list:
   ```php
   'dnsbl' => [
       'enabled' => true,
       'lists'   => ['zen.spamhaus.org'],  // remove bl.spamcop.net etc.
   ],
   ```

#### `blocked.httpbl` — Project Honey Pot match

**Meaning**: The IP has a `http:BL` threat score above your threshold.

**Metadata**: `activity` (days since last activity), `threat` (0–255 score), `type` (1=spam, 2=harvest, 3=brute force, 4=other).

**Resolution:**

1. **Verify with the API**: [Project Honey Pot lookup](https://www.projecthoneypot.org/ip_X.X.X.X).
2. **If legit**: Whitelist (same as DNSBL).
3. **If threshold too aggressive**: Raise `httpbl.threat`:
   ```php
   'httpbl' => [
       'key'    => 'your-key',
       'threat' => 50,  // was 25 — only block score >= 50
   ],
   ```

#### `blocked.geoip` — Country/ASN blocked

**Meaning**: The IP's country or ASN matches a blocked list.

**Resolution:**

1. **Check which list matched**: Look at `metadata.country` or `metadata.asn` in your log.
2. **If the policy is correct** (e.g., you don't serve content to blocked countries): No action.
3. **If you want to allow a specific country**: Remove from `geoip.blocked_countries[]` and rely on other detectors.

---

### Behavioral Codes

These come from `BehavioralDetector`, `HeadRequestDetector`, and `AssetScrapingDetector`. They detect patterns, not signatures.

#### `blocked.behavioral` — Behavioral anomaly

This code covers many distinct behavioral signals. The `metadata.type` field is the key.

**Common types and their meanings:**

| `metadata.type` | Meaning | Common cause |
|---|---|---|
| `rapid_requests` | >100 requests from same session in <60s | Bot, scraper, brute force |
| `rotating_ua` | >5 different UAs from same session | Bot rotating UAs to evade detection |
| `rotating_ip` | >3 different IPs from same session | Botnet, proxy chain, IP rotation |
| `no_static` | Session with 20+ requests, <10% are static assets (CSS/JS/images) | Script that hits HTML only, no asset following |
| `enumeration` | Sequential ID probing in URLs (`?id=1`, `?id=2`, `?id=3`) | Scraper enumerating resources |
| `too_fast_post` | POST <2s after form load | Spam bot / auto-submitter |
| `browser_no_accept` | Browser-like UA but no `Accept` header | Modified client / curl trying to look like browser |
| `browser_no_encoding` | Browser + strict mode + no `Accept-Encoding` | Privacy browser or modified client |
| `empty_referer` | Traditional form POST with empty Referer | Form spam |
| `relative_referer` | Referer without `://` (relative URL) | Malformed client / spam tool |
| `dnt_contradiction` | `DNT: 1` + tracking params (`utm_*`, `fbclid`, etc.) | Inconsistency = suspicious |
| `conn_conflict` | Both `keep-alive` and `close` in Connection | Malformed client |
| `xff_too_many` | >10 IPs in `X-Forwarded-For` chain | Header injection attempt |
| `xff_private` | Private IP in `X-Forwarded-For` without proxy config | Spoofing attempt |
| `missing_host` | HTTP/1.1 request with no Host header | Malformed / malicious |
| `te_missing` | TE header without `Connection: TE` | Protocol smuggling attempt |
| `agentic_think_fetch` | Long pause then burst of assets | AI agent pattern (Brave Leo, ChatGPT Operator) |
| `agentic_nonlinear` | 5+ unrelated sections in 8 requests | AI agent pattern |
| `agentic_precision` | 80%+ requests hit API endpoints, no CSS/fonts | AI agent pattern |
| `head_no_referer` | HEAD without Referer to non-API path | Site mapping |
| `head_flood` | >20 HEAD requests per session | Enumeration |
| `head_probing` | >50 HEAD per IP per 5min | Reconnaissance |
| `asset_no_referer_flood` | >10 asset requests/hr without Referer | Direct asset scraping |
| `asset_only_session` | >20 assets with zero HTML loads | AI training scraper |
| `asset_pattern` | >100 assets per IP per 5min | Bulk download |

**Resolution by type:**

For most `rotating_ua`, `rapid_requests`, `enumeration`, `no_static`: **legitimate scraper or attacker — block is correct**. If you have a specific integration that's tripping it, whitelist by IP.

For `browser_no_accept`, `browser_no_encoding`, `empty_referer`: **client configuration issue**. The user likely has a privacy extension, a custom browser, or a non-browser tool. Either:
- Whitelist the user
- Disable strict mode: `'strict' => false`
- Disable the specific check (see [Configuration → Detection Features](./Configuration#enable_inspect_json_body))

For `agentic_*`: **AI agent traffic**. See [FAQ → AI Crawlers](./FAQ#q-does-bad-behaviour-block-ai-crawlers) — you can choose to allow or block based on your site's policy. Adjust with `enable_agentic_detection` and `custom_rules` with `action: 'log'` to monitor first.

For `head_*` and `asset_*`: See [Troubleshooting → Head Request / Asset Scraping](./Troubleshooting#q-headrequestdetector-is-blocking-legitimate-head-requests) for tuning.

#### `blocked.rate_limit` — Rate limit exceeded (HTTP 429)

**Meaning**: Per-IP rate limit hit. Returns HTTP 429.

**Metadata**: `limit_name`, `limit`, `window`, `current`.

**`limit_name` values:**

| Name | Triggered by | Default |
|---|---|---|
| `global` | Always (per IP per window) | 1000 req/hr |
| `per_minute` | Always (per IP per minute) | 60 req/min |
| `post` | POST requests | 30 req/hr |
| `login` | URLs matching `/(login\|signin\|auth\|password)/i` | 10 req/15min |

**Resolution:**

1. **Check the user's traffic pattern**: Is it a script (Python, Node) hitting your API rapidly? Then the block is correct.
2. **If the user is legitimate but hitting a limit**: Increase the threshold:
   ```php
   'rate_limits' => [
       'global'     => ['requests' => 2000, 'window' => 3600],  // was 1000
       'per_minute' => ['requests' => 120,  'window' => 60],    // was 60
   ],
   ```
3. **If the user is on shared IP** (corporate NAT, VPN, public WiFi): Whitelist the IP.
4. **If it's a bot you want to allow** (monitoring, RSS reader): Whitelist by UA or IP.

---

### Fingerprinting Codes

#### `blocked.fingerprint` — Bad fingerprint or Client Hints mismatch

**Meaning**: Either:
- JA3 / H2 / header-order fingerprint in your `fingerprints.bad_*[]` lists, OR
- Client Hints (`Sec-CH-UA` / `Sec-CH-UA-Platform` / `Sec-CH-UA-Mobile`) don't match the claimed User-Agent

**Metadata types:**

| `metadata.type` | Meaning | Common cause |
|---|---|---|
| `ja3_bad` | JA3 hash in `fingerprints.bad_ja3[]` | Known-malicious TLS client (curated list) |
| `h2_bad` | H2 settings hash in `fingerprints.bad_h2[]` | Known-malicious H2 client |
| `header_order_bot` | Header order in `fingerprints.bot_header_orders[]` | Known bot with distinctive header ordering |
| `missing_client_hints` | Chromium 89+ UA but no `Sec-CH-UA` headers | Spoofed Chrome UA (Electron apps, modified browsers) |
| `ch_ua_brand_mismatch` | `Sec-CH-UA` brand doesn't match claimed browser | Spoofing attempt |
| `ch_ua_full_version_mismatch` | Full version doesn't match UA version | Spoofing attempt |
| `ch_ua_platform_mismatch` | `Sec-CH-UA-Platform` doesn't match OS in UA | Spoofing attempt |
| `ch_ua_mobile_mismatch` | `Sec-CH-UA-Mobile` doesn't match UA device hint | Spoofing attempt |

**Resolution:**

1. **For `ja3_bad`, `h2_bad`, `header_order_bot`**: These are your curated lists. Remove the entry if it's a false positive.
2. **For `missing_client_hints`**: Often **Electron apps** (Slack, VS Code, Discord) which spoof Chrome UA but don't send Client Hints. Whitelist:
   ```ini
   ; config/bb_whitelist.conf
   [useragent]
   electron_apps = "^Mozilla/.*Electron/.*Chrome/[\\d.]+$"
   ```
   Or disable Client Hints validation: `'enable_client_hints_validation' => false`.
3. **For brand / version / platform / mobile mismatches**: Real UA spoofing. Block is correct. If a specific legitimate user is blocked (e.g., behind a proxy that strips Client Hints), whitelist by IP.

See [FAQ → Client Hints breaking Firefox?](./FAQ#q-will-enabling-client-hints-validation-break-firefox-users) (spoiler: no, Firefox doesn't send them and is unaffected) and [FAQ → Electron apps blocked](./FAQ#q-does-bad-behaviour-block-electron-apps-actually-it-doesnt-firefox-users-are-safe).

---

### Configuration-Driven Codes

#### `blocked.custom_rule` — Your custom rule matched

**Meaning**: One of your `custom_rules[]` matched this request.

**Metadata**: `rule_id` (the ID you assigned in the rule).

**Resolution:**

1. **Find the rule**: Search your `bb_config.php` for the `rule_id` from the metadata.
2. **If it's a false positive**: Adjust the rule's `value` (regex / IP / UA), change the action, or remove it.
3. **If you're not sure which rule fired**: Add more metadata to your rules:
   ```php
   'custom_rules' => [
       [
           'type'    => 'ua_regex',
           'value'   => '/InternalScanner/',
           'action'  => 'log',  // ← 'log' to audit, then decide
           'id'      => 'internal_scanner_audit',
           // No way to add metadata here — it's hardcoded in the detector
       ],
   ],
   ```

---

## Challenge Codes (HTTP 403)

These are issued when a request is borderline — instead of outright blocking, Bad Behaviour issues a challenge (PoW or captcha).

### `challenge.required` — Challenge issued

**Meaning**: The request was identified as suspicious but not definitively malicious. Bad Behaviour served a challenge page (built-in PoW, hCaptcha, reCAPTCHA, or Turnstile). The user must complete the challenge to proceed.

**When does this fire?**

- AI crawler UA matches but verification failed AND `block_unverified = false` AND `strict = false`
- SEO crawler verified + `default_action` = `CHALLENGE`
- Any bot category where you've configured `bot_categories.challenge = [...]`

**Metadata**: `bot_id`, `bot_name`, `bot_category`, `bot_verified`.

**Resolution:**

If you're seeing this code frequently for legitimate traffic:

1. **Check which bot is being challenged**: `metadata.bot_id`.
2. **Move it from `challenge[]` to `allowed[]`** in `bot_categories`.
3. Or **allow it specifically**: Add to `ai_crawlers.allowed[]` for AI bots.

### `challenge.failed` — User failed the challenge

**Meaning**: The user was issued a challenge but failed it (PoW didn't complete, captcha failed).

**Common causes:**

- User gave up
- Captcha provider returned `success: false` (hCaptcha / reCAPTCHA / Turnstile rejected)
- Bot pretending to be human but failing the PoW

**Resolution:**

1. **If you're getting lots of these for legit users**: Test the captcha yourself. hCaptcha / reCAPTCHA / Turnstile can have misconfigured keys.
2. **If reCAPTCHA v3**: Lower `recaptcha_min_score` (e.g., from 0.5 to 0.3).
3. **If builtin PoW**: The user might have JS disabled or a slow device. Consider falling back to external provider.

---

## Error Codes (HTTP 500)

### `error.internal` — Unexpected exception

**Meaning**: Something threw an exception inside the detection pipeline. This is a bug — either in Bad Behaviour or in your adapter.

**Resolution:**

1. **Check PHP error logs**: The exception details are logged.
2. **Check `badbehaviour` channel**: If you're using platform-specific logging (Laravel, Symfony Monolog), the exception trace is there.
3. **Common causes**:
   - DB connection failure during `log_request()`
   - Cache backend (Redis/Memcached) unreachable
   - Adapter method returning wrong type
4. **Fix the underlying error**. The `error.internal` code is correct — you're hitting an exception that wasn't handled.

### `error.configuration` — Configuration error

**Meaning**: The configuration is invalid. Either missing required fields, wrong types, or unknown enum values.

**Resolution:**

1. **Check PHP error logs**: The specific error is logged.
2. **Validate your config**: 
   ```bash
   php -r "var_export(require 'config/bb_config.php');"
   ```
3. **Check `bot_categories.allowed[]`** etc. for unknown category names.
4. **Check `challenge.provider`** is one of: `builtin`, `hcaptcha`, `recaptcha`, `turnstile`.

---

## Allowed Code (HTTP 200)

### `allowed` — Request permitted

**Meaning**: The request passed all checks (or was whitelisted, or hit a fast-path early-out like static resource skip).

**HTTP status**: 200.

This code is **only logged if `verbose: true`** in your config. With `verbose: false` (default), allowed requests produce no DB row — only blocked/challenged requests do.

**Use cases for verbose logging:**

- Debugging a new install ("is anything being blocked incorrectly?")
- Auditing allowed bot traffic ("is Cloudflare hitting us?")
- Spotting whitelist bypass ("is this UA still bypassing as expected?")

**Don't** enable verbose in production long-term — it logs every request and adds DB load.

---

## Block Page Display

When a request is blocked, the 403 page shows different content based on two config flags:

- `show_contact_info` — whether to show admin email
- `show_detailed_block_page` — whether to show reason and support key

### Terse (default — both flags false)

```html
<h1>Access Denied</h1>
<p>You don't have permission to access this resource</p>
<div class="ref">Reference #abc-1234-def0</div>
```

The user sees only the support key. They have to contact you to find out what happened.

### Detailed (show_detailed_block_page = true)

```html
<h1>Access Denied</h1>
<p>We're sorry, but we could not fulfill your request for <code>/comment</code> on this server</p>
<p><strong>Reason</strong> Malicious User-Agent: sqlmap</p>
<p>Your technical support key is: <strong>abc-1234-def0</strong</p>
```

The user sees the reason and the support key. They can include both in their support email.

### Detailed + Contact (both flags true)

```html
<h1>Access Denied</h1>
<p>We're sorry, but we could not fulfill your request for <code>/comment</code> on this server</p>
<p><strong>Reason</strong> Malicious User-Agent: sqlmap</p>
<p>Your technical support key is: <strong>abc-1234-def0</strong</p>
<p>If you are unable to fix the problem yourself, please contact <a href="mailto:admin@example.com">admin@example.com</a> and provide the technical support key shown above</p>
```

The user has everything they need to self-diagnose and reach out.

**Recommendation**: Enable `show_detailed_block_page = true` for production. The reason is generic enough not to help attackers (they already know they're blocked) but helps legitimate users self-diagnose. Add `show_contact_info` only if you have a clear support path.

---

## Block Page Examples Per Code

What the user actually sees for each common code (when `show_detailed_block_page = true`):

### `blocked.malicious_ua`

> **Reason:** Malicious UA prefix: sqlmap

### `blocked.bot`

> **Reason:** Bot blocked: AhrefsBot

### `blocked.ai_crawler`

> **Reason:** AI crawler blocked: GPTBot (UA claims GPTBot but DNS/IP did not verify as OpenAI)

### `blocked.attack_pattern`

> **Reason:** Attack payload detected (Raw attack payload in URI)

or

> **Reason:** Attack payload detected (Contextual attack pattern)

or

> **Reason:** Sensitive path probe

### `blocked.behavioral`

> **Reason:** Required header 'Accept' missing

or

> **Reason:** Rapid requests detected

or

> **Reason:** Rotating User-Agents

or

> **Reason:** HEAD request flood

or

> **Reason:** Asset scraping: no HTML page loads

### `blocked.fingerprint`

> **Reason:** Missing Client Hints headers

or

> **Reason:** Client Hints brand mismatch

### `blocked.rate_limit`

> **Reason:** Rate limit exceeded: per_minute

### `blocked.custom_rule`

> **Reason:** Blocked by custom rule

### `blocked.dnsbl`

> **Reason:** DNSBL match: zen.spamhaus.org

### `blocked.geoip`

> **Reason:** GeoIP block (no message — silent)

### `challenge.required`

The user sees the **challenge HTML page** instead of the 403. They need to solve the PoW / captcha.

---

## Diagnostic Queries Cookbook

After you've been running Bad Behaviour for a while, these queries help you understand what's happening.

### Total blocks by code

```sql
SELECT
    status_code,
    COUNT(*) AS count
FROM bad_behaviour
WHERE date >= NOW() - INTERVAL 7 DAY
GROUP BY status_code
ORDER BY count DESC;
```

### Top blocked IPs

```sql
SELECT
    ip,
    COUNT(*) AS block_count,
    MAX(date) AS last_block,
    GROUP_CONCAT(DISTINCT status_code ORDER BY status_code SEPARATOR ', ') AS codes
FROM bad_behaviour
WHERE date >= NOW() - INTERVAL 7 DAY
GROUP BY ip
HAVING block_count > 10
ORDER BY block_count DESC
LIMIT 50;
```

### Top blocked UAs

```sql
SELECT
    SUBSTRING(user_agent, 1, 100) AS ua_preview,
    COUNT(*) AS block_count,
    MAX(date) AS last_block
FROM bad_behaviour
WHERE date >= NOW() - INTERVAL 7 DAY
GROUP BY ua_preview
ORDER BY block_count DESC
LIMIT 50;
```

### False positive investigation

A "false positive" is a request that was blocked but probably shouldn't have been. Look for:

```sql
-- User reports they can't access. They have a support key.
SELECT * FROM bad_behaviour
WHERE support_key = 'abc-1234-def0'
ORDER BY log_id DESC LIMIT 1;

-- Find their IP
SELECT ip, COUNT(*), GROUP_CONCAT(DISTINCT status_code)
FROM bad_behaviour
WHERE date >= NOW() - INTERVAL 1 DAY
GROUP BY ip
HAVING COUNT(*) > 100  -- frequent flier
ORDER BY 2 DESC;
```

### Bot category breakdown

```sql
SELECT
    bot_category,
    bot_verified,
    COUNT(*) AS count
FROM bad_behaviour
WHERE date >= NOW() - INTERVAL 7 DAY
  AND bot_category IS NOT NULL
GROUP BY bot_category, bot_verified
ORDER BY bot_category, bot_verified;
```

### Block rate per hour (for alerting)

```sql
-- Useful for setting up alerts:
-- "If block rate spikes 10x in 1 hour, something's up"
SELECT
    DATE_FORMAT(date, '%Y-%m-%d %H:00:00') AS hour,
    COUNT(*) AS blocks
FROM bad_behaviour
WHERE date >= NOW() - INTERVAL 24 HOUR
GROUP BY hour
ORDER BY hour;
```

A baseline might be 50–500 blocks/hour. A spike to 5,000+ blocks/hour is a new attack pattern.

### Behavioral patterns by type

```sql
-- Extract metadata.type from JSON-encoded columns (MySQL 5.7+)
SELECT
    JSON_UNQUOTE(JSON_EXTRACT(metadata, '$.type')) AS behavioral_type,
    COUNT(*) AS count
FROM bad_behaviour
WHERE date >= NOW() - INTERVAL 7 DAY
  AND status_code = 'blocked.behavioral'
GROUP BY behavioral_type
ORDER BY count DESC;
```

Or for MySQL < 5.7 (or simpler queries), use the `status_message` field which contains the behavioral type:

```sql
SELECT
    SUBSTRING_INDEX(status_message, ' ', 3) AS pattern,
    COUNT(*) AS count
FROM bad_behaviour
WHERE date >= NOW() - INTERVAL 7 DAY
  AND status_code = 'blocked.behavioral'
GROUP BY pattern
ORDER BY count DESC;
```

### Cloud LB probes (should always be 0 blocks!)

```sql
-- CRITICAL: This query MUST return 0 rows.
-- If you see rows here, your CDN/LB probes are being blocked.
SELECT
    ip,
    user_agent,
    status_code,
    date
FROM bad_behaviour
WHERE ip IN (
    -- Cloudflare
    '173.245.48.0/20', '103.21.244.0/22', '103.22.200.0/22',
    -- AWS
    '54.239.128.0/18',
    -- GCP
    '35.191.0.0/16', '130.211.0.0/22',
    -- Azure
    '168.63.129.16', '168.62.0.0/15',
    -- Fastly
    '151.101.0.0/16'
);
-- (Note: IP range matching in SQL is engine-specific — adjust the IN list)
```

If this query returns rows, your site is in danger of being marked unhealthy by your CDN. **Fix immediately** — see [Troubleshooting → Cloudflare probes blocked](./Troubleshooting#q-bad-behaviour-is-blocking-my-cloudflare--aws--gcp--fastly-health-probes--my-cdn-marked-my-origin-as-unhealthy).

### Daily block trend (for dashboards)

```sql
SELECT
    DATE(date) AS day,
    COUNT(*) AS total_blocks,
    SUM(CASE WHEN status_code LIKE 'blocked.ai_crawler' THEN 1 ELSE 0 END) AS ai_blocks,
    SUM(CASE WHEN status_code LIKE 'blocked.bot' THEN 1 ELSE 0 END) AS bot_blocks,
    SUM(CASE WHEN status_code LIKE 'blocked.attack_pattern' THEN 1 ELSE 0 END) AS attack_blocks,
    SUM(CASE WHEN status_code LIKE 'blocked.behavioral' THEN 1 ELSE 0 END) AS behavioral_blocks,
    SUM(CASE WHEN status_code LIKE 'blocked.rate_limit' THEN 1 ELSE 0 END) AS rate_limit_blocks,
    SUM(CASE WHEN status_code LIKE 'challenge.%' THEN 1 ELSE 0 END) AS challenges
FROM bad_behaviour
WHERE date >= NOW() - INTERVAL 30 DAY
GROUP BY day
ORDER BY day;
```

### Per-bot block rate (verify AI policy is working)

```sql
SELECT
    JSON_UNQUOTE(JSON_EXTRACT(metadata, '$.bot_name')) AS bot_name,
    JSON_UNQUOTE(JSON_EXTRACT(metadata, '$.bot_category')) AS category,
    JSON_UNQUOTE(JSON_EXTRACT(metadata, '$.bot_verified')) AS verified,
    COUNT(*) AS blocks
FROM bad_behaviour
WHERE date >= NOW() - INTERVAL 7 DAY
  AND status_code LIKE 'blocked.%crawler%'
GROUP BY bot_name, category, verified
ORDER BY blocks DESC
LIMIT 50;
```

### Top blocked paths (which endpoints get attacked most)

```sql
SELECT
    SUBSTRING_INDEX(SUBSTRING_INDEX(request_uri, '?', 1), '?', -1) AS path,
    COUNT(*) AS blocks,
    GROUP_CONCAT(DISTINCT status_code) AS codes
FROM bad_behaviour
WHERE date >= NOW() - INTERVAL 7 DAY
GROUP BY path
ORDER BY blocks DESC
LIMIT 50;
```

If `/xmlrpc.php`, `/wp-login.php`, `/.env`, `/admin`, `/phpmyadmin` top the list, those are standard attack targets — your normal CMS attack surface. Consider:
- Locking down `/xmlrpc.php` at the web server level
- IP-restricting `/admin` / `/phpmyadmin`
- Adding rate limiting specifically for `/wp-login.php`

---

## Legacy 2.x Code Mapping

If you're migrating from Bad Behaviour 2.x, here's the mapping from 2.x hex codes to 3.0 semantic codes. The hex codes have no inherent meaning — they were internal identifiers. The 3.0 codes are stable and never change meaning in future versions.

| 2.x Hex | 3.0 Code | Detector in 3.0 | Notes |
|---------|----------|-----------------|-------|
| `00000000` | `allowed` | (n/a) | Request permitted |
| `17f4e8c8` | `blocked.malicious_ua` | BlacklistDetector | UA on blacklist |
| `96c0bd29` | `blocked.attack_pattern` | BlacklistDetector | URL attack pattern |
| `136673cd` | `blocked.dnsbl` | DnsblDetector | DNSBL match |
| `17566707` | `blocked.behavioral` | BehavioralDetector | Missing Accept / browser check failed |
| `a1084bad` | `blocked.malicious_ua` | BlacklistDetector | Invalid MSIE Windows version |
| `2b90f772` | `blocked.malicious_ua` | BehavioralDetector | Connection: TE with MSIE |
| `939a6fbb` | `blocked.malicious_ua` | BlacklistDetector | Banned proxy |
| `cd361abb` | `blocked.behavioral` | BlacklistDetector | Offsite form POST |
| `dfd9b1ad` | `blocked.attack_pattern` | BlacklistDetector | JS/SQL injection in body |
| `f9f2b8b9` | `blocked.malicious_ua` | BlacklistDetector | Empty User-Agent |
| `7ad04a8a` | `blocked.malicious_ua` | BlacklistDetector | Prohibited Range header |
| `f1182195` | `blocked.bot` | BotDetector | Fake Googlebot |
| `71436a15` | `blocked.bot` | BotDetector | Fake Yahoo bot |
| `e4de0453` | `blocked.bot` | BotDetector | Fake MSNBot |
| `e87553e1` | `blocked.malicious_ua` | BlacklistDetector | Hardcoded spammer |

For the complete mapping table including all 2.x codes, see [`UPGRADE.md`](https://github.com/Bad-Behaviour/badbehaviour/blob/master/docs/UPGRADE.md) in the repo and `src/Core/ResultCode.php` (each enum case has the canonical `->value` string).

### Programmatic migration

If you have code that checks 2.x hex codes:

```php
// 2.x
if ($bb2_result['code'] === '17f4e8c8') {
    /* blocked.malicious_ua */
}

// 3.0
use BadBehaviour\Core\ResultCode;

if ($result->code === ResultCode::BLOCKED_MALICIOUS_UA) {
    /* blocked.malicious_ua */
}
```

For string-based comparisons (e.g., when reading from logs):

```php
$code_string = $result->code->value;  // 'blocked.malicious_ua'

if ($code_string === ResultCode::BLOCKED_MALICIOUS_UA->value) {
    /* ... */
}
```

### Migrating stored 2.x log rows

If you have an existing 2.x `bad_behaviour` table with hex codes, add a migration column:

```sql
ALTER TABLE bad_behaviour
  ADD COLUMN bb3_status_code VARCHAR(50) NULL AFTER status_code,
  ADD COLUMN bb3_metadata JSON NULL AFTER bb3_status_code;

UPDATE bad_behaviour
SET bb3_status_code = CASE status_code
    WHEN '00000000' THEN 'allowed'
    WHEN '17f4e8c8' THEN 'blocked.malicious_ua'
    WHEN '96c0bd29' THEN 'blocked.attack_pattern'
    WHEN '136673cd' THEN 'blocked.dnsbl'
    WHEN '17566707' THEN 'blocked.behavioral'
    WHEN 'a1084bad' THEN 'blocked.malicious_ua'
    WHEN '2b90f772' THEN 'blocked.malicious_ua'
    WHEN '939a6fbb' THEN 'blocked.malicious_ua'
    WHEN 'cd361abb' THEN 'blocked.behavioral'
    WHEN 'dfd9b1ad' THEN 'blocked.attack_pattern'
    WHEN 'f9f2b8b9' THEN 'blocked.malicious_ua'
    WHEN '7ad04a8a' THEN 'blocked.malicious_ua'
    WHEN 'f1182195' THEN 'blocked.bot'
    WHEN '71436a15' THEN 'blocked.bot'
    WHEN 'e4de0453' THEN 'blocked.bot'
    WHEN 'e87553e1' THEN 'blocked.malicious_ua'
    ELSE 'unknown'
END;
```

After verification, you can drop the old `status_code` column (rename `bb3_status_code` to `status_code`).

---

## Code Stability Promise

Once a 3.x `ResultCode` is introduced, it **never changes meaning**. Future versions may:

- **Add** new codes (e.g., `blocked.quantum_signature` when that becomes a thing)
- **Refine** existing codes' messages, but the `->value` string stays identical
- **Deprecate** codes (with a `replacement` property in a future version)

But never:

- Change the meaning of an existing code
- Rename a code's `->value` string
- Remove a code without a multi-version deprecation period

You can safely store `status_code` strings in your logs, dashboards, alerting, and integrations without worrying about upstream breakage.

---

## See Also

- [Configuration](./Configuration) — adjust thresholds and detection features
- [Bot Registry](./Bot-Registry) — which bots are detected by default
- [FAQ](./FAQ) — common questions about specific codes
- [Troubleshooting](./Troubleshooting) — symptom-based diagnostics
- [Migration](./Migration) — 2.x → 3.0 migration with code mapping
- [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds) — affects bot verification (related to `blocked.bot` and `blocked.ai_crawler`)
- [Writing a Custom Adapter](./Writing-a-Custom-Adapter) — `metadata` structure for custom rules

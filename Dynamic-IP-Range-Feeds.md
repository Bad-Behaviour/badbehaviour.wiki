# Dynamic IP Range Feeds

Hard-coded IP ranges go stale the moment a vendor adds a new region. The 3.0 dynamic IP range feed pipeline solves this by pulling fresh CIDR lists from official vendor endpoints, caching them, and falling back gracefully on failure.

This is marked **experimental** because four known issues are still being resolved (see [Known Issues](#known-issues)). It is **opt-in** (`enable_dynamic_ip_ranges = false` by default) and the static ranges shipped in the registry work fine without it.

---

## Table of Contents

1. [Two independent pipelines](#two-independent-pipelines)
2. [How it fits into the pipeline](#how-it-fits-into-the-pipeline)
3. [Pipeline A: Bot-specific feeds (`FeedRegistry`)](#pipeline-a-bot-specific-feeds-feedregistry)
   - [Supported feeds](#supported-feeds)
   - [Feed adapters](#feed-adapters)
4. [Pipeline B: Cloud-provider feeds (`CloudIpRangeProvider`)](#pipeline-b-cloud-provider-feeds-cloudiprangeprovider)
   - [Supported providers](#supported-providers)
   - [AWS service tags](#aws-service-tags)
5. [Configuration](#configuration)
6. [Refreshing via cron](#refreshing-via-cron)
7. [CLI flags reference](#cli-flags-reference)
8. [The cache key structure](#the-cache-key-structure)
9. [Graceful degradation](#graceful-degradation)
10. [CA bundle detection](#ca-bundle-detection)
11. [Multi-server deployments](#multi-server-deployments)
12. [Known issues](#known-issues)
13. [Troubleshooting](#troubleshooting)

---

## Two independent pipelines

The 3.0 codebase has **two independent feed pipelines** that share infrastructure but answer different questions:

| Pipeline | Class | Used by | Answers |
|---|---|---|---|
| **Bot-specific** | `Feeds\FeedRegistry` | `BotDetector::get_dynamic_ranges()` | "Which IP ranges does bot X (Googlebot, GPTBot, Bingbot…) currently use?" |
| **Cloud-provider** | `Feeds\CloudIpRangeProvider` | `BotDetector::is_cloud_infrastructure_ip()` | "Which IP ranges does AWS/Cloudflare/Fastly/GCP currently use for LB health probes and CDN egress?" |

They share the same cache backend (whatever your adapter implements — file, Redis, MediaWiki WAN cache) and the same TTL strategy (24h fresh, 7-day stale fallback), but otherwise operate independently. You can enable one without the other.

Both pipelines are **never fetched on the request path** — they're too slow. The `bin/update-ip-ranges.php` cron script refreshes them and writes the merged data into the cache. `BotDetector` reads from cache only.

---

## How it fits into the pipeline

In `BadBehaviour::detect()`, the bot detection pipeline looks like this:

```
Whitelist
  ↓
Custom Rules
  ↓
BotDetector::detect()
  ├─ Cloud fast path        ← reads from CloudIpRangeProvider cache
  ├─ UA substring match     ← reads from FeedRegistry cache (via get_dynamic_ranges)
  ├─ Token match (fallback) ← reads from FeedRegistry cache
  └─ DNS verification       ← per-bot verify_dns + dns_suffix
  ↓
HeadRequestDetector
  ↓
… rest of pipeline
```

The feeds **only matter at request time** for the IP ranges checked against request IPs. If the cache is empty, both pipelines fall back to the static ranges shipped with the registry (and emit an error_log entry recommending you run `bin/update-ip-ranges.php`).

---

## Pipeline A: Bot-specific feeds (`FeedRegistry`)

**Class:** `BadBehaviour\Feeds\FeedRegistry`
**Decorator:** every feed is wrapped in `CachedFeedDecorator` (24h fresh TTL, 7-day stale TTL).
**Cache key:** `feed:<source_name>` (per-feed), `bb:ip_ranges:merged` (merged, written by the cron script).

### Supported feeds

| Feed key | Adapter class | Endpoint | Bots covered |
|---|---|---|---|
| `google` | `GoogleJsonFeed` | `https://developers.google.com/static/crawling/ipranges/common-crawlers.json` | `googlebot`, `google_ai` |
| `google-user` | `GoogleJsonFeed` | `https://developers.google.com/static/crawling/ipranges/user-triggered-agents.json` | `google_ai` |
| `bing` | `BingJsonFeed` | `https://www.bing.com/toolbox/bingbot.json` | `bingbot` |
| `gptbot` | `OpenAIJsonFeed` | `https://openai.com/gptbot.json` | `gptbot` |
| `chatgpt-user` | `OpenAIJsonFeed` | `https://openai.com/chatgpt-user.json` | `chatgpt-user` |
| `oai-searchbot` | `OpenAIJsonFeed` | `https://openai.com/searchbot.json` | `oai-searchbot` |
| `anthropic` | `AnthropicJsonFeed` | `https://claude.com/crawling/bots.json` | `claude` |
| `apple` | `AppleJsonFeed` | `https://search.developer.apple.com/applebot.json` | `applebot`, `apple_ai` (same ranges for both) |
| `perplexity` | `GenericJsonFeed` | `https://www.perplexity.ai/perplexitybot.json` | `perplexity` |
| `duckduckgo` | `GenericJsonFeed` | `https://duckduckgo.com/duckassistbot.json` | `duckduckgo` |
| `amazon` | `GenericJsonFeed` | `https://developer.amazon.com/amazonbot/ip-addresses.json` | `amazonbot` |
| `cloudflare-v4` | `PlainTextFeed` | `https://www.cloudflare.com/ips-v4` | `cloudflare` (bot category, not cloud-infrastructure) |
| `cloudflare-v6` | `PlainTextFeed` | `https://www.cloudflare.com/ips-v6` | `cloudflare` (bot category, not cloud-infrastructure) |

> **Note:** The `cloudflare-v4` / `cloudflare-v6` feeds are for the **`cloudflare` bot definition** (in case you also tag Cloudflare as a regular bot to log). For LB health-probe ranges used by `BotDetector::is_cloud_infrastructure_ip()`, see [Pipeline B](#pipeline-b-cloud-provider-feeds-cloudiprangeprovider).

### Feed adapters

All JSON-based feeds share an abstract base class `AbstractJsonFeed`:

```php
abstract class AbstractJsonFeed implements IpFeedInterface
{
    protected string $url;
    protected int $timeout = 3;
    protected array $expected_keys = [];   // required top-level keys

    public function fetch(): array;          // returns bot-id => CIDR[]
    public function get_source_name(): string;
    public function get_bot_ids(): array;
}
```

**Parser contract:**

- Feed must be valid JSON.
- Top-level must contain a `prefixes` array (configurable via `expected_keys`).
- Each entry may have `ipv4Prefix` and/or `ipv6Prefix`.
- Parsed into `[bot_id => [cidr1, cidr2, …]]`.

**HTTP fetching strategy** (in `AbstractJsonFeed`):

1. Try `cURL` with auto-detected CA bundle (see [CA Bundle Detection](#ca-bundle-detection)). 10-second timeout.
2. Fall back to `file_get_contents()` with a stream context. If no CA bundle is found, **SSL verification is disabled** with a warning logged — a last resort for stripped-down containers.

**Plain-text feeds** (`PlainTextFeed`) parse one CIDR per line, filter `#` comments and blank lines. Used for Cloudflare's `ips-v4` / `ips-v6`.

**The `CachedFeedDecorator`** wraps every feed and:

1. Reads `feed:<source_name>` from cache.
2. If fresh (< TTL), returns it.
3. If stale, attempts a fresh fetch:
   - Success → cache it, return it.
   - Failure → log, return stale cache (up to 7 days old).
4. If neither fresh fetch nor stale cache works → return `[]`.

---

## Pipeline B: Cloud-provider feeds (`CloudIpRangeProvider`)

**Class:** `BadBehaviour\Feeds\CloudIpRangeProvider`
**Used by:** `BotDetector::is_cloud_infrastructure_ip()` — the **first check** in the bot pipeline, before any UA matching.
**Cache key:** `ip_range:<provider>:<tag-or-all>`

This is the **CDN/LB safety net**. Static ranges for the five major providers ship in the registry and work without this pipeline enabled. But cloud providers add new ranges silently and frequently (Cloudflare publishes 15+ IPv4 ranges today, all of which have changed in the last 3 years), so this pipeline keeps them current.

### Supported providers

| Provider key | Endpoint | Notes |
|---|---|---|
| `aws` | `https://ip-ranges.amazonaws.com/ip-ranges.json` | Supports service-tag filtering (see below). Azure-equivalent tags unavailable. |
| `cloudflare` | `https://api.cloudflare.com/client/v4/ips` | Whole IPv4 + IPv6 range (no tag filtering). |
| `fastly` | `https://api.fastly.com/public-ip-list` | Whole range (no tag filtering). |
| `gcp` | `https://www.gstatic.com/ipranges/cloud.json` | Whole range (no tag filtering). |
| `azure` | (TODO) | Microsoft's JSON endpoint shape differs from the others. The `azure_health` bot definition relies on the static ranges shipped with the registry for now. |

### AWS service tags

The AWS feed has a richer structure than the others — every CIDR is tagged with a `service` (e.g., `CLOUDFRONT`, `AMAZON`, `EC2`, `ROUTE53_HEALTHCHECKS`, `GLOBALACCELERATOR`, `S3`, `DYNAMODB`, etc.) and a `region`.

`CloudIpRangeProvider::ranges($provider, ?string $tag = null)` lets you filter:

```php
$cloud_provider = new CloudIpRangeProvider($adapter);

// All AWS ranges (everything)
$all = $cloud_provider->ranges('aws');

// Only CloudFront egress (the most relevant for content delivery)
$cloudfront = $cloud_provider->ranges('aws', 'CLOUDFRONT');

// Only Route53 health checks
$health = $cloud_provider->ranges('aws', 'ROUTE53_HEALTHCHECKS');

// Only us-east-1 ranges
$use1 = $cloud_provider->ranges('aws', 'us-east-1');
```

Passing `null` (the default) returns **all ranges for the provider**, merged across every service and region.

### Parsing

```php
// AWS: ip-ranges.json
{
  "prefixes": [
    {"ip_prefix": "1.2.3.0/24", "service": "AMAZON", "region": "us-east-1"},
    {"ipv6_prefix": "2600:1f00::/40", "service": "CLOUDFRONT"}
  ]
}

// Cloudflare: client/v4/ips
{
  "result": {
    "ipv4_cidrs": ["173.245.48.0/20", ...],
    "ipv6_cidrs": ["2400:cb00::/32", ...]
  }
}

// Fastly: public-ip-list
{
  "addresses": ["23.235.32.0/20", "43.249.72.0/22", ...]
}

// GCP: cloud.json
{
  "prefixes": [
    {"ipv4Prefix": "34.96.0.0/16"},
    {"ipv6Prefix": "2600:2d00::/40"}
  ]
}
```

All four providers are normalized to `[cidr1, cidr2, ...]` and stored under `ip_range:<provider>:<tag-or-all>`.

### How it's consumed

`BotDetector::is_cloud_infrastructure_ip()` builds a static-cached `$cloud_ranges` array on first call:

```php
private function is_cloud_infrastructure_ip(string $ip): bool
{
    static $cloud_ranges = null;
    if ($cloud_ranges === null) {
        $cloud_ranges = [];
        foreach (Registry::cloud_infrastructure() as $bot) {
            $cloud_ranges = array_merge($cloud_ranges, $bot->ip_ranges);
        }
        if ($this->cloud_provider) {
            foreach (['aws', 'cloudflare', 'fastly', 'gcp'] as $provider) {
                $cloud_ranges = array_merge($cloud_ranges, $this->cloud_provider->ranges($provider));
            }
        }
    }
    return IpUtil::match_any($ip, $cloud_ranges);
}
```

The `cloud_provider` is only instantiated if `enable_dynamic_ip_ranges = true` AND the adapter implements `CacheInterface` (which `GenericAdapter`, `MediaWikiAdapter`, and `WackoWikiAdapter` all do).

The static cache persists for the lifetime of the `BotDetector` instance — one per request. With ~100 cloud ranges + ~50 dynamic ranges, `match_any` runs in ~2 μs.

---

## Configuration

```php
// config/bb_config.php

// Master gate (must be true for any dynamic feed to load)
'enable_dynamic_ip_ranges' => true,

// Per-feed tuning (only consulted when master gate is true)
'dynamic_ip_ranges' => [
    'enabled' => true,                                // per-pipeline gate
    'ttl'     => 86400,                               // seconds; lower = fresher, more cron pressure
    'feeds'   => ['aws', 'cloudflare', 'fastly', 'gcp'], // subset to refresh
],
```

**Master gate vs per-pipeline gate:** this is a bit redundant in practice — both must be `true` for feeds to be read at request time. The two-gate design exists so you can disable the bot-specific feeds (`FeedRegistry`) without disabling the cloud-provider feeds (`CloudIpRangeProvider`).

When the master gate is `false`, the cron script will still refresh the feeds into cache, but `BotDetector` ignores them and falls back to static registry ranges.

---

## Refreshing via cron

Feeds are **never fetched on the request path** — they're too slow and would block user requests. Refresh via cron.

### Recommended: every 6 hours

```bash
0 */6 * * * php /path/to/badbehaviour/bin/update-ip-ranges.php >> /var/log/badbehaviour-feeds.log 2>&1
```

This produces output like:

```
[2026-01-15T10:00:00+00:00] Refreshing 13 feed(s)...
  [ok]    google: 47 CIDRs
  [ok]    bing: 23 CIDRs
  [ok]    anthropic: 8 CIDRs
  ...
  Cached 1247 unique CIDRs (TTL: 86400s) in 4.32s
  Success.
```

### Exit codes

| Code | Meaning | Action |
|---|---|---|
| `0` | Success — all feeds fetched or stale cache used | None |
| `1` | Partial failure — some feeds failed but cache is still usable | Check `error_log` for which feeds failed; consider increasing TTL tolerance |
| `2` | Total failure — no feeds returned data and no cache exists | **Critical** — the application will use static-only ranges; fix immediately |

### Recommended cron setup

For Debian/Ubuntu:

```bash
# /etc/cron.d/badbehaviour-feeds
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

0 */6 * * * www-data php /var/www/badbehaviour/bin/update-ip-ranges.php >> /var/log/badbehaviour-feeds.log 2>&1
```

Verify it's working:

```bash
tail -f /var/log/badbehaviour-feeds.log
```

---

## CLI flags reference

The shipped CLI script `bin/update-ip-ranges.php` and its example counterpart `bin/update-ip-ranges.example.php` support:

| Flag | Purpose |
|---|---|
| `--dry-run` | Fetch and parse all feeds, but don't write to cache. Use for testing. |
| `--feeds=LIST` | Comma-separated subset of feed names to refresh. e.g. `--feeds=google,anthropic,aws` |
| `--ttl=SECONDS` | Override cache TTL for this run. Useful when recovering from a long outage. |
| `--cache-dir=DIR` | Override cache directory (default: system temp dir for `GenericAdapter`, or whatever your adapter uses). |
| `--help` | Print usage and exit 0. |

### Valid feed names for `--feeds=`

```
google, google-user, bing, gptbot, chatgpt-user, oai-searchbot,
anthropic, apple, perplexity, duckduckgo, amazon,
cloudflare-v4, cloudflare-v6
```

(Cloud-provider feed names `aws`, `cloudflare`, `fastly`, `gcp` are also recognized — they're refreshed via `CloudIpRangeProvider`, not `FeedRegistry`.)

### Examples

```bash
# Test everything without writing to cache
php bin/update-ip-ranges.php --dry-run

# Refresh only Google + AWS (e.g., after a vendor announced new ranges)
php bin/update-ip-ranges.php --feeds=google,aws

# Force a 12-hour TTL (override the 24h default)
php bin/update-ip-ranges.php --ttl=43200

# Use a non-default cache directory
php bin/update-ip-ranges.php --cache-dir=/var/cache/badbehaviour-feeds
```

---

## The cache key structure

| Key | Written by | Read by | TTL |
|---|---|---|---|
| `feed:<source_name>` | `CachedFeedDecorator::fetch()` (per-feed) | same | `ttl` (default 86400) fresh + 604800 stale |
| `ip_range:<provider>:<tag-or-all>` | `CloudIpRangeProvider::ranges()` | same | `ttl` (default 86400) |
| `bb:ip_ranges:merged` | `bin/update-ip-ranges.php` cron | `BotDetector::get_dynamic_ranges()` | `ttl` (default 86400) |

The merged key is a flat `[bot_id => [cidr1, cidr2, ...]]` array combining **all** bot-specific feeds + all cloud-provider ranges. `BotDetector` reads this directly at request time.

> **Implementation note:** `bin/update-ip-ranges.php` uses reflection to access the private `$feeds` property of `FeedRegistry` because no public accessor exists. If you fork or extend this code, that's a smell to clean up.

---

## Graceful degradation

Every layer in both pipelines fails gracefully:

| Failure | Behavior |
|---|---|
| Fresh fetch fails, stale cache available | Return stale cache (up to 7 days old) |
| Fresh fetch fails, no stale cache | Return `[]`, log `error_log("[BadBehaviour] Feed X unavailable, no cache")` |
| Feed returns invalid JSON structure | Log, use stale cache if available, else `[]` |
| Feed returns valid structure but all empty arrays | Treated as invalid; stale cache used |
| Cron fails completely | Application uses static registry ranges only (no degradation — just no refresh) |
| `enable_dynamic_ip_ranges = false` | Static registry ranges only — always works, just may go stale |

This means the system **never blocks requests because of a feed failure**. The worst case is "using static ranges that might be slightly out of date" — much better than the catastrophic failure mode of "blocking real users".

---

## CA bundle detection

The feed adapters (`AbstractJsonFeed` and `PlainTextFeed`) auto-detect the system CA bundle for SSL verification. Detection order:

```php
private function find_ca_bundle(): ?string
{
    $paths = [
        '/etc/ssl/certs/ca-certificates.crt',      // Debian/Ubuntu
        '/etc/pki/tls/certs/ca-bundle.crt',        // RHEL/CentOS/Fedora
        '/etc/ssl/ca-bundle.pem',                  // OpenSUSE
        '/usr/local/etc/openssl/cert.pem',         // macOS/Homebrew default
        '/usr/local/etc/openssl@1.1/cert.pem',     // Homebrew openssl@1.1
        '/usr/local/etc/openssl@3/cert.pem',       // Homebrew openssl@3
        '/opt/homebrew/etc/openssl@3/cert.pem',    // Apple Silicon Homebrew
        __DIR__ . '/../../../cacert.pem',          // Local fallback (badbehaviour/cacert.pem)
    ];
    
    // ... checks each path, falls back to ini_get('openssl.cafile') / 'openssl.capath'
}
```

**If no CA bundle is found**, the feed falls back to `file_get_contents()` with **SSL verification disabled**, and logs a `WARNING` level entry. This is a last resort — strip-down containers should add a CA bundle (or set `openssl.cafile` in `php.ini`) rather than relying on this fallback.

To install one manually:

```bash
# Download Mozilla's CA bundle
curl -o /path/to/badbehaviour/cacert.pem https://curl.se/ca/cacert.pem
```

The `AbstractJsonFeed` will pick it up automatically (it's checked last).

---

## Multi-server deployments

**File cache doesn't share across hosts.** This is the #1 deployment gotcha for this feature.

| Setup | Strategy |
|---|---|
| Single server | Default file cache works fine. |
| Multiple servers, no shared storage | Run `bin/update-ip-ranges.php` on **each host** via cron. Each host has its own cache. Slight skew between hosts is acceptable. |
| Multiple servers with shared filesystem (NFS, EFS) | File cache can be shared, but file locking across NFS is unreliable. Not recommended. |
| Multiple servers with shared cache | Use a `CacheInterface` implementation backed by Redis, Memcached, or (for MediaWiki) the WAN cache. All hosts see the same data instantly. |

**MediaWiki example** (uses the WAN cache automatically):

```php
// src/Adapter/MediaWikiAdapter.php implements CacheInterface via WAN cache
$cache = \MediaWiki\MediaWikiServices::getInstance()->getMainWANObjectCache();
```

**Generic example** (subclass `GenericAdapter` or implement a custom `CacheInterface`):

```php
class RedisAdapter implements CacheInterface { /* ... */ }

$adapter = new RedisAdapter(new \Redis([
    'host' => 'redis.internal',
    'port' => 6379,
]));
```

When using a shared cache backend, **cron should run on only one host** to avoid duplicate work and the brief race where two cron runs write to the same key simultaneously. The shared cache makes the result instantly available to all hosts.

---

## Known issues

This is why the feature is marked **experimental**. These four issues are being resolved:

### 1. Caching boundaries in multi-server deployments

Already documented above. The `GenericAdapter` ships with file cache, which doesn't share. If you don't switch to a shared cache backend in multi-server setups, you'll have stale data on some hosts.

**Resolution:** ship a Redis-backed adapter example, or document the WAN-cache pattern more prominently.

### 2. Feed shape changes

Vendors occasionally add new fields or restructure their JSON. For example, in 2024 Cloudflare moved some IP ranges into separate `country_cidrs` arrays; Anthropic renamed `claude.com/crawling/bots.json` once; AWS adds new service tags regularly.

**Current behavior:** the parsers tolerate unknown fields (they iterate `prefixes[]` and only read `ipv4Prefix` / `ipv6Prefix`). But breaking structural changes (e.g., new top-level containers) will cause the validator to reject the response and fall back to stale cache.

**Resolution:** better structural fuzzing and more tolerant parsing.

### 3. Cold-start latency

If you forget to set up cron, or if cron stops running, the cache will eventually expire (after 7 days for stale). On the next request, `BotDetector::get_dynamic_ranges()` logs an error:

```
[BadBehaviour] Dynamic IP ranges: no cache, run bin/update-ip-ranges.php
```

…and returns `[]`. The first cron run after that takes ~3–10 seconds while it fetches every endpoint. During that window, requests are processed without dynamic ranges (static only).

**Resolution:** monitor the cron log file and alert on exit code 2.

### 4. CA bundle portability in containers

Alpine, distroless, and other minimal container images often ship without a CA bundle or with one in a non-standard location. The auto-detect covers major distros but not all.

**Workaround:** ship a `cacert.pem` in the project and rely on the local fallback (`__DIR__ . '/../../../cacert.pem'`), or set `openssl.cafile` in `php.ini` to a path you control.

---

## Troubleshooting

### "FATAL: No feeds returned data"

**Symptom:** cron exits 2, application logs say "no cache, run bin/update-ip-ranges.php".

**Causes:**

1. **No network connectivity** from the cron host. Test:
   ```bash
   curl -sSf https://ip-ranges.amazonaws.com/ip-ranges.json | head
   ```

2. **Missing CA bundle** in a minimal container. Check `error_log` for "No CA bundle found". Fix by installing one or setting `openssl.cafile` in `php.ini`.

3. **Firewall blocking outbound HTTPS.** Check with the network team.

4. **Vendor endpoint changed.** Check the current vendor URL against what's in `src/Feeds/Adapters/*Feed.php`.

### "Stale cache may be used"

**Symptom:** cron exits 1, partial failure.

**Behavior:** the application continues to use the last known good cache (up to 7 days old) while logging which feeds failed.

**Action:** check `error_log` for which feeds failed and why. Common causes:

- Vendor rate-limited the cron IP (very rare; only if you run cron more frequently than every few minutes).
- One specific feed's endpoint returned 5xx.
- One specific feed's JSON shape changed.

### Testing a single feed

```bash
# Refresh only the Anthropic feed
php bin/update-ip-ranges.php --feeds=anthropic --dry-run

# Refresh only the AWS cloud provider
php bin/update-ip-ranges.php --feeds=aws --dry-run
```

If `--dry-run` succeeds but a real run doesn't, the issue is cache permissions, not the feed itself.

### Verifying the cache is being read

Add this to a debug script:

```php
use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;

$adapter = new GenericAdapter();
$config = Configuration::from_array([
    'enable_dynamic_ip_ranges' => true,
], $adapter);
$bb = new BadBehaviour($config);

// Force a detection on a known CF IP
$result = $bb->run_test_package(\BadBehaviour\Util\RequestPackage::create_for_test(
    'HealthCheck/1.0',
    '173.245.48.1',   // Cloudflare IP
    'GET',
    '/health'
));

var_dump($result->code);              // should be ALLOWED
var_dump($result->metadata);          // should NOT contain "bot_*" keys
```

If this returns `BLOCKED_*`, either the cache is empty (run cron) or the cloud fast path isn't being reached.

### Inspecting cache contents

For the file cache backend:

```bash
ls -la /tmp/badbehaviour_cache/bad_behaviour/ | head
cat /tmp/badbehaviour_cache/bad_behaviour/feed_google-common-crawlers.cache
```

For Redis:

```bash
redis-cli KEYS "feed:*" | head
redis-cli KEYS "ip_range:*" | head
redis-cli KEYS "bb:ip_ranges:*" | head
```

---

## See also

- [Configuration](Configuration#dynamic-ip-ranges-dynamic_ip_ranges) — the `dynamic_ip_ranges` config block
- [Configuration → Cloud Infrastructure Safety](Configuration#cloud-infrastructure-safety--read-this-if-youre-behind-a-cdn) — why this matters
- [Bot Registry](Bot-Registry) — which bots benefit from dynamic ranges
- [Writing a Custom Adapter](Writing-a-Custom-Adapter) — implementing `CacheInterface` for shared caches
- [Troubleshooting](Troubleshooting) — general debugging
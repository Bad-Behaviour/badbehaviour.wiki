# BadBehaviour 3.0 — DNS Subsystem Guide

## Overview

BadBehaviour 3.0 has **three independent DNS subsystems**. They solve different problems, have different performance profiles, and can be enabled independently or in combination. Picking the right combination depends on what you actually need to defend against, what infrastructure you have, and how latency-sensitive your traffic is.

```
┌──────────────────────────────────────────────────────────────────────┐
│                  BadBehaviour 3.0 DNS Subsystems                     │
├──────────────────────┬──────────────────────┬────────────────────────┤
│  1. SYNCHRONOUS DNS  │  2. ASYNC DNS        │  3. ON-DEMAND REFRESH  │
│     VERIFICATION     │     (DYNAMIC IP      │     ("WEB CRON")       │
│                      │      RANGE FEEDS)    │                        │
├──────────────────────┼──────────────────────┼────────────────────────┤
│ Verify claimed bots  │ Fetch cloud IP       │ Cron substitute:       │
│ via reverse DNS +    │ ranges from CDN/     │ probabilistic lazy     │
│ optional forward     │ cloud providers      │ refresh on requests    │
│ confirmation         │ after response       │                        │
├──────────────────────┼──────────────────────┼────────────────────────┤
│ Per-request, in      │ Background,          │ Inline, but gated by   │
│ the request path     │ shutdown_function    │ probability + age      │
├──────────────────────┼──────────────────────┼────────────────────────┤
│ ~40-300ms FIRST      │ ~5-30s per feed       │ ~0ms (skipped most     │
│ request per bot IP,  │ ONCE per TTL         │ requests); 5-30s when  │
│ then cached          │                      │ triggered              │
├──────────────────────┼──────────────────────┼────────────────────────┤
│ Default: ON          │ Default: ON          │ Default: OFF           │
│                      │                      │ (PLANNED — not yet     │
│                      │                      │  implemented)          │
└──────────────────────┴──────────────────────┴────────────────────────┘
```

---

## Subsystem 1: Synchronous DNS Verification

### Purpose

Verifies that a request claiming to be from `Googlebot` actually comes from a Google IP. This is what stops malicious bots that spoof legitimate UAs.

### How it works

```
Request arrives
    │
    ▼
Bot claimed by UA match (e.g., "Googlebot")
    │
    ▼
IP in static CIDR ranges? ──Yes──▶ ALLOW (no DNS)
    │ No
    ▼
Cache hit (adapter.get('bb:dns_verify:...'))? ──Yes──▶ cached result
    │ No
    ▼
gethostbyaddr($ip)            ◄── 40-300ms synchronous
    │
    ▼
Suffix matches? ──No──▶ unverified → CHALLENGE/BLOCK
    │ Yes
    ▼
Forward confirm required? ──No──▶ verified → ALLOW
    │ Yes
    ▼
dns_get_record(host, DNS_A/AAAA) ◄── additional 40-300ms
    │
    ▼
IP matches? ──Yes──▶ verified → ALLOW
    │ No
    ▼
unverified → CHALLENGE/BLOCK
```

### Settings (all in `Configuration`)

| Setting | Default | Purpose |
|---|---|---|
| `dns_verification_enabled` | `true` | Master kill switch — turn OFF for latency-critical APIs |
| `dns_verification_timeout_ms` | `300` | Soft timeout for the entire reverse + forward lookup |
| `dns_verification_require_forward_confirm` | `false` | Enable PTR-spoofing detection (catches attackers setting fake PTRs) |
| `dns_verification_positive_ttl` | `604800` (7d) | Cache TTL for successfully verified IPs |
| `dns_verification_negative_ttl` | `86400` (1d) | Cache TTL for failed verifications — re-checked sooner than positives |

### Cache key shapes

```
bb:reverse_dns:<bin2hex(inet_pton($ip))>           → "crawl-1-2-3.googlebot.com"
bb:dns_verify:<bin2hex(inet_pton($ip))>:<suffix>   → true | false
```

Binary IP form (rather than text) normalizes IPv6 and avoids escaping issues with colons.

### Pros and cons

| ✓ Pros | ✗ Cons |
|---|---|
| Eliminates first-request false-positive window (catches regional/academic bots immediately) | 40-300ms latency on FIRST request per bot IP per week |
| Catches PTR spoofing when forward-confirm is on | DNS server latency directly becomes request latency |
| Multi-suffix sharing: one PTR lookup, used for all matching bot suffixes | Forward-confirm mode can FP legitimate IPv6-only bots |
| Negative caching (1d) prevents repeated DNS for known-bad IPs | Hard dependency on the system DNS resolver being reachable |

### Use this when

- ✅ You need to defend against malicious bots claiming to be Google/Bing/etc.
- ✅ DNS resolver is fast and reliable (<100ms p99)
- ✅ You're OK with one slow first request per bot per week

### Don't use this when

- ❌ Every millisecond of TTFB matters (real-time APIs)
- ❌ Your DNS resolver is unreliable or rate-limited
- ❌ You're behind a CDN that already terminates and validates DNS

---

## Subsystem 2: Async DNS — Dynamic IP Range Feeds

### Purpose

Fetches authoritative IP range lists from cloud providers (Cloudflare, AWS, GCP, Fastly) so BadBehaviour can recognize "this IP belongs to a Cloudflare load balancer" without hardcoding ranges that change weekly.

### How it works

```
First request after process start (or after cache expiry)
    │
    ▼
adapter.get('bb:ip_ranges:merged')
    │
    ├──cache hit──▶ use cached ranges, no fetch
    │
    └──cache miss
         │
         ▼
    register_shutdown_function() registers async fetcher
         │
         ▼
    [Request returns to user — does NOT wait]
         │
         ▼
    After response sent, fetches fire in background:
      - Cloudflare JSON API
      - AWS ip-ranges.json
      - GCP cloud.json
      - Fastly public-ip-list
         │
         ▼
    Results merged by bot_id, cached for TTL (default 24h)
         │
         ▼
    Next request sees warm cache
```

### Settings (all in `Configuration`)

| Setting | Default | Purpose |
|---|---|---|
| `dynamic_ip_ranges_enabled` | `true` | Master switch — set false to disable all dynamic range fetching |
| `dynamic_ip_ranges_ttl` | `86400` (1d) | How long fetched ranges are cached before re-fetching |
| `dynamic_ip_ranges_feeds` | `['aws','cloudflare','fastly','gcp']` | Which providers to fetch — trim to only what you actually use |

### Pros and cons

| ✓ Pros | ✗ Cons |
|---|---|
| Zero request-path latency — fetch happens after response | Experimental — provider JSON formats can change without notice |
| Stale-cache fallback: if fetch fails, last-known-good is used | Empty cache on first deploy = no cloud IP recognition for 24h |
| Each provider cached independently | 4 providers × 24h = up to 4 fetches per day per process |
| Survives transient network failures | Async fetch on shared hosting may be killed at process exit |
| Auto-scales — busy sites refresh more often naturally | Requires writable cache backend (file/Redis/Memcached) |

### Use this when

- ✅ You're behind Cloudflare/AWS/GCP/Fastly and need to recognize their health probes
- ✅ You can tolerate up to 24h staleness on cloud IP ranges
- ✅ You have writable cache storage

### Don't use this when

- ❌ You're on shared hosting where `register_shutdown_function()` is unreliable
- ❌ Your cache backend is read-only
- ❌ You don't actually need cloud-provider IP recognition (most bots are already in static ranges)

---

## Subsystem 3: On-Demand IP Range Refresh — "Web Cron" [PLANNED]

### Purpose

A **cron substitute** for sites that can't run scheduled jobs (shared hosting, PaaS, containerized apps without CronJob support). Uses a **probabilistic lazy refresh** pattern: on each request, with low probability, check if the dynamic IP range cache is stale; if stale, fetch.

This feature is **not yet implemented** — included here for design documentation so the eventual implementation matches the intended UX.

### How it would work (proposed)

```
Request N arrives
    │
    ▼
Is dynamic_ip_ranges enabled AND on_demand_ip_refresh enabled?
    │ No
    ▼
(skip — no behavior change)
    │
    │ Yes
    ▼
Roll random(1, on_demand_ip_refresh_probability) == 1?  (default 1/1000)
    │ No (~99.9% of requests)
    ▼
(skip — this request doesn't trigger anything)
    │
    │ Yes
    ▼
Is cache younger than on_demand_ip_refresh_min_age?  (default 6h)
    │ Yes
    ▼
(skip — too soon since last refresh)
    │
    │ No
    ▼
Acquire cache mutex (TTL = 60s, prevents thundering herd)
    │
    ├──lock acquired──▶ fetch feeds → merge → write cache
    │
    └──lock NOT acquired──▶ another worker is refreshing; skip
```

### Settings (proposed — not yet in `Configuration`)

| Setting | Default | Purpose |
|---|---|---|
| `on_demand_ip_refresh_enabled` | `false` | Master switch — opt-in (off by default to avoid surprising existing users) |
| `on_demand_ip_refresh_probability` | `1000` | 1-in-N chance per request to consider refreshing. 1000 = ~6 checks/hour on a 100 req/s site |
| `on_demand_ip_refresh_min_age` | `21600` (6h) | Minimum seconds since last successful refresh before another is attempted |
| `on_demand_ip_refresh_feeds` | inherits from `dynamic_ip_ranges_feeds` | Override the feed list for on-demand mode (rarely needed) |
| `on_demand_ip_refresh_lock_ttl` | `60` | Mutex TTL in seconds — prevents multiple workers refreshing simultaneously |
| `on_demand_ip_refresh_seed_on_install` | `true` | Eagerly seed cache at install/activation time when possible |
| `on_demand_ip_refresh_snapshot_path` | `(built-in)` | Path to bundled JSON snapshot used as cold-start warmup |

### Pros and cons

| ✓ Pros | ✗ Cons |
|---|---|
| Zero ops requirement — install and forget, no cron needed | Cold start: fresh install has empty cache until ~1000 requests accumulate |
| Self-healing — if cache is stale for any reason, traffic naturally triggers refresh | Auto-scales with traffic — quiet sites have slow refresh cycles |
| Naturally bounded — probability gate + cooldown + mutex prevents feed hammering | Multi-host coordination only works with shared cache backend (Redis/Memcached/DB) |
| Alternative to Subsystem 2's `register_shutdown_function` which fails on some shared hosts | Probabilistic — no guarantee when refresh happens, only that it will eventually |
| Ship a bundled JSON snapshot for cold-start warmup (mitigates empty-cache window) | Privacy: `register_shutdown_function` / mutex writes go through cache backend — same as Subsystem 2 |

### Use this when

- ✅ You don't have cron access (shared hosting, PaaS, containers without CronJob)
- ✅ Subsystem 2's `register_shutdown_function` is unreliable in your environment
- ✅ Your traffic volume is sufficient to trigger refreshes within a few hours

### Don't use this when

- ❌ You already have cron — use `bin/update-ip-ranges.php` instead (more predictable)
- ❌ Traffic is very low (<10 req/min) — refresh windows become very wide
- ❌ You need deterministic refresh times for compliance/audit reasons

### Design notes (from previous discussion)

- **Cold-start mitigation**: Ship a bundled JSON snapshot of known-good ranges as of the release date. Used as warmup seed on first request, replaced on first successful refresh. Already discussed in design notes.
- **Multi-host coordination**: Works correctly with Redis/Memcached/DB cache backends (mutex is shared). With file cache (default for `WackoWikiAdapter`), each host refreshes independently — acceptable in practice because probability × min_age keeps total fetches very low (e.g., 100 hosts × 1/1000 probability × 6h floor ≈ 4 fetches/day total).
- **Failure modes**: All inherited from existing `FeedRegistry`/`CachedFeedDecorator` infrastructure — feed endpoint down → use stale cache, fetch failure logged once, retry on next trigger.
- **Log noise**: Only log on state transitions (success/failure), not on every refresh attempt.

---

## Comparison Matrix

### By use case

| Use case | Subsystem 1 (Sync) | Subsystem 2 (Async) | Subsystem 3 (Web Cron) | Rationale |
|---|---|---|---|---|
| **Personal blog, shared hosting, Cloudflare free** | ✅ ON | ✅ ON (default) | ✅ ON | No cron available; async is unreliable on shared host; web cron is the only option |
| **Small business, has cron, Cloudflare** | ✅ ON | ✅ ON (default) | ❌ OFF | Cron does what web cron would do, but more predictably |
| **E-commerce behind Cloudflare, has cron** | ✅ ON (tight timeout) | ✅ ON (default) | ❌ OFF | Sync catches spoofers; cron handles range refresh |
| **High-traffic news site, Cloudflare** | ✅ ON | ✅ ON (default) | ❌ OFF | Async refresh happens frequently anyway from traffic volume |
| **Latency-critical API behind AWS ELB** | ❌ OFF | ✅ ON (default) | depends | Sync DNS kills TTFB; async still needed for ELB IP recognition |
| **SaaS behind ELB, k8s CronJob available** | depends | ✅ ON (default) | ❌ OFF | Cron does refresh; sync optional based on bot defense needs |
| **Multi-host cluster, Redis cache, no external scheduler** | ✅ ON | ✅ ON (default) | ✅ ON | Shared Redis mutex works correctly across hosts |
| **Air-gapped / locked-down network** | ❌ OFF | ❌ OFF | ❌ OFF | All subsystems require external network calls |

### By setting (which subsystem owns each)

| Setting | Subsystem 1 | Subsystem 2 | Subsystem 3 | Default |
|---|---|---|---|---|
| `dns_verification_enabled` | ✓ controls | — | — | `true` |
| `dns_verification_timeout_ms` | ✓ controls | — | — | `300` |
| `dns_verification_require_forward_confirm` | ✓ controls | — | — | `false` |
| `dns_verification_positive_ttl` | ✓ controls | — | — | `604800` |
| `dns_verification_negative_ttl` | ✓ controls | — | — | `86400` |
| `dynamic_ip_ranges_enabled` | — | ✓ controls | — | `true` |
| `dynamic_ip_ranges_ttl` | — | ✓ controls | — | `86400` |
| `dynamic_ip_ranges_feeds` | — | ✓ controls | — | `['aws','cloudflare','fastly','gcp']` |
| `on_demand_ip_refresh_enabled` [PLANNED] | — | — | ✓ controls | `false` |
| `on_demand_ip_refresh_probability` [PLANNED] | — | — | ✓ controls | `1000` |
| `on_demand_ip_refresh_min_age` [PLANNED] | — | — | ✓ controls | `21600` |
| `on_demand_ip_refresh_lock_ttl` [PLANNED] | — | — | ✓ controls | `60` |
| `on_demand_ip_refresh_seed_on_install` [PLANNED] | — | — | ✓ controls | `true` |

### By trade-off

| Trade-off | Subsystem 1 (Sync) | Subsystem 2 (Async) | Subsystem 3 (Web Cron) |
|---|---|---|---|
| Request-path latency added | +40-300ms first time per IP | 0ms | 0ms (probability gate) |
| Operational setup required | None | None | None (if enabled) |
| Cold-start behavior | Slow first request per bot | Empty cache 24h after install | Empty cache until traffic accumulates |
| Shared-hosting safe | ✓ | ⚠️ shutdown_function can fail | ✓ |
| Determinism | Deterministic per-IP, per-request | Non-deterministic (after first cache) | Non-deterministic (probabilistic) |
| Predictable refresh timing | N/A | TTL-based (24h default) | Min-age based (6h default), triggered by traffic |
| Multi-host coordination | N/A (per-IP caching) | Each host refreshes independently | Requires shared cache for mutex |
| Observability | Cache inspectable | Cache inspectable | Log output + cache inspectable |
| External dependency | System DNS resolver | Cloud provider JSON feeds | Cloud provider JSON feeds |

### By failure scenario

| Scenario | Subsystem 1 | Subsystem 2 | Subsystem 3 |
|---|---|---|---|
| DNS server unreachable | Cache miss → timeout → unverified → CHALLENGE | No effect | No effect |
| Cloud provider JSON endpoint down | No effect | Stale cache used | Stale cache used |
| Cache backend corrupted | Cache miss → fresh DNS | Cache miss → async fetch | Cache miss → next trigger fetches |
| Process killed mid-fetch | No effect (sync completes before response) | Fetch lost, retry next process | Fetch lost, retry on next trigger |
| Negative cache poisoning | Respects 1d TTL, re-verifies after | No effect | No effect |
| Cache backend full | Log + skip (no cache) | Log + skip (no async fetch on next) | Log + skip (no refresh on next) |
| Worker crashes mid-refresh | N/A | Partial cache lost, next process retries | Partial cache lost, next trigger retries |

---

## Recommended Configurations

### 1. Minimal (default — recommended for most sites)

```php
'dns_verification' => [
    'enabled' => true,
    'timeout_ms' => 300,
    'require_forward_confirm' => false,
    'positive_ttl' => 604800,
    'negative_ttl' => 86400,
],
'dynamic_ip_ranges' => [
    'enabled' => true,             // ON by default per your spec
    'ttl' => 86400,
    'feeds' => ['aws', 'cloudflare', 'fastly', 'gcp'],
],
// on_demand_ip_refresh NOT configured (default: disabled)
```

**When**: Most sites. Static ranges cover ~95% of bots; sync DNS catches the rest; async keeps cloud IPs fresh.

### 2. Production with cron (preferred when cron is available)

```php
'dns_verification' => [
    'enabled' => true,
    'timeout_ms' => 200,            // Tighter timeout for production
    'require_forward_confirm' => false,
    'positive_ttl' => 604800,
    'negative_ttl' => 86400,
],
'dynamic_ip_ranges' => [
    'enabled' => true,
    'ttl' => 86400,
    'feeds' => ['cloudflare', 'aws'],   // Only what you actually use
],
```

**Cron**:
```cron
0 */6 * * * php /path/to/bin/update-ip-ranges.php
```

**When**: Production servers behind Cloudflare/AWS with available cron. The cron job pre-warms the cache so the async fetch in Subsystem 2 rarely fires.

### 3. Production, no cron, shared hosting

```php
'dns_verification' => [
    'enabled' => true,
    'timeout_ms' => 300,
    'require_forward_confirm' => false,
    'positive_ttl' => 604800,
    'negative_ttl' => 86400,
],
'dynamic_ip_ranges' => [
    'enabled' => true,
    'ttl' => 86400,
    'feeds' => ['cloudflare'],   // Only provider you use
],
'on_demand_ip_refresh' => [     // [PLANNED]
    'enabled' => true,
    'probability' => 1000,
    'min_age' => 21600,
    'seed_on_install' => true,
],
```

**When**: Production on shared hosting or PaaS without cron. Web cron keeps ranges fresh.

### 4. Maximum defense (PTR spoofing observed)

```php
'dns_verification' => [
    'enabled' => true,
    'timeout_ms' => 300,
    'require_forward_confirm' => true,    // Catches PTR spoofing
    'positive_ttl' => 2592000,            // 30d — verified IPs don't change
    'negative_ttl' => 3600,               // 1h — re-check failures quickly
],
'dynamic_ip_ranges' => [
    'enabled' => true,
    'ttl' => 86400,
    'feeds' => ['cloudflare', 'aws', 'gcp', 'fastly'],
],
```

**When**: High-value targets seeing active bot spoofing attacks. Accept the IPv6 FP risk of forward-confirm.

### 5. Latency-critical API behind AWS ELB

```php
'dns_verification' => [
    'enabled' => false,           // OFF — sync DNS would kill TTFB
],
'dynamic_ip_ranges' => [
    'enabled' => true,             // Still needed for ELB IP recognition
    'ttl' => 86400,
    'feeds' => ['aws'],            // Only ELB ranges matter for this use case
],
// on_demand_ip_refresh stays OFF if you have a scheduler
// (ECS task definition, k8s CronJob, etc.); enable if you don't
```

**When**: API endpoint behind AWS ELB where every millisecond of TTFB matters. Async keeps ELB IPs recognized without adding request-path latency.

### 6. Multi-host cluster with Redis cache, no external scheduler

```php
'dns_verification' => [
    'enabled' => true,
    'timeout_ms' => 300,
    'require_forward_confirm' => false,
    'positive_ttl' => 604800,
    'negative_ttl' => 86400,
],
'dynamic_ip_ranges' => [
    'enabled' => true,
    'ttl' => 86400,
    'feeds' => ['cloudflare', 'aws'],
],
'on_demand_ip_refresh' => [     // [PLANNED]
    'enabled' => true,
    'probability' => 1000,
    'min_age' => 21600,
    'lock_ttl' => 60,             // Shared via Redis — coordinates across hosts
],
```

**When**: Multi-host cluster using Redis cache, no external scheduler available. Redis-backed mutex coordinates refresh across hosts.

---

## Quick-Reference Summary

| Need | Setting to change | Value |
|---|---|---|
| Verify Google/Bing bots are real | `dns_verification_enabled` | `true` |
| Catches PTR spoofing | `dns_verification_require_forward_confirm` | `true` |
| Tolerate slow DNS | `dns_verification_timeout_ms` | `500-1000` |
| Update cloud IP ranges (async) | `dynamic_ip_ranges_enabled` | `true` (default) |
| Use only specific cloud providers | `dynamic_ip_ranges_feeds` | `['cloudflare']` etc. |
| Update cloud IP ranges from cron | `bin/update-ip-ranges.php` | every 6-24h |
| Update cloud IP ranges without cron [PLANNED] | `on_demand_ip_refresh_enabled` | `true` |
| Tune refresh probability [PLANNED] | `on_demand_ip_refresh_probability` | e.g., `500` for higher traffic sites |
| Minimum time between refreshes [PLANNED] | `on_demand_ip_refresh_min_age` | seconds |
| Tune cache lifetimes | `dns_verification_positive_ttl` / `_negative_ttl` | days |

---

## Status of Subsystem 3 (Web Cron)

**Status: PLANNED — not yet implemented.**

The settings described above (`on_demand_ip_refresh_*`) and the `OnDemandRefresher` class are **not yet in the codebase**. They are documented here so that when implementation begins, the design intent is clear and the eventual Configuration schema matches the use cases enumerated above.

When implementing:
1. Add settings to `Configuration` with defaults as documented
2. Create `Util/OnDemandRefresher.php` with `consider_refresh()` method
3. Wire into `BadBehaviour::run_internal()` as a no-op call when disabled
4. Bundle a snapshot JSON file in `config/snapshots/` for cold-start warmup
5. Add install-hook integration for `seed_on_install` (per-adapter)

The three subsystems remain **independent and composable**. Most installations want Subsystems 1 + 2 (the defaults). Subsystem 3 is the right addition when no external scheduler is available.
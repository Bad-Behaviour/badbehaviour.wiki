# About Bad Behaviour

Bad Behaviour prevents spammers from ever delivering their junk, and in many cases, from ever reading your site in the first place. It protects your blog, forum, guestbook, wiki, or content management system from link spam, malicious bots, AI scrapers, and automated attacks.

Bad Behaviour runs before your software on each request. If a spam bot does visit, it receives nothing — and your software never runs. This reduces server CPU time, database activity, and bandwidth spent on robots that are just harvesting your site and delivering junk.

Welcome to the official wiki for **Bad Behaviour 3.0**.

---

## What's New in 3.0?

Version 3.0 is a complete rewrite — modernizing a 10+ year old codebase from procedural PHP to typed PHP 8.2+ with strict types, enums, readonly classes, and PSR-4 autoloading. It ships with a substantially expanded bot registry (~100 bots across **11 populated categories** plus 2 reserved buckets), a cloud-infrastructure safety net, an opt-in dynamic IP-range feed pipeline, and a **pluggable bot registry system** that lets operators tailor the bot set without forking the library.

### Highlights

**🚨 Zero-downtime upgrade**: All 3.0 defaults match 2.x behavior. If you do nothing beyond creating `config/bb_config.php`, your site behaves identically to 2.x — no false positives, no surprise blocks.

**🧩 Pluggable bot registry**: The bot set is now an `RegistryInterface`. Drop a `config/bb_registry.php` to pick a preset (`full` / `minimal` / `verified-only` / `no-ai` / `no-seo` / `eu-only` / `human-only`), exclude categories, drop specific bots, or add your own — no code changes required. For programmatic use, compose `DefaultRegistry`, `FilteredRegistry`, `MergedRegistry`, `InMemoryRegistry`, `CustomRegistry`, and `EmptyRegistry` instances. See [Custom Registries](./Custom-Registries).

**🛡️ Cloud-LB safety net** (always on): CDN / load balancer health probes from Cloudflare, AWS, GCP, Azure, and Fastly are **never** blocked. This is hard-coded — you cannot accidentally turn it off. If you block these probes, your CDN marks your origin as unhealthy and takes your site offline. [Read why this matters →](./FAQ#q-will-bad-behaviour-block-cloudflare--aws--gcp--fastly-health-probes-and-take-my-site-offline)

**🤖 AI crawler control** (opt-in): Granular control over GPTBot, ClaudeBot, Google-Extended, PerplexityBot, Meta-ExternalAgent, Applebot-Extended, and 10+ more. Choose which AI bots to allow, challenge, or block.

**📈 Expanded bot registry**: ~100 verified bots across 11 populated categories including 4 new ones: Feed Readers, Shopping Crawlers, Cloud Infrastructure, and Security Scanners. Each category has sensible default behavior. [See the full registry →](./Bot-Registry)

**⚡ Performance-first architecture**: Lazy-loaded detectors, multi-tier fast paths (static skip → empty UA → whitelist → cloud-LB), and an in-process cache that runs the full detection stack only when those early exits don't apply. The cloud-infrastructure check runs in ~2μs per request.

**🔬 Modern detection gaps closed**:

| Gap | Solution |
|-----|----------|
| Spoofed UA + missing Client Hints | `ClientHintsDetector` — cross-validates `User-Agent` against `Sec-CH-UA`, platform, mobile, full version |
| Stale IP ranges | `IpFeedInterface` + `FeedRegistry` — pulls fresh ranges from Google, Bing, OpenAI, Anthropic, Apple, Perplexity, DuckDuckGo, Amazon, Cloudflare (cron-driven) |
| AI agents mimicking humans | `AgenticBehaviorDetector` — detects think-then-fetch bursts, non-linear navigation, precision targeting |
| HEAD flooding for site mapping | `HeadRequestDetector` — flags site-mapping via HEAD without Referer, per-session floods, per-IP probes (**on by default**) |
| AI training scrapers (asset-only sessions) | `AssetScrapingDetector` — catches scrapers that hit `/img1.png, /img2.png, …` without loading HTML (**on by default**) |
| CDN/LB health probes blocked by mistake | `BotDetector::is_cloud_infrastructure_ip()` — IP-range fast path before UA matching (**hard-coded, always on**) |
| One-size-fits-all registry | `RegistryInterface` + presets (`full` / `minimal` / `verified-only` / `no-ai` / `no-seo` / `eu-only` / `human-only` / `custom`) + category filters + additions |

The first three are **opt-in** so you can roll them out one at a time. The middle two are **on by default** because they target clearly malicious or catastrophic-failure patterns with negligible false-positive risk. The last one is a structural change — wire a different `RegistryInterface` and the rest of the pipeline adapts.

---

## Quick Start by Use Case

### I'm a new user — where do I start?

1. Read [Installation](./Installation) — prerequisites, composer setup, and minimal `bb_config.php`
2. Follow [Configuration → Default profile](./Configuration#configuration-profiles-recommended-starting-point) — matches 2.x behavior exactly
3. (Optional) Customise the bot set with `config/bb_registry.php` — start with `preset: 'minimal'` and add bots you care about. See [Custom Registries](./Custom-Registries).
4. After 1–2 weeks of monitoring, graduate to [Medium profile](./Configuration#profile-medium-production-grade-monitored) by enabling one new detector per week

### I'm behind Cloudflare / AWS / GCP / Fastly — what MUST I read?

1. [Cloud Infrastructure Safety](./Configuration#cloud-infrastructure-safety--read-this-if-youre-behind-a-cdn) — **before deploying**
2. [FAQ → Cloudflare/AWS/GCP/Fastly health probes](./FAQ#q-will-bad-behaviour-block-cloudflare--aws--gcp--fastly-health-probes-and-take-my-site-offline)
3. [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds) — keep CDN ranges current

### I want to drop a category of bots (e.g. no SEO crawlers)

Drop a `config/bb_registry.php` next to your `bb_config.php`:

```php
return [
    'preset'             => 'full',
    'exclude_categories' => ['seo_crawler'],
    'include_categories' => ['cloud_infrastructure'], // safety net
];
```

See [Custom Registries](./Custom-Registries) for presets, filters, additions, and multi-tenant patterns.

### I'm migrating from 2.x

1. [Migration → TL;DR](./Migration#tldr-for-2x-users) — 6-step upgrade path
2. [Migration → Breaking Changes](./Migration#breaking-changes) — INI → PHP array, adapter interface, result codes
3. [Understanding Error Codes → 2.x Mapping](./Understanding-Error-Codes#legacy-2x-code-mapping) — hex codes → semantic strings

### I have an unusual platform (not WordPress, MediaWiki, WackoWiki)

1. [Installation → Composer flow](./Installation#install-via-composer) — adapters for Laravel, Symfony, Slim, and others
2. [Porting Guide](./Porting-Guide) — decision tree for "do I need a custom adapter?"
3. [Writing a Custom Adapter](./Writing-a-Custom-Adapter) — 4 patterns from minimal to production

### I'm getting false positives (legitimate users blocked)

1. [Troubleshooting → Blocking legitimate users](./Troubleshooting#q-bad-behaviour-is-blocking-legitimate-users) — diagnostic flowchart
2. [Understanding Error Codes → per-code resolution](./Understanding-Error-Codes) — what each code means and how to fix
3. [Configuration → Compatibility Matrix](./Configuration#compatibility-matrix) — what breaks at each profile level

---

## How It Works

Bad Behaviour manages to block nearly all malicious traffic **without ever looking at the attack payload**. While it might be useful to do so, for performance reasons, Bad Behaviour does not analyze received attack payloads for content. Instead, it pioneered an **HTTP fingerprinting approach** — it looks at the attacker, not the attack.

For each request, Bad Behaviour analyzes:

- **HTTP headers**: presence, ordering, and content
- **TLS fingerprint (JA3)**: the cryptographic handshake reveals the client library
- **HTTP/2 settings**: protocol-level negotiation parameters
- **IP address**: matches against verified bot ranges, DNSBL, http:BL, GeoIP
- **Behavioral patterns**: request timing, frequency, session shape, asset-loading behavior

A request matches a profile of known malicious or spammy activity, and falls outside the bounds of a normal human browsing the web. If so, the request is blocked. But a way out is provided for human beings with unusual configurations (privacy browsers, corporate proxies, regional ISPs) who may be blocked by mistake — each blocked request receives a **technical support key** that allows the requester, if legitimate, to get self-service help.

### Two overriding design requirements

From day one, Bad Behaviour has had two non-negotiable design requirements:

1. **It must be fast.** Users will get annoyed waiting for their traffic to be screened. Especially since Bad Behaviour screens **all** requests (not just form submissions) to block email harvesters and certain malicious robots, speed is paramount. 3.0's OOP architecture further optimizes this by only loading specific screening checks when the User-Agent demands them. The registry is lazy-indexed and only the entries relevant to the request UA are scanned.

2. **It must block as few legitimate users as possible.** When one is blocked, they must be able to unblock themselves through an action simple and fast enough that they can simply hit the browser's reload button once they've completed the action. The technical support key enables this.

### Why it's "shockingly effective"

Malicious bot authors write their bots on the cheap and have little incentive to code very well. If they could code very well, they probably wouldn't be running bots. Most bot authors don't bother making their bot's TLS handshake, header order, HTTP/2 settings, or behavioral timing look like a real browser — those are exactly the signals Bad Behaviour catches.

---

## Spam & Attack Prevention Strategy

Despite the best efforts of the brightest minds on the Internet, spam and automated attacks aren't going away anytime soon. To be most effective at blocking them, you may need to apply a variety of techniques.

Bad Behaviour is **different from any other anti-spam solution**: it doesn't specifically target spam itself. Rather, it targets the **methods by which spam and attacks are delivered**. It blocks many email address harvesters (less e-mail spam), many automated web site cracking tools (better site security), and many training scrapers for AI models (less unauthorized content reuse).

On high-traffic sites — or those specifically targeted by spammers — bot traffic can exceed your account's bandwidth limits or overload the server. Bad Behaviour prevents both of these situations by blocking malicious activity **as soon as possible, before either bandwidth or CPU are expended** on a request that will turn out to be bogus.

But because Bad Behaviour intends to block **no legitimate users whatsoever**, it must necessarily let some things pass. Consider it your first line of defense, and back it up with a secondary line of defense in the form of a more traditional anti-spam tool for your platform (e.g., Akismet for WordPress comments).

In this way Bad Behaviour saves you time and frustration and gives you peace of mind by turning spam from a colossal nightmare into, well, **not much at all**.

---

## Architecture (3.0)

```
src/
├── BadBehaviour.php              # Main orchestrator
├── Configuration.php             # Typed config with validation
├── Bootstrap.php                 # Single entry point for any PHP app
├── Core/
│   ├── BadBehaviour.php          # Main orchestrator
│   ├── Result.php / ResultCode.php  # Semantic result objects
│   └── Interfaces/
│       ├── AdapterInterface.php  # Host adapter contract
│       ├── CacheInterface.php    # Rate limit/behavior storage
│       ├── LoggerInterface.php   # PSR-3 compatible logging
│       └── GeoIpInterface.php    # MaxMind/ipinfo.io integration
├── Detection/
│   ├── BotDetector.php           # Pluggable registry; cloud-LB fast path BEFORE UA match
│   ├── BlacklistDetector.php     # Malicious UA, URL attacks, form body (form-only)
│   ├── BehavioralDetector.php    # Rate anomalies, rotating UA/IP, think time, headers
│   ├── FingerprintDetector.php   # JA3, H2, header order (opt-in, config-only)
│   ├── RateLimitDetector.php     # Multi-tier rate limiting
│   ├── DnsblDetector.php         # http:BL, Spamhaus, SpamCop
│   ├── ClientHintsDetector.php   # Sec-CH-UA brand/version/platform/mobile validation
│   ├── AgenticBehaviorDetector.php # AI-agent pattern detection
│   ├── HeadRequestDetector.php   # HEAD flooding + Referer check (on by default)
│   └── AssetScrapingDetector.php # asset-only sessions + sequential patterns (on by default)
├── Bot/
│   ├── BotDefinition.php         # Per-bot immutable config
│   ├── BotCategory.php           # 13-case enum with label() + default_action_hint()
│   ├── BotAction.php             # ALLOW / CHALLENGE / BLOCK / LOG_ONLY
│   ├── RegistryInterface.php     # Public contract for any bot registry
│   ├── RegistryFactory.php       # Builder: from_file / from_array / default
│   ├── RegistryTokens.php        # Shared NOISE_TOKENS + MIN_TOKEN_LENGTH (DRY)
│   └── Registry/
│       ├── DefaultRegistry.php   # All ~100 shipped bots extracted
│       ├── InMemoryRegistry.php  # Wrap a user-provided array
│       ├── EmptyRegistry.php     # No-op (humans-only baseline)
│       ├── FilteredRegistry.php  # Keep/exclude filters + category filters
│       ├── MergedRegistry.php    # Compose multiple registries (last-wins)
│       ├── CustomRegistry.php    # Config-array driven, with validation
│       └── Presets.php           # full / minimal / verified-only / no-ai / no-seo / eu-only / human-only / custom
├── Challenge/
│   ├── BuiltinChallenge.php      # Proof-of-work (no external deps)
│   ├── HCaptchaChallenge.php
│   ├── RecaptchaChallenge.php
│   └── TurnstileChallenge.php
├── Adapter/
│   ├── GenericAdapter.php        # Standalone PHP apps
│   ├── MediaWikiAdapter.php      # MediaWiki integration
│   └── WackoWikiAdapter.php      # WackoWiki integration
├── Feeds/                        # Dynamic IP range feeds (opt-in)
│   ├── FeedRegistry.php          # Bot-specific feeds (Google, Bing, OpenAI, etc.)
│   ├── CloudIpRangeProvider.php  # Cloud infra CIDRs (AWS/Cloudflare/Fastly/GCP)
│   └── Adapters/                 # Per-vendor JSON / plain-text parsers
├── Cache/FileCache.php           # File-based CacheInterface impl
├── Util/
│   ├── IpUtil.php                # IPv4/IPv6 CIDR matching
│   ├── HeaderUtil.php            # Header normalization, JA3/JA4 forwarding
│   ├── UaParser.php              # Browser/OS/device/bot/http_tool parsing
│   └── RequestPackage.php        # Immutable request DTO with AJAX/form helpers
└── Exception/
    ├── BlockedException.php
    ├── ChallengeRequiredException.php
    └── ConfigurationException.php
```

The pipeline runs in **strict order** with **early exits** at every level:

```
Whitelist          → skip all detection
  ↓
Static Resource    → skip all detection (CSS/JS/images)
  ↓
Empty UA           → immediate block
  ↓
Cloud Infra IP     → immediate allow (CDN/LB probes)
  ↓
Custom Rules       → user-defined allow/block/challenge/log
  ↓
Bot UA Match       → verified allow, else category action
  ↓
Head Request       → HEAD abuse patterns
  ↓
Client Hints       → UA spoofing detection
  ↓
Blacklist          → attack patterns, malicious UA
  ↓
Asset Scraping     → AI training scrapers
  ↓
Behavioral         → rate, rotating UA/IP, think time, headers
  ↓
Agentic            → AI agent patterns
  ↓
Rate Limit         → per-IP thresholds
  ↓
DNSBL              → external reputation lists
  ↓
Fingerprint        → JA3/H2/header-order (opt-in)
  ↓
Allow              → request proceeds
```

The first three exits (Whitelist, Static Resource, Empty UA) account for ~95% of typical traffic and complete in <1μs each.

---

## Bot Categories (11 populated cases + 2 reserved)

| Category | Default action | Example bots |
|---|---|---|
| `search_engine` | verified → allow, unverified → block | Googlebot, Bingbot, Yandex, Baidu, DuckDuckGo, Naver, Cốc Cốc, mail.ru, Petal (Huawei), Zum, Stract, Marginalia, Centrum (26) |
| `ai_crawler` | depends on `ai_crawlers.*` | GPTBot, ClaudeBot, Gemini, PerplexityBot, Meta-ExternalAgent, Applebot-Extended, GrokBot, MistralBot, Cohere, You.com, Amazon, Semantic Scholar, Diffbot, BrightData (default **BLOCK**) (16) |
| `social_crawler` | verified → allow, unverified → log_only | Facebook, Twitter/X, Kakao, LINE, WeChat, Notion, … (13) |
| `seo_crawler` | verified → default_action, unverified → block | Ahrefs, Semrush, MJ12bot, Similarweb, Seobility, Botify, Siteimprove, Lumar, Oncrawl, Screaming Frog, ContentKing (12) |
| `archive_crawler` | verified → allow | Internet Archive, Common Crawl, UKWA, BnF, DNB, KB-NL, FOSSies, IABot |
| `monitoring` | verified → allow | UptimeRobot, Pingdom, StatusCake, GTmetrix, Lighthouse (5) |
| `feed_reader` *(new)* | allow (verified-only) | Feedly, Apple News, Google News, Inoreader, Flipboard, NewsBlur (6) |
| `shopping_crawler` *(new)* | allow (verified-only) | Google Shopping, Bing Shopping, Pinterest Shopping, Facebook Catalog, Shopify (5) |
| `cloud_infrastructure` *(new)* | **HARD allow** | Cloudflare, AWS ELB, GCP LB, Azure, Fastly health probes (5) |
| `security_scanner` *(new)* | log_only | Qualys, Detectify, Rapid7, Shodan, Censys (5) |
| `residential_proxy` *(new)* | block | Bright Data (residential proxy network) |
| `malicious` | hard block | (no built-in entries; bucket for user rules) |
| `unknown` | (fallback) | Anything not matched above falls through to behavioral + blacklist checks |

The bot set is **pluggable** — pick a preset, exclude categories, drop bots, add your own via `config/bb_registry.php`. See [Bot Registry](./Bot-Registry) for the full per-bot reference and [Custom Registries](./Custom-Registries) for configuration.

---

## Cloud Infrastructure Safety — read this if you're behind a CDN

If your site sits behind **Cloudflare, AWS ELB/ALB, GCP Load Balancer, Azure Front Door, or Fastly**, the load balancer periodically sends health-check probes to your origin. These probes come from the CDN's IP ranges, often with generic UAs like `ELB-HealthChecker/1.0`, `GoogleHC`, or `curl/7.x`.

**If Bad Behaviour blocks these probes**, your CDN marks your origin as "unhealthy" and **takes your site offline** — a much bigger outage than the bot traffic would have caused.

3.0's solution has two layers:

1. **Static IP ranges** ship in the `DefaultRegistry` for all five major CDNs (`cloudflare_health`, `aws_elb_health`, `google_cloud_health`, `azure_health`, `fastly_health`). These work out-of-the-box.
2. **`CloudIpRangeProvider`** pulls **fresh** CIDR lists from official AWS / Cloudflare / Fastly / GCP feeds when `dynamic_ip_ranges.enabled = true`. Cached 24h with a 7-day stale fallback.

`BotDetector::is_cloud_infrastructure_ip()` is the **first check** in the bot pipeline. It runs **before any UA matching**, reading `cloud_infrastructure()` from whatever `RegistryInterface` is currently in use. Any IP matching a known cloud range short-circuits to `ALLOW` regardless of UA. **This safety net is hard-coded — you cannot accidentally turn it off**, and `cloud_infrastructure` cannot be added to `bot_categories.blocked[]`.

> ⚠️ If you switch to a custom registry (preset `human-only` or `custom`), you **must** still include cloud-infrastructure bots — either via `additions` or by adding them to `bots` yourself. The shipped `config/bb_registry.php` enforces this with `include_categories: ['cloud_infrastructure']`.

See [Configuration → Cloud Infrastructure Safety](./Configuration#cloud-infrastructure-safety--read-this-if-youre-behind-a-cdn) for full details.

---

## Configuration Profiles at a Glance

| | Default | Medium | Strict |
|---|---|---|---|
| Compatibility | All browsers & tools | Modern browsers + most tools | Chromium 89+ / Firefox 100+ / Safari 15+ |
| False positive risk | 🟢 Minimal | 🟡 Low (monitor 1–2 weeks per feature) | 🔴 High (full FP audit first) |
| Best for | 2.x migration, shared hosting, public CMS | Production sites with monitoring | Internal APIs, paid content, abuse targets |
| Head / asset / cloud-LB safety | ✅ all on by default | ✅ | ✅ |

**Every profile** keeps CDN/LB health probes safe — the cloud-infrastructure fast path is hard-coded and cannot be disabled.

See [Configuration](./Configuration) for full profile configs and per-setting rationale.

---

## Breaking Changes from 2.x

- **Minimum PHP version**: 8.2
- **All procedural `.inc.php` files replaced** with OOP classes in `src/`
- **Hex result codes** (e.g., `'17f4e8c8'`) replaced with semantic `ResultCode` enum
- **Configuration format** changed from INI to **PHP array** (`bb_config.php`) — `settings.ini` no longer supported
- **Adapter interface expanded** with new required methods (`CacheInterface` for rate limits / behavioral storage)
- **Database schema updated** with new columns (`bot_category`, `ja3`, `header_order_hash`, `asn`, `country`, `request_time_ms`)
- **Custom adapters** must implement new `AdapterInterface` and `CacheInterface` methods
- **Bot registry is now pluggable** — operators can pick a preset (`full` / `minimal` / `no-ai` / …), exclude categories, or replace the registry entirely via `config/bb_registry.php` or a custom `RegistryInterface` implementation. No code changes required for the default case.

> **Good news**: legacy entry points (`bad-behaviour-wackowiki.php`, etc.) work unchanged and behave exactly like 2.x. New defaults match 2.x behavior — no config changes needed for a drop-in upgrade.

See [Migration](./Migration) for the full upgrade guide.

---

## Other 3.0 Changes Worth Noting

- **Cloud-infrastructure safety net** is hard-coded in `BotDetector::determine_action()`: `cloud_infrastructure` cannot be added to `bot_categories.blocked[]`. Trying to do so is silently ignored for safety.
- **Pluggable registry**: `Bot\RegistryInterface` defines the contract; `DefaultRegistry`, `InMemoryRegistry`, `EmptyRegistry`, `FilteredRegistry`, `MergedRegistry`, `CustomRegistry`, and `Presets` are the shipped implementations. `RegistryFactory` builds a registry from `config/bb_registry.php`, an array, or a default.

---

## Quick Links

**Start here**
- [Installation](./Installation) — prerequisites, composer setup, minimal config
- [Configuration](./Configuration) — full settings reference + profiles
- [Custom Registries](./Custom-Registries) — presets, filters, additions

**Reference**
- [Bot Registry](./Bot-Registry) — ~100 bots, per-bot verification details
- [Understanding Error Codes](./Understanding-Error-Codes) — what each `blocked.*` code means
- [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds) — keep IP ranges fresh

**Operations**
- [FAQ](./FAQ) — frequently asked questions
- [Troubleshooting](./Troubleshooting) — symptom-based diagnostics

**Extending**
- [Porting Guide](./Porting-Guide) — when you need a custom adapter
- [Writing a Custom Adapter](./Writing-a-Custom-Adapter) — 4 patterns from minimal to production

**Migration**
- [Migration](./Migration) — 2.x → 3.0 upgrade guide
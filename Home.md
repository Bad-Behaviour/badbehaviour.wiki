# Bad Behaviour

Bad Behaviour prevents spammers from ever delivering their junk, and in many cases, from ever reading your site in the first place.

Welcome to the official wiki for Bad Behaviour 3.0.

---

## What's New in 3.0?

Version 3.0 is a complete rewrite of Bad Behaviour, modernizing the 10+ year old codebase from procedural PHP to a clean, typed PHP 8.2+ architecture with modern bot detection capabilities. It ships with a substantially expanded bot registry (~80 bots across **11 categories**), a cloud-infrastructure safety net, and an opt-in dynamic IP-range feed pipeline.

### Core changes

* **Complete Rewrite** — modern PHP 8.2+ with strict typing, enums, readonly classes, PSR-4 autoloading
* **PHP-array configuration** (`bb_config.php`) — typed values, no INI parsing ambiguity, full IDE support
* **AI Crawler Control** — granular control over GPTBot, ClaudeBot, Google-Extended, PerplexityBot, Meta AI, Applebot-Extended, and more
* **AI/ML-Ready Fingerprinting** — JA3 TLS, HTTP/2 settings, header order (config-driven, opt-in, zero false positives)
* **Advanced POST Body Inspection** — SQLi, XSS, command injection, Log4Shell, Spring4Shell, SSRF, path traversal
* **Behavioral Analysis** — rate anomalies, rotating User-Agents/IPs, URL enumeration, missing headers, timing analysis
* **Multi-Tier Rate Limiting** — global, per-minute, POST, and login endpoints with adapter-backed storage
* **IPv6 Support** — full CIDR matching with binary comparison fallback (no GMP required)
* **Challenge System** — builtin proof-of-work, hCaptcha, reCAPTCHA v3, Cloudflare Turnstile
* **Structured JSON Logging** — SIEM-ready logging with semantic result codes
* **Expanded Bot Registry** — **~80 bots across 11 categories**: Search, AI, Social, SEO, Archive, Monitoring, plus four new categories (Feed Reader, Shopping Crawler, Cloud Infrastructure, Security Scanner)
* **Legacy-Compatible Defaults** — zero false positives on AJAX, JSON APIs, file uploads, curl/wget — works like 2.x out of the box

### Detection gaps closed in 3.0

| Gap | Solution |
|-----|----------|
| Spoofed UA + missing Client Hints | `ClientHintsDetector` — cross-validates `User-Agent` against `Sec-CH-UA`, platform, mobile, full version |
| Stale IP ranges | `IpFeedInterface` + `FeedRegistry` — pulls fresh ranges from Google, Bing, OpenAI, Anthropic, Apple, Perplexity, DuckDuckGo, Amazon, Cloudflare (**experimental**, cron-driven) |
| AI agents mimicking humans | `AgenticBehaviorDetector` — detects think-then-fetch bursts, non-linear navigation, precision targeting |
| HEAD flooding for site mapping | `HeadRequestDetector` — flags site-mapping via HEAD without Referer, per-session floods, per-IP probes (**on by default**, low FP risk) |
| AI training scrapers (asset-only sessions) | `AssetScrapingDetector` — catches scrapers that hit `/img1.png, /img2.png, …` without loading the HTML page that references them (**on by default**, low FP risk) |
| **CDN/LB health probes blocked by mistake** | `BotDetector::is_cloud_infrastructure_ip()` — IP-range fast path **before** UA matching; **never** blocks Cloudflare/AWS/GCP/Azure/Fastly probes (hard-coded, always on) |

The first three are **opt-in**. The last three are **on by default** because they target clearly malicious or catastrophic-failure patterns with negligible false-positive risk.

### Configuration profiles at a glance

| | Default | Medium | Strict |
|---|---|---|---|
| Compatibility | All browsers & tools | Modern browsers + most tools | Chromium 89+ / Firefox 100+ / Safari 15+ |
| False positive risk | 🟢 Minimal | 🟡 Low (monitor 1–2 weeks per feature) | 🔴 High (full FP audit first) |
| Best for | 2.x migration, shared hosting, public CMS | Production sites with monitoring | Internal APIs, paid content, abuse targets |
| Head / asset / cloud-LB safety | ✅ all on by default | ✅ | ✅ |

**Every profile** keeps CDN/LB health probes safe — the cloud-infrastructure fast path is hard-coded and cannot be disabled.

See [Configuration](Configuration) for full profile configs and per-setting rationale.

### BREAKING CHANGES from 2.x

- Minimum PHP version now 8.2
- All procedural `.inc.php` files replaced with OOP classes in `src/`
- Hex result codes (e.g. `'17f4e8c8'`) replaced with semantic `ResultCode` enum
- Configuration format changed from INI to **PHP array** (`bb_config.php`) — `settings.ini` no longer supported
- Adapter interface expanded with new required methods (`CacheInterface` for rate limits / behavioral)
- Database schema updated with new columns (`bot_category`, `ja3`, `header_order_hash`, `asn`, `country`)
- Custom adapters must implement new `AdapterInterface` and `CacheInterface` methods

> **Good news**: legacy entry points (`bad-behaviour-wackowiki.php`, etc.) work unchanged and behave exactly like 2.x. New defaults match 2.x behavior — no config changes needed for a drop-in upgrade.

### Other 3.0 changes worth noting

- **`PetalBot`** has been reclassified from `seo_crawler` to `search_engine` (now a real Huawei Search engine).
- **`BotCategory` is now an 11-case enum** (was 8): adds `FEED_READER`, `SHOPPING_CRAWLER`, `CLOUD_INFRASTRUCTURE`, `SECURITY_SCANNER`. Each case gets `label()` and `default_action_hint()` helpers.
- **`BrightData`** defaults to `BLOCK` (not `CHALLENGE`) — it's a residential proxy network, not a benign AI crawler.
- **Cloud-infrastructure safety net** is hard-coded in `BotDetector::determine_action()`: `cloud_infrastructure` cannot be added to `bot_categories.blocked[]`. Trying to do so is silently ignored for safety.

---

## Architecture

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
│       ├── LoggerInterface.php   # PSR-3 compatible logging
│       ├── CacheInterface.php    # Rate limit/behavior storage
│       └── GeoIpInterface.php    # MaxMind/ipinfo.io integration
├── Detection/
│   ├── BotDetector.php           # 80+ known bots; cloud-LB fast path BEFORE UA match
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
│   ├── BotDefinition.php
│   ├── BotCategory.php           # 11 cases: SEARCH_ENGINE, AI_CRAWLER, SOCIAL_CRAWLER,
│   │                             #               SEO_CRAWLER, ARCHIVE_CRAWLER, MONITORING,
│   │                             #               MALICIOUS, UNKNOWN,
│   │                             #               FEED_READER, SHOPPING_CRAWLER,
│   │                             #               CLOUD_INFRASTRUCTURE, SECURITY_SCANNER
│   ├── BotAction.php
│   └── Registry.php              # 80+ known bots; label() + default_action_hint() helpers
├── Challenge/
│   ├── ChallengeInterface.php
│   ├── BuiltinChallenge.php      # Proof-of-work
│   ├── HCaptchaChallenge.php
│   ├── RecaptchaChallenge.php
│   └── TurnstileChallenge.php
├── Adapter/
│   ├── GenericAdapter.php        # Standalone PHP apps
│   ├── MediaWikiAdapter.php      # MediaWiki integration
│   └── WackoWikiAdapter.php      # WackoWiki integration
├── Feeds/                        # Dynamic IP range feeds
│   ├── IpFeedInterface.php
│   ├── FeedRegistry.php          # Bot-specific feeds (Google, Bing, OpenAI, etc.)
│   ├── CloudIpRangeProvider.php  # Cloud infra CIDRs (AWS/Cloudflare/Fastly/GCP)
│   ├── CachedFeedDecorator.php
│   └── Adapters/
│       ├── AbstractJsonFeed.php
│       ├── GoogleJsonFeed.php
│       ├── BingJsonFeed.php
│       ├── OpenAIJsonFeed.php
│       ├── AnthropicJsonFeed.php
│       ├── AppleJsonFeed.php
│       ├── GenericJsonFeed.php
│       └── PlainTextFeed.php
├── Util/
│   ├── IpUtil.php                # IPv4/IPv6 CIDR matching
│   ├── HeaderUtil.php            # Header normalization
│   ├── UaParser.php              # Browser/OS/device/bot/http_tool parsing
│   └── RequestPackage.php        # Immutable request DTO with AJAX/form helpers
└── Exception/
    ├── BlockedException.php
    ├── ChallengeRequiredException.php
    └── ConfigurationException.php
```

---

## Bot Categories (11 cases)

The expanded registry covers:

| Category | Default action | Examples |
|---|---|---|
| `search_engine` | verified → allow, unverified → block | Google, Bing, Yandex, Baidu, DuckDuckGo, Naver, Cốc Cốc, mail.ru, Petal, Zum, Stract, Marginalia, … (25+) |
| `ai_crawler` | per `ai_crawlers.*` | GPTBot, ClaudeBot, Gemini, Perplexity, Meta, Apple, Grok, Mistral, Cohere, You.com, Amazon, Semantic Scholar, Diffbot, BrightData (default `BLOCK`) |
| `social_crawler` | verified → allow, unverified → log_only | Facebook, Twitter/X, LinkedIn, Discord, Slack, Telegram, Kakao, LINE, WeChat, Notion, … (13+) |
| `seo_crawler` | verified → default, unverified → block | Ahrefs, Semrush, MJ12, Similarweb, Seobility, Botify, Siteimprove, Lumar, Oncrawl, Screaming Frog, ContentKing (12+) |
| `archive_crawler` | verified → allow | Internet Archive, Common Crawl, UKWA, BnF, DNB, KB-NL |
| `monitoring` | verified → allow | UptimeRobot, Pingdom, StatusCake, GTmetrix, Lighthouse |
| **`feed_reader`** *(new)* | allow (verified-only) | Feedly, Apple News, Google News, Inoreader, Flipboard, NewsBlur |
| **`shopping_crawler`** *(new)* | allow (verified-only) | Google Shopping, Bing Shopping, Pinterest Shopping, Facebook Catalog, Shopify |
| **`cloud_infrastructure`** *(new)* | **HARD allow — never blocked** | Cloudflare, AWS ELB, GCP LB, Azure, Fastly health probes |
| **`security_scanner`** *(new)* | log_only | Qualys, Detectify, Rapid7, Shodan, Censys |
| `malicious` | hard block | Known-bad actors |

See [Bot Registry](Bot-Registry) for the full per-bot reference.

---

## Cloud Infrastructure Safety — **read this if you're behind a CDN**

If your site sits behind **Cloudflare, AWS ELB/ALB, GCP Load Balancer, Azure Front Door, or Fastly**, the load balancer periodically sends health-check probes to your origin. These probes come from the CDN's IP ranges, often with generic UAs like `ELB-HealthChecker/1.0`, `GoogleHC`, or `curl/7.x`.

**If Bad Behaviour blocks these probes**, your CDN marks your origin as "unhealthy" and **takes your site offline** — a much bigger outage than the bot traffic would have caused.

**3.0's solution** has two layers:

1. **Static IP ranges** ship in the registry for all five major CDNs (`cloudflare_health`, `aws_elb_health`, `google_cloud_health`, `azure_health`, `fastly_health`). These work out-of-the-box with `enable_dynamic_ip_ranges = false`.
2. **`CloudIpRangeProvider`** pulls **fresh** CIDR lists from official AWS/Cloudflare/Fastly/GCP feeds when `dynamic_ip_ranges.enabled = true`. Cached 24h with a 7-day stale fallback.

`BotDetector::is_cloud_infrastructure_ip()` is the **first check** in the bot pipeline. It runs **before UA matching**. Any IP matching a known cloud range short-circuits to `ALLOW` regardless of UA. This is hard-coded — you cannot accidentally turn it off.

See [Configuration → Cloud Infrastructure Safety](Configuration#cloud-infrastructure-safety--read-this-if-youre-behind-a-cdn) for full details.

---

## Quick Links

* [Installation](Installation)
* [Configuration](Configuration)
* [Bot Registry](Bot-Registry) — full per-bot reference
* [Writing a Custom Adapter](Writing-a-Custom-Adapter)
* [Understanding Error Codes](Understanding-Error-Codes)
* [Dynamic IP Range Feeds](Dynamic-IP-Range-Feeds) — experimental IP-range refresh pipeline
* [Migration](Migration) (2.x → 3.0)
* [Troubleshooting](Troubleshooting)
* [Frequently Asked Questions](FAQ)
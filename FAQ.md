# Frequently Asked Questions

## Q: I have been blocked by Bad Behaviour! What do I do?

A: In rare circumstances, Bad Behaviour may block actual human visitors. Bad Behaviour was designed to target robots, not people. If this happens, the profile presented by your browser matched that seen from actual malicious bots. In some cases, this is caused by over-aggressive personal firewall/browser privacy software. In other cases, this is caused by improperly configured Web proxy server software.

First, make a note of the technical support key and e-mail address shown on the error page. Then click the link to "fix it yourself" for suggestions on how you may be able to resolve the problem.

If you continue to have trouble, contact the e-mail address on the error page and be sure to provide the technical support key. This will allow the site administrator to tell you what you need to do to resolve the problem.

## Q: Will Bad Behaviour cause my site to load more slowly?

A: A few milliseconds at most — you won't notice it. Bad Behaviour uses lazy loading: only the detectors needed to analyze a given request are loaded. The pipeline is layered with cheap fast-paths at the front (static-skip, empty-UA, whitelist, cloud-LB) so the full detector stack only runs when those early exits don't apply.

The cloud-infrastructure fast path (a static IP-range check against known CDN/LB ranges) is the most performance-critical addition in 3.0 — it runs in **~2 μs** per request, well within budget for any traffic level.

See [Configuration → Performance](./Configuration#performance-performance) for the static-skip rules and [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds) for cron-driven cache warmup.

## Q: Will Bad Behaviour reduce my site's bandwidth usage?

A: Absolutely! This is one of the reasons for Bad Behaviour's existence. By preventing spambots and other malicious bots from ever accessing any of your pages, your bandwidth usage and server load will drop significantly. How much depends on how many malicious bots visit your site regularly. On higher-traffic sites which pay a premium for bandwidth or CPU time, this may well decrease your web hosting bill.

## Q: Does Bad Behaviour block search engines such as Google?

A: No. Bad Behaviour permits search engines which respect [robots.txt](https://www.robotstxt.org/) and do not make verifiable DNS/IP claims of identity. **3.0 ships with 26 verified search engines**, including:

| Region | Engines |
|---|---|
| Global | Googlebot, Bingbot, DuckDuckGo, Brave, Kagi, Applebot, Mojeek, Wiby, FOSSies, Stract, Marginalia |
| Russia / CIS | Yandex, mail.ru, Rambler |
| China | Baidu, Sogou, 360 Spider (Qihoo), ByteDance, Shenma |
| Korea | Naver, Daum, Zum |
| Vietnam | Cốc Cốc |
| Czech | Seznam, Centrum / Sklik |
| Huawei ecosystem | PetalBot |

The registry is pluggable: drop a `config/bb_registry.php` next to `bb_config.php` and pick a preset (`minimal`, `verified-only`, `eu-only`, …), exclude categories, drop specific bots, or add your own. See [Custom Registries](./Custom-Registries).

If you notice that a search engine crawler has been blocked by Bad Behaviour, you can be certain that it was wasting your resources, not obeying robots.txt, or both.

If you notice that a search engine crawler has been blocked by Bad Behaviour, you can be certain that it was wasting your resources, not obeying robots.txt, or both.

## Q: Does Bad Behaviour block AI crawlers?

A: By default, Bad Behaviour 3.0 challenges unverified AI crawlers (GPTBot, ClaudeBot, Google-Extended, PerplexityBot, etc.) and **blocks** unverified ones when `block_unverified_ai = true`. You can configure which AI crawlers to allow in `config/bb_config.php`:

```php
'ai_crawlers' => [
    'allowed' => [
        'GPTBot',
        'ClaudeBot',
        'Google-Extended',
        'PerplexityBot',
        'GrokBot',
        'MistralBot',
        'YouBot',
        'Meta-ExternalAgent',
        'Applebot-Extended',
    ],
    'block_unverified' => true,
    'strict'           => false,
],
```

3.0 ships with **15+ AI crawlers** in the registry, including recent entrants like Amazonbot, Semantic Scholar, and Diffbot. **BrightData** is a special case: it's a residential proxy network widely used for AI scraping, so it defaults to `BLOCK` rather than `challenge`.

Verified AI crawlers (those that pass DNS/IP verification) not in the allow list receive a challenge by default, or are blocked if `'strict' => true`.

To keep the bot registry current with new IP ranges from official AI-provider feeds, enable [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds) (experimental, requires cron).

## Q: Will Bad Behaviour block Cloudflare / AWS / GCP / Fastly health probes and take my site offline?

A: **No** — this is one of the most important safety guarantees in 3.0.

If your site sits behind **Cloudflare, AWS ELB/ALB, GCP Load Balancer, Azure Front Door, or Fastly**, the load balancer periodically sends health-check probes to your origin. These probes come from the CDN's IP ranges with generic UAs like `ELB-HealthChecker/1.0`, `GoogleHC`, or `curl/7.x`.

**If Bad Behaviour blocks these probes, your CDN marks your origin as unhealthy and takes your site offline** — a much bigger outage than the bot traffic would have caused.

The protection has two layers:

1. **Static IP ranges** ship in the registry for all five major cloud providers (`cloudflare_health`, `aws_elb_health`, `google_cloud_health`, `azure_health`, `fastly_health`). These work out-of-the-box.
2. **`CloudIpRangeProvider`** pulls fresh CIDR lists from official AWS/Cloudflare/Fastly/GCP feeds when `dynamic_ip_ranges.enabled = true`. Cached 24h with a 7-day stale fallback.

`BotDetector::is_cloud_infrastructure_ip()` is the **first check** in the bot pipeline. It runs **before** any UA matching. Any IP matching a known cloud range short-circuits to `ALLOW` regardless of UA. **This safety net is hard-coded — you cannot accidentally turn it off**, and `cloud_infrastructure` cannot be added to `bot_categories.blocked[]`.

**Verification:**

```php
use BadBehaviour\Bot\RegistryFactory;
use BadBehaviour\Util\IpUtil;

$registry = RegistryFactory::from_file();

foreach ($registry->cloud_infrastructure() as $id => $def) {
    // $def->default_action === BotAction::ALLOW (enforced)
    // $def->robots_txt_token === null  (no robots.txt governance)
    // $def->ip_ranges is non-empty OR dynamic loading is enabled
}

IpUtil::match_cidr('173.245.48.1', '173.245.48.0/20');  // true (Cloudflare IP)
```

> The cloud fast path reads `cloud_infrastructure()` from whatever `RegistryInterface` is in use. If you swap to a custom registry (`preset: 'human-only'` or `custom`), your config MUST keep cloud-infrastructure bots — see [Custom Registries](./Custom-Registries).

If your CDN isn't on the list, please [open an issue](https://github.com/Bad-Behaviour/badbehaviour/issues) — adding a new cloud provider is a 30-line patch.

See [Configuration → Cloud Infrastructure Safety](./Configuration#cloud-infrastructure-safety--read-this-if-youre-behind-a-cdn) for full details.

## Q: Does Bad Behaviour block RSS readers like Feedly or product crawlers like Google Shopping?

A: No. 3.0 introduces two new categories that are **default-allow** because blocking them hurts you:

- **`feed_reader`** — Feedly, Apple News, Google News, Inoreader, Flipboard, NewsBlur. These bring real users (a Feedly subscriber clicks through to the original article) and often get caught by aggressive spam filters that mistake them for scrapers.
- **`shopping_crawler`** — Google Shopping, Bing Shopping, Pinterest Shopping, Facebook Catalog, Shopify. These are **revenue-critical** for merchants — blocking them makes your products invisible on Google Shopping and Meta surfaces.

Both categories default to verified-allow and appear in `bot_categories.allowed[]`. You can opt out by removing them from `allowed[]` and adding them to `blocked[]` or `challenge[]`, but you almost certainly don't want to.

## Q: Does Bad Behaviour block security scanners like Shodan or Censys?

A: No — they're logged but never blocked. 3.0 introduces the `security_scanner` category (Qualys, Detectify, Rapid7, Shodan, Censys) which defaults to `log_only`. These vendors routinely scan the entire internet as part of legitimate research or paid audits; blocking them doesn't make you more secure, it just blinds you to what they're seeing.

If a specific scanner is hammering you and you want to slow it down, move the category from `log_only[]` to `challenge[]`:

```php
'bot_categories' => [
    'challenge' => ['security_scanner'],
],
```

## Q: How can I audit/log permitted bots without blocking them?

A: Use `action: 'log'` in `custom_rules`. These rules return `null` from the evaluator so the request continues through the full detection pipeline, and the rule ID is recorded in `Result::metadata['rule_id']` for downstream log filtering.

```php
'custom_rules' => [
    [
        'type'    => 'ua_regex',
        'value'   => '/Googlebot|Bingbot|DuckDuckBot/i',
        'action'  => 'log',
        'id'      => 'audit_search_engines',
    ],
    [
        'type'    => 'ua_contains',
        'value'   => 'GPTBot',
        'action'  => 'log',
        'id'      => 'audit_gptbot',
    ],
    [
        'type'    => 'ua_contains',
        'value'   => 'Feedly',
        'action'  => 'log',
        'id'      => 'audit_feedly',
    ],
    [
        'type'    => 'ua_contains',
        'value'   => 'Shodan',
        'action'  => 'log',
        'id'      => 'audit_shodan',
    ],
],
```

See [Configuration → Custom Rules](./Configuration#custom-rules-custom_rules) for more examples.

## Q: A spammer got past Bad Behaviour! What now?

A: Bad Behaviour targets robots which leave spam on blogs, forums, and other PHP-based software. If a spambot was able to post successfully, please check the following first.

Is Bad Behaviour properly installed and enabled? Many reports of spammers getting past Bad Behaviour turn out to be cases where Bad Behaviour had been disabled or not installed properly.

If the above did not solve your problem, then please enable verbose logging, wait for the spammer to post once more, and then copy the Bad Behaviour verbose log entries matching the spammer's IP address. Please report this on [GitHub Issues](https://github.com/Bad-Behaviour/badbehaviour/issues) along with the log entry details.

## Q: I don't use WordPress or MediaWiki; can I still use Bad Behaviour?

A: Yes! As part of Bad Behaviour's modular 3.0 design, we have provided a `GenericAdapter` out of the box, and a simple `BadBehaviour\Core\Interfaces\AdapterInterface` that allows you to easily port Bad Behaviour to virtually any PHP-based blog, forum, wiki or CMS. Check out the [Writing a Custom Adapter](./Writing-a-Custom-Adapter) guide for instructions.

## Q: Does Bad Behaviour work with Cloudflare?

A: Yes. You need two things:

**1. Enable reverse proxy mode** so Bad Behaviour sees the real client IP, not Cloudflare's:

```php
'reverse_proxy' => [
    'enabled'   => true,
    'header'    => 'CF-Connecting-IP',
    'addresses' => [
        '173.245.48.0/20',
        '103.21.244.0/22',
        // ... add all Cloudflare IP ranges
    ],
],
```

> ⚠️ **Never enable `enabled=true` without `addresses[]`** — allows IP spoofing.

**2. Cloudflare health probes pass through automatically.** The cloud-infrastructure fast path (`BotDetector::is_cloud_infrastructure_ip()`) checks every request IP against known Cloudflare/AWS/GCP/Azure/Fastly ranges **before** any UA matching, and short-circuits to `ALLOW`. You don't need to do anything — it's hard-coded and cannot be disabled.

For a complete list of Cloudflare ranges and an explanation of the cloud-LB safety net, see [Configuration → Cloud Infrastructure Safety](./Configuration#cloud-infrastructure-safety--read-this-if-youre-behind-a-cdn).

## Q: Does Bad Behaviour block legitimate users with VPNs?

A: Bad Behaviour does not block based on VPN usage alone. However, if a VPN IP address is listed on a DNSBL (Spamhaus, SpamCop) or has a high http:BL threat score, it may be blocked. You can whitelist specific IP ranges or ASNs in `config/bb_whitelist.conf`.

## Q: Which configuration profile should I start with?

A: See [Configuration → Configuration Profiles](./Configuration#configuration-profiles-recommended-starting-point). In short:

- **Default** — drop-in 2.x replacement, all AJAX / uploads / HTTP tools work. Head request and asset scraping detection are on (low FP risk). Cloud LB probes are always allowed.
- **Medium** — production-grade, adds Client Hints validation + agentic detection (roll out one feature per week).
- **Strict** — high-security / API-only, may break AJAX/JSON apps and old browsers.

If you're migrating from 2.x or shared hosting, start with Default. After 1–2 weeks of monitoring, graduate to Medium.

If you're behind Cloudflare / AWS ALB / GCP LB / Fastly / Azure Front Door, **every profile** keeps your CDN/LB probes safe — the cloud-infrastructure fast path is always on.

## Q: Will enabling Client Hints validation break Firefox users?

A: No. Client Hints validation only checks browsers that claim to be Chromium-based (Chrome 89+, Edge, Brave, Vivaldi, Opera 75+). Firefox and Safari do not send `Sec-CH-UA` headers by design, and Bad Behaviour ignores them entirely — they continue to work as before.

The FP risk is for **Electron apps** (Slack, VS Code, Discord) which send Chrome UA but no `Sec-CH-UA` headers. Add them to your whitelist if needed:

```ini
; config/bb_whitelist.conf
[useragent]
electron_apps = "^Mozilla/.*Electron/.*Chrome/[\\d.]+$"
```

## Q: How do I keep the bot registry current with new IP ranges?

A: 3.0 supports **dynamic IP range feeds** that pull fresh CIDR lists from official vendor endpoints.

**Two independent feed pipelines:**

1. **Bot-specific feeds** (`FeedRegistry`) — Googlebot, Bingbot, GPTBot, ClaudeBot, Applebot, PerplexityBot, DuckDuckGo, Amazonbot, Cloudflare v4/v6.
2. **Cloud-provider feeds** (`CloudIpRangeProvider`) — AWS, Cloudflare, Fastly, GCP. Used by the BotDetector cloud fast path. (Azure's JSON shape differs from the others and is currently a TODO; `azure_health` uses the static ranges shipped with the registry.)

**Enable:**

```php
'enable_dynamic_ip_ranges' => true,
'dynamic_ip_ranges' => [
    'enabled' => true,
    'ttl'     => 86400,
    'feeds'   => ['aws', 'cloudflare', 'fastly', 'gcp'],
],
```

**Run via cron** (every 6 hours is typical):

```bash
0 */6 * * * php /path/to/badbehaviour/bin/update-ip-ranges.php >> /var/log/badbehaviour-feeds.log 2>&1
```

The CLI script supports `--dry-run`, `--feeds=LIST`, and `--ttl=SECONDS` for selective refreshes and testing.

**Why is this marked experimental?** Known issues:
1. Caching boundaries in multi-server deployments (file cache doesn't share; use the MediaWiki adapter's WAN cache for production)
2. Feed shape changes (vendors occasionally add new fields; parsers must be tolerant)
3. Cold-start latency (first request after TTL expiry triggers fetches unless cron runs in time)
4. CA bundle portability in containers

See [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds) for full details and troubleshooting.

## Q: What's in the bot registry? How many bots are supported?

A: 3.0 ships with **~100 verified bots** across **11 populated categories** (plus 2 reserved buckets, `MALICIOUS` and `UNKNOWN`):

| Category | Count | Examples |
|---|---|---|
| `search_engine` | 26 | Google, Bing, Yandex, Baidu, DuckDuckGo, Brave, Kagi, plus 10+ regional (Cốc Cốc, mail.ru, Petal, Zum, Stract, Marginalia, Centrum…) |
| `ai_crawler` | 15 | GPTBot, Claude, Gemini, Perplexity, Meta, Apple, Grok, Mistral, Cohere, You.com, Amazon, Semantic Scholar, Diffbot |
| `social_crawler` | 13 | Facebook, Twitter/X, LinkedIn, Discord, Slack, Telegram, WhatsApp, Pinterest, Reddit, Kakao, LINE, WeChat, Notion |
| `seo_crawler` | 12 | Ahrefs, Semrush, MJ12, DotBot, Similarweb, Seobility, Botify, Siteimprove, Lumar, Oncrawl, Screaming Frog, ContentKing |
| `archive_crawler` | 7 | Common Crawl, Internet Archive, UKWA, BnF, DNB, KB-NL, FOSSies, IABot |
| `monitoring` | 5 | UptimeRobot, Pingdom, StatusCake, GTmetrix, Lighthouse |
| `feed_reader` *(new)* | 6 | Feedly, Inoreader, Flipboard, NewsBlur, Google News, Apple News |
| `shopping_crawler` *(new)* | 5 | Google Shopping, Bing Shopping, Pinterest Shopping, Facebook Catalog, Shopify |
| `cloud_infrastructure` *(new)* | 5 | Cloudflare, AWS ELB, GCP LB, Azure, Fastly health probes |
| `security_scanner` *(new)* | 5 | Qualys, Detectify, Rapid7, Shodan, Censys |
| `residential_proxy` *(new)* | 1 | Bright Data (residential proxy network — default BLOCK) |

The registry is pluggable. Drop a `config/bb_registry.php` next to `bb_config.php` to pick a preset (`minimal`, `verified-only`, `no-ai`, `eu-only`, `human-only`), exclude categories, drop specific bots, or add your own — no code changes required. For programmatic use, the shipped `RegistryInterface` contract has implementations for `DefaultRegistry`, `FilteredRegistry`, `MergedRegistry`, `InMemoryRegistry`, `CustomRegistry`, and `EmptyRegistry`. See [Custom Registries](./Custom-Registries) and [Bot Registry](./Bot-Registry).

Each bot entry includes the user-agent fragments used for matching, optional host patterns, optional IP ranges (for verified bots), an optional DNS suffix for reverse-lookup verification, the robots.txt token, and the default action.

See [Bot Registry](./Bot-Registry) for the complete per-bot reference.

## Q: Can I customise the bot registry without writing PHP code?

A: Yes. Drop a `config/bb_registry.php` file next to your `bb_config.php`:

```php
<?php
return [
    // Pick a preset: full (default), minimal, verified-only,
    // no-ai, no-seo, eu-only, human-only, custom
    'preset' => 'minimal',

    // Drop entire categories
    'exclude_categories' => ['seo_crawler'],

    // Force-include (overrides exclude_categories) — CRITICAL for
    // cloud_infrastructure so CDN/LB health probes pass through
    'include_categories' => ['cloud_infrastructure'],

    // Drop specific bots by ID
    'exclude_bots' => ['petal', 'brightdata'],

    // Add your own bots on top of the preset
    'additions' => [
        'internal_uptime' => [
            'name'                => 'Internal Uptime Monitor',
            'user_agent_patterns' => ['InternalMonitor/1.0'],
            'category'            => 'monitoring',
            'ip_ranges'           => ['10.0.0.0/8'],
            'verify_dns'          => true,
            'dns_suffix'          => 'monitor.internal',
            'default_action'      => 'allow',
        ],
    ],
];
```

Eight presets are shipped: `full`, `minimal`, `verified-only`, `no-ai`, `no-seo`, `eu-only`, `human-only`, `custom`. Filter execution order is fixed: load preset → `exclude_categories` → `include_categories` → `exclude_bots` → `additions`. For programmatic use (multi-tenant, runtime swapping), the `RegistryInterface` contract has six implementations — `DefaultRegistry`, `FilteredRegistry`, `MergedRegistry`, `InMemoryRegistry`, `CustomRegistry`, `EmptyRegistry` — and `RegistryFactory::from_file()` / `from_array()` / `default()` for building them. See [Custom Registries](./Custom-Registries) for the full reference.
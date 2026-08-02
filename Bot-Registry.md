# Bot Registry

The Bad Behaviour 3.0 bot registry ships with **~100 verified bots** across **11 populated `BotCategory` cases** (plus two special buckets — `MALICIOUS` for hard-blocks and `UNKNOWN` for the fallback). Each bot is a `BotDefinition` entry in `src/Bot/Registry.php`, and all of them are loaded once per request into a UA index + token index for fast matching.

This page documents every entry, how matching works, and how to extend the registry.

---

## Table of Contents

1. [How bots are matched](#how-bots-are-matched)
2. [BotCategory at a glance](#botcategory-at-a-glance)
3. [Per-category reference](#per-category-reference)
   - [Search Engines](#search-engines-search_engine)
   - [AI Crawlers](#ai-crawlers-ai_crawler)
   - [Social Crawlers](#social-crawlers-social_crawler)
   - [SEO Crawlers](#seo-crawlers-seo_crawler)
   - [Archive Crawlers](#archive-crawlers-archive_crawler)
   - [Monitoring](#monitoring-monitoring)
   - [Feed Readers](#feed-readers-feed_reader)
   - [Shopping Crawlers](#shopping-crawlers-shopping_crawler)
   - [Cloud Infrastructure](#cloud-infrastructure-cloud_infrastructure)
   - [Security Scanners](#security-scanners-security_scanner)
4. [Special categories](#special-categories)
5. [Adding custom bots](#adding-custom-bots)
6. [How to inspect the registry programmatically](#how-to-inspect-the-registry-programmatically)

---

## How bots are matched

`BotDetector` evaluates each request in three phases:

1. **Cloud fast path** — `is_cloud_infrastructure_ip()` checks the request IP against known CDN/LB ranges (AWS, Cloudflare, Fastly, GCP) and short-circuits to `ALLOW` before any UA work. See [Cloud Infrastructure](#cloud-infrastructure-cloud_infrastructure) below.
2. **UA substring match** — `Registry::find_by_ua($user_agent)` iterates the prebuilt UA-fragment index. A fragment must be **≥4 chars** to be indexed.
3. **Token match (fallback)** — if substring matching yields nothing, `Registry::find_by_tokens($ua)` tokenizes the UA (delimiters `[^\w]+`), filters tokens **<5 chars** and tokens in the `NOISE_TOKENS` allowlist (`mozilla`, `compatible`, `chrome`, `google`, `browser`, `agent`, …), then looks each one up in the token index.

For each candidate bot, `BotDetector::detect_uncached()` then verifies the request is actually from that bot:

- **IP match** — `IpUtil::match_any($request_ip, $def->ip_ranges + $dynamic_ranges[$bot_id] ?? [])`
- **DNS match** — if `$def->verify_dns && $def->dns_suffix`, the IP is reverse-resolved and the result is checked against `$def->dns_suffix`. DNS lookup is scheduled via `register_shutdown_function` so it never adds to request latency.

A request is **verified** if either IP or DNS matches. Unverified bots are passed to `determine_action()`, which uses the bot's category, the verified flag, and your configuration to pick `ALLOW` / `CHALLENGE` / `BLOCK` / `LOG_ONLY`.

---

## BotCategory at a glance

| Case | Default behavior | Configurable via | Notable entries |
|---|---|---|---|
| `SEARCH_ENGINE` | verified → allow, unverified → block | (no config switch) | Googlebot, Bingbot, Yandex, Baidu, Naver, Petal, Cốc Cốc, mail.ru, … (26) |
| `AI_CRAWLER` | depends on `ai_crawlers.*` | `ai_crawlers.allowed[]`, `strict`, `block_unverified` | GPTBot, ClaudeBot, Gemini, PerplexityBot, Meta-ExternalAgent, Applebot-Extended, GrokBot, MistralBot, BrightData (default **BLOCK**), … (16) |
| `SOCIAL_CRAWLER` | verified → allow, unverified → log_only | (no config switch) | Facebook, Twitter/X, Kakao, LINE, WeChat, Notion, … (13) |
| `SEO_CRAWLER` | verified → default_action, unverified → block | (no config switch) | Ahrefs, Semrush, MJ12bot, Similarweb, Seobility, Botify, Siteimprove, Lumar, Oncrawl, Screaming Frog, ContentKing (12) |
| `ARCHIVE_CRAWLER` | verified → allow | `bot_categories.allowed[]` (default) | Internet Archive, Common Crawl, UKWA, BnF, DNB, KB-NL (6 + IABot) |
| `MONITORING` | verified → allow | `bot_categories.allowed[]` (default) | UptimeRobot, Pingdom, StatusCake, GTmetrix, Lighthouse (5) |
| `FEED_READER` | verified → allow | `bot_categories.allowed[]` (default) | Feedly, Apple News, Google News, Inoreader, Flipboard, NewsBlur (6) |
| `SHOPPING_CRAWLER` | verified → allow | `bot_categories.allowed[]` (default) | Google Shopping, Bing Shopping, Pinterest Shopping, Facebook Catalog, Shopify (5) |
| `CLOUD_INFRASTRUCTURE` | **HARD allow** — cannot be overridden | (hard-coded in `BotDetector`) | Cloudflare, AWS ELB, GCP LB, Azure, Fastly health probes (5) |
| `SECURITY_SCANNER` | log_only | `bot_categories.log_only[]` (default) | Qualys, Detectify, Rapid7, Shodan, Censys (5) |
| `MALICIOUS` | hard block | `bot_categories.blocked[]` (default) | (no built-in entries; bucket for user rules) |
| `UNKNOWN` | (fallback; not in registry) | n/a | Anything not matched above falls through to behavioral + blacklist checks |

Each `BotCategory` case also exposes two helpers:

```php
$category->label();              // human-readable: "Cloud Infrastructure"
$category->default_action_hint(); // 'allow' | 'challenge' | 'block' | 'log_only'
```

---

## Per-category reference

For each category: bot ID (registry key), display name, verification method, default action, and notable UA patterns / IP ranges.

---

### Search Engines (`SEARCH_ENGINE`)

**Default behavior:** verified → `ALLOW`; unverified → `BLOCK`.

**Count:** 26

| ID | Name | Verification | Default | Notable UA patterns / ranges |
|---|---|---|---|---|
| `googlebot` | Googlebot | DNS `googlebot.com` | `ALLOW` | `Googlebot`, `Google-PageRenderer`, `Google-Read-Aloud`, `DuplexWeb-Google`; 15+ IPv4/v6 ranges |
| `bingbot` | Bingbot | DNS `search.msn.com` | `ALLOW` | `bingbot`, `MSNBot`, `MS Search`, `BingPreview` |
| `yandex` | YandexBot | DNS `yandex.ru` | `ALLOW` | `YandexBot`, `YandexImages`, `YandexVideo`, `YandexMedia` |
| `baidu` | Baiduspider | DNS `baidu.com` | `ALLOW` | `Baiduspider`, `BaiduSpider` |
| `duckduckgo` | DuckDuckBot | IP ranges only | `ALLOW` | `DuckDuckBot`, `DuckDuckGo-Favicons-Bot`; AWS ranges |
| `brave` | Brave Search | IP ranges only | `ALLOW` | `BraveSpider`, `BraveBot`; `185.199.108.0/22` |
| `kagi` | KagiBot | none | `ALLOW` | `KagiBot` (token-only match) |
| `applebot` | Applebot (Search) | DNS `applebot.apple.com` | `ALLOW` | `Applebot`; `17.0.0.0/8`, `2a03:b000::/28` |
| `qwant` | QwantBot | DNS `qwant.com` | `ALLOW` | `Qwantbot`, `QwantBot/1.0` |
| `naver` | Naver (Korea #1) | DNS `naver.com` | `ALLOW` | `Yeti`, `NaverBot` |
| `daum` | Daum (Korea #2) | DNS `daum.net` | `ALLOW` | `DaumBot`, `Daumoa` |
| `sogou` | Sogou Spider (China #2) | DNS `sogou.com` | `ALLOW` | `Sogou Spider`, `Sogou web spider`, `SogouNewsSpider` |
| `qihoo360` | 360 Spider / Haosou | IP ranges only | `ALLOW` | `360Spider`, `HaosouSpider` |
| `bytedance` | ByteDance Bot | IP ranges only | `ALLOW` | `Bytespider`, `ByteSpider`, `ToutiaoSpider` |
| `shenma` | Shenma / Yisou (China Mobile) | IP ranges only | `ALLOW` | `YisouSpider`, `ShenmaSpider`, `UCBrowser.*Shenma` |
| `seznam` | Seznam (Czech #1) | DNS `seznam.cz` | `ALLOW` | `SeznamBot`, `SeznamBot/3.0`, `SeznamBot/4.0` |
| `mojeek` | MojeekBot | DNS `mojeek.com` | `ALLOW` | `MojeekBot` |
| `wiby` | Wibybot | DNS `wiby.me` | `ALLOW` | `Wibybot` |
| `fossies` | FOSSies-Fresher | DNS `fossies.org` | `ALLOW` | `FOSSies-Fresher` |
| `coccoc` | Cốc Cốc (Vietnam #1) | DNS `coccoc.com` | `ALLOW` | `coccocbot`, `CocCocBot` |
| `mailru` | Mail.ru / Rambler (Russia) | DNS `mail.ru` | `ALLOW` | `Mail.RU_Bot`, `Rambler`, `MailRuBot` |
| `petal` | **PetalBot / AspiegelBot (Huawei Search)** — *promoted from SEO in 3.0* | DNS `petalbot.com` | `ALLOW` | `PetalBot`, `AspiegelBot`, `PetalBot-Huawei` |
| `zum` | Zum (Korea) | IP ranges only | `ALLOW` | `ZumBot`, `ZUMBot`, `ZumSearch` |
| `stract` | Stract (Open Source Search) | none | `ALLOW` | `StractBot`, `stract.com`; token-only (cloud-hosted, ranges drift) |
| `marginalia` | Marginalia (Indie) | none | `ALLOW` | `MarginaliaBot`, `marginalia.nu`; token-only |
| `centrum` | Centrum / Sklik (Czech) | IP ranges only | `ALLOW` | `CentrumBot`, `SklikBot` |

---

### AI Crawlers (`AI_CRAWLER`)

**Default behavior:** depends on `ai_crawlers.allowed[]`, `ai_crawlers.strict`, `ai_crawlers.block_unverified`.

**Count:** 16.

| ID | Name | Verification | Default | Notes |
|---|---|---|---|---|
| `gptbot` | OpenAI GPTBot | DNS `openai.com` | `CHALLENGE` | `GPTBot`, `OAI-SearchBot`, `ChatGPT-User` |
| `claude` | Anthropic ClaudeBot | DNS `anthropic.com` | `CHALLENGE` | `ClaudeBot`, `Claude-Web`, `anthropic-ai`, `Claude-Crawler` |
| `perplexity` | PerplexityBot | IP ranges only | `CHALLENGE` | `PerplexityBot`, `Perplexity-User`, `PerplexityBot/1.0` |
| `google_ai` | Google AI (Vertex/Bard/Gemini) | DNS `googlebot.com` | `CHALLENGE` | `Google-Extended`, `VertexAI`, `Bard`, `Gemini`, `GoogleOther` |
| `meta_ai` | Meta AI | DNS `facebook.com` | `CHALLENGE` | `Meta-ExternalAgent`, `Meta-ExternalFetcher`, `MetaAI`, `FacebookBot` |
| `apple_ai` | Applebot-Extended | DNS `applebot.apple.com` | `CHALLENGE` | `Applebot-Extended` |
| `grok` | xAI Grok | DNS `x.ai` | `CHALLENGE` | `GrokBot`, `Grok-User` |
| `mistral` | Mistral AI | DNS `mistral.ai` | `CHALLENGE` | `MistralBot`, `Mistral-User`, `MistralAI` |
| `cohere` | Cohere Bot | DNS `cohere.com` | `CHALLENGE` | `CohereBot`, `Cohere-User`, `CohereAI` |
| `ai21` | AI21 Labs | DNS `ai21.com` | `CHALLENGE` | `AI21Bot`, `AI21-User` |
| `youbot` | You.com Bot | DNS `you.com` | `CHALLENGE` | `YouBot`, `YouBot/1.0` |
| `phind` | Phind Bot | IP ranges only | `CHALLENGE` | `PhindBot`, `Phind-User` |
| `amazon_ai` | Amazonbot (AWS AI Crawler) | DNS `amazonbot.amazon` | `CHALLENGE` | `Amazonbot`, `AWSBot`; CloudFront/ELB ranges |
| `semantic_scholar` | Semantic Scholar (AI2 / Allen Institute) | DNS `semanticscholar.org` | `CHALLENGE` | `SemanticScholarBot`, `S2Bot`, `AI2Bot` |
| `diffbot` | Diffbot (Knowledge Graph AI) | DNS `diffbot.com` | `CHALLENGE` | `Diffbot`, `diffbot.com` |
| `brightdata` | **Bright Data (Data Collector / Proxy Network)** | none | **`BLOCK`** | `BrightData`, `DataCollector`, `Luminati`, `BrightDataBot` — residential proxy network, IP-based detection is useless |

> ⚠️ `brightdata` defaults to `BLOCK` regardless of `ai_crawlers.allowed[]`. To allow it, override `default_action` in a custom registry subclass or add a `custom_rule` with `action: 'allow'`.

---

### Social Crawlers (`SOCIAL_CRAWLER`)

**Default behavior:** verified → `ALLOW`; unverified → `LOG_ONLY`.

**Count:** 13.

| ID | Name | Verification | Default | Notable UA patterns |
|---|---|---|---|---|
| `facebook` | Facebook Crawler | DNS `facebook.com` | `ALLOW` | `facebookexternalhit`, `facebookcatalog`, `Facebot` |
| `twitter` | Twitter/X Bot | none | `ALLOW` | `Twitterbot`, `TwitterBot/1.0` |
| `linkedin` | LinkedIn Bot | none | `ALLOW` | `LinkedInBot` |
| `discord` | Discord Bot | none | `ALLOW` | `Discordbot` |
| `slack` | Slack Bot (Link Unfurling) | none | `ALLOW` | `Slackbot`, `Slackbot-LinkExpanding` |
| `telegram` | Telegram Bot | none | `ALLOW` | `TelegramBot` |
| `whatsapp` | WhatsApp Bot | none | `ALLOW` | `WhatsApp/2.` |
| `pinterest` | Pinterest Bot | none | `ALLOW` | `Pinterestbot` |
| `reddit` | Reddit Bot | none | `ALLOW` | `RedditBot` |
| `kakao` | KakaoTalk (Korea #1 Messenger) | none | `ALLOW` | `KakaoTalk`, `KakaoBot`, `KakaoLink`, `KakaoStory` |
| `line` | LINE (Japan/Taiwan/Thailand) | none | `ALLOW` | `LINE`, `LineBot`, `LINE/1.0` |
| `wechat` | WeChat (China Super App) | none | `ALLOW` | `MicroMessenger`, `WeChat`, `wechat`, `wxwork` |
| `notion` | Notion (Link Previews) | none | `ALLOW` | `NotionBot`, `Notion-Web-Previewer` |

> Three bots (`kakao`, `line`, `wechat`) override `default_action` to `ALLOW` explicitly — link preview fetches from messengers are revenue-positive.

---

### SEO Crawlers (`SEO_CRAWLER`)

**Default behavior:** verified → `default_action`; unverified → `BLOCK`.

**Count:** 12.

| ID | Name | Verification | Default | Notes |
|---|---|---|---|---|
| `semrush` | SemrushBot | none | `CHALLENGE` | `SemrushBot`, `SemrushBot/7~bl`, `SemrushBot-BA`, `SemrushBot-SI`, `SemrushBot-CT`, `SemrushBot-OCOB` |
| `ahrefs` | AhrefsBot | none | `CHALLENGE` | `AhrefsBot`, `AhrefsBot/7.0` |
| `mj12` | MJ12bot | none | `CHALLENGE` | `MJ12bot`, `MJ12bot/v1.4.8` |
| `dotbot` | DotBot (Moz) | none | `CHALLENGE` | `DotBot`, `DotBot/1.1` |
| `similarweb` | SimilarWeb Bot | none | `CHALLENGE` | `SimilarWeb`, `SimilarWebBot`, `swbot` |
| `seobility` | SeobilityBot | DNS `seobility.net` | `CHALLENGE` | `SeobilityBot`, `Seobility`; Hetzner-hosted |
| `botify` | Botify Bot | IP ranges only | `CHALLENGE` | `Botify`, `BotifyBot`; AWS-hosted |
| `siteimprove` | Siteimprove Bot | IP ranges only | `ALLOW` | `Siteimprove`, `SiteimproveBot` — accessibility auditor, generally benign |
| `lumar` | Lumar (formerly DeepCrawl) | IP ranges only | `CHALLENGE` | `Lumar`, `DeepCrawl`, `LumarBot`; AWS-hosted |
| `oncrawl` | OnCrawl Bot | none | `CHALLENGE` | `OnCrawl`, `OnCrawlBot` |
| `screaming_frog` | Screaming Frog (Cloud) | none | `CHALLENGE` | `Screaming Frog`, `ScreamingFrog` |
| `contentking` | ContentKing (Conductor) | none | `CHALLENGE` | `ContentKing`, `ContentKingBot` — real-time SEO monitoring |

---

### Archive Crawlers (`ARCHIVE_CRAWLER`)

**Default behavior:** verified → `ALLOW` (via `bot_categories.allowed[]`).

**Count:** 6 (+ IABot).

| ID | Name | Verification | Default | Notes |
|---|---|---|---|---|
| `commoncrawl` | Common Crawl | IP ranges only | `ALLOW` | `CCBot`; `38.107.191.0/24` |
| `internet_archive` | Internet Archive (Wayback) | DNS `archive.org` | `ALLOW` | `ia_archiver`, `archive.org_bot`, `Archive-It`; `207.241.224.0/19` |
| `web_archive_uk` | UK Web Archive (British Library) | DNS `bl.uk` | `ALLOW` | `UKWA`, `BritishLibrary`, `BL-Bot`; legal-deposit archive |
| `biblio_nationale_fr` | BnF (Gallica, France) | DNS `bnf.fr` | `ALLOW` | `BnF-Bot`, `BnfBot`, `GallicaBot` |
| `dnb_de` | Deutsche Nationalbibliothek (DNB, Germany) | DNS `dnb.de` | `ALLOW` | `DNB-Bot`, `DNB_Crawler` |
| `kb_nl` | Koninklijke Bibliotheek (Netherlands) | DNS `kb.nl` | `ALLOW` | `KB-Bot`, `KBNL-Crawler`, `DelpherBot` |
| `iabot` | Internet Archive Bot (Wikimedia) | DNS `wikimedia.org` | `ALLOW` | `IABot`; categorized under `archive_crawler` despite being in `utility_bots()` |

---

### Monitoring (`MONITORING`)

**Default behavior:** verified → `ALLOW` (via `bot_categories.allowed[]`).

**Count:** 5.

| ID | Name | Verification | Default | Notable |
|---|---|---|---|---|
| `uptimerobot` | UptimeRobot | none | `ALLOW` | `UptimeRobot`; published ranges |
| `pingdom` | Pingdom | none | `ALLOW` | `Pingdom.com_bot`; `94.247.0.0/16` |
| `statuscake` | StatusCake | none | `ALLOW` | `StatusCake` |
| `gtmetrix` | GTmetrix | none | `ALLOW` | `GTmetrix` — performance testing tool |
| `lighthouse` | Google Lighthouse | none | `ALLOW` | `Chrome-Lighthouse` — performance / a11y auditing |

---

### Feed Readers (`FEED_READER`)

**Default behavior:** `ALLOW` (via `bot_categories.allowed[]`). RSS / news aggregator bots often get caught by aggressive spam filters; these bring real users.

**Count:** 6.

| ID | Name | Verification | Default | Notes |
|---|---|---|---|---|
| `feedly` | Feedly Bot | none | `ALLOW` | `Feedly`, `FeedlyBot`, `Feedly/1.0`; major RSS reader (~30M users) |
| `inoreader` | Inoreader Bot | DNS `inoreader.com` | `ALLOW` | `Inoreader`, `InoreaderBot`, `Inoreader/1.0`; Hetzner-hosted |
| `flipboard` | Flipboard Proxy | none | `ALLOW` | `FlipboardProxy`, `FlipboardRSS`, `Flipboard` |
| `newsblur` | NewsBlur Bot | none | `ALLOW` | `NewsBlur`, `NewsBlur Feed Fetcher`, `NewsBlur Page Fetcher` |
| `google_news` | Google News Bot | DNS `googlebot.com` | `ALLOW` | `Googlebot-News`; uses Googlebot IPs (shared) |
| `apple_news` | Apple News Bot | DNS `applebot.apple.com` | `ALLOW` | `AppleNewsBot`, `AppleNews`; `17.0.0.0/8` |

---

### Shopping Crawlers (`SHOPPING_CRAWLER`)

**Default behavior:** `ALLOW` (via `bot_categories.allowed[]`). E-commerce product fetchers are revenue-critical — blocking kills product visibility.

**Count:** 5.

| ID | Name | Verification | Default | Notes |
|---|---|---|---|---|
| `google_shopping` | Google Shopping / Merchant Center | DNS `googlebot.com` | `ALLOW` | `Googlebot-Shopping`, `GoogleShopping`, `Google-Read-Aloud` |
| `bing_shopping` | Bing Shopping / Merchant | DNS `search.msn.com` | `ALLOW` | `bingbot-shopping`, `MSNBot-Media`, `BingPreview`, `AdIdxBot` |
| `pinterest_shopping` | Pinterest Shopping / Catalog | none | `ALLOW` | `Pinterestbot`, `Pinterest/0.1`, `Pinterest-Saved` |
| `facebook_catalog` | Facebook/Instagram Catalog Crawler | DNS `facebook.com` | `ALLOW` | `facebookcatalog`, `FacebookCatalog`, `facebookexternalhit` |
| `shopify` | Shopify Bot (Storefront/SEO) | none | `ALLOW` | `Shopify`, `ShopifyBot`, `Storefront` |

---

### Cloud Infrastructure (`CLOUD_INFRASTRUCTURE`)

**Default behavior:** **HARD `ALLOW`** — hard-coded in `BotDetector::is_cloud_infrastructure_ip()` and `BotDetector::determine_action()`. Cannot be moved to `blocked[]` or `challenge[]`; the safety override always wins. **Blocking these takes your origin offline.**

**Count:** 5.

| ID | Name | Verification | Default | IP ranges |
|---|---|---|---|---|
| `cloudflare_health` | Cloudflare Health Checks | none | **`ALLOW`** | All 15+ Cloudflare IPv4/v6 ranges (statically listed; refresh via `dynamic_ip_ranges`) |
| `aws_elb_health` | AWS ELB/ALB Health Checks | none | **`ALLOW`** | (empty — relies on `CloudIpRangeProvider` to refresh; UA-only fallback) |
| `google_cloud_health` | Google Cloud Load Balancer Health Checks | none | **`ALLOW`** | `35.191.0.0/16`, `130.211.0.0/22` (Google's published LB probe ranges) |
| `azure_health` | Azure LB / Front Door Health Probes | none | **`ALLOW`** | `168.61.49.0/24`, `168.62.0.0/16`, `168.63.0.0/16`; `20.0.0.0/8`, `13.107.0.0/16` |
| `fastly_health` | Fastly Health Checks | none | **`ALLOW`** | All 25+ Fastly CDN ranges |

**Important properties:**

- `default_action = ALLOW` (enforced in `BotDetector`)
- `robots_txt_token = null` (CDN probes aren't robots.txt-governed)
- `verify_dns = false` (probes don't have stable hostnames)
- All checks run on **IP** via `is_cloud_infrastructure_ip()` BEFORE any UA matching.

If you're behind a CDN/LB that's not in this list, please [open an issue](https://github.com/Bad-Behaviour/badbehaviour/issues) — adding a new cloud provider is a 30-line patch.

---

### Security Scanners (`SECURITY_SCANNER`)

**Default behavior:** `LOG_ONLY` (via `bot_categories.log_only[]`). Known security vendors routinely scan the internet for legitimate research or paid audits; blocking them doesn't make you more secure, it just blinds you to what they're seeing.

**Count:** 5.

| ID | Name | Verification | Default | Notes |
|---|---|---|---|---|
| `qualys` | Qualys Scanner | none | `LOG_ONLY` | `Qualys`; enterprise vulnerability scanner |
| `detectify` | Detectify Scanner | none | `LOG_ONLY` | `Detectify` |
| `rapid7` | Rapid7 (InsightVM/Metasploit) | none | `LOG_ONLY` | `Rapid7`, `InsightVM` |
| `shodan` | Shodan (Internet Scanner) | none | `LOG_ONLY` | `Shodan`, `Shodan.io`; not malicious — observation only |
| `censys` | Censys Scanner | none | `LOG_ONLY` | `CensysInspect` |

If a specific scanner hammers you, move `security_scanner` from `log_only[]` to `challenge[]`:

```php
'bot_categories' => [
    'challenge' => ['security_scanner'],
],
```

---

## Special categories

These two `BotCategory` cases don't have entries in `Registry.php`:

- **`MALICIOUS`** — hard-block bucket. You put categories here in `bot_categories.blocked[]`. Reserved for known-bad actors the user (or a future threat-intel feed) wants to nuke on sight.
- **`UNKNOWN`** — fallback. Requests whose UA doesn't match any registered bot (and aren't caught by `BlacklistDetector`, `BehavioralDetector`, etc.) fall through to the rest of the pipeline as "unknown".

---

## Adding custom bots

To add a new bot without forking the library, use `custom_rules` in `config/bb_config.php`:

```php
'custom_rules' => [
    // Block a custom UA pattern outright
    [
        'type'    => 'ua_regex',
        'value'   => '/MyInternalScraper\/(\d+)\./i',
        'action'  => 'block',
        'id'      => 'internal_scraper',
    ],

    // Log a new bot you're still evaluating
    [
        'type'    => 'ua_contains',
        'value'   => 'NewSearchBot',
        'action'  => 'log',
        'id'      => 'eval_newsearchbot',
    ],
],
```

**Rule types:** `ip`, `ua_regex`, `ua_contains`, `asn`, `country`, `header`.
**Actions:** `allow`, `block`, `challenge`, `log`.

If you want a bot to appear in `Registry::all()` (so it counts toward bot-category stats, shows up in logging with `bot_category` metadata, and gets the `BotDetector` UA-match fast path), subclass `Registry` and add your own `category_bots()` method, then inject it via a custom adapter.

For most use cases, `custom_rules` is sufficient and doesn't require touching the registry.

---

## How to inspect the registry programmatically

```php
use BadBehaviour\Bot\Registry;
use BadBehaviour\Bot\BotCategory;
use BadBehaviour\Bot\BotAction;

// Every registered bot, flattened
$all = Registry::all();             // ~100 entries

// Per-category access
$engines = Registry::search_engines();    // 26
$crawlers = Registry::ai_crawlers();      // 16
$social = Registry::social_crawlers();    // 13
$seo = Registry::seo_crawlers();          // 12
$archives = Registry::archive_crawlers(); // 6
$monitoring = Registry::monitoring();     // 5
$feeds = Registry::feed_readers();        // 6
$shopping = Registry::shopping_crawlers();// 5
$cloud = Registry::cloud_infrastructure();// 5
$security = Registry::security_scanners();// 5
$utility = Registry::utility_bots();      // 1 (IABot)

// Look up a single bot
$googlebot = Registry::search_engines()['googlebot'];
$googlebot->name;                  // "Googlebot"
$googlebot->category;              // BotCategory::SEARCH_ENGINE
$googlebot->default_action;        // BotAction::ALLOW
$googlebot->verify_dns;            // true
$googlebot->dns_suffix;            // "googlebot.com"
$googlebot->user_agent_patterns;   // ['Googlebot', 'Google-PageRenderer', ...]
$googlebot->ip_ranges;             // 15+ CIDRs
$googlebot->robots_txt_token;      // "Googlebot"

// Match a UA (for debugging / custom integrations)
$candidates = Registry::find_by_ua('Mozilla/5.0 (compatible; AhrefsBot/7.0; ...)');
// Returns: ['ahrefs']

$tokens = Registry::find_by_tokens('... some weird UA ...');
// Returns: bot IDs whose tokens match (≥5 chars, non-noise)

// Category helpers
BotCategory::CLOUD_INFRASTRUCTURE->label();              // "Cloud Infrastructure"
BotCategory::CLOUD_INFRASTRUCTURE->default_action_hint(); // "allow"
BotCategory::SECURITY_SCANNER->default_action_hint();     // "log_only"
BotCategory::MALICIOUS->default_action_hint();            // "block"
```

---

## See also

- [Configuration](Configuration) — full `bot_categories` reference and risk matrix
- [Cloud Infrastructure Safety](Configuration#cloud-infrastructure-safety--read-this-if-youre-behind-a-cdn) — why `CLOUD_INFRASTRUCTURE` cannot be blocked
- [Dynamic IP Range Feeds](Dynamic-IP-Range-Feeds) — keeping ranges fresh via cron
- [Writing a Custom Adapter](Writing-a-Custom-Adapter) — extending the registry for your platform
- [Understanding Error Codes](Understanding-Error-Codes) — what `ResultCode::BLOCKED_BOT` etc. mean
- [Becoming a Verified Bot](Becoming-a-Verified-Bot)
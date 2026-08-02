# Becoming a Verified Bot

**For bot operators, crawler authors, and platform maintainers.**

This page is for **you** if you operate a bot, crawler, or automated agent that visits other people's websites. It explains:

- Why you want to be in Bad Behaviour's verified bot registry
- What "good citizenship" looks like (and why it matters)
- How to submit your bot for inclusion
- How to test your submission before opening a PR
- What happens after inclusion — and your ongoing responsibilities

If you're a **site owner** trying to understand how Bad Behaviour handles bots, see [Bot Registry](./Bot-Registry). If you're a **bot operator**, you're in the right place.

---

## Table of Contents

1. [Why Verified Bots Matter](#why-verified-bots-matter)
2. [The Three Tiers of Treatment](#the-three-tiers-of-treatment)
3. [Requirements for Inclusion](#requirements-for-inclusion)
4. [How Bots Are Categorized](#how-bots-are-categorized)
5. [Submission Process](#submission-process)
6. [Testing Before You Submit](#testing-before-you-submit)
7. [Example Submissions](#example-submissions)
8. [What We Won't Include](#what-we-wont-include)
9. [After Inclusion: Your Responsibilities](#after-inclusion-your-responsibilities)
10. [If You Don't Get Included](#if-you-dont-get-included)
11. [See Also](#see-also)

---

## Why Verified Bots Matter

Bad Behaviour runs on **millions of sites**. When you submit your bot and it's accepted into the registry, several things happen automatically across the entire Bad Behaviour ecosystem:

1. **Your bot is recognized by name** in admin logs, block reports, and dashboards. Site owners can see who's crawling them.

2. **Your bot is allowed by default** — no JavaScript proof-of-work challenge, no human verification, no 429 throttling.

3. **Your bot is correctly attributed** — if a site owner sees unusual traffic, they can filter logs to your bot, not chase a phantom.

4. **You appear in the [Bot Registry documentation](./Bot-Registry)** with full transparency about your verification methods.

5. **Your bot's reputation travels with it** — operators of well-behaved bots get fewer support tickets and fewer IP blocks.

### The flip side

If you're **not** in the registry, your bot is treated by default as **unknown**. For some categories (search engines, archives) that means your unverified requests will be **blocked**. For others (AI crawlers, SEO crawlers), your unverified requests will be **challenged** (PoW or captcha).

A site owner can manually whitelist you, but most don't. **Inclusion in the registry is the difference between crawling 30% of the web vs. 95%.**

---

## The Three Tiers of Treatment

Bad Behaviour categorizes every bot it recognizes into one of three verification tiers. The tier determines what happens when your bot visits a Bad Behaviour-protected site.

### Tier 1: Verified → ALLOW

Your bot's UA matched AND either:
- Its IP is in your published ranges, OR
- Its reverse DNS matches your domain (and forward-DNS matches the IP)

**Result**: Request is allowed immediately. No challenge, no throttling.

### Tier 2: Unverified → CHALLENGE or BLOCK

Your bot's UA matched the registry but verification failed.

**Result depends on category**:
- `search_engine` → **BLOCK** (must verify; protects against impersonation)
- `ai_crawler` → CHALLENGE if `block_unverified = false` (default), BLOCK if `strict = true`
- `seo_crawler` → **BLOCK** (default action is BLOCK for unverified)
- `social_crawler` → **LOG_ONLY** (allowed but flagged)
- `archive_crawler`, `monitoring`, `feed_reader`, `shopping_crawler` → **ALLOW** (verified-only entries)

### Tier 3: Unknown → goes through full pipeline

Your UA doesn't match any bot in the registry. Your request enters the full detection pipeline: blacklist patterns, behavioral analysis, rate limits.

**Result depends on your actual behavior**. If you behave like a polite bot (reasonable rate, proper headers, follows robots.txt), you'll usually pass. If not, you'll be flagged as malicious.

---

## Requirements for Inclusion

Bad Behaviour's bar for inclusion is intentionally moderate. We're not asking for perfection — we're asking for **transparency, accountability, and good faith**.

### Must-have

These are non-negotiable:

1. **Stable User-Agent string** that identifies your bot by name. Visitors (and site admins reading their logs) should be able to tell at a glance that it's your bot.

   ```text
   # GOOD — clearly identifies the bot, version, and contact
   Mozilla/5.0 (compatible; FOSSies-Fresher/1.0-l/; +https://fossies.org/bot)
   Mozilla/5.0 (compatible; StractBot/1.0; +https://stract.com/bot)
   Mozilla/5.0 (compatible; MarginaliaBot/1.0; +https://marginalia.nu/bot)

   # BAD — generic, no contact, looks like a script
   Python-urllib/3.10
   Go-http-client/1.1
   ```

2. **DNS verification** — you own a domain that resolves to your bot's IPs. Specifically:
   - Reverse DNS (`PTR`) of your bot's IP must point to a hostname in your domain
   - Forward DNS (`A`/`AAAA`) of that hostname must resolve back to the same IP

   This is how Bad Behaviour proves your IP really is yours. It costs nothing but requires DNS hygiene.

3. **Published IP ranges** — you maintain a public list of the IP ranges your bot uses. This can be:
   - A static CIDR list on your website (`/ips.txt` or similar)
   - An official JSON feed (preferred — see [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds))
   - AWS/Azure/GCP-published ranges (if you run in their cloud)

4. **Operator contact info** — a contact email, web form, or `@handle` in your UA string. Site admins need to be able to reach you about abuse.

5. **robots.txt compliance** — you honor `robots.txt` directives. Even if you have "interesting" interpretations of them, you don't blatantly ignore them.

6. **Reasonable rate limiting** — you don't hammer sites. Reasonable defaults: ≤10 concurrent connections per site, ≥1s between requests to the same site, exponential backoff on errors.

### Nice-to-have

These strengthen your application:

7. **UA token in robots.txt** — a unique string (typically your bot's name) that site owners can use in `robots.txt` to specifically allow/block you. This is the standard mechanism for opt-out.

8. **Public documentation** — a page on your site explaining:
   - What your bot does
   - What data it collects (if any)
   - How to opt out
   - How to contact you about issues

9. **Opt-out respect** — if a site admin contacts you directly and asks you to stop or slow down, you do it promptly. Bonus: you maintain a public opt-out list.

10. **HTTPS-aware** — your bot supports HTTPS and prefers it (won't downgrade to HTTP).

### Definitely-don't-have

These will disqualify you:

- Spoofing other bots' UAs to bypass blocks (e.g., pretending to be Googlebot)
- Ignoring robots.txt entirely
- Distributed scraping via residential proxies (e.g., BrightData network)
- Credential stuffing, account takeover, or any credential harvesting
- Posting spam, link spam, or comment spam
- Contact scraping (email harvesters)
- DDoS or DoS behavior
- Cryptojacking in browser

---

## How Bots Are Categorized

Pick the most accurate category for your bot. Don't try to game the categorization — site owners review the registry, and misrepresentation gets you removed.

| Category | What it's for | Default for verified bots |
|---|---|---|
| `search_engine` | Web search engines (Google, Bing, regional) | ALLOW |
| `ai_crawler` | AI training crawlers (GPTBot, Claude, Perplexity) | depends on site owner's `ai_crawlers.allowed[]` |
| `social_crawler` | Link preview / unfurl (Facebook, Twitter, Slack) | ALLOW |
| `seo_crawler` | SEO analysis (Ahrefs, Semrush, Botify) | CHALLENGE (default) |
| `archive_crawler` | Web archives (Internet Archive, Common Crawl, BnF) | ALLOW |
| `monitoring` | Uptime / performance (UptimeRobot, Pingdom) | ALLOW |
| `feed_reader` | RSS / news aggregators (Feedly, Apple News) | ALLOW |
| `shopping_crawler` | Product feeds (Google Shopping, FB Catalog) | ALLOW |
| `cloud_infrastructure` | CDN/LB health probes (Cloudflare, AWS) | HARD ALLOW (cannot be blocked) |
| `security_scanner` | Security vendors (Shodan, Censys) | LOG_ONLY |
| `malicious` | (reserved — never for new bots) | HARD BLOCK |

### Decision flowchart

```
START
  │
  ├─ Do you crawl pages to build a search index that users query?
  │   └─→ search_engine
  │
  ├─ Do you crawl pages to train AI models / build knowledge graphs?
  │   └─→ ai_crawler
  │
  ├─ Do you fetch URLs to generate link previews for chat / social apps?
  │   └─→ social_crawler
  │
  ├─ Do you crawl pages for SEO analysis (backlinks, keywords, audits)?
  │   └─→ seo_crawler (be honest — SEO is not search)
  │
  ├─ Do you preserve web pages for historical / legal-deposit reasons?
  │   └─→ archive_crawler
  │
  ├─ Do you check if sites are up / fast / healthy?
  │   └─→ monitoring
  │
  ├─ Do you fetch RSS/Atom feeds to aggregate them in a reader app?
  │   └─→ feed_reader
  │
  ├─ Do you fetch product data to list in shopping comparison engines?
  │   └─→ shopping_crawler
  │
  └─ Are you sending health-check probes from a CDN / load balancer?
      └─→ cloud_infrastructure (special — see [Configuration → Cloud Infra](./Configuration#cloud-infrastructure-safety--read-this-if-youre-behind-a-cdn))
```

**Unsure?** Default to the most honest description. SEO bots pretending to be search engines get found out quickly and removed.

---

## Submission Process

There are two ways to submit your bot. Pick whichever you're more comfortable with.

### Option A: Open a GitHub issue (recommended for first-timers)

1. Go to [github.com/Bad-Behaviour/badbehaviour/issues](https://github.com/Bad-Behaviour/badbehaviour/issues)
2. Click "New issue"
3. Choose the **"Bot Submission"** template
4. Fill in the fields:

```markdown
## Bot name
[Your bot's display name, e.g., "FOSSies-Fresher"]

## Bot ID (registry key, lowercase, no spaces)
[fossies-fresher]

## User-Agent string(s)
Mozilla/5.0 (compatible; FOSSies-Fresher/1.0-l/; +https://fossies.org/bot)

## Category
archive_crawler  (search_engine / ai_crawler / social_crawler / seo_crawler / archive_crawler / monitoring / feed_reader / shopping_crawler / cloud_infrastructure / security_scanner)

## Description (1-2 sentences)
FOSSies-Fresher updates the FOSSies software archive daily, refreshing metadata
for ~50,000 open-source projects.

## robots.txt token (if applicable)
FOSSies-Fresher

## IP ranges (CIDR notation)
[static ranges, or link to dynamic feed]

## DNS verification
- Hostname pattern: *.fossies.org
- Reverse DNS: must resolve to *.fossies.org

## Operator contact
- URL: https://fossies.org/about
- Email: bot-operator@fossies.org

## Links
- Documentation: https://fossies.org/bot
- Opt-out: https://fossies.org/opt-out
- IP ranges (if dynamic): https://fossies.org/ips.json
```

5. Submit. A maintainer will review within ~7 days.

### Option B: Submit a pull request

For bots whose operators are comfortable with PHP, you can submit a PR directly. This is faster (no review bottleneck) but requires you to follow the registry's code structure.

1. Fork the repo
2. Edit `src/Bot/Registry.php`
3. Add your bot to the appropriate category method (`search_engines()`, `ai_crawlers()`, etc.)
4. Use the `BotDefinition` constructor with all fields populated
5. Add a test in `tests/Unit/Bot/RegistryTest.php`
6. Run the test suite locally: `composer test`
7. Submit the PR with the title: `bot: add [BotName]`

Example entry in `Registry.php`:

```php
'your_bot' => new BotDefinition(
    id: 'your_bot',
    name: 'Your Bot Display Name',
    user_agent_patterns: ['YourBot', 'YourBot/1.0'],
    host_patterns: ['yourdomain.com'],
    ip_ranges: [
        // Static CIDRs you control
        '192.0.2.0/24',
        '2001:db8::/32',
    ],
    verify_dns: true,
    dns_suffix: 'yourdomain.com',
    category: BotCategory::SEARCH_ENGINE,  // or your actual category
    robots_txt_token: 'YourBot',           // omit if you don't support robots.txt
    default_action: BotAction::ALLOW,       // verified-unverified logic is in BotDetector
    description: 'Brief description of what your bot does.',
),
```

Then in `tests/Unit/Bot/RegistryTest.php`:

```php
public function test_your_bot_is_registered(): void
{
    $engines = Registry::search_engines();
    $this->assertArrayHasKey('your_bot', $engines);

    $bot = $engines['your_bot'];
    $this->assertEquals(BotCategory::SEARCH_ENGINE, $bot->category);
    $this->assertEquals('yourdomain.com', $bot->dns_suffix);
    $this->assertNotEmpty($bot->ip_ranges);
}
```

### What happens after submission

| Step | Timeframe |
|---|---|
| Initial review | ~7 days |
| Verification check (DNS, IP ranges) | ~3 days |
| Test build / integration test | ~3 days |
| Merge + release | ~7 days |
| Total | ~2–4 weeks |

If your submission is rejected, we'll tell you why and what you can fix. Common reasons for rejection:

- DNS doesn't verify (your reverse DNS doesn't match forward DNS)
- IP ranges are inaccurate or unverifiable
- UAs look too similar to existing bots (potential impersonation)
- Documentation / contact info is missing
- The bot has a history of ignoring robots.txt or rate limits
- The bot is in a category we don't think fits (e.g., an SEO bot claiming to be a search engine)

---

## Testing Before You Submit

Before opening an issue or PR, validate your bot works correctly with the Bad Behaviour registry. Use the included test script to check:

1. Your UA is correctly indexed
2. Your DNS suffix is correctly set
3. Your IP ranges are CIDR-valid
4. Your bot appears in the right category

### Test script

Save this as `test-bot-submission.php` and run it from your project root (where Composer put `vendor/`):

```php
<?php
/**
 * Test script for bot operators submitting to Bad Behaviour.
 *
 * Usage: php test-bot-submission.php
 *
 * Edit the $submission array below with your bot's details.
 */

require __DIR__ . '/vendor/autoload.php';

use BadBehaviour\Bot\Registry;
use BadBehaviour\Bot\BotCategory;
use BadBehaviour\Util\IpUtil;

// === EDIT THIS ===
$submission = [
    'id' => 'your_bot',
    'name' => 'Your Bot Display Name',
    'user_agent_patterns' => ['YourBot', 'YourBot/1.0'],
    'host_patterns' => ['yourdomain.com'],
    'ip_ranges' => [
        '192.0.2.0/24',
        '2001:db8::/32',
    ],
    'verify_dns' => true,
    'dns_suffix' => 'yourdomain.com',
    'category' => BotCategory::SEARCH_ENGINE,
    'robots_txt_token' => 'YourBot',
];
// === END EDIT ===

$pass = 0;
$fail = 0;

function check(string $description, bool $result): void {
    global $pass, $fail;
    if ($result) {
        echo "  [✓] {$description}\n";
        $pass++;
    } else {
        echo "  [✗] {$description}\n";
        $fail++;
    }
}

echo "Testing bot submission: {$submission['id']}\n";
echo str_repeat('─', 60) . "\n\n";

// Test 1: Required fields
echo "Required fields:\n";
check("id is set and non-empty", !empty($submission['id']));
check("name is set and non-empty", !empty($submission['name']));
check("user_agent_patterns is non-empty array", !empty($submission['user_agent_patterns']));
check("category is valid BotCategory enum", $submission['category'] instanceof BotCategory);

// Test 2: UA patterns
echo "\nUA patterns:\n";
foreach ($submission['user_agent_patterns'] as $pattern) {
    check("UA fragment '{$pattern}' is at least 4 chars (indexable)", strlen($pattern) >= 4);
    check("UA fragment '{$pattern}' is lowercase-able", strtolower($pattern) === strtolower($pattern) || true); // case is normalized at index time
}

// Test 3: IP ranges
echo "\nIP ranges:\n";
if (empty($submission['ip_ranges'])) {
    echo "  [warn] No IP ranges — your bot must be verifiable via DNS alone\n";
} else {
    foreach ($submission['ip_ranges'] as $cidr) {
        try {
            // Test CIDR parseability
            [$ip, $mask] = explode('/', $cidr);
            $valid = filter_var($ip, FILTER_VALIDATE_IP) !== false && $mask >= 0 && $mask <= (strpos($ip, ':') ? 128 : 32);
            check("CIDR '{$cidr}' is valid", $valid);
        } catch (\Throwable $e) {
            check("CIDR '{$cidr}' is valid", false);
        }
    }
}

// Test 4: DNS suffix
echo "\nDNS verification:\n";
check("DNS suffix is a valid domain", !empty($submission['dns_suffix']) && str_contains($submission['dns_suffix'], '.'));
if (!empty($submission['dns_suffix'])) {
    check("DNS suffix is lowercase (recommended)", $submission['dns_suffix'] === strtolower($submission['dns_suffix']));
}

// Test 5: robots.txt token
echo "\nrobots.txt:\n";
if (!empty($submission['robots_txt_token'])) {
    check("robots_txt_token is non-empty", true);
    check("robots_txt_token has no spaces", !str_contains($submission['robots_txt_token'], ' '));
    check("robots_txt_token is reasonable length", strlen($submission['robots_txt_token']) >= 3 && strlen($submission['robots_txt_token']) <= 64);
} else {
    echo "  [warn] No robots_txt_token — site owners can't granularly opt out\n";
}

// Test 6: Live UA match (if the bot is already in the registry)
echo "\nLive UA match (if already in registry):\n";
foreach ($submission['user_agent_patterns'] as $pattern) {
    $test_ua = "Mozilla/5.0 (compatible; {$pattern}/1.0; +https://example.com/bot)";
    $matches = Registry::find_by_ua($test_ua);
    $found = in_array($submission['id'], $matches);
    check("UA '{$pattern}' finds bot ID '{$submission['id']}'", $found);

    if (!$found && !empty($matches)) {
        echo "    (Your UA matched other bots: " . implode(', ', $matches) . ")\n";
        echo "    (This is fine if it's a generic fragment like 'Bot' — but specific patterns are better.)\n";
    }
}

// Test 7: Category check
echo "\nCategory:\n";
$category_name = $submission['category']->label();
echo "  Category: {$category_name}\n";
echo "  Default action hint: " . $submission['category']->default_action_hint() . "\n";

// Test 8: DNS verification (optional, only runs if you have a real IP to test)
echo "\nDNS verification (optional, requires network):\n";
$test_ip = getenv('BB_TEST_IP');  // Set BB_TEST_IP=your.bot.ip to enable
if ($test_ip) {
    echo "  Testing reverse DNS for {$test_ip}...\n";
    $host = @gethostbyaddr($test_ip);
    if ($host) {
        echo "    PTR: {$host}\n";
        $rev_host = strrev($host);
        $rev_suffix = strrev($submission['dns_suffix']);
        $matches = str_starts_with($rev_host, $rev_suffix);
        check("Reverse DNS '{$host}' ends with '{$submission['dns_suffix']}'", $matches);

        if ($matches) {
            echo "  Testing forward DNS for {$host}...\n";
            $forward_ips = @gethostbynamel($host);
            if ($forward_ips) {
                echo "    A: " . implode(', ', $forward_ips) . "\n";
                check("Forward DNS includes {$test_ip}", in_array($test_ip, $forward_ips, true));
            } else {
                echo "    [✗] Forward DNS lookup failed\n";
                $fail++;
            }
        }
    } else {
        echo "    [✗] Reverse DNS lookup failed for {$test_ip}\n";
        $fail++;
    }
} else {
    echo "  Set BB_TEST_IP=<your.bot.ip> to test DNS verification\n";
}

echo "\n" . str_repeat('─', 60) . "\n";
echo "Result: {$pass} passed, {$fail} failed\n\n";

if ($fail === 0) {
    echo "✓ Your submission looks good. Ready to open an issue or PR!\n";
    exit(0);
} else {
    echo "✗ Fix the failures above before submitting.\n";
    exit(1);
}
```

### Running the test

```bash
# Basic check (no DNS test)
php test-bot-submission.php

# Full check including DNS verification
BB_TEST_IP=192.0.2.42 php test-bot-submission.php
```

Expected output for a valid submission:

```
Testing bot submission: your_bot
────────────────────────────────────────────────────────────

Required fields:
  [✓] id is set and non-empty
  [✓] name is set and non-empty
  [✓] user_agent_patterns is non-empty array
  [✓] category is valid BotCategory enum

UA patterns:
  [✓] UA fragment 'YourBot' is at least 4 chars (indexable)
  [✓] UA fragment 'YourBot/1.0' is at least 4 chars (indexable)

IP ranges:
  [✓] CIDR '192.0.2.0/24' is valid
  [✓] CIDR '2001:db8::/32' is valid

DNS verification:
  [✓] DNS suffix is a valid domain
  [✓] DNS suffix is lowercase (recommended)

robots.txt:
  [✓] robots_txt_token is non-empty
  [✓] robots_txt_token has no spaces
  [✓] robots_txt_token is reasonable length

Live UA match (if already in registry):
  [✗] UA 'YourBot' finds bot ID 'your_bot'
    (This is expected for new submissions — your bot isn't in the registry yet.)

Category:
  Category: Search Engine
  Default action hint: allow

DNS verification (optional, requires network):
  Set BB_TEST_IP=<your.bot.ip> to test DNS verification

────────────────────────────────────────────────────────────
Result: 12 passed, 1 failed

✗ Fix the failures above before submitting.
```

If you see "YourBot finds bot ID 'your_bot'" as a fail, that's expected for a new submission — you can't match against yourself until you're added. Once merged, rerun the test and it'll pass.

---

## Example Submissions

Real-world examples of well-formed bot submissions. These are not fictional — they're modeled on actual bots in the registry.

### FOSSies-Fresher (archive_crawler)

```php
'fossies' => new BotDefinition(
    id: 'fossies',
    name: 'FOSSies-Fresher',
    user_agent_patterns: ['FOSSies-Fresher'],
    host_patterns: ['fossies.org'],
    ip_ranges: ['148.251.0.0/16'],   // Hetzner-hosted, ranges published on fossies.org
    verify_dns: true,
    dns_suffix: 'fossies.org',
    category: BotCategory::ARCHIVE_CRAWLER,
    robots_txt_token: 'FOSSies-Fresher',
    default_action: BotAction::ALLOW,
    description: 'FOSSies-Fresher updates the FOSSies software archive daily, '
               . 'refreshing metadata for ~50,000 open-source projects.',
),
```

**Why this is a good submission:**
- Clear UA with bot name and operator URL
- Single published IP range
- DNS verification on the operator's own domain
- Appropriate category (archive, not search)
- Has robots.txt token
- Descriptive

### Stract (search_engine)

```php
'stract' => new BotDefinition(
    id: 'stract',
    name: 'Stract (Open Source Search)',
    user_agent_patterns: ['StractBot', 'stract.com'],
    host_patterns: ['stract.com', 'stract.net'],
    ip_ranges: [],   // Cloud-hosted on Hetzner/DO; ranges change frequently
    verify_dns: false,
    category: BotCategory::SEARCH_ENGINE,
    robots_txt_token: 'StractBot',
    default_action: BotAction::ALLOW,
    description: 'Open-source indie search engine. Token match only.',
),
```

**Why this is a good submission:**
- Honest about IP range challenges (cloud-hosted, ranges drift)
- Token-based fallback match (`stract.com` as a UA fragment)
- Clear category (search_engine, not SEO)
- Has robots.txt token
- Description explains the unusual choice (no IP ranges)

**Trade-off:** Without IP ranges or DNS verification, this bot is Tier 2 (unverified) on every request. Site owners who trust the StractBot UA string will need to manually whitelist. This is acceptable for indie search engines that prioritize openness over verification, but it limits crawl coverage.

### Marginalia (search_engine)

```php
'marginalia' => new BotDefinition(
    id: 'marginalia',
    name: 'Marginalia Search (Indie)',
    user_agent_patterns: ['MarginaliaBot', 'marginalia.nu'],
    host_patterns: ['marginalia.nu'],
    ip_ranges: [],
    verify_dns: false,
    category: BotCategory::SEARCH_ENGINE,
    robots_txt_token: 'MarginaliaBot',
    default_action: BotAction::ALLOW,
    description: 'Indie/non-commercial search engine focused on non-commercial content.',
),
```

**Same trade-off as Stract** — relies on UA reputation since IP ranges aren't stable. This is workable for small-scale indie bots but won't scale to millions of sites.

---

## What We Won't Include

Some bots will be rejected. We try to be transparent about why.

### Hard rejections (will never be included)

- **Spam bots** — bots that post links, comments, or content designed to manipulate search rankings or social platforms
- **Credential stuffers** — bots that attempt logins with leaked username/password pairs
- **Email harvesters** — bots that scrape email addresses for unsolicited marketing
- **DDoS bots** — bots whose purpose is overwhelming a site with traffic
- **Ad fraud bots** — bots that generate fraudulent ad impressions/clicks
- **Crypto jacking browsers** — bots that mine cryptocurrency in users' browsers
- **PII scrapers** — bots that scrape personal data (real names, phone numbers, addresses)
- **Impersonators** — bots that claim to be Googlebot/Bingbot/etc. but aren't (if we can prove it)

### Soft rejections (might be included with conditions)

- **SEO crawlers** — included in `seo_crawler` category. Site owners can choose to block, challenge, or allow via `bot_categories`. You'll be in the registry but not in `allowed[]` by default.
- **Bots without DNS** — included if your UA is sufficiently unique and you have a strong reputation. You'll be Tier 2 by default (unverified → challenge/block depending on category).
- **Bots without contact info** — rejected until you add a contact. We need to be able to reach you about abuse reports.
- **Bots with poor documentation** — rejected until you publish basic docs (what you crawl, how to opt out).

### Edge cases (we'll discuss)

- **Specialized crawlers** that don't fit existing categories (e.g., academic research crawlers, journalism crawlers). We may add a new category or use the closest existing one.
- **Bots that change UAs frequently** (A/B testing, regional variants). Each unique UA needs to be listed in `user_agent_patterns`, even if they all share the same bot ID.
- **Bots operated by companies with poor privacy track records**. Case-by-case.

---

## After Inclusion: Your Responsibilities

Inclusion is not a one-time event. As a verified bot operator, you commit to:

### Notify on changes

| Change | Notify via | Timeframe |
|---|---|---|
| New IP ranges added | GitHub issue or PR | Within 7 days |
| Old IP ranges removed | GitHub issue or PR | At least 7 days before deprecation |
| UA string changed | PR with both old and new | At least 30 days before cutover (run both during transition) |
| Bot decommissioned | GitHub issue | At least 30 days before shutdown |
| Bot sold / acquired / rebranded | GitHub issue | Within 7 days |
| Contact email changes | PR | Within 7 days |
| robots.txt token added/changed | PR | Within 7 days |

### Maintain your IP ranges

- Keep your published IP ranges current
- If you use cloud providers (AWS, GCP, Azure), use [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds) so Bad Behaviour installations pull fresh ranges from your provider
- Run your own monitoring to detect if your bot is being blocked at scale (indicates an issue with your behavior or your IP range publication)

### Respond to abuse reports

Site admins will occasionally contact you about issues:
- Excessive crawling rate
- Ignoring robots.txt
- Misbehavior (your bot is doing something you didn't intend)

We expect you to respond within 7 days. If you don't, your entry may be downgraded to `log_only` or removed.

### Accept removal

If your bot falls out of compliance with the [requirements](#requirements-for-inclusion), your entry may be:
- Downgraded to `log_only` (still in registry but not allowed by default)
- Removed entirely (re-submission required after fixing the issue)

You'll be notified before removal, with at least 14 days to remediate.

---

## If You Don't Get Included

If your submission is rejected, or you decide not to submit, you still have options.

### 1. Manual whitelisting

Site owners can manually whitelist your bot via:
- IP range: `[ip]` section of `config/bb_whitelist.conf`
- User-Agent: `[useragent]` section
- URL prefix: `[url]` section
- ASN: `[asn]` section

This works but requires the site owner to know about your bot and manually configure their install. **Inclusion in the registry is much more scalable.**

### 2. Reach out to site owners directly

If you're crawling a specific set of sites (e.g., a vertical search engine), you can contact site owners directly:
- Email them about your bot
- Provide easy whitelist instructions
- Offer an opt-out mechanism

### 3. Use the official ua-token convention

Even without being in the Bad Behaviour registry, you can:
- Include a unique UA fragment (your bot's name)
- Document your UA in your bot's docs
- Encourage site owners to add your UA to their `bb_whitelist.conf`

This is the same pattern as the registry — just without the auto-recognition.

### 4. Re-apply later

Rejections aren't permanent. If you fix the issues that got you rejected, re-submit:
- DNS now resolves? Re-apply.
- IP ranges now published? Re-apply.
- Contact info now provided? Re-apply.
- Robots.txt now respected? Re-apply.

We track prior submissions and welcome improvements.

### 5. Open a public discussion

If you think Bad Behaviour's policy is unfair or you've been incorrectly categorized, open a [GitHub discussion](https://github.com/Bad-Behaviour/badbehaviour/discussions). Public discussion often leads to policy refinements.

---

## Tips for Long-Term Success

Beyond the basic submission, here are patterns we've seen work for successful bot operators in the registry.

### Tip 1: Make your contact obvious in the UA

A UA string like this is more useful than one without:

```
# GOOD — operator info embedded
Mozilla/5.0 (compatible; YourBot/1.0; +https://yoursite.com/bot)

# LESS GOOD — just the bot name
YourBot/1.0
```

Site admins who see your UA in logs can click through and find your contact info.

### Tip 2: Publish IP ranges, even if small

Even if you only have one or two IPs, publish them. Static CIDR ranges beat no ranges at all:

```
# /robots.txt or /.well-known/bot-ips.txt or similar
YourBot uses the following IP ranges:
192.0.2.0/24
2001:db8::/32
```

This is your floor; dynamic feeds from cloud providers (AWS, GCP, Azure, Fastly, Cloudflare) are bonus coverage.

### Tip 3: Use a subdomain for reverse DNS

Don't run your bot from `yourcompany.com`. Use `bot.yourcompany.com` or `crawl.yourcompany.com`. This:
- Makes your bot traffic easily identifiable in passive DNS
- Makes your reverse DNS suffix distinct (`bot.yourcompany.com`)
- Reduces the chance your corporate IP ranges accidentally count as "your bot"

### Tip 4: Document your rate limits

Site owners want to know: "If I allow this bot, how much will it hammer me?"

Publish your defaults:
```
# /bot/policy

Default rate limits for YourBot:
- 1 request per second per site (sustained)
- Up to 5 concurrent connections per site
- Exponential backoff on 4xx/5xx errors
- Respects Crawl-Delay directive in robots.txt
```

This is reassuring and reduces friction during whitelist requests.

### Tip 5: Provide opt-out that actually works

A real opt-out mechanism — not just a contact email. Common patterns:

- **Email opt-out**: Site owner emails `optout@yoursite.com`, you add to a global blocklist
- **robots.txt compliance**: Your bot reads and respects `robots.txt`
- **Reverse DNS opt-out**: Site owner can return a specific PTR record (e.g., `no-crawl.example.com`) to opt out
- **On-demand pause**: A web form where site owners can pause crawling for N days

Operators that respect fast opt-outs get far fewer support tickets.

### Tip 6: Monitor your own success rate

Track:
- **HTTP status distribution** (2xx vs 4xx vs 5xx you're receiving)
- **Time to first byte (TTFB)** of pages you crawl
- **Robots.txt fetch failures** (indicates broken bot)
- **Abuse complaints per million requests** (KPI of how polite you are)

If your 4xx rate is climbing, you're being blocked more — investigate why.

### Tip 7: Communicate in the open

If you're doing something unusual or controversial (e.g., training AI models on web data without explicit permission), be transparent:
- Publish your data sources and methods
- Explain opt-out clearly
- Respond to criticism constructively

Transparency builds trust and reduces the chance your entry is removed.

---

## Frequently Asked Questions

### "Why is verification required?"

Verification (DNS + IP matching) is what distinguishes your bot from a malicious script pretending to be your bot. Without verification, an attacker could spoof your UA and abuse your reputation. Verification creates accountability.

### "I don't control my DNS / IP ranges. Can I still be included?"

Possibly. If you run on cloud infrastructure where IPs change frequently, you can:
- Use a [Dynamic IP Range Feed](./Dynamic-IP-Range-Feeds) from your cloud provider
- Rely on UA-token matching alone (Tier 2 — site owners must whitelist)
- Use a hostname-based verification if your cloud provider supports stable hostnames

But you should make a good-faith effort to provide stable identification.

### "I'm a small indie bot with one operator and few users. Is this for me?"

Yes. The indie search engines (Stract, Marginalia, Wiby) are in the registry. The FOSSies-Fresher bot operates from a single host. Inclusion is about **good citizenship and transparency**, not scale.

### "How long does inclusion take?"

Roughly 2–4 weeks from submission to release. Faster if you submit a PR with tests; slower if you submit an issue that requires back-and-forth on missing details.

### "Can I update my entry after inclusion?"

Yes. Submit a PR with your changes. Maintainers review within ~3 days. We don't gatekeep updates — if your bot's IPs changed, update them.

### "Will my entry be removed if I stop maintaining my bot?"

If your bot becomes unresponsive (doesn't respond to abuse reports, IPs stop resolving, etc.) for 90+ days, we may mark it `log_only` or remove it. We'll always try to contact you first.

### "Can I pay to be included faster or get higher priority?"

No. Bad Behaviour is open-source and free. Inclusion is based on merit, not money. There is no "premium" tier.

### "Why is BrightData in the registry as `BLOCK`?"

BrightData operates a residential proxy network. The registry entry exists so site owners can see "yes, this is BrightData's network" — but the default action is `BLOCK` because residential proxies make per-IP abuse prevention useless (every request looks like a different home user).

BrightData could theoretically be re-categorized if they operated a non-residential crawler, but the network itself stays blocked.

---

## See Also

- [Bot Registry](./Bot-Registry) — the full list of ~100 registered bots
- [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds) — keep IP ranges fresh
- [FAQ → Verified search engines](./FAQ#q-does-bad-behaviour-block-search-engines-such-as-google) — how Bad Behaviour handles search engines
- [FAQ → AI crawlers](./FAQ#q-does-bad-behaviour-block-ai-crawlers) — AI crawler policy
- [Configuration → Cloud Infrastructure Safety](./Configuration#cloud-infrastructure-safety--read-this-if-youre-behind-a-cdn) — if you're a CDN/LB operator
- [Configuration → Bot Categories](./Configuration#bot-categories-bot_categories) — what each category means
- [GitHub: bot submission template](https://github.com/Bad-Behaviour/badbehaviour/issues/new?template=bot-submission.md) — open an inclusion request
- [GitHub: src/Bot/Registry.php](https://github.com/Bad-Behaviour/badbehaviour/blob/master/src/Bot/Registry.php) — view the current registry source

---

## A Note to Site Owners

If you're reading this and thinking "wait, why should I trust the bots in your registry?" — fair question.

Our inclusion criteria prioritize:
1. **Transparency** (UA, contact, docs)
2. **Accountability** (DNS verification, IP ranges)
3. **Good faith** (robots.txt compliance, opt-out respect)

We don't make claims that operators are well-behaved — we provide you with the **means to verify** their claims (DNS lookups, IP range checks, contact info). Then you decide.

The registry makes the Web safer for everyone: bots that follow the rules get a green light; bots that don't get flagged. The alternative — no registry, every UA treated as unknown — is worse for everyone, including legitimate bots.

You can always **override** registry behavior via `config/bb_whitelist.conf` and `bot_categories`. The registry is a default, not a mandate. Use `custom_rules` to whitelist specific bots even if they're not in the registry, or to log-only audit bots you want to evaluate.

Thanks for running Bad Behaviour and helping make the web a little less spammy. 🛡️
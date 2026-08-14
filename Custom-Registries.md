# Custom Registries

By default, Bad Behaviour ships with **~100 verified bots** across 11 categories — covering global search engines, AI crawlers, social platforms, monitoring, archives, and more. But not every site needs every bot.

This page shows you how to:

- **Use a smaller, curated subset** (`minimal`, `verified-only`, `eu-only`, etc.)
- **Exclude specific categories** (e.g., block all SEO crawlers by default)
- **Replace the registry entirely** with a custom set
- **Add your own bots** without forking the library
- **Compile different registry configurations** for different deployments (multi-tenant)

If the default ~100-bots-in-everything works for you, **you don't need to read this page**. This is for sites that need fine-grained control over bot recognition.

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Available Presets](#available-presets)
3. [Configuration File Format](#configuration-file-format)
4. [Custom Bots](#custom-bots)
5. [Category Filtering](#category-filtering)
6. [Building a Custom Registry from Scratch](#building-a-custom-registry-from-scratch)
7. [Programmatic API](#programmatic-api)
8. [Multi-Tenant Deployments](#multi-tenant-deployments)
9. [Performance Impact](#performance-impact)
10. [Testing Custom Registries](#testing-custom-registries)
11. [Troubleshooting](#troubleshooting)
12. [See Also](#see-also)

---

## Quick Start

Create `config/bb_registry.php`:

```php
<?php
return [
    'preset' => 'minimal',
];
```

That's it. From now on, Bad Behaviour uses only the ~30 bots in the `minimal` preset — not the full ~100.

To verify it worked:

```bash
php -r "
require 'vendor/autoload.php';
\$reg = BadBehaviour\\Bot\\RegistryFactory::fromFile();
echo 'Loaded ' . \$reg->count() . ' bots' . PHP_EOL;
"
# Output: Loaded 30 bots
```

---

## Available Presets

Each preset is a curated subset optimized for specific use cases.

| Preset | Bots | Description |
|---|---|---|
| `full` *(default)* | ~100 | All shipped bots across all categories |
| `minimal` | ~30 | The most commonly-encountered bots only |
| `verified-only` | ~70 | Only bots with DNS verification or IP ranges |
| `no-ai` | ~85 | Everything except AI crawlers |
| `no-seo` | ~88 | Everything except SEO crawlers |
| `eu-only` | ~25 | European search engines + EU-relevant bots |
| `human-only` | 0 | Empty registry (use with `additions` for known bots) |
| `custom` | varies | Use ONLY the bots you define in `bots` |

### When to use each preset

**`full`** — Default. Use unless you have specific reasons not to.

**`minimal`** — You want the smallest possible registry for performance, or you don't care about regional/niche bots. Reduces memory + index size by ~70%.

**`verified-only`** — You're skeptical of bots that can't prove their identity. Bots with only UA-token matching (without DNS or IP ranges) get excluded. Stricter but may miss some legitimate regional bots.

**`no-ai`** — You want to block all AI crawlers by default. Site owners who explicitly opt-in via `ai_crawlers.allowed[]` can still allow specific AI bots.

**`no-seo`** — You don't want any SEO crawlers (Ahrefs, Semrush, etc.) touching your site. They'll be blocked or challenged regardless of verification.

**`eu-only`** — GDPR-conscious sites that prefer European search engines and archives. Useful for sites hosted in the EU or subject to EU jurisdiction.

**`human-only`** — The strictest option: zero recognized bots. Combined with `additions`, you can build a "humans + specific known-good bots" registry. **Remember: `cloud_infrastructure` MUST still be in your additions or your CDN will mark your origin unhealthy.**

**`custom`** — You want full control. Provide every bot definition explicitly. Use when:
- You have regulatory/compliance requirements not covered by presets
- You're running a closed-network intranet with internal bots only
- You want to test a new registry before deploying widely

---

## Configuration File Format

The full configuration format for `config/bb_registry.php`:

```php
<?php
return [
    // ===== Required =====
    'preset' => 'minimal',

    // ===== Optional category filters (applied after preset) =====
    'exclude_categories' => ['seo_crawler'],
    'include_categories' => ['cloud_infrastructure'],  // force-include

    // ===== Optional bot-level filters =====
    'exclude_bots' => ['petal'],

    // ===== Optional additions =====
    'additions' => [
        'internal_uptime_monitor' => [
            'name' => 'Internal Uptime Monitor',
            'user_agent_patterns' => ['InternalMonitor/1.0'],
            'host_patterns' => ['monitor.internal'],
            'ip_ranges' => ['10.0.0.0/8'],
            'verify_dns' => true,
            'dns_suffix' => 'monitor.internal',
            'category' => 'monitoring',
            'robots_txt_token' => null,
            'default_action' => 'allow',
            'description' => 'Our internal uptime checker',
        ],
    ],

    // ===== Required only when preset = 'custom' =====
    // 'bots' => [
    //     'your_bot' => [
    //         'name' => 'Your Bot',
    //         'user_agent_patterns' => ['YourBot'],
    //         'host_patterns' => ['yourdomain.com'],
    //         'ip_ranges' => ['192.0.2.0/24'],
    //         'verify_dns' => true,
    //         'dns_suffix' => 'yourdomain.com',
    //         'category' => 'search_engine',
    //         'robots_txt_token' => 'YourBot',
    //         'default_action' => 'allow',
    //     ],
    // ],
];
```

### Schema reference

**`preset`** *(string, required)* — One of `full`, `minimal`, `verified-only`, `no-ai`, `no-seo`, `eu-only`, `human-only`, `custom`. Defaults to `full` if not specified.

**`exclude_categories`** *(string[], optional)* — Categories to remove from the preset selection. Valid values:

```
search_engine, ai_crawler, social_crawler, seo_crawler,
archive_crawler, monitoring, feed_reader, shopping_crawler,
cloud_infrastructure, security_scanner
```

**`include_categories`** *(string[], optional)* — Force these categories to be present, even if `exclude_categories` would remove them. Useful for safety: keep `cloud_infrastructure` no matter what.

**`exclude_bots`** *(string[], optional)* — Bot IDs to remove. Use when you want to keep a category but exclude specific bots (e.g., `['petal', 'brightdata']`).

**`additions`** *(array, optional)* — Custom bots added on top of the preset. Same schema as registry entries. See [Custom Bots](#custom-bots).

**`bots`** *(array, required only when `preset = 'custom'`)* — The complete bot list. See [Building a Custom Registry from Scratch](#building-a-custom-registry-from-scratch).

---

## Custom Bots

Use `additions` to add your own bots without forking the library. The schema matches `BotDefinition`:

```php
'additions' => [
    'your_bot_id' => [
        // Required
        'name'                => 'Your Bot Display Name',
        'user_agent_patterns' => ['YourBot', 'YourBot/1.0'],
        'category'            => 'search_engine',  // See category list

        // Optional but recommended
        'host_patterns'       => ['yourdomain.com'],
        'ip_ranges'           => ['192.0.2.0/24'],
        'verify_dns'          => true,
        'dns_suffix'          => 'yourdomain.com',
        'robots_txt_token'    => 'YourBot',
        'default_action'      => 'allow',  // allow, challenge, block, log_only
        'description'         => 'What your bot does (1-2 sentences)',
    ],

    // Multiple bots in one file
    'another_bot_id' => [
        // ... same schema ...
    ],
],
```

### Required fields

| Field | Type | Notes |
|---|---|---|
| `name` | string | Human-readable display name |
| `user_agent_patterns` | string[] | At least one UA fragment; ≥4 chars each (indexable) |
| `category` | string | One of 11 valid categories |

### Optional fields

| Field | Type | Default | Notes |
|---|---|---|---|
| `host_patterns` | string[] | `[]` | Hostnames this bot operates from |
| `ip_ranges` | string[] | `[]` | CIDR ranges — see [Bot Registry → IP Ranges](./Bot-Registry#per-category-reference) |
| `verify_dns` | bool | `false` | Whether to verify reverse DNS |
| `dns_suffix` | string | `null` | DNS suffix for verification (e.g., `yourdomain.com`) |
| `robots_txt_token` | string | `null` | Token for `robots.txt` (omit if your bot doesn't support it) |
| `default_action` | string | `'allow'` | Verified-only fallback action: `allow`, `challenge`, `block`, `log_only` |
| `description` | string | `''` | Short description for documentation |

### Category reference

```
search_engine, ai_crawler, social_crawler, seo_crawler,
archive_crawler, monitoring, feed_reader, shopping_crawler,
cloud_infrastructure, security_scanner
```

**`cloud_infrastructure`** is special — it always hardcodes to `ALLOW`. See [Configuration → Cloud Infrastructure Safety](./Configuration#cloud-infrastructure-safety--read-this-if-youre-behind-a-cdn).

### Validation

Bad Behaviour validates the additions when loading. Invalid entries are logged and skipped (rather than failing the entire registry):

```php
// Examples of invalid entries and what happens
'no_user_agent' => [
    'name' => 'Bad',
    'user_agent_patterns' => [],  // ← Empty, will be skipped
    'category' => 'search_engine',
],

'bad_category' => [
    'name' => 'Bad',
    'user_agent_patterns' => ['Foo'],
    'category' => 'made_up_category',  // ← Invalid, will be skipped
],

'bad_cidr' => [
    'name' => 'Bad',
    'user_agent_patterns' => ['Foo'],
    'category' => 'search_engine',
    'ip_ranges' => ['not-a-cidr'],  // ← Invalid CIDR, will be skipped
],
```

Errors are logged via `$adapter->log('warning', 'Invalid registry entry', [...])`.

---

## Category Filtering

Category filters are applied **after** preset selection. There are three distinct filter verbs, each with unambiguous semantics:

| Filter | Semantic | Use case |
|---|---|---|
| `exclude_categories` | Subtractive — drops bots in these categories | "I don't want SEO crawlers" |
| `include_categories` | **Additive** — merges bots from the full registry whose category matches | "Make sure cloud_infrastructure is always present" |
| `only_categories` | Restrictive — keeps ONLY bots in these categories | "Closed intranet: only monitoring + cloud" |

**Common mistake:** Using `include_categories` expecting it to restrict the registry. It does the opposite — it merges more bots in.

The filter chain is applied in this fixed order:

1. **Preset** loads a base set of bots
2. **`exclude_categories`** removes bots in these categories
3. **`exclude_bots`** removes specific bots by ID
4. **`include_categories`** merges bots from the full registry whose category matches (additive)
5. **`only_categories`** restricts to ONLY the listed categories (if set)
6. **`additions`** appends custom bots

### Examples

**Block all SEO crawlers, keep everything else:**
```php
return [
    'preset' => 'full',
    'exclude_categories' => ['seo_crawler'],
];
```

**Minimal preset, but ensure cloud probes are always present (safety net):**
```php
return [
    'preset' => 'minimal',
    'include_categories' => ['cloud_infrastructure'],  // additive merge
];
```
This gives you ~30 minimal bots PLUS all cloud_infrastructure bots (~35 total). The cloud probes are merged from the full registry, not restricting the minimal selection.

**Closed intranet with only monitoring + cloud:**
```php
return [
    'preset' => 'full',
    'only_categories' => ['monitoring', 'cloud_infrastructure'],
];
```
This restricts to ~10 bots total (monitoring + cloud only). Use `only_categories` (not `include_categories`) when you genuinely want a strict whitelist.

**Force-include cloud_infrastructure no matter what:**
```php
return [
    'preset' => 'no-ai',
    'exclude_categories' => ['cloud_infrastructure'],  // accidentally removes CDN probes!
    'include_categories' => ['cloud_infrastructure'],  // ← adds them back
];
```
With the additive semantic, `include_categories` adds cloud probes back after `exclude_categories` removes them. Safe pattern.

**Remove a specific bot but keep its category:**
```php
return [
    'preset' => 'full',
    'exclude_bots' => ['petal', 'brightdata', 'semantic_scholar'],
];
```
Useful for removing specific bots that you have a particular reason to exclude (e.g., a bot is malfunctioning, or you have a private agreement).

### Filter chains (execution order)

All filters are applied in this fixed order. Later steps override earlier ones:

| Step | Operation | Behavior |
|---|---|---|
| 1 | Load preset | Start with bots from preset (or empty for `human-only`) |
| 2 | Apply `exclude_categories` | Remove bots whose category matches |
| 3 | Apply `include_categories` | Re-add bots whose category matches (overrides exclude) |
| 4 | Apply `exclude_bots` | Remove specific bots by ID |
| 5 | Apply `additions` | Append custom bots (won't dedupe — last one wins) |

**Example: "All cloud_infrastructure + only EU search engines":**

```php
return [
    'preset' => 'eu-only',
    'include_categories' => ['cloud_infrastructure'],  // Add back EU's missing clouds
    'exclude_bots' => ['mojeek'],  // But I don't want Mojeek
];
```

---

## Building a Custom Registry from Scratch

When `preset` is `custom`, you provide the complete bot list:

```php
<?php
return [
    'preset' => 'custom',

    'bots' => [
        'my_internal_search' => [
            'name'                => 'Acme Internal Search Crawler',
            'user_agent_patterns' => ['AcmeSearch', 'AcmeSearch/1.0'],
            'host_patterns'       => ['search.acme.internal'],
            'ip_ranges'           => ['10.0.0.0/8', '172.16.0.0/12'],
            'verify_dns'          => true,
            'dns_suffix'          => 'acme.internal',
            'category'            => 'search_engine',
            'robots_txt_token'    => 'AcmeSearch',
            'default_action'      => 'allow',
            'description'         => 'Our internal content search indexer',
        ],

        // You MUST include cloud_infrastructure bots manually in custom mode.
        // Otherwise you'll block your CDN's health probes → downtime.
        'cloudflare_health' => [
            'name'                => 'Cloudflare Health Checks',
            'user_agent_patterns' => ['Cloudflare-Healthcheck'],
            'host_patterns'       => ['cloudflare.com'],
            'ip_ranges'           => [
                '173.245.48.0/20', '103.21.244.0/22', /* ...full list */
            ],
            'category'            => 'cloud_infrastructure',
            'default_action'      => 'allow',
        ],
    ],
];
```

### When to use `custom`

Use `custom` ONLY when:
- You have **regulatory/compliance requirements** not covered by presets
- You're running a **closed-network intranet** with internal bots only
- You want to **test a new registry** before deploying widely
- You need to **rewrite bot definitions** that the library ships (e.g., you disagree with the default for `petal`)

For everything else, use a preset + filters.

---

## Programmatic API

For library users who want to build registries in code (multi-tenant, runtime-loaded, etc.):

### `RegistryInterface`

```php
use BadBehaviour\Bot\RegistryInterface;

interface RegistryInterface
{
    public function all(): array;             // id => BotDefinition
    public function count(): int;
    public function has(string $botId): bool;
    public function get(string $botId): ?BotDefinition;
    public function findByUa(string $ua): array;
    public function findByTokens(string $ua): array;

    // Category accessors
    public function searchEngines(): array;
    public function aiCrawlers(): array;
    public function socialCrawlers(): array;
    public function seoCrawlers(): array;
    public function archiveCrawlers(): array;
    public function monitoring(): array;
    public function feedReaders(): array;
    public function shoppingCrawlers(): array;
    public function cloudInfrastructure(): array;
    public function securityScanners(): array;
}
```

### `RegistryFactory`

```php
use BadBehaviour\Bot\RegistryFactory;

// From config file
$registry = RegistryFactory::fromFile('/path/to/bb_registry.php');

// From array
$registry = RegistryFactory::fromArray([
    'preset' => 'minimal',
    'exclude_categories' => ['seo_crawler'],
]);

// Default registry (full set, no filtering)
$registry = RegistryFactory::default();

// Compose manually
$registry = new \BadBehaviour\Bot\Registry\MergedRegistry([
    new \BadBehaviour\Bot\Registry\DefaultRegistry(),
    new \BadBehaviour\Bot\Registry\CustomRegistry([
        'my_bot' => new BotDefinition(/* ... */),
    ]),
]);
```

### Using with `BadBehaviour`

```php
use BadBehaviour\Bot\RegistryFactory;
use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Configuration;

// Build registry
$registry = RegistryFactory::fromFile();

// Inject into BadBehaviour
$bb = new BadBehaviour($config, $registry);

// Or use the fluent API
$bb = $bb->withRegistry($registry);

// Inspect at runtime
$count = $bb->getRegistry()->count();
echo "Loaded {$count} bots";
```

### Building a registry entirely from code

```php
use BadBehaviour\Bot\BotDefinition;
use BadBehaviour\Bot\BotCategory;
use BadBehaviour\Bot\BotAction;
use BadBehaviour\Bot\Registry\InMemoryRegistry;

$registry = new InMemoryRegistry([
    'my_search' => new BotDefinition(
        id: 'my_search',
        name: 'My Search Bot',
        user_agent_patterns: ['MySearch', 'MySearchBot'],
        host_patterns: ['mybot.example.com'],
        ip_ranges: ['192.0.2.0/24'],
        verify_dns: true,
        dns_suffix: 'mybot.example.com',
        category: BotCategory::SEARCH_ENGINE,
        robots_txt_token: 'MySearchBot',
        default_action: BotAction::ALLOW,
        description: 'My custom search bot',
    ),

    'my_ai' => new BotDefinition(
        id: 'my_ai',
        name: 'My AI Crawler',
        user_agent_patterns: ['MyAI'],
        category: BotCategory::AI_CRAWLER,
        default_action: BotAction::CHALLENGE,
    ),
]);

$bb = new BadBehaviour($config, $registry);
```

---

## Multi-Tenant Deployments

If you serve multiple websites with different bot policies from one BadBehaviour installation (shared-hosting panels, white-label CMS), use the per-tenant registry pattern:

```php
<?php
// per-tenant boot
function boot_tenant(string $tenant_id, Configuration $base_config): BadBehaviour
{
    // Each tenant has their own registry file
    $registry_path = "/etc/badbehaviour/tenants/{$tenant_id}/bb_registry.php";

    if (file_exists($registry_path)) {
        $registry = RegistryFactory::fromFile($registry_path);
    } else {
        $registry = RegistryFactory::default();
    }

    return new BadBehaviour($base_config, $registry);
}

// Routes
$bb = boot_tenant($_REQUEST['site_id'], $shared_config);
$result = $bb->run();
```

### Tenant-specific presets

- `tenant_a`: `preset: 'no-ai'` (academic publisher, blocks AI training)
- `tenant_b`: `preset: 'minimal'` (small business, only common bots)
- `tenant_c`: `preset: 'human-only' + additions: cloud_infra` (private portal)

Each tenant's `bb_registry.php` lives separately. Updating one doesn't affect others.

### Memory considerations

Each `BadBehaviour` instance caches results from its `BotDetector`. With ~1000 tenants, you could see memory pressure if each keeps a 5000-entry result cache. Solutions:

1. **Share the cache adapter**: Inject the same `CacheInterface` (Redis/Memcached)
2. **Disable result caching per request**: `BotDetector` cache is per-instance, so each tenant gets its own
3. **Use `Registry::setInstance()`** instead of constructor injection: lets you swap registries cheaply between requests

```php
// Cheap registry swap between requests (global state, but isolated to process)
\BadBehaviour\Bot\Registry::setInstance($tenant_registry);
$bb = new BadBehaviour($config);  // Uses current global instance
```

---

## Performance Impact

### Loading

| Preset | Bots loaded | Cold load time | Memory |
|---|---|---|---|
| `full` | ~100 | ~5ms | ~250 KB |
| `minimal` | ~30 | ~2ms | ~80 KB |
| `verified-only` | ~70 | ~3ms | ~180 KB |
| `no-ai` | ~85 | ~4ms | ~215 KB |
| `no-seo` | ~88 | ~4ms | ~220 KB |
| `eu-only` | ~25 | ~2ms | ~65 KB |
| `human-only` | 0 | <1ms | 0 KB |
| `custom` | varies | varies | varies |

(Measured on PHP 8.2, opcache enabled.)

### Matching

Each request calls `findByUa()` which is O(n) over UA fragments. Smaller registries = faster matching:

| Registry size | findByUa() avg | Notes |
|---|---|---|
| 100 bots | ~0.4 ms | Baseline |
| 30 bots (`minimal`) | ~0.15 ms | ~3x faster |
| 0 bots (`human-only`) | ~0.02 ms | ~20x faster |

For high-traffic sites, `minimal` or `verified-only` measurably reduces per-request CPU.

### Result cache hit rate

The `BotDetector` memoizes results for 5 minutes (configurable). With smaller registries, you can keep the cache longer without memory bloat.

---

## Testing Custom Registries

### Unit testing your additions

```php
<?php

use BadBehaviour\Bot\RegistryFactory;
use PHPUnit\Framework\TestCase;

class MyRegistryTest extends TestCase
{
    public function test_my_bot_loaded(): void
    {
        $registry = RegistryFactory::fromFile(__DIR__ . '/fixtures/bb_registry.php');

        $this->assertTrue($registry->has('my_internal_search'));
        $bot = $registry->get('my_internal_search');
        $this->assertEquals('Acme Internal Search', $bot->name);
    }

    public function test_excluded_bots_absent(): void
    {
        $registry = RegistryFactory::fromArray([
            'preset' => 'full',
            'exclude_bots' => ['petal'],
        ]);

        $this->assertFalse($registry->has('petal'));
        $this->assertTrue($registry->has('googlebot')); // Others still present
    }

    public function test_cloud_infra_present_when_filtering_aggressively(): void
    {
        $registry = RegistryFactory::fromArray([
            'preset' => 'human-only',
            'include_categories' => ['cloud_infrastructure'],
        ]);

        $this->assertGreaterThan(0, count($registry->cloudInfrastructure()));
        $this->assertEquals(0, count($registry->searchEngines())); // excluded
    }
}
```

### Integration testing

```php
public function test_request_with_custom_registry(): void
{
    $registry = new \BadBehaviour\Bot\Registry\InMemoryRegistry([
        'fake_bot' => new BotDefinition(
            id: 'fake_bot',
            name: 'Fake Bot',
            user_agent_patterns: ['FakeBot'],
            host_patterns: [],
            ip_ranges: [],
            category: BotCategory::SEARCH_ENGINE,
            default_action: BotAction::BLOCK,
        ),
    ]);

    $config = Configuration::from_array([], $this->adapter);
    $bb = new BadBehaviour($config, $registry);

    $result = $bb->run_test_package(
        RequestPackage::create_for_test('FakeBot/1.0', '192.0.2.1')
    );

    $this->assertTrue($result->is_blocked());
}
```

---

## Troubleshooting

### "I excluded a category but Cloudflare still gets blocked"

You're not running `enable_dynamic_ip_ranges`, so the cloud CIDRs are static. If you exclude `cloud_infrastructure` accidentally, CF probes will be blocked.

**Fix:**
```php
'include_categories' => ['cloud_infrastructure'],  // force-include
```

Or check `enable_dynamic_ip_ranges` in `bb_config.php` — it pulls live ranges from CF/AWS/GCP feeds.

### "Cloudflare still gets blocked even with `cloud_infrastructure` included"

You may be running `preset: 'custom'` without listing cloud bots. Custom mode doesn't merge with defaults.

**Fix:** Copy the cloud definitions from `DefaultRegistry::cloudInfrastructure()` into your `bots` array.

### "My config file isn't being loaded"

Check the search path:
```php
\BadBehaviour\Bot\RegistryFactory::fromFile();  // Uses default search
```

Default search order:
1. `CONFIG_DIR/bb_registry.php` (if `CONFIG_DIR` defined)
2. `config/bb_registry.php` (CWD-relative)
3. `vendor/../config/bb_registry.php` (relative to lib)

If your file is elsewhere, pass the path explicitly:
```php
$registry = RegistryFactory::fromFile('/etc/badbehaviour/registry.php');
```

### "My custom bot isn't being detected"

Validation. Run:
```php
$registry = RegistryFactory::fromArray([...]);
foreach ($registry->all() as $id => $bot) {
    echo "{$id}: category={$bot->category->value}\n";
}
```

Common mistakes:
- `user_agent_patterns` is empty (≥1 pattern required)
- `user_agent_patterns` entries too short (<4 chars — won't be indexed)
- `category` is misspelled (must match a `BotCategory` enum value)
- `ip_ranges` has invalid CIDRs (logged as warnings, bot is dropped)

### "Performance got worse after switching to a preset"

You're probably running `full` and expecting `minimal` to be faster. Verify:
```php
echo RegistryFactory::fromFile()->count() . " bots loaded\n";
```

If you're on `full` and have 100+ bots, switch to `minimal` or `verified-only` for ~3x faster matching.

---

## See Also

- [Bot Registry](./Bot-Registry) — Full list of ~100 shipped bots
- [Configuration](./Configuration) — `enable_dynamic_ip_ranges`, `blocked_bot_categories`
- [Performance](./Performance) — Static resource skipping, caching
- [Multi-Tenant](./Multi-Tenant) — Sharing one library across many sites

---

## API Reference (Quick)

| Class | Purpose |
|---|---|
| `BadBehaviour\Bot\RegistryInterface` | Read-only bot registry contract |
| `BadBehaviour\Bot\RegistryFactory` | Build registries from config/code |
| `BadBehaviour\Bot\Registry\DefaultRegistry` | All ~100 shipped bots |
| `BadBehaviour\Bot\Registry\FilteredRegistry` | Apply keep/exclude filters |
| `BadBehaviour\Bot\Registry\MergedRegistry` | Combine multiple registries |
| `BadBehaviour\Bot\Registry\CustomRegistry` | User-defined bots only |
| `BadBehaviour\Bot\Registry\InMemoryRegistry` | Wrap an array of bots |
| `BadBehaviour\Bot\Registry\EmptyRegistry` | No bots (humans-only) |
| `BadBehaviour\Bot\Registry\Presets` | `full`, `minimal`, `eu-only`, etc. |

---
# Multi-Tenant Deployments

If you serve multiple websites with different bot policies from one BadBehaviour installation — shared-hosting panels, white-label CMS, hosting providers, agency deployments — this page is for you.

The pluggable `RegistryInterface` contract makes multi-tenant support a first-class concern. Every tenant can have:

- Their own bot set (preset, filters, additions)
- Their own configuration (rate limits, AI policy, detector toggles)
- Their own cache backend (shared Redis, isolated file caches)

— without forking the library or re-implementing detection logic.

This page covers the four patterns most teams use in practice, from "easiest to deploy" to "most control".

---

## Table of Contents

1. [When you actually need this](#when-you-actually-need-this)
2. [Pattern 1: Shared process, per-request swap](#pattern-1-shared-process-per-request-swap)
3. [Pattern 2: Per-tenant config files](#pattern-2-per-tenant-config-files)
4. [Pattern 3: Per-tenant database](#pattern-3-per-tenant-database)
5. [Pattern 4: Fully isolated tenant instances](#pattern-4-fully-isolated-tenant-instances)
6. [Caching considerations](#caching-considerations)
7. [Performance](#performance)
8. [Testing multi-tenant setups](#testing-multi-tenant-setups)
9. [Common pitfalls](#common-pitfalls)
10. [See Also](#see-also)

---

## When you actually need this

You **need** a multi-tenant setup if any of the following apply:

- You serve **multiple distinct websites** from one PHP process (white-label CMS, hosting panel, SaaS).
- Different customers require **different bot policies** (one blocks all SEO crawlers, another allows them).
- You need **per-tenant rate limits** (a high-volume customer gets 10× the defaults of a free-tier customer).
- You want **per-tenant whitelist overrides** (a customer maintains their own IPs).
- You're building a **federated network** where each node has its own trust model.

You **don't** need this if:

- You serve one site with one bot policy — use the default.
- Multiple sites, but **identical policies** — configure once, share the `BadBehaviour` instance, use per-tenant IPs via `reverse_proxy.addresses`.
- Different sites on **different processes / containers** — each gets its own config file, no shimming needed.

---

## Pattern 1: Shared process, per-request swap

**Use when**: All tenants share most configuration, but you need to swap the bot registry (or a small set of settings) per request based on the host being served.

### How it works

```php
<?php
// index.php — shared front controller

require __DIR__ . '/vendor/autoload.php';

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;
use BadBehaviour\Bot\RegistryFactory;
use BadBehaviour\Bot\Registry\MergedRegistry;
use BadBehaviour\Bot\Registry\DefaultRegistry;

// === Bootstrap once per worker (NOT per request) ===
$adapter = new GenericAdapter();

// Detect which tenant we're serving from the host header
$host = strtolower($_SERVER['HTTP_HOST'] ?? '');
$tenant_id = matchTenant($host);  // your resolver

// Per-tenant registry: ship defaults, overlay tenant-specific bots
$base_registry = RegistryFactory::from_file();
$tenant_additions = loadTenantAdditions($tenant_id);  // your DB / file loader
$registry = new MergedRegistry([
    $base_registry,
    $tenant_additions,  // later wins on ID collision
]);

// Per-tenant config — base settings overridden by tenant overrides
$base_config = $adapter->get_settings();
$tenant_overrides = loadTenantConfig($tenant_id);  // ['ai_crawlers' => ['allowed' => []], ...]
$config = Configuration::from_array(
    array_merge($base_config, $tenant_overrides),
    $adapter
);

// === Per-request: swap registry, run ===
$bb = new BadBehaviour($config, $registry);

$result = $bb->run();
if ($result->is_actionable()) {
    $bb->handle_result($result);
}
```

### Helper functions

```php
function matchTenant(string $host): string
{
    // Strip port
    $host = preg_replace('/:\d+$/', '', $host);

    // Map hostname to tenant ID
    return match (true) {
        str_ends_with($host, '.agency-platform.com') => resolveAgency($host),
        $host === 'free.platform.com'                  => 'free',
        $host === 'pro.platform.com'                   => 'pro',
        default                                       => 'default',
    };
}

function loadTenantAdditions(string $tenant_id): \BadBehaviour\Bot\RegistryInterface
{
    // Custom file per tenant, or DB lookup
    $file = __DIR__ . "/tenants/{$tenant_id}/bb_registry_additions.php";
    if (file_exists($file)) {
        return new \BadBehaviour\Bot\Registry\CustomRegistry(
            require $file
        );
    }
    return new \BadBehaviour\Bot\Registry\InMemoryRegistry([]);
}

function loadTenantConfig(string $tenant_id): array
{
    // Override only what tenants care about
    return match ($tenant_id) {
        'free' => [
            'rate_limits' => [
                'global'   => ['requests' => 200, 'window' => 3600],
                'per_minute' => ['requests' => 20, 'window' => 60],
            ],
            'ai_crawlers' => [
                'allowed' => [],  // no AI crawlers on free tier
            ],
        ],
        'pro' => [
            'rate_limits' => [
                'global'   => ['requests' => 5000, 'window' => 3600],
                'per_minute' => ['requests' => 200, 'window' => 60],
            ],
            'ai_crawlers' => [
                'allowed' => ['GPTBot', 'ClaudeBot', 'Google-Extended'],
            ],
        ],
        default => [],  // no overrides for default tenant
    };
}
```

### Pros / cons

| ✅ | ❌ |
|---|---|
| Simple — one `BadBehaviour` constructor call per request | Registry rebuilt per request (~1ms for typical tenant configs) |
| No global state | Can't share instance across requests in long-running workers (CLI daemons) |
| Hot-swappable — change tenant policy without restart | Per-request construction adds latency (~0.5–2ms) |
| Standard `RegistryInterface` composition | Per-tenant cache isolation requires careful key namespacing |

---

## Pattern 2: Per-tenant config files

**Use when**: Tenants have **distinct configurations** that don't change often — you can pre-deploy config files and let BadBehaviour's standard loader find them.

### How it works

Drop per-tenant configs into a directory structure BadBehaviour's standard config-file discovery can find:

```
config/
├── bb_config.php                  # global defaults (loaded by DefaultAdapter)
├── bb_registry.php                # global bot registry defaults
├── bb_whitelist.conf              # global whitelist
└── tenants/
    ├── acme-corp/
    │   ├── bb_config.php          # tenant-specific overrides
    │   ├── bb_registry.php        # tenant-specific bot set
    │   └── bb_whitelist.conf
    └── globex/
        ├── bb_config.php
        ├── bb_registry.php
        └── bb_whitelist.conf
```

Resolve which config to load per request, then point BadBehaviour at it:

```php
<?php

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;
use BadBehaviour\Bot\RegistryFactory;

function bootTenant(string $tenant_id): BadBehaviour
{
    $config_dir = __DIR__ . "/config/tenants/{$tenant_id}";
    $config_file    = $config_dir . '/bb_config.php';
    $registry_file  = $config_dir . '/bb_registry.php';

    if (!is_dir($config_dir)) {
        throw new \RuntimeException("Unknown tenant: {$tenant_id}");
    }

    $adapter = new GenericAdapter();

    // Load per-tenant configuration
    $config = Configuration::from_file($config_file, $adapter);

    // Load per-tenant bot registry
    $registry = RegistryFactory::from_file($registry_file);

    return new BadBehaviour($config, $registry);
}

// In your front controller:
$tenant_id = matchTenant($_SERVER['HTTP_HOST'] ?? '');
$bb = bootTenant($tenant_id);

$result = $bb->run();
if ($result->is_actionable()) {
    $bb->handle_result($result);
}
```

### Per-tenant `bb_registry.php`

`config/tenants/acme-corp/bb_registry.php`:

```php
<?php
return [
    'preset'    => 'minimal',
    'additions' => [
        'acme_internal_crawler' => [
            'name'                => 'Acme Internal Search Crawler',
            'user_agent_patterns' => ['AcmeBot', 'AcmeBot/1.0'],
            'host_patterns'       => ['crawler.acme.internal'],
            'ip_ranges'           => ['10.50.0.0/16'],
            'verify_dns'          => true,
            'dns_suffix'          => 'acme.internal',
            'category'            => 'search_engine',
            'robots_txt_token'    => 'AcmeBot',
            'default_action'      => 'allow',
        ],
    ],
];
```

### Pros / cons

| ✅ | ❌ |
|---|---|
| Standard config-file loading — no custom code paths | Adding a tenant requires deploying a new directory |
| Version-controlled alongside code | Can't change tenant config without a deploy |
| Easy to debug — `cat config/tenants/acme/bb_config.php` shows everything | Per-tenant overrides can drift from the global baseline |
| Works with any adapter | Each tenant config is loaded fresh per request (no in-process caching) |

---

## Pattern 3: Per-tenant database

**Use when**: Tenants are **dynamically provisioned** (e.g., a SaaS where customers sign up), or you need to update tenant policies **without code deploys**.

### How it works

Store tenant configuration and bot overrides in a database, load on demand, compose with the shipped registry:

```
┌─────────────────────────────────────────────────┐
│ tenants table                                   │
│   id, name, status, config_json, plan           │
└─────────────────────────────────────────────────┘
┌─────────────────────────────────────────────────┐
│ tenant_bots table                               │
│   tenant_id, bot_id, action_override,           │
│   enabled, ip_whitelist_json                    │
└─────────────────────────────────────────────────┘
```

```php
<?php

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;
use BadBehaviour\Bot\RegistryFactory;
use BadBehaviour\Bot\Registry\FilteredRegistry;
use BadBehaviour\Bot\Registry\MergedRegistry;
use BadBehaviour\Bot\Registry\InMemoryRegistry;
use BadBehaviour\Bot\BotDefinition;

class TenantBooter
{
    private \PDO $db;
    private GenericAdapter $adapter;

    public function __construct(\PDO $db)
    {
        $this->db = $db;
        $this->adapter = new GenericAdapter();
    }

    public function boot(string $tenant_id): BadBehaviour
    {
        $tenant = $this->loadTenant($tenant_id);
        if (!$tenant) {
            throw new \RuntimeException("Unknown tenant: {$tenant_id}");
        }

        $config = $this->buildConfig($tenant);
        $registry = $this->buildRegistry($tenant_id);

        return new BadBehaviour($config, $registry);
    }

    private function loadTenant(string $tenant_id): ?array
    {
        $stmt = $this->db->prepare('SELECT * FROM tenants WHERE id = ? AND status = ?');
        $stmt->execute([$tenant_id, 'active']);
        $row = $stmt->fetch(\PDO::FETCH_ASSOC);
        if (!$row) return null;
        $row['config'] = json_decode($row['config_json'] ?? '{}', true);
        return $row;
    }

    private function buildConfig(array $tenant): Configuration
    {
        $base = $this->adapter->get_settings();
        $overrides = $tenant['config'] ?? [];

        // Plan-based rate limits
        if (isset($tenant['plan'])) {
            $overrides['rate_limits'] = array_merge(
                $overrides['rate_limits'] ?? [],
                $this->rateLimitsForPlan($tenant['plan'])
            );
        }

        return Configuration::from_array(
            array_merge_recursive($base, $overrides),
            $this->adapter
        );
    }

    private function buildRegistry(string $tenant_id): \BadBehaviour\Bot\RegistryInterface
    {
        $base = RegistryFactory::from_file();

        // Per-tenant bot overrides
        $bot_overrides = $this->loadBotOverrides($tenant_id);

        // Layered: defaults → global filters → tenant filters → tenant additions
        $registry = $base;

        if (!empty($bot_overrides['exclude_categories'])) {
            $registry = new FilteredRegistry(
                $registry,
                exclude_categories: $bot_overrides['exclude_categories']
            );
        }

        if (!empty($bot_overrides['exclude_bots'])) {
            $registry = new FilteredRegistry(
                $registry,
                exclude_bots: $bot_overrides['exclude_bots']
            );
        }

        if (!empty($bot_overrides['additions'])) {
            $additions = $this->buildAdditions($bot_overrides['additions']);
            $registry = new MergedRegistry([$registry, $additions]);
        }

        return $registry;
    }

    private function loadBotOverrides(string $tenant_id): array
    {
        $stmt = $this->db->prepare('
            SELECT bot_id, action_override, enabled, ip_whitelist_json
            FROM tenant_bots
            WHERE tenant_id = ?
        ');
        $stmt->execute([$tenant_id]);

        $additions = [];
        $exclude_bots = [];

        while ($row = $stmt->fetch(\PDO::FETCH_ASSOC)) {
            if (!$row['enabled']) {
                $exclude_bots[] = $row['bot_id'];
                continue;
            }
            // Custom bots enabled for this tenant → load full definition
            $additions[] = $this->loadCustomBot($row['bot_id']);
        }

        return [
            'exclude_bots' => $exclude_bots,
            'additions'    => $additions,
        ];
    }

    private function rateLimitsForPlan(string $plan): array
    {
        return match ($plan) {
            'free' => [
                'global'   => ['requests' => 200,  'window' => 3600],
                'per_minute' => ['requests' => 20,  'window' => 60],
            ],
            'pro' => [
                'global'   => ['requests' => 5000, 'window' => 3600],
                'per_minute' => ['requests' => 200, 'window' => 60],
            ],
            'enterprise' => [
                'global'   => ['requests' => 50000, 'window' => 3600],
                'per_minute' => ['requests' => 1000, 'window' => 60],
            ],
            default => [],
        };
    }

    private function buildAdditions(array $bot_defs): InMemoryRegistry
    {
        $bots = [];
        foreach ($bot_defs as $def) {
            $bots[$def['id']] = new BotDefinition(
                id: $def['id'],
                name: $def['name'],
                user_agent_patterns: $def['user_agent_patterns'],
                host_patterns: $def['host_patterns'] ?? [],
                ip_ranges: $def['ip_ranges'] ?? [],
                verify_dns: $def['verify_dns'] ?? false,
                dns_suffix: $def['dns_suffix'] ?? null,
                category: \BadBehaviour\Bot\BotCategory::from($def['category']),
                robots_txt_token: $def['robots_txt_token'] ?? null,
                default_action: \BadBehaviour\Bot\BotAction::from($def['default_action'] ?? 'allow'),
                description: $def['description'] ?? '',
            );
        }
        return new InMemoryRegistry($bots);
    }

    private function loadCustomBot(string $bot_id): array
    {
        // Fetch full bot definition from your custom-bots table
        // (omitted — depends on your schema)
        return [];
    }
}

// Usage:
$booter = new TenantBooter($pdo);
$bb = $booter->boot('tenant-abc-123');

$result = $bb->run();
if ($result->is_actionable()) {
    $bb->handle_result($result);
}
```

### Pros / cons

| ✅ | ❌ |
|---|---|
| Dynamic provisioning — no deploys needed | Database hit per request (mitigate with Redis cache layer) |
| Per-tenant UI to manage bots / config | Schema management overhead |
| Tenant policies can change in real time | Risk of inconsistent state between DB and shipped defaults |
| Tracks tenant-specific data (analytics, billing) | More code to write and maintain |

---

## Pattern 4: Fully isolated tenant instances

**Use when**: Tenants are entirely separate deployments (different processes, different containers, different databases). You want zero cross-tenant coupling, including rate-limit counters.

### How it works

Each tenant runs in its own process/container with its own:
- `bb_config.php` and `bb_registry.php`
- Cache backend (separate Redis namespace or file cache dir)
- Database (or separate tables per tenant)
- Adapter (pointed at the right DB)

The "multi-tenant" part is purely **infrastructure** — at the application level, each tenant is just a regular BadBehaviour install.

```
nginx
├── /etc/nginx/sites/tenant1.platform.com.conf
│   ├── root: /var/www/platform/tenant1/
│   ├── fastcgi_pass: unix:/run/php/tenant1.sock;
│   └── env: BB_TENANT=tenant1
├── /etc/nginx/sites/tenant2.platform.com.conf
│   ├── root: /var/www/platform/tenant2/
│   ├── fastcgi_pass: unix:/run/php/tenant2.sock;
│   └── env: BB_TENANT=tenant2
```

Each PHP-FPM pool is configured to use its own:

```ini
; /etc/php-fpm.d/tenant1.conf
[tenant1]
user = www-tenant1
group = www-tenant1
listen = /run/php/tenant1.sock
env[BB_CONFIG_DIR] = /etc/badbehaviour/tenant1
env[BB_CACHE_DIR]  = /var/cache/badbehaviour/tenant1
```

BadBehaviour picks these up automatically:

```php
// config/bb_config.php (per-tenant)
$config_file = defined('BB_CONFIG_DIR') ? BB_CONFIG_DIR . '/bb_config.php' : 'config/bb_config.php';

// Or via the standard config_dir resolution:
$config_file = (defined('CONFIG_DIR') ? CONFIG_DIR : 'config') . '/bb_config.php';
```

The shipped `Configuration::from_file()`, `RegistryFactory::from_file()`, and `WackoWikiAdapter::get_settings()` all respect `CONFIG_DIR` / `BB_CONFIG_DIR`.

### Pros / cons

| ✅ | ❌ |
|---|---|
| Zero cross-tenant coupling — strongest isolation | Most infrastructure overhead |
| Each tenant can use different PHP versions, extensions | Per-tenant update / restart cycles |
| Easy to debug — `tail /var/log/badbehaviour/tenant1.log` | Higher memory footprint (one PHP-FPM pool per tenant) |
| Per-tenant scaling — high-volume tenants get more workers | Doesn't scale to thousands of tenants |
| Trivial code — each tenant is a stock BadBehaviour install | Per-tenant operational costs (monitoring, backups, etc.) |

**Suitable for**: agencies hosting a few dozen premium customers. **Not suitable for**: thousands of free-tier users.

---

## Caching considerations

Per-tenant caching is where multi-tenant setups typically fall apart. The default `FileCache` writes to a single directory and uses MD5-hashed keys — **keys from different tenants can collide if they happen to encode the same data**. In practice, this isn't a security issue (collisions just mean one tenant sees the other's cached value for an IP-rate-limit counter), but it can cause behavioural anomalies.

### Solution 1: Namespace your cache keys

```php
class TenantNamespacedCache implements \BadBehaviour\Core\Interfaces\CacheInterface
{
    public function __construct(
        private \BadBehaviour\Core\Interfaces\CacheInterface $inner,
        private string $tenant_id
    ) {}

    public function get(string $key): mixed
    {
        return $this->inner->get($this->prefix($key));
    }

    public function set(string $key, mixed $value, int $ttl): bool
    {
        return $this->inner->set($this->prefix($key), $value, $ttl);
    }

    public function delete(string $key): bool
    {
        return $this->inner->delete($this->prefix($key));
    }

    public function increment_counter(string $key, int $window): int
    {
        return $this->inner->increment_counter($this->prefix($key), $window);
    }

    public function get_counter(string $key): int
    {
        return $this->inner->get_counter($this->prefix($key));
    }

    public function get_set(string $key): array
    {
        return $this->inner->get_set($this->prefix($key));
    }

    public function add_to_set(string $key, string $value, int $ttl): bool
    {
        return $this->inner->add_to_set($this->prefix($key), $value, $ttl);
    }

    private function prefix(string $key): string
    {
        return "tenant:{$this->tenant_id}:{$key}";
    }
}

// Usage:
$base_cache = new \BadBehaviour\Cache\FileCache('/var/cache/badbehaviour');
$tenant_cache = new TenantNamespacedCache($base_cache, $tenant_id);
$adapter = new GenericAdapter($tenant_cache);
```

### Solution 2: Per-tenant Redis namespace

Most Redis client libraries support key prefixes natively:

```php
class TenantRedisCache implements \BadBehaviour\Core\Interfaces\CacheInterface
{
    public function __construct(
        private \Redis $redis,
        private string $tenant_id
    ) {}

    public function get(string $key): mixed
    {
        $val = $this->redis->get($this->prefix($key));
        return $val === false ? null : unserialize($val);
    }

    public function set(string $key, mixed $value, int $ttl): bool
    {
        return $this->redis->setex($this->prefix($key), $ttl, serialize($value));
    }

    public function delete(string $key): bool
    {
        return $this->redis->del($this->prefix($key)) > 0;
    }

    public function increment_counter(string $key, int $window): int
    {
        // ... prefix all operations ...
    }

    public function get_counter(string $key): int
    {
        $raw = $this->redis->get($this->prefix($key));
        return $raw ? (unserialize($raw)['count'] ?? 0) : 0;
    }

    public function get_set(string $key): array
    {
        return $this->redis->sMembers($this->prefix($key)) ?: [];
    }

    public function add_to_set(string $key, string $value, int $ttl): bool
    {
        $full = $this->prefix($key);
        $this->redis->sAdd($full, $value);
        $this->redis->expire($full, $ttl);
        return true;
    }

    private function prefix(string $key): string
    {
        return "bb:tenant:{$this->tenant_id}:{$key}";
    }
}
```

### Solution 3: Per-tenant file cache directory

If you use `FileCache`, point each tenant at its own directory via `CACHE_DIR`:

```php
$cache_dir = "/var/cache/badbehaviour/{$tenant_id}";
$cache = new \BadBehaviour\Cache\FileCache($cache_dir);
$adapter = new GenericAdapter($cache);
```

Or use the WackoWiki adapter pattern with `CONFIG_DIR`/`CACHE_DIR` constants per-tenant.

### Anti-pattern: shared cache, no namespacing

```php
// DON'T DO THIS
$cache = new FileCache('/var/cache/badbehaviour');   // single shared dir
foreach ($tenants as $tenant) {
    $adapter = new GenericAdapter($cache);  // all tenants share keys
}
```

Tenant A's rate-limit counter for IP `1.2.3.4` will collide with Tenant B's. One tenant's "100 requests / hour" limit might accidentally throttle traffic that should belong to another tenant.

---

## Performance

### Per-request construction cost

| Pattern | Construction overhead | Per-request total |
|---|---|---|
| Pattern 1 (per-request swap) | ~0.5–2ms | ~5–10ms total |
| Pattern 2 (per-tenant config files) | ~1–3ms (file I/O) | ~6–12ms total |
| Pattern 3 (per-tenant DB) | ~2–10ms (DB query) | ~8–20ms total |
| Pattern 4 (isolated processes) | 0ms (already loaded) | ~3–7ms total |

The dominant cost in Patterns 1–3 is **registry construction** (filter chains, UA indexing, validation). For most multi-tenant workloads this is acceptable, but for high-traffic tenants (10k+ req/min) you should cache the constructed `RegistryInterface` in process memory:

```php
class TenantBooter
{
    private array $bb_cache = [];   // key by tenant_id

    public function boot(string $tenant_id): BadBehaviour
    {
        if (!isset($this->bb_cache[$tenant_id])) {
            $this->bb_cache[$tenant_id] = $this->build($tenant_id);
        }
        return $this->bb_cache[$tenant_id];
    }
}
```

### Memory footprint per tenant

Each `RegistryInterface` instance caches its UA index and token index in memory. Budget:

| Registry size | Memory per instance |
|---|---|
| `full` preset (~100 bots) | ~250 KB |
| `minimal` preset (~30 bots) | ~80 KB |
| `FilteredRegistry` wrapper | ~10 KB overhead |
| `MergedRegistry` wrapper | ~5 KB overhead |

For 1000 tenants with the full preset, expect ~250 MB just for registry caches. Use `minimal` for low-value tenants, or shared `DefaultRegistry` + tenant-specific `MergedRegistry` overlays (Pattern 1) to amortize the cost.

### BotDetector result cache

`BotDetector` memoizes per-instance results for 5 minutes (300 seconds), with a cap of 5000 entries per instance. In a multi-tenant setup with per-request construction, **this cache is effectively useless** — it gets thrown away between requests.

If you want to keep the result cache across requests, use Pattern 4 (process-isolated) or long-running workers (CLI daemons, swoole, etc.).

---

## Testing multi-tenant setups

### Unit test: tenant A's policy doesn't affect tenant B

```php
public function test_tenant_isolation(): void
{
    $booter = new TenantBooter($this->pdo);

    // Tenant "free" blocks all AI crawlers
    $bb_free = $booter->boot('free');
    $result = $bb_free->run_test_package(
        RequestPackage::create_for_test('GPTBot/1.0', '20.15.240.1')  // not a real GPTBot IP
    );
    $this->assertTrue($result->is_blocked(), 'Free tier should block GPTBot');

    // Tenant "pro" allows GPTBot
    $bb_pro = $booter->boot('pro');
    $result = $bb_pro->run_test_package(
        RequestPackage::create_for_test('GPTBot/1.0', '20.15.240.1')
    );
    $this->assertTrue(
        in_array($result->code->value, ['challenge.required', 'allowed'], true),
        'Pro tier should not block GPTBot outright'
    );
}
```

### Integration test: tenant request gets the right config

```php
public function test_request_to_tenant_a_uses_tenant_a_config(): void
{
    // Simulate two tenants with different rate limits
    $booter = new TenantBooter($this->pdo);

    // Hammer tenant A's rate limit
    $bb_a = $booter->boot('tenant-a');
    for ($i = 0; $i < 250; $i++) {
        $bb_a->run_test_package(
            RequestPackage::create_for_test('Mozilla/5.0', "1.2.3.4")
        );
    }

    // Tenant B should NOT be affected by tenant A's traffic
    $bb_b = $booter->boot('tenant-b');
    $result = $bb_b->run_test_package(
        RequestPackage::create_for_test('Mozilla/5.0', "1.2.3.4")
    );
    $this->assertTrue($result->is_allowed(), 'Tenant B should not inherit Tenant A\'s rate counter');
}
```

### Critical test: cloud probes still pass for every tenant

```php
public function test_cloud_probes_allowed_for_every_tenant(): void
{
    $booter = new TenantBooter($this->pdo);
    $tenants = ['tenant-a', 'tenant-b', 'tenant-c', /* ... */];

    foreach ($tenants as $tenant_id) {
        $bb = $booter->boot($tenant_id);
        $result = $bb->run_test_package(
            RequestPackage::create_for_test('Cloudflare-Healthcheck', '173.245.48.1')
        );
        $this->assertTrue(
            $result->is_allowed(),
            "CRITICAL: Cloudflare probe blocked for tenant {$tenant_id}"
        );
    }
}
```

If any tenant fails this test, **do not deploy** — the tenant's bot registry is missing cloud-infrastructure entries. See [Custom Registries](./Custom-Registries) for the fix.

---

## Common pitfalls

### Pitfall 1: Tenant registry drops cloud_infrastructure accidentally

```php
// WRONG — tenant gets aggressive filtering, loses CDN probes
return [
    'preset' => 'human-only',  // empty registry — no cloud bots!
    'additions' => [/* only my internal bots */],
];

// RIGHT — always force-include cloud probes
return [
    'preset' => 'human-only',
    'include_categories' => ['cloud_infrastructure'],
    'additions' => [/* my internal bots */],
];
```

### Pitfall 2: Shared cache without namespacing

Tenant A's rate-limit counter for IP `1.2.3.4` can collide with Tenant B's. Always namespace your cache keys (see [Caching considerations](#caching-considerations)).

### Pitfall 3: Per-request DB query for tenant config

For high-traffic tenants, the per-request DB hit dominates. Two mitigations:

1. **Cache tenant config in process memory** (works for long-running PHP-FPM workers):
   ```php
   private array $config_cache = [];

   public function boot(string $tenant_id): BadBehaviour
   {
       if (!isset($this->config_cache[$tenant_id])) {
           $this->config_cache[$tenant_id] = $this->build($tenant_id);
       }
       return $this->config_cache[$tenant_id];
   }
   ```

2. **Cache tenant config in Redis** with a short TTL (5–60s):
   ```php
   $cached = $redis->get("tenant_config:{$tenant_id}");
   if ($cached) {
       $config = unserialize($cached);
   } else {
       $config = $this->loadConfigFromDb($tenant_id);
       $redis->setex("tenant_config:{$tenant_id}", 30, serialize($config));
   }
   ```

### Pitfall 4: Long-running workers holding stale tenant state

If you use Swoole, RoadRunner, or similar long-running PHP processes, a `BadBehaviour` instance cached per worker **will hold stale tenant config**. Refresh on a timer or use a short in-process cache TTL:

```php
class TenantBooter
{
    private array $cache = [];
    private int $cache_ttl = 60;  // seconds

    public function boot(string $tenant_id): BadBehaviour
    {
        $key = "{$tenant_id}:" . floor(time() / $this->cache_ttl);
        if (!isset($this->cache[$key])) {
            $this->cache[$key] = $this->build($tenant_id);
        }
        return $this->cache[$key];
    }
}
```

### Pitfall 5: Forgetting `with_registry()` doesn't mutate

```php
$bb = new BadBehaviour($config);
$bb->with_registry($new_registry);   // returns NEW instance, doesn't mutate $bb
$result = $bb->run();                // uses the OLD registry!

// RIGHT — capture the returned instance
$bb = $bb->with_registry($new_registry);
$result = $bb->run();
```

### Pitfall 6: Tenant registry not loading custom adapter

If you've written a custom `AdapterInterface` that loads tenant config from its own logic, the registry resolution might not see it. The `RegistryFactory::from_file()` reads only the `bb_registry.php` file — it doesn't go through the adapter.

For tenant-specific adapter logic (e.g. loading bot overrides from your `tenant_bots` table), use Pattern 3 and inject your custom adapter:

```php
class TenantAdapter implements \BadBehaviour\Core\Interfaces\AdapterInterface
{
    public function __construct(
        private \BadBehaviour\Core\Interfaces\AdapterInterface $base,
        private string $tenant_id
    ) {
        // Delegate everything except what you want to override
    }

    public function get_whitelist(): array
    {
        $base = $this->base->get_whitelist();
        $tenant_specific = $this->loadTenantWhitelist($this->tenant_id);
        return array_merge_recursive($base, $tenant_specific);
    }

    // ... other AdapterInterface methods delegating to $this->base
}
```

### Pitfall 7: Tenant config inheritance vs override confusion

When merging tenant overrides with the global default, decide your **precedence order** explicitly:

```php
// Option A: Tenant overrides fully replace base config (most restrictive)
$config = Configuration::from_array($tenant_config, $adapter);

// Option B: Tenant overrides layered on top of base config (default)
$config = Configuration::from_array(
    array_merge($base_config, $tenant_config),  // tenant wins
    $adapter
);

// Option C: Base config wins, tenant provides fallbacks only
$config = Configuration::from_array(
    array_merge($tenant_config, $base_config),  // base wins
    $adapter
);
```

Pick one and document it. Most multi-tenant setups use Option B (tenant wins) so customers can override defaults without modifying global config.

---

## See Also

- [Custom Registries](./Custom-Registries) — presets, filters, additions, `RegistryInterface` API
- [Configuration](./Configuration) — full settings reference and profiles
- [Bot Registry](./Bot-Registry) — full per-bot reference
- [Writing a Custom Adapter](./Writing-a-Custom-Adapter) — custom `AdapterInterface` and `CacheInterface`
- [Performance](./Performance) — static resource skipping, caching
- [Caching considerations](#caching-considerations) — per-tenant cache namespacing
- [Testing multi-tenant setups](#testing-multi-tenant-setups) — isolation tests

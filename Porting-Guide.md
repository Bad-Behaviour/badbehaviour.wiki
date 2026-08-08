# Porting Guide

As of version 3.0, the preferred method for integrating Bad Behaviour into a new platform is by implementing `BadBehaviour\Core\Interfaces\AdapterInterface`. This modern OOP approach replaces the pre-3.0 method of hooking global callback functions.

This guide answers three questions:

1. **Do I need a custom adapter at all?** (Most platforms: no.)
2. **If yes, which platforms have ready-made patterns?** (See platform-specific recipes below.)
3. **If I'm migrating from 2.x, how do I move from global functions to an adapter?** (See Legacy Port Migration.)

---

## Table of Contents

1. [Decision Tree: Do I Need a Custom Adapter?](#decision-tree-do-i-need-a-custom-adapter)
2. [Quick Start: Generic Adapter](#quick-start-generic-adapter)
3. [Out-of-the-Box Patterns for Common Platforms](#out-of-the-box-patterns-for-common-platforms)
   - [Standalone PHP scripts](#standalone-php-scripts)
   - [PHP-built static sites](#php-built-static-sites)
   - [APIs and microservices](#apis-and-microservices)
4. [Platform-Specific Porting Recipes](#platform-specific-porting-recipes)
   - [WordPress](#wordpress)
   - [Drupal](#drupal)
   - [Joomla](#joomla)
   - [TYPO3](#typo3)
   - [Laravel](#laravel)
   - [Symfony](#symfony)
   - [Slim Framework](#slim-framework)
   - [Custom PHP framework](#custom-php-framework)
5. [When You Need a Custom Adapter](#when-you-need-a-custom-adapter)
6. [Legacy Port Migration (2.x → 3.0)](#legacy-port-migration-2x--30)
7. [Testing Your Port](#testing-your-port)
8. [See Also](#see-also)

---

## Decision Tree: Do I Need a Custom Adapter?

```
START
  │
  ├─ Do you already use one of the shipped adapters?
  │   (GenericAdapter, MediaWikiAdapter, WackoWikiAdapter)
  │   └─→ No custom adapter needed. Go to Quick Start below.
  │
  ├─ Are you building a custom platform / framework?
  │   └─→ Try the GenericAdapter first.
  │       If logging doesn't matter to you (pure spam-block focus),
  │       GenericAdapter works out of the box with no DB required.
  │
  ├─ Do you want request logs in your platform's existing tables
  │   (not in a separate `bad_behaviour` table)?
  │   └─→ Yes → write a custom adapter. See Writing a Custom Adapter.
  │
  ├─ Do you need rate-limit counters to share state with other
  │   parts of your application (e.g., your platform's throttle)?
  │   └─→ Yes → implement CacheInterface backed by your shared cache.
  │
  ├─ Do you need to integrate with your platform's auth / session
  │   system (e.g., to read user roles for whitelist decisions)?
  │   └─→ Yes → custom adapter (or extend GenericAdapter).
  │
  ├─ Do you need to forward blocked requests to your platform's
  │   exception handler / error page renderer?
  │   └─→ Yes → custom adapter (or use the platform's middleware hook).
  │
  └─ Is your platform bespoke and you've already written a 2.x port
      using global function overrides?
      └─→ Migrate to an Adapter class. See Legacy Port Migration.
```

**Most users**: GenericAdapter works. Move on to [Quick Start](#quick-start-generic-adapter).

**Edge case**: If you want Bad Behaviour's rate-limit counters to be visible to / reusable by other code in your platform (e.g., for "current request count" metrics), you need a custom `CacheInterface` implementation.

**Subtle case**: If your platform already has its own database abstraction layer (e.g., WordPress's `$wpdb`, Drupal's `Database::getConnection()`), it's cleaner to use it via a custom adapter than to maintain a parallel DB connection.

---

## Quick Start: Generic Adapter

If you just want Bad Behaviour running and don't care where the logs go, the `GenericAdapter` works out of the box:

```php
<?php
require 'vendor/autoload.php';

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;

$adapter = new GenericAdapter();
$config  = Configuration::from_array([], $adapter);  // uses all defaults
$bb      = new BadBehaviour($config);

$result = $bb->run();
if ($result->is_actionable()) {
    $bb->handle_result($result);  // sends 403 / challenge HTML and exits
}
```

That's it. The `GenericAdapter`:

- Reads settings from `config/bb_config.php` (or `__DIR__/../../config/bb_config.php` if not found in CWD)
- Reads the whitelist from `config/bb_whitelist.conf`
- Stores rate-limit counters, behavioral profiles, and challenge tokens in **memory only** (lost between requests — see below)
- Returns `admin@example.com` for the block page contact
- Logs to a no-op (`log_request()` does nothing)

### Degraded mode: what "no logging" means

The `GenericAdapter` doesn't write blocked-request logs to a database. This means:

| Feature | Without logging | With logging |
|---|---|---|
| Per-request blocking | ✅ Works | ✅ Works |
| Rate limiting | ✅ Works (in-memory) | ✅ Works (persistent) |
| Behavioral detection (rotating UA/IP) | ⚠️ Limited | ✅ Full |
| Cross-request history | ❌ Lost between requests | ✅ Persists |
| IP reputation trending | ❌ No history | ✅ Queryable |
| Audit trail for support tickets | ❌ No record | ✅ In DB |

For most use cases, "blocking malicious traffic" is the only requirement and degraded mode is fine. For anything more, write a thin custom adapter (or use one of the platform-specific recipes below).

### Customising the bot registry

The shipped `GenericAdapter` uses `RegistryFactory::from_file()`, which reads `config/bb_registry.php` if present (preset, filters, additions) or falls back to `DefaultRegistry`. For programmatic control, inject a custom `RegistryInterface`:

```php
use BadBehaviour\Bot\Registry\DefaultRegistry;
use BadBehaviour\Bot\Registry\InMemoryRegistry;
use BadBehaviour\Bot\Registry\MergedRegistry;
use BadBehaviour\Bot\BotDefinition;
use BadBehaviour\Bot\BotCategory;
use BadBehaviour\Bot\BotAction;
use BadBehaviour\Bot\RegistryFactory;

$registry = new MergedRegistry([
    new DefaultRegistry(),
    new InMemoryRegistry([
        'my_internal_bot' => new BotDefinition(
            id: 'my_internal_bot',
            name: 'My Internal Search',
            user_agent_patterns: ['MySearchBot'],
            category: BotCategory::SEARCH_ENGINE,
            default_action: BotAction::ALLOW,
        ),
    ]),
]);

// Use directly
$bb = new BadBehaviour($config, $registry);

// Or pass to RegistryFactory as the default for this adapter
$adapter = new GenericAdapter($registry);
```

See [Custom Registries](./Custom-Registries) for the full presets/filters/additions reference.

### When in-memory counters are a problem

If you have multiple PHP-FPM workers, **in-memory counters don't share state** — one worker might allow a request while another blocks the same IP. For multi-worker setups, you need either:

1. The shipped `FileCache` (in `src/Cache/FileCache.php`) — single-server, persistent
2. A custom `CacheInterface` backed by APCu, Redis, or Memcached
3. The WackoWiki adapter pattern (file-based, persistent)

Or implement a tiny custom `CacheInterface`:

```php
<?php
use BadBehaviour\Core\Interfaces\CacheInterface;

class RedisCache implements CacheInterface
{
    public function __construct(private \Redis $redis) {}

    public function get(string $key): mixed
    {
        $val = $this->redis->get($key);
        return $val === false ? null : unserialize($val);
    }

    public function set(string $key, mixed $value, int $ttl): bool
    {
        return $this->redis->setex($key, $ttl, serialize($value));
    }

    public function delete(string $key): bool
    {
        return $this->redis->del($key) > 0;
    }

    public function increment_counter(string $key, int $window): int
    {
        $now = time();
        $window_start = $now - $window;
        $full_key = "counter:$key";

        $this->redis->watch($full_key);
        $data = unserialize($this->redis->get($full_key) ?: serialize(['count' => 0, 'window' => $window_start]));
        if ($data['window'] < $window_start) {
            $data = ['count' => 0, 'window' => $window_start];
        }
        $data['count']++;
        $this->redis->multi()
            ->setex($full_key, $window, serialize($data))
            ->exec();
        return $data['count'];
    }

    public function get_counter(string $key): int
    {
        $data = unserialize($this->redis->get("counter:$key") ?: 'a:0:{}');
        return $data['count'] ?? 0;
    }

    public function get_behavior_profile(string $session_id): ?array
    {
        return $this->get("behavior:$session_id");
    }

    public function save_behavior_profile(string $session_id, array $profile, int $ttl): bool
    {
        return $this->set("behavior:$session_id", $profile, $ttl);
    }

    public function add_to_set(string $key, string $value, int $ttl): bool
    {
        $full_key = "set:$key";
        $this->redis->sAdd($full_key, $value);
        $this->redis->expire($full_key, $ttl);
        return true;
    }

    public function get_set(string $key): array
    {
        return $this->redis->sMembers("set:$key") ?: [];
    }
}
```

Then inject it:

```php
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;

$redis  = new \Redis();
$redis->connect('127.0.0.1', 6379);
$cache  = new RedisCache($redis);

$adapter = new GenericAdapter();
$config  = Configuration::from_array([], $adapter);

// Configuration::from_array accepts an optional CacheInterface as third arg
$config = $config->with_cache($cache);
```

> Note: `Configuration` is a `readonly` object — use a `with_cache()` style method (or set the third constructor argument in your own factory).

---

## Out-of-the-Box Patterns for Common Platforms

These platforms don't need a custom adapter — drop Bad Behaviour into your bootstrap and you're done.

### Standalone PHP scripts

For utility scripts that handle HTTP requests directly (not through a framework):

```php
<?php
// public/router.php or wherever your entry point is
require 'vendor/autoload.php';

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;

$adapter = new GenericAdapter();
$config  = Configuration::from_array([
    'logging' => false,           // No DB; minimal overhead
    'strict'  => false,
], $adapter);
$bb = new BadBehaviour($config);

$result = $bb->run();
if ($result->is_actionable()) {
    $bb->handle_result($result);
}

// Your script logic...
```

For scripts that handle many requests per process (e.g., queue workers, long-running daemons), be aware that `Result::allow()` short-circuits when `php_sapi_name() === 'cli'`, so Bad Behaviour is effectively a no-op in CLI. That's intentional — see [Troubleshooting → CLI scripts blocked](./Troubleshooting#q-bad-behaviour-is-blocking-my-cli-scripts-or-cron-jobs).

### PHP-built static sites

If you generate static HTML files via PHP (Hugo-like, but PHP), run Bad Behaviour on the **generation step** to skip bad URLs from being rendered:

```php
<?php
// generate.php
require 'vendor/autoload.php';

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;

$adapter = new GenericAdapter();
$config  = Configuration::from_array([], $adapter);
$bb      = new BadBehaviour($config);

// For each URL you want to generate:
foreach ($urls_to_generate as $url) {
    $package = BadBehaviour\Util\RequestPackage::create_for_test(
        user_agent: 'SiteGenerator/1.0',    // internal UA
        ip:         '127.0.0.1',             // loopback
        method:     'GET',
        uri:        $url,
    );

    $result = $bb->run_test_package($package);
    if ($result->is_actionable()) {
        echo "Skipping $url: blocked\n";
        continue;
    }

    render_to_file($url, "build/$url.html");
}
```

### APIs and microservices

For pure JSON APIs (REST, GraphQL, gRPC-web):

```php
<?php
// public/index.php (your API entry point)
require 'vendor/autoload.php';

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;

$adapter = new GenericAdapter();
$config  = Configuration::from_array([
    // For APIs, you usually want stricter settings
    'strict'             => true,
    'inspect_json_body'  => true,        // OPT-IN: only for known-bad APIs
    'ai_crawlers' => [
        'allowed' => [],                  // No AI crawlers for an API
        'strict'  => true,
    ],
    'rate_limits' => [
        'enabled' => true,
        'global'  => ['requests' => 500,  'window' => 3600],
        'per_minute' => ['requests' => 30, 'window' => 60],
    ],
], $adapter);

$bb = new BadBehaviour($config);
$result = $bb->run();

if ($result->is_actionable()) {
    // For APIs, return JSON instead of HTML
    if ($result->requires_challenge()) {
        http_response_code(403);
        header('Content-Type: application/json');
        echo json_encode([
            'error' => 'challenge_required',
            'code'  => $result->code->value,
            'support_key' => $result->support_key,
        ]);
        exit;
    }

    http_response_code($result->http_status());
    header('Content-Type: application/json');
    echo json_encode([
        'error'       => 'blocked',
        'code'        => $result->code->value,
        'message'     => $result->message,
        'support_key' => $result->support_key,
    ]);
    exit;
}
```

> ⚠️ `inspect_json_body` is risky on APIs that accept user-supplied code (GitHub-like). See [Configuration → Detection Features](./Configuration#enable_inspect_json_body).

For GraphQL specifically, the entire request is a single POST with the query in the body — Bad Behaviour's tier-2 contextual patterns will check it, but be aware that legitimate GraphQL queries can include strings that look suspicious (e.g., `mutation { createUser(email: "x'; DROP TABLE users;--") }`). Test carefully.

---

## Platform-Specific Porting Recipes

These platforms have well-documented patterns. Pick your platform, follow the recipe.

### WordPress

> **Status**: 3.0 ships without a `WordPressAdapter` because WordPress's plugin ecosystem strongly prefers a single-file plugin with a header comment. The recommended integration is via the GenericAdapter in a small mu-plugin.

Create `wp-content/mu-plugins/badbehaviour.php`:

```php
<?php
/*
 * Plugin Name: Bad Behaviour 3.0 Integration
 * Description: Bootstrap Bad Behaviour for WordPress
 * Version: 3.0
 */

// Prevent direct access
if (!defined('ABSPATH')) exit;

add_action('init', function () {
    // Skip admin, AJAX, WP-Cron, REST API for authenticated users
    if (is_admin() || (defined('DOING_AJAX') && DOING_AJAX) || wp_doing_cron()) {
        return;
    }
    if (defined('REST_REQUEST') && is_user_logged_in()) {
        return;
    }

    // Load Bad Behaviour
    require_once WP_CONTENT_DIR . '/../vendor/autoload.php';

    $adapter = new BadBehaviour\Adapter\GenericAdapter();
    $config  = BadBehaviour\Configuration::from_array([
        'logging'   => true,
        'strict'    => false,
        'reverse_proxy' => [
            'enabled'   => !empty($_SERVER['HTTP_CF_CONNECTING_IP']),  // auto-detect Cloudflare
            'header'    => 'CF-Connecting-IP',
            'addresses' => [
                '173.245.48.0/20', '103.21.244.0/22', '103.22.200.0/22', '103.31.4.0/22',
                '141.101.64.0/18', '108.162.192.0/18', '190.93.240.0/20', '188.114.96.0/20',
                '197.234.240.0/22', '198.41.128.0/17', '162.158.0.0/15', '104.16.0.0/13',
                '104.24.0.0/14', '172.64.0.0/13', '131.0.72.0/22',
            ],
        ],
        // WordPress-specific asset paths to skip
        'performance' => [
            'skip_extensions' => ['css','js','png','jpg','jpeg','gif','ico','svg','woff','woff2','ttf','eot','webp','avif','map','txt','woff'],
            'skip_paths' => ['/wp-content/', '/wp-includes/', '/wp-admin/', '/themes/', '/plugins/'],
        ],
    ], $adapter);

    $bb = new BadBehaviour\Core\BadBehaviour($config);
    $result = $bb->run();

    if ($result->is_actionable()) {
        $bb->handle_result($result);
    }
}, 1);  // priority 1 = early in the lifecycle
```

**Why not write a WordPressAdapter?** WordPress's plugin conventions strongly prefer single-file plugins with header metadata, not PSR-4 classes auto-loaded by Composer. The mu-plugin above is the path of least resistance.

**If you want a real `WordPressAdapter`**: see [Writing a Custom Adapter](./Writing-a-Custom-Adapter#step-1-implement-the-interfaces). Use `wpdb` for database access (`$wpdb->insert('bad_behaviour', $row)`) and `wp_load_alloptions()`-style caching for the whitelist.

### Drupal

```php
<?php
// In a custom module: badbehaviour/badbehaviour.module

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;

/**
 * Implements hook_kernel_request().
 */
function badbehaviour_kernel_request($request) {
    // Skip for authenticated users
    if (\Drupal::currentUser()->isAuthenticated()) {
        return;
    }

    $adapter = new GenericAdapter();
    $config  = Configuration::from_array(\Drupal::config('badbehaviour.settings')->get(), $adapter);
    $bb      = new BadBehaviour($config);

    $result = $bb->run();
    if ($result->is_actionable()) {
        $bb->handle_result($result);
    }
}
```

For better Drupal integration, use `Database::getConnection()` in a custom adapter:

```php
<?php
namespace Drupal\badbehaviour\Adapter;

use BadBehaviour\Core\Interfaces\AdapterInterface;
use BadBehaviour\Core\Interfaces\CacheInterface;
use Drupal\Core\Database\Database;

class DrupalAdapter implements AdapterInterface, CacheInterface
{
    private \Drupal\Core\Database\Connection $db;

    public function __construct() {
        $this->db = Database::getConnection('default', 'default');
    }

    public function get_settings(): array {
        return \Drupal::config('badbehaviour.settings')->get();
    }

    public function get_whitelist(): array { /* ... */ }
    public function get_email(): string { return \Drupal::config('system.site')->get('mail'); }
    public function get_relative_path(): string { return base_path(); }

    public function get_table_schema(string $table_name): string {
        // Return Drupal-style schema
        $schema = [
            'description' => 'Bad Behaviour blocked request log',
            'fields' => [
                'log_id' => ['type' => 'serial', 'unsigned' => TRUE, 'not null' => TRUE],
                'ip' => ['type' => 'varchar', 'length' => 45, 'not null' => TRUE, 'default' => ''],
                'date' => ['type' => 'datetime', 'not null' => TRUE],
                // ... full schema
            ],
            'primary key' => ['log_id'],
            'indexes' => [
                'ip' => ['ip'],
                'status' => ['status_code'],
                'date' => ['date'],
            ],
        ];
        return $schema;  // hook_schema() format
    }

    public function log_request(\BadBehaviour\Util\RequestPackage $package, \BadBehaviour\Core\Result $result): void {
        $this->db->insert('bad_behaviour')->fields([
            'ip' => $package->ip,
            'date' => gmdate('Y-m-d H:i:s'),
            'method' => $package->request_method,
            // ...
        ])->execute();
    }

    // CacheInterface — implement using Drupal's cache_bins
    public function get(string $key): mixed { /* ... */ }
    public function set(string $key, mixed $value, int $ttl): bool { /* ... */ }
    // ... etc
}
```

### Joomla

```php
<?php
// plugins/system/badbehaviour/badbehaviour.php

use Joomla\CMS\Plugin\CMSPlugin;
use Joomla\CMS\Event\GenericEvent;
use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;

class PlgSystemBadBehaviour extends CMSPlugin
{
    public function onAfterInitialise(): void
    {
        // Skip admin
        if ($this->app->isClient('administrator')) return;

        $adapter = new GenericAdapter();
        $config  = Configuration::from_array([
            'logging' => true,
            'reverse_proxy' => [
                'enabled' => !empty($_SERVER['HTTP_CF_CONNECTING_IP']),
                'header'  => 'CF-Connecting-IP',
                'addresses' => [/* CF ranges */],
            ],
        ], $adapter);

        $bb = new BadBehaviour($config);
        $result = $bb->run();

        if ($result->is_actionable()) {
            $bb->handle_result($result);
        }
    }
}
```

For Joomla with database logging, use `JFactory::getDbo()` in a custom adapter:

```php
$db = JFactory::getDbo();
$adapter = new JoomlaAdapter($db);
// ...
```

### TYPO3

```php
<?php
// In your site's typo3conf/system/additional.php or a custom extension

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;

(function () {
    $adapter = new GenericAdapter();
    $config  = Configuration::from_array([
        'logging' => true,
    ], $adapter);
    $bb = new BadBehaviour($config);

    $result = $bb->run();
    if ($result->is_actionable()) {
        $bb->handle_result($result);
    }
})();
```

For TYPO3-specific DB integration, use `ConnectionPool` from `Doctrine\DBAL`:

```php
$connection = \TYPO3\CMS\Core\Utility\GeneralUtility::makeInstance(
    \TYPO3\CMS\Core\Database\ConnectionPool::class
)->getConnectionByName('Default');
```

### Laravel

Laravel has a clean service-provider pattern. See [Installation → Laravel](./Installation#laravel-service-provider-pattern) for the full setup.

For Laravel-specific integration points:

```php
<?php
// app/Http/Middleware/BadBehaviourMiddleware.php

namespace App\Http\Middleware;

use Closure;
use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Core\Result;

class BadBehaviourMiddleware
{
    public function __construct(private BadBehaviour $bb) {}

    public function handle($request, Closure $next)
    {
        $result = $this->bb->run();
        if ($result->is_actionable()) {
            // Use Laravel's exception handler for cleaner integration
            throw new \App\Exceptions\BadBehaviourBlockedException($result);
        }
        return $next($request);
    }
}
```

```php
<?php
// app/Exceptions/BadBehaviourBlockedException.php

namespace App\Exceptions;

use BadBehaviour\Core\Result;

class BadBehaviourBlockedException extends \Exception
{
    public function __construct(public Result $result)
    {
        parent::__construct($result->message, $result->http_status());
    }
}
```

```php
<?php
// app/Exceptions/Handler.php (in register method)

public function register(): void
{
    $this->renderable(function (BadBehaviourBlockedException $e, $request) {
        if ($request->expectsJson()) {
            return response()->json([
                'error'       => 'blocked',
                'code'        => $e->result->code->value,
                'support_key' => $e->result->support_key,
            ], $e->result->http_status());
        }

        return response()->view('errors.blocked', [
            'result' => $e->result,
            'email'  => config('badbehaviour.admin_email'),
        ], $e->result->http_status());
    });
}
```

### Symfony

```php
<?php
// src/EventSubscriber/BadBehaviourSubscriber.php

namespace App\EventSubscriber;

use BadBehaviour\Core\BadBehaviour;
use Symfony\Component\EventDispatcher\EventSubscriberInterface;
use Symfony\Component\HttpKernel\Event\RequestEvent;
use Symfony\Component\HttpKernel\KernelEvents;

class BadBehaviourSubscriber implements EventSubscriberInterface
{
    public function __construct(private BadBehaviour $bb) {}

    public static function getSubscribedEvents(): array
    {
        return [
            // Priority 8 (high) runs before most app listeners
            KernelEvents::REQUEST => ['onKernelRequest', 8],
        ];
    }

    public function onKernelRequest(RequestEvent $event): void
    {
        if (!$event->isMainRequest()) return;

        $result = $this->bb->run();
        if ($result->is_actionable()) {
            // Symfony's exception handling is cleaner
            throw new \App\Exception\BadBehaviourBlocked($result);
        }
    }
}
```

Register as a service in `config/services.yaml`:

```yaml
services:
    BadBehaviour\Core\BadBehaviour:
        factory: ['App\Factory\BadBehaviourFactory', 'create']

    App\EventSubscriber\BadBehaviourSubscriber:
        arguments:
            $bb: '@BadBehaviour\Core\BadBehaviour'
        tags:
            - { name: kernel.event_subscriber }
```

For the bundle pattern (more reusable):

```php
<?php
namespace BadBehaviour\Bundle;

use Symfony\Component\HttpKernel\Bundle\Bundle;

class BadBehaviourBundle extends Bundle {}
```

Then build your service definitions in `Resources/config/services.xml`.

### Slim Framework

```php
<?php
// public/index.php

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;
use Slim\Factory\AppFactory;

require __DIR__ . '/../vendor/autoload.php';

$app = AppFactory::create();

// Add Bad Behaviour as the FIRST middleware
$adapter = new GenericAdapter();
$config  = Configuration::from_array([
    'logging' => true,
    // Slim-specific: Slim often sits behind nginx, behind a CDN, etc.
    'reverse_proxy' => [
        'enabled' => true,
        'header'  => 'X-Forwarded-For',
        'addresses' => [/* your proxy IPs */],
    ],
], $adapter);
$bb = new BadBehaviour($config);

$app->add(function ($request, $handler) use ($bb) {
    // Build a RequestPackage from Slim's request
    $package = \BadBehaviour\Util\RequestPackage::from_server_globals(
        ['reverse_proxy' => true, 'reverse_proxy_header' => 'X-Forwarded-For', 'reverse_proxy_addresses' => []],
        $request->getServerParams()
    );

    $result = $bb->run_test_package($package);
    if ($result->is_actionable()) {
        $response = new \Slim\Psr7\Response();
        return $response->withStatus($result->http_status())
            ->withHeader('Content-Type', 'application/json')
            ->withBody(\Slim\Psr7\Stream::create(json_encode([
                'error'       => 'blocked',
                'code'        => $result->code->value,
                'support_key' => $result->support_key,
            ])));
    }
    return $handler->handle($request);
});

$app->get('/', function ($request, $response) {
    $response->getBody()->write('Hello');
    return $response;
});

$app->run();
```

### Custom PHP framework

If you've built your own framework, the integration pattern is:

1. **Bootstrap**: After your autoloader is set up, before your router dispatches, instantiate `BadBehaviour`.
2. **Run**: Call `$bb->run()`. It reads `$_SERVER` directly.
3. **Handle**: On `$result->is_allowed() === false`, call `$bb->handle_result($result)`. This exits.
4. **Configure**: Use `BadBehaviour::withAdapter($your_adapter)` if you need custom DB integration.

The simplest possible integration is 4 lines:

```php
require 'vendor/autoload.php';
$bb = BadBehaviour\Core\BadBehaviour::withAdapter(new \BadBehaviour\Adapter\GenericAdapter());
$result = $bb->run();
if ($result->is_actionable()) $bb->handle_result($result);
// Your framework continues here...
```

---

## When You Need a Custom Adapter

Write a custom `AdapterInterface` implementation when any of these apply:

### You want logs in your platform's existing tables

If you already have a `security_log` or `request_log` table in your schema, you can write to it instead of the `bad_behaviour` table. See [Writing a Custom Adapter](./Writing-a-Custom-Adapter) for the full template.

```php
public function log_request(RequestPackage $package, Result $result): void
{
    $this->db->insert('security_log', [
        'timestamp'  => gmdate('Y-m-d H:i:s'),
        'ip'         => $package->ip,
        'request'    => $package->request_uri,
        'user_agent' => $package->user_agent,
        'action'     => 'bb_blocked:' . $result->code->value,
        'details'    => json_encode($result->metadata),
    ]);
}
```

### You need rate-limit counters in a shared cache

If your platform already has a Redis or Memcached cluster and you want Bad Behaviour's rate-limit counters to share state with your other components (e.g., a "request budget" UI), implement `CacheInterface`:

```php
class MyPlatformCache implements CacheInterface
{
    public function __construct(private \Redis $redis) {}
    // Implement all 9 CacheInterface methods
}
```

Then construct the configuration:

```php
$adapter = new MyPlatformAdapter($db);
$cache   = new MyPlatformCache($redis);
$config  = Configuration::from_array([], $adapter);

// Cache is injected via a setter on Configuration
$config = $config->with_cache($cache);
$bb = new BadBehaviour($config);
```

### You need to read user roles / auth state for whitelist decisions

If your platform has user roles and you want authenticated admins/employees to bypass Bad Behaviour regardless of UA/IP:

```php
public function is_whitelisted(RequestPackage $package): bool
{
    // Platform-specific: check user role from session
    if ($this->user_session->is_authenticated()) {
        return true;
    }
    return parent::is_whitelisted($package);
}
```

> ⚠️ This bypasses the entire detection pipeline. Only do this for trusted user roles.

### You need to integrate with your platform's challenge / session / email systems

If you want challenges stored in your platform's session table (not Bad Behaviour's file cache), emails sent via your platform's mailer, etc., implement the relevant `AdapterInterface` methods:

```php
public function verify_challenge(string $response, string $remote_ip): bool
{
    // Use your platform's session for challenge state
    return $this->session->get('bb_challenge_verified') === true;
}

public function get_email(): string
{
    return $this->config->get('security.contact_email', 'admin@example.com');
}
```

### You need GeoIP from a proprietary source

If your platform has its own IP geolocation service:

```php
public function get_geoip(string $ip): ?array
{
    $result = $this->geoip_client->lookup($ip);
    return $result ? [
        'country' => $result['country_code'],
        'asn'     => $result['asn'],
    ] : null;
}
```

### Your platform has its own bot set

**Your platform has its own bot set** (e.g., private search engines, internal monitoring) that you want to be recognised by `BotDetector` and tagged with `bot_category` in logs — implement a custom `RegistryInterface` (or compose `DefaultRegistry` with `InMemoryRegistry` / `CustomRegistry`) and inject it via `new BadBehaviour($config, $registry)` or `bb_registry.php`. See [Custom Registries](./Custom-Registries).

---

## Legacy Port Migration (2.x → 3.0)

If you maintained a 2.x port (e.g., a custom `bad-behaviour-platformname.php` with global function overrides), here's how to migrate.

### What 2.x global functions used to do

In 2.x, you defined globals like:

```php
function bb2_db_query($query) { /* ... */ }
function bb2_db_escape($string) { /* ... */ }
function bb2_insert($values, $table) { /* ... */ }
function bb2_read_settings() { /* ... */ }
```

Bad Behaviour 2.x called these globals during request processing.

### What 3.0 does instead

3.0 instantiates an `AdapterInterface` once at startup and calls methods on it. There are no globals.

The legacy 2.x entry points (`bad-behaviour-generic.php`, etc.) still exist as **forwarding shims** — they define the old globals internally and route them to a `GenericAdapter`. But this is deprecated and will be removed in 3.1.

### Migration steps

**Step 1: Inventory your old globals**

List every `bb2_*` function you defined. The typical set:

| 2.x function | 3.0 equivalent |
|---|---|
| `bb2_db_query($sql)` | `$adapter->query($sql)` |
| `bb2_db_escape($s)` | `$adapter->db->escape($s)` (your DB escape method) |
| `bb2_insert($values, $table)` | `$adapter->log_request($package, $result)` |
| `bb2_read_settings()` | `$adapter->get_settings()` |
| `bb2_options($option, $value)` | `$config->get_$option() / set_$option()` |

**Step 2: Write a custom adapter**

See [Writing a Custom Adapter](./Writing-a-Custom-Adapter) for the template. Your adapter's methods will contain the same logic as your old globals — just wrapped in class methods instead.

**Step 3: Convert your settings**

If you had a `settings.ini` (or `bb_settings.conf`), convert it to `bb_config.php`:

```ini
; 2.x settings.ini
httpbl_key = "abc123"
strict = 1
rate_limits_global_requests = 1000
```

becomes:

```php
<?php
// 3.0 bb_config.php
return [
    'httpbl' => ['key' => 'abc123'],
    'strict' => true,
    'rate_limits' => [
        'global' => ['requests' => 1000, 'window' => 3600],
    ],
];
```

See [Migration → Settings conversion table](./Migration#breaking-changes) for the full mapping.

**Step 4: Update the include**

Replace:

```php
// 2.x
require_once 'bad-behaviour-platformname.php';
```

with:

```php
// 3.0
require 'vendor/autoload.php';
use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\YourPlatformAdapter;

$adapter = new YourPlatformAdapter($your_db);
$bb      = BadBehaviour::withAdapter($adapter);
$result  = $bb->run();
if ($result->is_actionable()) {
    $bb->handle_result($result);
}
```

**Step 5: Test**

Run your existing test suite. Most behavioral and blacklist heuristics work identically. The differences are:

- **Hex error codes → semantic enum strings** — check [Understanding Error Codes](./Understanding-Error-Codes) for the mapping table. Anywhere you compared against `'17f4e8c8'` now compares against `ResultCode::BLOCKED_MALICIOUS_UA->value` (which is `'blocked.malicious_ua'`).
- **`bb2_display_stats()` is gone** — verbose logging is now `verbose: true` in config and produces structured records, not page-embedded stats.
- **Email field** — if you used `bb2_email()`, that's now `$adapter->get_email()`.
- **Whitelist schema** — the INI whitelist is unchanged (still `config/bb_whitelist.conf`), but the format is now strictly typed (no string interpolation, no environment variables inside values).

**Step 6: Migrate your support key validation**

If your 2.x integration validated support keys from your DB:

```php
// 2.x
$key = bb2_get_support_key($ip, $ua);

// 3.0
$result->support_key  // already generated, attached to the Result object
```

The format is identical — `support_key` is still `IP-HEX-UA-HASH` in 8-4-4-4-12 format — but it's now a field on the `Result` object rather than a global function call.

**Step 7: Update logging consumers**

If you had queries like:

```sql
SELECT request_uri, status_code, date FROM bad_behaviour WHERE date > NOW() - INTERVAL 1 DAY;
```

The 3.0 schema adds new columns but is backward-compatible. Your old queries still work. New columns you can use:

| Column | Type | Purpose |
|---|---|---|
| `bot_category` | VARCHAR(32) | Search engine / AI / SEO / etc. |
| `bot_verified` | BOOLEAN | Did IP/DNS verification succeed? |
| `ja3` | CHAR(32) | TLS fingerprint (if forwarded) |
| `h2_hash` | CHAR(16) | HTTP/2 fingerprint |
| `header_order_hash` | CHAR(16) | Header ordering fingerprint |
| `asn` | VARCHAR(32) | ASN (if GeoIP enabled) |
| `country` | CHAR(2) | Country code (if GeoIP enabled) |
| `request_time_ms` | INT UNSIGNED | Server-side request processing time |

See [Migration](./Migration) for the exact SQL to add these columns to an existing 2.x table.

---

## Testing Your Port

After integrating Bad Behaviour, run these tests to confirm your port works correctly.

### 1. Configuration loads

```bash
php -r "
require 'vendor/autoload.php';
\$adapter = new \\BadBehaviour\\Adapter\\YourPlatformAdapter(\$db);
\$config  = \\BadBehaviour\\Configuration::from_file('config/bb_config.php', \$adapter);
echo 'OK: ' . count(\$config->to_array()) . ' settings loaded' . PHP_EOL;
"
```

Expected output: a number greater than 25 (the count of top-level settings).

### 2. Bot registry is reachable

```bash
php -r "
require 'vendor/autoload.php';
\$count = count(\\BadBehaviour\\Bot\\Registry::all());
echo \"Registry has {\$count} bots\" . PHP_EOL;
"
```

Expected: `Registry has 80+ bots` (varies by version).

### 3. Cloud LB safety net works

This is the most important test — **never deploy a port that fails this**:

```bash
php -r "
require 'vendor/autoload.php';
\$adapter = new \\BadBehaviour\\Adapter\\YourPlatformAdapter(\$db);
\$config  = \\BadBehaviour\\Configuration::from_array([], \$adapter);
\$bb      = new \\BadBehaviour\\Core\\BadBehaviour(\$config);

// Test all 5 cloud providers
\$tests = [
    ['Cloudflare-Healthcheck',     '173.245.48.1',   'Cloudflare'],
    ['ELB-HealthChecker/1.0',      '54.239.128.1',   'AWS ELB'],
    ['GoogleHC',                   '35.191.1.1',     'GCP LB'],
    ['Azure-LB-Health-Probe',      '168.63.129.16',  'Azure LB'],
    ['Fastly',                     '151.101.1.1',    'Fastly'],
];

foreach (\$tests as [\$ua, \$ip, \$provider]) {
    \$pkg = \\BadBehaviour\\Util\\RequestPackage::create_for_test(\$ua, \$ip, 'GET', '/health');
    \$result = \$bb->run_test_package(\$pkg);
    \$status = \$result->is_allowed() ? 'PASS' : 'FAIL';
    echo sprintf(\"  [%-4s] %-15s (%s)\n\", \$status, \$provider, \$ua);
}
"
```

Expected output:

```
  [PASS] Cloudflare     (Cloudflare-Healthcheck)
  [PASS] AWS ELB        (ELB-HealthChecker/1.0)
  [PASS] GCP LB         (GoogleHC)
  [PASS] Azure LB       (Azure-LB-Health-Probe)
  [PASS] Fastly         (Fastly)
```

If **any** of these return `FAIL`, your port has a critical bug. **Do not deploy.** See [Troubleshooting → Cloudflare probes blocked](./Troubleshooting#q-bad-behaviour-is-blocking-my-cloudflare--aws--gcp--fastly-health-probes--my-cdn-marked-my-origin-as-unhealthy).

### 4. Database schema matches the adapter

```bash
# After at least one request, check the DB
mysql -u user -p dbname -e "DESCRIBE bad_behaviour;"

# Expected columns (3.0 schema):
# log_id, ip, host, date, request_method, request_uri, request_uri_hash,
# server_protocol, http_headers, user_agent, user_agent_hash, request_entity,
# status_code, status_message, support_key, bot_category, bot_verified,
# ja3, h2_hash, header_order_hash, asn, country, request_time_ms
```

If `bot_category`, `bot_verified`, `ja3`, `h2_hash`, `header_order_hash`, `asn`, `country`, or `request_time_ms` are missing, your adapter's `get_table_schema()` is returning a stale 2.x schema. Update it or remove `BB2_NO_CREATE` to let auto-create run.

### 5. Logging actually writes

```bash
# Send a request that will be blocked
curl -A "sqlmap/1.5.2" https://yoursite.test/

# Check the DB
mysql -u user -p dbname -e "
    SELECT ip, user_agent, status_code, status_message, support_key, date
    FROM bad_behaviour
    WHERE user_agent LIKE '%sqlmap%'
    ORDER BY date DESC
    LIMIT 5;
"
```

Expected: 1+ rows. The `status_code` should be `blocked.malicious_ua`, the `status_message` should mention `Malicious UA prefix: sqlmap`, and `support_key` should be a non-empty string.

If no rows appear:

1. Check `logging => true` in config.
2. Check that `$adapter->log_request()` is actually called — add `error_log()` inside it temporarily.
3. Check DB permissions — the user must have `INSERT` on the `bad_behaviour` table.
4. Check `BB2_NO_CREATE` — if defined, the schema must exist already.

### 6. Whitelist works

```bash
# Add your IP to the whitelist
echo '[ip]' >> config/bb_whitelist.conf
echo 'office = "203.0.113.42"' >> config/bb_whitelist.conf

# Send a malicious request from that IP
curl -A "sqlmap/1.5.2" --resolve yoursite.test:443:203.0.113.42 https://yoursite.test/

# Expected: 200 (whitelisted, not blocked)
```

If still blocked, your whitelist isn't being read. Check:

1. File path — `parse_ini_file()` requires absolute or CWD-relative paths.
2. Section names are `[ip]`, `[useragent]`, `[url]`, `[asn]`, `[country]` (lowercase).
3. Values are quoted strings: `office = "203.0.113.42"`, not `office = 203.0.113.42`.

### 7. Reverse proxy works (if applicable)

```bash
# Behind Cloudflare
curl -A "Mozilla/5.0 Chrome/120" \
  -H "CF-Connecting-IP: 8.8.8.8" \
  -H "X-Forwarded-For: 8.8.8.8" \
  -H "X-Forwarded-Proto: https" \
  https://yoursite.test/

# In the DB log, the IP should be 8.8.8.8, not Cloudflare's edge IP
mysql -u user -p dbname -e "
    SELECT ip, user_agent FROM bad_behaviour
    WHERE user_agent LIKE '%Chrome/120%'
    ORDER BY date DESC LIMIT 1;
"
```

Expected: `ip = 8.8.8.8`. If the IP is Cloudflare's edge IP, your `reverse_proxy` config is wrong — see [Troubleshooting → Reverse proxy not working](./Troubleshooting#q-reverse-proxy-not-working--real-ips-not-detected).

### 8. End-to-end smoke test

Final integration test — exercise the full request flow:

```bash
# Normal user
curl -s -o /dev/null -w "Normal: %{http_code}\n" \
  -A "Mozilla/5.0 Chrome/120" https://yoursite.test/

# AJAX user
curl -s -o /dev/null -w "AJAX: %{http_code}\n" \
  -A "Mozilla/5.0 Chrome/120" \
  -H "X-Requested-With: XMLHttpRequest" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -X POST https://yoursite.test/api/preview \
  -d '{"body":"test"}'

# File uploader
curl -s -o /dev/null -w "Upload: %{http_code}\n" \
  -A "Mozilla/5.0 Chrome/120" \
  -F "file=@README.md" \
  https://yoursite.test/upload

# Feed reader
curl -s -o /dev/null -w "Feedly: %{http_code}\n" \
  -A "Feedly/1.0 (+https://www.feedly.com/fetcher.html)" \
  https://yoursite.test/

# Search engine
curl -s -o /dev/null -w "Googlebot: %{http_code}\n" \
  -A "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)" \
  --resolve yoursite.test:443:66.249.66.1 \
  https://yoursite.test/

# Malicious
curl -s -o /dev/null -w "sqlmap: %{http_code}\n" \
  -A "sqlmap/1.5.2" \
  https://yoursite.test/

curl -s -o /dev/null -w "Empty UA: %{http_code}\n" \
  -H "User-Agent:" \
  https://yoursite.test/
```

Expected:

| Test | Expected | If different... |
|---|---|---|
| Normal | 200 | Check `enable_behavioral_analysis` |
| AJAX | 200 | `X-Requested-With` header is missing in your request |
| Upload | 200 | Multipart boundary is malformed |
| Feedly | 200 | Check `bot_categories.allowed[]` |
| Googlebot | 200 or 403 (`blocked.bot`) | DNS verification needs production traffic |
| sqlmap | 403 | If 200, `strict` or blacklist patterns not active |
| Empty UA | 403 | If 200, the empty-UA check is bypassed somehow |

If any of these return the wrong status, see [Troubleshooting](./Troubleshooting) for the specific symptom.

---

## Performance Sanity Check

Run the shipped benchmark to ensure your port doesn't introduce unexpected latency:

```bash
php vendor/badbehaviour/badbehaviour/tests/benchmark.php
```

Compare against expected budgets:

| Request type | Target | Your result |
|---|---|---|
| Static CSS / JS / images | < 0.1 ms | _____ |
| Legitimate browser (HTML page) | < 5 ms | _____ |
| AJAX POST (JSON) | < 5 ms | _____ |
| Known search engine (verified IP) | < 3 ms | _____ |
| Unverified bot (UA matched, IP not) | < 10 ms | _____ |
| Empty UA (immediate block) | < 0.1 ms | _____ |

If your numbers are significantly higher:

- Verify OPcache + JIT enabled (`php -i | grep -E 'opcache\.jit'`)
- Check that your adapter's `log_request()` is fast — DB INSERTs dominate logging overhead
- Confirm your `CacheInterface` impl is fast (Redis/Memcached > file cache > in-memory across workers)
- See [Troubleshooting → Performance is slow!](./Troubleshooting#q-performance-is-slow) for full diagnostics

---

## Production Checklist

Before going live with your port:

- [ ] Cloud LB safety net verified (test all 5 providers)
- [ ] Database schema includes 3.0 columns (`bot_category`, `ja3`, etc.)
- [ ] Logging actually writes to DB (verify with a real blocked request)
- [ ] Whitelist loaded correctly (test from a whitelisted IP)
- [ ] Reverse proxy configured (if behind CDN — test with `CF-Connecting-IP` header)
- [ ] CACHE_DIR defined and writable by web server user
- [ ] AJAX / JSON / uploads all return 200 in test
- [ ] Cloud-infrastructure category is in `bot_categories.allowed[]` (default)
- [ ] `verbose` is `false` in production
- [ ] `show_detailed_block_page` is `true` (for support diagnostics) — or `false` for terse mode
- [ ] OPcache + JIT enabled in production php.ini
- [ ] Performance benchmark within target budgets
- [ ] Monitoring alerting on block rate spikes (sudden 10× increase = new attack)
- [ ] Cron set up if `enable_dynamic_ip_ranges = true` (see [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds))

---

## Common Pitfalls

### Pitfall 1: Whitelist file not found

The whitelist is loaded from `config/bb_whitelist.conf` by default. If your platform uses a different config dir, configure it in the adapter's `get_whitelist()`:

```php
public function get_whitelist(): array
{
    $file = $this->platform_config_dir . '/bb_whitelist.conf';
    return file_exists($file) ? parse_ini_file($file, true, INI_SCANNER_TYPED) : [];
}
```

### Pitfall 2: Reverse proxy addresses incomplete

If behind Cloudflare, **all 15+ IPv4 ranges and ~12 IPv6 ranges** must be in `reverse_proxy.addresses[]`. If even one is missing, some requests will be incorrectly attributed to Cloudflare's IP instead of the real client. Use the [official Cloudflare list](https://www.cloudflare.com/ips/) and check it quarterly.

### Pitfall 3: Multiple adapters in the same process

If your framework runs both the main app and a queue worker in the same PHP process, you might inadvertently run Bad Behaviour on internal HTTP calls (e.g., a webhook from your queue worker to your main app). These show up as 403 because they have `User-Agent: InternalWorker/1.0` which Bad Behaviour doesn't recognize.

Fix: identify internal callers and whitelist them:

```ini
; config/bb_whitelist.conf
[useragent]
internal_worker = "^InternalWorker/.*$"
```

### Pitfall 4: Forgetting the static-skip fast path

If you serve assets from a custom path, the `skip_paths` config must include it. Without the static-skip, every CSS/JS/image request goes through the full detector stack — measurable performance hit on asset-heavy sites.

```php
// Your CMS serves assets from /static/
'performance' => [
    'skip_paths' => ['/static/', '/assets/', '/media/', '/images/'],
],
```

### Pitfall 5: Not defining CACHE_DIR before autoload

For WackoWiki integrations, `CACHE_DIR` must be defined BEFORE `class/init.php` is loaded. If it's defined later, the WackoWikiAdapter falls back to `sys_get_temp_dir()` which is shared and potentially cleared on reboot. See [Installation → Define CACHE_DIR](./Installation#define-cache_dir-critical-for-production).

### Pitfall 6: Schema migration on a hot table

When migrating from 2.x to 3.0 and adding new columns, doing `ALTER TABLE bad_behaviour ADD COLUMN bot_category VARCHAR(32)` on a large table can lock writes for minutes. Two strategies:

1. **Add columns as nullable with default `NULL` first** — fast on MySQL/InnoDB.
2. **Use `pt-online-schema-change` (Percona)** for zero-downtime migrations on production-sized tables.

For full migration SQL, see [Migration](./Migration).

### Pitfall 7: Verbose logging in production

`verbose: true` logs every request, not just blocks. On a high-traffic site (10k+ requests/minute), this can saturate your DB with writes. Keep `verbose: false` in production and use targeted `custom_rules` with `action: 'log'` to audit specific bots instead.

```php
// Production config
'logging' => true,
'verbose' => false,

// Audit specific bots
'custom_rules' => [
    ['type' => 'ua_regex', 'value' => '/Googlebot|Bingbot/i', 'action' => 'log', 'id' => 'audit_search'],
    ['type' => 'ua_contains', 'value' => 'GPTBot', 'action' => 'log', 'id' => 'audit_gptbot'],
],
```

### Pitfall 8: Forgetting to migrate the whitelist

If your 2.x whitelist had wildcards or unsupported syntax:

```ini
; 2.x — wildcards NOT supported in 3.0
office = "203.0.113.*"
```

This becomes a literal CIDR match and won't match `203.0.113.42`. Convert:

```ini
; 3.0 — proper CIDR
office = "203.0.113.0/24"
```

### Pitfall 9: Email hardcoded as `admin@example.com`

If you use the `GenericAdapter`, the email on the block page is `admin@example.com` (the default). Override it in your custom adapter:

```php
public function get_email(): string
{
    return $this->config->get('contact_email', 'security@yoursite.com');
}
```

### Pitfall 10: Bot categories not configured

3.0 ships with `feed_reader`, `shopping_crawler`, `cloud_infrastructure`, `monitoring`, and `archive_crawler` in `bot_categories.allowed[]` by default. If you explicitly set `bot_categories.allowed[]` to override the default, **you must include these categories** or you'll start blocking RSS readers and CDN probes:

```php
// WRONG — accidentally blocks Cloudflare probes
'bot_categories' => [
    'allowed' => ['search_engine'],   // Missing cloud_infrastructure!
],

// RIGHT — explicit and complete
'bot_categories' => [
    'allowed' => [
        'search_engine',
        'monitoring',
        'archive_crawler',
        'feed_reader',
        'shopping_crawler',
        'cloud_infrastructure',   // CRITICAL — never block
        'ai_crawler',             // if you want verified AI allowed
    ],
],
```
> **Custom registries**: if you create a `config/bb_registry.php` and accidentally drop the `cloud_infrastructure` category (e.g., via aggressive `exclude_categories`), CDN/LB health probes will be blocked and your origin goes offline. Always set `include_categories: ['cloud_infrastructure']` as a safety net. The shipped `config/bb_registry.php` enforces this. See [Custom Registries](./Custom-Registries).
---

## See Also

- [Writing a Custom Adapter](./Writing-a-Custom-Adapter) — full template for `AdapterInterface` + `CacheInterface`
- [Configuration](./Configuration) — full reference and profiles
- [Installation](./Installation) — initial setup
- [Migration](./Migration) — 2.x → 3.0 upgrade guide
- [FAQ](./FAQ) — common questions
- [Troubleshooting](./Troubleshooting) — common issues
- [Bot Registry](./Bot-Registry) — what bots are detected by default
- [Understanding Error Codes](./Understanding-Error-Codes) — what `ResultCode` values mean
- [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds) — keep IP ranges fresh

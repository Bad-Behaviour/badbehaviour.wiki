# Installation

Choose the platform you are using for specific installation instructions.

> **Tip:** If you're new to Bad Behaviour 3.0, start with [Configuration](./Configuration) → **Default profile** — it matches 2.x behavior exactly out of the box. After 1–2 weeks of monitoring, graduate to **Medium** by enabling new detectors one at a time.

---

## Table of Contents

1. [Pre-flight Checklist](#pre-flight-checklist)
2. [Pick a Configuration Profile](#pick-a-configuration-profile)
3. [Install via Composer](#install-via-composer)
4. [Create the Configuration File](#create-the-configuration-file)
5. [Database Setup](#database-setup)
6. [Define CACHE_DIR (Critical for Production)](#define-cache_dir-critical-for-production)
7. [Legacy Drop-In Installation (2.x Compat)](#legacy-drop-in-installation-2x-compat)
8. [Verify the Installation](#verify-the-installation)
9. [Test Specific Scenarios](#test-specific-scenarios)
10. [Troubleshooting Common Issues](#troubleshooting-common-issues)

---

## Pre-flight Checklist

Before installing, confirm your environment meets the minimum requirements:

### Required

| Component | Minimum | Recommended |
|---|---|---|
| **PHP** | 8.2 | 8.3+ |
| **Composer** | 2.0 | latest |
| **JSON extension** | bundled with PHP 8.2 | — |
| **PDO + driver** | pdo_mysql or pdo_sqlite | pdo_mysql |
| **Writable cache dir** | sys_get_temp_dir() | dedicated dir |

### Recommended for Production

| Component | Why |
|---|---|
| **OPcache** | 30–50% latency reduction; Bad Behaviour's fast paths assume OPcache + JIT |
| **JIT** (`opcache.jit_buffer_size=64M`) | Hot path optimization |
| **cURL extension** | Required for `enable_dynamic_ip_ranges` (cloud provider feeds) |
| **OpenSSL** + CA bundle | Required for HTTPS feed fetches |

### Optional but useful

| Component | Purpose |
|---|---|
| **APCu** | Single-server fast counter cache |
| **Redis** / **Memcached** | Multi-server fast counter cache |
| **MaxMind GeoLite2** | Required only if `geoip.enabled = true` |
| **HTTP/3-aware proxy** (Cloudflare, nginx-quic) | Required only for HTTP/3 JA3 fingerprinting (experimental) |

### Quick verification

```bash
# PHP version
php -v | head -1
# PHP 8.3.x ... ✓

# Required extensions
php -m | grep -E '^(json|pdo|curl|openssl)$'
# curl
# json
# openssl
# PDO
# pdo_mysql  (or pdo_sqlite)

# OPcache
php -m | grep -i opcache
# Zend OPcache

# Writable cache dir
touch /tmp/bb_cache_test && rm /tmp/bb_cache_test && echo OK
# OK

# Composer
composer --version
# Composer version 2.x.x ...
```

If any of these fail, fix them before proceeding. See [Troubleshooting → Database errors](#q-database-errors--table-doesnt-exist) if the DB layer is misconfigured.

---

## Pick a Configuration Profile

Before you install, decide which profile matches your use case. See [Configuration → Configuration Profiles](./Configuration#configuration-profiles-recommended-starting-point) for full details.

```
START
  │
  ├─ Migrating from 2.x or shared hosting?
  │   └─→ DEFAULT profile ← most users start here
  │
  ├─ Production site with modern browser traffic?
  │   ├─ Have monitoring infrastructure?
  │   │   └─→ MEDIUM profile (roll out per week)
  │   └─ No monitoring capacity?
  │       └─→ DEFAULT + show_detailed_block_page = true
  │
  ├─ Internal API / B2B / paid content / high abuse target?
  │   └─→ STRICT profile (with full FP audit first)
  │
  └─ Behind Cloudflare / AWS ALB / GCP LB / Fastly / Azure?
      └─→ ANY profile — cloud LB probes are always allowed
```

**TL;DR**: Start with **Default**. It blocks nothing new, works like 2.x, and lets you upgrade without changing your integration.

---

## Install via Composer

For modern frameworks (Laravel, Symfony, modern MediaWiki, custom PHP apps, WackoWiki 7+), Bad Behaviour 3.0 is fully Composer-ready.

### 1. Add the package

```bash
composer require badbehaviour/badbehaviour
```

This installs the OOP core, all adapters, feed adapters, and challenge providers into `vendor/badbehaviour/badbehaviour/`.

### 2. Initialize using your adapter

Pick the example that matches your platform:

#### Generic Applications (Laravel, Symfony, Slim, custom PHP)

```php
<?php
// Wherever your request enters the application
// (e.g., public/index.php for Laravel, public/index.php for Symfony, etc.)

require __DIR__ . '/../vendor/autoload.php';

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;

$adapter = new GenericAdapter();
$config  = Configuration::from_array([
    // Start with Default profile — see Configuration for the full set
    'logging'      => true,
    'strict'       => false,
    'reverse_proxy' => ['enabled' => false],
], $adapter);

$bb = new BadBehaviour($config);
$result = $bb->run();

if ($result->is_actionable()) {
    $bb->handle_result($result);   // exits with 403 / challenge HTML
}

// Continue with your normal application code...
```

For middleware-style integration (returning true/false instead of handling the response):

```php
if (!\BadBehaviour\Bootstrap::check()) {
    // Blocked — Bootstrap already sent the 403
    return;
}
// Continue with normal application code...
```

#### MediaWiki (`LocalSettings.php`)

```php
// In LocalSettings.php, AFTER $wgDBprefix and $wgEmergencyContact are defined

require "$IP/vendor/autoload.php";

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\MediaWikiAdapter;
use BadBehaviour\Configuration;

$wgExtensionFunctions[] = function () {
    global $wgDB, $wgDBprefix, $wgEmergencyContact, $wgScript, $wgBadBehaviourSettings;

    $db      = $wgDB ?? wfGetDB(DB_REPLICA);
    $adapter = new MediaWikiAdapter($db, $wgDBprefix, $wgEmergencyContact, $wgScript);

    // Merge: $wgBadBehaviourSettings (LocalSettings.php) takes precedence
    $settings = array_merge(
        (array)($wgBadBehaviourSettings ?? []),
        [] // LocalSettings.php-level overrides go here
    );

    $config = Configuration::from_array($settings, $adapter);
    $bb     = new BadBehaviour($config);

    $result = $bb->run();
    if ($result->is_actionable()) {
        $bb->handle_result($result);
    }
};
```

#### WackoWiki

```php
<?php
// In your entry point (typically class/init.php or a similar bootstrap)

if (!defined('CACHE_DIR')) {
    define('CACHE_DIR', '/var/cache/wackowiki/badbehaviour');  // see CACHE_DIR section below
}

require __DIR__ . '/vendor/autoload.php';

use BadBehaviour\Adapter\WackoWikiAdapter;

$adapter = new WackoWikiAdapter($db);
$bb      = BadBehaviour::withAdapter($adapter);  // loads config/bb_config.php

$result = $bb->run();
if ($result->is_actionable()) {
    $bb->handle_result($result);
}
```

`BadBehaviour::withAdapter()` auto-loads `config/bb_config.php` (or `CONFIG_DIR/bb_config.php` if `CONFIG_DIR` is defined), merges it with adapter-injected defaults, and constructs the `BadBehaviour` instance.

#### Laravel (service provider pattern)

```php
<?php
// app/Providers/BadBehaviourServiceProvider.php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;

class BadBehaviourServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->singleton(BadBehaviour::class, function ($app) {
            $adapter = new GenericAdapter();
            $config  = Configuration::from_array(
                config('badbehaviour', []),  // from config/badbehaviour.php
                $adapter
            );
            return new BadBehaviour($config);
        });
    }

    public function boot(): void
    {
        $this->app->make(\Illuminate\Contracts\Http\Kernel::class)
            ->prependMiddleware(\App\Http\Middleware\BadBehaviourMiddleware::class);
    }
}
```

```php
<?php
// app/Http/Middleware/BadBehaviourMiddleware.php

namespace App\Http\Middleware;

use Closure;
use BadBehaviour\Core\BadBehaviour;

class BadBehaviourMiddleware
{
    public function __construct(private BadBehaviour $bb) {}

    public function handle($request, Closure $next)
    {
        $result = $this->bb->run();
        if ($result->is_actionable()) {
            $this->bb->handle_result($result);
        }
        return $next($request);
    }
}
```

Register in `config/app.php` providers array.

---

## Create the Configuration File

3.0 uses a **typed PHP array** (`bb_config.php`) instead of 2.x's `settings.ini` format. The old INI is no longer supported.

```bash
cp vendor/badbehaviour/badbehaviour/config/bb_config.example.php config/bb_config.php
```

Then edit `config/bb_config.php` to suit your environment. See [Configuration → Complete Settings Reference](./Configuration#complete-settings-reference) for the full reference.

**Minimal viable config (Default profile):**

```php
<?php
return [
    'logging' => true,
    'verbose' => false,
    'strict'  => false,

    'reverse_proxy' => [
        'enabled' => false,        // Set true ONLY if behind Cloudflare/ALB — see FAQ
        'header'  => 'X-Forwarded-For',
        'addresses' => [],          // MUST populate if enabled=true
    ],

    'ai_crawlers' => [
        'allowed' => ['GPTBot', 'ClaudeBot', 'Google-Extended'],
        'block_unverified' => true,
        'strict' => false,
    ],

    'bot_categories' => [
        'blocked' => ['malicious'],           // Default
        'allowed' => [
            'feed_reader',
            'shopping_crawler',
            'cloud_infrastructure',          // CRITICAL — never blocks CDN/LB probes
            'monitoring',
            'archive_crawler',
        ],
    ],

    'rate_limits' => [
        'enabled' => true,
        'global'  => ['requests' => 1000, 'window' => 3600],
        'per_minute' => ['requests' => 60, 'window' => 60],
        'post'    => ['requests' => 30,  'window' => 3600],
        'login'   => ['requests' => 10,  'window' => 900],
    ],
];
```

That's it for a 2.x-equivalent install. Everything else has safe defaults applied automatically.

> ⚠️ **If you're behind a CDN or load balancer, STOP and read [Cloud Infrastructure Safety](./Configuration#cloud-infrastructure-safety--read-this-if-youre-behind-a-cdn) before going live.** The `cloud_infrastructure` category is hard-coded `ALLOW` — but you still need to enable `reverse_proxy` correctly to see real client IPs.

---

## Database Setup

3.0's database schema includes new columns (`bot_category`, `ja3`, `h2_hash`, `header_order_hash`, `asn`, `country`, `request_time_ms`) that 2.x did not have.

### Automatic schema creation (recommended)

By default, `BadBehaviour::run()` calls `install_once()` on the first request — which calls `$adapter->get_table_schema()` and executes it via `$adapter->query()`. For MySQL the schema is a single `CREATE TABLE IF NOT EXISTS`; for SQLite it's a multi-statement array.

```php
// Verify auto-create succeeded — check your DB for the table
SHOW TABLES LIKE '%bad_behaviour%';  -- MySQL
.tables bad_behaviour               -- SQLite CLI
```

### Manual schema creation (production hardening)

In production, set `BB2_NO_CREATE` to prevent runtime schema creation (fail-fast on misconfig):

```php
// In your bootstrap, BEFORE instantiating BadBehaviour
define('BB2_NO_CREATE', true);
```

Then create the schema manually. Each adapter knows how to generate its own SQL:

```php
// PHP one-liner to dump the schema
php -r "
require 'vendor/autoload.php';
\$adapter = new BadBehaviour\\Adapter\\WackoWikiAdapter(\$your_db);
\$schema = \$adapter->get_table_schema('bad_behaviour');
echo is_array(\$schema) ? implode(\"\\n\\n\", \$schema) : \$schema;
"
```

For MySQL (WackoWiki), the schema is roughly:

```sql
CREATE TABLE IF NOT EXISTS `prefix_bad_behaviour` (
    `log_id` INT UNSIGNED NOT NULL AUTO_INCREMENT,
    `ip` VARCHAR(45) NOT NULL DEFAULT '',
    `host` VARCHAR(2083) NOT NULL DEFAULT '',
    `date` DATETIME NOT NULL,
    `request_method` VARCHAR(8) NOT NULL DEFAULT '',
    `request_uri` VARCHAR(2048) NOT NULL DEFAULT '',
    `request_uri_hash` CHAR(40) NOT NULL DEFAULT '',
    `server_protocol` VARCHAR(12) NOT NULL DEFAULT '',
    `http_headers` TEXT NOT NULL,
    `user_agent` TEXT,
    `user_agent_hash` CHAR(40) NOT NULL DEFAULT '',
    `request_entity` TEXT DEFAULT NULL,
    `status_code` VARCHAR(50) NOT NULL DEFAULT '',
    `status_message` TEXT,
    `support_key` VARCHAR(64),
    `bot_category` VARCHAR(32),
    `bot_verified` BOOLEAN DEFAULT FALSE,
    `ja3` CHAR(32),
    `h2_hash` CHAR(16),
    `header_order_hash` CHAR(16),
    `asn` VARCHAR(32),
    `country` CHAR(2),
    `request_time_ms` INT UNSIGNED,
    PRIMARY KEY (`log_id`),
    KEY `idx_ip` (`ip`),
    KEY `idx_status` (`status_code`),
    KEY `idx_date` (`date`),
    KEY `idx_bot` (`bot_category`, `bot_verified`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

For SQLite (WackoWiki), the schema is a series of statements — see `WackoWikiAdapter::get_table_schema()` for the canonical version.

> **Custom registries**: if you create a custom `config/bb_registry.php` and want the bot set to apply at the schema-creation layer too (e.g. to log additional bot categories), make sure the `bot_category` and `bot_verified` columns exist — they're in the shipped 3.0 schema and the default migration SQL in `Migration`.

### Migrating from 2.x

If you have an existing 2.x installation, see [Migration](./Migration) for the SQL to add the new columns. The 3.0 schema is a strict superset of 2.x's; old data is preserved.

---

## Define CACHE_DIR (Critical for Production)

Bad Behaviour stores **rate-limit counters, behavioral profiles, JA3 sets, and challenge tokens** in a file cache. The shipped `WackoWikiAdapter` defaults to `sys_get_temp_dir()/badbehaviour_cache/` — **don't use this in production**. See [Configuration → CACHE_DIR](./Configuration#-cache_dir--critical-for-production) for the full rationale.

### For WackoWiki

Define `CACHE_DIR` BEFORE `require 'class/init.php';` (and BEFORE the BadBehaviour adapter is constructed):

```php
// config/constants.php — add near the other CACHE_* constants

const CACHE_CONFIG_DIR            = '_cache/config';
const CACHE_FEED_DIR              = '_cache/feed';
const CACHE_PAGE_DIR              = '_cache/page';
const CACHE_SQL_DIR               = '_cache/query';
const CACHE_TEMPLATE_DIR          = '_cache/template';
const CACHE_SESSION_DIR           = '/tmp';

// >>> ADD HERE <<<
if (!defined('CACHE_DIR')) {
    define('CACHE_DIR', '/var/cache/wackowiki/badbehaviour');
}
```

### For Generic integrations

Override directly in your entry point:

```php
<?php
// public/index.php — BEFORE include 'class/init.php';

if (!defined('CACHE_DIR')) {
    define('CACHE_DIR', __DIR__ . '/../_cache/badbehaviour');  // project-local
}

const IN_WACKO = 'wacko';  // or your app's equivalent
include 'class/init.php';
// ...
```

### Permissions

```bash
# Production
mkdir -p /var/cache/wackowiki/badbehaviour
chown www-data:www-data /var/cache/wackowiki/badbehaviour
chmod 750 /var/cache/wackowiki/badbehaviour

# Local dev
mkdir -p _cache/badbehaviour
chmod 777 _cache/badbehaviour
```

### Verify

```bash
# After a few requests
ls -la /var/cache/wackowiki/badbehaviour/

# Expected: files like
# counter_ratelimit:global:192.0.2.1.json
# behavior_abc123.json
# challenge:192.0.2.1:xyz.json
```

If the directory remains empty after requests, check:

1. Cache dir is writable by the web server user (`www-data`).
2. You're not behind SELinux/AppArmor that's blocking writes (check `audit2why < /var/log/audit/audit.log`).
3. The disk isn't full (`df -h /var/cache`).

---

## Legacy Drop-In Installation (2.x Compat)

If you're upgrading an existing 2.x site and want to keep the integration untouched, the legacy entry points continue to work as **forwarding shims** over the new OOP architecture internally.

### 1. Replace the `badbehaviour/` directory

If you used the legacy 2.x structure (no Composer):

```bash
# Backup the old version first!
mv badbehaviour badbehaviour-2.x-backup

# Upload / clone / composer-install the 3.0 package
composer install  # if using Composer
# OR
git clone https://github.com/Bad-Behaviour/badbehaviour.git
```

### 2. Update the include (if paths changed)

The legacy entry point filenames are unchanged:

```php
// MediaWiki (e.g., extensions/Bad-Behaviour/Bad-Behaviour.php)
include( './extensions/Bad-Behaviour/bad-behaviour-mediawiki.php' );

// Generic
require_once 'bad-behaviour-generic.php';

// WackoWiki
require_once 'bad-behaviour-wackowiki.php';
```

The contents of these files have been rewritten as shims that instantiate the new OOP core. Your existing code continues to call global functions (`bb2_db_query()`, `bb2_insert()`, etc.) which now route to the appropriate adapter methods.

### 3. Convert your old `settings.ini` to `bb_config.php`

The 2.x INI format is no longer supported. **You must** create `config/bb_config.php` — see [Migration](./Migration) for the conversion table.

The legacy shims will work without a config file (using defaults), but you'll lose any 2.x customization you had.

### What still works unchanged

- Legacy global function overrides (`bb2_read_settings()`, etc.) — deprecated but functional
- 2.x behavioral heuristics and blacklist patterns
- `settings.ini` syntax — **converted automatically to defaults** (but you should still create `bb_config.php` to apply your customizations)

### What doesn't work anymore

- `bb2_read_settings()` is no longer called — config is loaded by `Configuration::from_array()` instead. Your custom global function won't be invoked.
- INI syntax in `bb_config.php` — must be a PHP array.
- Direct database schema with 2.x columns only — see [Migration](./Migration) for the SQL to add new columns.

If your custom 2.x port relied heavily on `bb2_read_settings()` overrides, see [Writing a Custom Adapter](./Writing-a-Custom-Adapter) for the modern equivalent.

---

## Verify the Installation

After installation, run these checks to confirm everything works:

### 1. Configuration loads

```bash
php -r "
require 'vendor/autoload.php';
\$adapter = new BadBehaviour\\Adapter\\GenericAdapter();
\$config  = BadBehaviour\\Configuration::from_file('config/bb_config.php', \$adapter);
echo 'OK: ' . count(\$config->to_array()) . ' settings loaded' . PHP_EOL;
"
```

Expected output: `OK: 30 settings loaded` (or similar).

### 2. Bot registry is reachable

```bash
php -r "
require 'vendor/autoload.php';
\$count = count(BadBehaviour\\Bot\\Registry::all());
echo \"Registry has {\$count} bots\" . PHP_EOL;
"
```

Expected: `Registry has 80+ bots` (varies by version).

### 3. Cloud LB safety net works

```bash
php -r "
require 'vendor/autoload.php';
\$adapter = new BadBehaviour\\Adapter\\GenericAdapter();
\$config  = BadBehaviour\\Configuration::from_array([], \$adapter);
\$bb      = new BadBehaviour\\Core\\BadBehaviour(\$config);

// Cloudflare health probe IP — should be ALLOWED
\$result = \$bb->run_test_package(
    BadBehaviour\\Util\\RequestPackage::create_for_test(
        'Cloudflare-Healthcheck/1.0',
        '173.245.48.1',   // Cloudflare IP range
        'HEAD',
        '/health'
    )
);

echo \$result->is_allowed() ? 'PASS: Cloudflare probe allowed' : 'FAIL: blocked!';
echo PHP_EOL;
"
```

Expected: `PASS: Cloudflare probe allowed`. If you see `FAIL`, **do not deploy** — see [Troubleshooting → Cloudflare probes blocked](#q-bad-behaviour-is-blocking-my-cloudflare--aws--gcp--fastly-health-probes--my-cdn-marked-my-origin-as-unhealthy).

### 4. Database schema created

```sql
-- MySQL
SHOW CREATE TABLE bad_behaviour\G

-- Look for the new 3.0 columns:
-- bot_category, bot_verified, ja3, h2_hash, header_order_hash, asn, country, request_time_ms
```

If they're missing, see [Troubleshooting → Database errors](#q-database-errors--table-doesnt-exist).

### 5. End-to-end smoke test

Make a real request through your application and check that:

- The page loads (no 403)
- The `bad_behaviour` table has an entry (if `verbose = false`, only blocked/challenged requests are logged)
- The page renders normally

```bash
# Normal request
curl -s -o /dev/null -w "%{http_code}\n" https://yoursite.test/

# Expected: 200 (or whatever your app returns normally)
```

---

## Test Specific Scenarios

Run these tests to confirm common scenarios work as expected:

### Test: AJAX / JSON / file uploads are NOT blocked

3.0 matches 2.x legacy compatibility for these:

```bash
# AJAX POST with JSON body
curl -X POST https://yoursite.test/api/save \
  -H "User-Agent: Mozilla/5.0 Chrome/120" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "X-Requested-With: XMLHttpRequest" \
  -d '{"title":"Test","body":"Contains <script> code"]}'
# Expected: 200 (or your normal AJAX response)

# Multipart upload
curl -X POST https://yoursite.test/upload \
  -H "User-Agent: Mozilla/5.0 Chrome/120" \
  -F "file=@README.md"
# Expected: 200

# cURL (HTTP tool — must not be blocked by BlacklistDetector)
curl -X POST https://yoursite.test/api \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"data":"value"}'
# Expected: 200
```

If any of these return 403 with `blocked.behavioral` or `blocked.attack_pattern`, check the error code against [Understanding Error Codes](./Understanding-Error-Codes) and [Troubleshooting](./Troubleshooting).

### Test: HTTP tools (curl, wget) work

```bash
# These should ALL return 200 (not blocked)
for ua in 'curl/8.4.0' 'Wget/1.21.4' 'python-requests/2.31.0' 'Go-http-client/1.1'; do
  echo -n "$ua: "
  curl -s -o /dev/null -w "%{http_code}\n" -A "$ua" https://yoursite.test/health
done
```

Expected: All return 200. (HTTP tools are no longer flagged as bots by `BlacklistDetector` — see [Bot Registry](./Bot-Registry) for the distinction.)

### Test: RSS readers, social link previews allowed

```bash
# Feedly (RSS reader)
curl -s -o /dev/null -w "Feedly: %{http_code}\n" \
  -A "Feedly/1.0 (+https://www.feedly.com/fetcher.html)" \
  https://yoursite.test/

# Facebook link preview
curl -s -o /dev/null -w "FB: %{http_code}\n" \
  -A "facebookexternalhit/1.1" \
  -A "facebook.com" \
  https://yoursite.test/post/123

# Apple News
curl -s -o /dev/null -w "Apple News: %{http_code}\n" \
  -A "AppleNewsBot" \
  https://yoursite.test/post/123
```

Expected: All 200. If any return 403, you may have accidentally removed a category from `bot_categories.allowed[]`.

### Test: Known malicious UA is blocked

```bash
# sqlmap — should be blocked
curl -s -o /dev/null -w "sqlmap: %{http_code}\n" \
  -A "sqlmap/1.5.2" \
  https://yoursite.test/

# nikto — should be blocked
curl -s -o /dev/null -w "nikto: %{http_code}\n" \
  -A "Mozilla/5.0 (compatible; Nikto/2.1.6)" \
  https://yoursite.test/

# Empty UA — should be blocked
curl -s -o /dev/null -w "empty UA: %{http_code}\n" \
  -H "User-Agent:" \
  https://yoursite.test/
```

Expected: All 403.

### Test: Real Googlebot from a real Google IP is allowed

You can't easily fake a verified Googlebot from your test machine (DNS verification rejects fake IPs), but you can confirm the static IP ranges are working:

```bash
# This is a Google IP — BotDetector should ALLOW the request
curl -s -o /dev/null -w "%{http_code}\n" \
  -A "Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)" \
  --resolve yoursite.test:443:66.249.66.1 \
  https://yoursite.test/

# Expected: 200 OR 403 with blocked.bot (UA matched but DNS check will fail in test)
# — production Googlebot will be 200 once DNS verification completes
```

If you see 200 in production, the verification pipeline works end-to-end.

---

## Troubleshooting Common Issues

See [Troubleshooting](./Troubleshooting) for the full list. Most common issues at install time:

### "PHP Fatal Error: Class 'BadBehaviour\\...' not found"

`composer require badbehaviour/badbehaviour` didn't run, or autoloader is stale.

```bash
composer install
composer dump-autoload
```

### "Cannot find config/bb_config.php"

You haven't copied the example file yet.

```bash
cp vendor/badbehaviour/badbehaviour/config/bb_config.example.php config/bb_config.php
```

### "Table 'bad_behaviour' doesn't exist"

Auto-create is disabled (`BB2_NO_CREATE` defined) but you didn't create the schema. Either remove `BB2_NO_CREATE` or run the schema manually — see [Database Setup](#database-setup) above.

### "Every request returns 403 blocked.behavioral"

Configuration issue. Most common causes:

- **`reverse_proxy.enabled = true` without `addresses[]`** — every request looks like it's coming from an untrusted proxy. Set to `false` or populate `addresses[]`.
- **Strict mode + missing Accept-Encoding** — disable `strict` or whitelist the client.
- **Empty or wrong User-Agent header** — verify your HTTP client is sending one.

See [Troubleshooting → Bad Behaviour is blocking legitimate users](./Troubleshooting#q-bad-behaviour-is-blocking-legitimate-users) for the diagnostic flowchart.

### "Cloudflare probes are blocked, origin marked unhealthy"

**This is a critical issue — fix immediately.** See [FAQ → Cloudflare/AWS/GCP/Fastly health probes](./FAQ#q-will-bad-behaviour-block-cloudflare--aws--gcp--fastly-health-probes-and-take-my-site-offline). The fix is usually:

1. Verify `reverse_proxy` is configured correctly (Cloudflare IPs in `addresses[]`, header set to `CF-Connecting-IP`).
2. Confirm `cloud_infrastructure` is in `bot_categories.allowed[]` (default).
3. Enable [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds) for fresh CDN ranges.

### "Performance is slow"

See [Troubleshooting → Performance is slow!](./Troubleshooting#q-performance-is-slow) for the full diagnostic. Quick wins:

1. Set `verbose => false`.
2. Add your CMS-specific asset paths to `skip_paths`.
3. Verify OPcache + JIT enabled.

---

## Next Steps

Once installation is verified:

0. **(Optional) Customise the bot registry**: drop `config/bb_registry.example.php` → `config/bb_registry.php` next to your `bb_config.php` to pick a preset (`full` / `minimal` / `no-ai` / …), exclude categories, drop specific bots, or add your own. The shipped `DefaultRegistry` is used if no file is present. See [Custom Registries](./Custom-Registries).
1. **Monitor for 1–2 weeks** with the **Default profile**. Review logs for false positives.
2. **Enable `show_detailed_block_page = true`** for better support diagnostics.
3. **Audit permitted bots** using `custom_rules` with `action: 'log'` — see [Configuration → Custom Rules](./Configuration#custom-rules-custom_rules).
4. **Graduate to Medium profile** by enabling one new detector per week (per the rollout order in [Configuration](./Configuration#profile-medium-production-grade-monitored)).
5. **Configure dynamic IP ranges** if behind a CDN — see [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds).

For platform-specific deep dives:

- **WackoWiki**: See [Porting Guide](./Porting-Guide) for adapter details
- **MediaWiki**: See the comments in `bad-behaviour-mediawiki.php`
- **Custom frameworks**: See [Writing a Custom Adapter](./Writing-a-Custom-Adapter)
- **2.x upgrade**: See [Migration](./Migration)

---

## See Also

- [Configuration](./Configuration) — full settings reference and profiles
- [FAQ](./FAQ) — frequently asked questions
- [Troubleshooting](./Troubleshooting) — common issues
- [Bot Registry](./Bot-Registry) — what bots are detected
- [Cloud Infrastructure Safety](./Configuration#cloud-infrastructure-safety--read-this-if-youre-behind-a-cdn) — **read this if behind a CDN**
- [Understanding Error Codes](./Understanding-Error-Codes) — what `blocked.*` codes mean
- [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds) — keep IP ranges fresh
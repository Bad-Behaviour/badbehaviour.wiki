# Writing a Custom Adapter

As of Bad Behaviour 3.0, the library relies on Dependency Injection to communicate with host platforms. To integrate Bad Behaviour into a new or unsupported framework, you need to write a custom Adapter by implementing `BadBehaviour\Core\Interfaces\AdapterInterface` (and optionally `BadBehaviour\Core\Interfaces\CacheInterface` for rate limiting / behavioral storage).

This tutorial walks through four progressively complex adapter patterns, from "minimal log to error_log" to "production-grade Redis-backed with custom bot registry." Pick the one closest to your needs and adapt.

---

## Table of Contents

1. [What an Adapter Does](#what-an-adapter-does)
2. [The Three Interfaces](#the-three-interfaces)
3. [Decision Matrix: Which Interfaces to Implement](#decision-matrix-which-interfaces-to-implement)
4. [Pattern 1: Minimal Adapter (50 lines)](#pattern-1-minimal-adapter-50-lines)
5. [Pattern 2: Standard Adapter with DB + File Cache (200 lines)](#pattern-2-standard-adapter-with-db--file-cache-200-lines)
6. [Pattern 3: Production Adapter with Redis + GeoIP (500 lines)](#pattern-3-production-adapter-with-redis--geoip-500-lines)
7. [Pattern 4: Custom Registry Subclass with Platform-Specific Bots](#pattern-4-custom-registry-subclass-with-platform-specific-bots)
8. [Testing Your Custom Adapter](#testing-your-custom-adapter)
9. [Debugging Tips](#debugging-tips)
10. [Migration Recipe: 2.x Custom Port → 3.0 Adapter](#migration-recipe-2x-custom-port--30-adapter)
11. [Common Pitfalls](#common-pitfalls)
12. [Reference: All Required and Optional Methods](#reference-all-required-and-optional-methods)
13. [See Also](#see-also)

---

## What an Adapter Does

The Adapter bridges Bad Behaviour's core library with your platform's database, settings, cache, and challenge systems. It handles:

1. **Configuration loading** — read your platform's `bb_config.php` and override defaults
2. **Whitelist loading** — read your platform's `bb_whitelist.conf` (or equivalent)
3. **Database logging** — write blocked/challenged requests to your DB
4. **Whitelist lookups** — return `true`/`false` for "should this request bypass all checks?"
5. **Cache / counter storage** — rate-limit counters, behavioral profiles, JA3 sets
6. **GeoIP lookups** (optional) — country / ASN for the request IP
7. **Challenge verification** (optional) — verify hCaptcha / reCAPTCHA / Turnstile / builtin PoW responses
8. **Email / contact info** — the admin address shown on the block page
9. **Logging** — internal logging via PSR-3 levels (emergency through debug)

The Adapter is instantiated **once per request** (or once per worker, then reused if your framework is long-lived). Bad Behaviour calls methods on it as needed during the detection pipeline.

---

## The Three Interfaces

Bad Behaviour exposes three interfaces; you implement them based on your needs.

### `AdapterInterface` — REQUIRED

The core interface. Defines the methods Bad Behaviour calls to load config, log, query, and check the whitelist.

```php
namespace BadBehaviour\Core\Interfaces;

interface AdapterInterface
{
    // Configuration
    public function get_settings(): array;
    public function get_whitelist(): array;
    public function get_email(): string;
    public function get_relative_path(): string;

    // Database / Storage
    public function log_request(RequestPackage $package, Result $result): void;
    public function get_table_schema(string $table_name): string|array;

    // Cache / Rate Limiting (can delegate to CacheInterface if also implemented)
    public function increment_counter(string $key, int $window_seconds): int;
    public function get_counter(string $key): int;
    public function delete(string $key): bool;

    // Behavioral Storage
    public function get_behavior_profile(string $session_id): ?array;
    public function save_behavior_profile(string $session_id, array $profile, int $ttl): bool;

    // Set Operations (JA3, etc.)
    public function add_to_set(string $key, string $value, int $ttl): bool;
    public function get_set(string $key): array;

    // GeoIP
    public function get_geoip(string $ip): ?array;

    // Challenge
    public function verify_challenge(string $response, string $remote_ip): bool;

    // Logging
    public function log(string $level, string $message, array $context = []): void;
}
```

### `CacheInterface` — OPTIONAL but recommended

If you want rate-limit counters and behavioral profiles to share state across requests, across PHP-FPM workers, or across servers, implement `CacheInterface` separately and inject it. Most adapters implement **both** `AdapterInterface` and `CacheInterface` on the same class for simplicity.

```php
namespace BadBehaviour\Core\Interfaces;

interface CacheInterface
{
    public function get(string $key): mixed;
    public function set(string $key, mixed $value, int $ttl): bool;
    public function delete(string $key): bool;
    public function increment_counter(string $key, int $window): int;
    public function get_counter(string $key): int;
    public function get_set(string $key): array;
    public function add_to_set(string $key, string $value, int $ttl): bool;
}
```

Notice the overlap: `increment_counter`, `get_counter`, `get_set`, `add_to_set` appear on both interfaces. If you implement both on the same class, the methods satisfy both contracts.

### `Registry` — OPTIONAL, only for platform-specific bots

The shipped `Bot\Registry` is a static class with ~100 bots. To add your own bots that appear in `Registry::all()` (not just as `custom_rules`), subclass `Registry` and override the relevant category methods.

See [Pattern 4: Custom Registry Subclass](#pattern-4-custom-registry-subclass-with-platform-specific-bots) below.

---

## Decision Matrix: Which Interfaces to Implement

| Your goal | `AdapterInterface` | `CacheInterface` | `Registry` subclass |
|---|---|---|---|
| Default logging behavior | ✅ | ❌ (in-memory is fine) | ❌ |
| Log to DB | ✅ | ❌ | ❌ |
| Log to DB + multi-worker counter sharing | ✅ | ✅ | ❌ |
| Log to DB + multi-server counter sharing (Redis) | ✅ | ✅ (Redis impl) | ❌ |
| Platform-specific user roles affect whitelist | ✅ | ❌ | ❌ |
| Platform has its own GeoIP service | ✅ | ❌ | ❌ |
| Add custom bots to the registry | ❌ | ❌ | ✅ |
| All of the above | ✅ | ✅ | ✅ |

**Most platforms**: Implement `AdapterInterface` alone, using the WackoWikiAdapter's file-cache pattern internally. Add `CacheInterface` only when you need cross-worker or cross-server state.

---

## Pattern 1: Minimal Adapter (50 lines)

**Use when**: You just want Bad Behaviour running, don't care about logs, and rate-limit / behavioral detection across requests isn't critical (single worker, low traffic).

```php
<?php
namespace YourApp\Integration;

use BadBehaviour\Core\Interfaces\AdapterInterface;
use BadBehaviour\Core\Interfaces\CacheInterface;
use BadBehaviour\Util\RequestPackage;
use BadBehaviour\Core\Result;

class MinimalAdapter implements AdapterInterface, CacheInterface
{
    // In-memory state — lost between requests (acceptable for single-worker)
    private array $counters = [];
    private array $behavior = [];
    private array $sets = [];

    public function get_settings(): array
    {
        // Inline config — no file loading
        return [
            'logging' => false,
            'strict'  => false,
        ];
    }

    public function get_whitelist(): array
    {
        return [];  // empty whitelist
    }

    public function get_email(): string
    {
        return 'admin@example.com';
    }

    public function get_relative_path(): string
    {
        return '/';
    }

    public function log_request(RequestPackage $package, Result $result): void
    {
        // No-op — no logging
    }

    public function get_table_schema(string $table_name): string
    {
        return '';  // Empty — schema creation not supported
    }

    public function query(string $sql): bool
    {
        return false;  // No DB
    }

    // CacheInterface (in-memory)

    public function get(string $key): mixed { return null; }
    public function set(string $key, mixed $value, int $ttl): bool { return true; }
    public function delete(string $key): bool { return true; }

    public function increment_counter(string $key, int $window): int
    {
        $now = time();
        $window_start = $now - $window;
        if (!isset($this->counters[$key]) || $this->counters[$key]['window'] < $window_start) {
            $this->counters[$key] = ['count' => 0, 'window' => $window_start];
        }
        return ++$this->counters[$key]['count'];
    }

    public function get_counter(string $key): int
    {
        return $this->counters[$key]['count'] ?? 0;
    }

    public function get_behavior_profile(string $session_id): ?array
    {
        return $this->behavior[$session_id] ?? null;
    }

    public function save_behavior_profile(string $session_id, array $profile, int $ttl): bool
    {
        $this->behavior[$session_id] = $profile;
        return true;
    }

    public function add_to_set(string $key, string $value, int $ttl): bool
    {
        $this->sets[$key][$value] = time() + $ttl;
        return true;
    }

    public function get_set(string $key): array
    {
        $now = time();
        $set = $this->sets[$key] ?? [];
        return array_keys(array_filter($set, fn($exp) => $exp > $now));
    }

    // GeoIP / Challenge / Logging — no-ops

    public function get_geoip(string $ip): ?array { return null; }
    public function verify_challenge(string $response, string $remote_ip): bool { return false; }
    public function log(string $level, string $message, array $context = []): void { /* no-op */ }
}
```

**Usage:**

```php
use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;

$adapter = new \YourApp\Integration\MinimalAdapter();
$config  = Configuration::from_array([], $adapter);
$bb      = new BadBehaviour($config);
$result  = $bb->run();
if ($result->is_actionable()) $bb->handle_result($result);
```

**Trade-offs:**

- ✅ Zero dependencies, zero configuration
- ✅ Pure blocking — works for any platform
- ❌ No audit trail (blocked requests aren't recorded)
- ❌ Counters are per-worker (one worker might allow, another blocks the same IP)
- ❌ No DB means no support ticket diagnostics

This pattern is essentially `GenericAdapter` minus the file loading. Use it for prototypes or very low-traffic deployments.

---

## Pattern 2: Standard Adapter with DB + File Cache (200 lines)

**Use when**: You want persistent logging, cross-request state, but no shared cache infrastructure (Redis/Memcached).

This is the same pattern as the shipped `WackoWikiAdapter`. Let me break it down into the key sections.

### Step 1: Constructor and settings loading

```php
<?php
namespace YourApp\Integration;

use BadBehaviour\Core\Interfaces\AdapterInterface;
use BadBehaviour\Core\Interfaces\CacheInterface;
use BadBehaviour\Util\RequestPackage;
use BadBehaviour\Core\Result;
use BadBehaviour\Configuration;

class StandardAdapter implements AdapterInterface, CacheInterface
{
    private \PDO $db;
    private string $cache_dir;
    private string $config_file;
    private string $whitelist_file;

    public function __construct(\PDO $db, string $config_file, string $whitelist_file, ?string $cache_dir = null)
    {
        $this->db = $db;
        $this->config_file   = $config_file;
        $this->whitelist_file = $whitelist_file;
        $this->cache_dir     = $cache_dir ?? sys_get_temp_dir() . '/badbehaviour_cache';

        if (!is_dir($this->cache_dir)) {
            @mkdir($this->cache_dir, 0755, true);
        }
    }

    public function get_settings(): array
    {
        if (!file_exists($this->config_file)) {
            return Configuration::get_defaults_merged();
        }
        return Configuration::from_file($this->config_file, $this)->to_array();
    }

    public function get_whitelist(): array
    {
        if (!file_exists($this->whitelist_file)) {
            return ['ip' => [], 'useragent' => [], 'url' => [], 'asn' => [], 'country' => []];
        }
        return parse_ini_file($this->whitelist_file, true, INI_SCANNER_TYPED);
    }
```

### Step 2: Database logging

```php
    public function get_table_schema(string $table_name): string
    {
        $name = preg_replace('/[^a-zA-Z0-9_]/', '', $table_name);
        return <<<SQL
CREATE TABLE IF NOT EXISTS `$name` (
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
SQL;
    }

    public function log_request(RequestPackage $package, Result $result): void
    {
        if (!($this->get_settings()['logging'] ?? true)) {
            return;
        }

        $table = $this->get_settings()['log_table'] ?? 'bad_behaviour';

        // Use prepared statements — NEVER string-interpolate user input
        $stmt = $this->db->prepare("
            INSERT INTO `$table`
            (ip, host, date, request_method, request_uri, request_uri_hash,
             server_protocol, http_headers, user_agent, user_agent_hash,
             status_code, status_message, support_key,
             bot_category, bot_verified, ja3, h2_hash, header_order_hash,
             asn, country, request_time_ms)
            VALUES
            (:ip, :host, :date, :method, :uri, :uri_hash,
             :protocol, :headers, :ua, :ua_hash,
             :status, :message, :support_key,
             :bot_category, :bot_verified, :ja3, :h2, :hdr_hash,
             :asn, :country, :time_ms)
        ");

        // Build raw headers string
        $headers = $package->request_method . ' ' . $package->request_uri . ' ' . $package->server_protocol . "\n";
        foreach ($package->headers_mixed as $k => $v) {
            $headers .= "$k: $v\n";
        }

        $stmt->execute([
            ':ip'           => $package->ip,
            ':host'         => @gethostbyaddr($package->ip) ?: $package->ip,
            ':date'         => gmdate('Y-m-d H:i:s'),
            ':method'       => $package->request_method,
            ':uri'          => $package->request_uri,
            ':uri_hash'     => substr(hash('sha1', $package->request_uri), 0, 40),
            ':protocol'     => $package->server_protocol,
            ':headers'      => $headers,
            ':ua'           => $package->user_agent,
            ':ua_hash'      => substr(hash('sha1', $package->user_agent), 0, 40),
            ':status'       => $result->code->value,
            ':message'      => $result->message,
            ':support_key'  => $result->support_key ?? '',
            ':bot_category' => $result->metadata['bot_category'] ?? null,
            ':bot_verified' => ($result->metadata['bot_verified'] ?? false) ? 1 : 0,
            ':ja3'          => $package->ja3,
            ':h2'           => $package->h2_settings ? substr(hash('sha256', $package->h2_settings), 0, 16) : null,
            ':hdr_hash'     => substr(hash('sha256', implode(',', array_keys($package->headers_mixed))), 0, 16),
            ':asn'          => $package->asn,
            ':country'      => $package->country,
            ':time_ms'      => (int)($package->request_time * 1000),
        ]);
    }
```

### Step 3: File cache (cross-request state)

```php
    private function cache_file(string $key): string
    {
        return $this->cache_dir . '/' . md5($key) . '.json';
    }

    public function get(string $key): mixed
    {
        $file = $this->cache_file($key);
        if (!file_exists($file)) return null;

        $data = json_decode(@file_get_contents($file), true);
        if (!$data || !isset($data['expires']) || $data['expires'] < time()) {
            @unlink($file);
            return null;
        }
        return $data['value'];
    }

    public function set(string $key, mixed $value, int $ttl): bool
    {
        $file = $this->cache_file($key);
        $data = ['value' => $value, 'expires' => time() + $ttl];
        return @file_put_contents($file, json_encode($data), LOCK_EX) !== false;
    }

    public function delete(string $key): bool
    {
        return @unlink($this->cache_file($key));
    }

    public function increment_counter(string $key, int $window): int
    {
        $file = $this->cache_file("counter:$key");
        $now = time();
        $window_start = $now - $window;

        $data = ['count' => 0, 'window' => $window_start];
        if (file_exists($file)) {
            $decoded = json_decode(@file_get_contents($file), true);
            if ($decoded && ($decoded['window'] ?? 0) >= $window_start) {
                $data = $decoded;
            }
        }

        $data['count']++;
        @file_put_contents($file, json_encode($data), LOCK_EX);
        return $data['count'];
    }

    public function get_counter(string $key): int
    {
        $file = $this->cache_file("counter:$key");
        if (!file_exists($file)) return 0;
        $data = json_decode(@file_get_contents($file), true);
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
        $file = $this->cache_file("set:$key");
        $set = file_exists($file) ? (json_decode(@file_get_contents($file), true) ?: []) : [];
        $set[$value] = time() + $ttl;
        return @file_put_contents($file, json_encode($set), LOCK_EX) !== false;
    }

    public function get_set(string $key): array
    {
        $file = $this->cache_file("set:$key");
        if (!file_exists($file)) return [];
        $set = json_decode(@file_get_contents($file), true) ?: [];
        $now = time();
        $set = array_filter($set, fn($exp) => $exp > $now);
        @file_put_contents($file, json_encode($set), LOCK_EX);
        return array_keys($set);
    }
```

### Step 4: Remaining stubs

```php
    public function get_email(): string
    {
        return 'security@yoursite.com';  // ← Replace with your address
    }

    public function get_relative_path(): string
    {
        return '/';
    }

    public function query(string $sql): bool
    {
        try {
            $this->db->exec($sql);
            return true;
        } catch (\PDOException $e) {
            $this->log('error', 'Query failed', ['sql' => $sql, 'error' => $e->getMessage()]);
            return false;
        }
    }

    public function get_geoip(string $ip): ?array { return null; }
    public function verify_challenge(string $response, string $remote_ip): bool { return false; }

    public function log(string $level, string $message, array $context = []): void
    {
        error_log("[BadBehaviour] [$level] $message " . json_encode($context));
    }
}
```

### Usage

```php
$db = new \PDO('mysql:host=localhost;dbname=mydb', 'user', 'pass');
$adapter = new \YourApp\Integration\StandardAdapter(
    $db,
    '/path/to/config/bb_config.php',
    '/path/to/config/bb_whitelist.conf',
    '/var/cache/badbehaviour'  // OPTIONAL — defaults to sys_get_temp_dir()
);

$bb = BadBehaviour::withAdapter($adapter);
$result = $bb->run();
if ($result->is_actionable()) $bb->handle_result($result);
```

**Trade-offs:**

- ✅ Persistent logging
- ✅ Cross-request state (file cache)
- ✅ No external dependencies (Redis/Memcached not required)
- ⚠️ File cache doesn't share across multiple servers — use Redis for that
- ⚠️ File I/O on every rate-limit check (~1–5ms per check)

---

## Pattern 3: Production Adapter with Redis + GeoIP (500 lines)

**Use when**: You have multiple servers, need fast counter sharing, integrate with an existing GeoIP service, or use an external challenge provider.

### Step 1: Redis-backed CacheInterface (separate file)

```php
<?php
namespace YourApp\Integration;

use BadBehaviour\Core\Interfaces\CacheInterface;

class RedisCache implements CacheInterface
{
    public function __construct(private \Redis $redis) {}

    public function get(string $key): mixed
    {
        $val = $this->redis->get($key);
        if ($val === false || $val === null) return null;
        return unserialize($val);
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
        $full_key = "bb:counter:$key";
        $now = time();
        $window_start = $now - $window;

        // Optimistic locking — avoid race conditions
        $this->redis->watch($full_key);
        $raw = $this->redis->get($full_key);
        $data = $raw === false ? ['count' => 0, 'window' => $window_start] : unserialize($raw);

        if (!isset($data['window']) || $data['window'] < $window_start) {
            $data = ['count' => 0, 'window' => $window_start];
        }
        $data['count']++;

        $result = $this->redis->multi()
            ->setex($full_key, $window, serialize($data))
            ->exec();

        // If transaction failed, retry once
        if ($result === false) {
            return $this->increment_counter($key, $window);
        }

        return $data['count'];
    }

    public function get_counter(string $key): int
    {
        $raw = $this->redis->get("bb:counter:$key");
        if ($raw === false) return 0;
        $data = unserialize($raw);
        return $data['count'] ?? 0;
    }

    public function get_behavior_profile(string $session_id): ?array
    {
        return $this->get("bb:behavior:$session_id");
    }

    public function save_behavior_profile(string $session_id, array $profile, int $ttl): bool
    {
        return $this->set("bb:behavior:$session_id", $profile, $ttl);
    }

    public function add_to_set(string $key, string $value, int $ttl): bool
    {
        $full_key = "bb:set:$key";
        $this->redis->sAdd($full_key, $value);
        $this->redis->expire($full_key, $ttl);
        return true;
    }

    public function get_set(string $key): array
    {
        return $this->redis->sMembers("bb:set:$key") ?: [];
    }
}
```

### Step 2: GeoIP integration (MaxMind)

```php
<?php
namespace YourApp\Integration;

use GeoIp2\Database\Reader;

class GeoIpService
{
    private ?Reader $reader = null;

    public function __construct(private string $database_path)
    {
        if (file_exists($database_path)) {
            $this->reader = new Reader($database_path);
        }
    }

    public function lookup(string $ip): ?array
    {
        if (!$this->reader) return null;

        try {
            $record = $this->reader->city($ip);
            return [
                'country' => $record->country->isoCode,
                'asn'     => $record->traits->autonomousSystemNumber ?? null,
            ];
        } catch (\Exception $e) {
            // AddressNotFoundException for IPs not in the DB
            return null;
        }
    }
}
```

### Step 3: Adapter combining everything

```php
<?php
namespace YourApp\Integration;

use BadBehaviour\Core\Interfaces\AdapterInterface;
use BadBehaviour\Core\Interfaces\CacheInterface;
use BadBehaviour\Util\RequestPackage;
use BadBehaviour\Core\Result;
use BadBehaviour\Configuration;

class ProductionAdapter implements AdapterInterface
{
    private CacheInterface $cache;       // Injected separately
    private GeoIpService $geoip;          // Injected separately

    public function __construct(
        private \PDO $db,
        private string $config_file,
        private string $whitelist_file,
        CacheInterface $cache,
        GeoIpService $geoip
    ) {
        $this->cache = $cache;
        $this->geoip = $geoip;
    }

    // Configuration
    public function get_settings(): array { /* ... */ }
    public function get_whitelist(): array { /* ... */ }
    public function get_email(): string { return config('app.security_email'); }
    public function get_relative_path(): string { return '/'; }

    // Database
    public function get_table_schema(string $table_name): string { /* same as Pattern 2 */ }
    public function log_request(RequestPackage $package, Result $result): void { /* same as Pattern 2 */ }
    public function query(string $sql): bool { /* same as Pattern 2 */ }

    // Cache — delegate to injected CacheInterface
    public function get(string $key): mixed { return $this->cache->get($key); }
    public function set(string $key, mixed $value, int $ttl): bool { return $this->cache->set($key, $value, $ttl); }
    public function delete(string $key): bool { return $this->cache->delete($key); }
    public function increment_counter(string $key, int $window): int { return $this->cache->increment_counter($key, $window); }
    public function get_counter(string $key): int { return $this->cache->get_counter($key); }
    public function get_behavior_profile(string $session_id): ?array { return $this->cache->get_behavior_profile($session_id); }
    public function save_behavior_profile(string $session_id, array $profile, int $ttl): bool { return $this->cache->save_behavior_profile($session_id, $profile, $ttl); }
    public function add_to_set(string $key, string $value, int $ttl): bool { return $this->cache->add_to_set($key, $value, $ttl); }
    public function get_set(string $key): array { return $this->cache->get_set($key); }

    // GeoIP — delegate
    public function get_geoip(string $ip): ?array
    {
        return $this->geoip->lookup($ip);
    }

    // Challenge — implement for hCaptcha / reCAPTCHA / Turnstile
    public function verify_challenge(string $response, string $remote_ip): bool
    {
        $settings = $this->get_settings();
        $provider = $settings['challenge']['provider'] ?? 'builtin';
        $secret   = $settings['challenge']['secret_key'] ?? '';

        if (!$secret) return false;

        return match ($provider) {
            'hcaptcha'  => $this->verify_hcaptcha($response, $remote_ip, $secret),
            'recaptcha' => $this->verify_recaptcha($response, $remote_ip, $secret, $settings['challenge']['recaptcha_min_score'] ?? 0.5),
            'turnstile' => $this->verify_turnstile($response, $remote_ip, $secret),
            default     => false,
        };
    }

    private function verify_hcaptcha(string $response, string $ip, string $secret): bool
    {
        $ch = curl_init('https://hcaptcha.com/siteverify');
        curl_setopt_array($ch, [
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_POST           => true,
            CURLOPT_POSTFIELDS     => http_build_query([
                'secret'   => $secret,
                'response' => $response,
                'remoteip' => $ip,
            ]),
            CURLOPT_TIMEOUT        => 5,
        ]);
        $result = curl_exec($ch);
        curl_close($ch);
        $data = json_decode($result, true);
        return ($data['success'] ?? false) === true;
    }

    private function verify_recaptcha(string $response, string $ip, string $secret, float $min_score): bool
    {
        $ch = curl_init('https://www.google.com/recaptcha/api/siteverify');
        curl_setopt_array($ch, [
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_POST           => true,
            CURLOPT_POSTFIELDS     => http_build_query([
                'secret'   => $secret,
                'response' => $response,
                'remoteip' => $ip,
            ]),
            CURLOPT_TIMEOUT        => 5,
        ]);
        $result = curl_exec($ch);
        curl_close($ch);
        $data = json_decode($result, true);
        return ($data['success'] ?? false) === true
            && ($data['score'] ?? 0) >= $min_score;
    }

    private function verify_turnstile(string $response, string $ip, string $secret): bool
    {
        $ch = curl_init('https://challenges.cloudflare.com/turnstile/v0/siteverify');
        curl_setopt_array($ch, [
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_POST           => true,
            CURLOPT_POSTFIELDS     => http_build_query([
                'secret'   => $secret,
                'response' => $response,
                'remoteip' => $ip,
            ]),
            CURLOPT_TIMEOUT        => 5,
        ]);
        $result = curl_exec($ch);
        curl_close($ch);
        $data = json_decode($result, true);
        return ($data['success'] ?? false) === true;
    }

    // Logging — use platform's logger
    public function log(string $level, string $message, array $context = []): void
    {
        \Log::channel('badbehaviour')->{$level}($message, $context);
    }
}
```

### Usage

```php
$db = new \PDO('mysql:host=db;dbname=app', 'user', 'pass');
$redis = new \Redis();
$redis->connect('redis.internal', 6379);
$cache = new \YourApp\Integration\RedisCache($redis);
$geoip = new \YourApp\Integration\GeoIpService('/usr/share/GeoIP/GeoLite2-City.mmdb');

$adapter = new \YourApp\Integration\ProductionAdapter(
    $db,
    '/etc/app/bb_config.php',
    '/etc/app/bb_whitelist.conf',
    $cache,
    $geoip
);

$bb = BadBehaviour::withAdapter($adapter);
$result = $bb->run();
if ($result->is_actionable()) $bb->handle_result($result);
```

**Trade-offs:**

- ✅ Multi-server counter sharing via Redis
- ✅ Fast (~0.5ms per counter check vs ~3ms with file cache)
- ✅ GeoIP enrichment on every request (if enabled)
- ✅ External challenge providers fully integrated
- ⚠️ Redis dependency — single point of failure (mitigate with Sentinel or Cluster)
- ⚠️ More code to maintain (~500 lines total)

---

## Pattern 4: Custom Registry with Platform-Specific Bots

**Use when**: your platform has bots that aren't in the shipped registry (e.g., a private search engine, an internal monitoring tool), and you want them counted in bot-category stats, logged with their `bot_category` metadata, and matched via the standard pipeline.

The shipped `RegistryInterface` contract (`src/Bot/Registry/RegistryInterface.php`) is the seam. The shipped implementations compose freely — for most use cases, you don't subclass anything, you compose built-in registries.

### Step 1: Define your custom bots as `BotDefinition`s

```php
<?php

use BadBehaviour\Bot\BotDefinition;
use BadBehaviour\Bot\BotCategory;
use BadBehaviour\Bot\BotAction;

$myBots = [
    'your_private_search' => new BotDefinition(
        id: 'your_private_search',
        name: 'YourSite Internal Search Crawler',
        user_agent_patterns: ['YourSiteBot', 'YSBot'],
        host_patterns: ['search.yoursite.com'],
        ip_ranges: ['10.0.0.0/8'],                // Internal network — only used internally
        verify_dns: true,
        dns_suffix: 'search.yoursite.com',
        category: BotCategory::SEARCH_ENGINE,
        robots_txt_token: 'YourSiteBot',
        default_action: BotAction::ALLOW,
    ),

    'internal_uptime_checker' => new BotDefinition(
        id: 'internal_uptime_checker',
        name: 'YourSite Internal Uptime Monitor',
        user_agent_patterns: ['YoursiteMonitor/1.0', 'YSM/1.0'],
        host_patterns: ['monitor.yoursite.com'],
        ip_ranges: [],
        verify_dns: false,
        category: BotCategory::MONITORING,
        default_action: BotAction::ALLOW,
    ),
];
```

### Step 2: Build a `RegistryInterface` using shipped implementations

Pick the composition that fits your needs:

```php
<?php

use BadBehaviour\Bot\Registry\DefaultRegistry;
use BadBehaviour\Bot\Registry\InMemoryRegistry;
use BadBehaviour\Bot\Registry\MergedRegistry;
use BadBehaviour\Bot\Registry\FilteredRegistry;
use BadBehaviour\Bot\Registry\CustomRegistry;

// (a) Default registry + custom additions (last-wins on ID collision)
$registry = new MergedRegistry([
    new DefaultRegistry(),
    new InMemoryRegistry($myBots),
]);

// (b) Default registry minus a category, plus custom additions
$registry = new MergedRegistry([
    new FilteredRegistry(new DefaultRegistry(), exclude_categories: ['seo_crawler']),
    new InMemoryRegistry($myBots),
]);

// (c) ONLY your custom bots (no shipped defaults)
$registry = new InMemoryRegistry($myBots);

// (d) Config-array driven (validates each entry, logs errors)
$registry = new CustomRegistry([
    'your_private_search' => [
        'name'                => 'YourSite Internal Search Crawler',
        'user_agent_patterns' => ['YourSiteBot', 'YSBot'],
        'host_patterns'       => ['search.yoursite.com'],
        'ip_ranges'           => ['10.0.0.0/8'],
        'verify_dns'          => true,
        'dns_suffix'          => 'search.yoursite.com',
        'category'            => 'search_engine',     // string, mapped to BotCategory
        'robots_txt_token'    => 'YourSiteBot',
        'default_action'      => 'allow',
        'description'         => 'Internal search indexer',
    ],
]);
```

### Step 3: Inject the registry into `BadBehaviour`

```php
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;
use BadBehaviour\Core\BadBehaviour;

$adapter = new GenericAdapter();
$config  = Configuration::from_array([], $adapter);
$bb      = new BadBehaviour($config, $registry);

// Or swap the registry on an existing instance
$bb = $bb->with_registry($new_registry);
```

The `BotDetector` reads `cloud_infrastructure()`, `find_by_ua()`, `find_by_tokens()`, `get()`, `all()`, and the per-category accessors from your injected registry. **Nothing else changes.**

### Step 4: Verify your custom bots are detected

```bash
php -r "
require 'vendor/autoload.php';
\$registry = new BadBehaviour\Bot\Registry\MergedRegistry([
    new BadBehaviour\Bot\Registry\DefaultRegistry(),
    new BadBehaviour\Bot\Registry\InMemoryRegistry([
        'your_private_search' => new BadBehaviour\Bot\BotDefinition(
            id: 'your_private_search',
            name: 'YourSite Internal Search',
            user_agent_patterns: ['YourSiteBot'],
            category: BadBehaviour\Bot\BotCategory::SEARCH_ENGINE,
            default_action: BadBehaviour\Bot\BotAction::ALLOW,
        ),
    ]),
]);

\$bots = \$registry->all();
\$custom = \$bots['your_private_search'] ?? null;
echo \$custom ? 'FOUND: ' . \$custom->name : 'MISSING' . PHP_EOL;

\$matches = \$registry->find_by_ua('YourSiteBot/2.0');
print_r(\$matches);
"
```

Expected: `FOUND: YourSite Internal Search`, and `find_by_ua('YourSiteBot/2.0')` returns `['your_private_search']`.

### Configuration-driven approach (recommended for ops-managed bots)

If you'd rather let ops add bots in `config/bb_registry.php` than ship code changes, use the same schema as the shipped config file. See [Custom Registries](./Custom-Registries) for the full reference — but the short version:

```php
<?php
// config/bb_registry.php
return [
    'preset'    => 'full',
    'additions' => [
        'your_private_search' => [
            'name'                => 'YourSite Internal Search Crawler',
            'user_agent_patterns' => ['YourSiteBot', 'YSBot'],
            'host_patterns'       => ['search.yoursite.com'],
            'ip_ranges'           => ['10.0.0.0/8'],
            'verify_dns'          => true,
            'dns_suffix'          => 'search.yoursite.com',
            'category'            => 'search_engine',
            'robots_txt_token'    => 'YourSiteBot',
            'default_action'      => 'allow',
            'description'         => 'Internal search indexer',
        ],
    ],
];
```

No code changes required — `RegistryFactory::from_file()` builds the registry, and `BotDetector` uses it automatically.

### Trade-offs

- ✅ Custom bots appear in `$registry->all()`, get logged with `bot_category`, counted in stats
- ✅ Inherits all shipped bots by default — no copying
- ✅ Composable: swap in `FilteredRegistry`, `MergedRegistry`, etc. at any layer
- ✅ Can be configured via `config/bb_registry.php` with no code changes
- ✅ `BotDetector::is_cloud_infrastructure_ip()` reads from your registry too — if you use `human-only` or `custom` preset, you must keep cloud-infrastructure bots in your additions
- ❌ If you subclass `DefaultRegistry` and add a method, the build-step `BadBehaviour::__construct(..., null)` won't see your additions — prefer `MergedRegistry([DefaultRegistry, InMemoryRegistry(...)])` over subclassing

---

## Testing Your Custom Adapter

You should unit-test your adapter before deploying it. Bad Behaviour ships with PHPUnit test patterns you can adapt.

### Setting up the test harness

```php
<?php
// tests/Unit/Adapter/YourAdapterTest.php

namespace YourApp\Tests\Unit\Adapter;

use PHPUnit\Framework\TestCase;
use YourApp\Integration\StandardAdapter;
use BadBehaviour\Util\RequestPackage;
use BadBehaviour\Core\Result;
use BadBehaviour\Core\ResultCode;

class StandardAdapterTest extends TestCase
{
    private \PDO $db;
    private StandardAdapter $adapter;

    protected function setUp(): void
    {
        // In-memory SQLite for tests
        $this->db = new \PDO('sqlite::memory:');
        $this->db->setAttribute(\PDO::ATTR_ERRMODE, \PDO::ERRMODE_EXCEPTION);

        // Create the schema
        $adapter = new StandardAdapter(
            $this->db,
            __DIR__ . '/../../fixtures/bb_config.php',
            __DIR__ . '/../../fixtures/bb_whitelist.conf',
            sys_get_temp_dir() . '/bb_test_' . uniqid()
        );
        $this->db->exec($adapter->get_table_schema('bad_behaviour'));
        $this->adapter = $adapter;
    }
}
```

### Test: Settings load correctly

```php
public function test_settings_load_from_file(): void
{
    $settings = $this->adapter->get_settings();
    $this->assertIsArray($settings);
    $this->assertArrayHasKey('logging', $settings);
    $this->assertArrayHasKey('strict', $settings);
}

public function test_settings_default_when_file_missing(): void
{
    $adapter = new StandardAdapter(
        $this->db,
        '/nonexistent/bb_config.php',
        __DIR__ . '/../../fixtures/bb_whitelist.conf',
        sys_get_temp_dir()
    );
    $settings = $adapter->get_settings();
    $this->assertIsArray($settings);
    // Should have defaults
    $this->assertTrue($settings['logging']);
}
```

### Test: Whitelist parsing

```php
public function test_whitelist_loads_ip_section(): void
{
    $whitelist = $this->adapter->get_whitelist();
    $this->assertArrayHasKey('ip', $whitelist);
    $this->assertIsArray($whitelist['ip']);
}

public function test_whitelist_handles_missing_file(): void
{
    $adapter = new StandardAdapter(
        $this->db,
        __DIR__ . '/../../fixtures/bb_config.php',
        '/nonexistent/bb_whitelist.conf',
        sys_get_temp_dir()
    );
    $whitelist = $adapter->get_whitelist();
    $this->assertEquals(['ip' => [], 'useragent' => [], 'url' => [], 'asn' => [], 'country' => []], $whitelist);
}
```

### Test: log_request writes to DB

```php
public function test_log_request_inserts_row(): void
{
    $package = RequestPackage::create_for_test(
        'Mozilla/5.0 Chrome/120',
        '203.0.113.1',
        'GET',
        '/test',
        ['Host' => 'example.com']
    );

    $result = Result::block(
        ResultCode::BLOCKED_MALICIOUS_UA,
        'Test block',
        $package,
        ['bot_category' => 'malicious', 'bot_verified' => false]
    );

    $this->adapter->log_request($package, $result);

    $row = $this->db->query("SELECT * FROM bad_behaviour LIMIT 1")->fetch(\PDO::FETCH_ASSOC);
    $this->assertNotEmpty($row);
    $this->assertEquals('203.0.113.1', $row['ip']);
    $this->assertEquals('Mozilla/5.0 Chrome/120', $row['user_agent']);
    $this->assertEquals('blocked.malicious_ua', $row['status_code']);
    $this->assertEquals('malicious', $row['bot_category']);
}

public function test_log_request_skips_when_logging_disabled(): void
{
    // Override config to disable logging
    file_put_contents($this->config_file_override, "<?php return ['logging' => false];");

    $package = RequestPackage::create_for_test('Test', '1.2.3.4');
    $result = Result::allow($package);

    $this->adapter->log_request($package, $result);

    $count = $this->db->query("SELECT COUNT(*) FROM bad_behaviour")->fetchColumn();
    $this->assertEquals(0, $count);
}
```

### Test: Counter increment + window expiry

```php
public function test_counter_increments(): void
{
    $count1 = $this->adapter->increment_counter('test_key', 60);
    $count2 = $this->adapter->increment_counter('test_key', 60);
    $count3 = $this->adapter->increment_counter('test_key', 60);

    $this->assertEquals(1, $count1);
    $this->assertEquals(2, $count2);
    $this->assertEquals(3, $count3);
    $this->assertEquals(3, $this->adapter->get_counter('test_key'));
}

public function test_counter_resets_after_window(): void
{
    $this->adapter->increment_counter('test_key', 1);  // 1 second window
    sleep(2);
    $count = $this->adapter->increment_counter('test_key', 1);

    $this->assertEquals(1, $count, 'Counter should reset after window expires');
}
```

### Test: Behavioral profile persistence

```php
public function test_behavior_profile_save_and_retrieve(): void
{
    $profile = [
        'count' => 5,
        'user_agents' => ['ua1' => true],
        'urls' => ['/page1', '/page2'],
    ];

    $this->adapter->save_behavior_profile('session_abc', $profile, 3600);
    $retrieved = $this->adapter->get_behavior_profile('session_abc');

    $this->assertEquals(5, $retrieved['count']);
    $this->assertEquals(['ua1' => true], $retrieved['user_agents']);
}
```

### Test: Set operations (JA3 tracking)

```php
public function test_add_to_set_and_get_set(): void
{
    $this->adapter->add_to_set('ja3:1.2.3.4', 'abc123', 86400);
    $this->adapter->add_to_set('ja3:1.2.3.4', 'def456', 86400);

    $set = $this->adapter->get_set('ja3:1.2.3.4');
    $this->assertContains('abc123', $set);
    $this->assertContains('def456', $set);
    $this->assertCount(2, $set);
}
```

### Integration test: full pipeline

```php
public function test_malicious_request_blocked_and_logged(): void
{
    $bb = new \BadBehaviour\Core\BadBehaviour(
        \BadBehaviour\Configuration::from_array([], $this->adapter)
    );

    $result = $bb->run_test_package(
        RequestPackage::create_for_test('sqlmap/1.5.2', '203.0.113.1')
    );

    $this->assertTrue($result->is_blocked());
    $this->assertEquals(ResultCode::BLOCKED_MALICIOUS_UA, $result->code);

    // Verify it was logged
    $count = $this->db->query("SELECT COUNT(*) FROM bad_behaviour")->fetchColumn();
    $this->assertEquals(1, $count);
}

public function test_cloudflare_probe_is_always_allowed(): void
{
    $bb = new \BadBehaviour\Core\BadBehaviour(
        \BadBehaviour\Configuration::from_array([], $this->adapter)
    );

    $result = $bb->run_test_package(
        RequestPackage::create_for_test('Cloudflare-Healthcheck', '173.245.48.1')
    );

    $this->assertTrue($result->is_allowed(), 'CRITICAL: Cloudflare probe must be allowed');
}
```

### Critical test: cloud LB safety net

**Always run this before deploying**:

```php
public function test_all_cloud_probes_allowed(): void
{
    $bb = new \BadBehaviour\Core\BadBehaviour(
        \BadBehaviour\Configuration::from_array([], $this->adapter)
    );

    $tests = [
        ['Cloudflare-Healthcheck', '173.245.48.1', 'Cloudflare'],
        ['ELB-HealthChecker/1.0', '54.239.128.1', 'AWS ELB'],
        ['GoogleHC', '35.191.1.1', 'GCP LB'],
        ['Azure-LB-Health-Probe', '168.63.129.16', 'Azure LB'],
        ['Fastly', '151.101.1.1', 'Fastly'],
    ];

    foreach ($tests as [$ua, $ip, $provider]) {
        $result = $bb->run_test_package(
            RequestPackage::create_for_test($ua, $ip, 'GET', '/health')
        );
        $this->assertTrue(
            $result->is_allowed(),
            "CRITICAL: {$provider} probe must be allowed, got: {$result->code->value}"
        );
    }
}
```

If this test fails, **do not deploy**. See [Troubleshooting → Cloudflare probes blocked](./Troubleshooting#q-bad-behaviour-is-blocking-my-cloudflare--aws--gcp--fastly-health-probes--my-cdn-marked-my-origin-as-unhealthy).

---

## Debugging Tips

### Tip 1: Trace request flow with `error_log`

Add temporary instrumentation to your adapter's `log_request`:

```php
public function log_request(RequestPackage $package, Result $result): void
{
    error_log(sprintf(
        "[BB-DEBUG] ip=%s ua=%s uri=%s code=%s key=%s meta=%s",
        $package->ip,
        substr($package->user_agent, 0, 50),
        $package->request_uri,
        $result->code->value,
        $result->support_key ?? 'none',
        json_encode($result->metadata)
    ));

    // ... actual logging ...
}
```

This logs every blocked request with full context. Compare against the support key the user reports.

### Tip 2: Whitelist bypass for debugging

If a specific user can't access your site, whitelist them and verify:

```ini
; config/bb_whitelist.conf
[ip]
debug_user = "203.0.113.42"
```

Then ask them to retry. If the issue persists, Bad Behaviour isn't the cause. If it resolves, narrow down which detector is firing (see Tip 4).

### Tip 3: Correlate support key to log row

The support key is generated from IP + UA + URI hash. To find the matching log entry:

```sql
SELECT * FROM bad_behaviour
WHERE support_key = 'abc-1234-def0'
ORDER BY log_id DESC LIMIT 1;
```

This shows the full request context, including the `metadata` field (which contains `bot_category`, `bot_verified`, etc.).

### Tip 4: Detect which detector fired

Look at the `status_code` column in the log:

| Code | Detector | Common cause |
|---|---|---|
| `blocked.malicious_ua` | BlacklistDetector | UA matches a known-bad prefix |
| `blocked.attack_pattern` | BlacklistDetector | URL/body contains SQLi/XSS/etc. |
| `blocked.bot` | BotDetector | UA matches a known bot but DNS/IP didn't verify |
| `blocked.ai_crawler` | BotDetector | Same — but `ai_crawler` category |
| `blocked.seo_crawler` | BotDetector | Same — but `seo_crawler` category |
| `blocked.behavioral` | BehavioralDetector | Missing Accept header, rotating UA, etc. |
| `blocked.fingerprint` | ClientHintsDetector | Sec-CH-UA brand mismatch |
| `blocked.rate_limit` | RateLimitDetector | Per-IP rate exceeded |
| `blocked.custom_rule` | Custom rules | One of your rules matched |
| `blocked.dnsbl` | DnsblDetector | IP on Spamhaus/SpamCop/etc. |

See [Understanding Error Codes](./Understanding-Error-Codes) for the full list.

### Tip 5: Enable verbose logging temporarily

Set `'verbose' => true` in `bb_config.php`. This logs **every** request, not just blocks. Use this to see what's *not* being blocked (to verify your whitelist isn't too broad).

Don't leave it on — it adds DB load proportional to your traffic.

### Tip 6: Test against the Cloudflare IP set

If you see Cloudflare IPs in your logs as the source IP (not the real client), `reverse_proxy` isn't working:

```sql
SELECT DISTINCT ip FROM bad_behaviour
WHERE ip IN ('173.245.48.1', '103.21.244.1', '198.41.128.1');
-- ↑ Cloudflare IP range
-- If these appear, reverse_proxy isn't configured correctly
```

### Tip 7: Use a dedicated log channel

If your platform supports log channels (Laravel, Symfony Monolog), route Bad Behaviour logs to a separate channel for easier filtering:

```php
public function log(string $level, string $message, array $context = []): void
{
    \Log::channel('badbehaviour')->{$level}($message, $context);
}
```

Then `tail -f storage/logs/badbehaviour.log` to watch only Bad Behaviour events.

### Tip 8: Profile the adapter's hot path

If `log_request` is slow (DB INSERT dominates), wrap it in a profile:

```php
public function log_request(RequestPackage $package, Result $result): void
{
    $start = microtime(true);

    // ... do the INSERT ...

    $elapsed_ms = (microtime(true) - $start) * 1000;
    if ($elapsed_ms > 10) {
        error_log("[BB-SLOW-LOG] {$elapsed_ms}ms for {$result->code->value}");
    }
}
```

If you see entries above 10ms, your DB or the network path is the bottleneck. Consider:

1. Indexing (`status_code`, `ip`, `date` are most-queried)
2. Async logging (buffer + flush in `register_shutdown_function`)
3. Batched inserts if you're logging many requests at once

---

## Migration Recipe: 2.x Custom Port → 3.0 Adapter

If you have an existing 2.x port, here's a concrete before/after.

### Before (2.x — global function overrides)

```php
<?php
// bad-behaviour-myplatform.php (2.x style)

function bb2_db_query($query)
{
    global $my_db;
    return $my_db->exec($query);
}

function bb2_db_escape($string)
{
    global $my_db;
    return $my_db->real_escape_string($string);
}

function bb2_insert($values, $table)
{
    global $my_db;
    $cols = array_keys($values);
    $placeholders = array_map(fn($c) => ":$c", $cols);
    $sql = "INSERT INTO `$table` (" . implode(',', $cols) . ") VALUES (" . implode(',', $placeholders) . ")";
    $stmt = $my_db->prepare($sql);
    $stmt->execute($values);
}

function bb2_read_settings()
{
    return [
        'logging' => true,
        'strict' => false,
        'httpbl_key' => getenv('HTTPBL_KEY'),
    ];
}

function bb2_email()
{
    return 'security@myplatform.com';
}
```

### After (3.0 — adapter class)

```php
<?php
namespace MyPlatform\Integration;

use BadBehaviour\Core\Interfaces\AdapterInterface;
use BadBehaviour\Core\Interfaces\CacheInterface;
use BadBehaviour\Util\RequestPackage;
use BadBehaviour\Core\Result;
use BadBehaviour\Configuration;

class MyPlatformAdapter implements AdapterInterface, CacheInterface
{
    private $db;
    private array $counters = [];
    private array $behavior = [];
    private array $sets = [];

    public function __construct($db)
    {
        $this->db = $db;
    }

    // ===== Configuration =====

    public function get_settings(): array
    {
        $settings = [
            'logging' => true,
            'strict' => false,
            'httpbl' => ['key' => getenv('HTTPBL_KEY')],
        ];
        return Configuration::from_array($settings, $this)->to_array();
    }

    public function get_email(): string
    {
        return 'security@myplatform.com';
    }

    // ... rest of adapter implementation ...
}
```

### Bootstrap migration

Replace:

```php
// 2.x
require_once 'bad-behaviour-myplatform.php';
```

with:

```php
// 3.0
require 'vendor/autoload.php';

use BadBehaviour\Core\BadBehaviour;
use MyPlatform\Integration\MyPlatformAdapter;

$adapter = new MyPlatformAdapter($my_db);
$bb = BadBehaviour::withAdapter($adapter);

$result = $bb->run();
if ($result->is_actionable()) {
    $bb->handle_result($result);
}
```

### Settings conversion

Your old `bb2_read_settings()` returning `['logging' => true]` maps to:

```php
return Configuration::from_array(['logging' => true], $this)->to_array();
```

The Configuration class merges your array with all defaults and validates types.

### Error code migration

If you had callers checking hex codes:

```php
// 2.x
if ($result === '17f4e8c8') { /* blocked.malicious_ua */ }

// 3.0
if ($result->code === ResultCode::BLOCKED_MALICIOUS_UA) { /* ... */ }
// or
if ($result->code->value === 'blocked.malicious_ua') { /* ... */ }
```

See [Understanding Error Codes → Migration Reference](./Understanding-Error-Codes#legacy-error-codes-2x--migration-reference) for the full mapping.

---

## Common Pitfalls

### Pitfall 1: Subclassing `DefaultRegistry` instead of composing

```php
// RISKY — must override EVERY per-category method to add bots
class MyRegistry extends \BadBehaviour\Bot\Registry\DefaultRegistry
{
    public function search_engines(): array
    {
        return array_merge(parent::search_engines(), ['my_bot' => /* ... */]);
    }
    // ... must also override ai_crawlers(), social_crawlers(), etc. for completeness
}

// SAFE — compose, don't subclass
$registry = new \BadBehaviour\Bot\Registry\MergedRegistry([
    new \BadBehaviour\Bot\Registry\DefaultRegistry(),
    new \BadBehaviour\Bot\Registry\InMemoryRegistry(['my_bot' => /* ... */]),
]);
```

`MergedRegistry` walks each source registry and merges their per-category results, with later registries taking priority on ID collision. You only need to override the per-category methods you're augmenting — and you only need to do it on a subclass if you have a reason to ship your own registry class (e.g. distributed as a separate library).

### Pitfall 2: Loading the registry too late

```php
// RISKY — BadBehaviour constructed before registry is wired
$bb = new BadBehaviour($config);                  // loads DefaultRegistry (or config)
$registry = new MergedRegistry([/* ... */]);     // too late
$bb->run();                                       // uses the original registry

// SAFE — construct with explicit registry, or use with_registry()
$registry = new MergedRegistry([/* ... */]);
$bb = new BadBehaviour($config, $registry);

// Or swap mid-flight (returns a clone with the new registry wired in)
$bb = $bb->with_registry($new_registry);
```

### Pitfall 3: Using string interpolation in SQL

```php
// WRONG — SQL injection vulnerability
$sql = "INSERT INTO bad_behaviour (ip) VALUES ('$package->ip')";

// RIGHT — prepared statements
$stmt = $this->db->prepare("INSERT INTO bad_behaviour (ip) VALUES (:ip)");
$stmt->execute([':ip' => $package->ip]);
```

### Pitfall 4: Logging every request to a slow sink

If your `log_request()` writes synchronously to MySQL, every blocked request adds 1–10ms. On a high-traffic attack, this can saturate your DB.

**Fix**: Buffer + flush in shutdown:

```php
public function log_request(RequestPackage $package, Result $result): void
{
    $GLOBALS['bb_log_buffer'][] = [$package, $result];

    register_shutdown_function(function () {
        if (empty($GLOBALS['bb_log_buffer'])) return;

        $this->db->beginTransaction();
        foreach ($GLOBALS['bb_log_buffer'] as [$pkg, $res]) {
            $this->do_insert($pkg, $res);
        }
        $this->db->commit();
        $GLOBALS['bb_log_buffer'] = [];
    });
}
```

### Pitfall 5: Not handling CLI requests

Bad Behaviour short-circuits on CLI (`php_sapi_name() === 'cli'`), so your adapter's methods won't be called. But if you have custom logic in your adapter that runs unconditionally, it might execute unexpectedly.

### Pitfall 6: Forgetting the schema for `bot_category`

The 3.0 schema adds `bot_category`, `bot_verified`, and other columns. If you're auto-creating the schema (`BB2_NO_CREATE` not defined), this happens automatically. If you're creating manually, make sure your schema includes them — see [Pattern 2: Schema](#step-2-database-logging) above.

### Pitfall 7: Email field always says `admin@example.com`

If you copy the GenericAdapter pattern without overriding `get_email()`, the block page shows `admin@example.com`. Override:

```php
public function get_email(): string
{
    return $this->config->get('support_email', 'security@yoursite.com');
}
```

### Pitfall 8: File cache on NFS

If your cache directory is on NFS (network filesystem), counter operations are 10–100× slower than local disk. Use Redis or Memcached for shared cache, or place cache on local disk and accept that it's per-server.

### Pitfall 9: In-memory counter "lost" between workers

`MinimalAdapter` keeps counters in `$this->counters`. With multiple PHP-FPM workers, each worker has its own `$this`. One worker might allow a request while another blocks the same IP.

**Fix**: Use a real cache (file, APCu, Redis, Memcached).

### Pitfall 10: Forgetting IPv6

`IpUtil::match_cidr()` supports IPv6, but your whitelist might not. If you have IPv6 users being blocked that shouldn't be:

```ini
; WRONG — IPv4 only
office = "203.0.113.0/24"

; RIGHT — IPv4 AND IPv6
office = "203.0.113.0/24, 2001:db8::/32"
```

Or split into two entries.

### Pitfall 11: Forgetting cloud-infrastructure in custom/human-only registries

```php
// RISKY — preset 'human-only' removes ALL bots, including CDN probes
return ['preset' => 'human-only'];

// SAFE — force-include cloud probes
return [
    'preset' => 'human-only',
    'additions' => [
        'cloudflare_health' => [
            'name'                => 'Cloudflare Health Checks',
            'user_agent_patterns' => ['Cloudflare-Healthcheck'],
            'category'            => 'cloud_infrastructure',
            'ip_ranges'           => ['173.245.48.0/20', /* ... */],
            'default_action'      => 'allow',
        ],
        // aws_elb_health, google_cloud_health, azure_health, fastly_health ...
    ],
];

// OR keep cloud via include_categories if you're also adding other categories
return [
    'preset'             => 'human-only',
    'include_categories' => ['cloud_infrastructure'],
    'additions'          => [/* your other internal bots */],
];
```

`BotDetector::is_cloud_infrastructure_ip()` reads `$registry->cloud_infrastructure()`. If that returns an empty array, the cloud fast path is a no-op — and your CDN will start marking your origin unhealthy the moment it sends the first health probe.

---

## Reference: All Required and Optional Methods

This is the canonical list of every method you might need to implement, with their contracts.

### `AdapterInterface` methods

| Method | Required | Returns | Notes |
|---|---|---|---|
| `get_settings()` | ✅ | `array` | Configuration array matching `bb_config.php` structure |
| `get_whitelist()` | ✅ | `array` | 5 sections: `[ip]`, `[useragent]`, `[url]`, `[asn]`, `[country]` |
| `get_email()` | ✅ | `string` | Admin email for block page contact |
| `get_relative_path()` | ✅ | `string` | Base path for the app (usually `/`) |
| `log_request()` | ✅ | `void` | Persist `Result` for audit trail |
| `get_table_schema()` | ✅ | `string\|array` | SQL `CREATE TABLE` (string for MySQL, array for SQLite multi-statement) |
| `query()` | ✅ | `bool` | Execute raw SQL (used for `install_once()`) |
| `increment_counter()` | ✅ | `int` | Atomic counter increment with window |
| `get_counter()` | ✅ | `int` | Read current counter value |
| `delete()` | ✅ | `bool` | Delete a cache key |
| `get_behavior_profile()` | ✅ | `?array` | Read profile by session ID |
| `save_behavior_profile()` | ✅ | `bool` | Persist profile with TTL |
| `add_to_set()` | ✅ | `bool` | Add to a set (e.g., JA3 tracker) |
| `get_set()` | ✅ | `array` | Read all members of a set |
| `get_geoip()` | ⚠️ if GeoIP enabled | `?array` | `[country, asn]` lookup |
| `verify_challenge()` | ⚠️ if challenges enabled | `bool` | Verify PoW/captcha response |
| `log()` | ⚠️ recommended | `void` | PSR-3 level logging |

### `CacheInterface` methods

| Method | Required | Returns | Notes |
|---|---|---|---|
| `get()` | ✅ | `mixed` | Read arbitrary cached value |
| `set()` | ✅ | `bool` | Write with TTL |
| `delete()` | ✅ | `bool` | Remove key |
| `increment_counter()` | ✅ | `int` | Atomic increment with window |
| `get_counter()` | ✅ | `int` | Read counter value |
| `get_set()` | ✅ | `array` | Read all set members |
| `add_to_set()` | ✅ | `bool` | Add to set with TTL |

---

## See Also

- [Porting Guide](./Porting-Guide) — overview of when you need an adapter vs out-of-the-box patterns
- [Configuration](./Configuration) — full settings reference
- [Bot Registry](./Bot-Registry) — extending the bot registry (Pattern 4 in this guide)
- [Installation](./Installation) — initial setup
- [Migration](./Migration) — 2.x → 3.0 migration guide
- [FAQ](./FAQ) — common questions
- [Troubleshooting](./Troubleshooting) — common issues
- [Understanding Error Codes](./Understanding-Error-Codes) — what `ResultCode` values mean
- [Dynamic IP Range Feeds](./Dynamic-IP-Range-Feeds) — keep IP ranges fresh

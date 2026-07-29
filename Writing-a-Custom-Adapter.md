# Writing a Custom Adapter

As of Bad Behaviour 3.0, the library relies on Dependency Injection to communicate with host platforms. To integrate Bad Behaviour into a new or unsupported framework, you need to write a custom Adapter by implementing `BadBehaviour\Core\Interfaces\AdapterInterface` (and optionally `BadBehaviour\Core\Interfaces\CacheInterface` for rate limiting / behavioral storage).

The Adapter handles:

1. Loading configuration from your platform's config file (`bb_config.php`)
2. Database logging of blocked requests
3. Whitelist lookups
4. Cache / counter storage (rate limits, behavioral profiles)
5. GeoIP lookups (optional)
6. Challenge verification (optional)
7. Email / contact info for the block page

## Step 1: Implement the interfaces

```php
<?php
namespace MyFramework\Integration;

use BadBehaviour\Core\Interfaces\AdapterInterface;
use BadBehaviour\Core\Interfaces\CacheInterface;
use BadBehaviour\Util\RequestPackage;
use BadBehaviour\Core\Result;

class MyFrameworkAdapter implements AdapterInterface, CacheInterface
{
    private $db;
    private string $cache_dir;
    private array $counters = [];
    private array $sets = [];

    public function __construct($db)
    {
        $this->db = $db;
        $this->cache_dir = sys_get_temp_dir() . '/myframework_badbehaviour/';
        @mkdir($this->cache_dir, 0755, true);
    }

    // =====================================================
    // CONFIGURATION
    // =====================================================

    public function get_settings(): array
    {
        // Load your platform's bb_config.php or equivalent
        $file = __DIR__ . '/../config/bb_config.php';
        if (!file_exists($file)) {
            return [];
        }
        return require $file;
    }

    public function get_whitelist(): array
    {
        $file = __DIR__ . '/../config/bb_whitelist.conf';
        return parse_ini_file($file, true, INI_SCANNER_TYPED) ?: [
            'ip'        => [],
            'useragent' => [],
            'url'       => [],
            'asn'       => [],
            'country'   => [],
        ];
    }

    public function get_email(): string
    {
        return 'admin@myframework.com';
    }

    public function get_relative_path(): string
    {
        return '/';
    }

    // =====================================================
    // DATABASE / LOGGING
    // =====================================================

    public function get_table_schema(string $table_name): string|array
    {
        // Return array of SQL statements (multi-statement for SQLite)
        return [
            "CREATE TABLE IF NOT EXISTS `{$table_name}` (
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
                KEY `idx_user_agent_hash` (`user_agent_hash`),
                KEY `idx_request_uri_hash` (`request_uri_hash`)
            ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;",
        ];
    }

    public function log_request(RequestPackage $package, Result $result): void
    {
        $settings = $this->get_settings();
        $table = $settings['log_table'] ?? 'bad_behaviour';

        $ip       = $this->escape($package->ip);
        $date     = gmdate('Y-m-d H:i:s');
        $method   = $this->escape($package->request_method);
        $uri      = $this->escape($package->request_uri);
        $uri_hash = substr(hash('sha1', $package->request_uri), 0, 40);
        $protocol = $this->escape($package->server_protocol);
        $ua       = $this->escape($package->user_agent);
        $ua_hash  = substr(hash('sha1', $package->user_agent), 0, 40);

        $headers = "$method $uri $protocol\n";
        foreach ($package->headers_mixed as $h => $v) {
            $headers .= "$h: $v\n";
        }
        $headers = $this->escape($headers);

        $status_code = $this->escape($result->code->value);
        $status_message = $this->escape($result->message);
        $support_key = $this->escape($result->support_key ?? '');
        $bot_category = $this->escape($result->metadata['bot_category'] ?? '');
        $bot_verified = ($result->metadata['bot_verified'] ?? false) ? 1 : 0;

        $ja3 = $this->escape($package->ja3 ?? '');
        $h2  = $this->escape($package->h2_settings ? substr(hash('sha256', $package->h2_settings), 0, 16) : '');
        $hdr = $this->escape(substr(hash('sha256', implode(',', array_keys($package->headers_mixed))), 0, 16));
        $asn = $this->escape($package->asn ?? '');
        $country = $this->escape($package->country ?? '');
        $time_ms = (int)($package->request_time * 1000);

        $sql = "INSERT INTO `{$table}`
            (`ip`,`date`,`request_method`,`request_uri`,`request_uri_hash`,`server_protocol`,
             `http_headers`,`user_agent`,`user_agent_hash`,`status_code`,`status_message`,
             `support_key`,`bot_category`,`bot_verified`,`ja3`,`h2_hash`,`header_order_hash`,
             `asn`,`country`,`request_time_ms`)
            VALUES
            ('$ip','$date','$method','$uri','$uri_hash','$protocol',
             '$headers','$ua','$ua_hash','$status_code','$status_message',
             '$support_key','$bot_category',$bot_verified,'$ja3','$h2','$hdr',
             '$asn','$country',$time_ms)";

        $this->db->query($sql);
    }

    public function query(string $sql): bool
    {
        try {
            $this->db->query($sql);
            return true;
        } catch (\Throwable $e) {
            error_log('[BadBehaviour] query failed: ' . $e->getMessage());
            return false;
        }
    }

    private function escape(string $s): string
    {
        return $this->db->real_escape_string($s);
    }

    // =====================================================
    // CACHE INTERFACE — rate limits + behavioral profiles
    // =====================================================

    public function get(string $key): mixed
    {
        $file = $this->cache_dir . md5($key) . '.json';
        if (!file_exists($file)) return null;
        $data = json_decode(file_get_contents($file), true);
        if (!$data || ($data['expires'] ?? 0) < time()) {
            @unlink($file);
            return null;
        }
        return $data['value'];
    }

    public function set(string $key, mixed $value, int $ttl): bool
    {
        $file = $this->cache_dir . md5($key) . '.json';
        return file_put_contents($file, json_encode([
            'value'   => $value,
            'expires' => time() + $ttl,
        ]), LOCK_EX) !== false;
    }

    public function delete(string $key): bool
    {
        return @unlink($this->cache_dir . md5($key) . '.json');
    }

    public function increment_counter(string $key, int $window): int
    {
        $now = time();
        $window_start = $now - $window;
        $counter_key = "counter:$key";

        $data = $this->get($counter_key) ?: ['count' => 0, 'window' => $window_start];
        if (($data['window'] ?? 0) < $window_start) {
            $data = ['count' => 0, 'window' => $window_start];
        }
        $data['count']++;
        $this->set($counter_key, $data, $window);
        return $data['count'];
    }

    public function get_counter(string $key): int
    {
        $data = $this->get("counter:$key");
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
        $set = $this->get($key) ?: [];
        $set[$value] = time() + $ttl;
        return $this->set($key, $set, $ttl);
    }

    public function get_set(string $key): array
    {
        $set = $this->get($key) ?: [];
        $now = time();
        $set = array_filter($set, fn($exp) => $exp > $now);
        $this->set($key, $set, 86400);
        return array_keys($set);
    }

    // =====================================================
    // GEOIP / CHALLENGE / LOGGING
    // =====================================================

    public function get_geoip(string $ip): ?array
    {
        // Integrate with MaxMind GeoIP2 PHP API here
        return null;
    }

    public function verify_challenge(string $response, string $remote_ip): bool
    {
        // Implement if using an external challenge provider (hCaptcha, reCAPTCHA, Turnstile)
        return false;
    }

    public function log(string $level, string $message, array $context = []): void
    {
        error_log("[BadBehaviour] [$level] $message " . json_encode($context));
    }
}
```

## Step 2: Instantiate and Run

Pass your newly created adapter to the main `BadBehaviour` class:

```php
use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Configuration;
use MyFramework\Integration\MyFrameworkAdapter;

$adapter = new MyFrameworkAdapter($frameworkDb);
$config = Configuration::from_array([], $adapter);
$bb = new BadBehaviour($config);

// Execute screening
$result = $bb->run();
if (!$result->is_allowed()) {
    $bb->handle_result($result);
}
```

The core library will now use your adapter to load settings, log blocks, check whitelists, store rate-limit counters, and persist behavioral profiles.

## Step 3: (Optional) Pass custom settings

If you want to override settings programmatically (e.g., based on per-tenant config):

```php
$config = Configuration::from_array([
    'strict' => true,
    'ai_crawlers' => [
        'allowed'          => ['GPTBot'],
        'block_unverified' => true,
        'strict'           => false,
    ],
], $adapter);
$bb = new BadBehaviour($config);
```

The defaults from `get_settings()` (which loads your `bb_config.php`) are merged with the array you pass — your overrides win.

## Reference: Minimal stubs

If your platform doesn't need full functionality (e.g., you're prototyping or want to disable features), minimal implementations:

```php
// CacheInterface — use APCu if available
public function get(string $key): mixed { return apcu_fetch($key); }
public function set(string $key, mixed $value, int $ttl): bool { return apcu_store($key, $value, $ttl); }
public function delete(string $key): bool { apcu_delete($key); return true; }
public function increment_counter(string $key, int $window): int {
    $count = (int)apcu_fetch($key) + 1;
    apcu_store($key, $count, $window);
    return $count;
}
public function get_counter(string $key): int { return (int)apcu_fetch($key); }
public function get_behavior_profile(string $s): ?array { return apcu_fetch("bb_behavior:$s"); }
public function save_behavior_profile(string $s, array $p, int $ttl): bool { return apcu_store("bb_behavior:$s", $p, $ttl); }
public function add_to_set(string $key, string $value, int $ttl): bool { /* ... */ return true; }
public function get_set(string $key): array { return []; }

// GeoIP — no-op
public function get_geoip(string $ip): ?array { return null; }

// Challenge — no-op (or integrate provider)
public function verify_challenge(string $response, string $ip): bool { return false; }

// Logging — error_log fallback
public function log(string $level, string $message, array $ctx = []): void {
    error_log("[BadBehaviour] [$level] $message " . json_encode($ctx));
}
```

For production-grade references, see `src/Adapter/GenericAdapter.php`, `src/Adapter/WackoWikiAdapter.php`, and `src/Adapter/MediaWikiAdapter.php`.
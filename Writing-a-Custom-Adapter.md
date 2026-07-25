# Writing a Custom Adapter

As of Bad Behaviour 3.0, the library relies on Dependency Injection to communicate with host platforms. To integrate Bad Behaviour into a new or unsupported framework, you need to write a custom Adapter by implementing the `BadBehaviour\Core\Interfaces\AdapterInterface`.

## Step 1: Create the Class

Create a class that implements the interface. The interface dictates how Bad Behaviour interacts with your host environment (database queries, escaping, getting configuration, etc).

```php
<?php
namespace MyFramework\Integration;

use BadBehaviour\Core\Interfaces\AdapterInterface;
use BadBehaviour\Util\RequestPackage;
use BadBehaviour\Core\Result;

class MyFrameworkAdapter implements AdapterInterface
{
    private $db;
    private array $settings = [];

    public function __construct($db)
    {
        $this->db = $db;
    }

    // Core Interface Methods
    public function get_date_string(): string
    {
        return gmdate('Y-m-d H:i:s');
    }

    public function get_affected_rows($result): int
    {
        return $this->db->affectedRows();
    }

    public function escape_string(string $string): string
    {
        return $this->db->real_escape_string($string);
    }

    public function get_num_rows($result): int
    {
        return $result->numRows();
    }

    public function query(string $query)
    {
        return $this->db->query($query);
    }

    public function get_rows($result): array
    {
        $rows = [];
        while ($row = $result->fetchAssoc()) {
            $rows[] = $row;
        }
        return $rows;
    }

    public function get_insert_sql(array $settings, array $package, string $key): string
    {
        $ip = $this->escape_string($package['ip']);
        $ua = $this->escape_string($package['user_agent']);
        $uri = $this->escape_string($package['request_uri']);
        $method = $this->escape_string($package['request_method']);
        $code = $this->escape_string($package['status_code'] ?? '');
        $message = $this->escape_string($package['status_message'] ?? '');
        $support = $this->escape_string($package['support_key'] ?? '');
        $bot_cat = $this->escape_string($package['metadata']['bot_category'] ?? '');
        $bot_ver = $package['metadata']['bot_verified'] ?? false ? 1 : 0;
        $ja3 = $this->escape_string($package['ja3'] ?? '');
        $h2 = $this->escape_string($package['h2_settings'] ? substr(hash('sha256', $package['h2_settings']), 0, 16) : '');
        $hdr = $this->escape_string(substr(hash('sha256', implode(',', array_keys($package['headers_mixed']))), 0, 16));
        $asn = $this->escape_string($package['asn'] ?? '');
        $country = $this->escape_string($package['country'] ?? '');
        $time_ms = (int)($package['request_time'] * 1000);

        return "INSERT INTO `{$settings['log_table']}` 
            (`ip`,`ua`,`uri`,`method`,`status_code`,`status_message`,`support_key`,
             `bot_category`,`bot_verified`,`ja3`,`h2_hash`,`header_order_hash`,`asn`,`country`,`request_time_ms`)
            VALUES ('$ip','$ua','$uri','$method','$code','$message','$support',
                    '$bot_cat',$bot_ver,'$ja3','$h2','$hdr','$asn','$country',$time_ms)";
    }

    public function get_email(): string
    {
        return 'admin@myframework.com';
    }

    public function read_whitelist(): array
    {
        return @parse_ini_file('config/bb_whitelist.ini', true) ?: [];
    }

    public function read_settings(): array
    {
        return [
            'log_table' => 'bad_behaviour',
            'display_stats' => false,
            'strict' => false,
            'verbose' => false,
            'logging' => true,
            'httpbl_key' => '',
            'httpbl_threat' => 25,
            'httpbl_maxage' => 30,
            'offsite_forms' => false,
            'reverse_proxy' => false,
            'reverse_proxy_header' => 'X-Forwarded-For',
            'reverse_proxy_addresses' => [],
        ];
    }

    public function write_settings(array $settings): bool
    {
        return false; // Implement if your framework saves settings dynamically
    }

    public function install(): void
    {
        // Run table creation logic here if not already handled by the framework
    }

    public function get_relative_path(): string
    {
        return '/';
    }

    public function get_table_structure(string $name): string
    {
        return "CREATE TABLE IF NOT EXISTS `$name` (
            `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
            `ip` VARBINARY(16) NOT NULL,
            `date` DATETIME NOT NULL,
            `method` VARCHAR(8) NOT NULL,
            `uri` VARCHAR(2048) NOT NULL,
            `ua` TEXT,
            `status_code` VARCHAR(50) NOT NULL,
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
            PRIMARY KEY (`id`),
            KEY `idx_ip` (`ip`),
            KEY `idx_status` (`status_code`),
            KEY `idx_date` (`date`),
            KEY `idx_bot` (`bot_category`, `bot_verified`)
        ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;";
    }

    // Extended Interface Methods (3.0)
    public function increment_counter(string $key, int $window): int
    {
        // Use Redis/Memcached/APCu for production
        $key = "bb_ratelimit:$key";
        $count = (int)($this->cache->get($key) ?? 0) + 1;
        $this->cache->set($key, $count, $window);
        return $count;
    }

    public function get_counter(string $key): int
    {
        return (int)($this->cache->get("bb_ratelimit:$key") ?? 0);
    }

    public function get_behavior_profile(string $session_id): ?array
    {
        return $this->cache->get("bb_behavior:$session_id");
    }

    public function save_behavior_profile(string $session_id, array $profile, int $ttl): bool
    {
        return $this->cache->set("bb_behavior:$session_id", $profile, $ttl);
    }

    public function add_to_set(string $key, string $value, int $ttl): bool
    {
        $set = $this->cache->get($key) ?? [];
        $set[$value] = time() + $ttl;
        return $this->cache->set($key, $set, $ttl);
    }

    public function get_set(string $key): array
    {
        $set = $this->cache->get($key) ?? [];
        $now = time();
        $set = array_filter($set, fn($exp) => $exp > $now);
        $this->cache->set($key, $set, 86400);
        return array_keys($set);
    }

    public function get_geoip(string $ip): ?array
    {
        // Integrate with MaxMind GeoIP2 PHP API
        return null;
    }

    public function verify_challenge(string $response, string $remote_ip): bool
    {
        // Implement if using external challenge provider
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

That's it! The core library will now use your adapter to log blocks, check whitelists, and format database interactions transparently.
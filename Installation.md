# Installation

Choose the platform you are using for specific installation instructions.

> **Tip:** If you're new to Bad Behaviour 3.0, start with the [[Configuration|Configuration]] → **Default profile** — it matches 2.x behavior exactly. After 1–2 weeks of monitoring, graduate to **Medium** by enabling the new detectors one at a time.

## Modern Installation via Composer (Recommended)

For modern frameworks (Laravel, Symfony, modern MediaWiki, custom PHP apps), Bad Behaviour 3.0 is completely Composer-ready.

### 1. Install the package via Composer

```bash
composer require badbehaviour/badbehaviour
```

### 2. Initialize the library using your preferred adapter:

**Generic Applications (Laravel, Symfony, Slim, Custom PHP):**
```php
require 'vendor/autoload.php';

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\GenericAdapter;
use BadBehaviour\Configuration;

$custom = [
    'strict' => true,
    'ai_crawlers' => [
        'allowed'          => ['GPTBot', 'ClaudeBot'],
        'block_unverified' => true,
        'strict'           => false,
    ],
];

$adapter = new GenericAdapter();
$config = Configuration::from_array($custom, $adapter);
$bb = new BadBehaviour($config);

$result = $bb->run();
if (!$result->is_allowed()) {
    $bb->handle_result($result);
}
```

**MediaWiki (e.g. `LocalSettings.php`):**
```php
require "$IP/vendor/autoload.php";

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\MediaWikiAdapter;
use BadBehaviour\Configuration;

$db = wfGetDB(DB_MASTER);
$adapter = new MediaWikiAdapter($db, $wgDBprefix, $wgEmergencyContact, $wgScript);
$config = Configuration::from_array([], $adapter);
$bb = new BadBehaviour($config);
$bb->run();
```

**WackoWiki:**
```php
require 'vendor/autoload.php';

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Adapter\WackoWikiAdapter;

$adapter = new WackoWikiAdapter($db);
$bb = BadBehaviour::withAdapter($adapter);

$result = $bb->run();
if (!$result->is_allowed()) {
    $bb->handle_result($result);
}
```

### Single Entry Point (Any PHP App)

For maximum simplicity, use the single entry point:

```php
require 'vendor/autoload.php';

// Optional environment variable overrides
$_ENV['BB_STRICT'] = 'true';
$_ENV['BB_ALLOWED_AI_CRAWLERS'] = 'GPTBot,ClaudeBot';

\BadBehaviour\Bootstrap::run();

// Or for middleware-style:
if (!\BadBehaviour\Bootstrap::check(['strict' => true])) {
    exit; // Blocked
}
```

### 3. Create your configuration

```bash
cp config/bb_config.example.php config/bb_config.php
# Edit config/bb_config.php — start with the Default profile
```

See [[Configuration|Configuration]] for full profile configs.

---

## Legacy Drop-In Installation

If you maintain an existing site and simply wish to upgrade from 2.x without refactoring your integration, the legacy entry points continue to function exactly as before. They now act as forwarding shims over the new OOP architecture internally.

1. Upload the `badbehaviour` directory to your project.
2. Include the legacy bootstrap file as you always have:
   * MediaWiki: `include( './extensions/Bad-Behaviour/bad-behaviour-mediawiki.php' );`
   * Generic: `require_once 'bad-behaviour-generic.php';`
   * WackoWiki: `require_once 'bad-behaviour-wackowiki.php';`

> **Note**: The legacy 2.x `settings.ini` format is no longer supported. If you have one, see [[Migration|Migration]] for the conversion to `bb_config.php`.
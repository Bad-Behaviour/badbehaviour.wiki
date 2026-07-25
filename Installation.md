# Installation

Choose the platform you are using for specific installation instructions.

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
use BadBehaviour\Core\Adapter\GenericAdapter;
use BadBehaviour\Configuration;

$custom = [
    'strict' => true,
    'allowed_ai_crawlers' => ['GPTBot', 'ClaudeBot'],
    'block_unverified_ai' => true,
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
use BadBehaviour\Core\Adapter\MediaWikiAdapter;

$db = wfGetDB(DB_MASTER);
$adapter = new MediaWikiAdapter($db, $wgDBprefix, $wgEmergencyContact, $wgScript);
$bb = new BadBehaviour($adapter);
$bb->run();
```

**WackoWiki:**
```php
require 'vendor/autoload.php';

use BadBehaviour\Core\BadBehaviour;
use BadBehaviour\Core\Adapter\WackoWikiAdapter;

$adapter = new WackoWikiAdapter($db);
$bb = new BadBehaviour($adapter);

if (!$bb->run()->is_allowed()) {
    exit;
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

---

## Legacy Drop-In Installation

If you maintain an existing site and simply wish to upgrade from 2.x without refactoring your integration, the legacy entry points continue to function exactly as before. They now act as forwarding shims over the new OOP architecture internally.

1. Upload the `badbehaviour` directory to your project.
2. Include the legacy bootstrap file as you always have:
   * MediaWiki: `include( './extensions/Bad-Behaviour/bad-behaviour-mediawiki.php' );`
   * Generic: `require_once 'bad-behaviour-generic.php';`
   * WackoWiki: `require_once 'bad-behaviour-wackowiki.php';`
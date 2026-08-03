# Migration & Upgrade Guide: Bad Behaviour 2.x → 3.0

This guide covers **migrating** from 2.x and **upgrading** within the 3.x series.

For full technical detail (SQL migrations, hex → enum mapping tables, point-release notes), see the repo's [`UPGRADE.md`](https://github.com/Bad-Behaviour/badbehaviour/blob/master/docs/UPGRADE.md).

---

## TL;DR for 2.x users

If you have an existing 2.x installation:

1. **Backup** `settings.ini` (or `bb_settings.conf`) and your database
2. **Run composer update** (or replace `badbehaviour/` directory)
3. **Run the database migration** (see repo `UPGRADE.md` for MySQL/SQLite SQL)
4. **Create `config/bb_config.php`** from the [Default configuration profile](./Configuration#configuration-profiles-recommended-starting-point) — translate your old INI keys per the [conversion table](https://github.com/Bad-Behaviour/badbehaviour/blob/master/docs/UPGRADE.md#breaking-changes) below
5. **Test** — the new defaults match 2.x behavior exactly, so most sites need no further changes
6. **Deploy** — monitor for one week, then graduate to [Medium profile](./Configuration#profile-medium-production-grade-monitored) by enabling new detectors one at a time
7. **(Optional) Drop `config/bb_registry.php`** to pick a smaller preset (`minimal`), exclude categories (e.g. `seo_crawler`), drop specific bots (`petal`), or add internal bots via `additions`. See [Custom Registries](./Custom-Registries). Skip this step if the shipped full registry works for you.

---

## Breaking Changes

### 1. Configuration Format (INI → PHP array)

The flat INI file (`settings.ini`) is replaced by a typed PHP array returned by `config/bb_config.php`.

**Before (2.x):**
```ini
; settings.ini
httpbl_key = "abc123"
strict = 1
```

**After (3.0):**
```php
<?php
// config/bb_config.php
return [
    'httpbl' => ['key' => 'abc123'],
    'strict' => true,
];
```

See [Configuration](./Configuration#migration-from-2x) for the full conversion table.

### 2. Entry Points

- **Old**: multiple procedural bootstrap files (`bad-behaviour-generic.php`, etc.)
- **New**: single `BadBehaviour::withAdapter($adapter)` constructor; legacy files still work as shims

### 3. Result Codes

Hex strings (`'17f4e8c8'`) replaced with semantic `ResultCode` enum. See [[Understanding Error Codes|Understanding-Error-Codes]] for the mapping table.

### 4. Adapter Interface

Expanded from ~14 methods to 18 (now includes `CacheInterface` methods for rate limiting / behavioral storage). See [[Writing a Custom Adapter|Writing-a-Custom-Adapter]].

### 5. Database Schema

New columns required: `bot_category`, `ja3`, `h2_hash`, `header_order_hash`, `asn`, `country`, `request_time_ms`. See repo `UPGRADE.md` for the exact SQL (MySQL + SQLite).

---

## What's New

### Pluggable Bot Registry
The static `Registry` class is replaced with a proper `RegistryInterface` hierarchy. Operators can now drop a `config/bb_registry.php` to pick a preset (`full` / `minimal` / `verified-only` / `no-ai` / `no-seo` / `eu-only` / `human-only` / `custom`), exclude categories, drop specific bots, or add custom bots without touching code. See [Custom Registries](./Custom-Registries). The shipped `DefaultRegistry` still ships ~100 bots across 11 populated categories — fully backward-compatible with previous 3.0 deployments that didn't have a `bb_registry.php`.

### AI Crawler Control
Verified IP+DNS check for GPTBot, ClaudeBot, Google-Extended, PerplexityBot, etc.

### Client Hints Validation (NEW)
Catches spoofed UAs from Chromium 89+ browsers via `Sec-CH-UA` cross-check.

### Agentic Behavior Detection (NEW)
Detects AI agents (Brave Leo, ChatGPT operator, etc.) that mimic human browsing.

### Dynamic IP Range Feeds (NEW, experimental)
Cron-driven fetches from Google, Bing, OpenAI, Anthropic, Apple, Perplexity, Cloudflare. Known issues: caching boundaries, cold-start latency. See [Configuration](./Configuration#enabler_dynamic_ip_ranges-experimental).

### Custom Rules `action: 'log'`
Audit permitted bots/search engines without changing their behavior. See [Configuration → Custom Rules](./Configuration#custom-rules-custom_rules).

### Block Page Customization
`show_contact_info` and `show_detailed_block_page` flags.

### Structured Logging
JSON-ready semantic result codes for SIEM integration.

---

## Configuration Profiles (Pick a Starting Point)

| | Default | Medium | Strict |
|---|---|---|---|
| Best for | 2.x migration, shared hosting, public CMS | Production sites with monitoring | Internal APIs, paid content |
| FP risk | 🟢 Minimal | 🟡 Low | 🔴 High |
| New 3.0 features | All off | Gradual rollout per week | All on |

See [Configuration → Configuration Profiles](./Configuration#configuration-profiles-recommended-starting-point) for full profiles with configs and compatibility matrix.

---

## Legacy Compatibility

Bad Behaviour 3.0 defaults match 2.x behavior exactly. **All new detection features are disabled by default.** If you don't change anything beyond creating `bb_config.php`, your site behaves identically to 2.x.

Legacy entry points (`bad-behaviour-wackowiki.php`, etc.) work unchanged as shims.

---

## Point Release Upgrades (3.x → 3.x+1)

- **Patch releases** (3.0.x): bug fixes, no config changes required
- **Minor releases** (3.x.0): new optional detectors / feed sources, opt-in only
- **Major releases** (x.0.0): breaking config or interface changes

Always review `CHANGELOG.md` before upgrading minor versions.

---

## See Also

- [Configuration](Configuration) — full reference + profiles
- [Installation](Installation) — install steps
- [Troubleshooting](Troubleshooting) — common upgrade issues
- [FAQ](FAQ) — frequently asked questions
- Repo: [UPGRADE.md](https://github.com/Bad-Behaviour/badbehaviour/blob/master/docs/UPGRADE.md) — full technical detail
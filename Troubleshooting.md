# Troubleshooting

**Q: I received a PHP Fatal Error when I installed Bad Behaviour and now my site doesn't work at all! Or, I got the "white screen of death"!**

A: This occurs when one or more of Bad Behaviour's files was not uploaded completely or was corrupted during (or after) upload. If you're using FTP, be sure to set your FTP client to upload files with the extensions .php and .ini in ASCII mode. If this doesn't help, try uploading with a different FTP client, or use SFTP.

If you are using Composer, ensure your autoloader is up to date by running `composer dump-autoload`.

If you still get a fatal error, make a copy of the error message (if you get the white screen of death, the error message is logged on the server; ask your web host for a copy) and then open a bug report on [GitHub](https://github.com/Bad-Behaviour/badbehaviour/issues).

---

**Q: I upgraded to 3.0 and my custom settings are no longer being applied!**

A: As of 3.0, configuration format changed from INI to a **PHP array** in `config/bb_config.php`. The old `settings.ini` format is no longer supported. See [Migration.md](Migration.md) for the conversion guide, and [Configuration.md](Configuration.md) for the new format.

---

**Q: I upgraded to 3.0 and my custom `bb2_read_settings()` function is no longer being called!**

A: As of 3.0, global function overrides for settings and database hooks have been deprecated in favor of the OOP `AdapterInterface`. To restore custom behavior, you must implement `AdapterInterface` and pass your custom adapter to the `BadBehaviour` constructor. See the [[Writing a Custom Adapter|Writing-a-Custom-Adapter]] guide.

---

**Q: Bad Behaviour is blocking my CLI scripts or Cron jobs!**

A: By design, `BadBehaviour::run()` automatically short-circuits and returns if `php_sapi_name() === 'cli'`. If your cron job is triggering HTTP requests to your web server (e.g., via `curl`), ensure your cron script sends a legitimate User-Agent string and `Accept` headers so it does not trigger the HTTP fingerprinting rules.

For the IP-range feed cron (`bin/update-ip-ranges.php`), Bad Behaviour never inspects that traffic — it runs as a CLI script and only writes to its own cache.

---

**Q: Bad Behaviour is blocking legitimate users!**

A: First, check the error code on the 403 page (e.g., `blocked.fingerprint`, `blocked.malicious_ua`, `blocked.behavioral`). Common causes:

- **Fingerprint blocks** (`blocked.fingerprint`) — user has unusual browser configuration or privacy extensions
- **Behavioral blocks** (`blocked.behavioral`) — user is making requests too quickly, or `enable_agentic_detection` is misclassifying a power user
- **BotDetector blocks** (`blocked.bot`) — user's ISP IP range is shared with known bots
- **Client Hints blocks** (`blocked.fingerprint`) — user is on an old Chromium browser (< 89) or using an Electron app

**Solutions:**

1. Add user's IP to whitelist in `config/bb_whitelist.conf`
2. Adjust `strict` mode to `false`
3. Disable specific detectors in `bb_config.php` (e.g., `enable_client_hints_validation = false`)
4. Add user's ASN or country to whitelist
5. For Electron apps (Slack, VS Code, Discord), whitelist via UA pattern:
   ```ini
   ; config/bb_whitelist.conf
   [useragent]
   electron_apps = "^Mozilla/.*Electron/.*Chrome/[\\d.]+$"
   ```

See [Configuration.md → Compatibility Matrix](Configuration.md#compatibility-matrix) for what breaks at each profile level.

---

**Q: Bad Behaviour isn't blocking known spam!**

A: Check the following:

1. Is `logging` enabled in config?
2. Is `logging` actually writing to database (check permissions)?
3. Enable `verbose` temporarily to see what's being allowed
4. Check if attacker IP is whitelisted
5. Report on [GitHub Issues](https://github.com/Bad-Behaviour/badbehaviour/issues) with verbose log

---

**Q: Challenge system not working!**

A: Ensure:

1. `'challenge' => ['enabled' => true]` in `bb_config.php`
2. `'challenge' => ['provider' => '...']` is set correctly (`builtin`, `hcaptcha`, `recaptcha`, `turnstile`)
3. Site/secret keys are valid for external providers
4. `'challenge' => ['secret_key' => '...']` is set for external providers

---

**Q: Reverse proxy not working — real IPs not detected!**

A: Ensure:

1. `'reverse_proxy' => ['enabled' => true]` in `bb_config.php`
2. `'reverse_proxy' => ['header' => '...']` matches your proxy's header (e.g., `CF-Connecting-IP` for Cloudflare)
3. `'reverse_proxy' => ['addresses' => [...]]` includes all proxy CIDR ranges
4. Proxy is actually sending the header (check with `phpinfo()`)

> ⚠️ **Never enable `enabled=true` without `addresses[]`** — allows IP spoofing.

---

**Q: Client Hints validation is blocking Electron apps (Slack, VS Code, Discord)!**

A: This is expected. Electron apps spoof Chrome UA but don't send `Sec-CH-UA` headers. Two options:

1. **Whitelist** (recommended):
   ```ini
   ; config/bb_whitelist.conf
   [useragent]
   electron_apps = "^Mozilla/.*Electron/.*Chrome/[\\d.]+$"
   ```
2. **Disable** Client Hints validation:
   ```php
   // config/bb_config.php
   'enable_client_hints_validation' => false,
   ```

---

**Q: Agentic detection is blocking power users / SPA navigation!**

A: Agentic detection has three pattern checks (think-then-fetch, non-linear navigation, precision targeting). False positives are common with:

- Single-page apps that fetch JSON from many endpoints
- Power users with rapid tab-switching
- Automated testing tools

**Solutions:**

1. Reduce sensitivity by enabling selectively (consider rolling out after 1–2 weeks of monitoring)
2. Use `custom_rules` with `action: 'allow'` for known internal IPs that need unrestricted access
3. Disable if FPs persist:
   ```php
   'enable_agentic_detection' => false,
   ```

---

**Q: Dynamic IP ranges are stale!**

A: The `enable_dynamic_ip_ranges` feature requires the cron script to run regularly:

```bash
0 */6 * * * php /path/to/badbehaviour/bin/update-ip-ranges.php
```

Verify the cron is running:

```bash
# Check cache directory for fresh data
ls -la /var/cache/wackowiki/badbehaviour/
# Look for: bb:ip_ranges:merged (or similar) updated within 24h
```

The feature is currently **experimental** — caching across multi-server deployments and cold-start latency are known issues. See [Configuration.md → enable_dynamic_ip_ranges](Configuration.md#enabler_dynamic_ip_ranges-experimental).

---

**Q: Database errors / Table doesn't exist!**

A: Run the installer:

```php
$bb = new BadBehaviour($config);
$bb->install(); // Creates tables
```

Or manually run the schema from `$adapter->get_table_schema($table_name)`.

For SQLite vs MySQL, the schema is generated by the adapter — make sure you're using the correct adapter for your database.

---

**Q: Performance is slow!**

A:

1. Disable `verbose` logging
2. Add static extensions/paths to skip in `bb_config.php`:
   ```php
   'performance' => [
       'skip_extensions' => ['css', 'js', 'png', 'jpg', 'jpeg', 'gif', 'ico', 'svg', 'woff', 'woff2'],
       'skip_paths'      => ['/static/', '/assets/'],
   ],
   ```
3. Ensure database indexes exist on log table (`status_code`, `user_agent_hash`, `request_uri_hash`)
4. Use Redis/Memcached for rate limiting cache (implement in your custom adapter)
5. Disable `strict` mode if not needed
6. Make sure `enable_dynamic_ip_ranges` cron is running so request-path isn't fetching feeds
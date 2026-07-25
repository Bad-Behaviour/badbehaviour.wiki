# Troubleshooting

**Q: I received a PHP Fatal Error when I installed Bad Behaviour and now my site doesn't work at all! Or, I got the "white screen of death"!**

A: This occurs when one or more of Bad Behaviour's files was not uploaded completely or was corrupted during (or after) upload. If you're using FTP, be sure to set your FTP client to upload files with the extensions .php and .ini in ASCII mode. If this doesn't help, try uploading with a different FTP client, or use SFTP.

If you are using Composer, ensure your autoloader is up to date by running `composer dump-autoload`.

If you still get a fatal error, make a copy of the error message (if you get the white screen of death, the error message is logged on the server; ask your web host for a copy) and then open a bug report on [GitHub](https://github.com/Bad-Behaviour/badbehaviour).

---

**Q: I upgraded to 3.0 and my custom settings are no longer being applied!**

A: As of 3.0, configuration format changed from flat INI to structured INI with sections. See [Configuration.md](Configuration.md) for the new format. The old flat `settings.ini` format is no longer supported.

---

**Q: I upgraded to 3.0 and my custom `bb2_read_settings()` function is no longer being called!**

A: As of 3.0, global function overrides for settings and database hooks have been deprecated in favor of the OOP `HostAdapterInterface` (now `AdapterInterface`). To restore custom behavior, you must implement `AdapterInterface` and pass your custom adapter to the `BadBehaviour` constructor. See the [[Writing a Custom Adapter|Writing-a-Custom-Adapter]] guide.

---

**Q: Bad Behaviour is blocking my CLI scripts or Cron jobs!**

A: By design, `BadBehaviour::run()` automatically short-circuits and returns if `php_sapi_name() === 'cli'`. If your cron job is triggering HTTP requests to your web server (e.g., via `curl`), ensure your cron script sends a legitimate User-Agent string and `Accept` headers so it does not trigger the HTTP fingerprinting rules.

---

**Q: Bad Behaviour is blocking legitimate users!**

A: First, check the error code on the 403 page (e.g., `blocked.fingerprint`, `blocked.malicious_ua`). Common causes:
- **Fingerprint blocks**: User has unusual browser configuration or privacy extensions
- **Behavioral blocks**: User is making requests too quickly
- **BotDetector blocks**: User's ISP IP range is shared with known bots

Solutions:
1. Add user's IP to whitelist in `whitelist.ini`
2. Adjust `strict` mode to `false`
3. Disable specific detectors in config
4. Add user's ASN or country to whitelist

---

**Q: Bad Behaviour isn't blocking known spam!**

A: Check the following:
1. Is `logging` enabled in config?
2. Is `logging` actually writing to database (check permissions)?
3. Enable `verbose` temporarily to see what's being allowed
4. Check if attacker IP is whitelisted
4. Report on [GitHub Issues](https://github.com/Bad-Behaviour/badbehaviour/issues) with verbose log

---

**Q: Challenge system not working!**

A: Ensure:
1. `challenge_enabled = true` in config
2. `challenge_provider` is set correctly (`builtin`, `hcaptcha`, `recaptcha`, `turnstile`)
3. Site/secret keys are valid for external providers
3. `challenge_secret_key` is set for external providers

---

**Q: Reverse proxy not working - real IPs not detected!**

A: Ensure:
1. `reverse_proxy.enabled = true`
2. `reverse_proxy.header` matches your proxy's header (e.g., `CF-Connecting-IP` for Cloudflare)
3. `reverse_proxy.addresses` includes all proxy CIDR ranges
4. Proxy is actually sending the header (check with `phpinfo()`)

---

**Q: Database errors / Table doesn't exist!**

A: Run the installer:
```php
$bb = new BadBehaviour($config);
$bb->install(); // Creates tables
```
Or manually run the schema from `$adapter->get_table_schema($table_name)`.

---

**Q: Performance is slow!**

A: 
1. Disable `verbose` logging
2. Add static extensions/paths to skip in config
3. Ensure database indexes exist on log table
4. Use Redis/Memcached for rate limiting cache (implement in adapter)
5. Disable `strict` mode if not needed

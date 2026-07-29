# Understanding Error Codes

When Bad Behaviour blocks a request, it generates a semantic result code (e.g., `blocked.malicious_ua`, `blocked.ai_crawler`). This code is logged in your database and displayed to the blocked user on the 403 error page (when `show_detailed_block_page = true`).

This code corresponds to a specific detector that was triggered. Below is a list of the common result codes and their meaning to help you troubleshoot why an IP was banned.

## Result Codes (3.0)

### Bot Detection
| Code | HTTP | Description |
|------|------|-------------|
| `blocked.bot` | 403 | Known bot blocked (generic — search/SEO/social/archive/monitoring) |
| `blocked.ai_crawler` | 403 | AI crawler blocked (GPTBot, ClaudeBot, etc.) |
| `blocked.seo_crawler` | 403 | SEO crawler blocked (Semrush, Ahrefs, MJ12bot, etc.) |

### Attack Detection
| Code | HTTP | Description |
|------|------|-------------|
| `blocked.malicious_ua` | 403 | Malicious User-Agent (sqlmap, nikto, headless Chrome, empty UA, etc.) |
| `blocked.attack_pattern` | 403 | Attack payload in URL/form body (SQLi, XSS, path traversal, Log4Shell, command injection) |

### Reputation
| Code | HTTP | Description |
|------|------|-------------|
| `blocked.dnsbl` | 403 | DNSBL match (Spamhaus, SpamCop) |
| `blocked.httpbl` | 403 | http:BL match (Project Honey Pot) |
| `blocked.geoip` | 403 | Country/ASN blocked |

### Behavioral
| Code | HTTP | Description |
|------|------|-------------|
| `blocked.behavioral` | 403 | Behavioral anomaly (rapid requests, rotating UA, enumeration, missing headers, **agentic patterns** if `enable_agentic_detection` is on) |
| `blocked.rate_limit` | 429 | Rate limit exceeded |
| `blocked.custom_rule` | 403 | Custom rule match (`custom_rules[]`) |

### Fingerprinting
| Code | HTTP | Description |
|------|------|-------------|
| `blocked.fingerprint` | 403 | Known bad JA3/H2/header order fingerprint, OR Client Hints mismatch (if `enable_client_hints_validation` is on) |

### Challenge
| Code | HTTP | Description |
|------|------|-------------|
| `challenge.required` | 403 | Challenge required (request issued a challenge) |
| `challenge.failed` | 403 | Challenge failed (user failed the PoW/captcha) |

### Errors
| Code | HTTP | Description |
|------|------|-------------|
| `error.internal` | 500 | Internal error (unexpected exception) |
| `error.configuration` | 500 | Configuration error (missing/invalid `bb_config.php`) |

### Allowed
| Code | HTTP | Description |
|------|------|-------------|
| `allowed` | 200 | Request permitted |

---

## Legacy Error Codes (2.x) — Migration Reference

If you're migrating from 2.x, here's the mapping (2.x used hex codes; 3.0 uses semantic strings):

| 2.x Hex | 3.0 Code | Description |
|---------|----------|-------------|
| `00000000` | `allowed` | Request allowed |
| `17f4e8c8` | `blocked.malicious_ua` | User-Agent on blacklist |
| `96c0bd29` | `blocked.attack_pattern` | URL attack pattern |
| `136673cd` | `blocked.dnsbl` | External DNSBL match |
| `17566707` | `blocked.behavioral` | Missing Accept header / browser header check failed |
| `a1084bad` | `blocked.malicious_ua` | Invalid MSIE Windows version |
| `2b90f772` | `blocked.malicious_ua` | Connection: TE with MSIE |
| `939a6fbb` | `blocked.malicious_ua` | Banned proxy |
| `cd361abb` | `blocked.behavioral` | Offsite form POST |
| `dfd9b1ad` | `blocked.attack_pattern` | JS/SQL injection in body |
| `f9f2b8b9` | `blocked.malicious_ua` | Empty User-Agent |
| `7ad04a8a` | `blocked.malicious_ua` | Prohibited Range header |
| `f1182195` | `blocked.bot` | Fake Googlebot |
| `71436a15` | `blocked.bot` | Fake Yahoo bot |
| `e4de0453` | `blocked.bot` | Fake MSNBot |
| `e87553e1` | `blocked.malicious_ua` | Hardcoded spammer |

For the complete mapping table, see [Migration.md](Migration.md) and `src/Core/ResultCode.php` (each enum case has the canonical `->value` string).

---

If a legitimate user is blocked and gives you a code, look it up here to explain which detector flagged their request and how to whitelist or adjust config.

## Block Page Display

When a request is blocked, the 403 page shows:

- **Always**: a support key (e.g., `abc-1234-def0`)
- **When `show_detailed_block_page = true`**: the reason message (e.g., "Malicious User-Agent: sqlmap")
- **When `show_contact_info = true`** *(requires detailed)*: the admin email contact line

Example detailed block page:

> **Access Denied**
>
> We're sorry, but we could not fulfill your request for `/comment`.
>
> **Reason:** Bot blocked: AhrefsBot
>
> Your technical support key is: **abc-1234-def0**
>
> If you are unable to fix the problem yourself, please contact admin@example.com and provide the technical support key shown above.
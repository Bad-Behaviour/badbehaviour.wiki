# Understanding Error Codes

When Bad Behaviour blocks a request, it generates a semantic result code (e.g., `blocked.malicious_ua`, `blocked.ai_crawler`). This code is logged in your database and displayed to the blocked user on the 403 error page.

This code corresponds to a specific detector that was triggered. Below is a list of the common result codes and their meaning to help you troubleshoot why an IP was banned.

## Result Codes

### Bot Detection
| Code | HTTP | Description |
|------|------|-------------|
| `blocked.bot` | 403 | Known bot blocked (generic) |
| `blocked.ai_crawler` | 403 | AI crawler blocked (GPTBot, ClaudeBot, etc.) |
| `blocked.seo_crawler` | 403 | SEO crawler blocked (Semrush, Ahrefs, etc.) |
| `blocked.search_engine` | 403 | Unverified search engine blocked |

### Attack Detection
| Code | HTTP | Description |
|------|------|-------------|
| `blocked.malicious_ua` | 403 | Malicious User-Agent (sqlmap, nikto, headless Chrome, etc.) |
| `blocked.attack_pattern` | 403 | Attack payload in URL/body (SQLi, XSS, path traversal, etc.) |
| `blocked.malicious_ua` | 403 | Log4Shell, Spring4Shell, command injection payloads |

### Reputation / Reputation
| Code | HTTP | Description |
|------|------|-------------|
| `blocked.dnsbl` | 403 | DNSBL match (Spamhaus, SpamCop) |
| `blocked.httpbl` | 403 | http:BL match (Project Honey Pot) |
| `blocked.geoip` | 403 | Country/ASN blocked |

### Behavioral
| Code | HTTP | Description |
|------|------|-------------|
| `blocked.behavioral` | 403 | Behavioral anomaly (rapid requests, rotating UA, enumeration) |
| `blocked.rate_limit` | 429 | Rate limit exceeded |
| `blocked.custom_rule` | 403 | Custom rule match |

### Fingerprinting
| Code | HTTP | Description |
|------|------|-------------|
| `blocked.fingerprint` | 403 | Known bad JA3/H2/header order fingerprint |

### Challenge
| Code | HTTP | Description |
|------|------|-------------|
| `challenge.required` | 403 | Challenge required |
| `challenge.failed` | 403 | Challenge failed |

### Errors
| Code | HTTP | Description |
|------|------|-------------|
| `error.internal` | 500 | Internal error |
| `error.configuration` | 500 | Configuration error |

---

## Legacy Error Codes (2.x)

If you're migrating from 2.x, here's the mapping:

| 2.x Hex | 3.0 Code | Description |
|---------|----------|-------------|
| `17f4e8c8` | `blocked.malicious_ua` | User-Agent on blacklist |
| `96c0bd29` | `blocked.attack_pattern` | URL attack pattern |
| `136673cd` | `blocked.dnsbl` | External blacklist |
| `17566707` | `blocked.behavioral` | Missing Accept header |
| `a1084bad` | `blocked.malicious_ua` | Invalid MSIE Windows version |
| `2b90f772` | `blocked.malicious_ua` | Connection: TE with MSIE |
| `939a6fbb` | `blocked.malicious_ua` | Banned proxy |
| `cd361abb` | `blocked.behavioral` | Offsite form POST |
| `dfd9b1ad` | `blocked.attack_pattern` | JS/SQL injection |
| `f9f2b8b9` | `blocked.malicious_ua` | Empty User-Agent |
| `7ad04a8a` | `blocked.malicious_ua` | Prohibited Range header |
| `f1182195` | `blocked.bot` | Fake Googlebot |
| `71436a15` | `blocked.bot` | Fake Yahoo bot |
| `e4de0453` | `blocked.bot` | Fake MSNBot |
| `e87553e1` | `blocked.malicious_ua` | Hardcoded spammer |

---

If a legitimate user is blocked and gives you a code, you can look it up here to explain to them what part of their browser, proxy, or firewall is misconfigured.

# Frequently Asked Questions

## Q: I have been blocked by Bad Behaviour! What do I do?

A: In rare circumstances, Bad Behaviour may block actual human visitors. Bad Behaviour was designed to target robots, not people. If this happens, the profile presented by your browser matched that seen from actual malicious bots. In some cases, this is caused by over-aggressive personal firewall/browser privacy software. In other cases, this is caused by improperly configured Web proxy server software.

First, make a note of the technical support key and e-mail address shown on the error page. Then click the link to "fix it yourself" for suggestions on how you may be able to resolve the problem.

If you continue to have trouble, contact the e-mail address on the error page and be sure to provide the technical support key. This will allow the site administrator to tell you what you need to do to resolve the problem.

## Q: Will Bad Behaviour cause my site to load more slowly?

A: Maybe by a few milliseconds, but you won't notice it. Bad Behaviour has been split into several PHP files so that only the particular checks needed to analyze a given HTTP request are loaded (lazy loading). This speeds up execution time over the usual approach of putting everything in a single PHP file. Bad Behaviour has been tested on high-traffic (100,000+ pageviews per day) sites where any slowdown would be noticed immediately, and passed these tests with flying colors.

## Q: Will Bad Behaviour reduce my site's bandwidth usage?

A: Absolutely! This is one of the reasons for Bad Behaviour's existence. By preventing spambots and other malicious bots from ever accessing any of your pages, your bandwidth usage and server load will drop significantly. How much depends on how many malicious bots visit your site regularly. On higher traffic sites which pay a premium for bandwidth or CPU time, this may well decrease your web hosting bill.

## Q: Does Bad Behaviour block search engines such as Google?

A: No. Bad Behaviour permits search engines which respect [robots.txt](https://www.robotstxt.org/) and do not make excessive numbers of requests within a short time period. Google, Bing, Yandex, DuckDuckGo, Brave Search, Kagi, and most other search engine crawlers do not trigger Bad Behaviour. If you notice that a search engine crawler has been banned by Bad Behaviour, you can be certain that it was wasting your resources, not obeying robots.txt, or both.

## Q: Does Bad Behaviour block AI crawlers?

A: By default, Bad Behaviour 3.0 challenges unverified AI crawlers (GPTBot, ClaudeBot, Google-Extended, PerplexityBot, etc.). You can configure which AI crawlers to allow in `settings.ini`:

```ini
[ai_crawlers]
allowed[] = "GPTBot"
allowed[] = "ClaudeBot"
block_unverified_ai = true
```

Verified AI crawlers (those that pass DNS/IP verification) not in the allow list will receive a challenge by default, or be blocked if `strict_ai = true`.

## Q: A spammer got past Bad Behaviour! What now?

A: Bad Behaviour targets robots which leave spam on blogs, forums, and other PHP-based software. If a spambot was able to post successfully, please check the following first.

Is Bad Behaviour properly installed and enabled? Many reports of spammers getting past Bad Behaviour turn out to be cases where Bad Behaviour had been disabled or not installed properly.

If the above did not solve your problem, then please enable verbose logging, wait for the spammer to post once more, and then copy the Bad Behaviour verbose log entries matching the spammer's IP address. Please report this on [GitHub Issues](https://github.com/Bad-Behaviour/badbehaviour/issues) along with the log entry details.

## Q: I don't use WordPress or MediaWiki; can I still use Bad Behaviour?

A: Yes! As part of Bad Behaviour's modular 3.0 design, we have provided a `GenericAdapter` out of the box, and a simple `BadBehaviour\Core\Interfaces\AdapterInterface` that allows you to easily port Bad Behaviour to virtually any PHP-based blog, forum, wiki or CMS. Check out the [[Writing a Custom Adapter|Writing-a-Custom-Adapter]] guide for instructions.

## Q: Does Bad Behaviour work with Cloudflare?

A: Yes! Enable reverse proxy mode and set the header to `CF-Connecting-IP`:

```ini
[reverse_proxy]
enabled = true
header = "CF-Connecting-IP"
addresses[] = "173.245.48.0/20"
addresses[] = "103.21.244.0/22"
; ... add all Cloudflare IP ranges
```

## Q: Does Bad Behaviour block legitimate users with VPNs?

A: Bad Behaviour does not block based on VPN usage alone. However, if a VPN IP address is listed on a DNSBL (Spamhaus, SpamCop) or has a high http:BL threat score, it may be blocked. You can whitelist specific IP ranges or ASNs in `whitelist.ini`.

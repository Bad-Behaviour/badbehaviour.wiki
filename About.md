# About Bad Behaviour

## Features and Benefits

Bad Behaviour prevents spammers from ever delivering their junk, and in many cases, from ever reading your site in the first place. It protects your blog, forum, guestbook, wiki, or content management system from link spam, malicious bots, AI scrapers, and automated attacks.

Bad Behaviour runs before your software on each request to your Web site, so if a spam bot does visit, it receives nothing, and your software never runs. This reduces the amount of server CPU time, database activity and bandwidth spent on processing robots which are just harvesting your site and delivering junk.

Bad Behaviour rejects malicious bots outright, sending an appropriate 4xx error code. This lets you filter them out of your server's logs when you do log analysis, making them cleaner and more accurate and giving you better insight into the human beings visiting your site, rather than the spammers.

Bad Behaviour is fully compatible with reverse proxies, HTTP accelerators, load balancers and content distribution networks. It is fully Section 508/WAI compliant. And it stores personally identifying information for a maximum of seven days, (it is usually not stored at all) making it compatible with virtually any corporate or government privacy requirements.

As of version 3.0, Bad Behaviour is a platform-independent Composer package that uses Adapters to integrate with a given software package (MediaWiki, WordPress, WackoWiki, Laravel, Symfony, etc.). This lets Bad Behaviour run on a very wide variety of Web applications, including personalized custom scripts you may have written.

### New in 3.0

3.0 closes three modern detection gaps:

| Gap | Solution |
|-----|----------|
| Spoofed UA + missing Client Hints | `ClientHintsDetector` — cross-validates `User-Agent` against `Sec-CH-UA`, platform, mobile, full version |
| Stale IP ranges | `IpFeedInterface` + `FeedRegistry` — pulls fresh ranges from Google, Bing, OpenAI, Anthropic, Apple, Perplexity, Cloudflare (**experimental**, cron-driven) |
| AI agents mimicking humans | `AgenticBehaviorDetector` — detects think-then-fetch bursts, non-linear navigation, precision targeting |

All three are **opt-in** and **off by default** — Bad Behaviour 3.0 matches 2.x behavior out of the box.

## How it Works

Bad Behaviour manages to block nearly all malicious traffic without ever looking at the attack payload. While it might be useful to do so, for performance reasons, Bad Behaviour does not analyze received attack payloads for content. Instead, Bad Behaviour pioneered an HTTP fingerprinting approach. Instead of looking at the attack, we look at the attacker. Bad Behaviour analyzes the HTTP headers, TLS fingerprint (JA3), HTTP/2 settings, header ordering, IP address, behavioral patterns, and other metadata regarding the request to determine if it is malicious or malicious.

This approach has proved "shockingly effective." After all, malicious bot authors write their bots on the cheap, and have little incentive to code very well. If they could code very well, they probably wouldn't be running bots.

When Bad Behaviour looks at a request, it determines if the request matches a profile of known malicious or spammy activity, and falls outside the bounds of a normal human browsing the web. If so, the request is blocked. But a way out is provided for any human beings with unusual configurations or viruses/Trojans on their computer who may be blocked.

From the start, Bad Behaviour has had two overriding design requirements. The first is that it must be fast. Users will get annoyed by waiting around for their traffic to be screened. Especially since Bad Behaviour screens all requests in order to block email harvesters and certain malicious robots, speed is paramount. The new OOP architecture in 3.0 further optimizes this by only loading specific screening checks when the User-Agent demands it.

The second requirement is that it must block as few legitimate users as possible, and when one is blocked, they must be able to unblock themselves through an action simple and fast enough that they can simply hit the browser's reload button once they've completed the action. Bad Behaviour provides a technical support key to each blocked request which allows the requester, if it's a legitimate human being, to get immediate, self-service support to fix the problem (e.g. virus removal, change of browser preference, etc.) and go back to browsing.

## Spam & Attack Prevention Strategy

Despite the best efforts of the brightest minds on the Internet, spam and automated attacks aren't going away anytime soon. And to be most effective at blocking them, you may need to apply a variety of techniques.

Bad Behaviour is completely different from any other anti-spam solution out there, in that it doesn't specifically target spam itself. Rather, it targets the methods by which the spam and attacks are delivered. It blocks many email address harvesters, meaning less e-mail spam, and many automated web site cracking tools, improving your Web site's security.

On some high traffic sites, or those specifically targeted by spammers, the traffic from these attacks can be so excessive as to exceed your account's bandwidth limits, or overload the server. Bad Behaviour helps to prevent both of these situations by blocking malicious activity as soon as possible, before either bandwidth or CPU are expended on a request which will turn out to be bogus.

But because Bad Behaviour intends to block no legitimate users whatsoever, it must necessarily let some things pass. Consider it your first line of defense, and back it up with a secondary line of defense in the form of a more traditional anti-spam tool for your platform.

In this way Bad Behaviour saves you time and frustration and gives you peace of mind by turning spam from a colossal nightmare into, well, not much at all.

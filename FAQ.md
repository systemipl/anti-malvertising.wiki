### Q: Some domains are commented out. Why?
A: Some comments—or some domains—may be left in inadvertently during testing to measure whether or how much various sites break with certain domains blocked. Please report any apparent errors, but also see the second answer below.

A: Additionally, the current project owner is making use of [the domain blacklist at pgl.yoyo.org](http://pgl.yoyo.org/adservers/) at this time, and some domains are commented out to avoid duplication. The current project owner uses this list, the yoyo.org list, and a few other sources to form a more comprehensive—private—DNSBL. For example, **voicefive.com** is listed by yoyo.org. VoiceFive controls multiple other domains which aren't listed by yoyo.org, but which _are_ listed here to be more comprehensive. The domain **voicefive.com** is included as a comment to show that it may be desirable to block or otherwise note this domain. In the future, the project owner plans to perform improved deduplication to avoid BIND zone errors and resolve the issue. Affected domains will no longer be commented at this point.

### Q: I think that a domain is causing over-blocking. Can you remove the domain?

A: If you'd like an entire second-level domain (SLD) removed, please experiment to see if there is a substitute. For example, if you think that **adjust.com** is causing over-blocking, please suggest one or more alternatives, such as **evil.tracking.adjust.com**. Please be as comprehensive as possible; there may be one, five, ten, or hundreds of hosts or subdomains that should still be blocked if possible to meet the project goal of targeting all resources that waste bandwidth or compromise security.

Also keep in mind that there should be as few entries as possible; using the same example, if blocking the host **evil.tracking.adjust.com**, is a good substitute for **adjust.com**, please test whether the entire **tracking.adjust.com** subdomain can be blocked instead.

### Q: How can I research malvertising domains?

A: There are a lot of good free or freemium tools out there. A simple WHOIS search on domains registered by _relatively_ above-board organizations can sometimes reveal a lot of useful data that you can correlate to find other domains that they own or operate. Email addresses are unique; for example, the email contact for **adstream.us** is **mberrios \[at\] brightline (dot) tv**. Using this information, you could run a reverse DNS search at a site such as [ViewDNS](http://viewdns.info/) to see what other domains are registered using that address.

NOTE #1: On freemium sites such as ViewDNS, if you have not purchased an account, strongly consider limiting yourself to just a few searches per minute to avoid getting your IP address banned. If you're using a proxy, VPN service, or anonymity service (such as Tor), remember that you're sharing an address with many other people; you should probably limit yourself to one or two searches _PER MINUTE_.

NOTE #2: Some freelance consultants register domains on behalf of other clients. If you see many results for one email address that don't share strong similarity in names, visit those sites to be certain that they are genuinely related! Bulk submissions of domain names _WILL_ be checked to see if they qualify for inclusion!

This list is not comprehensive; it is mostly meant to be a starting point for beginners. That said, suggestions for additional tools would be welcome. Suggestions for stand-alone or potentially self-hosted applications would be particularly welcome.

WHOIS:
- [GWhois](https://gwhois.org/)
- [WHO.IS](https://who.is/)

Extended DNS information:
- [Robtex](http://robtex.com/)
- [ViewDNS](http://viewdns.info/)

General threat research:
- [ThreatMiner](https://www.threatminer.org/)

Site SEO IDs:
- [SpyOnWeb](http://spyonweb.com/)
- [AnalyzeID](http://analyzeid.com/)

Site analysis:
- [URLScan](https://urlscan.io/)
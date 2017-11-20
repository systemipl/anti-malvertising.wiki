The default BIND zone definitions file does nothing on its own. The most obvious possible use is to associate it with an actual zone definition. By default, this is **/etc/bind/db.nullroute**.

This is an extremely simple zone definition that will return the IPv4 localhost address whenever a host name or domain name contained in the zone definition list is queried:
```DNS Zone
$TTL 1h
@	IN	SOA	ns.localnet.	root.localnet.	(
			2016041100	; serial
			6h			; refresh after 6 hours
			1h			; retry after 1 hour
			1w			; expire after 1 week
			10 )		; minimum TTL of 10 seconds

@			IN	NS	ns.localnet.

@	10		IN	A	127.0.0.1
*	10		IN	A	127.0.0.1
```
Somewhere in the BIND configuration, the zone list simply needs to be included. On a Debian Linux system, for example, the default zones are defined in **/etc/bind/named.conf.default-zones**.

In this or a similar file, only one line needs to be added for inclusion, similar to this:
```Text
	// Known malvertising domains to blackhole
	include "/etc/bind/malvertising.zones";
```
It is possible to use this zone list, modified, for Response Policy Zones in sufficiently recent releases of BIND. The basic configuration for each zone would look something like:
```Text
response-policy { zone "analytics.query.yahoo.com" policy nxdomain; };
```
This would return no results (NXDOMAIN) any time an undesired name is queried. However, it is not clear what performance impact a large number of response policies would have.

In all likelihood, the best performance would be obtained by a single policy and a single large zone built from the **malvertising.zones** domains. Each undesired name would then be defined inside the zone itself:
```DNS Zone
	analytics.query.yahoo.com	IN	CNAME	.
```
However, to get the exact effect of the **malvertising.zones** list, which blocks both the exact names and all subdomains of each name, each name would have to be defined twice:
```DNS Zone
	analytics.query.yahoo.com	IN	CNAME	.
	*.analytics.query.yahoo.com	IN	CNAME	.
```
At this time, converting the named domains for BIND RPZ use is left as an exercise for the reader. There is no clear benefit to the NXDOMAIN response versus an unusable / non-routable response (127.0.0.1).
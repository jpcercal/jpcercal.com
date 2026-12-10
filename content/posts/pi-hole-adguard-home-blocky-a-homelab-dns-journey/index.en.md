---
draft: false
author: jpcercal@gmail.com
slug: pi-hole-adguard-home-blocky-a-homelab-dns-journey
title: "Pi-hole, AdGuard Home, and Blocky: A Homelab DNS Journey"
date: 2026-12-10T00:00:00+00:00
description: I started blocking DNS on a Raspberry Pi with Pi-hole, moved to AdGuard Home, and now run Blocky on my NAS. What each tool is good at, what the community benchmarks actually say, and why a plain config file won.
categories:
  - engineering
tags:
  - dns
  - homelab
  - self-hosting
  - devops
  - pihole
  - adguard-home
  - blocky
---

An ad blocker in your browser only protects that browser. The smart TV, the game console, the IoT bulb that phones home twice a minute: none of them accept extensions. If you want blocking to cover the whole house, the place to enforce it is the resolver.

That is the idea behind network-wide DNS blocking. Every device on the LAN points its DNS at a small service you run, and when something asks for a known ad, tracker, or malware domain, the service answers with a dead end (`0.0.0.0` or `NXDOMAIN`, depending on the tool and its settings) instead of the real address. The request dies before it starts, on every device, with nothing installed anywhere. The caveat: devices that hardcode a public resolver, and browsers or apps with their own DNS-over-HTTPS, skip your resolver entirely. Closing that gap is a firewall job, not a DNS one.

Three names dominate the self-hosted version of this idea: Pi-hole, AdGuard Home, and Blocky. I have run all three, in that order, and this is what the journey taught me.

## The three tools

**Pi-hole** is the tool that made DNS blocking popular at home. It is a complete web application: a scheduled updater (gravity) pulls blocklists into a local SQLite database, a polished admin UI shows query statistics, and client groups apply different policies per device. Version 6 (February 2025) folded the web server and REST API into the FTL process (no more lighttpd and PHP), added native HTTPS on the admin interface, and moved settings into a single `pihole.toml`. Lists, groups, and clients still live in the database.

**AdGuard Home** is a single Go binary with a built-in web UI and encrypted DNS everywhere. It speaks DoH, DoT, and DoQ to upstream resolvers and to LAN clients alike, and adds per-client rules and parental-control filters in the interface.

**Blocky** is the minimalist of the three. A Go DNS proxy configured entirely through YAML: blocklists, upstreams, caching, client groups, local DNS records. No required database, no web UI. Instead you get a small HTTP API, Prometheus metrics out of the box, and encrypted upstreams (DoH, DoT, DoQ). CNAME inspection, which catches trackers hiding behind an alias of a blocked domain, is there too, as it is in the other two.

## My journey

I started the way a lot of people do: Pi-hole on a Raspberry Pi. One install script, a web wizard, and within an hour I had graphs showing how much junk my network had been asking for. It worked for years. What slowly bothered me was where the state lived. My configuration was spread across files, a database, and clicks I had made in the UI. Teleporter backups helped, but a backup is not a diff: I could restore the state, not read or review it. Encrypted upstreams were a bolt-on too. Pi-hole forwards plain DNS, so DoH meant running cloudflared or dnscrypt-proxy next to it, and cloudflared's `proxy-dns` mode, the one most guides relied on, was deprecated in late 2025 and dropped from new releases in February 2026.

AdGuard Home solved that in one binary. Built-in DoH, a cleaner UI, per-device rules without group gymnastics. I ran it happily for a while. It even keeps its settings in a YAML file, but the running application owns that file: the UI rewrites it, and hand edits made while the service runs are overwritten. The file was an export of the application's state, not its source. The truth about my DNS still lived inside the application.

The mismatch became obvious when the rest of my homelab moved to TrueNAS and turned into Compose files in a git repository. Every other service was a diff I could review. DNS was the only one I could describe from memory. That is when Blocky clicked, and it has been my resolver since.

## Config as a file, no mystery

Blocky's entire behavior is defined in YAML. In my homelab repo it is a small directory of files that Blocky merges: upstreams, blocking, caching, custom DNS, rate limits, one concern per file. A trimmed, single-file version of the same idea looks like this:

```yaml
upstreams:
  groups:
    default:
      - https://dns.quad9.net/dns-query
      - tcp-tls:one.one.one.one:853
blocking:
  denylists:
    ads:
      - https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts
  allowlists:
    ads:
      - /app/allowlist.txt # one domain per line
  clientGroupsBlock:
    default:
      - ads
caching:
  prefetching: true
prometheus:
  enable: true
ports:
  dns: 53
  http: 4000
```

The whole resolver is versioned, reviewable, and greppable. A change is a commit. Recovery is a clone and a `docker compose up`. If a setting is not in the file, it is not configured; there is no hidden state and no mystery. It also makes redundancy cheap, which matters more than it sounds: with a single resolver, a dead box means a dead internet for the whole house. The same files start a second instance on another host, and Blocky can share its cache and blocking state between instances through Redis.

The honest trade-off: no UI for a quick allowlist fix at the dinner table. I add the domain to the allowlist file and trigger a reload with `curl -X POST http://<blocky>:4000/api/lists/refresh`, or pause blocking for a few minutes through the same API. For me that is the feature. For a household that wants click-to-fix, it may not be.

## What the benchmarks actually say

Performance arguments about these tools are everywhere online, and most of them are noise: no methodology, no versions, contradictory numbers. The careful measurements converge on a boring conclusion. At home scale all three are fast, and your upstream resolver and cache-hit ratio matter more than the blocker in the middle. [WunderTech's long-running hands-on comparison](https://www.wundertech.net/adguard-home-vs-pi-hole-best-ad-blocker/) (updated August 2026) puts it plainly: server performance is "practically the same", and with identical lists, blocking is a tie.

On throughput, the [ferrous-dns project's reproducible dnsperf harness](https://github.com/ferrous-networking/ferrous-dns/blob/main/bench/benchmark-results.md) (July 2026) measured 118k QPS for AdGuard Home, 85k for Blocky, and 19.5k for Pi-hole, cache-only. With 1M blocking rules loaded, AdGuard Home (111k) and Blocky (98k) landed within about 13% of each other; Pi-hole sat that scenario out, because importing a million rules through gravity was too slow to automate. It is a vendor benchmark, so I discount its own product's numbers, but the harness is public. For scale: the household traffic in the blocking test below averaged about 600k queries a week, roughly one query per second. Even Pi-hole's 19.5k QPS is four orders of magnitude above that.

The most instrumented independent test I know is [Gino Eising's September 2026 failover benchmark](https://djieno.com/blog/home-dns-failover-obsession/). AdGuard Home answered warm-cache queries with a p50 of 2.04 ms; Blocky behind Unbound took 11.06 ms with 2.46M regex and wildcard rules loaded. Both stacks held the test's 5k QPS ceiling, with one lost query for AdGuard Home and none for Blocky. The author attributes Blocky's extra latency to evaluating those 2.46 million rules on every query, and the post does not state AdGuard Home's ruleset, so read it as two different setups, not a head-to-head. Either way, 11 ms is imperceptible at home.

On blocking effectiveness, [SmartHomePerfected ran Pi-hole and AdGuard Home for a week each](https://www.smarthomeperfected.com/pi-hole-vs-adguard-home/) on real household traffic (about 600k queries each, same Unbound upstream). AdGuard Home's stock lists blocked 23.2% of queries against 12.2% for a deliberately conservative Pi-hole running only the StevenBlack hosts list. Two chatty Roku logging hostnames accounted for 48.7% of AdGuard Home's blocks, which says two things: the test compared lists more than engines, and "percentage blocked" is a vanity metric that a single noisy device can inflate.

Published memory numbers vary widely with version, measurement method, list size, and query logging, so I would not quote any of them as gospel. The ordering most reports agree on is Blocky lightest, then AdGuard Home, then Pi-hole (WunderTech measured Pi-hole at roughly 30 MB more than AdGuard Home), all comfortably irrelevant on any Raspberry Pi 4-class hardware. My Blocky container has a 512 MB cap and never comes close.

## Which one fits your homelab

Setup is easy everywhere: Pi-hole and AdGuard Home ship friendly installers and wizards; Blocky is one binary or container plus a YAML file. If your household needs parental controls and per-device rules from a UI, AdGuard Home fits best. If you want the largest community, the most documentation, and long-term stats in a polished dashboard, Pi-hole still earns its popularity. And if your homelab is already infrastructure-as-code and clicking through a web form to change DNS policy makes you uneasy, Blocky slots in like any other Compose service: config in git, metrics in Prometheus.

None of them will block more ads than the lists you feed them, and none is a bottleneck at home scale. So the decision is usually not about performance at all. It is about where you want the truth about your network to live. I want it in a file I can read, diff, and restore, which is why my answer, after three stops, is Blocky.

## References

- Gino Eising, [Home DNS failover, taken too far on purpose](https://djieno.com/blog/home-dns-failover-obsession/) (September 2026), independent multi-resolver benchmark.
- ferrous-dns, [benchmark results](https://github.com/ferrous-networking/ferrous-dns/blob/main/bench/benchmark-results.md) (July 2026), reproducible dnsperf harness covering Pi-hole, AdGuard Home, and Blocky (vendor run).
- SmartHomePerfected, [Pi-hole vs AdGuard Home: We Ran Both for a Week Each](https://www.smarthomeperfected.com/pi-hole-vs-adguard-home/) (July 2026).
- WunderTech (Frank Joseph), [AdGuard Home vs. Pi-hole in 2026](https://www.wundertech.net/adguard-home-vs-pi-hole-best-ad-blocker/) (updated August 2026).
- raspberry.tips, [Pi-hole vs AdGuard Home: Comparison 2026](https://raspberry.tips/en/raspberrypi-tutorials/pi-hole-vs-adguard-home-comparison) (October 2026), documentation-based feature matrix.
- Official docs: [Blocky](https://0xerr0r.github.io/blocky/latest/configuration/), [Pi-hole benchmarking guide](https://docs.pi-hole.net/guides/misc/benchmark/), [AdGuard Home comparison wiki](https://github.com/AdguardTeam/AdGuardHome/wiki/Comparison).

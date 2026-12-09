---
draft: false
author: jpcercal@gmail.com
slug: nginx2root-five-critical-nginx-vulnerabilities
title: "NGINX2Root: Five Critical nginx Vulnerabilities and What to Do Now"
date: 2026-12-09T00:00:00+00:00
description: Five critical flaws in nginx, led by CVE-2026-123007 in HTTP/2, can allow unauthenticated remote code execution, and a Linux kernel bug can turn that into root. Here is what the advisories say, why a WAF rule does not help this time, and how to patch nginx, your containers and the kernel.
categories:
  - engineering
tags:
  - security
  - nginx
  - devops
---

Five critical flaws in nginx were disclosed on November 18, 2026. Xint, one of the teams that found them, groups them with a Linux kernel bug under the name “NGINX2Root” ([Xint](https://nginx2root.com)). All five are CVSS 9.2 (v4.0), need no authentication and can lead to remote code execution. The worst, CVE-2026-123007, dates back to the first HTTP/2 release in 2015 and was exploited in a lab against a server that only serves static files ([Wiz](https://www.wiz.io/blog/nginx-http2-rce-vulnerabilities)).

**The short version:** update nginx to 1.31.11 or 1.30.9, restart it (a reload is not enough), and update the kernel. Turning HTTP/2 off buys time, but it covers only two of the five.

## What is affected

All five are fixed in **1.31.9 (mainline) and 1.30.7 (stable)** ([nginx.org](https://nginx.org/en/security_advisories.html)). Today's 1.31.11 and 1.30.9 fix six more CVEs ([changelog](https://nginx.org/en/CHANGES)).

Your exposure depends on your configuration ([Sysdig](https://www.sysdig.com/blog/nginx2root)):

| CVE | Reachable when | Since |
|---|---|---|
| CVE-2026-123007 | HTTP/2 is on | 1.9.5 |
| CVE-2026-123633 | HTTP/2 is on, requests are proxied and `worker_connections` run low | 1.19.7 |
| CVE-2026-121810 | HTTP/3 is on and requests are proxied | 1.25.0 |
| CVE-2026-123634 | The proxied server name uses variables, and a mirror or SSI subrequest resolves the same name | 0.6.18 |
| CVE-2026-113425 | The mail proxy runs with `proxy on` and `auth_http` | 0.5.33 |

nginx also ships inside other products. For CVE-2026-123007 ([F5](https://my.f5.com/manage/s/article/K000163926)):

- **NGINX Plus** is fixed in 37.3.0.1 and 37.0.8.1. R34 to R36 get no fix.
- **F5 NGINX Ingress Controller** is fixed in 5.8.0, and **Gateway Fabric** in 2.9.0.
- **Community ingress-nginx** was archived in March 2026. It enables HTTP/2 by default and will not get a fix ([StepSecurity](https://www.stepsecurity.io/blog/cve-2026-123007-nginx-http2-rce)).

## How the main flaw works

**CVE-2026-123007 (flow control).** In HTTP/2, a send window limits how much the server may send before the client grants more. When a client cancels a queued response, nginx returns the unused credit without checking the protocol maximum. The next `WINDOW_UPDATE` check underflows, and a later memory copy gets a huge length. The worker then reads and writes out of bounds. F5 says code execution needs ASLR disabled or bypassed; Wiz says the bug itself leaks the memory needed to bypass it.

There is a practical brake. Rapid7's exploit sends about 128 GB, or 17 minutes at 1 Gbit/s, and below roughly 300 Mbit/s it exceeds nginx's default one-hour connection lifetime ([Rapid7](https://www.rapid7.com/blog/post/ve-cve-2026-123007-critical-nginx-http-2-integer-underflow-leads-to-rce-fixed/)). That stops an attacker on a slow link, not one with a rented cloud server.

**From worker to root.** The attacker lands as the unprivileged nginx worker. Xint chained a second bug, in the kernel's SCTP code since Linux 4.15, and went from inside a Docker container to root on the host. Containers share the host kernel, so the container did not contain it.

## Is it being exploited?

The sources disagree. On November 26, Singapore's CSA said CVE-2026-123007 is “reportedly being actively exploited” ([CSA](https://www.csa.gov.sg/alerts-and-advisories/alerts/al-2026-168/)). F5's advisory, updated on December 2, acknowledges the reports but found no reliable technical evidence of successful exploitation. As of December 9, none of the five is in CISA's [KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog).

Rapid7's proof of concept is public, though. Plan as if exploitation is active.

## Reduce exposure at the edge

**This time a WAF rule does not help.** The attack lives in HTTP/2 frames, not in a URL, header or body that a rule can match. Cloudflare says so about its own product: its WAF rules “are not relevant to these vulnerabilities” ([Cloudflare](https://blog.cloudflare.com/nginx2root/)). What helps is where HTTP/2 ends. A CDN or load balancer that terminates it and opens its own connection to nginx does not forward the attacker's frames. See also [A WAF Is Not a Patch]({{< ref "posts/a-waf-is-not-a-patch/index.en.md" >}} "A WAF Is Not a Patch").

![Defense layers for NGINX2Root: edge, nginx configuration, nginx binary (the patch), Linux kernel (the second patch), container, monitoring](defense-layers.en.svg "Defense layers for NGINX2Root. The nginx patch removes the five flaws, and the kernel patch removes the path to root.")

Only the third of the six layers removes the nginx flaws; the fourth closes the path to root:

1. **Edge:** terminate HTTP/2 and HTTP/3, lock down the origin.
2. **nginx configuration:** turn off what you do not use.
3. **nginx binary:** patch and restart.
4. **Linux kernel:** patch and reboot, block SCTP.
5. **Container:** rebuilt image, non-root, read-only filesystem, egress filter.
6. **Monitoring:** worker crashes, huge connections, unexpected processes.

### Cloudflare as the worked example

1. **Covered on proxied hostnames:** CVE-2026-123007, CVE-2026-123633 and CVE-2026-121810.
2. **Not covered:** the mail proxy bug, and the resolver bug only partly. DNS-only records, Spectrum applications and internal servers get no protection.
3. **Lock down the origin:** use Cloudflare Tunnel or a network firewall that allows only Cloudflare's ranges, and verify from outside that the origin IP does not answer. Authenticated Origin Pulls (mTLS) is enforced by nginx itself, so I would not rely on it alone (my inference).

With another provider, ask whether it passes TLS through or speaks HTTP/2 to nginx: Xint warns that both may leave the server vulnerable.

## If you cannot patch today

On nginx 1.25.1 or later, set `http2 off;` in every server block. On any version, remove `http2` from the `listen` lines. Reload, then test the origin directly, not through the CDN; this should print `1.1`:

```bash
curl -so /dev/null --http2 -w '%{http_version}\n' https://origin.example.com/
```

This breaks gRPC through nginx and leaves three flaws open. For those, set `http3 off;` and remove the QUIC listeners, point `proxy_pass` at fixed upstreams, and bind mail listeners to trusted networks. On ingress-nginx, set `use-http2: "false"` and plan the migration.

## Patch nginx and the kernel

**nginx.** Upgrade to **1.31.11 or 1.30.9**. Distro packages keep the old version number; check the vendor tracker ([Debian](https://security-tracker.debian.org/tracker/CVE-2026-123007), [Ubuntu](https://ubuntu.com/security/CVE-2026-123007), [Red Hat](https://access.redhat.com/security/cve/cve-2026-123007)), not `nginx -v`. Then restart: a reload keeps the old binary running.

**Docker.** As I write, the newest official tags are `nginx:1.31.10` and `nginx:1.30.8`. They fix the five flaws, but not today's six. Pin by digest, rebuild with `docker build --pull --no-cache` and redeploy.

**Kernel.** Xint's [SCTP fix](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f2540da93a113d3f0a70fd0961e00eb849ce8342) reached the stable kernels on December 6: 7.3.8, 6.18.67, 6.12.121, 6.6.164 and 6.1.194. Check whether your distro ships it. Until then, if you do not use SCTP, add `install sctp /bin/false` to a `.conf` file in `/etc/modprobe.d/`; a module already loaded stays until you reboot.

**Look for signs.** In StepSecurity's tests, `exited on signal 11` in the error log matched the crash, and `signal 6` followed a successful exploit. A shell started by an nginx worker means compromise: rotate secrets, TLS private keys included, and rebuild from clean images.

Never test with exploit code; fake “exploits” are circulating on GitHub.

How many copies of nginx do you run that you did not install yourself?

**References:** [nginx.org](https://nginx.org/en/security_advisories.html), [F5](https://my.f5.com/manage/s/article/K000163926), [Xint](https://nginx2root.com), [Wiz](https://www.wiz.io/blog/nginx-http2-rce-vulnerabilities), [Rapid7](https://www.rapid7.com/blog/post/ve-cve-2026-123007-critical-nginx-http-2-integer-underflow-leads-to-rce-fixed/), [Cloudflare](https://blog.cloudflare.com/nginx2root/), [Sysdig](https://www.sysdig.com/blog/nginx2root), [StepSecurity](https://www.stepsecurity.io/blog/cve-2026-123007-nginx-http2-rce), [CSA](https://www.csa.gov.sg/alerts-and-advisories/alerts/al-2026-168/).

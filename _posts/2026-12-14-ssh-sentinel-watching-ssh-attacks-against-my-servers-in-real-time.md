---
layout: post
title: "ssh-sentinel: watching SSH attacks against my servers in real time"
date: 2026-12-14T17:00:00+05:30
canonical_url: https://dev.to/authoritydmc/ssh-sentinel-watching-ssh-attacks-against-my-servers-in-real-time-ao5
tags:
  - security
  - opensource
  - cli
  - showdev
---

Every public server gets hammered on port 22 within minutes. The default experience is `grep`ing `auth.log` after the fact and wondering who tried which username from where. **ssh-sentinel** is a small SOC dashboard for exactly that: lightweight agents on each server push auth events over Tailscale to one central dashboard, where you can watch failed logins, attacker IPs and successful logins live. (AI-assisted; directed, reviewed and tested on real servers.)

```
agent (any server) --tailscale+bearer--> central (main server) --> UI
```

## What you see

- **Overview** — failed attempts, attacker IPs, successful logins, peak hour, top origin, most-wanted username
- **Trends** — 48h failed-vs-accepted timeline and auth-outcome breakdown
- **World map** of attack origins plus top regions
- **Attackers** — top user@IP pairs with flag, city/org/ASN and a recon badge; click through for geo, RDAP/rDNS, first/last seen and the full log chain
- **Live events** — tailed auth logs with filters and 15s refresh
- **Fleet view** — N agents push outbound-only over HTTPS+bearer, so members open zero inbound ports; per-host timelines and online dots
- **Self-noise filter** — your own egress IPs are excluded from attacker statistics (counted separately, so the map stays meaningful)

Logs stay the source of truth; SQLite holds derived state. There's also a header **mask toggle** that hides IPs, usernames and hostnames (attacker data still shows) — handy for demo screenshots — and a `--profile demo` mode with synthetic 48h logs if you want to try the UI without touching real auth logs.

## Architecture in one breath

Rust API + React 19/Tailwind dashboard centrally; tiny log-shipper agents on each host. Modelled on hub/agent tools like Beszel and Dozzle: agents push over your tailnet, the centre aggregates, /healthz for healthchecks, JSON files only — no database to babysit.

Try it on a single VPS first (the watchtower use-case), then add fleet agents when the map gets interesting.

## Screenshots

![SSH Sentinel overview (masked)](https://raw.githubusercontent.com/authoritydmc/ssh-sentinel/master/docs/screenshots/overview-masked.png)

![SSH Sentinel world attack map](https://raw.githubusercontent.com/authoritydmc/ssh-sentinel/master/docs/screenshots/world-map-regions.png)

**Repo:** https://github.com/authoritydmc/ssh-sentinel — MIT, Docker/GHCR images published.

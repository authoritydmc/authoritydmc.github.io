---
layout: post
title: "A pocketful of tiny terminal tools: QR codes, JWTs, charts, secrets and more"
date: 2026-12-14T17:00:00+05:30
canonical_url: https://dev.to/authoritydmc/a-pocketful-of-tiny-terminal-tools-qr-codes-jwts-charts-secrets-and-more-23ah
tags:
  - cli
  - opensource
  - productivity
  - showdev
---

Not every tool needs ten thousand lines. These are small, single-purpose terminal utilities — each does one thing, prints it beautifully, and gets out of the way. (AI-assisted; directed, reviewed and used daily in real terminals.)

![Tiny terminal tools in action](https://raw.githubusercontent.com/authoritydmc/shutpc/main/assets/pocketful-terminal.png)

| Tool | Command | What it does |
|---|---|---|
| **qr-term** | `qr-term` / `qrx` | QR codes inline in the terminal — Kitty / iTerm2 / Sixel graphics or Unicode block & Braille fallbacks |
| **json-term** | `json-term` / `jsonx` | Interactive JSON viewer: collapsible tree, type highlighting, structural diffs |
| **jwt-term** | `jwt-term` / `jwtx` | JWT inspector/decoder with signature verification and an expiry countdown |
| **chart-term** | `chart-term` / `chartx` | Sparklines, line plots and bar charts with Braille, box-drawing axes and 24-bit colour gradients |
| **beam-term** | `beam-term` / `beamx` | Beam files, text or clipboard to nearby devices over local Wi-Fi + QR pairing — zero-config P2P |
| **sec-term** | `sec-term` / `secx` | Secrets manager for AWS SSM Parameter Store and local encrypted vaults: instant `.env` export, drift diffing, zero-disk in-memory injection |
| **standup-term** | `standup-term` / `standupx` | Multi-repo Git activity → standup digest for terminal, Slack, Markdown or Jira |
| **flags-local** *(bigger sibling)* | `npx flags-local` | Self-hostable feature-flag platform: dashboard, Redis sync, SSE streaming, SDKs for JS/React/Vue/Python/Java |

A few favourites:

```sh
npx qr-term "https://github.com/authoritydmc"   # QR in your terminal, right now
npx json-term response.json | # browse, collapse, diff
npx jwt-term "$TOKEN"         # decode + verify + "expires in 04:12"
```

Why so many tiny tools instead of one mega-CLI? Because `cat file | tool` composes better than a framework, and each of these fits in a weekend of focused work — then keeps working for years with almost no maintenance surface.

All MIT-licensed and linked from the repo index:

**Repos:** https://github.com/authoritydmc/qr-term · https://github.com/authoritydmc/json-term · https://github.com/authoritydmc/jwt-term · https://github.com/authoritydmc/chart-term · https://github.com/authoritydmc/beam-term · https://github.com/authoritydmc/sec-term · https://github.com/authoritydmc/standup-term · https://github.com/authoritydmc/flags-local

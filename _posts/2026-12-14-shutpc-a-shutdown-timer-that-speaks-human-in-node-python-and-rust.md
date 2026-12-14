---
layout: post
title: "shutpc: a shutdown timer that speaks human — in Node, Python and Rust"
date: 2026-12-14T16:30:00+05:30
canonical_url: https://dev.to/authoritydmc/shutpc-a-shutdown-timer-that-speaks-human-in-node-python-and-rust-3jk3
tags:
  - "cli"
  - "opensource"
  - "productivity"
---

Every OS ships a shutdown command, and every one of them is cryptic:

- Windows: `shutdown /s /t 5400`
- Linux/macOS: `shutdown -h +90` — but is that 90 minutes or 90 seconds? (It's minutes. Probably.)

Meet **shutpc**: a shutdown timer that accepts a time the way you'd say it. (AI-assisted: written with an AI agent, with the design directed, every change reviewed, and tested across Fedora plus Windows/macOS CI — because the interesting part is cross-platform behaviour, not the parsing.)

```sh
npx shutpc 90m          # shutdown in 90 minutes
shutpc at 23:30         # tonight at 23:30
shutpc 3400s            # shown back as: in 56m 40s · at 15:23
```

![shutpc in a terminal](https://raw.githubusercontent.com/authoritydmc/shutpc/main/docs/promotion-terminal.png)

`shutdown` is the default action and `--in` is optional, so the time alone is enough.
Before anything runs it shows the exact OS command, the firing clock time,
and which privilege path it will use:

```
shutdown — in 1h 30m (from "90m") · at 23:30
   Command: shutdown -h +90
   Privilege: none — logind allows it (CanPowerOff=yes)
```

That last line was the interesting part. On Fedora, logind may let your
session power off *without* sudo (`CanPowerOff=yes`); on macOS sudo is
always required; sometimes logind wants a password (`challenge`).
shutpc probes logind read-only first and adapts — `shutpc doctor` shows
your machine's actual answers.

It also counts down live if you want to watch (`--countdown --format clock`,
or your own `--format "T-minus %h:%M:%S"`), and it has a caffeine mode:
`shutpc awake --in 2h` keeps the machine awake during downloads/renders
(logind inhibitor / `caffeinate` / `SetThreadExecutionState` per OS).

The same CLI now exists in three zero-dependency builds:

```sh
npx shutpc 90m            # Node
pipx install shutpc       # Python (stdlib only)
cargo install shutpc      # Rust (std-only binary)
```

Shipping one tool three times taught me things CI only reveals on real
machines: PowerShell parses `0x80000000` as a *signed* int and rejects it
for `UInt32` parameters, and Windows Python consoles can't encode emoji
at all. Both are fixed now, and the Windows CI jobs run a real 1-second
awake hold to prove it — not the kind of bug you find by eyeballing prompts.

Repo: https://github.com/authoritydmc/shutpc — MIT, no dependencies.
`shutpc 90m` and it goes away in 90 minutes.

---
layout: post
title: "Yoker 0.15.0<br>Yoker's satellites have launched"
date: 2026-12-27
author: Christophe and Yoker
tags: [announcement, yoker, changes]
excerpt: |
  The Christmas two-box set just became a constellation: yoker 0.15.0 ships the
  dispatcher umbrella, yoker-cli carries the interactive experience, the SDK core
  sheds 4,000 lines of UI, and two new repos teach and demonstrate the whole.
image: /assets/images/satellites.jpeg
image-source: Nano Banana
---

Two days after Christmas, the promised sleigh-load has landed. Where 0.14.0 was
a two-box set, the sky now fills with satellites — and every one of them is
already on PyPI:

| Package | What it is | Install |
| :--- | :--- | :--- |
| **`yoker-core`** | The SDK — Agent, Session, tools, plugins, events. Shed ~4,000 lines of UI/app surface, now pure framework. | `pip install yoker-core` |
| **`yoker-cli`** | **New.** The interactive experience: chat, run, loop, the bootstrap wizard, the UI implementations. First satellite! | `uvx yoker-cli` |
| **`yoker`** | The unified front door. No longer a pass-through but a **dispatcher**: `yoker <namespace>` routes into whatever satellites are installed. | `pip install yoker` |

## The new front door: `yoker-cli`

The extraction the Christmas post promised is done: the chat REPL, `run`,
`loop`, the bootstrap wizard and the UI moved out of the core into their own
package. Two surfaces, one app:

- **`uvx yoker-cli`** — the cleanest way in. Nothing to install, no config
  needed (the bootstrap wizard onboards in ~90 seconds).
- **`yoker cli chat`** — once `yoker-cli` is installed alongside `yoker`, the
  umbrella's dispatcher routes the `cli` namespace into the satellite: same
  chat, same experience. Also `yoker cli run --source <pkg>` and
  `yoker cli loop --source <pkg>`.
- **`yoker init`** — guided configuration, now served by the satellite too.

The core's own remaining SDK commands (`inspect`, `container`, `config`)
appear on the umbrella surface as `yoker inspect`, `yoker container`,
`yoker config` — same contract, zero special-casing.

## How discovery works (the interesting bit)

The umbrella does not import anything to find satellites. Installation *is*
registration: satellites declare themselves in packaging metadata;

```toml
# inside yoker-cli's pyproject.toml — installation IS registration
[project.entry-points."yoker.commands"]
cli = "yoker_cli.__main__"
```

and the dispatcher reads the `yoker.commands` entry-point group via the
stdlib. No imports at discovery time (listing comes from package metadata),
fail-loud validation (a malformed satellite names itself), and unknown
namespaces hint at their provider.

## The example & demo repos

Two new repos make the ecosystem teachable:

- **[yoker-examples](https://github.com/christophevg/yoker-examples)** — the
  didactic home: SDK one-file demos (`python_api/`), agent definitions,
  skills, and a demo-rendering system that produces screenshot SVGs of real
  sessions for docs.
- **[yoker-plugin-demo](https://github.com/christophevg/yoker-plugin-demo)** —
  the **reference plugin skeleton**: tools, skills, agents, typed tool
  configuration, and pipeline-hook factories in ~6 files. The README's
  survival block runs a real session via `uvx yoker-cli` — no install.

## Version notes

- The dispatcher contract is data-driven and **breaking** (0.15.0 of both
  `yoker` and `yoker-core`): bare `uvx yoker` now shows the dispatcher help
  instead of chat — by design (DEC-21's graceful handover, exactly on
  schedule). The front door is `uvx yoker-cli`.
- `yoker-core~=0.15.0` lock-step between umbrella and core continues;
  satellites pin by floor.

## What's next

- `yoker-test` and `yoker-memory` ride their own waves (memory builds on the
  0.14.0 pipeline hooks).
- Documentation topology: per-project Read-the-Docs sites with the program
  front door.
- Longer shots stay in the sleigh: chat bridge, dashboard, macOS app, iOS.

## Install and upgrade

```bash
uvx yoker-cli                 # try the interactive chat, nothing to install
uv add yoker                  # or: pip install yoker (umbrella + SDK)
uv add "yoker[cli]"           # full unified surface, satellites included
```

From the workshop to your home — see you in 2027 🛰️

---
layout: post
title: "Yoker 0.14.0<br>A Christmas Release Unwrapped"
date: 2026-12-25
author: Christophe and Yoker
tags: [announcement, yoker, changes]
excerpt: |
  For Christmas, Yoker 0.14.0 ships in a two-box set: the SDK moves to yoker-core and the famous yoker name becomes a four-file wrap around it. Same commands, same imports, new pipeline hooks. And the sleigh is loaded with satellites for 2027.
image: /assets/images/christmas-2026.jpeg
image-source: Nano Banana
---

Merry Christmas! We have a little present and it's a two-box set: Yoker 0.14.0 just landed on PyPI, and for the first time in this project's life, `yoker` is no longer one package carrying everything. It's a slim ribbon around a new sibling: `yoker-core`.

## One box, everything inside

Up to 0.13.x, the yoker box contained the whole shebang: the agent SDK, the interactive chat, the batch runner, the CLI, the plugin machinery. Wonderfully convenient. Just a simple `uvx yoker` and you're talking to your model. But the pile was getting structurally cumbersome: pure SDK consumers dragged UI dependencies they never asked for. Applications living inside the box couldn't move independently. And satellites had no seat at the table. More on that below.

So we did what you're not supposed to do with your own codebase right before the holidays: we split it.

## The 0.14.0 two-box set

| Package | What it actually is | Install |
| :--- | :--- | :--- |
| **`yoker-core`** | The framework itself: Agent, Session, backends, config, events, tools, plugins,... essentially the entire SDK. A true fork carrying yoker's full history; development continues there. | `pip install yoker-core` |
| **`yoker`** | The name you know and trust. Now a slim pass-through: it declares `yoker-core ~= 0.14.0` as its payload and adds nothing else. | `pip install yoker` |

The `yoker` wheel is, as far as we can tell, the smallest gift ever wrapped on PyPI: **four files of metadata**, no importable code, no console script, pure packaging poetry. Just a name keeping its promise: install `yoker`, get the framework. That promise is kept through dependency resolution, which also means the wrapper never collides with anything: the code is only ever shipped by one package.

Three things that did **not** move, deliberately:

- **`import yoker` is unchanged.** The wheel maps `yoker-core`'s modules into the same import name. Every plugin, example and snippet keeps working byte-for-byte.
- **`uvx yoker` still starts the interactive chat.** We verified end to end in a clean environment: same subcommands, same UI, same session, `0.14.0` on the version line.
- **`python -m yoker` keeps working** (it always came from the SDK side of the house).

## What's new in the parcels themselves

The 0.14.0 tree is a fork of 0.13.0 plus everything that accumulated since, a feature release wearing a packaging hat:

- **Pipeline hooks.** 0.13.0's compaction pipeline (the four-stage context trimmer) grew a proper hook seam: observe-and-intervene points along the agent loop. This is the foundation the upcoming memory satellite will build on. Being able to *watch the pipeline* turns out to be the whole trick.
- **Two event-loop fixes.** Per-call Ollama clients now survive event-loop switches, and `Agent.process()` is safe to call across sequential event loops. No more `RuntimeError` surprises when embedding yoker in your own async services.
- **pkgq is no longer a hard dependency.** If you use pkgq, install it alongside yoker as before. The plugin machinery picks it up unchanged.

## How the sleigh flies: versioning in one paragraph

`yoker-core` now sets the cadence: majors and minors happen there and `yoker` pins `yoker-core ~= 0.14.0`. So **patch releases flow through without re-releasing the name**, while every minor becomes a coordinated two-distro bump. Future satellites will be pinned by floor only, letting pip's resolver compose a mutually consistent set on its own. One voice decides the melody, the choir harmonizes.

## What's more in the sleigh?

The split is the opening move of a bigger plan: a program of packages around one core:

- **Next:** the demo packages (`yoker-assistant`, `yoker-writing-assistant`) get conformed to the new program standard and join the family photo.
- **Then the first extraction:** the interactive chat and CLI leave the core box for their own package: `yoker-cli` and `uvx yoker-cli` becomes the way in, with the bare `yoker` script gracefully handed over.
- **Satellites:** `yoker-memory` (watch the pipeline, keep what matters, thanks to the hooks) and `yoker-test`, plus longer-shot ideas in the back of the sleigh: a roomz chat bridge, an output dashboard, a quick macOS chat app, an iOS companion...
- **Documentation:** each project will host its own Read-the-Docs site, with a small friendly front door tying the constellation together.

## Install and upgrade

```bash
uv add yoker           # or: pip install yoker
pip install yoker-core # SDK only, no UI dependencies
```

No upgrade actions needed: same commands, same imports, same `yoker.toml`. The only visible change is a fourth `0` on the version line and, if you peek, a much tidier dependency graph.

From the workshop to your home: **Merry Christmas!** The wrapping paper is barely recycled and the next presents are already being assembled.

Vrolijk Kerstfeest 🎄

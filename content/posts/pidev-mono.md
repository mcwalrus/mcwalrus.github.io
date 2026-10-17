+++
date = '2026-10-17T19:30:00+11:00'
draft = true
title = 'My personal pi.dev extensions'
categories = ['harness', 'extensions']
+++

Today I scaffolded and populated a monorepo for [pi.dev](https://pi.dev/) extensions, then built three of them. The repo is [`pidev-mono`](https://github.com/mcwalrus/pidev-mono). Every package ships under the `@pidev/*` scope and is versioned in lockstep: one install, one release pipeline.

## What was built

### `@pidev/checks`

You usually discover a closed port, a down service, or a credential that does not resolve only when a tool fails mid-session. This extension lets you declare named shell probes in a JSON config once; they run at session start and on demand, with a colour-coded aggregate in the widget and a `/checks` command to inspect full output and re-run.

### `@pidev/self-help`

This one closes a gap I wrote about [earlier in the year](/posts/pi-dev-extension-documentation/): Pi's system prompt advertises every skill's name, description, and location, but never a single installed extension's documentation. The agent treats extensions as opaque code and cannot answer "how do I configure `@x/y`?" without guessing. 

The extension contributes a compact `extensions` section to the system prompt at agent start, advertising each installed npm-source package with its name, description, package location, and resolved `README.md` path. It advertises **locations, not content** — the agent reads the README with the ordinary `read` tool when asked, so third-party prose never enters the prompt as if it were harness instruction. A `/self-help` command shows the same audit to the user, including which packages have no resolvable README.

### `@pidev/term-image`

An agent editing TUI rendering has no way to see the result. `tmux capture-pane` gives text, which drops colour and attributes. This captures the pane with ANSI escape sequences, renders it through an `@xterm/headless` cell grid to a PNG, and ships a skill that tells the agent when to reach for it.

```
tmux capture-pane -p -e        # ANSI with truecolor + attributes
  -> @xterm/headless           # parse into a cell grid
  -> canvas                    # rasterise each cell
  -> PNG
```

`tmux -e` is load-bearing: without escape sequences the grid would carry text but no colour. This is the tool I use to review my own TUI-facing changes when writing further extensions.

## What is next

The obvious follow-up is a content mode for `self-help` that returns README prose inline rather than a path. That is deliberately not in v1 — it turns third-party documentation into a prompt-injection surface, and the ticket says so plainly. Other open threads are git and local package sources, and a ratchet on the checks test baseline so coverage only moves one way.

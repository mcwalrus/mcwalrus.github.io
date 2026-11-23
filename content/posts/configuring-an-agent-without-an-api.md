+++
date = '2026-11-23T20:17:08+11:00'
draft = true
title = "When There's No API: Configuring an Agent to Reach a Web App"
categories = ['automation']
tags = ['mcp', 'agents', 'browser-automation', 'web-scraping']
+++

The app had a UI and nothing else: no CLI, no reachable API, no MCP connector. The fix was not a bespoke scraper. It was two config files that let an agent write one.

## The problem

A self-hosted web app exposed its data only through its UI. Its API was disabled, and there was no CLI or connector. The goal was local, machine-readable output. Manual copy-paste does not scale, and re-implementing login and sessions for a one-off job is wasted work.

## Configuration is the solution

An agent needs two things: **capability** (a tool that can reach the system) and **intent** (what to produce). Both are small, declarative files. Everything else is generated, and disposable.

### `.mcp.json` — capability

The hard part of reading an authenticated app is authentication. If a browser is already logged in, that is solved, so the capability to grant is browser access:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": [
        "-y",
        "chrome-devtools-mcp@latest",
        "--workspace=/path/to/project"
      ],
      "directTools": true
    }
  }
}
```

What this has to provide:

- A browser server ([chrome-devtools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) or Playwright MCP) that can run JavaScript in the page.
- `--workspace` scoped to the repo, so generated output lands in the right place.
- Commit the file, so the capability travels with the repository.
- An **existing session**. MCP attaches to a logged-in browser; it does not log in.

### `AGENTS.md` — intent

Intent pins the objective, the source, and the output contract:

```markdown
## Objective

Keep a local staged track of records from:

<https://tickets-board.example.org/>

Use MCP to access the website to view the records and store them under:

`./data/<id>/<short-title>.md` (per record)

Keep the records focused well.
```

What this has to provide:

- An outcome, not a method.
- The exact source.
- An explicit output convention (`./data/<id>/<short-title>.md`).
- A quality bar, so the result is not a wall of pasted HTML.

Together the two files read as a contract: *here is what you can reach, here is what I want back*.

## What the agent does

Given that contract, the agent opens the app, confirms the session, writes an extractor that reads the app's own markup as JSON, saves the JSON, then renders it to markdown. Two choices make the result dependable: the app's HTML is the schema, and raw JSON is kept separate from rendered markdown, so the output can be re-rendered without the browser.

```
project/
├── .mcp.json              # capability: project-scoped browser MCP
├── .gitignore             # excludes generated output
├── AGENTS.md              # intent: objective + output convention
└── data/                  # generated, gitignored
```

`.mcp.json` and `AGENTS.md` are the files a person maintains. Everything under `data/` is generated and gitignored, because extracted records usually hold names and emails.

## The repeat formula

1. Use an existing logged-in browser session.
2. Write `.mcp.json` granting one capability, scoped to the repo.
3. Write `AGENTS.md` with an objective, a source, and an output convention.
4. Let the agent generate the adapter; treat it as throwaway.
5. Gitignore the output.

The configuration is the durable asset. The adapter is not.

## Caveats

- The generated extractor is DOM-dependent and will break when the app changes. That is why it is disposable, not maintained.
- Only stage data you are entitled to access, and keep it out of version control.
- Review `.mcp.json` and `AGENTS.md`. That is where scope and intent live.

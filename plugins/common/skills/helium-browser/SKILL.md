---
name: helium-browser
description: >
  Open, check, test, or inspect webpages in the user's running Helium browser.
  Use when the user names Helium or requests browser interaction without
  specifying another browser or tool.
---

# Helium browser

Use the user's already-running Helium and its current profile, windows, and
tabs. Inspect the available browser tools before connecting. Prefer
`playwright-cli`, then another CLI that can attach to the existing Helium
session. If only suitable browser MCP tools are available, ask the user which
one to use and wait for their choice. If no tool can attach to Helium, report
the blocker. Use one automation tool at a time.

Open a URL in a new tab by default. When the user asks to reuse a tab, select
the requested tab or navigate the current tab. Keep other browser sessions
running. Never use `/browser`, `open`, `--cdp=chrome`, `http://localhost:9222`,
`close-all`, or `kill-all` for this workflow. Attach without creating a new
browser instance, profile, or isolated context.

With `playwright-cli`, run the requested command directly with `-s=helium`
first. If there is no active session, attach and retry the original command.
Use `tab-new <url>` by default, `tab-list` and `tab-select <index>` to select
an existing tab, or `goto <url>` to navigate the selected tab. Consult the
`playwright-cli` skill or CLI help for other commands.

For attachment with any tool, read
[Attach to Helium](references/attach.md).

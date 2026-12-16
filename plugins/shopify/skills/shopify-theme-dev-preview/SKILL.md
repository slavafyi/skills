---
name: shopify-theme-dev-preview
description: >
  Use this skill to start, open, reuse, or verify a local Shopify theme preview with
  `shopify theme dev`, including checking storefront changes in an existing browser
  tab. It resolves the store or environment, reuses the theme watcher when possible,
  and verifies the remote `preview_theme_id` in the browser profile already used for
  Shopify. Do not use for theme push, publish, production deploys, app or Hydrogen
  previews, or Liquid edits that do not require a running browser preview.
---

# Shopify theme development preview

Serve the current Shopify theme and verify the storefront in the user's running browser.

## Non-negotiables

1. Never verify through `http://127.0.0.1:9292` or another localhost URL. Use
   `https://<store>.myshopify.com/?preview_theme_id=<theme-id>`.
2. Reuse a `shopify theme dev` watcher whose working directory is this theme. Do not
   restart it just to pick up file changes; it already syncs them.
3. Never stop a watcher for another directory without explicit user approval.
4. Never print credentials or read an entire secret file into output. Refer to
   environment variables and TOML environment names, not secret values.
5. Never run `theme push`, `theme publish`, or add `--allow-live` in this workflow.
6. Reuse the user's running browser, session, and the profile they use for Shopify.
   Find existing Shopify tabs before opening a preview. Never create another browser,
   window, isolated context, or profile unless the user explicitly requests one.
7. Prefer Playwright CLI (`playwright-cli`) among tools that can attach to the running
   browser, then another suitable browser CLI. If only MCP tools can attach, explain
   that MCP is a discouraged fallback because no suitable CLI is available. Ask which
   tool to use and wait for the user's choice before connecting. If no suitable tool
   is available, report the blocker. Use one browser automation tool at a time.

## Workflow

### 1. Confirm the theme and inspect watchers

Confirm the working directory has a Shopify theme structure, including
`layout/theme.liquid`. Then inspect both the CLI process and its default port:

```bash
pgrep -fl 'shopify.*theme dev'
lsof -nP -iTCP:9292 -sTCP:LISTEN
```

For each candidate PID, resolve its working directory:

```bash
lsof -a -p <pid> -d cwd -Fn
```

- Same directory: reuse it and continue to step 3.
- Different directory: leave it running. If it occupies port 9292, select a verified
  free port and start this theme with `--port <port>`. Ask only if stopping the other
  watcher is actually necessary.
- No watcher for this directory: continue to step 2.

Do not treat a process name or open port alone as proof that the current theme is
served; the working directory must match.

### 2. Resolve configuration and start the watcher

Pick the command from the project files, in this order:

1. `.env.local` exists: its credentials are loaded automatically. Run:

   ```bash
   shopify theme dev
   ```

2. `shopify.theme.toml` exists: list only its environment headings:

   ```bash
   rg '^\[environments\.[^]]+\]$' shopify.theme.toml
   ```

   - One environment named `default`: run `shopify theme dev`.
   - One non-default environment: run `shopify theme dev -e <name>`.
   - Multiple environments and no requested target: ask which one to use, even when
     one is named `default`.

3. Neither file exists: check the selected store with `shopify theme info`. If none is
   selected and the store cannot be inferred safely, ask for the store and run
   `shopify theme dev --store <store>`.

Start the command in a long-running terminal or PTY so its output remains available.
Add `--port <port>` when step 1 found another project on 9292; the browser must still
use the remote preview URL. Wait for the success output before opening the browser. Do
not start a detached process whose logs and PID cannot be recovered.

### 3. Resolve the remote preview URL

Prefer the share URL printed by `shopify theme dev`:

```text
https://<store>.myshopify.com/?preview_theme_id=<theme-id>
```

Ignore the localhost preview URL. If reusing a watcher whose output is unavailable,
run `shopify theme list --role development --json` with the same environment or store
selection. Use the development theme's store domain and ID to construct the URL. If
the result is missing or ambiguous, do not guess; report what is known and ask for the
store or environment.

### 4. Connect to the running browser and select a preview tab

Inspect available tools and apply rule 7 before connecting. Follow the browser
skill or tool documentation for connection details.
Reuse an automation session only if it uses the selected tool and is attached to the
intended running browser. Otherwise attach to that browser without launching anything.

Follow [Preview tab selection](references/preview-tabs.md) before opening any URL,
even if the browser tool normally opens new tabs. Inspect all windows, reuse a
suitable storefront tab, or open the preview directly from the appropriate Shopify
tab in the same window and profile. Focus alone does not guarantee the profile.

Check the store domain and read the rendered theme before trusting a storefront tab
and after every navigation.

```js
window.Shopify?.theme ?? null
```

Verify `window.Shopify.theme.id` against the development theme ID before checking
the requested change. Shopify can remove `preview_theme_id` from the URL after it
records the preview selection. Report the observed theme ID and evidence for the
requested check, or explain what prevented verification.

If the storefront shows a password or login page, preserve the tab and ask the user to
complete access rather than requesting or exposing a password in output.

## Gotchas

- Shopify documents localhost as its hot-reload preview, but this workflow deliberately
  uses the remote share URL because localhost is unreliable for the intended browser
  verification and cannot preview checkout customizations.
- `shopify theme dev` only runs from a valid Shopify theme directory (or with a valid
  `--path`).
- A plain store URL can still show the development theme after the preview cookie is
  set. Always validate `window.Shopify.theme.id` before trusting an existing tab.
- Storefront password protection and Shopify CLI authentication are separate. Never
  pass a storefront password as `--password`; that flag is for Theme Access or Admin
  API credentials.

For current flags and configuration precedence, use Shopify's official
[`theme dev`](https://shopify.dev/docs/api/shopify-cli/theme/theme-dev) and
[theme environments](https://shopify.dev/docs/storefronts/themes/tools/cli/environments)
references.

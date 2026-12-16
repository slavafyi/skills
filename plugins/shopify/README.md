# Shopify

Skills for day-to-day Shopify development with coding agents.

## Skills

- [`shopify-theme-dev-preview`](skills/shopify-theme-dev-preview/SKILL.md) serves a
  local theme with `shopify theme dev` and verifies changes via the remote
  `preview_theme_id` URL (never localhost). It reuses the theme watcher and reads
  configuration from `.env.local` or `shopify.theme.toml`. In the user's running
  browser, it reuses a matching storefront tab. If only Shopify Admin is open, it
  opens the preview next to that tab in the same window and profile. It prefers
  Playwright CLI (`playwright-cli`), falls back to another suitable browser CLI,
  and asks before using MCP.

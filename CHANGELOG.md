# Changelog

## 0.2.1 — 2026-12-15

Packaging release. No change to how a campaign runs.

Fixed: the `identity` and `wave` command descriptions held an unquoted
colon. Claude Code reads them, but a strict YAML parser rejects the file,
and the Claude plugin directory uses one. Both are now quoted.

Added: a README inside the plugin folder (commands, folder layout, what
the plugin stores and where), the listing icon at
`.claude-plugin/icon.png`, the family mark under `assets/brand/`, and the
MIT LICENSE file that plugin.json already declared.

CI: `scripts/check-plugin.js` checks the frontmatter of every Markdown
file in the plugin folder on each push and pull request, and a tag push
cuts the GitHub release.

## 0.2.0 — 2026-08-04

Concierge entry (one call, consent-gated chaining). Scoped campaigns
(optional scope state key; extract-don't-invent conventions brief;
goal-weighted audit; light close-out reveal). UIA-driven capture (-Uia
route maps, -DumpUia trees) plus sample.py pixel sampling. First
campaign's retro folded into the command texts: mechanism-cost flags,
a11y order checks, restart-persistence question, the scoreboard law,
comment-drift close-out, verify-timing-twice, early state write, checklist
reuse. Reveal now owns the stage "reveal" transition. Lint tightened.

## 0.1.0 — 2026-08-03

Initial cut. Router, four stage commands (identity, audit, wave, reveal)
plus the read-only status reporter, state schema, winui-powershell capture
adapter, web-playwright adapter procedure. Dogfood target: 626 Mod
Launcher.

# Vibe Glow

**Take an app from working to wanted.**

Vibe Glow is a Claude Code plugin that runs a repeatable, gated UI beautification campaign on your app. A campaign can be app-wide, with an invented design language, or scoped to one area with a goal in your own words.

Start with `/vibe-glow:vibe-glow`. It asks whether you want a full glow-up or a focused fix, then runs each stage after you say yes. Consent is per stage: one yes runs one stage, and nothing advances on its own.

One yes can cover a lot. An audit of about 20 surfaces runs 10 to 14 Opus agents, and it quotes its size before it starts. A wave opens a pull request and merges it after review, the way your repo merges. An app-wide reveal runs your repo's own release flow to the end.

## Commands

| Command | What it does |
| --- | --- |
| `/vibe-glow:vibe-glow` | The concierge. One call starts or resumes a campaign, with no stage names to learn |
| `/vibe-glow:identity` | Stage 0. Invents a design language, or extracts conventions for a scoped fix |
| `/vibe-glow:audit` | Stage 1. Five review lenses plus a skeptic pass produce a verified findings register |
| `/vibe-glow:wave` | Stage 2. Runs one fix batch: branch, fix, pull request, review, merge, re-capture, re-review |
| `/vibe-glow:reveal` | Stage 3. The flagship look and a release app-wide, or a goal-check close-out when scoped |
| `/vibe-glow:status` | Read-only report of stage, scope, findings tallies, and next move |

## What is in this folder

- `commands/`: one file per command.
- `adapters/`: how the plugin captures screenshots as evidence.
  - `web-playwright/`: a procedure for browser apps, driven through the Playwright MCP tools. It has no script.
  - `winui-powershell/`: window capture for WinUI, WPF, and Win32 apps. `capture.ps1` saves window PNGs, in single, watch, or UI Automation route-map mode, and can dump UI Automation trees. `sample.py` crops a capture and walks pixel values. It needs Pillow, which is optional.
- `docs/`: the `state.json` schema, plus example state and route-map files.

## What it stores, and where

- `.vibe-glow/state.json` at your repo root: the campaign pointer. It is committed, so a campaign resumes across sessions and machines.
- A measuring-stick doc (design language or conventions brief), a findings register, and a capture checklist if your repo has none. All are committed.
- Screenshots in an evidence folder, default `docs/ui-evidence`. The identity stage adds a gitignore entry for it if one is missing, so evidence stays out of git.

`capture.ps1` writes its PNGs, and optional `.uia.txt` dumps, to the output folder you pass with `-OutDir`.

## Install

```text
/plugin marketplace add estevanhernandez-stack-ed/vibe-plugins
/plugin install vibe-glow@vibe-plugins
```

Then open your app and run `/vibe-glow:vibe-glow`.

## More

- [Repository README](https://github.com/estevanhernandez-stack-ed/vibe-glow/blob/master/README.md): operating laws and scope notes
- [CHANGELOG](https://github.com/estevanhernandez-stack-ed/vibe-glow/blob/master/CHANGELOG.md): release history
- [State schema](https://github.com/estevanhernandez-stack-ed/vibe-glow/blob/master/plugins/vibe-glow/docs/state-schema.md): the `state.json` keys
- [Vibe Plugins marketplace](https://github.com/estevanhernandez-stack-ed/vibe-plugins): the rest of the family

Built by [626Labs LLC](https://626labs.dev), Fort Worth, TX. MIT license.

# Contributing

This repo tells the story of how the scanner was designed, so every addition should say **what changed and why**, not just add files.

## Where things go

| Area | Folder | Owner |
|---|---|---|
| CAD (SolidWorks) | `cad/solidworks/` (flat, no subfolders) | Design |
| Motor control firmware | `firmware/` | Motor control |
| Camera / laser scanning software | `software/` | Scanning |
| Meeting notes | `meeting-notes/YYYY-MM-DD-topic.md` | Whoever took notes |
| Requirements, timeline, BOM | `docs/` | Anyone, keep them current |

## Rules

1. **Revisions get a suffix, not an overwrite.** `monoblock` → `monoblock_revB` → `monoblock_revC`. Applies to CAD and to any sketch or script that was tested on hardware.
2. **Log every change** in the change log of the folder's README (date, who, what, why). If it changes the design, also add it to `docs/design-timeline.md` under the right phase.
3. **New CAD file?** Add a row to `cad/README.md` and a preview image in `cad/previews/`.
4. **Meeting?** Copy `meeting-notes/TEMPLATE.md` and link it from `meeting-notes/README.md`.
5. **Push straight to `main`**, but pull first (`git pull --rebase`) so you don't overwrite someone else's work. One change per commit, with a message that says what changed.
6. **No secrets, no huge files.** No API keys or passwords. Large captures and videos stay on Drive; link them.

## Using Claude to contribute

Connect your GitHub at claude.ai/connect-github, then pick this repository in Claude Code or a Claude project. Claude reads `CLAUDE.md` in this repo automatically and follows these rules. A good request looks like:

> Add my pan-axis firmware from this zip as `firmware/ME102B_Gimbal_Final/`, update the firmware change log, and push it to main.

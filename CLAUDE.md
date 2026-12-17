# Notes for Claude

This repo documents the design history of a 5-axis laser projection scanner (ME 102B, Group 21): CAD iterations, firmware, scanning software and meeting notes. Read `CONTRIBUTING.md` and follow it.

- Commit and push straight to `main`. Pull first (`git pull --rebase`) so you don't overwrite a teammate's work, and keep each commit to one change with a clear message.
- Never rename or move files in `cad/solidworks/`: SolidWorks assemblies find parts by file name in that folder. New revisions get a `_revX` suffix.
- Every change gets a change-log row (date, who, what, why) in the folder's README. Design changes also go in `docs/design-timeline.md` under the right phase.
- New CAD file: add a row to `cad/README.md`. New meeting: copy `meeting-notes/TEMPLATE.md` and link it from `meeting-notes/README.md`.
- Arduino sketches go in `firmware/<SketchName>/` with the folder named like the `.ino`. Host code goes in `software/`.
- Don't commit secrets, build output, `__pycache__`, or files over ~10 MB.
- If the reason for a change isn't known, write "_(reason not recorded)_" rather than guessing.

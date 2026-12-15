# izzcad: the command line and agent skill

Setup puts `izzcad` on your PATH and installs the `izzcad` skill where agents look for it:

- Claude Code: `~/.claude/skills/izzcad`
- Codex and other skill-aware agents: `~/.agents/skills/izzcad`

Your agent reads the skill, runs `izzcad` commands and gets one JSON object back each time. No API key and no extra bill: your own agent plan is the only cost. To reinstall the skill after an update: `izzcad skills install`.

## The contract

- stdout is exactly one JSON object: `ok`, `command`, `data`, `warnings`, `problems` (each with `code`, `message`, `hint`), `next`, `_meta`.
- It never prompts.
- Exit code **0** done (including "waiting for approval"), **1** wrong or refused request, **2** PC or AutoCAD not ready (including drawing switched off or no serial key). `doctor` always exits 0.
- `next` tells the agent the follow-up command (for example the next page with `--cursor` or `--offset`).
- Common options: `--fields`, `--limit`, `--pretty`, `--full-paths` (your home folder is hidden by default).

## Commands

| To do this | Command |
| --- | --- |
| Is everything ready, and what to fix | `izzcad doctor` |
| AutoCAD reachable, which drawing, anything waiting | `izzcad status` |
| One-call overview of the drawing | `izzcad read inventory` |
| How many of each kind | `izzcad read count` |
| Check layers against your standard | `izzcad read audit` |
| Room areas | `izzcad read rooms` |
| Find text, also inside title blocks | `izzcad read text --contains KELUAR` |
| See part of the drawing as a picture | `izzcad snapshot --area 0,0,12000,8000` |
| Check a plan file before drawing | `izzcad check plan.json` |
| Draw a checked plan | `izzcad apply plan.json` |
| Undo one batch | `izzcad undo` |
| Every command | `izzcad commands` |

`--file plan.dxf` reads a DXF with no AutoCAD (reading only).

No command can approve, reject, save or switch drawing on. Those stay with you in the side panel.

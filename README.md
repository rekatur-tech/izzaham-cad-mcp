# Izzaham CAD: AI drafting assistant for AutoCAD

**MCP server · agent skill · command line (`izzcad`) · side panel**

**Izzaham CAD draws straight into the drawing open in AutoCAD.** Real lines, doors, text and dimensions on your own layers, with no export or import. The AI you already use reads the drawing, plans the work, and draws it once you switch drawing on. It also checks your plans against UBBL (Malaysia) and automates the repeat drafting work. You stay in control: off-standard work waits for your approval, and every batch is one Ctrl+Z.

[Try 7 days free](https://licence.rekatur.com/v1/trial) · [Buy (RM15 first 30 days)](https://rekatur.com/izzaham-cad#buy) · [Setup guide](https://rekatur.com/izzaham-cad-setup) · [Website](https://rekatur.com/izzaham-cad)

![Izzaham CAD side panel beside AutoCAD](screenshots/hero.png)

> **This repository holds documentation only.** Izzaham CAD is closed-source commercial software by REKATUR TECHNOLOGY ENTERPRISE (Malaysia). There is no source code here. You download the Windows installer after getting a serial key.

## Works with the AI you already use

| Way in | For | What you get |
| --- | --- | --- |
| **Side panel** | Anyone | A chat beside AutoCAD. Pick Claude Code, Codex or Antigravity on your own account, or an API key (Claude, ChatGPT, Gemini, DeepSeek, any OpenAI-compatible). Ask in English or Malay. |
| **MCP server** | Claude Desktop, Antigravity, any MCP client | 42 tools over stdio: read layers, text, blocks, counts, rooms and dimensions; see a picture of the drawing; look up UBBL and Bomba rules; plan, draw and undo. |
| **Agent skill + CLI** | Claude Code, Codex, other skill-aware agents | The `izzcad` skill teaches your agent; `izzcad` commands return one JSON object each. No API key and no extra bill. |

## What it does

- **Draws in your open drawing:** lines, polylines, doors, text, hatches and dimensions go straight into the DWG you have open, as normal AutoCAD objects you can edit. No file to export, convert or import.
- **Reads the drawing:** layer audit against your standard, counts of doors and windows, room names and areas, text search (including inside title blocks), dimensions, block attributes, a one-call inventory.
- **Checks the rules:** room sizes against UBBL by-law 39, submission sheet check, Bomba travel distance measured 300 mm clear of walls.
- **Automates drafting:** Quick draw (grid lines on wall centres, dimension walls, hatch areas, room name and area, number doors and windows), saved recipes you run again on the next drawing, and job plans for big jobs that you approve once.
- **Keeps to your layers:** standard work goes on the right layer at once; anything off the standard, or any change to work the AI did not draw, waits for you. Protected layers (title blocks, revisions, stamps) are never touched.
- **Traces PDFs:** copies a CAD PDF's lines into the drawing on reference layers you check before merging.
- **Never** starts, closes or saves AutoCAD, and never sends AutoCAD commands.

| | |
| --- | --- |
| ![Asking in Malay](screenshots/1-ask.png) | ![A change waiting for approval](screenshots/2-approve-preview.png) |
| Ask in English or Malay. Short requests are answered on your PC with no AI. | A change the AI planned waits for your approval, with a preview. |
| ![A picture of the drawing](screenshots/3-drawing-picture.png) | ![Quick draw](screenshots/4-quick-draw.png) |
| The AI sees the same picture of the drawing you do. | Quick draw: one-click jobs on your selection. |
| ![AutoCAD beside the panel](screenshots/5-beside-autocad.png) | |
| AutoCAD moves over to make room for the panel. | |

Screenshots use a made-up house drawn for this purpose.

## Requirements

- Windows 10 or 11 (64-bit)
- Full AutoCAD. Tested on AutoCAD 2027; 2022 and newer should work. **AutoCAD LT cannot be used** (it has no connection for other programs). Without AutoCAD you can still read a DXF copy.
- An AI: Claude Desktop, Claude Code, Codex, Antigravity, or an API key

## Install

1. Get a serial key: [try free for 7 days](https://licence.rekatur.com/v1/trial) (no card) or [start for RM15](https://licence.rekatur.com/v1/buy). The next page gives your key and the download link.
2. Close AutoCAD and run the setup file. Windows may say "Windows protected your PC" because the installer is new and not signed yet: click **More info**, then **Run anyway**.
3. Type your serial key when Setup asks. Setup connects Claude Desktop and Antigravity, installs the `izzcad` skill for Claude Code and Codex, and puts `izzcad` on your PATH.
4. Quit Claude fully (system tray, Quit) and open it again.

Full guide: [docs/setup.md](docs/setup.md).

## MCP server config

Setup adds this for you. To add it by hand, put this in Claude Desktop's `claude_desktop_config.json` (change `YOU` to your Windows user name):

```json
{
  "mcpServers": {
    "izzaham-cad": {
      "command": "C:\\Users\\YOU\\AppData\\Local\\Programs\\Izzaham CAD\\python\\python.exe",
      "args": ["-m", "izzaham_cad.mcp.server"]
    }
  }
}
```

The same file is in [examples/claude_desktop_config.json](examples/claude_desktop_config.json). The tool list is in [docs/mcp-tools.md](docs/mcp-tools.md).

## izzcad command line

```text
izzcad doctor                         # is everything ready? what to fix
izzcad status                         # AutoCAD reachable, which drawing, anything waiting
izzcad read inventory                 # one-call overview of the drawing
izzcad read audit                     # layers against your standard
izzcad read rooms                     # room names and areas
izzcad read text --contains KELUAR    # find text, also inside title blocks
izzcad snapshot --area 0,0,12000,8000 # part of the drawing as a picture
izzcad check plan.json                # check a plan before drawing
izzcad apply plan.json                # draw a checked plan
izzcad undo                           # undo one batch
```

Every command prints one JSON object (`ok`, `data`, `warnings`, `problems`, `next`) and never prompts. Exit code 0 means done (including "waiting for approval"), 1 a refused request, 2 PC or AutoCAD not ready. More in [docs/izzcad.md](docs/izzcad.md).

**No command, tool or AI can approve, reject, save or switch drawing on.** Those stay with you in the side panel.

## Price

- Free for 7 days, no card
- RM15 for the first 30 days, then RM30 a month or RM300 a year
- Pay online with Billplz (FPX online banking or card). Prices in Malaysian ringgit.

## Support

Email **hello@rekatur.com** with what `izzcad doctor` printed. We answer within one working day. This repository has no issue tracker.

[Terms, refunds and privacy](https://rekatur.com/izzaham-cad-terms)

## Licence

Documentation © REKATUR TECHNOLOGY ENTERPRISE. Izzaham CAD is proprietary software, all rights reserved; see [NOTICE.md](NOTICE.md). AutoCAD is a trademark of Autodesk, Inc. Izzaham CAD is not made by or affiliated with Autodesk.

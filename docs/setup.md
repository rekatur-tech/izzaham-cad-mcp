# Setup guide

The same guide, with pictures, is at [rekatur.com/izzaham-cad-setup](https://rekatur.com/izzaham-cad-setup).

## 1. Install

1. Get a serial key: [try free for 7 days](https://licence.rekatur.com/v1/trial) (no card) or [start for RM15](https://licence.rekatur.com/v1/buy). The next page has your key and the download link.
2. Close AutoCAD and run the Izzaham CAD setup file. Windows may say "Windows protected your PC" because the installer is new and not signed yet: click **More info**, then **Run anyway**.
3. Type your serial key when Setup asks. Setup then connects Claude Desktop and Antigravity, installs the izzcad skill for Claude Code and Codex, and puts `izzcad` on your PATH.
4. Quit Claude fully (system tray, Quit) and open it again.

You need Windows 10 or 11 (64-bit) and full AutoCAD. It is tested on AutoCAD 2027; 2022 and newer should work. AutoCAD LT cannot be used: it has no connection for other programs.

## 2. Side panel

Open **Izzaham CAD** from the Start menu. The panel sits on the right and AutoCAD moves over to make room. Pick your AI (Claude Code, Codex or Antigravity on your own account, or an API key) and ask in English or Malay, for example "berapa pintu" or "check standards". Short requests like counting doors are answered on your PC with no AI and no cost.

## 3. MCP server: Claude Desktop and Antigravity

Setup adds Izzaham CAD to Claude Desktop for you. In a new chat, ask "What drawing is open in AutoCAD?" and Claude calls Izzaham CAD's tools. The full list is in [mcp-tools.md](mcp-tools.md).

To add it by hand, use [examples/claude_desktop_config.json](../examples/claude_desktop_config.json) and change `YOU` to your Windows user name.

## 4. Agent skill and izzcad: Claude Code and Codex

Start any session with `izzcad doctor`, then ask your agent in plain words. See [izzcad.md](izzcad.md).

## 5. Automate the repeat work

- **Quick draw:** select in AutoCAD, click once. Grid lines on wall centres, dimension walls, hatch areas, room name and area, number doors and windows, Bomba travel distance.
- **Recipes:** save a list of Quick draw steps under a name and run it again on the next drawing.
- **Job plans:** for a big job, the AI shows the whole plan once. You approve once, it draws in batches, and each batch can be undone.
- **Without AutoCAD:** open a DXF copy on any PC to read, count and check it (drawing needs AutoCAD).

## 6. If something is wrong

Run `izzcad doctor`: it says what is missing and the step that fixes it. Still stuck? Email hello@rekatur.com with what doctor printed.

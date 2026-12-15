# MCP tools (42)

Izzaham CAD's MCP server runs over stdio: `python -m izzaham_cad.mcp.server`, using the Python that the installer puts in `%LOCALAPPDATA%\Programs\Izzaham CAD\python\`. Setup adds it to Claude Desktop and Antigravity for you.

Drawing tools are blocked until you switch **Drawing** on at the top of the side panel. No tool can approve, reject, save or switch drawing on.

## Reading (20)

| Tool | What it does |
| --- | --- |
| `cad_status` | Is AutoCAD reachable, which drawing, anything waiting |
| `cad_list_adapters` | Which CAD connections are available |
| `drawing_get_info` | Drawing name, size, counts |
| `drawing_get_units` | Units and scale |
| `layer_list` | Layers with colour, linetype and state |
| `entity_count` | How many of each kind, by layer or block |
| `entity_query` | Find objects by layer, kind, block or area |
| `entity_get` | Full details of one object |
| `block_list_references` | Block inserts and where they are |
| `block_get_attributes` | Attribute values (title blocks, tags) |
| `block_get_geometry` | What is drawn inside a block |
| `text_extract` | Text, MTEXT, tables and multileaders |
| `dimension_extract` | Dimensions and their values |
| `arch_room_schedule` | Rooms with area and a confidence per room |
| `arch_drawing_inventory` | One-call overview of an architectural drawing |
| `arch_classify_entities` | Walls, doors, windows and more, with the evidence |
| `arch_layer_audit` | Layers checked against your standard |
| `arch_layer_map` | How another firm's layers map to yours |
| `selection_get` | What you have selected in AutoCAD |
| `profile_list` | The drafting standards available |

## Showing (2)

| Tool | What it does |
| --- | --- |
| `view_show` | Highlights objects for a few seconds and zooms to them |
| `view_picture` | A picture of the drawing, the same one you see in the side panel |

## Drawing (9, off until you switch drawing on)

| Tool | What it does |
| --- | --- |
| `draw_guide` | How to plan a change under your standard |
| `draw_plan` | Checks a plan and says what will draw at once and what will wait |
| `draw_apply` | Draws a checked plan as one batch |
| `draw_status` | What is waiting for your approval |
| `draw_history` | Batches drawn so far |
| `draw_undo` | Undo one batch |
| `job_propose` | A plan for a big job that you approve once |
| `job_status` | Progress of an approved job |
| `draft_parts` | Proper doors, windows, stairs, grids and titles |

## Building rules (3)

| Tool | What it does |
| --- | --- |
| `rules_lookup` | UBBL 1984 (as amended to 2021) and state building by-laws, quoted word for word |
| `book_search` | Searches your own PDF books in the data folder |
| `council_sheets` | The sheets each council requires |

## Memory (5)

| Tool | What it does |
| --- | --- |
| `note_add`, `note_list`, `note_remove` | Notes per drawing or about you, kept on your PC, never in the drawing |
| `round_save`, `round_compare` | Save a drawing's state and compare it later |

## Attachments (3)

| Tool | What it does |
| --- | --- |
| `attachment_view` | Looks at a photo or PDF you attached in the side panel |
| `attachment_trace` | Copies a CAD PDF's lines into the drawing on Z-Trace- reference layers |
| `sketch_check_sizes` | Checks that sizes read off a sketch add up, and asks you about mismatches |

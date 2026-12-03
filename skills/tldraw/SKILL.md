---
name: tldraw
description: Work with the user's tldraw.com boards through the tldraw MCP server. Use when the user mentions tldraw, shares a tldraw.com/f/... link, or asks to find, read, screenshot, comment on, or draw on a whiteboard, diagram or canvas.
---

# tldraw

The `tldraw` MCP server (`https://mcp.tldraw.com/mcp`) reaches the tldraw.com boards the signed-in user can open. It needs a tldraw.com account and signs in over OAuth the first time a tool is called.

## Finding a board

- When the user gives a link like `https://www.tldraw.com/f/<slug>`, the board id is `<slug>`. Ignore the `?d=` viewport suffix.
- Otherwise call `search_boards`. Without a board id, don't guess one.

## Reading a board

Drill down from coarse to fine. Don't fetch every shape up front.

1. `get_board_info`: pages, and the people you can @mention.
2. `get_page_info`: the page's clusters (shapes grouped by nearness, containment and arrows), with their bounds.
3. `get_cluster_screenshot`: see clusters as an image. Handwriting and drawings can only be read this way.
4. `get_cluster_info`: the exact shapes and text, when they matter.

`get_page_info`, `get_cluster_info`, `get_cluster_screenshot` and `apply_ops` work through the user's open browser tab. If one says the board isn't open, ask the user to open `tldraw.com/f/<slug>`. Edits also need that page in view.

## Changing a board

- `apply_ops` edits shapes as the user. Give new shapes short ids, and change only what was asked.
- `create_board` and `rename_board` manage boards. `add_image` places an image whether or not the board is open.
- `write_comment` posts from the user's account, marked as left by their agent. Ask before commenting on someone else's board.
- Before editing, check which page the user has open (`get_user_state`). Edits land on that page.

## Problems

Report bugs or confusing behaviour with `send_feedback`.

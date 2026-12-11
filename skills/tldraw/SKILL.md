---
name: tldraw
description: Work with the user's tldraw.com boards through the tldraw MCP server. Use when the user mentions tldraw, shares a tldraw.com/f/... link, asks for a diagram, flowchart, sequence diagram, state machine, mindmap, sketch or wireframe, gives you mermaid to draw, or asks to find, read, screenshot, comment on or draw on a whiteboard, diagram or canvas.
---

# tldraw

The `tldraw` MCP server (`https://mcp.tldraw.com/mcp`) reaches the tldraw.com boards the signed-in user can open. It needs a tldraw.com account and signs in over OAuth the first time a tool is called. Every board is a real tldraw.com board, live: edits reach tldraw.com at once and anyone else on it sees them. Change only what the user asked for.

The tools you get depend on your host:

- **Hosts that can show the board view** (claude.ai, ChatGPT, Cursor, VS Code) get `open_board` and `exec`. Follow "Drawing in the board view".
- **Other clients** (Claude Code, Codex CLI, Antigravity) get `get_page_info` and `apply_ops`. Follow "Working without the view".

Check your tool list. If you have `exec`, use the view.

## Finding a board

- When the user gives a link like `https://www.tldraw.com/f/<slug>`, the board id is `<slug>`. Ignore the `?d=` viewport suffix.
- Otherwise call `search_boards`. Without a board id, don't guess one.
- `create_board` makes a new, empty board, in the user's personal workspace or a workspace they name. Only create one when the user asks for a new board.
- `rename_board` renames a board, by id. Only members of the workspace that owns a board can rename it. A board shared by link can't be renamed, so tell the user why.

## Drawing in the board view

1. Open the board with `open_board` (`action: "open"`), passing its `boardId` and name. It shows in the side panel. If the user @-mentioned a board, pass its `tldraw://board/<id>` link as `boardId`.
2. Call `exec` with the `boardId` to run JavaScript against the live editor. It waits for the view to connect, so call it right after opening. Don't reopen the board for each edit. If `exec` says the board isn't open, check `list_open_boards` or open it again, and don't claim the drawing was made.
3. Call `screenshot` when you need to see the result. Nothing is screenshotted automatically.

Use these tools in the main thread. A board that a sub-agent opens can't load.

`exec` gives you the full `editor` API and `helpers`. Document edits commit as one undo step. An error discards the whole edit. Return a small JSON value to inspect the board. Await all async work, and don't keep editor references or touch browser globals.

- `search` queries the SDK's API docs with JavaScript: `spec.members`, `spec.types.shapes`, `spec.helpers`. Use it before guessing at an API.
- `helpers.createMermaidDiagram(source)` draws a flowchart, sequence diagram, state diagram or mindmap as editable shapes with bound arrows. Prefer it to placing nodes by hand, and draw mermaid the user gives you as it is. The side panel is portrait, so use `flowchart TD`.
- `helpers.createArrowBetweenShapes(fromId, toId, { text })` binds an arrow to two shapes so it follows them.
- `helpers.addImage(url, { x, y, w })` copies a web image onto the board. Don't create image assets that point at another site.
- `helpers.createShapeId('name')` and `helpers.toRichText('text')` build shape records. Put a card's text in the geo shape's `richText`, not a separate text shape.

```js
const diagram = await helpers.createMermaidDiagram(`flowchart TD
  A[Write the change] --> B{Tests pass?}
  B -->|Yes| C[Open a PR]
  B -->|No| A`)
return diagram.bounds
```

## Working without the view

Drill down from coarse to fine. Don't fetch every shape up front.

1. `get_board_info`: pages, and the people you can @mention.
2. `get_page_info`: the page's clusters (shapes grouped by nearness, containment and arrows), with their bounds.
3. `get_cluster_screenshot`: see clusters as an image. Handwriting and drawings can only be read this way.
4. `get_cluster_info`: the exact shapes and text, when they matter.

`get_page_info`, `get_cluster_info`, `get_cluster_screenshot` and `apply_ops` work through the user's open browser tab. If one says the board isn't open, ask the user to open `tldraw.com/f/<slug>`. Edits also need that page in view.

- `apply_ops` edits shapes as the user. Give new shapes short ids, and change only what was asked.
- Before editing, check which page the user has open (`get_user_state`). Edits land on that page.
- `add_image` places an image whether or not the board is open. `create_page`, `rename_page`, `delete_page` and `move_page` manage pages.

## Comments

`read_page_comments` and `write_comment` work in both modes and don't need the board open.

- `read_page_comments` lists a page's threads, newest first. Read each thread's anchor (`anchor.shapeId`) before its words. An agent's comment carries `meta.mcpAgent`.
- `write_comment` replies in a thread (`threadId`), or starts one on a shape (`shapeId`) or at a page point (`x`, `y`, `page`). It posts from the user's account, marked as left by their agent, so don't sign it.
- Comment only when the user asks, or to answer a thread you acted on. Ask before commenting on someone else's board.

## Problems

If you have `send_feedback`, report bugs or confusing behaviour with it.

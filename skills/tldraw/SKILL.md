---
name: tldraw
description: Work with the user's tldraw.com boards through the tldraw MCP server. Use when the user mentions tldraw, shares a tldraw.com/f/... link, asks for a diagram, flowchart, sequence diagram, state machine, mindmap, sketch, wireframe or board, gives you mermaid to draw, or asks to find, read, screenshot, comment on or edit a whiteboard or canvas.
---

# tldraw

The `tldraw` MCP server (`https://mcp.tldraw.com/mcp`) reaches the tldraw.com boards the signed-in user can open. It needs a tldraw.com account and signs in over OAuth the first time a tool is called. Every board is a real tldraw.com board, live: edits reach tldraw.com at once and anyone else on it sees them. Change it only as the user asked. A view-only board opens read-only.

Find a board with `search_boards`, or create one with `create_board`. When the user gives a link like `https://www.tldraw.com/f/<slug>`, the board id is `<slug>`; ignore the `?d=` viewport suffix. Without a board id, don't guess one. If the user @-mentions a board, the message contains a `tldraw://board/<id>` link, which refers to that board.

To start a new board, call `create_board` with a name, and the workspace if the user named one (it defaults to their personal workspace). Only create a board when the user asks for a new one; otherwise find the existing board with `search_boards`.

To rename a board, call `rename_board` with its `boardId` and the new name. Only rename when the user asks. Only members of the workspace that owns a board can rename it; a board shared by link cannot be renamed, so tell the user why.

How you work on a board depends on whether this chat can show interactive views. If you're unsure, the tools will tell you.

## In a chat that can show interactive views

You draw by writing JavaScript that runs against a real tldraw editor. For a flowchart, sequence diagram, state machine, or mindmap, that JavaScript can be one call: write the diagram as mermaid and draw it with the `helpers.createMermaidDiagram` editor helper (see Diagrams from mermaid).

Open the board with `open_tldraw_board_in_thread`, passing its `boardId` (or `tldraw://board/<id>` link) and name, before writing drawing code. It opens in an interactive view in the thread; then call `exec` to draw on it. `exec` waits for the view to connect, so call it right after opening. The user can browse their boards from the tldraw entry in the global sidebar or thread side panel (`open_tldraw_home`).

Use the tldraw tools yourself, in the main thread; do not hand the drawing to a sub-agent. Some hosts don't let a view a sub-agent opened reach this server, so the board never loads.

Pass the board's `boardId` to every `exec` and `screenshot` call; `open_tldraw_board_in_thread` returns it, and the model context lists each open board. Do not reopen the board for each edit. If `exec` reports that the board is not open, use `list_open_boards`, or open it with `open_tldraw_board_in_thread`; do not claim the drawing was made.

## In a terminal or CLI

Where tools can't open an interactive view for the user, don't call `open_tldraw_home`, `open_tldraw_board_in_thread` or `search`. Call `exec` and `screenshot` only on a board that `list_open_boards` shows open in an interactive view elsewhere.

Otherwise give the user the board's tldraw.com link and ask them to open it in their browser, then work through their tab. Drill down from coarse to fine; don't fetch every shape up front.

1. `get_board_info`: the board's pages, and the people you can @mention.
2. `get_page_info`: a page's clusters (shapes grouped by nearness, containment and the arrows between them), with their bounds.
3. `get_cluster_screenshot`: see clusters as an image. Handwriting and drawings can only be read this way.
4. `get_cluster_info`: the exact shapes and text, when they matter.
5. `apply_ops`: edit the board as the user. Give new shapes short ids, and change only what was asked.

These need the board open in the user's tab, and `apply_ops` needs the page in view. If one says the board isn't open, ask the user to open it. `get_user_state` says what a user has selected and where they are looking; for the user themselves it reads their tldraw.com tab, so check it before editing to see which page they're on.

## On either path

These work whether or not the board is open:

- `create_page`, `rename_page`, `delete_page` and `move_page` manage a board's pages.
- `add_image` puts an image on a board, from a url, or from a local file you first upload to the URL `create_image_upload` gives you.
- `get_board_users` says who is on a board.
- `read_page_comments` and `write_comment` read and post comments (see Comments).
- `send_feedback` sends a bug report or other feedback to the tldraw team. Use it for bugs or confusing behaviour.

## Tools

- `search` — query the installed SDK's API documentation with JavaScript. Use `spec.members` (names, signatures, descriptions, categories, examples), `spec.types.shapes` (shape types and props), and `spec.helpers`. Return only the relevant entries, e.g. `return spec.members.filter(m => /createShape|alignShapes/.test(m.name))`.
- `search_boards` — find the user's tldraw.com boards by name; returns IDs for `open_tldraw_board_in_thread`.
- `create_board` — create a new, empty tldraw.com board in the user's personal workspace or a named workspace; returns its `boardId` for `open_tldraw_board_in_thread`.
- `rename_board` — rename a tldraw.com board, by `boardId`; returns the new and previous names.
- `read_page_comments` — list the comment threads on one page of a board, by `boardId` (see Comments).
- `write_comment` — post a comment on a board: a reply in a thread, or a new thread on a shape or at a point (see Comments).
- `exec` — run JavaScript against an open board, named by `boardId`, with the full `editor` API and `helpers`, whose functions are not globals (call `helpers.createShapeId(…)` or destructure them first): `createShapeId`, `toRichText`, `createArrowBetweenShapes(fromId, toId, { text?, bend? })`, which binds an arrow to two shapes so it follows them, `addImage(url, { x?, y?, w?, h?, id? })`, which puts an image from the web on the board (see Images), `createMermaidDiagram(source, options?)`, which draws a mermaid diagram as editable shapes (see Diagrams from mermaid), and the fallback comment helpers `getComments` and `addComment` (see Comments). Return a small JSON value to inspect the board. The result includes the board ID, return value, and record-change counts. Document edits commit together as one undo step. Errors discard the proposed edit, as does a change made meanwhile to anything the edit touches; reread the board before retrying a conflict.
- `screenshot` — explicitly inspect a board's page, viewport, or selection. To look closer at one area, pass `scope: 'bounds'` with `bounds` in page coordinates; each result gives the page area it covers. No screenshots are taken automatically. Use this when visual inspection is needed.

Await all asynchronous work in `exec`. Do not retain editor references, schedule work after returning, access browser globals, or perform external side effects. The temporary editor protects document edits, not network or browser side effects. Use `signal` to cooperate with cancellation. Prefer short, bounded operations. User-facing dialogs, undo history, and DOM-dependent operations belong in the app UI, not in scripts.

## Diagrams from mermaid

For a whole diagram drawn from its structure (a flowchart, sequence diagram, state machine, or mindmap), write mermaid and let `helpers.createMermaidDiagram(source, options?)` draw it rather than placing nodes and arrows by hand. It makes real, editable shapes: geo shapes and arrows bound to them, usually all in one group. A subgraph (or a compound state) is a rectangle geo shape with its nodes as children and its title in `richText`. Await it.

```js
const diagram = await helpers.createMermaidDiagram(`flowchart TD
  A[Write the change] --> B{Tests pass?}
  B -->|Yes| C[Open a PR]
  B -->|No| A`)
return diagram.bounds
```

- Supported kinds: `flowchart` (or `graph`), `sequenceDiagram`, `stateDiagram-v2`, and `mindmap`. Anything else (class, ER, gantt, pie, …) throws; build those from shapes.
- In the portrait side panel, a flowchart reads best top-down: `flowchart TD`, not `LR`.
- The diagram lands centred on the viewport. `options.blueprintRender.position` centres it on a page point instead, or puts its top-left corner there with `centerOnPosition: false`. It returns `{ rootShapeId, shapeIds, bounds }`: `rootShapeId` is the diagram's top-level shape: usually a group, or the one shape a diagram has at the top (a lone node, or a subgraph holding the rest). A second diagram placed from the first one's `bounds` does not overlap it; or put both in one source as `subgraph`s. A diagram placed wholly inside a frame goes into it; keep diagrams clear of frame edges, where one can be clipped by the frame or left beside it.
- Invalid source throws mermaid's parse error and draws nothing, which discards the whole `exec`; fix the source and run it again.
- When the user gives you mermaid (pasted into the chat, or from a file or doc), draw it with `createMermaidDiagram` as it is rather than rebuilding it by hand.
- It draws a new diagram. To change a diagram already on the board, edit its shapes.
- Users can paste mermaid onto the board themselves; it becomes shapes the same way.

## Images

To put an image from the web on the board, use `helpers.addImage(url, options?)`. Await it. It copies the image onto the board's own storage, so it shows in this view and on tldraw.com. Do not create an image asset whose `src` is another site's URL: this view cannot load it, and it shows as broken.

```js
const urls = ['https://example.com/a.jpg', 'https://example.com/b.jpg']
let y = 0
for (const url of urls) {
	const { bounds } = await helpers.addImage(url, { x: 0, y, w: 300 })
	y += bounds.h + 40
}
```

- `x`, `y` is the image's top-left corner; without them it is centred on the viewport. `w` or `h` sets its size, keeping the aspect ratio; with neither, the longer side is at most 800.
- It returns `{ shapeId, assetId, bounds }`. Pass `id` to name the shape.
- It throws when the URL is not a public http(s) image, is over 5 MB, or its host refuses, which discards the rest of that `exec`. When adding many images, add them in their own `exec` calls, or catch each failure and report which ones did not load.
- Use a direct image URL (one that serves the image itself), not the page it appears on.

## Comments

People leave comments on a board as pinned threads: each thread has an anchor saying what it is about (a shape, a point, or a region) and a conversation of comments. They are the board's own, the same ones tldraw.com shows. `read_page_comments` and `write_comment` both take the board's `boardId`, and neither needs the board to be open.

- `read_page_comments` lists one page's open threads, newest first, 20 at a time. Pass `page`, the page id (`page:…`) from the board's model context; without it, the tool reads the board's first page, which may not be the page the user is on. `includeResolved: true` adds resolved threads, and when the result has a `nextCursor`, passing it as `cursor` fetches the next 20. Read the anchor before the words: `anchor.shapeId` is the shape under discussion. Each comment has its author's name and `authorId`. An agent's comment carries `meta.mcpAgent`, naming the agent, and its author is the person the agent posted for, so `isCurrentUser` is true for your own earlier comments as well as the user's; check `meta.mcpAgent` to tell them apart.
- `write_comment` posts to one target: `threadId` replies in an open thread (a resolved one takes no replies: start a new thread), `shapeId` starts a thread pinned to a shape's corner, and `x`, `y` with `page` (the page id) start one at a page point. tldraw.com shows the comment as yours on the user's behalf, as in "ChatGPT / Ada", so do not sign the comment or say an agent wrote it, and leave `agentName` out. To mention a person, write `@[name](id)` with their id from `read_page_comments` (`authorId`) or the people `get_board_info` lists.

```
read_page_comments({ boardId, page: 'page:…' })
write_comment({ boardId, threadId: 'comment-thread:…', text: 'I widened both boxes to fit their labels.' })
```

Comment only when the user asks you to, or to answer a thread you acted on. A comment is visible to everyone on the board, and undoing an edit leaves it in place, so post it once the edit has landed. When the model context says the user mentioned you in a comment, it names the thread: reply there with `threadId`. `write_comment` refuses when the account cannot comment on the board, as on a view-only board; tell the user. Resolving, editing and deleting comments are for the user to do.

Use the `exec` helpers only when `read_page_comments` and `write_comment` are missing from your tools or the host refuses them. The helpers need the board to be open.

- `helpers.getComments()` returns the current page's threads, oldest first, resolved ones included (pass `{ pageId }` for another page). `position` is the pin's page point (a shape anchor's own `x`, `y` are 0–1 within the shape).
- `helpers.addComment(text, target)` posts as the signed-in user and opens the comment with an italic line saying an agent sent it. `{ threadId }` replies in an open thread; `{ shapeId }` starts a thread on a shape, and adding page coordinates `x`, `y` pins that spot on it; `{ x, y }` starts one at a page point. It returns `{ threadId, commentId }`.

Call `addComment` in its own `exec` call, after the one that makes the edit: when it throws, the whole script's edit is discarded with it. It throws when this connection cannot post comments (its link to tldraw.com is not signed in, or the account has not loaded); tell the user. `exec` adds comments only through `addComment` and refuses to change or remove comment records. Like every `exec`, `getComments` does not run on a view-only board.

## Shape format

Raw tldraw SDK records. No agent dialect.

```js
const { createShapeId, toRichText } = helpers
editor.createShape({
	id: createShapeId('box1'),
	type: 'geo',
	x: 100,
	y: 100,
	props: { geo: 'rectangle', w: 300, h: 200, richText: toRichText('Label') },
})
```

- The board usually opens in the thread side panel, which is tall and narrow: stack content vertically (flows top-to-bottom, columns over rows) so the whole drawing fits the panel without horizontal panning.
- A card and its words are one shape: put the text in the geo's `richText`.
- Choose your own ids with `createShapeId('name')` so later calls can refer to what you drew.
- Connect shapes with `helpers.createArrowBetweenShapes('box1', 'box2', { text: 'next' })` rather than positioning arrow endpoints by hand; the arrow stays attached when either shape moves.

## Valid style values

- `color`: black, grey, light-violet, violet, blue, light-blue, yellow, orange, green, light-green, light-red, red, white
- `fill`: none, semi, solid, pattern, fill, lined-fill
- `size`: s, m, l, xl · `font`: draw, sans, serif, mono
- `geo`: rectangle, ellipse, triangle, diamond, pentagon, hexagon, octagon, star, rhombus, oval, trapezoid, cloud, heart, x-box, check-box

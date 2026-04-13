# Doc — Cloud Documents

All Doc API calls use **USER identity**:

```bash
nyxid proxy request api-lark /docx/v1/...
```

The `lark-cli docs` commands use the user token by default. Wiki resolution uses `lark-cli wiki`.

---

## API Reference

### Create document from content

Create a new Lark cloud document from Lark-flavored Markdown content.

**Shortcut:**

```bash
# Create in personal space root
lark-cli docs +create --title "Project Plan" --markdown "## Goals\n\n- Goal 1\n- Goal 2"

# Create in a specific Drive folder
lark-cli docs +create --title "Meeting Notes" --folder-token fldcnXXXX \
  --markdown "## Agenda\n\n1. Status\n2. Plan"

# Create under a wiki node
lark-cli docs +create --title "Tech Spec" --wiki-node wikcnXXXX \
  --markdown "## API Overview"

# Create in a wiki space root
lark-cli docs +create --title "Overview" --wiki-space 7000000000000000000 \
  --markdown "## Project Overview"

# Create in personal knowledge base
lark-cli docs +create --title "Notes" --wiki-space my_library --markdown "## Notes"
```

**Parameters:**

| Param | Required | Description |
|-------|----------|-------------|
| `--markdown` | Yes | Document body in Lark-flavored Markdown |
| `--title` | No | Document title |
| `--folder-token` | No | Drive folder token (mutually exclusive with `--wiki-node`, `--wiki-space`) |
| `--wiki-node` | No | Wiki node token or URL (mutually exclusive with `--folder-token`, `--wiki-space`) |
| `--wiki-space` | No | Wiki space ID; special value `my_library` = personal knowledge base |

**Priority:** `--wiki-node` > `--wiki-space` > `--folder-token`

**Response:**

```json
{
  "doc_id": "doxcnXXXXXXXXXX",
  "doc_url": "https://example.feishu.cn/docx/doxcnXXXXXXXXXX",
  "message": "Document created successfully"
}
```

**Note:** When the document is created under `--wiki-node` or `--wiki-space`, `doc_url` may be a `/wiki/...` link. For follow-up operations that need a `docx` token (e.g. `docs +media-insert`), use `doc_id`, not `doc_url`.

When created as bot, the shortcut automatically grants the current user `full_access`. If no user identity is available, it reports the authorization was not completed.

---

### Get document content

Fetch the content of an existing document as Lark-flavored Markdown.

**Shortcut:**

```bash
# By URL
lark-cli docs +fetch --doc "https://xxx.feishu.cn/docx/Z1Fjxxx"

# By token
lark-cli docs +fetch --doc Z1Fjxxx

# Wiki URL (shortcut resolves automatically)
lark-cli docs +fetch --doc "https://xxx.feishu.cn/wiki/Z1Fjxxx"

# Paginated fetch for large documents
lark-cli docs +fetch --doc Z1Fjxxx --offset 0 --limit 50

# Human-readable output
lark-cli docs +fetch --doc Z1Fjxxx --format pretty
```

**Parameters:**

| Param | Required | Description |
|-------|----------|-------------|
| `--doc` | Yes | Document URL or token. Supports `/docx/` and `/wiki/` links. |
| `--offset` | No | Pagination offset |
| `--limit` | No | Page size |
| `--format` | No | `json` (default, includes `title`/`markdown`/`has_more`) or `pretty` |

**Response (JSON format):**

```json
{
  "title": "Document Title",
  "markdown": "## Section\n\nContent...\n<image token=\"Z1Fjxxx\" width=\"800\"/>\n",
  "has_more": false,
  "next_offset": null
}
```

Media in the returned Markdown appears as HTML tags:

- Images: `<image token="Z1Fjxxx" width="..." height="..." align="center"/>`
- Files: `<view type="1"><file token="Z1Fjxxx" name="spec.pdf"/></view>`
- Whiteboards: `<whiteboard token="wbcnxxx"/>`

To download media, extract the `token` and use `docs +media-download`.

---

### Update document (append / overwrite / replace / insert / delete)

Update an existing document. Supports 7 modes. Prefer targeted modes over `overwrite` to avoid losing images, comments, and other embedded content.

**Shortcut:**

```bash
# Append to end
lark-cli docs +update --doc "<doc_id_or_url>" --mode append \
  --markdown "## New Section\n\nContent"

# Replace a range (content-based selection)
lark-cli docs +update --doc "<doc_id>" --mode replace_range \
  --selection-with-ellipsis "old heading...old ending" \
  --markdown "## New Heading\n\nNew content"

# Replace a range (title-based selection — replaces entire section)
lark-cli docs +update --doc "<doc_id>" --mode replace_range \
  --selection-by-title "## Feature Description" \
  --markdown "## Feature Description\n\nUpdated content"

# Replace all occurrences of a string
lark-cli docs +update --doc "<doc_id>" --mode replace_all \
  --selection-with-ellipsis "Alice" \
  --markdown "Bob"

# Insert before matched content
lark-cli docs +update --doc "<doc_id>" --mode insert_before \
  --selection-with-ellipsis "## Danger Zone" \
  --markdown "> Warning: proceed carefully"

# Insert after matched content
lark-cli docs +update --doc "<doc_id>" --mode insert_after \
  --selection-with-ellipsis "code example" \
  --markdown "**Expected output:** result = 42"

# Delete a section
lark-cli docs +update --doc "<doc_id>" --mode delete_range \
  --selection-by-title "## Deprecated Section"

# Full overwrite (destructive — loses images, comments, history)
lark-cli docs +update --doc "<doc_id>" --mode overwrite \
  --markdown "# New Document\n\nAll-new content"

# Update title at the same time as content
lark-cli docs +update --doc "<doc_id>" --mode append \
  --markdown "## Changelog" --new-title "Document v2.0"
```

**Modes:**

| Mode | Description | `--markdown` required |
|------|-------------|----------------------|
| `append` | Append to end | Yes |
| `replace_range` | Replace matched range | Yes |
| `replace_all` | Replace all occurrences of a string | Yes (can be `""` to delete) |
| `insert_before` | Insert before matched range | Yes |
| `insert_after` | Insert after matched range | Yes |
| `delete_range` | Delete matched range | No |
| `overwrite` | Clear and rewrite entire document | Yes |

**Selection options (for modes that need a target):**

- `--selection-with-ellipsis "start...end"` — range match; `"exact text"` for single match
- `--selection-by-title "## Section Title"` — selects entire section from heading to next same-or-higher heading
- The two are mutually exclusive.

**Response:**

```json
{
  "success": true,
  "doc_id": "doxcnXXX",
  "mode": "append",
  "board_tokens": ["wbcnxxx"],
  "message": "Document updated successfully (append mode)",
  "log_id": "..."
}
```

`board_tokens` is only present when the update created new whiteboards. Use those tokens for subsequent whiteboard editing.

---

### Upload media to document (4-step orchestration)

Insert a local image or file at the end of a document. The `docs +media-insert` shortcut orchestrates all four steps: create block → upload file → set token → verify.

**Shortcut:**

```bash
# Insert image (default)
lark-cli docs +media-insert --doc doxcnXXX --file ./image.png

# Also accepts docx URL (extracts document_id automatically)
lark-cli docs +media-insert \
  --doc "https://xxx.feishu.cn/docx/doxcnXXX" \
  --file ./image.png

# Insert non-image file
lark-cli docs +media-insert --doc doxcnXXX --file ./spec.pdf --type file

# Image alignment and caption
lark-cli docs +media-insert \
  --doc doxcnXXX \
  --file ./architecture.png \
  --align center \
  --caption "Architecture diagram"
```

**Parameters:**

| Param | Required | Description |
|-------|----------|-------------|
| `--doc` | Yes | Document ID or `/docx/<id>` URL. **Does not accept `/wiki/...` URLs** — use `doc_id` from `+create` instead. |
| `--file` | Yes | Local file path (max 20 MB) |
| `--type` | No | `image` (default) or `file` |
| `--align` | No | Images only: `left` / `center` (default) / `right` |
| `--caption` | No | Images only: caption text |

**Response:**

```json
{
  "document_id": "doxcnXXX",
  "block_id": "doxcnXXX_block_yyy",
  "file_token": "boxbc_zzz",
  "file_name": "image.png",
  "type": "image"
}
```

**Image insertion decision:**

| Situation | Approach |
|-----------|----------|
| Public URL available | Use `<image url="https://..."/>` directly in `--markdown` of `+create` or `+update` |
| Local file | Use `docs +media-insert` after document exists |

---

### Download media from document

Download an image, file, or whiteboard thumbnail from a document.

**Shortcut:**

```bash
# Download image or file (type=media by default)
lark-cli docs +media-download --token "Z1Fjxxx" --output ./asset

# Explicit extension (skip auto-detect)
lark-cli docs +media-download --token "Z1Fjxxx" --output ./asset.png

# Download whiteboard thumbnail
lark-cli docs +media-download --type whiteboard --token "wbcnxxx" --output ./board
```

**Parameters:**

| Param | Required | Description |
|-------|----------|-------------|
| `--token` | Yes | `file_token` for images/files; `whiteboard_id` for whiteboards |
| `--output` | Yes | Local output path. Extension auto-detected from `Content-Type` if not provided. |
| `--type` | No | `media` (default) or `whiteboard` |

**Token sources** from `docs +fetch` output:

| Tag in Markdown | Token field |
|-----------------|-------------|
| `<image token="xxx" .../>` | `token` attribute |
| `<file token="xxx" name="..."/>` | `token` attribute |
| `<whiteboard token="xxx"/>` | `token` attribute |

---

## Common Pitfalls

**Wiki token requires resolution**

A `/wiki/TOKEN` URL cannot be used directly as a document token. Resolve it first:

```bash
lark-cli wiki spaces get_node --params '{"token":"wiki_token"}'
```

This returns `node.obj_type` and `node.obj_token`. Use `obj_token` for all subsequent Doc API calls. Only proceed with `docx.*` APIs when `obj_type == "docx"`.

| `obj_type` | Use API |
|------------|---------|
| `docx` | `docs +fetch` / `docs +update` |
| `doc` | `drive file.comments.*` only |
| `sheet` | `lark-sheets` |
| `bitable` | `lark-base` |

**Different doc types are handled differently**

`/docx/` and `/doc/` URLs both yield `file_token` directly. Only `/wiki/` requires resolution. The `+create`, `+fetch`, and `+update` shortcuts handle `/docx/` and `/wiki/` transparently; for `+media-insert`, avoid passing a `/wiki/` URL directly — use the `doc_id` returned by `+create` instead.

**Media insert is a multi-step operation**

`docs +media-insert` runs four internal steps: create a placeholder block → upload the file → set the `file_token` on the block → verify. If interrupted, the document may contain an empty block. Re-run the command or clean up manually.

`docs +update` can insert public-URL images inline in Markdown (`<image url="..."/>`); for local files, always use `docs +media-insert` as the second step after creating/fetching the document.

**overwrite destroys embedded content**

Using `--mode overwrite` clears the entire document and rewrites it from the provided Markdown. Images, whiteboard tokens, comments, and embedded tables become unrecoverable. Use targeted modes (`replace_range`, `append`, `insert_before/after`) instead. Only use `overwrite` when a full rebuild is intentional and the risks are acceptable.

**Whiteboard tokens are opaque**

`docs +update` can create new blank whiteboards (`<whiteboard type="blank"></whiteboard>`); the result includes `board_tokens`. The whiteboard content cannot be read back as Markdown — only a thumbnail can be downloaded via `docs +media-download --type whiteboard`. To edit whiteboard content, use the `lark-whiteboard` skill with the board token.

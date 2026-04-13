# Drive — Files & Folders

All Drive API calls use **BOT identity**:

```bash
nyxid proxy request api-lark-bot /open-apis/drive/v1/...
```

---

## API Reference

### List files

List contents of a folder.

**Method/Path:** `GET /open-apis/drive/v1/files`

**Params:**

| Field | Required | Description |
|-------|----------|-------------|
| `folder_token` | No | Folder token. Omit for root folder. |
| `page_size` | No | Max items per page (default 10, max 200) |
| `page_token` | No | Pagination cursor |

**CLI:**

```bash
lark-cli drive files list --params '{"folder_token":"fldbc_xxx","page_size":50}'
```

**Response:**

```json
{
  "files": [
    {
      "token": "boxbc_xxx",
      "name": "report.pdf",
      "type": "file",
      "parent_token": "fldbc_xxx",
      "created_time": "1700000000",
      "modified_time": "1700001000",
      "owner_id": "ou_xxx",
      "url": "https://example.feishu.cn/drive/file/boxbc_xxx"
    }
  ],
  "next_page_token": "...",
  "has_more": false
}
```

---

### Upload file

Upload a local file to a Drive folder. Uses the `drive +upload` shortcut (recommended) or the raw two-step prepare/finish API.

**Shortcut:**

```bash
lark-cli drive +upload --file ./report.pdf --folder-token fldbc_xxx
lark-cli drive +upload --file ./report.pdf --name "Q2 Summary.pdf" --folder-token fldbc_xxx
```

**Raw API (prepare step):**

`POST /open-apis/drive/v1/files/upload_prepare`

**Body:**

| Field | Required | Description |
|-------|----------|-------------|
| `file_name` | Yes | Target file name |
| `parent_type` | Yes | `"explorer"` for Drive folder |
| `parent_node` | Yes | Destination folder token |
| `size` | Yes | File size in bytes |

**Raw API (finish step):**

`POST /open-apis/drive/v1/files/upload_finish`

**Body:**

| Field | Required | Description |
|-------|----------|-------------|
| `upload_id` | Yes | Upload ID from prepare step |
| `block_num` | Yes | Number of uploaded blocks |

**Response (shortcut):**

```json
{
  "file_token": "boxbc_xxx",
  "url": "https://example.feishu.cn/drive/file/boxbc_xxx"
}
```

**Note:** When uploading as bot, the shortcut automatically grants `full_access` to the current user after upload. If no user identity is available locally, it reports that authorization was not completed.

---

### Download file

Download a Drive file to local disk.

**Shortcut:**

```bash
lark-cli drive +download --file-token boxbc_xxx --output ./report.pdf
lark-cli drive +download --file-token boxbc_xxx   # saves to current dir with original name
```

Extract `file_token` from a Drive URL:

```
https://xxx.feishu.cn/drive/file/boxbc_xxx
                              ^^^^^^^^^^^^
                              file_token
```

---

### Create folder

Create a new folder inside an existing Drive folder.

**Method/Path:** `POST /open-apis/drive/v1/files/create_folder`

**Body:**

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Folder name |
| `folder_token` | Yes | Parent folder token |

**CLI:**

```bash
lark-cli drive files create_folder --data '{"name":"2024 Archive","folder_token":"fldbc_xxx"}'
```

**Response:**

```json
{
  "token": "fldbc_yyy",
  "url": "https://example.feishu.cn/drive/folder/fldbc_yyy"
}
```

---

### Copy file

Copy a file to another location in Drive.

**Method/Path:** `POST /open-apis/drive/v1/files/:file_token/copy`

**Body:**

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Name for the copy |
| `type` | Yes | Source file type: `file` / `docx` / `doc` / `sheet` / `bitable` / `mindnote` / `slides` |
| `folder_token` | Yes | Destination folder token |

**CLI:**

```bash
lark-cli drive files copy \
  --params '{"file_token":"boxbc_xxx"}' \
  --data '{"name":"report_copy.pdf","type":"file","folder_token":"fldbc_yyy"}'
```

**Response:**

```json
{
  "file": {
    "token": "boxbc_zzz",
    "name": "report_copy.pdf",
    "type": "file"
  }
}
```

---

### Move file

Move a file or folder to a different location. Folder moves are async.

**Shortcut:**

```bash
# Move a file
lark-cli drive +move --file-token boxbc_xxx --type file --folder-token fldbc_yyy

# Move a docx document
lark-cli drive +move --file-token doxcn_xxx --type docx --folder-token fldbc_yyy

# Move a folder (async — shortcut polls automatically)
lark-cli drive +move --file-token fldbc_xxx --type folder --folder-token fldbc_yyy

# Move to root (omit --folder-token)
lark-cli drive +move --file-token boxbc_xxx --type file
```

**Supported types:** `file` / `docx` / `doc` / `sheet` / `bitable` / `mindnote` / `slides` / `folder`

If the folder move does not complete within the polling window, the shortcut returns `ready=false`, `timed_out=true`, and `next_command`. Continue with:

```bash
lark-cli drive +task_result --scenario task_check --task-id <TASK_ID>
```

---

### Delete file

Delete a file or folder (async for folders).

The move shortcut also covers folder deletion via `task_check`. For individual file deletion use the native API:

**Method/Path:** `DELETE /open-apis/drive/v1/files/:file_token`

**Params:**

| Field | Required | Description |
|-------|----------|-------------|
| `type` | Yes | File type (same values as move) |

**CLI:**

```bash
lark-cli schema drive.files.delete   # check param structure first
```

---

### Get file metadata

Retrieve metadata for one or more files by token.

**Method/Path:** `POST /open-apis/drive/v1/metas/batch_query`

**Body:**

| Field | Required | Description |
|-------|----------|-------------|
| `request_docs` | Yes | Array of `{doc_token, doc_type}` objects |
| `with_url` | No | Whether to include the file URL |

**CLI:**

```bash
lark-cli drive metas batch_query --data '{
  "request_docs": [
    {"doc_token":"boxbc_xxx","doc_type":"file"},
    {"doc_token":"doxcn_xxx","doc_type":"docx"}
  ],
  "with_url": true
}'
```

**Response:**

```json
{
  "metas": [
    {
      "doc_token": "boxbc_xxx",
      "doc_type": "file",
      "title": "report.pdf",
      "owner_id": "ou_xxx",
      "create_time": "1700000000",
      "latest_modify_time": "1700001000",
      "url": "https://example.feishu.cn/drive/file/boxbc_xxx"
    }
  ]
}
```

**Required scope:** `drive:drive.metadata:readonly`

---

### Add comment

Add a full-document or selection-based (local) comment to a document.

**Shortcut:**

```bash
# Full-document comment (default when no selection is specified)
lark-cli drive +add-comment \
  --doc "https://example.larksuite.com/docx/<DOC_ID>" \
  --content '[{"type":"text","text":"Please add release notes"}]'

# Explicit full-document comment (also works on old /doc/ URLs and wiki links resolving to doc/docx)
lark-cli drive +add-comment \
  --doc "https://example.larksuite.com/doc/<DOC_ID>" \
  --full-comment \
  --content '[{"type":"text","text":"Background context needed"}]'

# Selection-based (local) comment — docx and wiki-resolving-to-docx only
lark-cli drive +add-comment \
  --doc "https://example.larksuite.com/docx/<DOC_ID>" \
  --selection-with-ellipsis "process flow" \
  --content '[{"type":"text","text":"Please elaborate on this step"}]'

# Selection by known block ID (skips MCP locate step)
lark-cli drive +add-comment \
  --doc "<DOCX_TOKEN>" \
  --block-id "<BLOCK_ID>" \
  --content '[{"type":"text","text":"Comment content"}]'

# Rich content: text + @user + link
lark-cli drive +add-comment \
  --doc "https://example.larksuite.com/docx/<DOC_ID>" \
  --content '[{"type":"text","text":"Please "},{"type":"mention_user","text":"ou_xxx"},{"type":"text","text":" review, see "},{"type":"link","text":"https://example.com"}]'

# Wiki URL (shortcut resolves to real doc/docx token automatically)
lark-cli drive +add-comment \
  --doc "https://example.larksuite.com/wiki/<WIKI_TOKEN>" \
  --content '[{"type":"text","text":"Full-doc comment via wiki link"}]'
```

**Underlying raw API:** `POST /open-apis/drive/v1/files/:file_token/new_comments`

**Body:**

| Field | Required | Description |
|-------|----------|-------------|
| `file_type` | Yes | `"docx"` or `"doc"` |
| `reply_elements` | Yes | Array of `{type, text}` elements. `type`: `text` / `mention_user` / `link` |
| `anchor.block_id` | No | Omit for full-document comment; include for selection-based comment |

**Comment modes:**

| Mode | Flag | Supported doc types |
|------|------|---------------------|
| Full-document (`whole_comment`) | No flag (default), or `--full-comment` | `docx`, `doc`, wiki resolving to `doc`/`docx` |
| Selection-based (local) | `--selection-with-ellipsis` or `--block-id` | `docx` and wiki resolving to `docx` only |

---

### List comments

Retrieve paginated comment cards for a document.

**Method/Path:** `GET /open-apis/drive/v1/files/:file_token/comments`

**Params:**

| Field | Required | Description |
|-------|----------|-------------|
| `file_type` | Yes | `"docx"` or `"doc"` |
| `is_whole` | No | Filter by full-document comments (`true`) or selection-based (`false`) |
| `is_solved` | No | Filter resolved comments |
| `page_size` | No | Default 10, max 100 |
| `page_token` | No | Pagination cursor |

**CLI:**

```bash
lark-cli drive file.comments list \
  --params '{"file_token":"doxcn_xxx","file_type":"docx","page_size":50}'
```

**Response:**

```json
{
  "items": [
    {
      "comment_id": "cmt_xxx",
      "is_whole": false,
      "is_solved": false,
      "create_time": 1700000000,
      "reply_list": {
        "replies": [
          {
            "reply_id": "rep_xxx",
            "content": { "elements": [{"type":"text","text":"First reply (= the comment itself)"}] },
            "create_time": 1700000000
          }
        ],
        "has_more": false
      }
    }
  ],
  "has_more": false,
  "page_token": "..."
}
```

**Counting semantics:**

- **Number of comment cards** = `items.length`
- **Number of replies** (excluding original comment) = sum of all `reply_list.replies.length` minus `items.length`
- **Total interactions** = sum of all `reply_list.replies.length`
- If `item.has_more=true`, call `drive file.comment.replys list` to paginate that card's replies before counting

---

### Reply to comment

Add a reply to an existing comment card.

**Method/Path:** `POST /open-apis/drive/v1/files/:file_token/comments/:comment_id/replies`

**CLI:**

```bash
lark-cli drive file.comment.replys create \
  --params '{"file_token":"doxcn_xxx","comment_id":"cmt_xxx"}' \
  --data '{"content":{"elements":[{"type":"text","text":"Reply content"}]}}'
```

**Restrictions (check before replying):**

- `is_whole=true` (full-document comment) — replies not supported
- `is_solved=true` (resolved comment) — replies not supported

Do not automatically find another comment to reply to if the target is restricted; surface the restriction to the user instead.

---

### Export document (async with polling)

Export a `doc` / `docx` / `sheet` / `bitable` to a local file. The operation is async; the shortcut polls automatically.

**Shortcut:**

```bash
# Export docx as PDF
lark-cli drive +export \
  --token "<DOCX_TOKEN>" \
  --doc-type docx \
  --file-extension pdf

# Export sheet as xlsx
lark-cli drive +export \
  --token "<SHEET_TOKEN>" \
  --doc-type sheet \
  --file-extension xlsx \
  --output-dir ./exports

# Export sheet/bitable as CSV (sub_id required)
lark-cli drive +export \
  --token "<SHEET_TOKEN>" \
  --doc-type sheet \
  --file-extension csv \
  --sub-id "<SUB_ID>"
```

**Supported format matrix:**

| `--doc-type` | `--file-extension` |
|---|---|
| `doc` | `docx` / `pdf` |
| `docx` | `docx` / `pdf` / `markdown` |
| `sheet` | `xlsx` / `csv` |
| `bitable` | `xlsx` / `csv` |

If the built-in poll (10 × 5 s) times out before completion, the shortcut returns `ready=false`, `timed_out=true`, `ticket`, and `next_command`. Continue:

```bash
# Step 2: poll task
lark-cli drive +task_result \
  --scenario export \
  --ticket "<TICKET>" \
  --file-token "<SOURCE_DOC_TOKEN>"

# Step 3: download result
lark-cli drive +export-download \
  --file-token "<EXPORTED_FILE_TOKEN>" \
  --output-dir ./exports
```

**Raw API:** `POST /open-apis/drive/v1/export_tasks`

**Body:**

| Field | Required | Description |
|-------|----------|-------------|
| `file_extension` | Yes | Target format |
| `token` | Yes | Source document token |
| `type` | Yes | Source document type |
| `sub_id` | Conditional | Required when exporting sheet/bitable as CSV |

---

### Import file as cloud document

Import a local file and convert it to a Lark cloud document (`docx` / `sheet` / `bitable`).

**Shortcut:**

```bash
lark-cli drive +import --file ./README.md --type docx
lark-cli drive +import --file ./data.xlsx --type sheet
lark-cli drive +import --file ./data.csv --type bitable --folder-token <FOLDER_TOKEN> --name "Import"
```

**Supported conversions:**

| Local extension | Import as |
|---|---|
| `.docx` `.doc` `.txt` `.md` `.html` | `docx` |
| `.xlsx` `.csv` | `sheet` or `bitable` |
| `.xls` | `sheet` |

**Size limits:** `.docx`/`.doc` → 600 MB; `.xlsx` → 800 MB; `.txt`/`.md`/`.html`/`.csv`/`.xls` → 20 MB; `.csv` to `bitable` → 100 MB.

The shortcut runs the full flow internally: upload → create import task → poll. If polling times out:

```bash
lark-cli drive +task_result --scenario import --ticket <TICKET>
```

On success, `task_result` returns `token` and `url` for the created cloud document.

---

### File permissions / members

**Add a collaborator:**

`POST /open-apis/drive/v1/permissions/:token/members`

**Body:**

| Field | Required | Description |
|-------|----------|-------------|
| `member_type` | Yes | `"openid"` / `"unionid"` / `"email"` / `"departmentid"` |
| `member_id` | Yes | ID value |
| `perm` | Yes | `"view"` / `"edit"` / `"full_access"` |
| `type` | Yes | File type (e.g. `"docx"`) |

**CLI:**

```bash
lark-cli drive permission.members create \
  --params '{"token":"doxcn_xxx","type":"docx"}' \
  --data '{"member_type":"openid","member_id":"ou_xxx","perm":"full_access","type":"docx"}'
```

**Check if user has permission:**

`GET /open-apis/drive/v1/permissions/:token/members/auth`

```bash
lark-cli drive permission.members auth \
  --params '{"token":"doxcn_xxx","type":"docx","action":"edit"}'
```

**Required scopes:**

| Operation | Scope |
|-----------|-------|
| Add member | `docs:permission.member:create` |
| Check permission | `docs:permission.member:auth` |
| Transfer owner | `docs:permission.member:transfer` |

---

## Common Pitfalls

**Comment modes: full-document vs selection-based**

- Full-document comments (`is_whole=true`) are created by omitting `anchor` (or passing `--full-comment`). They work on `docx`, `doc`, and wiki links resolving to either.
- Selection-based comments require `anchor.block_id` (via `--selection-with-ellipsis` or `--block-id`). They only work on `docx` (or wiki resolving to `docx`). Old `doc` URLs do not support selection-based comments.

**Resolved comments and full-document comments do not support replies**

Before calling `file.comment.replys create`, check `is_solved` and `is_whole`. If either is `true`, surface the restriction to the user — do not silently pick a different comment.

**Export is async: create task → poll → download**

`drive +export` polls automatically but has a finite window. Always handle the `timed_out=true` path:

1. `drive +export` — if complete, downloads locally; otherwise returns `ticket`
2. `drive +task_result --scenario export --ticket <T> --file-token <F>`
3. `drive +export-download --file-token <EXPORTED_TOKEN>`

**Wiki links must be resolved before use**

A `/wiki/TOKEN` URL cannot be used directly as `file_token`. Resolve it first:

```bash
lark-cli wiki spaces get_node --params '{"token":"wiki_token"}'
# Returns node.obj_type and node.obj_token — use obj_token for subsequent Drive/Doc API calls
```

**Comment counting semantics**

`drive file.comments list` returns comment *cards* (`items`), not flat messages. Each card's first reply is the comment itself. Count cards as `items.length`; count replies as `Σ replies.length − items.length`; count total interactions as `Σ replies.length`. If a card has `has_more=true`, paginate `file.comment.replys list` for that card before summing.

**Import/export type constraints**

Extension and target type must match. `.md` files cannot be imported as `sheet`. `.csv` cannot be imported as `docx`. Mismatch returns a validation error before upload.

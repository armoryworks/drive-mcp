# @armoryworks/drive-mcp

An [MCP](https://modelcontextprotocol.io/) server that gives AI agents full lifecycle control over
Google Drive, Docs, and Sheets — create, read, update, delete, restructure, share, and export.

Built by [Armory Works Technology, LLC](https://armoryworks.com) for use with
[Forge](https://forge.armoryworks.com) and adopted internally for organizing the firm's own Google
Workspace. MIT licensed; reuse freely.

## What this is for

Google ships an official Drive MCP that is intentionally conservative: read and create only, no
destructive operations, no in-place edits. That is defensible for a public default — but it means
an AI agent helping you organize your Drive can create folders and copy files, yet cannot delete
the duplicates it created, fix metadata, restructure a document, or share work with collaborators.

This server closes that gap: 54 tools spanning the operations a working agent actually needs. It is
single-user by design — you install it on your own machine with your own OAuth credentials. It is
not a multi-tenant service.

## Requirements

- Node.js 20 or newer
- A Google account, and your own Google Cloud project with OAuth credentials (see
  [docs/oauth-setup.md](./docs/oauth-setup.md))
- An MCP client — Claude Desktop, Claude Code, or anything else that speaks MCP over stdio

## Quick start

### 1. Install

```bash
npm install -g @armoryworks/drive-mcp
```

Or skip the global install and let your MCP client spawn it on demand with `npx`.

### 2. One-time OAuth setup

You need your own Google Cloud project and OAuth credentials. This is a Google requirement; it
ensures *your* tokens stay under *your* control.

```bash
npx -y -p @armoryworks/drive-mcp armoryworks-drive-mcp-auth
```

The first run tells you exactly where to put your `credentials.json` and walks you through the
consent flow. Tokens are saved to `~/.armoryworks/drive-mcp/tokens.json` (mode 0600) and refresh
automatically. See [docs/oauth-setup.md](./docs/oauth-setup.md) for the full step-by-step.

### 3. Wire into your client

For Claude Desktop, add this to `claude_desktop_config.json` (Settings → Developer → Edit Config);
the same block is in [examples/claude_desktop_config.json](./examples/claude_desktop_config.json):

```json
{
  "mcpServers": {
    "armoryworks-drive": {
      "command": "npx",
      "args": ["-y", "@armoryworks/drive-mcp"]
    }
  }
}
```

On Windows the spawn may need a `cmd /c` wrapper:

```json
{
  "mcpServers": {
    "armoryworks-drive": {
      "command": "cmd.exe",
      "args": ["/c", "npx.cmd", "-y", "@armoryworks/drive-mcp"]
    }
  }
}
```

Restart the client. The tools appear in any new conversation.

## Tools

### Read
| Tool | What it does |
|---|---|
| `get_document` | Read a Doc's paragraph structure, text, and indices. **Use this before editing.** |
| `get_spreadsheet` | Read a Sheet's tabs, values, and ranges. |
| `get_file_metadata` | Owner, size, mime type, parents, and sharing state for any file. |

### Drive
| Tool | What it does |
|---|---|
| `move_file` | Change a file's parent folder. |
| `rename_file` | Change a file's title (ID stays stable). |
| `delete_file` | Move a file or folder to Trash. Recoverable from the Drive UI for 30 days. |
| `restore_file` | Restore a trashed file. |
| `list_folder` | List a folder's contents. |
| `create_folder` | Create a new folder inside a parent. |
| `create_doc` | Create a new Google Doc with optional initial content. |
| `create_sheet` | Create a new spreadsheet with a named first tab. |
| `copy_file` | Copy, with optional rename and target folder, in one call. |
| `search_files` | Search by name, full text, mime type, parent, modification time, or raw query. |

### Docs
| Tool | What it does |
|---|---|
| `find_and_replace` | Sweep a Doc replacing one string with another. Supports `dry_run`. |
| `append_to_doc` | Append text to the end of a Doc. |
| `insert_at_heading` | Insert content at a specific anchor by exact text. |
| `apply_text_style` | Bold, italic, underline, or color on every occurrence. |
| `apply_paragraph_style` | Heading level, alignment, indent, and line spacing on a paragraph. |
| `delete_paragraph` | Remove a whole paragraph cleanly, including its newline. |
| `insert_table` | Insert an N×M empty table at an anchor. |
| `update_table_cell` | Set the content of a specific table, row, and column. |
| `insert_image` | Embed an image from a URL at an anchor. |
| `apply_list_style` | Promote a paragraph to a bulleted or numbered list. |

### Sheets
| Tool | What it does |
|---|---|
| `append_row` | Append a row to the bottom of a tab. |
| `update_cell` | Set a single cell via A1 notation. |
| `update_range` | Set a 2D range of cells. |
| `find_and_replace_in_sheet` | Sheet-wide or whole-spreadsheet find and replace. Supports `dry_run`. |
| `add_sheet` / `delete_sheet` / `rename_sheet` | Tab management. |
| `format_range` | Bold, color, alignment, and number format on a range. |
| `delete_rows` / `delete_columns` / `insert_rows` / `insert_columns` | Structural row and column operations. |
| `create_chart` | Add a chart (column, bar, line, area, pie, scatter, combo, histogram) sourcing a range. |
| `add_data_validation` | Dropdown lists, number ranges, and custom-formula validation. |

### Permissions
| Tool | What it does |
|---|---|
| `share_file` | Share with a user, group, domain, or anyone at a given role. |
| `list_permissions` | List the ACL on a file. |
| `revoke_permission` | Revoke a permission by ID (self-lockout protected). |
| `create_share_link` | Generate a public anyone-with-link URL. |

### Batch
| Tool | What it does |
|---|---|
| `batch_doc_update` | Bundle multiple Doc edits into one atomic batchUpdate call. |
| `batch_sheet_update` | Bundle multiple Sheet edits (values and structural). |
| `batch_move` | Move many files in one call. Supports `dry_run`. |
| `batch_delete` | Trash up to 100 files in one call. Supports `dry_run`. |

### Comments and review
| Tool | What it does |
|---|---|
| `add_comment` | Add a comment to a file. |
| `list_comments` | List comments, filtered by resolved or deleted state. |
| `resolve_comment` | Mark a comment resolved. |
| `accept_all_suggestions` / `reject_all_suggestions` | Registered but always return a structured error: the Docs API has no bulk accept or reject. Handle suggestions in the document UI, or target individual `suggestionId`s through the raw API. |

### Exports
| Tool | What it does |
|---|---|
| `export_to_pdf` | Export a Doc, Sheet, or Slides file to PDF (base64 bytes). |
| `export_to_docx` | Export a Doc to Microsoft Word. |
| `export_to_xlsx` | Export a Sheet to Microsoft Excel. |
| `get_thumbnail` | Get a short-lived thumbnail link. |

## Safety

This server can move files to Trash, change permissions, and overwrite content. The threat model
is **agent misbehavior or accidental misuse**, not a malicious actor — anyone with filesystem
access to your machine already has your tokens.

It runs safe by default. Dangerous capabilities (public sharing, arbitrary image URLs, large
content inserts) require explicit opt-in through an environment variable, one control at a time.

### Always on, cannot be disabled

- **No permanent deletion.** `delete_file` and `batch_delete` only Trash. Recovery happens through
  the Drive UI within 30 days. Permanent deletion is intentionally not exposed and must be done by
  the user directly in Drive.
- **Self-lockout protection.** `revoke_permission` refuses to revoke your own access unless
  `force_revoke_self: true`.
- **Per-tool rate limits.** `batch_delete` 5/min, `delete_file` 30/min, `revoke_permission` 20/min,
  `share_file` 50/min, `create_share_link` 20/min.
- **Per-document rate limit.** Any one file: 60 modifications per minute (configurable). Catches
  agent loops on a single document.
- **Session destructive-op budget.** 500 destructive operations per server process (configurable).
  Forces a restart when an agent is doing a lot.
- **Replay detection.** Identical tool and arguments within a 2-second window are refused. Catches
  retry loops.
- **Body-size cap on inserts.** Text inserts capped at 256 KiB by default.
- **Audit logging.** Every destructive operation writes a structured line to stderr. Set
  `LOG_LEVEL=info` for the full audit trail; `AUDIT_WEBHOOK_URL` posts the same events to a URL.
- **Dry-run mode** on `batch_move`, `batch_delete`, `find_and_replace`, and
  `find_and_replace_in_sheet`.

### Recommended practice

- Keep a periodic Drive backup (Google Takeout or a third-party tool). Trash is not a backup, and
  30 days is not forever. `BACKUP_BEFORE_DESTRUCTIVE` snapshots files before content edits but
  does not replace whole-drive backups.
- Use `dry_run: true`, or `DRY_RUN_ALL=true` for a whole session, on bulk operations touching more
  than a few files.
- Run with `LOG_LEVEL=info` for a complete record of destructive actions.
- For high-stakes work, run with `READ_ONLY=true` first so the agent can plan, then re-run without
  it once you have reviewed the plan.

## Configuration

All configuration is by environment variable. Every value is read once at startup.

### Paths and logging

| Variable | Default | Effect |
|---|---|---|
| `ARMORYWORKS_DRIVE_MCP_HOME` | `~/.armoryworks/drive-mcp` | Where `credentials.json` and `tokens.json` live. |
| `ARMORYWORKS_DRIVE_MCP_OAUTH_PORT` | `8765` | Local redirect listener port used during the auth flow. |
| `LOG_LEVEL` | `warn` | One of `debug`, `info`, `warn`, `error`, `silent`. |

### Fail-closed defaults — set these to loosen

| Variable | Default (safe) | What it controls |
|---|---|---|
| `ALLOW_PUBLIC_SHARING` | `false` (deny) | Set `true` to allow `share_file` with `type=anyone` and `create_share_link`. |
| `INSERT_IMAGE_ALLOWED_HOSTS` | `drive.google.com,lh3.googleusercontent.com,googleusercontent.com` | Allowlist for `insert_image` URLs. Set `*` to allow any host (not recommended). |
| `INSERT_IMAGE_REQUIRE_HTTPS` | `true` | Set `false` to permit plain-HTTP image URLs. |
| `BACKUP_BEFORE_DESTRUCTIVE` | `true` | Set `false` to skip automatic backups before destructive content edits. Backups land in `_drive-mcp-backups/` at your Drive root. |

### Opt-in tighter modes — off unless set

| Variable | Default | What it does |
|---|---|---|
| `READ_ONLY` | unset | Set `true` to disable every write, delete, and share tool. |
| `PROTECTED_FOLDER_IDS` | empty | Comma-separated folder IDs. Destructive operations on files inside are refused. |
| `LOCKED_FILE_IDS` | empty | Comma-separated file IDs that cannot be modified or deleted. |
| `DRY_RUN_ALL` | `false` | Set `true` to force every destructive operation into preview mode. |
| `AUDIT_WEBHOOK_URL` | unset | URL to POST audit events to, in addition to stderr logging. |

### Tunable thresholds

| Variable | Default | What it tunes |
|---|---|---|
| `MAX_INSERT_BYTES` | `262144` (256 KiB) | Per-call cap on inserted text. |
| `MAX_DESTRUCTIVE_OPS_PER_SESSION` | `500` | Session budget for destructive operations. |
| `PER_DOC_OPS_PER_MINUTE` | `60` | Per-document modification rate. |
| `REPLAY_WINDOW_MS` | `2000` | Window for replay detection. |

## Trust model

This server requests **full read/write access** to your Drive, Docs, and Sheets. There is no
narrower scope set that supports the operations exposed; Google puts "list files" and "delete
file" on the same drive-wide scope.

- **Single-user.** One person, one machine, one Google account. Not a multi-tenant service.
- **Your tokens, your machine.** OAuth tokens are stored in
  `~/.armoryworks/drive-mcp/tokens.json` with mode `0600` and never leave your machine.
- **Your Google Cloud project.** You create the OAuth client and you control it. Revoke access at
  any time at [myaccount.google.com/permissions](https://myaccount.google.com/permissions).
- **No telemetry.** This package does not phone home. Network traffic goes to `googleapis.com`
  only.

If you are not comfortable granting full-Drive access, this server is not for you — but neither is
any other MCP that can write to Drive.

## Development

```bash
git clone https://github.com/armoryworks/drive-mcp.git
cd drive-mcp
npm install
npm run build          # tsc to dist/
npm run auth           # one-time OAuth setup
npm test               # Vitest
npm run lint           # tsc --noEmit
```

Layout:

```
src/index.ts        MCP server wiring — every tool is registered here
src/auth.ts         OAuth token storage and refresh
src/auth-cli.ts     The interactive `drive-mcp-auth` setup flow
src/google.ts       Google API client construction
src/lib/guards.ts   Safety rails: rate limits, budgets, allowlists, audit
src/lib/retry.ts    Retry and logging helpers
src/lib/errors.ts   Structured error shapes
src/tools/          Tool implementations grouped by Google product
test/               Vitest suites for schemas and tools
docs/oauth-setup.md Full OAuth walkthrough
```

Roughly 4,800 lines of TypeScript. Everything is ESM, Node 20+, strict TypeScript.

See [CHANGELOG.md](./CHANGELOG.md) for release history and [ROADMAP.md](./ROADMAP.md) for what is
planned.

## Issues

Report bugs and request features at
[github.com/armoryworks/drive-mcp/issues](https://github.com/armoryworks/drive-mcp/issues).

## License

MIT — see [LICENSE](./LICENSE).

— [Armory Works](https://armoryworks.com)

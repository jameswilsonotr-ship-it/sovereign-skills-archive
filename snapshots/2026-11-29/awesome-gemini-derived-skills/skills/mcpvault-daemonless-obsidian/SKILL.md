---
name: mcpvault-daemonless-obsidian
description: Access Obsidian .md/.base/.canvas vaults directly on disk without running Obsidian, with 18 AST-safe frontmatter, BM25 search, and [[wiki-link]] tools plus --read-only.
---
# mcpvault-daemonless-obsidian (Rank #8 — `bitbonsai/mcpvault`)

- **Upstream Repository:** [bitbonsai/mcpvault](https://github.com/bitbonsai/mcpvault)
- **License:** `MIT`
- **Target Runtime:** `Stdio MCP (Zero Obsidian App Required)`
- **Endpoint / Entry:** `stdio (`npx @bitbonsai/mcpvault@latest`)`
- **Required Secret Slots:** `none`

## Tools & Capabilities

- Read/Search: `read_note`, `read_multiple_notes`, `get_note_outline`, `read_note_lines`, `list_directory`, `search_notes` (BM25)
- Metadata/Links: `get_frontmatter`, `get_notes_info`, `get_vault_stats`, `list_all_tags`, `wiki_link`
- Write (omitted under `--read-only`): `write_note`, `patch_note`, `update_frontmatter`, `manage_tags`, `move_note`, `move_file`, `delete_note`

## Wiring & Configuration

```bash
claude mcp add obsidian --scope user npx @bitbonsai/mcpvault /path/to/vault --read-only
```

## Fleet Steps

1. Mount Drive-synced Obsidian vaults on Olette's Linux VM with `--read-only` and `--exclude Archive` for safe reconnaissance.
2. Use `patch_note` and `update_frontmatter` (powered by `gray-matter`) to preserve unchanged YAML formatting.

## Gotchas & Guardrails

- Automatically blocks `.obsidian`, `.git`, `node_modules`, dotfiles, and symlink escapes.

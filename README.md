# bifrost

## Status

Bifrost is a headless ticket-to-release pipeline driven by GitHub Issues and Projects. It is at design stage. Design documents are kept locally and are not published in this repository yet.

## Repository design

Bifrost Ultra is a headless ticket-to-release pipeline built on GitHub Issues and Projects. A ticket moves through the board and each stage is worked by a one-shot role worker; the board and the tickets are the whole state.

Roles: Head, PDM, FDE, QA, SA.

The folders below are the planned layout. They are kept locally for now and are not yet part of this repository.

| Folder | Holds |
|---|---|
| `distributed/` | What is installed on hosts |
| `distributed/docs/` | Official deployment documents |
| `distributed/skills/` | One skill per role |
| `distributed/memory/` | Core memories every role and worker follows |
| `distributed/hooks/` | Hooks and how they operate |
| `distributed/host-mcp/` | Thin host MCP server |
| `distributed/install-kits/` | One install kit per role |
| `development/` | How Bifrost is built |
| `development/tests/` | Tests |
| `development/tooling/` | Build and maintenance tooling |

Flow, in order:
1. Backlog
2. Ready
3. Build
4. Verify
5. Merge
6. Released

Principles:
- GitHub is the only ledger.
- One ticket, one PR.
- No partial merges.
- Workers are one-shot `claude -p` runs on the subscription.
- All machine messages are JSON.
- Checks decide, not the model.

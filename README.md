# Pitter Skills

Thin, **public** MCP and agent-skill adapter for **Pitter**.

Let Claude Code, Codex, and other MCP-compatible AI agents discover and interact with your local Pitter workspace, tickets, worktrees, and `vengine` video timelines — while keeping all core logic, licensing, and UI private inside Pitter itself.

> Core product repository (`inho-team/pitter`) is **private**.  
> This package contains **no proprietary engine code** — only lightweight schemas, skill instructions, and MCP client adapters.

## Why This Repo Exists

- **Open distribution, protected core**: Users and AI agent directories can install Pitter skills via `npx skills add` and discover Pitter through MCP ecosystems without exposing private source code.
- **Shared tool contract**: External agents (Claude Code, Codex, etc.) and Pitter's built-in bots talk to the exact same local MCP endpoints for predictable, undoable edits.

## Planned Scope

- `skills/` — Installable agent skill definitions (workspace, worktree tickets, `vengine` timeline edits).
- `mcp/` — Thin Streamable HTTP / stdio bridge targeting the user's local Pitter runtime (`localhost`).
- `examples/` — Minimal prompts and workflows showing multi-bot coding + video editing loops.

## Security Principles

- Local-first by default: connects only to the user's authorized local or paired Pitter host.
- Zero embedded API keys or credentials.
- No analytics or hidden outbound traffic inside the adapter layer.

## License

MIT (adapter definitions and docs only; Pitter desktop/mobile binaries are governed by Pitter's commercial terms).

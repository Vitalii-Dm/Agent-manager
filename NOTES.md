# Notes

Working notes and dev journal for Daddy Agent.

## Renderer shells
- Default: Aurora liquid-glass shell (`AuroraShell.tsx`).
- Classic shell still available via `VITE_SHELL=classic`.

## Data sources
- `~/.claude/projects/{encoded-path}/*.jsonl` for sessions.
- `~/.claude/todos/{sessionId}.json` for todos.

## Chunk types
- UserChunk, AIChunk, SystemChunk, CompactChunk.
- Each carries timestamp, duration, tokens, cost, and tool metrics.

## Context categories
- claude-md, mentioned-file, tool-output, thinking-text, team-coordination, user-message.

## Path aliases
- `@main/*`, `@renderer/*`, `@shared/*`, `@preload/*` — prefer over deep relative imports.

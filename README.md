# claude-code-bookmarks

> Save and recall named context bookmarks across Claude Code sessions. Resume long-running tasks without re-explaining yourself.

## What it does

- `/bookmark-save <name> [note]` — captures the current Claude Code context: cwd, git remote/branch/sha/dirty flag, plus a 5-10 line summary that the assistant composes from the live conversation.
- `/bookmark-load <name>` — prints the bookmark back into context so the assistant resumes from the right starting point in a fresh session.
- `/bookmark-list` — lists every saved bookmark with branch, timestamp, and note.
- `/bookmark-delete <name>` — removes a bookmark.

Bookmarks live as plain JSON in `~/.claude/bookmarks/`. No daemon, no telemetry, no dependencies.

## Why

The default Claude Code session is per-terminal. When you switch projects mid-day, or your laptop reboots, or you want to come back to a feature next week, the only way to "resume" today is to retype the high-level intent and let the model rediscover everything. Bookmarks make that one slash command.

## Install

```
/plugin install a2thalex/claude-code-bookmarks
```

Or clone manually:

```bash
git clone https://github.com/a2thalex/claude-code-bookmarks ~/.claude/plugins/claude-code-bookmarks
```

## Usage

Save your spot before lunch:

```
/bookmark-save auth-rewrite working in apps/api/auth, halfway through replacing the JWT middleware
```

Resume tomorrow:

```
/bookmark-load auth-rewrite
```

The assistant gets back the cwd, the branch, the dirty status, and your written summary — and is ready to continue.

## What gets saved

```json
{
  "name": "auth-rewrite",
  "note": "halfway through replacing the JWT middleware",
  "cwd": "/c/Users/Gregory/Documents/myproject",
  "created_at": "2026-04-26T17:42:11.012Z",
  "git": {
    "remote": "git@github.com:me/myproject.git",
    "branch": "feat/jwt-rewrite",
    "head_sha": "abc1234",
    "dirty": true
  },
  "summary": "We are refactoring auth middleware to drop the legacy session cookie path…"
}
```

## License

MIT — see [LICENSE](./LICENSE).

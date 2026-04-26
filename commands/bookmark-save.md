---
description: Save the current Claude Code session context as a named bookmark. Args. /bookmark-save <name> [optional note]
allowed-tools: ["Bash", "Read"]
argument-hint: "<name> [note]"
---

You are saving a context bookmark. The user has invoked `/bookmark-save $ARGUMENTS`.

The first whitespace-delimited token in `$ARGUMENTS` is the bookmark `name`. Everything after the first whitespace is an optional `note`. If no name is given, ask the user for one and stop.

Build a single JSON object with:

- `name` (string)
- `note` (string, optional)
- `cwd` — current working directory (`pwd`)
- `created_at` — ISO timestamp now
- `git` — `{ remote, branch, head_sha, dirty }`. Get with `git remote get-url origin`, `git rev-parse --abbrev-ref HEAD`, `git rev-parse HEAD`, and `git status --porcelain` (dirty if non-empty).
- `summary` — a 5-10 line summary YOU compose right now describing: what we are working on, what file(s) are most relevant, the next step the user should take when they return. Pull this from your own conversation memory — do not invent context the user did not establish.

Save the JSON object as a pretty-printed file at `~/.claude/bookmarks/<name>.json` (mkdir -p the parent). Overwrite if it already exists; warn the user it overwrote.

After saving, print exactly:

```
saved: <name>
file:  ~/.claude/bookmarks/<name>.json
load:  /bookmark-load <name>
```

Stop after that. No extra commentary.

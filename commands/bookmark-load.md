---
description: Load a saved bookmark and resume that working context. /bookmark-load <name>
allowed-tools: ["Bash", "Read"]
argument-hint: "<name>"
---

You are restoring a context bookmark. The user invoked `/bookmark-load $ARGUMENTS`.

If `$ARGUMENTS` is empty, list the available bookmarks (`ls ~/.claude/bookmarks/*.json`) and ask the user to pick one. Stop.

Otherwise:

1. Read `~/.claude/bookmarks/$ARGUMENTS.json`. If missing, say so and list what is available, then stop.
2. Display the bookmark contents to the user as a clean summary block:
   - **name**, **note**, **created_at**
   - **git** — remote / branch / head_sha / dirty flag
   - **summary** — verbatim
3. If the bookmark's `cwd` differs from the current `pwd`, suggest `cd "<cwd>"` but do not run it (user may want to stay where they are).
4. If the bookmark's `head_sha` differs from current `git rev-parse HEAD`, mention this — the project moved on since the bookmark was saved.
5. After the summary, print exactly:

```
loaded: <name>
ready. continue from the summary above.
```

Stop. Do not start executing the task you just loaded — leave that to the user's next instruction.

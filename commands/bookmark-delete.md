---
description: Delete a named bookmark. /bookmark-delete <name>
allowed-tools: ["Bash"]
argument-hint: "<name>"
---

The user invoked `/bookmark-delete $ARGUMENTS`. If `$ARGUMENTS` is empty, ask which bookmark to delete and stop.

Otherwise: `rm -f ~/.claude/bookmarks/$ARGUMENTS.json` (use a path-safe quoting to handle names with spaces). Confirm deletion or report the file did not exist.

Output exactly one line: `deleted: <name>` or `not found: <name>`. Then stop.

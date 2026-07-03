---
description: Turn off Manglish spinner words, restore Claude Code defaults
allowed-tools: Bash(python3:*)
---

Turn off adipoli mode by running this exact command with the Bash tool:

```
python3 "${CLAUDE_PLUGIN_ROOT}/scripts/adipoli.py" off
```

The script removes the `spinnerVerbs` entry from `~/.claude/settings.json` (backing the file up to `settings.json.bak` first, leaving every other setting untouched), restoring the default spinner words.

After it succeeds, relay the script's output to the user and remind them it takes effect in their next Claude Code session. If the script fails, show its error message — do not edit settings.json by hand.

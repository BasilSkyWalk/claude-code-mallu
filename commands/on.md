---
description: Turn on Manglish spinner words (adipoli mode)
argument-hint: "[append]"
allowed-tools: Bash(python3:*)
---

Turn on adipoli mode by running this exact command with the Bash tool:

```
python3 "${CLAUDE_PLUGIN_ROOT}/scripts/adipoli.py" on $ARGUMENTS
```

The script merges a `spinnerVerbs` entry into `~/.claude/settings.json` (backing it up to `settings.json.bak` first, leaving every other setting untouched). If the user passed `append`, the Manglish words are mixed in with Claude Code's default spinner words; otherwise they replace them.

After it succeeds, relay the script's output to the user and remind them the new spinner words appear in their next Claude Code session. If the script fails, show its error message — do not edit settings.json by hand.

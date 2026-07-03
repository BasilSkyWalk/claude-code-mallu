# adipoli-mode 🌴

Manglish spinner words for [Claude Code](https://claude.com/claude-code).

Claude Code shows little animated verbs while it works — *Cascading…*, *Metamorphing…*, *Pondering…*. This plugin replaces them with proper Manglish:

```
✳ Thakarkkunnu…            ✳ Thala pukayunnu…
✳ Adjust cheyyunnu…        ✳ Mass entry adikkunnu…
✳ Chaya kudikkunnu…        ✳ Enthokkeyo cheyyunnu…
```

50 curated words across four flavours: everyday Manglish, Mollywood energy, full hype, and the AI honestly admitting its thala is pukayunnu.

## Install

```
/plugin marketplace add BasilSkyWalk/adipoli-mode
/plugin install adipoli@adipoli-mode
```

Then turn it on:

```
/adipoli:on          # only Manglish words (full experience)
/adipoli:on append   # mix Manglish words in with the defaults
```

Start a new Claude Code session and enjoy. To go back:

```
/adipoli:off
```

## How it works

Claude Code reads spinner words from a `spinnerVerbs` entry in `~/.claude/settings.json`:

```json
{
  "spinnerVerbs": {
    "mode": "replace",
    "verbs": ["Thakarkkunnu", "Adjust cheyyunnu", "Chaya kudikkunnu"]
  }
}
```

Plugins can't ship this setting directly, so `/adipoli:on` runs a small script that merges it into your `settings.json` — a backup is written to `settings.json.bak` first, and no other setting is touched. `/adipoli:off` removes it again.

**Don't want the plugin?** Copy the snippet above into `~/.claude/settings.json` and paste in the words from [`words.json`](words.json).

## Caveats

- `spinnerVerbs` is an **undocumented** Claude Code setting (verified working as of v2.1.x). A future version could change or remove it — if the spinner goes back to English, check this repo for updates.
- The setting lives in *your* settings file, so it survives uninstalling the plugin. Run `/adipoli:off` before uninstalling if you want the defaults back.

## Contributing words

Kidilan words are always welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Short version: add your word to [`words.json`](words.json), run `python3 scripts/validate_words.py`, open a PR.

## License

[MIT](LICENSE)

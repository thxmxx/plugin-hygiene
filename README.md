# plugin-hygiene

A Claude Code skill that keeps your context lean: **audit installed plugins by real token cost and remove them cleanly** — including the `hooks` and `statusLine` entries that `claude plugin uninstall` leaves behind in `settings.json`.

## Why

Every installed plugin adds tokens to *every* session — skill descriptions are always-on context. A plugin with dozens of skills you never use can quietly cost thousands of tokens per session. And `claude plugin uninstall` only removes the plugin record; an installer that injected hooks or a status line into `~/.claude/settings.json` keeps affecting your sessions after "uninstall."

This skill teaches Claude to:

- Measure each plugin's real cost with `claude plugin details` (always-on vs on-invoke tokens)
- Choose **disable** (reversible) vs **uninstall** (full removal)
- Clean the leftovers `uninstall` misses — injected hooks, overwritten `statusLine`, orphaned hook scripts and flag files
- Verify the removal and explain why a restart is needed

## Install

```bash
claude plugin marketplace add thxmxx/plugin-hygiene
claude plugin install plugin-hygiene@plugin-hygiene
```

That's it. The `plugin-hygiene` skill auto-loads and activates when you ask Claude to audit, slim down, or clean up your plugins.

### Verify

```bash
claude plugin list                         # plugin-hygiene shows as enabled
claude plugin details plugin-hygiene@plugin-hygiene
```

### Update / remove

```bash
claude plugin update    plugin-hygiene@plugin-hygiene
claude plugin uninstall plugin-hygiene@plugin-hygiene
claude plugin marketplace remove plugin-hygiene
```

## Usage

Just ask, in any session:

> "Which of my plugins are wasting context?"
> "Uninstall the `<x>` plugin completely — I don't want any trace left."
> "Should I disable or uninstall `<x>`?"

Claude loads the skill and runs the audit / clean-removal workflow.

## What's inside

```
.claude-plugin/marketplace.json          # marketplace manifest
plugins/plugin-hygiene/
  .claude-plugin/plugin.json             # plugin manifest
  skills/plugin-hygiene/SKILL.md         # the skill
LICENSE                                  # MIT
README.md
```

## License

[MIT](LICENSE) © 2026 Lucas Thom

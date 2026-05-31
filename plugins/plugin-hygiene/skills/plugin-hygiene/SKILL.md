---
name: plugin-hygiene
description: Use when Claude Code feels slow or context-heavy, when auditing installed plugins, deciding which plugins to remove, or when a plugin keeps affecting sessions after you uninstalled it
---

# Plugin Hygiene

## Overview

Every installed plugin adds tokens to **every** session — skill descriptions are always-on context. Auditing plugins by real token cost and removing dead weight reclaims that context. The core trap: `claude plugin uninstall` removes the plugin record but **leaves behind `hooks` and `statusLine` entries that an installer injected into `settings.json`** — so the plugin keeps affecting sessions even after "uninstall."

## When to use

- "Which plugins are wasting my context / tokens?"
- Sessions feel bloated or slow to start
- A plugin still runs, or a mode stays active, after you uninstalled it
- Choosing between disabling and uninstalling a plugin

## Audit by token cost — measure, don't guess

```bash
claude plugin list
claude plugin details <name>@<marketplace>   # always-on + on-invoke token cost
```

`details` reports **always-on** tokens (added to every session) and **on-invoke** tokens (paid each time a skill fires). A plugin with dozens of skills you never use can cost thousands of always-on tokens. Cross-check each plugin against what you actually use.

## Disable vs uninstall

- **Disable** (reversible — try this first): drops the plugin from context, keeps it installed.
  ```bash
  claude plugin disable <name>@<marketplace>
  claude plugin enable  <name>@<marketplace>   # bring it back
  ```
- **Uninstall** (full removal): then clean the leftovers below.
  ```bash
  claude plugin uninstall <name>@<marketplace>
  claude plugin marketplace remove <marketplace>
  ```

## The uninstall gotcha — clean the leftovers

`uninstall` updates `~/.claude/plugins/installed_plugins.json` and `known_marketplaces.json`, but does **not** touch what an installer injected into `~/.claude/settings.json`. Check and remove by hand:

- `hooks` blocks (`SessionStart`, `UserPromptSubmit`, etc.) pointing at the plugin's scripts
- a `statusLine` the installer overwrote
- the plugin's hook scripts in `~/.claude/hooks/`
- any flag/state files it dropped in `~/.claude/`

Sweep for traces:
```bash
grep -rin <plugin> ~/.claude/settings.json ~/.claude/settings.local.json
find ~/.claude -iname '*<plugin>*' -not -path '*/backups/*'
```

Back up before editing, validate after:
```bash
cp ~/.claude/settings.json ~/.claude/settings.json.bak
# edit out the plugin's hooks/statusLine, then:
node -e "JSON.parse(require('fs').readFileSync(process.env.HOME+'/.claude/settings.json'))" && echo OK
```

## Verify

```bash
grep -rin <plugin> ~/.claude/settings.json
find ~/.claude -iname '*<plugin>*' -not -path '*/backups/*'
```

Empty output = clean. Hooks and skills load at **session start**, so a disabled or removed plugin can persist in the *current* session — restart Claude Code to confirm it's gone.

## Common mistakes

- **Trusting `uninstall` alone** — it leaves injected `hooks`/`statusLine`, so the plugin keeps acting. Always sweep `settings.json`.
- **Breaking `settings.json`** while editing — back up first, validate the JSON after.
- **Judging plugins by name** — measure with `claude plugin details`; cost lives in skill count, not vibes.
- **Uninstalling when disable is enough** — disable is reversible and already reclaims the always-on tokens.

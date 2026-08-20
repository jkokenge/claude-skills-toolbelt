# claude-skills-toolbelt

A pick-and-choose toolbelt of [Claude Code](https://claude.com/claude-code) skills.
Grab the whole thing, or copy just the one skill you want — no dependencies between
them.

## Install everything

```
/plugin marketplace add jkokenge/claude-skills-toolbelt
/plugin install claude-skills-toolbelt
```

## Or just take one skill

Every skill is a single self-contained `SKILL.md` under `skills/<name>/`. Copy the
directory you want into your own `~/.claude/skills/` (personal, all projects) or a
project's `.claude/skills/` (project-scoped) — no need to install the whole plugin.

## What's in here

- **[workflow](skills/workflow/SKILL.md)** — plan a new project's architecture from a
  conversation, scaffold `CLAUDE.md` + `TODO.md`, then run every later session on an
  incremental, file-by-file build pace with a "Next step" protocol for resuming after
  rabbit holes or across days/machines.

More skills get added here over time — this is a living toolbelt, not a one-off release.

## Repo layout

```
.claude-plugin/
  marketplace.json     — marketplace manifest
  plugin.json           — plugin manifest (single plugin, sourced at repo root)
skills/
  workflow/SKILL.md
  <next-skill>/SKILL.md
```

Adding a skill is just adding `skills/<name>/SKILL.md` — no manifest changes needed.

## Contributing

Issues and PRs welcome — if you've got a skill that fits the "pick and choose utility"
spirit of this repo, open a PR.

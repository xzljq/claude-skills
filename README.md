# claude-skills

A collection of [Claude Code](https://claude.com/claude-code) skills I use across my research / engineering projects, shared publicly so others can adopt or fork them.

Each top-level entry under `skills/` is a self-contained skill — copy the directory into `~/.claude/skills/` and the corresponding slash command becomes available in Claude Code.

## Skills

| Skill | Purpose |
| ----- | ------- |
| [`index-references`](skills/index-references/SKILL.md) | Given just a paper / project name, auto-clone the official GitHub repo + download the PDF into `references/<name>/`, then generate a structured `NOTES.md` summary so future Claude sessions don't need to re-read the whole repo. Maintains a `references/` convention block in the project root `CLAUDE.md`. |

## Install (single skill)

```bash
# Pick one skill (replace <skill-name>) and drop it into your user-level skills dir.
SKILL=index-references
git clone https://github.com/<your-username>/claude-skills /tmp/claude-skills && \
  mkdir -p ~/.claude/skills && \
  cp -r /tmp/claude-skills/skills/$SKILL ~/.claude/skills/ && \
  rm -rf /tmp/claude-skills
```

After install, open Claude Code and the slash command (e.g. `/index-references`) will be picked up automatically.

## Install (all skills)

```bash
git clone https://github.com/<your-username>/claude-skills /tmp/claude-skills && \
  mkdir -p ~/.claude/skills && \
  cp -r /tmp/claude-skills/skills/* ~/.claude/skills/ && \
  rm -rf /tmp/claude-skills
```

## Update an installed skill

```bash
# Re-run the install command — it overwrites the local copy with the latest version.
```

## Per-skill usage

Each skill's `SKILL.md` is its own documentation (frontmatter `description:` doubles as the trigger spec for Claude). Open the file to see arguments, behavior, and examples.

## Contributing

These are personal skills, but PRs that improve robustness, clarify wording, or fix bugs are welcome. For new skill ideas, please open an issue first so we can discuss scope.

## License

[MIT](LICENSE)

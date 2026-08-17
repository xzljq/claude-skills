# claude-skills

A collection of [Claude Code](https://claude.com/claude-code) skills I use across my research / engineering projects, shared publicly so others can adopt or fork them.

Each top-level entry under `skills/` is a self-contained skill — copy the directory into `~/.claude/skills/` and Claude Code picks it up automatically (auto-triggered by its `description:`, or invoked explicitly as `/<skill-name>`).

## Skills

| Skill | Purpose |
| ----- | ------- |
| [`index-references`](skills/index-references/SKILL.md) | Given just a paper / project name, auto-clone the official GitHub repo + download the PDF into `references/<name>/`, then generate a structured `NOTES.md` summary so future Claude sessions don't need to re-read the whole repo. `NOTES.md` owns **how the code runs** (entry points, configs, repro command, the paper's absolute headline numbers as a repro target) and explicitly defers paper-level judgments — tier, novelty, field standing — to `research-lit-survey`'s `references/LEDGER.md`. Maintains a `references/` convention block in the project root `CLAUDE.md`. |
| [`research-lit-survey`](skills/research-lit-survey/SKILL.md) | Literature survey that ends in a **verified evidence ledger** instead of a pile of abstracts: anchors → citation graph → source-quality tiering (A/B/C) → full-text reading → headline-number audit. Has a cheap **scan** mode for pointer-level questions, with mandatory escalation the moment a scan result starts driving a decision. Also covers novelty checks and baseline selection. |
| [`research-ideation`](skills/research-ideation/SKILL.md) | Turn a verified ledger into a **ranked set of directions whose novelty has been checked**. Builds evidence / prior-art maps, generates candidates with Codex independently and in parallel, then prunes against prior art. Requires `research-lit-survey` to have run first; experiment design is deliberately out of scope. |
| [`codex-collab`](skills/codex-collab/SKILL.md) | Collaboration policy for using Codex as an **independent second model** when designing an experiment plan, making a nontrivial technical design decision, or reviewing a nontrivial implementation. Defines the shared red lines (fresh threads for independent opinions, never seed Codex with Claude's analysis, don't silently disable Codex's tools, surface disagreements to the human instead of self-arbitrating). |

### The research suite

`research-lit-survey` → `research-ideation` → `codex-collab` are meant to be used together (survey the field → pick a direction → design the experiment), and each is self-contained so loading the one that matches the task is enough. Notes:

- They call **Codex** through an MCP server as a second opinion — install [Codex](https://github.com/openai/codex) and register it as an MCP server, or the Codex steps degrade to Claude-only.
- The **shared red lines** block is duplicated verbatim into all three `SKILL.md` files, with `codex-collab` as the source of truth. Edit it there and re-sync the other two.

## Install (single skill)

```bash
# Pick one skill (replace <skill-name>) and drop it into your user-level skills dir.
SKILL=index-references
git clone https://github.com/xzljq/claude-skills /tmp/claude-skills && \
  mkdir -p ~/.claude/skills && \
  cp -r /tmp/claude-skills/skills/$SKILL ~/.claude/skills/ && \
  rm -rf /tmp/claude-skills
```

After install, open Claude Code and the slash command (e.g. `/index-references`) will be picked up automatically.

## Install (all skills)

```bash
git clone https://github.com/xzljq/claude-skills /tmp/claude-skills && \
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

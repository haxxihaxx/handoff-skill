
# handoff-skill

This Claude Code / Claude skill outputs an extremely succinct `handoff.md`
that allows a new agent or chat to continue exactly where you left off, in
as few tokens as possible. Uses file paths for referencing files rather
than copying content, and skips all assumptions that a new agent would be
able to make on their own.

## Install (Claude Code)

```bash
mkdir -p ~/.claude/skills/handoff
curl -o ~/.claude/skills/handoff/SKILL.md \
  https://raw.githubusercontent.com/haxxihaxx/handoff-skill/main/handoff/SKILL.md
```

Alternatively, clone the whole repository and place the folder there:

```bash
git clone https://github.com/haxxihaxx/handoff-skill.git
cp -r handoff-skill/handoff ~/.claude/skills/
```

Open a new Claude Code session (or reload your plugins), and the skill is ready.
It will activate on commands like "handoff", "new chat", "continue this
elsewhere", or when the context is full.

## Install (Claude.ai / Claude Desktop, paid accounts with Custom Skills)

Download the `handoff` folder as a .zip and upload it under Settings > Features > Custom Skills.

## What it outputs

A `handoff.md` with: goal, status, decisions (with explanation),
file references, constraints, and the very next step to take — nothing else.

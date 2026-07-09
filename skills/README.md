# Skills

Each subdirectory is a Claude Code skill installable via the `~/.claude/skills/` directory.

## How Claude Code skills work

A skill is a directory containing a `SKILL.md` file. Claude Code discovers skills placed under
`~/.claude/skills/` and makes them available as `/slash-commands` in the prompt.

When you type `/save-session`, Claude Code reads the `SKILL.md` for that skill and executes it
as a set of instructions within your current session.

## Installing skills from this repo

**Option 1 — copy individual skills:**
```bash
cp -r save-session ~/.claude/skills/
```

**Option 2 — symlink for live updates (if you've cloned this repo):**
```bash
ln -s $(pwd)/save-session ~/.claude/skills/save-session
```

**Option 3 — use the pre-structured `.claude/skills/` directory:**

This repo ships a `.claude/skills/` layout you can merge directly:
```bash
cp -r .claude/skills/* ~/.claude/skills/
```

## Available skills

| Skill | Command | Purpose |
|-------|---------|---------|
| [save-session](./save-session/SKILL.md) | `/save-session <name>` | Save session context before compaction drops it |

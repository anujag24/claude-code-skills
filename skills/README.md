# Skills

Each subdirectory is a Claude Code skill installable via `~/.claude/skills/`.

## How Claude Code skills work

A skill is a directory containing a `SKILL.md` file. Claude Code discovers skills placed under
`~/.claude/skills/` and makes them available as `/slash-commands` in the prompt.

## Installing skills

**Copy a single skill:**
```bash
cp -r skills/save-session ~/.claude/skills/
```

**Symlink for live updates (if you've cloned this repo):**
```bash
ln -s $(pwd)/skills/save-session ~/.claude/skills/save-session
```

**Install all skills at once:**
```bash
cp -r skills/* ~/.claude/skills/
```

After installing, restart Claude Code and invoke the skill with its `/` command.

## Available skills

| Skill | Command | Purpose |
|-------|---------|---------|
| [save-session](./save-session/SKILL.md) | `/save-session <name>` | Save session context before compaction drops it |
| [prfaq](./prfaq/SKILL.md) | `/prfaq <product-name>` | Generate an Amazon-style PR/FAQ working-backwards document |

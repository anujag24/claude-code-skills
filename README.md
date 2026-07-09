# claude-code-skills

A collection of custom slash commands (/skills) for Claude Code that boost developer productivity —
covering workflows, deployments, code review, research, and more.

## What are Claude Code skills?

Skills are custom `/slash-commands` for Claude Code. Each skill is a directory containing a
`SKILL.md` file that Claude reads and executes as instructions in your current session. Skills live
under `~/.claude/skills/` and are invoked with a `/` prefix.

## Skills

| Skill | Command | Purpose |
|-------|---------|---------|
| [save-session](./skills/save-session/SKILL.md) | `/save-session <name>` | Save full session context before compaction drops it |
| [prfaq](./skills/prfaq/SKILL.md) | `/prfaq <product-name>` | Generate an Amazon-style PR/FAQ working-backwards document |

---

### [`/save-session`](./skills/save-session/SKILL.md)

Saves the current Claude session to `.claude/sessions/<name>.md` before context compaction
silently drops your decisions and troubleshooting history.

**Problem it solves:** Claude Code's context compaction makes room for new context by dropping
prior conversation turns — including architectural decisions, trade-offs considered, options
rejected, and troubleshooting steps that finally worked. When you resume a session after a break,
that reasoning is gone even if the code is still there.

**What it preserves:**
- Decisions made and why — including options that were considered and rejected
- Troubleshooting history — what was tried, what failed, what worked
- Git state at save time — branch, last commit, uncommitted changes
- Files touched — read and edited, so context on the blast radius is retained
- Full conversation thread — the reasoning, not just the outcome

**Usage:**
```
/save-session <name>         # e.g. /save-session fix-auth-bug
/save-session                # prompts for a name if no argument given
```

**Hook integration:** Pair with a `Stop` hook to auto-save on every session end. The saved
`.md` files can be processed by hooks to extract memory entries (decisions, conventions,
constraints) and inject them into `CLAUDE.md` — giving Claude the coding discipline and project
context it needs to continue coherently in the next session without repeating the same exploration.

---

### [`/prfaq`](./skills/prfaq/SKILL.md)

Guides you through producing a rigorous Amazon Working Backwards PR/FAQ — a press release written
*before* building the product, forcing customer-centric thinking.

**What it does:** Asks 7 focused questions one at a time (no suggestions, no examples — just the
question), then drafts a full PR/FAQ with press release and 8 FAQ sections covering customer value,
differentiation, execution, business model, data/security, and honest risks. Runs a self-review
checklist before delivering and offers iteration on weak sections.

**Usage:**
```
/prfaq <product-name>        # e.g. /prfaq agentic-ERP
/prfaq                       # prompts for the product name
```

---

**Option 1 — copy a single skill:**
```bash
cp -r skills/save-session ~/.claude/skills/
```

**Option 2 — symlink for live updates (recommended if you've cloned this repo):**
```bash
ln -s $(pwd)/skills/save-session ~/.claude/skills/save-session
```

**Option 3 — install all skills at once:**
```bash
cp -r skills/* ~/.claude/skills/
```

After installing, restart Claude Code (or open a new session) and the skill will be available:
```
/save-session my-feature
```

> **Note:** The `.claude/skills/` directory in this repo mirrors `skills/` and can be used
> directly if you clone this repo as your project root.

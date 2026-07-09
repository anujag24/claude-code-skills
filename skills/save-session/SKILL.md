---
name: save-session
description: Save the current Claude session with a name so it can be resumed after a restart.
             Use when the user says "save session", "save this session", "checkpoint session",
             "save my work", or "/save-session <name>".
argument-hint: <session-name>
disable-model-invocation: false
allowed-tools: [Bash, Read, Write]
---

# Save Session Skill

## Why this exists

Claude Code's context compaction silently drops decisions, trade-offs, and troubleshooting steps
to make room for new context. When you resume a session after a break — even with `/resume` — the
previous session's reasoning and hard-won conclusions are gone.

This skill saves the full structured context of your session before that happens. The saved file
captures:

- **What was decided and why** — architectural choices, trade-offs considered, options rejected
- **Troubleshooting history** — what was tried, what failed, what finally worked
- **Git state** — branch, last commit, uncommitted changes
- **Files touched** — read and edited, so you know the blast radius
- **Full conversation** — the reasoning thread, not just the outcome

The saved `.claude/sessions/<name>.md` file is designed to be consumed by hooks or loaded at the
start of the next session to restore the discipline and context Claude needs to continue coherently.

## Typical usage patterns

1. **Before a break** — `/save-session feature-x` before closing the laptop
2. **Before a compaction risk** — long debugging sessions where you feel context slipping
3. **As a hook** — configure a `Stop` hook to auto-save on every session end
4. **As a discipline input** — load the saved session into the next conversation so Claude inherits
   the coding standards, naming conventions, and constraints established in the prior session

## Steps

### 1. Determine the session name

- If the user provided a name as the skill argument (e.g. `/save-session fix-scroll-bug`), use that.
- If no argument was given, ask: **"What would you like to name this session?"** — wait for the answer.
- Slugify the name: lowercase, spaces → `-`, strip special chars except `-` and `_`.

### 2. Find the session transcript

Run this to get the project dir and locate the transcript:

```bash
pwd
```

The transcript lives at:
`~/.claude/projects/<slug>/<session-id>.jsonl`

Where `<slug>` is the cwd with `/` replaced by `-` and a leading `-`
(e.g. `/Users/foo/my_project` → `-Users-foo-my-project`, underscores also become `-`).

To find it, run:

```bash
python3 - <<'EOF'
import json, os, glob, pathlib, sys

cwd = os.getcwd()
slug = cwd.replace("_", "-").replace("/", "-")
base = pathlib.Path.home() / ".claude" / "projects" / slug

if not base.exists():
    # scan for closest match
    norm = slug.lower()
    projects = pathlib.Path.home() / ".claude" / "projects"
    for c in projects.iterdir():
        if c.name.lower() == norm:
            base = c
            break
    else:
        print("NOT_FOUND", file=sys.stderr)
        sys.exit(1)

files = sorted(base.glob("*.jsonl"), key=lambda p: p.stat().st_mtime, reverse=True)
if files:
    print(files[0])
EOF
```

### 3. Extract and write the session file

Run this Python snippet, substituting `TRANSCRIPT_PATH` with the path from step 2 and `SESSION_SLUG` with the name from step 1:

```bash
python3 - <<'EOF'
import json, os, subprocess, pathlib
from datetime import datetime, timezone

TRANSCRIPT = "TRANSCRIPT_PATH"
NAME = "SESSION_SLUG"
PROJECT_DIR = os.getcwd()

turns = []
files_read, files_edited, bash_cmds = [], [], []
seen = set()
title = ""
last_prompt = ""

with open(TRANSCRIPT) as f:
    for line in f:
        line = line.strip()
        if not line:
            continue
        try:
            r = json.loads(line)
        except json.JSONDecodeError:
            continue
        t = r.get("type")

        if t == "ai-title":
            title = r.get("aiTitle", "")

        elif t == "last-prompt":
            last_prompt = r.get("lastPrompt", "")

        elif t == "user":
            msg = r.get("message", {})
            content = msg.get("content", "")
            if isinstance(content, str):
                text = content.strip()
            elif isinstance(content, list):
                text = "\n".join(c["text"] for c in content if isinstance(c, dict) and c.get("type") == "text").strip()
            else:
                text = ""
            if text and not text.startswith("<"):
                turns.append(("user", text))

        elif t == "assistant":
            for c in r.get("message", {}).get("content", []):
                if isinstance(c, dict) and c.get("type") == "text" and c["text"].strip():
                    turns.append(("assistant", c["text"].strip()))
                elif isinstance(c, dict) and c.get("type") == "tool_use":
                    name = c.get("name", "")
                    inp = c.get("input", {})
                    if name == "Read":
                        p = inp.get("file_path", "")
                        if p and p not in seen:
                            seen.add(p); files_read.append(p)
                    elif name in ("Edit", "Write"):
                        p = inp.get("file_path", "")
                        if p and p not in seen:
                            seen.add(p); files_edited.append(p)
                    elif name == "Bash":
                        entry = inp.get("description") or inp.get("command", "")[:80]
                        if entry and entry not in seen:
                            seen.add(entry); bash_cmds.append(entry)

def git(cmd):
    try:
        return subprocess.check_output(cmd, cwd=PROJECT_DIR, stderr=subprocess.DEVNULL, text=True).strip()
    except Exception:
        return ""

branch = git(["git", "rev-parse", "--abbrev-ref", "HEAD"])
commit = git(["git", "log", "-1", "--oneline"])
status = git(["git", "status", "--short"])
ts = datetime.now(timezone.utc).strftime("%Y-%m-%d %H:%M UTC")

lines = [f"# Session: {NAME}", f"", f"**Saved:** {ts}  "]
if branch: lines.append(f"**Branch:** `{branch}`  ")
if commit: lines.append(f"**Last commit:** `{commit}`  ")
if title:  lines.append(f"**Title:** {title}  ")
lines.append("")
if last_prompt:
    lines += ["## Last User Goal", "", f"> {last_prompt}", ""]
if status:
    lines += ["## Git Status", "", "```", status, "```", ""]
if files_edited:
    lines += ["## Files Edited", ""] + [f"- `{f}`" for f in files_edited] + [""]
if files_read:
    lines += ["## Files Read", ""] + [f"- `{f}`" for f in files_read] + [""]
if bash_cmds:
    lines += ["## Commands Run", ""] + [f"- {c}" for c in bash_cmds[:20]] + [""]
if turns:
    lines += ["## Full Conversation", ""]
    for role, text in turns:
        label = "**User**" if role == "user" else "**Assistant**"
        lines += [f"### {label}", "", text, ""]

out_dir = pathlib.Path(PROJECT_DIR) / ".claude" / "sessions"
out_dir.mkdir(parents=True, exist_ok=True)
out_path = out_dir / f"{NAME}.md"
out_path.write_text("\n".join(lines), encoding="utf-8")
print(f"Saved: {out_path}")
EOF
```

### 4. Confirm to the user

Report the saved path, e.g.:

> Session saved as `.claude/sessions/fix-scroll-bug.md`
> Resume it next time with `/resume-session` after starting Claude in this directory.

## Hook integration example

To auto-save on every session end, add this to `.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "python3 ~/.claude/hooks/auto-save-session.py"
          }
        ]
      }
    ]
  }
}
```

The saved session files can then be processed by a `PostToolUse` or startup hook to extract
memory entries (decisions, conventions, constraints) and inject them into `CLAUDE.md` or the
memory system — giving Claude the discipline and context it needs without relying on compaction
to preserve what matters.

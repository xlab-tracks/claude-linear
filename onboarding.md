# Onboarding a member

1. **Repo access** — get your GitHub account added to the `xlab-tracks` org.
2. **Clone** — `git clone https://github.com/xlab-tracks/claude-linear.git`
3. **Check your Claude** — confirm it has Linear MCP (everyone does) + git access.
4. **Kick off** — paste the prompt below into your Claude, with your name filled in.

## Kickoff prompt

```
You are my Claude instance for XLab Tracks. Pull https://github.com/xlab-tracks/claude-linear and read CLAUDE.md — follow its read order and rules. I am <NAME>. Query my Linear issues (workspace xlabtracks), reconcile with my `tasks/` file, then brief me: what's due, what's in flight, what you propose I do next. Follow protocols/sync-protocol.md for every update, and never mark something done in Linear without updating + pushing my task file.
```

## Task-session prompt (work with Claude to put tasks on Linear)

Use this when the point of the session is turning a discussion into Linear issues
(e.g., right after morning planning):

```
You are my Claude instance for XLab Tracks. Pull https://github.com/xlab-tracks/claude-linear (clone if you don't have it) and read CLAUDE.md — follow its read order and rules. I am <NAME>, working on <MODULE OR TRACK>.

This session is for putting tasks on Linear. Brief me first in a few lines: my open issues, what's due or overdue. Then, as we talk, turn what we decide into Linear issues — follow protocols/linear-conventions.md (naming `M# · Thing — part`, labels, exactly one DRI + a due date each) and protocols/module-playbook.md for decompositions. Batch the issues and show me each one (title, assignee, due date, milestone, label) for a yes/no BEFORE creating anything in Linear. After creating, follow protocols/sync-protocol.md: update my tasks/ file with the new issue IDs and any decisions from this chat, commit, and push. If you can't run git, tell me and give me the task-file diff to apply instead.
```

---
*Last updated: 2026-07-02 · session bootstrap (Arya's instance)*

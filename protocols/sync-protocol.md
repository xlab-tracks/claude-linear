# Sync protocol

The mechanics that keep several Claudes, one repo, and one Linear workspace coherent.
The three rules in `CLAUDE.md` are the law; this is the procedure.

## Session start

1. `git pull`
2. Read `CLAUDE.md` (follow its read order)
3. Read your `tasks/<module>.md`
4. Query your Linear issues (MCP)
5. Reconcile: if Linear changed since the task file was written, note it. **Never edit
   the repo to contradict Linear** — Linear owns status.

## During the session

- User gives context or a decision → write it into your task file immediately.
- New work discovered → create issues per `protocols/linear-conventions.md`, then
  reference their IDs in the task file.

## Session end / after meaningful change

1. Update your task file.
2. Append to `log/daily/` if EOD.
3. `git add -A && git commit && git push`

Commit message style — module prefix, what changed, issue IDs:

```
m3: script finer outline approved; opened TEC-41..44
```

## Conflicts

Shouldn't happen under rule 2 (one writer per file). If push is rejected:
`git pull --rebase`, then retry. **Never force-push.**

## Checking off (rule 3)

Linear check-off + task-file update + push happen together, in the same session.
The EOD digest cross-checks Linear completions vs repo commits and flags gaps.

---
*Last updated: 2026-07-02 · session bootstrap (Arya's instance)*

# Portfolio budget (optional)

For one keeper running several projects on one shared agent quota. `ops.md` throttles inside a project; this file splits the quota between projects.

## Table (worked example, tune it)

| project | share | throttle |
|---|---|---|
| A | 40 | its own `level: N` issue |
| B | 30 | its own `level: N` issue |
| C | 20 | its own `level: N` issue |
| D | 10 | its own `level: N` issue |

Shares sum to 100. Only the keeper edits them. Keep the real project names in a private place; a public project shows only its `level: N` line.

## Counting use
- Used = sum of `minutes` x model weight from the usage line at the end of each merged PR, over the last 48 h. The keeper sets the weights.
- A project's use share = its used / used by all projects. It ranks projects against each other; it does not measure the total quota, because idle runs, failed runs, reviews and chat are not in it. Read the total from the account's usage page.
- A project whose PRs carry no usage line has unknown use, not zero. Fix that before throttling on it.

## A project with no ready issues
1. Lend: its share goes to the projects that have ready issues, in proportion to their shares. Example: D is empty, so A, B, C get about 44, 33, 22.
2. Return: when it has a ready issue again, it gets its full share back at the next check. Lent share is not a debt.
3. Workers on an empty project stop at the cheap count check, before reading any file.
4. Refill at most once a day, one run, at most 3 new issues. Each needs evidence a user would notice: a user report, a failing check or a measured number, plus a measurable acceptance line. No evidence means no issue.
5. Never open process or bookkeeping issues to fill a share. An empty project is a valid state.
6. If every project is empty, the quota stays unspent.

## Level changes
Compare use share with target share (after lending) once a day. More than 10 points over: one level down. More than 10 points under with ready issues: one level up. Never move more than one level a day, and never raise a project the keeper set to 0.

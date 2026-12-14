# Issue tracker: GitHub

> Pré-configurado pelo template (equivale a rodar `/setup-matt-pocock-skills` e escolher GitHub). Lido pelas skills do mattpocock.

Issues and specs for this repo live as GitHub issues. Use the `gh` CLI for all operations.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments` with appropriate `--label` and `--state` filters.
- **Comment on an issue**: `gh issue comment <number> --body "..."`
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **Close**: post the explanation with `gh issue comment <number> --body "..."`, then `gh issue close <number>`.

Infer the repo from `git remote -v`; `gh` does this automatically when run inside a clone.

File issues only into the user's own repo. Before the first `gh issue create` of a session, check the target with `gh repo view --json nameWithOwner`. Repositories created with "Use this template" are not forks, but confirm the target anyway, and never file issues into the template repository from a client project.

## Labels used by this template

| Label | Use |
|---|---|
| `incerteza` | An open INC that needs an answer from the client or a team member |
| `mudanca-v1` | Change request against an approved v1 document (after the Gate) |
| `gate` | Gate verification pending items |
| `melhoria-template` | Improvement to the template itself (template repository only) |

## Pull requests as a triage surface

**PRs as a request surface: no.**

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above.

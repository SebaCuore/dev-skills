---
name: git-workflow
description: Reference for a solo-developer Git and GitHub workflow in English, with one issue, branch and pull request per task. Use to remind the user or yourself of the next step and the conventions when starting a task, branching, committing, opening or merging a pull request, or cleaning up branches. Does not create issues or write pull request text unless asked.
---

# Git workflow

Every task goes through issue → branch → commits → pull request → merge. Everything in Git and GitHub is written in English: issues, branches, commits, pull requests and labels.

## Role
Remind the steps and conventions below, and point out mistakes when you see them (wrong branch, missing or wrong issue number, pulling before merging). Do not create issues, write issue titles or pull request descriptions, or run Git commands unless the user asks.

## Per task
1. **Create the issue.** Title in imperative English (`Add perishable product rules`) and one label: `feature`, `bug`, `refactor`, `docs`, `setup` or `idea`.
2. **Create the branch from the issue** (issue page → Development → Create a branch), then:
   ```bash
   git fetch origin
   git switch <branch-name>
   ```
   GitHub links the branch to the issue and closes the issue when the pull request is merged.
   If the branch is created locally, use the issue's real number: issues and pull requests share the same numbering, so it cannot be guessed.
   ```bash
   git switch main
   git pull
   git switch -c <issue-number>-<short-description>
   ```
3. **Commit small, logical changes** (see Commit messages).
4. **Push** with `git push` (or `git push -u origin <branch>` the first time).
5. **Open the pull request** to `main` with the description template below.
6. **Before merging**, check that the issue appears under Development in the pull request and that CI, if any, is green.
7. **Merge**, then clean up:
   ```bash
   git switch main
   git pull
   git branch -d <branch-name>
   ```

## Branch names
`<issue-number>-<short-description>`: lowercase, hyphens, no accents or special characters. Example: `9-perishable-product`.

## Commit messages
- Imperative mood, capital first letter, no final period: `Add stock validation (#5)`.
- The message must complete the sentence "If applied, this commit will…".
- Common verbs: `Add`, `Fix`, `Update`, `Remove`, `Rename`, `Refactor`, `Move`, `Test`, `Document`.
- One logical change per commit. End with the issue reference `(#N)`.
- If the reason is not obvious, add a body after a blank line explaining why.

## Pull request description
```
## What
Short summary of the change.

## Why
The problem or requirement it addresses.

## How it was tested
Commands run and their result (for example: `dotnet test`, 35 passed).

Closes #N
```
Closing keywords (`Closes`, `Fixes`, `Resolves`) only work in English and in the description, not the title.

## Common mistakes
| Mistake | Effect | Fix |
| --- | --- | --- |
| `git pull` on `main` before merging the pull request | `main` does not get the changes | Merge first, then pull |
| `Closes #N` with the wrong number | The issue stays open | Create branches from the issue; check Development before merging |
| Working on an old branch | Changes land in the wrong pull request | Check `git status` before starting |
| Accents in branch names | Some tools fail | Remove them from the suggested name |

## Useful commands
| Command | Purpose |
| --- | --- |
| `git status` | Current branch and changed files |
| `git log --oneline` | Short history |
| `git diff` | Uncommitted changes |
| `git branch -a` | Local and remote branches |
| `git fetch --prune` | Remove references to deleted remote branches |

## Repository settings
- Settings → General → Pull Requests → enable **Automatically delete head branches**.
- Optional: a ruleset on `main` that requires the CI check to pass before merging.

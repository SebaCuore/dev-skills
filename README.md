# dev-skills

Reusable skills for AI coding agents (Claude Code and Claude), built from my own development workflow.

Each skill is a folder with a `SKILL.md` file. The agent reads the `description` of every skill and loads the full instructions only when a task matches.

## Packages
| Package | Purpose |
| --- | --- |
| `general/` | Language-agnostic workflow: planning, testing, reviewing, explaining, Git |
| `dotnet/` | C# and .NET specifics |

## Skills
| Skill | Package | Status |
| --- | --- | --- |
| `write-tests` | general | Ready |
| `explain-code` | general | Ready |
| `git-workflow` | general | Ready |
| `plan-project` | general | Planned |
| `decompose-problem` | general | Planned |
| `review-code` | general | Planned |
| `debug` | general | Planned |
| `understand-top-down` | general | Planned |
| `pre-release-checklist` | general | Planned |
| `dotnet-testing` | dotnet | Planned |
| `dotnet-conventions` | dotnet | Planned |
| `dotnet-common-errors` | dotnet | Planned |
| `dotnet-class-design` | dotnet | Planned |
| `dotnet-ci` | dotnet | Planned |

## Install

### Claude Code (all projects)
Copy each skill folder into your personal skills folder:
```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force general\* "$HOME\.claude\skills\"
Copy-Item -Recurse -Force dotnet\* "$HOME\.claude\skills\"
```

### Claude Code (one project)
Copy the skill folders into `.claude/skills/` at the root of that repository.

### Claude
Upload each skill from the Skills section of the settings.

## Writing a new skill
1. Open an issue named `Add <skill-name> skill`.
2. Create `<package>/<skill-name>/SKILL.md` with `name` and `description` in the front matter.
3. The `description` says **what** the skill does and **when** to use it. It is the only part the agent reads before deciding to load the skill.
4. Review it with one question: would an agent that reads only this file do what I expect?

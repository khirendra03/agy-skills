# agy-skills

Curated [Google Antigravity](https://antigravity.google/docs/skills/) agent skills stored under `.agents/skills/` so they auto-load in remote and local Antigravity sessions when this repository is attached or opened.

Sources (see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for upstream MIT licenses):
- [rmyndharis/antigravity-skills](https://github.com/rmyndharis/antigravity-skills) (commit `d6dfede`) — 15 skills
- [obra/superpowers](https://github.com/obra/superpowers) v7.1.0 (commit `522986d`) — 15 skills

## Included Skills (30)

### From `rmyndharis/antigravity-skills` (15)

#### Skill Manager (1)
| Skill | Summary |
| :--- | :--- |
| [`antigravity-skills-manager`](.agents/skills/antigravity-skills-manager/SKILL.md) | Search, install, update, and list skills from the Antigravity Skill Vault via npm CLI. |

#### `core-dev` Bundle (10)
| Skill | Summary |
| :--- | :--- |
| [`api-design-principles`](.agents/skills/api-design-principles/SKILL.md) | REST and GraphQL API design principles, checklists, and reference guides. |
| [`architecture-patterns`](.agents/skills/architecture-patterns/SKILL.md) | Clean Architecture, Hexagonal Architecture, and Domain-Driven Design patterns. |
| [`backend-architect`](.agents/skills/backend-architect/SKILL.md) | Scalable API, microservices, and distributed systems architecture guidance. |
| [`code-refactoring-refactor-clean`](.agents/skills/code-refactoring-refactor-clean/SKILL.md) | Refactoring with clean code and SOLID design principles. |
| [`code-review-excellence`](.agents/skills/code-review-excellence/SKILL.md) | Structured, constructive code review practices. |
| [`debugger`](.agents/skills/debugger/SKILL.md) | Systematic debugging for errors, test failures, and unexpected behavior. |
| [`error-handling-patterns`](.agents/skills/error-handling-patterns/SKILL.md) | Exceptions, Result types, error propagation, and graceful degradation. |
| [`frontend-developer`](.agents/skills/frontend-developer/SKILL.md) | React, Next.js, responsive layouts, state management, and performance. |
| [`git-advanced-workflows`](.agents/skills/git-advanced-workflows/SKILL.md) | Rebasing, cherry-picking, bisect, worktrees, and reflog recovery. |
| [`test-automator`](.agents/skills/test-automator/SKILL.md) | Test automation frameworks, CI/CD integration, and quality engineering. |

#### Web & UI Selection (4 additional)
| Skill | Summary |
| :--- | :--- |
| [`javascript-pro`](.agents/skills/javascript-pro/SKILL.md) | Modern JavaScript (ES6+, async patterns, browser/Node APIs). |
| [`ui-ux-designer`](.agents/skills/ui-ux-designer/SKILL.md) | Interface designs, wireframes, design tokens, and design systems. |
| [`ui-visual-validator`](.agents/skills/ui-visual-validator/SKILL.md) | Visual UI testing, screenshot analysis, and design-system validation. |
| [`wcag-audit-patterns`](.agents/skills/wcag-audit-patterns/SKILL.md) | WCAG 2.2 accessibility auditing and remediation guidance. |

*(Note: `frontend-developer` is part of both `core-dev` and the Web & UI selection and is included once.)*

### From `obra/superpowers` v7.1.0 (15)

| Skill | Summary |
| :--- | :--- |
| [`brainstorming`](.agents/skills/brainstorming/SKILL.md) | Design exploration and planning before creative work or feature implementation. |
| [`diagnosing-superpowers`](.agents/skills/diagnosing-superpowers/SKILL.md) | Diagnose session issues (repeated work, ignored plans, stumbles, skill misses) and build bug reports. |
| [`dispatching-parallel-agents`](.agents/skills/dispatching-parallel-agents/SKILL.md) | Coordinate 2+ independent tasks with parallel subagents. |
| [`executing-plans`](.agents/skills/executing-plans/SKILL.md) | Execute implementation plans inline in the current session. |
| [`finishing-a-development-branch`](.agents/skills/finishing-a-development-branch/SKILL.md) | Guide integration decisions once implementation and tests are complete. |
| [`receiving-code-review`](.agents/skills/receiving-code-review/SKILL.md) | Evaluate and verify code review feedback rigorously before applying changes. |
| [`requesting-code-review`](.agents/skills/requesting-code-review/SKILL.md) | Request and structure code reviews after tasks or before merging. |
| [`subagent-driven-development`](.agents/skills/subagent-driven-development/SKILL.md) | Execute implementation plans using isolated subagents and review loops. |
| [`systematic-debugging`](.agents/skills/systematic-debugging/SKILL.md) | Root-cause tracing and defense-in-depth debugging before proposing fixes. |
| [`test-driven-development`](.agents/skills/test-driven-development/SKILL.md) | Red-green-refactor TDD workflow before writing implementation code. |
| [`using-git-worktrees`](.agents/skills/using-git-worktrees/SKILL.md) | Ensure isolated feature workspaces via native tools or git worktrees. |
| [`using-superpowers`](.agents/skills/using-superpowers/SKILL.md) | Skill discovery and invocation discipline (includes Antigravity tool mapping). |
| [`verification-before-completion`](.agents/skills/verification-before-completion/SKILL.md) | Require verified command output before claiming work is complete or passing. |
| [`writing-plans`](.agents/skills/writing-plans/SKILL.md) | Write structured multi-step implementation plans from specs before coding. |
| [`writing-skills`](.agents/skills/writing-skills/SKILL.md) | Author, edit, and test agent skills before deployment. |

## Usage

### Remote / Cloud Projects
Attach `khirendra03/agy-skills` to a project in Antigravity so skills in `.agents/skills/` load automatically in remote conversations.

### Local Global Install (Desktop App / IDE / CLI)
Clone this repo and copy the skill folders to your global Antigravity skills directory:

```bash
git clone https://github.com/khirendra03/agy-skills.git
mkdir -p ~/.gemini/config/skills
cp -R agy-skills/.agents/skills/* ~/.gemini/config/skills/
```

### Add to a Specific Project
```bash
mkdir -p <project-root>/.agents/skills
cp -R agy-skills/.agents/skills/<skill-name> <project-root>/.agents/skills/
```

### Manual Upload
Any individual folder under `.agents/skills/<skill-name>/` can be uploaded directly via **Customizations > Skills** in the Antigravity UI.

### Native CLI Plugin Option for Superpowers
If you prefer managing Superpowers independently via the Antigravity CLI, you can also install it directly from upstream:

```bash
agy plugin install https://github.com/obra/superpowers
```

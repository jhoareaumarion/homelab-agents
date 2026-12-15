# homelab-agents

Claude Code subagents I use to develop my homelab apps. Project management and code both live on GitHub, so every agent's output ends up there as issues, pull requests, reviews or releases.

The apps are for personal use or for a small, closed group, run on one small cluster and maintained by one person. The agents work professionally (tested, reviewed, secure, reversible) but size everything to that: the simplest design that works, and no process or infrastructure the app does not need.

## Agents

| Agent | Role | Output |
|---|---|---|
| [`product-owner`](agents/product-owner.md) | Writes and prioritises user stories, epics and bugs | GitHub issues and labels |
| [`architect`](agents/architect.md) | Designs the technical approach and records significant decisions | Design comments on issues, ADR pull requests |
| [`ui-ux`](agents/ui-ux.md) | Designs user flows, screens, states and copy | Design specs on issues, mockup pull requests |
| [`developer`](agents/developer.md) | Implements one ready issue with tests | A pull request that closes the issue |
| [`reviewer`](agents/reviewer.md) | Reviews a pull request independently | A GitHub review: approve or request changes |
| [`release-ops`](agents/release-ops.md) | CI, container image, releases, GitOps deployment | Workflows, release notes, deployment pull requests |

The flow is: idea → `product-owner` (issue labelled `ready`) → `architect` and `ui-ux` (only when the approach or the screen is not obvious) → `developer` (pull request) → `reviewer` (review) → merge (auto-merge once required checks pass, otherwise by a human) → `release-ops` (release and deployment pull request).

Apart from enabling auto-merge on application repositories that require checks, no agent merges a pull request, publishes a release or changes the cluster without explicit approval.

## Skills

Skills run in the session that calls them, on demand, for a job that is not one agent's role.

| Skill | Does | Output |
|---|---|---|
| [`data-seeder`](skills/data-seeder/SKILL.md) | Turns the open `data-request` issues of Chalker's feedback repository into seed entries | One Chalker pull request that closes the requests it covers |

## Conventions the agents share

- **Labels:** `story`, `bug`, `task`, `ready`, one `model:*` per ready issue, plus `epic` and `priority:high` when needed
- **Model:** `product-owner` labels each ready issue `model:haiku`, `model:sonnet` or `model:opus`, and `architect` may change it. The label does nothing by itself: the session that starts `developer` passes that model to it, and a session implementing the issue directly is switched with `/model`.
- **Branches:** `feat/<issue>-<slug>`, `fix/<issue>-<slug>`, `chore/<issue>-<slug>`
- **Commits:** Conventional Commits
- **Decisions:** a handful of architecture decision records, in `docs/adr/` unless the project says otherwise
- **Designs:** a self-contained HTML mockup per new screen when one is needed, in `docs/design/<issue>-<slug>/` unless the project says otherwise
- **Versions:** Semantic Versioning, `vMAJOR.MINOR.PATCH` tags
- **Project specifics** (stack, commands, code style) come from each project's own `CLAUDE.md`, not from the agents.

## Installing

Claude Code loads subagents from `~/.claude/agents` (all projects) or `<project>/.claude/agents` (one project). Link this repository's agents into one of them:

```sh
# for every project
mkdir -p ~/.claude/agents
ln -s "$PWD"/agents/*.md ~/.claude/agents/

# or for a single project
mkdir -p /path/to/project/.claude/agents
ln -s "$PWD"/agents/*.md /path/to/project/.claude/agents/
```

Skills load from `~/.claude/skills` or `<project>/.claude/skills`, one folder each:

```sh
mkdir -p ~/.claude/skills
ln -s "$PWD"/skills/* ~/.claude/skills/
```

The agents use the GitHub MCP server, registered under the name `github`; `data-seeder` uses the `gh` CLI.

## Layout

```
agents/          One Markdown file per agent: frontmatter, then its instructions
skills/          One folder per skill, with its SKILL.md
shared/          Prompt fragments and tool helpers reused by several agents
docs/            Design notes and how-to guides
```

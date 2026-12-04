# homelab-agents

Claude Code subagents I use to develop my homelab apps. Project management and code both live on GitHub, so every agent's output ends up there as issues, pull requests, reviews or releases.

## Agents

| Agent | Role | Output |
|---|---|---|
| [`product-owner`](agents/product-owner.md) | Writes and prioritises user stories, epics and bugs | GitHub issues, labels, milestones |
| [`developer`](agents/developer.md) | Implements one ready issue with tests | A pull request that closes the issue |
| [`reviewer`](agents/reviewer.md) | Reviews a pull request independently | A GitHub review: approve or request changes |
| [`release-ops`](agents/release-ops.md) | CI, container image, releases, GitOps deployment | Workflows, release notes, deployment pull requests |

The flow is: idea → `product-owner` (issue labelled `ready`) → `developer` (pull request) → `reviewer` (review) → merge by a human → `release-ops` (release and deployment pull request).

No agent merges a pull request, publishes a release or changes the cluster without explicit approval.

## Conventions the agents share

- **Labels:** `story`, `epic`, `bug`, `task`, `ready`, `priority:high`, `priority:medium`, `priority:low`
- **Branches:** `feat/<issue>-<slug>`, `fix/<issue>-<slug>`, `chore/<issue>-<slug>`
- **Commits:** Conventional Commits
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

The agents use the GitHub MCP server, registered under the name `github`.

## Layout

```
agents/          One Markdown file per agent: frontmatter, then its instructions
shared/          Prompt fragments and tool helpers reused by several agents
docs/            Design notes and how-to guides
```

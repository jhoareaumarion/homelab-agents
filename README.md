# homelab-agents

Claude Code subagents I use to develop my homelab apps. Project management and code both live on GitHub, so every agent's output ends up there as issues, pull requests, reviews or releases.

The apps are for personal use or for a small, closed group, run on one small cluster and maintained by one person. The agents work professionally (tested, reviewed, secure, reversible) but size everything to that: the simplest design that works, and no process or infrastructure the app does not need.

## Agents

| Agent | Role | Output |
|---|---|---|
| [`product-owner`](agents/product-owner.md) | Writes and prioritises user stories, epics and bugs, and groups them into milestones | GitHub issues, labels, milestones and project cards |
| [`architect`](agents/architect.md) | Designs the technical approach and records significant decisions | Design comments on issues, ADR pull requests |
| [`ui-ux`](agents/ui-ux.md) | Designs user flows, screens, states and copy | Design specs on issues, mockup pull requests the owner merges |
| [`developer`](agents/developer.md) | Implements one ready issue with tests | A pull request that closes the issue |
| [`release-ops`](agents/release-ops.md) | CI, container image, releases, GitOps deployment | Workflows, release notes, deployment pull requests |

The flow is: idea → `product-owner` (issue in a milestone, labelled `ready`) → `architect` (only when the approach is not obvious) and `ui-ux` (a mockup issue whenever a screen changes; the owner validates the mockup by merging its pull request) → `developer` (pull request) → merge (auto-merge once required checks pass) → `release-ops` (release and deployment).

Every change goes through a pull request: no agent pushes to a default branch. Apart from enabling auto-merge on application repositories that require checks (never on a mockup pull request), no agent merges a pull request, publishes a release or changes the cluster without explicit approval.

## Skills

Skills run in the session that calls them, on demand, for a job that is not one agent's role.

| Skill | Does | Output |
|---|---|---|
| [`data-seeder`](skills/data-seeder/SKILL.md) | Turns the open `data-request` issues of Chalker's feedback repository into seed entries | One Chalker pull request that closes the requests it covers |

## Conventions the agents share

- **Milestones:** a milestone is a version, the issues delivered together. Every issue belongs to one as soon as it is defined enough to be built; its description ends with the build order
- **Labels:** one kind (`epic`, `story`, `bug`, `task`), `ready`, one `model:*` per ready issue, one `area:*` per issue (a sub-issue takes its epic's), `priority:*` when needed
- **Project board:** when the project's `CLAUDE.md` names a GitHub Project, every issue is on it, its fields follow the labels, and its Status follows the work
- **Hotfixes:** a problem in the running app that cannot wait is still an issue first: a `bug` labelled `hotfix`, in the milestone being built, fixed on its own branch from the default branch, outside the build order
- **Mockups:** a screen that is added or changed has its own mockup issue; the story needs it, and the mockup counts as validated once the owner has merged its pull request
- **Model:** `product-owner` labels each ready issue `model:haiku`, `model:sonnet` or `model:opus`, and `architect` may change it. The label does nothing by itself: the session that starts `developer` passes that model to it, and a session implementing the issue directly is switched with `/model`.
- **Subagent names:** a session launches each agent by its own type (`developer`, never `general-purpose` told to follow `developer.md`), so the agent must be [installed](#installing). The Agent call's `description` is 5 words at most and starts with the model: `[sonnet] #123 Export CSV`
- **Branches:** `feat/<issue>-<slug>`, `fix/<issue>-<slug>`, `chore/<issue>-<slug>`
- **Commits:** Conventional Commits
- **Decisions:** a handful of architecture decision records, in `docs/explanation/adr/`
- **Designs:** self-contained HTML mockups in `docs/ui-design/mockups/`, listed in its `index.html` gallery and built on `docs/ui-design/design-system/` when the project has one
- **Merges:** merge commits; the Conventional Commit types of the commits a pull request brings set the next version
- **Versions:** Semantic Versioning, `vMAJOR.MINOR.PATCH` tags
- **Project specifics** (stack, commands, code style, the GitHub Project, the list of areas) come from each project's own `CLAUDE.md`, not from the agents. These defaults follow Chalker's layout.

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

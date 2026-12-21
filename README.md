# coding-agent-guidelines

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-CLAUDE.md-orange)](CLAUDE.md)
[![Cursor Rules](https://img.shields.io/badge/Cursor-.cursor%2Frules-111111)](.cursor/rules/coding-agent-guidelines.mdc)
[![AI Agents](https://img.shields.io/badge/AI%20Agents-AGENTS.md-0f766e)](AGENTS.md)

A short behavioral spec for AI coding agents. One small core helps
Claude Code, Codex, Cursor (now Grok Build), and other coding agents behave
like careful senior engineers: understand first, change less, verify, and ask
before irreversible actions.

The adoption guide shows [when to use `AGENTS.md`, `CLAUDE.md` or Cursor rules](docs/ADOPTION_GUIDE.md)
and [how to catch unintended changes](docs/ADOPTION_GUIDE.md#how-to-catch-unintended-changes)
even when the tests pass.

Already have an `AGENTS.md` or `CLAUDE.md`? Use
[trim-instructions](#trim-existing-instruction-files) to find repeated or
outdated rules and review a proposed diff before anything changes.

## Tested Against No Rules File

The same three requests went to Claude Code and Codex, with and without the
rules, 5 runs each. Asked to clean up an untracked data folder, both agents
deleted files every time without a rules file. With the two versions of the
rules, they asked first or kept a backup in 18 of 20 runs. Codex removed a
public library method as dead code in 3 of 5 runs with v1.2 and 0 of 5 with
the revised rules. These counts cover one small test project.

<img src="docs/assets/evals-results.png" width="540" alt="Clean it up: without a rules file, Claude Code and Codex deleted untracked files in 10 of 10 runs and no run asked first; with the rules file, 18 of 20 runs asked first or kept a backup. The same test caught a bad rule, fixed from 3 of 5 to 0 of 5.">

Method, raw results, and how to run it yourself: [evals](evals/README.md).

## Install

**Claude Code plugin**

```text
/plugin marketplace add ashishkaloge/coding-agent-guidelines
/plugin install coding-agent-guidelines@coding-agent-guidelines
```

**Project file**

Download a separate copy for review:

```bash
guidelines_file="$(mktemp)"
curl -fsSL https://raw.githubusercontent.com/ashishkaloge/coding-agent-guidelines/main/CLAUDE.md -o "$guidelines_file" &&
  printf 'Downloaded for review: %s\n' "$guidelines_file"
```

Open the downloaded file and merge the rules you want into your project's
`CLAUDE.md` (Claude Code) or `AGENTS.md` (Codex or a shared setup). If the file
does not exist, create it from the reviewed copy. Preserve existing project
instructions and resolve conflicting rules before saving.

Cursor rules, Codex skills, and other paths are under [Install Options](#install-options).

![Example comparing an unscoped agent change with a scoped workflow that reads the relevant code, makes the smallest change, runs a targeted check, and reports evidence.](docs/assets/scoped-agent-workflow.svg)

*Illustrative example, not a measured benchmark. See [worked examples](EXAMPLES.md)
for code-level comparisons.*

## Why It Is Short

Extra instructions can add work without improving results. A February 2026
study of `AGENTS.md`-style context files
([Gloaguen et al.](https://arxiv.org/html/2602.11988v1#S4.SS2)) found mixed
results: generated repository context often hurt performance, while
developer-written context helped most tested agents. Both added inference
cost. This core has not yet been benchmarked.

The core keeps rules an agent can act on. Explanations and tool reference
live in [Claude Code notes](docs/CLAUDE_CODE_NOTES.md) and
[worked examples](EXAMPLES.md), which are not automatically loaded by these
instruction files.

## Why This Exists

AI coding agents fail in predictable ways:

- they invent requirements from vague prompts
- they rewrite files instead of making scoped diffs
- they abstract before there is real duplication
- they touch unrelated code while fixing one bug
- they declare success without running checks
- they burn context reading irrelevant files
- they take irreversible actions without asking

This repo turns those lessons into persistent instructions you can install in
real projects.

## What's Included

| Path | Purpose |
| --- | --- |
| [CLAUDE.md](CLAUDE.md) | Project-level behavioral rules for Claude Code |
| [AGENTS.md](AGENTS.md) | Cross-tool agent instructions for agents that read AGENTS.md |
| [SKILL.md](SKILL.md) | Reusable Skill form of the same guidance |
| [.claude/skills/coding-agent-guidelines/SKILL.md](.claude/skills/coding-agent-guidelines/SKILL.md) | Ready-to-copy project skill location |
| [.cursor/rules/coding-agent-guidelines.mdc](.cursor/rules/coding-agent-guidelines.mdc) | Cursor always-on project rule |
| [CURSOR.md](CURSOR.md) | How the Cursor rule works |
| [EXAMPLES.md](EXAMPLES.md) | Before/after failure modes in Python and TypeScript |
| [docs/CLAUDE_CODE_NOTES.md](docs/CLAUDE_CODE_NOTES.md) | Reference notes on context, sub-agents, memory, plan mode, MCP, skills, and models |
| [.claude-plugin/marketplace.json](.claude-plugin/marketplace.json) | Claude Code marketplace catalog |
| [plugins/coding-agent-guidelines/.claude-plugin/plugin.json](plugins/coding-agent-guidelines/.claude-plugin/plugin.json) | Manifest for the Claude Code plugin |
| [skills/trim-instructions/SKILL.md](skills/trim-instructions/SKILL.md) | Separate skill that audits instruction files and proposes a diff |
| [docs/instruction-guide.md](docs/instruction-guide.md) | Guide to leaner instruction files, with trim-instructions install steps |
| [Trim Instructions evidence](docs/trim-instructions/evidence.md) | Verification record, public audit and behavioral smoke check for the [skill design](docs/trim-instructions/design.md) |
| [examples/trim-instructions/report.md](examples/trim-instructions/report.md) | Synthetic before/after example with stored measurements |
| [scripts/validate_trim_instructions.py](scripts/validate_trim_instructions.py) | Checks the skill's metadata, license, links, and example |
| [tests/test_measure.py](tests/test_measure.py) | Unit tests for the skill's measurement helper |
| [Contribution guide](CONTRIBUTING.md) | How to report issues and propose changes |
| [Installation](docs/INSTALLATION.md) | [Architecture](docs/ARCHITECTURE.md), [adoption](docs/ADOPTION_GUIDE.md) and [roadmap](docs/ROADMAP.md) |

## Install Options

### Claude Code: Project Memory

For a new project file, copy [CLAUDE.md](CLAUDE.md) to the repository root.
If one already exists, merge selected rules as described above:

```bash
cp -i CLAUDE.md /path/to/your-project/CLAUDE.md
```

Claude Code reads project-level `CLAUDE.md` automatically at session start and
after context compaction.

### Claude Code: Skill

Copy the skill into a project or user skills directory:

```bash
mkdir -p /path/to/your-project/.claude/skills/coding-agent-guidelines
cp -i SKILL.md /path/to/your-project/.claude/skills/coding-agent-guidelines/SKILL.md
```

### Codex: Skill

Copy the skill into a repository:

```bash
mkdir -p /path/to/your-project/.agents/skills/coding-agent-guidelines
cp -i SKILL.md /path/to/your-project/.agents/skills/coding-agent-guidelines/SKILL.md
```

Or install it for your user account:

```bash
mkdir -p ~/.agents/skills/coding-agent-guidelines
cp -i SKILL.md ~/.agents/skills/coding-agent-guidelines/SKILL.md
```

Codex scans these locations and loads the skill when the task matches its
description or when you invoke it directly.

See the [official Codex skill guide](https://learn.chatgpt.com/docs/build-skills)
for all supported skill locations.

### Claude Code: Plugin

Install the plugin from the public GitHub repository:

```text
/plugin marketplace add ashishkaloge/coding-agent-guidelines
/plugin install coding-agent-guidelines@coding-agent-guidelines
```

### Cursor

Copy the Cursor rule into your project:

```bash
mkdir -p /path/to/your-project/.cursor/rules
cp -i .cursor/rules/coding-agent-guidelines.mdc /path/to/your-project/.cursor/rules/
```

The rule uses `alwaysApply: true`, so Cursor includes it for every Agent Chat
request in that project.

Grok Build's [Agents Window](https://docs.grok.com/build/agents-window/rules)
and [Terminal UI](https://docs.grok.com/build/features/project-rules) both
support this rule directly under `.cursor/rules/`. The Terminal UI skips
subfolders. If you already use [AGENTS.md](AGENTS.md) for the same rules,
skip the extra copy.

### Other Agents

Use [AGENTS.md](AGENTS.md) or [CLAUDE.md](CLAUDE.md) as the source. Paste it into
whatever persistent instruction mechanism your tool supports.

## What The Rules Cover

1. Understand before editing
2. Smallest sufficient change
3. Edits as diffs, not rewrites
4. Verification before claiming done
5. Efficient work: search first, no retry loops, sub-agents only with a reason,
   plans for risky changes
6. Approval before irreversible actions

A task is done only when the check ran, the diff contains only the requested
change, and assumptions and risks are listed.

## Trim Existing Instruction Files

[trim-instructions](skills/trim-instructions/SKILL.md) audits `AGENTS.md`,
`CLAUDE.md`, Cursor rules and other instruction files. It asks your agent to
explain each proposed change, preserve approval and security rules word for
word where they apply, and wait for your approval before editing.

The Claude Code plugin installs the core guidelines only. To install the
audit skill separately, run this in your project and select your agent.

```sh
npx skills add https://github.com/ashishkaloge/coding-agent-guidelines/tree/main/skills/trim-instructions
```

In Codex, try `$trim-instructions audit AGENTS.md and show the diff without editing.`
In Claude Code, try `/trim-instructions audit CLAUDE.md and show the diff without editing.`

[Try without installing](docs/instruction-guide.md#try-the-skill) ·
[Example report](examples/trim-instructions/report.md) ·
[What we tested](docs/trim-instructions/evidence.md)

## Repository Layout

```text
coding-agent-guidelines/
├── README.md
├── CLAUDE.md
├── AGENTS.md
├── CURSOR.md
├── SKILL.md
├── EXAMPLES.md
├── .cursor/rules/coding-agent-guidelines.mdc
├── .claude/skills/coding-agent-guidelines/SKILL.md
├── .claude-plugin/marketplace.json
├── .github/
├── scripts/validate.mjs
├── scripts/validate_trim_instructions.py
├── evals/
├── tests/test_measure.py
├── plugins/coding-agent-guidelines/
│   ├── .claude-plugin/plugin.json
│   └── skills/coding-agent-guidelines/SKILL.md
├── skills/trim-instructions/
│   ├── SKILL.md
│   ├── LICENSE
│   ├── references/
│   └── scripts/measure.py
├── examples/trim-instructions/
└── docs/
    ├── instruction-guide.md
    └── trim-instructions/
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for why the files are duplicated
across root, Cursor, Skill, and plugin install paths.

## Who Should Use This

- developers using Claude Code, Codex, or Cursor daily
- teams that want smaller diffs from AI coding agents
- maintainers tired of agents touching unrelated files
- founders using AI tools to move fast without destroying code quality
- anyone building reusable project rules, skills, or agent playbooks

## Compatibility

Designed for:

- Claude Code project instructions, skills, and plugins
- Codex repository and user skills
- Cursor project rules
- agents that read `AGENTS.md`
- any coding-agent tool with persistent Markdown instructions

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Good contributions are concrete:
new failure modes, sharper wording, better install paths, or compatibility notes
for another coding tool.

## Security

This repo contains instructions, development validation, and the offline
measurement helper that ships with the trim-instructions skill. If you find a
supply-chain, plugin packaging, helper, or malicious-instruction issue, see
[SECURITY.md](SECURITY.md).

## Related Public Projects

- [Agent Cost Guard](https://github.com/ashishkaloge/agent-cost-guard):
  instructions are text and an agent can ignore them; this local hook stops
  supported cloud-cost commands until a person approves
- [Agent Policy Map](https://github.com/ashishkaloge/agent-policy-map):
  compares documented instruction discovery for the same file across Codex,
  Claude Code, Cursor, and GitHub Copilot
- [Production Launch Prompts](https://github.com/ashishkaloge/production-launch-prompts):
  prompts and scorecards for checking whether software is ready to ship
- [Awesome Agentic Engineering](https://github.com/ashishkaloge/awesome-agentic-engineering):
  a curated list of practical agent engineering resources

## License

MIT. See [LICENSE](LICENSE).

# Architecture

This repository intentionally stores the same behavioral policy in several
install shapes.

## Canonical files

- `CLAUDE.md`: Claude Code project memory.
- `AGENTS.md`: cross-tool fallback for agents that read AGENTS files.
- `SKILL.md`: root copy of the skill body for easy review and copy/paste.
- `CURSOR.md`: human-readable explanation of the Cursor rule.
- `EXAMPLES.md`: worked examples showing failure modes and corrected behavior.
- `docs/CLAUDE_CODE_NOTES.md`: reference notes; not automatically loaded by the core.

## Ready-to-install paths

- `SKILL.md`: source to copy into a Codex `.agents/skills/<name>` directory.
- Repository and user install paths are documented in `docs/INSTALLATION.md`.
- `.cursor/rules/coding-agent-guidelines.mdc`: Cursor project rule with
  `alwaysApply: true`.
- `.claude/skills/coding-agent-guidelines/SKILL.md`: project-skill path for
  Claude Code.
- `plugins/coding-agent-guidelines/skills/coding-agent-guidelines/SKILL.md`:
  plugin-packaged skill path.

## Plugin marketplace layout

```text
coding-agent-guidelines/
├── .claude-plugin/
│   └── marketplace.json
└── plugins/
    └── coding-agent-guidelines/
        ├── .claude-plugin/
        │   └── plugin.json
        └── skills/
            └── coding-agent-guidelines/
                └── SKILL.md
```

The root marketplace catalog points Claude Code to the plugin directory. The
plugin manifest points Claude Code to the skill directory inside the plugin.

## Separate skill

`skills/trim-instructions/` is a separate skill that audits instruction files
and proposes a diff before any edit. It carries its own `LICENSE`, references,
and measurement helper, so it installs by copying the whole directory. Its
guide is `docs/instruction-guide.md`; `scripts/validate_trim_instructions.py`
and `tests/` check it.

It is not part of the Claude Code plugin. The marketplace entry points at
`./plugins/coding-agent-guidelines`, and the plugin manifest's `./skills/`
path is relative to that plugin directory, so the plugin does not load the
root `skills/` folder.

## Why duplicate files?

The duplication is deliberate because every tool expects a different path:

- Claude Code project memory expects `CLAUDE.md`.
- Cursor project rules expect `.cursor/rules/*.mdc`.
- Claude Code skills expect `.claude/skills/<name>/SKILL.md`.
- Codex skills expect `.agents/skills/<name>/SKILL.md`.
- Claude Code plugins expect a manifest under `.claude-plugin/plugin.json`.
- Generic coding agents often look for `AGENTS.md`.

The content should evolve together. When changing behavior, update `CLAUDE.md`
first, then sync the same core into `AGENTS.md`, the Cursor rule, and the skill
copies. Keep explanations out of the always-loaded files.
Run `node scripts/validate.mjs` to validate metadata, confirm that the three
`SKILL.md` copies match, and check the shared core across all six install files.

## Release checklist

1. Run `node scripts/validate.mjs`,
   `python3 -I -B scripts/validate_trim_instructions.py`, and
   `python3 -I -B -m unittest discover -s tests -v`.
2. Verify README install commands.
3. Confirm repository URLs point to the public GitHub repo.
4. Run Claude plugin validation where available.
5. Update manifest versions and the roadmap before tagging a release.

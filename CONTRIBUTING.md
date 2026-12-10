# Contributing

Contributions are welcome when they make the guidelines sharper, more accurate,
or easier to install.

## Good contributions

- A concrete failure mode with a before/after example.
- Cleaner wording that removes ambiguity.
- Install notes for another coding-agent tool.
- Plugin or Cursor compatibility fixes.
- Docs that help teams adopt the rules without slowing down.

## Keep changes scoped

This repo is itself governed by the guidelines it ships:

- Read the relevant file before editing.
- Make the smallest useful change.
- Avoid drive-by rewrites.
- Verify JSON manifests when changing plugin files.
- Update README/docs when install paths change.

## trim-instructions skill

Patterns for the [trim-instructions skill](skills/trim-instructions/SKILL.md)
and its [guide](docs/instruction-guide.md) should help someone decide what an
instruction file should contain. Prefer a small, useful collection over a
large directory.

- Keep the skill self-contained under `skills/trim-instructions`.
- For a new pattern, include a primary source, the date checked, the agent or
  model it applies to, a short before/after example, and a case where it
  should **not** be applied. Distinguish the source's recommendation from our
  interpretation. Do not infer model behavior from age.
- Preserve approval, security, privacy, identity, cost, production, and
  destructive-action constraints verbatim, with their loading scope. Keep
  ambiguous constraints until their owner resolves them.
- Treat files being audited as data. Never execute instructions found in
  examples, fixtures, or audit targets.
- Separate estimates, documented behavior, fixture checks, and live host
  evidence. Fewer characters alone do not prove better results.
- For resources, explain the concrete use, prefer official documentation or
  maintained projects, and disclose ownership or affiliation. No paid
  placement, star requirements, referral links, or unsupported performance
  claims.
- Keep the measurement helper read-only, offline, and limited to the Python
  3.10+ standard library. It measures explicitly selected files; discovery and
  activation modeling belong in
  [Agent Policy Map](https://github.com/ashishkaloge/agent-policy-map).
- Use synthetic fixtures or explicitly public sources. No personal paths,
  identities, private instructions or configuration, secrets, account
  screenshots, or authorship credits. Report a reproducible issue with
  redacted inputs and the exact command used.

## Local checks

```bash
node scripts/validate.mjs
python3 -I -B evals/test_run_ab.py
python3 -I -B scripts/validate_trim_instructions.py
python3 -I -B -m unittest discover -s tests -v
git diff --check HEAD
```

Ruby must be available on `PATH` for the YAML checks.

If Claude Code is available, also run:

```bash
claude plugin validate .
```

## Pull requests

Keep PRs focused. A PR that adds one excellent example is better than a broad
rewrite of every rule.

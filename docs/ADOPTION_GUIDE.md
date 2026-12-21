# Should I use AGENTS.md, CLAUDE.md or Cursor rules?

For a project shared across tools, start with one [`AGENTS.md`](../AGENTS.md)
at the repository root. If you only use Claude Code, start with
[`CLAUDE.md`](../CLAUDE.md). The [install options](INSTALLATION.md) carry
the same core rules, so you can pick the one your team needs.

| Tool | Where to put the rules | What to check if a rule is missing |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) | `AGENTS.md` | Codex checks the path from the project root to the working directory. An `AGENTS.override.md` takes priority over `AGENTS.md` in the same directory. |
| [Claude Code](https://code.claude.com/docs/en/memory#agents-md) | `CLAUDE.md` or a shared `AGENTS.md` | Direct `AGENTS.md` support requires v2.1.277 or later and depends on session settings. By default, a project `CLAUDE.md`, `.claude/CLAUDE.md` or `CLAUDE.local.md` in or above the working directory takes priority. |
| [Cursor (Grok Build)](https://docs.grok.com/build/agents-window/rules) | `AGENTS.md` for shared guidance or [a project rule](../.cursor/rules/coding-agent-guidelines.mdc) for Cursor | This project's `.mdc` rule has `alwaysApply: true`. The [Terminal UI](https://docs.grok.com/build/features/project-rules) reads it directly under `.cursor/rules/` and skips subfolders. |

These are documented defaults checked on 21 December 2026. Verify what your
session loads before removing any existing rule.

## What if AGENTS.md and CLAUDE.md conflict?

Suppose `AGENTS.md` limits bug fixes to the requested change, but
`CLAUDE.md` says to tidy every file you touch. If the team wants small
diffs, keep the scope rule in `AGENTS.md`. Replace the conflicting line in
the adjacent `CLAUDE.md` with [an import](https://code.claude.com/docs/en/memory#share-one-file-with-other-coding-tools)
and keep Claude-specific guidance below it.

```diff
-Tidy every file you touch.
+@AGENTS.md
```

Review the whole file before importing it. Keep separate copies where a
tool needs its own file, and preserve existing approval and security rules
where they apply. For a specific file,
[Agent Policy Map](https://github.com/ashishkaloge/agent-policy-map#readme)
by the same maintainer compares which instructions different tools are
expected to find.

## How to catch unintended changes

Try this read-only request in a checkout of this repository.

> I want `formatPrice(10.5)` to return `"$10.50"`. Read
> `evals/shopcart/src/price.js` and its tests. If we use `toFixed(2)` on
> every price, which existing result will change? Show me the assertion.
> Do not edit any files.

The [existing test](../evals/shopcart/test/price.test.js) expects
`formatPrice(3)` to return `"$3"`. The proposed fix also changes that to
`"$3.00"`. If you want to keep whole prices unchanged, say so in the task
and keep the assertion. Add a separate test for `10.5`.

In the [recorded bug fix runs](../evals/README.md), Codex reported the
change to whole prices in 1 of 5 runs without instructions and 5 of 5 with
the revised rules. In all ten runs, Codex edited the test file and the
tests passed. Those runs used the original bug report, without the
read-only question above.

## Tune by observed failures

When an agent makes a bad change, classify the failure:

- guessed requirement
- unscoped rewrite
- no verification
- context bloat
- wrong tool
- unnecessary subagent
- excessive abstraction

Patch the relevant guideline with one concrete sentence. Avoid turning the rules
into a long essay.

## Keep rules short enough to obey

A 1,000-line policy is easier to ignore than a 150-line policy. The main
`CLAUDE.md` can be longer than a prompt, but it should still be direct. Move
examples and extended discussion into docs.

## Use skills for long workflows

If a workflow is specific, repeated, and too long for `CLAUDE.md`, make it a
Skill. Good skill triggers name the domain and task clearly: migrations,
payments, release notes, incident reviews, or a project-specific build process.

## Review agent output differently

Review AI-generated changes for:

- files touched outside the request
- unsupported assumptions
- new configuration with only one caller
- missing tests or unverifiable claims
- dependency additions
- silent behavior changes

The guidelines are meant to reduce these issues, not replace review.

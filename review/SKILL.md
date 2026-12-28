---
name: review
description: "Full review pass on code changes in two stages: first find and fix correctness bugs, then clean up the changed code for reuse, simplicity, efficiency, and right-layer placement. Use when the user asks to review, review and simplify, clean up, or polish the current diff, a branch, a PR, or specific files. Pass --report-only to list findings without editing."
---

# Review

Two passes over the same changes, in this order: **bugs**, then **simplify**. Bugs go first so the cleanup works on correct code and never simplifies away logic a fix still needs.

By default, apply fixes. With `--report-only`, or when reviewing someone else's PR, only report.

## 1. Scope

- If the user named a target (PR, branch, commit range, paths), review that.
- Otherwise review uncommitted changes plus commits on the current branch since its merge-base with the default branch.
- Read the full diff, then the full current version of each changed file, not just the hunks.
- Read the repo's own rules: `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`, `CODING_STANDARDS.md`, and lint/format configs. Repo rules override every heuristic below.
- If the changes come from an issue, PR description, or spec, read it so "correct" means "does what was asked".

If the agent can run subagents, give each pass its own fresh-context reviewer and keep the main thread for verifying and fixing. Otherwise run the passes yourself, one after the other.

## 2. Pass one: bugs

Look only for things that make the code behave wrongly. Check:

- Logic: wrong conditions, inverted checks, off-by-one, missing cases in branches or switches, wrong defaults.
- Data: null/undefined/empty inputs, unexpected shapes, type narrowing that lies, unsafe casts.
- Async and state: races, missing awaits, stale closures, double submits, state that is never reset, cleanup that never runs.
- Boundaries: error paths swallowed or mis-reported, partial failure leaving inconsistent state, retries that duplicate side effects.
- Integration: callers and call sites the change breaks, changed contracts (API, schema, props, events) without matching updates, migrations and backward compatibility.
- Security: untrusted input reaching queries, HTML, shell, or file paths; missing auth or ownership checks; secrets in code or logs.
- Spec: requirements missing or done wrong, behavior nobody asked for.

For every candidate, **verify before reporting**: read the callers, trace the actual values, and describe the concrete input and state that produce the wrong result. Drop anything you cannot make concrete. Do not report style here.

Fix confirmed bugs with the smallest change that makes the code correct.

## 3. Pass two: simplify

Now review the changed code, including pass-one fixes, for quality. Behavior must not change. Check:

- Reuse: logic that duplicates an existing util, component, hook, or helper in the repo; search before concluding nothing exists.
- Simplification: dead code, needless branches or wrappers, indirection with one caller, abstractions for needs that do not exist yet, state that could be derived.
- Efficiency: repeated work in loops or renders, redundant fetches or queries, unbounded growth, work that could be skipped or batched.
- Altitude: code living in the wrong layer or module, business logic in UI, generic helpers buried in feature code, leaky module boundaries.
- Consistency: naming, file structure, and patterns that diverge from how the rest of the repo does the same thing.

Stay inside the diff and its immediate surroundings. Do not refactor unrelated code. Skip what formatters and linters already enforce. Tell this pass which findings pass one already fixed or deliberately skipped, so they are not raised again.

Apply the cleanups that are clearly better. Leave judgment calls as suggestions.

## 4. Report

One combined summary:

- **Bugs fixed**: file and line, what was wrong, the input that triggered it, what changed.
- **Cleanups applied**: file and line, one line each.
- **Not changed**: findings skipped or left as suggestions, with the reason.
- **Unverified**: say plainly that tests and builds were not run, unless the user asked for them and they ran.

Keep it terse: one line per finding where possible.

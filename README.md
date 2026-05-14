# react-code-review

A [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) skill for reviewing React + TypeScript files against a small set of explicit rules.

It checks 16 rules across two areas:

- **Structure** — project layout, import order, types, component/hook templates, section ordering.
- **Correctness** — the React Rules of Hooks and Purity, plus a few common re-render bugs.

Safe fixes are applied automatically. Anything risky is reported with a `file:line` reference and a suggested fix.

## Install

This is a Claude Code skill, so installation is just placing the folder in your skills directory.

```bash
# Personal — available in every project
git clone <repo-url> ~/.claude/skills/react-code-review

# Per-project — committed with the repo
git clone <repo-url> .claude/skills/react-code-review
```

Verify it loaded by running `/skills` inside Claude Code.

## Usage

```
/react-code-review                              # review files modified in this session, or `git status`
/react-code-review src/app/components/Foo.tsx   # review a specific file
```

It also triggers on natural phrases like *"review my React code"* or *"check this for re-render bugs"*.

## Rules

### Correctness (CRITICAL — always reported)

- [`react-rules-purity.md`](rules/react-rules-purity.md) — components and hooks must be pure
- [`react-rules-hooks.md`](rules/react-rules-hooks.md) — only call hooks at the top level, from React functions
- [`react-rules-calling.md`](rules/react-rules-calling.md) — don't call components as functions or pass hooks as values

### Common bugs (MEDIUM — auto-fixed when small)

- [`rerender-no-inline-components.md`](rules/rerender-no-inline-components.md) — don't define components inside components
- [`rerender-derived-state-no-effect.md`](rules/rerender-derived-state-no-effect.md) — derive state during render, not in effects
- [`rerender-dependencies.md`](rules/rerender-dependencies.md) — use primitive values in effect dependencies
- [`rerender-functional-setstate.md`](rules/rerender-functional-setstate.md) — prefer functional `setState`
- [`rendering-conditional-render.md`](rules/rendering-conditional-render.md) — use ternary instead of `&&` for non-boolean falsy values

Each rule file has a short wrong/right example. The full process and the structural rules live in [`SKILL.md`](SKILL.md).

## Scope

The skill reviews only the files you point it at (or those modified in the current session / `git status`). It skips tests, stories, configs, type declarations, and generated files automatically.

It defers to existing project conventions: if neighboring files already use a different pattern, that pattern wins for existing files. The opinionated structure rules apply mainly to new files.

## What it isn't

It isn't a linter and doesn't replace ESLint or `eslint-plugin-react-hooks` — run both. It doesn't review accessibility, security, business logic, or tests. The rule set is intentionally small.

## Adapting it

The rules are plain markdown. If your project uses different conventions (path-mapped imports, a non-`src/app/` layout, a different section comment style), edit `SKILL.md` directly. The correctness rules in `rules/` are universal React rules and shouldn't need changes.

## Contributing

Issues and PRs are welcome — especially new rules with a clear wrong/right example, or cases where the auto-fix is too aggressive.

## License

MIT

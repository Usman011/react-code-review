---
name: react-code-review
description: "Focused React/TypeScript code review. Runs against a fixed rule set, auto-fixes safe violations, reports the rest. Trigger when the user explicitly invokes this skill or asks for a React code review (phrases like 'review my code', 'react review', 'check rerenders', or '/react-code-review'). Accepts an optional file path; falls back to changed files in the working tree."
---

# React Code Review

Two parts:

- **Part A — Structure (8 rules)**: project layout, imports, types, component/hook templates, section ordering, props.
- **Part B — Correctness (8 rules)**: Rules of React (CRITICAL) + common bug patterns (MEDIUM). Detailed examples in `rules/*.md`.

---

# 0. Setup (run before any rule check)

## 0.1 Determine which files to review

In priority order:

1. **Path arg given** (`/react-code-review src/foo.tsx` or similar): review only those file(s).
2. **No arg, files modified in this session**: use the agent's session memory of files it edited.
3. **No arg, no session edits**: run `git status --short` and review files marked `M`/`A`/`??` (modified, added, untracked).
4. **No arg, no session edits, clean working tree**: ask the user which file(s) to review. Do NOT scan the whole project.

## 0.2 Skip these files entirely

Match by pathname/extension; skip without comment:

- `**/*.test.{ts,tsx}`, `**/*.spec.{ts,tsx}`, `**/__tests__/**`, `**/__mocks__/**`
- `**/*.stories.{ts,tsx}`, `**/*.story.{ts,tsx}`
- `**/*.d.ts`
- `**/*.config.{ts,js,mjs}`, `**/*rc.{ts,js}` (.eslintrc, .prettierrc, etc.)
- `node_modules/**`, `dist/**`, `build/**`, `coverage/**`, `.next/**`, generated files
- Any file marked auto-generated in a header comment

## 0.3 Determine which rules apply per file

| File shape                                      | Rules that apply                |
| ----------------------------------------------- | ------------------------------- |
| `.tsx` (any)                                    | Part A 1–8, Part B all          |
| `.ts` with React imports (e.g., a custom hook)  | Part A 1–8, Part B all          |
| `.ts` pure utility / type-only / constants      | Part A 1–3 only (no body rules) |
| `.json`, `.css`, anything else                  | (skipped, see 0.2)              |

## 0.4 Fix vs. report decision

Auto-fix when ALL of:

- The fix is local to the file under review.
- The fix doesn't touch unrelated code (functions/lines outside the rule's target).
- Total auto-fix changes for the file are roughly < 50 lines.
- The user did not say "review only" / "don't change" / pass `--report` / similar.

Otherwise, **report** the violation (file:line + suggested fix) and ask the user before bulk-rewriting.

CRITICAL Part B violations are always called out (and fixed if user agrees, even if large).

## 0.5 Project-convention override

For Part A rules 1, 2, 3 (project structure, imports, types), if **3+ sibling files in the same directory follow a different convention** (e.g., all use path-mapped imports, all use `interface`, all live outside `src/app/`), treat that convention as authoritative for **existing files**. The skill rule still applies to **brand-new files** the user is creating in this session.

This prevents the skill from triggering mass rewrites in legacy projects while still steering new code toward the target conventions.

---

# Part A — Structure

## 1. Project Structure (new files only)

When the user creates a NEW file in this session, prefer these locations. **Never** use this rule to flag, move, or rewrite an existing file.

| New file is...                | Put it in                            |
| ----------------------------- | ------------------------------------ |
| Page component (route target) | `src/app/pages/`                     |
| Reusable component            | `src/app/components/`                |
| Auth-related component        | `src/app/components/auth/`           |
| Shared / generic component    | `src/app/components/common/`         |
| Chat-feature component        | `src/app/components/chat/`           |
| Projects-feature component    | `src/app/components/projects/`       |
| Utility / helper              | `src/app/utils/`                     |
| Validation schema             | `src/app/utils/validationSchemas.ts` |
| TypeScript type definition    | `src/app/types/`                     |
| Application constant          | `src/app/constants/`                 |
| Zustand store                 | `src/app/zustand/`                   |
| Custom React hook             | `src/app/hooks/`                     |
| Context provider              | `src/app/providers/`                 |
| Theme configuration           | `src/app/theme/`                     |

When two buckets fit (e.g., a hook used only by chat), prefer the **feature-specific** location over the generic one.

If the project clearly does not use a `src/app/` layout (per 0.5), follow the project's existing layout instead.

## 2. Import Organization

Order imports in three groups separated by a blank line, with a comment header above each group:

```tsx
// React imports
import { memo, useCallback, useEffect, useMemo, useRef, useState } from 'react';

// Third-party imports
import CodeRounded from '@mui/icons-material/CodeRounded';
import { Box, Fade, IconButton, Stack, Typography } from '@mui/material';
import { useSnackbar } from 'notistack';
import Markdown from 'react-markdown';
import remarkGfm from 'remark-gfm';

// Local imports
import { CHAT_ROLE } from '../../constants';
import { MessageBubbleType, MessageType } from '../../types';
import { useChatStore } from '../../zustand/chatStore';
import { TooltipWrapper } from '../common/TooltipWrapper';
import { MessageSkeleton } from './MessageSkeleton';
```

**Rules:**

- **Group order:** React → third-party → local. React always first.
- **Group comments are mandatory:** `// React imports`, `// Third-party imports`, `// Local imports`.
- **Within each group:** sort alphabetically by import path (case-insensitive).
- **Quotes:** single quotes only.
- **Local paths:** relative (`./`, `../`) only — no absolute or path-mapped local imports.
- **Named imports** preferred over default imports when both are available.
- **No unused imports.**

**Project-convention override:** if the project (per 0.5) already uses path-mapped imports across files (e.g., `'services/auth'`), do NOT auto-rewrite existing files. Apply the rule only to new files and to import lines the user is already adding/touching.

## 3. Types

- Use `type` over `interface` unless `interface` is required for a syntax edge case (declaration merging, extending a class instance type).
- Component props type is exported and named `<ComponentName>Props`.
- Hook return types are required for non-trivial returns (a hook returning `null | string` doesn't need one).

## 4. Component Template

Canonical body ordering:

```tsx
export const MyComponent: React.FC<MyComponentProps> = (props) => {
  const { someProp } = props;

  //* State
  const { t } = useTranslation();
  const queryResult = useSomeQuery();
  const [someState, setSomeState] = useState();

  //* Refs
  const someRef = useRef();

  //* Variables
  const isSomething = someProp != null;
  const memoizedValue = useMemo(() => compute(someProp), [someProp]);

  //* Handlers
  const doSomething = () => {};
  const memoizedHandler = useCallback(() => {}, []);

  //* Effects
  useSomeCustomEffect();
  useEffect(() => {}, []);

  if (someProp == null) {
    return null;
  }

  return <div>...</div>;
};
```

## 5. Hook Template

```tsx
export function useSomething(input: string): UseSomethingResult {
  //* State
  const [value, setValue] = useState(input);

  //* Refs
  const prevRef = useRef(input);

  //* Variables
  const isChanged = value !== prevRef.current;

  //* Handlers
  const update = useCallback((v: string) => setValue(v), []);

  //* Effects
  useEffect(() => {
    prevRef.current = input;
  }, [input]);

  return { value, update };
}
```

## 6. Section Header Rules

Headers use the `//*` comment style:

```
//* State
//* Refs
//* Variables
//* Handlers
//* Effects
```

- Order is fixed: State → Refs → Variables → Handlers → Effects.
- If a section would be empty, **omit the header entirely**.
- Early-return guard clauses go AFTER Effects, BEFORE the main `return`. No header for them.

## 7. Section Assignment

| What                                       | Section   |
| ------------------------------------------ | --------- |
| `useTranslation()`, `useContext()`         | State     |
| `useState()`                               | State     |
| react-query / data-fetching hooks          | State     |
| router hooks (`useNavigate`, `useRouter`, `useParams`, `useSearchParams`, `useLocation`) | State |
| form hooks (`useForm`, `useFormContext`)   | State     |
| `useRef()`                                 | Refs      |
| Derived/computed values                    | Variables |
| `useMemo()`                                | Variables |
| Custom hooks returning non-stateful values | Variables |
| Event handlers, callbacks                  | Handlers  |
| `useCallback()`                            | Handlers  |
| mutation hooks (`useMutation`)             | Handlers  |
| `useEffect()`, `useLayoutEffect()`         | Effects   |
| Custom effect hooks                        | Effects   |

**Fallback for hooks not listed**: classify by return shape — state-like value that changes → State; stable function/object → Variables (or Handlers if it's a callback creator); side-effect / cleanup → Effects.

Within State, order from most external (data fetching, context, routing) to most internal (local UI state).

## 8. Props Destructuring

If the component takes props, destructure them on the first line of the body:

```tsx
export const MyComponent: React.FC<MyComponentProps> = (props) => {
  const { someProp, otherProp } = props;
  // ...
};
```

If the component takes no props, omit this line.

---

# Part B — Correctness

Read the linked rule files for examples; the one-line summaries below are not the full rule.

## CRITICAL — Rules of React (always fix)

- [`rules/react-rules-purity.md`](rules/react-rules-purity.md) — Components and hooks must be pure; no side effects during render.
- [`rules/react-rules-hooks.md`](rules/react-rules-hooks.md) — Only call hooks at the top level and from React functions.
- [`rules/react-rules-calling.md`](rules/react-rules-calling.md) — Never call components as functions or pass hooks as values.

## MEDIUM — Common bug patterns

- [`rules/rerender-no-inline-components.md`](rules/rerender-no-inline-components.md) — Never define components inside other components.
- [`rules/rerender-derived-state-no-effect.md`](rules/rerender-derived-state-no-effect.md) — Derive state during render, not in effects.
- [`rules/rerender-dependencies.md`](rules/rerender-dependencies.md) — Use primitive values in effect dependencies.
- [`rules/rerender-functional-setstate.md`](rules/rerender-functional-setstate.md) — Use functional setState for stable callbacks.
- [`rules/rendering-conditional-render.md`](rules/rendering-conditional-render.md) — Use ternary instead of `&&` when the left operand can be falsy non-boolean (`0`, `""`).

---

# Process

1. **Setup** (section 0): determine file set, apply skip filter, decide fix-vs-report mode, sample neighbor files for project-convention override.
2. For each file:
   - Run **Part B CRITICAL** rules. Always fix or block.
   - Run **Part B MEDIUM** rules. Fix if 0.4 allows; otherwise report.
   - Run **Part A** rules in order (1 → 8). Fix if 0.4 allows AND project-convention override (0.5) doesn't veto; otherwise report.
3. **Re-check** the modified file once. A fix can regress another rule (e.g., section reorder may leave an empty `//*` header per rule 6, or shift a hook into the wrong section per rule 7). **Cap at 2 passes total**; if violations remain after pass 2, report them and stop.
4. **Summarize** at the end:
   - Files reviewed (and skipped, if any, with reason).
   - Changes grouped by rule, with `file:line` references.
   - Anything reported-but-not-fixed, with the reason (large diff / project convention / user opt-out).

# Discipline

- **CRITICAL violations are not negotiable.** Don't rationalize them away ("it's idempotent", "it works in practice", "I'll add a comment"). The fix is to remove the violation.
- **Don't expand scope.** If the user asked you to fix a 5-line bug, don't take the opportunity to reorganize 200 lines of imports and section headers across the file. Surface the broader cleanup as a report and let the user decide.
- **When ambiguity is real, ask.** It's better to ask one question than to silently pick wrong and rewrite the file twice.

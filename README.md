---
name: react
description: Build, fix and review React components and apps (React 19, TypeScript, Vite, hooks, state, forms, data fetching, testing). Use whenever the user asks for a React component, page, hook, or app, or mentions React / JSX / TSX / Next.js / Vite — including Arabic requests such as "مكون React" or "تطبيق رياكت". Supports RTL (Arabic) layouts.
---

# React skill

## When starting
1. Detect the setup: read `package.json` (React version, TypeScript, Vite/Next.js, styling lib, test runner). Follow what the project already uses; do not add new libraries without a clear need.
2. If there is no project and the user wants an app, scaffold with Vite + TypeScript:
   `npm create vite@latest <name> -- --template react-ts && cd <name> && npm install`

## Writing components
- Function components + hooks only. One component per file, `PascalCase.tsx`.
- Type props with a `type Props = {...}`; avoid `any`.
- Keep state minimal: derive values during render instead of syncing them with `useEffect`.
- `useEffect` is only for syncing with external systems (subscriptions, timers, DOM APIs). Always return a cleanup when needed.
- Lists need stable `key`s (ids, never array index when items can reorder).
- Lift state up only as far as needed; use context for truly global values (theme, auth, locale).
- Use `useMemo` / `useCallback` / `memo` only for measured performance problems.
- Data fetching: use the project's library (TanStack Query, SWR, Next.js server components). Otherwise handle loading, error and abort (`AbortController`) explicitly.
- Forms: controlled inputs for small forms; `react-hook-form` if the project already has it. Label every input.

## Accessibility & RTL
- Semantic HTML first (`button`, `nav`, `main`, `label`), keyboard reachable, visible focus.
- For Arabic UIs set `dir="rtl"` and `lang="ar"` on the root, and use logical CSS properties (`margin-inline-start`, `padding-inline`, `inset-inline-end`) instead of left/right.

## Styling
Follow the existing approach (CSS modules, Tailwind, styled-components). Default for new projects: CSS modules.

## Verify before finishing
- `npx tsc --noEmit` (if TypeScript), the project's lint script, and tests (`npm test` / `npx vitest run`).
- For UI changes, run the dev server and check the page in a browser (Playwright screenshot) — check console errors.
- Test components with React Testing Library: query by role/label, test behavior not implementation.

## Common bugs to check
- Stale closures in effects/handlers (missing dependencies).
- Mutating state directly instead of creating new objects/arrays.
- Infinite render loops from setting state in render or effects without guards.
- Missing cleanup for listeners, intervals and fetches.

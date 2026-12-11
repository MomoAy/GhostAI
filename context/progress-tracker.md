# Progress Tracker

Update this file whenever the current phase, active feature, or implementation state changes.

## Current Phase

- Phase 1: Foundation (design system and UI primitives)

## Current Goal

- Implement `context/feature-specs/01-design-system.md`: shadcn/ui setup, UI primitives, `cn()` helper, dark theme.

## Completed

- Cleaned the Next.js boilerplate (minimal `page.tsx`, `globals.css` reduced to the Tailwind import, public SVGs removed).
- 01 Design system: shadcn/ui (style `base-nova`, Base UI primitives) initialized; Button, Card, Dialog, Input, Tabs, Textarea, ScrollArea added to `components/ui/`; `lucide-react` installed; `lib/utils.ts` exports `cn()`; dark theme from `context/ui-context.md` mapped in `globals.css`. Verified: type-check passes with all components imported, `cn()` merges conflicting classes, `next build` passes, no light values in compiled CSS.

## In Progress

- None.

## Next Up

- Next feature spec (to be defined).

## Open Questions

- None yet.

## Architecture Decisions

- shadcn/ui on Tailwind v4 (CSS-first config, no `tailwind.config.js`). Components live in `components/ui/` and are not edited after generation; theming is done only through CSS variables in `app/globals.css`.
- Dark only: shadcn's semantic variables (`--background`, `--primary`, ...) are pointed at the GhostAI palette from `context/ui-context.md`. `<html>` carries the `dark` class so shadcn's `dark:` variants always apply.
- `cn()` comes from shadcn's `cn` package (drop-in replacement for clsx + tailwind-merge), re-exported from `lib/utils.ts`.
- `bg-base` is defined as `--background-color-base` (not `--color-base`) to avoid clashing with the `text-base` font-size utility.

## Session Notes

- Project tokens: `bg-base`, `bg-surface`, `bg-elevated`, `bg-subtle`, `border-surface-border`, `border-surface-border-subtle`, `text-copy-{primary,secondary,muted,faint}`, `text-brand`, `bg-accent-dim`, `bg-ai`, `text-ai-text`, `text-{error,success,warning}`.

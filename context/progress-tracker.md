# Progress Tracker

Update this file whenever the current phase, active feature, or implementation state changes.

## Current Phase

- Phase 1: Foundation (design system and UI primitives)

## Current Goal

- Editor chrome (`context/feature-specs/02-editor-chrome.md`) done; waiting for the next feature spec.

## Completed

- Cleaned the Next.js boilerplate (minimal `page.tsx`, `globals.css` reduced to the Tailwind import, public SVGs removed).
- 01 Design system: shadcn/ui (style `base-nova`, Base UI primitives) initialized; Button, Card, Dialog, Input, Tabs, Textarea, ScrollArea added to `components/ui/`; `lucide-react` installed; `lib/utils.ts` exports `cn()`; dark theme from `context/ui-context.md` mapped in `globals.css`. Verified: type-check passes with all components imported, `cn()` merges conflicting classes, `next build` passes, no light values in compiled CSS.

- 02 Editor chrome: `components/editor/editor-navbar.tsx` (fixed `h-12` top bar, left/center/right sections, `PanelLeftOpen`/`PanelLeftClose` toggle, right section empty), `components/editor/project-sidebar.tsx` (floating overlay that slides in from the left, `isOpen`/`onClose` props, `Projects` header + close button, `My Projects`/`Shared` tabs with empty states, full-width `New Project` button), `components/editor/editor-dialog.tsx` (dialog shell: title, optional description, body, footer actions; not used by any dialog yet). Verified: `tsc` and ESLint pass, `next build` passes, and a temporary preview route rendering all three prerendered correctly (removed afterwards). Not mounted on a route yet.

## In Progress

- None.

## Next Up

- Next feature spec (to be defined). The `New Project` button has no handler yet; wire it up when project creation is specified.

## Open Questions

- None yet.

## Architecture Decisions

- shadcn/ui on Tailwind v4 (CSS-first config, no `tailwind.config.js`). Components live in `components/ui/` and are not edited after generation; theming is done only through CSS variables in `app/globals.css`.
- Dark only: shadcn's semantic variables (`--background`, `--primary`, ...) are pointed at the GhostAI palette from `context/ui-context.md`. `<html>` carries the `dark` class so shadcn's `dark:` variants always apply.
- `cn()` comes from shadcn's `cn` package (drop-in replacement for clsx + tailwind-merge), re-exported from `lib/utils.ts`.
- `bg-base` is defined as `--background-color-base` (not `--color-base`) to avoid clashing with the `text-base` font-size utility.
- Editor chrome components are stateless: the parent (a future client editor shell) owns sidebar/dialog state and passes it as props. They carry no `"use client"` directive and must be rendered from a client component because they take callback props.
- `ProjectSidebar` is `absolute` (parent must be `relative`), so opening it overlays the canvas without moving the layout. When closed it is translated off-screen and marked `inert` + `aria-hidden`. Its id is exported as `PROJECT_SIDEBAR_ID` for the navbar toggle's `aria-controls`.
- Dialogs go through `EditorDialog`, which styles shadcn's `Dialog` via className only (`rounded-3xl`, `bg-elevated`, `bg-surface` footer). `components/ui/dialog.tsx` stays unmodified.

## Session Notes

- Project tokens: `bg-base`, `bg-surface`, `bg-elevated`, `bg-subtle`, `border-surface-border`, `border-surface-border-subtle`, `text-copy-{primary,secondary,muted,faint}`, `text-brand`, `bg-accent-dim`, `bg-ai`, `text-ai-text`, `text-{error,success,warning}`.

---
name: mantine-skill
description: Reference for Mantine UI components, hooks, datatable, and Vite integration. Use when implementing React UI with Mantine components, forms, hooks, charts, styling, or Mantine DataTable. Covers component API, project-specific patterns, and documentation links for the FWCv3 React/Mantine/Vite stack.
---

# Mantine UI Skill

## Project Context

This project uses Mantine UI with React, integrated via django-vite. Key project conventions:

- Use `@mantine/form` (`useForm`) for all non-trivial forms
- Use `showNotification` hook from `@fwc/shared/frontend/src/hooks/showNotification` — do not create local toast hooks
- Use `useDebouncedSuggestions` from `@fwc/shared/frontend/src/hooks/useDebouncedSuggestions` for autocomplete/search fields
- Use `mantine-datatable` (`DataTable`) for all list views — see references/datatable.md
- All async inputs must show `<Loader size="xs" />` in `rightSection` while fetching
- Always provide `nothingFoundMessage` on searchable dropdowns

## References

- **Component API docs**: See [references/components.md](references/components.md) — full index of all Mantine core, hooks, dates, charts, guides, theming, styles, and extensions components with documentation links
- **Mantine DataTable**: See [references/datatable.md](references/datatable.md) — DataTable usage, pagination, async loading, and context menu examples
- **Vite integration**: See [references/vite.md](references/vite.md) — Vite feature guides, config options, and plugin API docs

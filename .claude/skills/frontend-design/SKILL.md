---
name: frontend-design
description: Translate Figma designs into production-ready frontend code. Use when the user provides a Figma URL or asks to implement, generate, or sync a UI design, screen, component, or mockup.
---

# Frontend Design Skill

Translate Figma designs into clean, production-ready frontend code that matches the design system and project conventions.

## Workflow

Work through these steps as a checklist, adapting as needed.

### 1. Identify the target

- If the user provided a Figma URL, extract `fileKey` and `nodeId`:
  - `figma.com/design/:fileKey/:fileName?node-id=1-2` → `nodeId = "1:2"`, `fileKey = ":fileKey"`
  - If no `node-id` in the URL, ask the user for a node-specific URL.
- If no URL is given but a description is provided, note what to build and skip to step 3.

### 2. Fetch design context from Figma

Use the Figma MCP tool `get_design_context` with the extracted `fileKey` and `nodeId`.

- Set `clientFrameworks` to the detected framework (e.g. `react`, `vue`, `unknown`).
- Set `clientLanguages` to the detected language (e.g. `typescript,css`, `unknown`).
- Read the returned reference code, screenshot, and metadata carefully before writing any code.
- If the design references design-system assets, use `search_design_system` to resolve tokens.

### 3. Analyze the project

Before writing code, understand the project:

- Check `package.json` for the framework (React, Vue, Svelte, etc.) and styling library (Tailwind, CSS Modules, styled-components, etc.).
- Check for an existing component library or design system (e.g. `src/components/`, `src/ui/`).
- Identify the file naming convention (PascalCase, kebab-case) and folder structure.
- Check for TypeScript (`tsconfig.json`).

### 4. Implement the component

Write code that:

- Matches the design pixel-accurately using the values from `get_design_context` (colors, spacing, typography, radius, shadows).
- Follows the project's existing patterns — don't introduce a new styling approach if one already exists.
- Uses semantic HTML elements (`<button>`, `<nav>`, `<header>`, etc.).
- Is accessible: include `aria-*` attributes, keyboard interaction, and focus styles where relevant.
- Is self-contained: export a single component as the default export.
- Has no hard-coded magic numbers — use design tokens or CSS variables when available.

**Framework-specific guidance:**

- **React/TSX**: functional component, typed props interface, no class components.
- **Vue**: `<script setup>` with `defineProps`, scoped styles if using `<style>`.
- **Tailwind**: utility classes only, no inline `style` unless strictly necessary.
- **CSS Modules / styled-components**: co-locate styles with the component file.

### 5. Handle assets

If the design context includes asset download URLs:

- Download images/SVGs into the appropriate assets folder (`public/`, `src/assets/`, etc.).
- Reference them with relative paths in the component.

### 6. Wire up interactivity

Identify interactive elements from the design (hover states, click handlers, form inputs) and add sensible no-op or prop-based handlers so the component is ready for integration without breaking.

### 7. Validate

Run the project's type-checker and linter:

```bash
# TypeScript
npx tsc --noEmit

# ESLint
npx eslint src/path/to/NewComponent.tsx
```

Fix any reported issues before proceeding.

### 8. Commit and push

Stage only the new/modified component files and any downloaded assets:

```bash
git add src/components/NewComponent.tsx
git commit -m "feat: implement <ComponentName> from Figma design"
git push -u origin <current-branch>
```

## Output format

After completing the implementation, summarize:

- **Component created**: file path and component name.
- **Design source**: Figma node ID / file key (or description if no Figma URL).
- **Styling approach**: which library/method was used.
- **Validation**: ✅/‼️ type-check, ✅/‼️ lint.
- **Next steps**: any props the caller needs to wire up, missing design tokens, or follow-on components.

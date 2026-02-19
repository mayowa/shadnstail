# shadnstail

A **Tailwind CSS v4 compatible, CSS-only alternative to shadcn/ui** for projects that need reusable component styling across standard HTML, TemplUI output, and non-Shadow DOM web components.

## What this provides

- A single stylesheet: `shadntail.css`.
- Namespaced design tokens (`--st-*`) to avoid collisions with Tailwind defaults.
- Light/dark themes using CSS variables (`:root`, `.dark`, `[data-theme="dark"]`).
- Component primitives with semantic-state support (`disabled`, `readonly`, `aria-disabled`, `aria-readonly`, `data-state`).
- Compatible selectors for both class-based and attribute-based patterns (e.g. `.st-button` and `[data-ui="button"]`).

## Usage

Import it after Tailwind base/components/utilities (or into your main CSS entry):

```css
@import "tailwindcss";
@import "./shadntail.css";
```

Then use either class selectors:

```html
<button class="st-button" data-variant="secondary">Secondary</button>
<input class="st-input" placeholder="Name" />
```

or attribute selectors for web component render output:

```html
<button data-ui="button" data-variant="outline">Outline</button>
<input data-ui="input" readonly value="Read only" />
<div data-ui="card">
  <div data-ui="card-header">Header</div>
  <div data-ui="card-content">Content</div>
</div>
```

## Supported primitives

- Button (+ variants/sizes)
- Input / Textarea / Select
- Label
- Checkbox / Radio / Switch
- Card
- Badge
- Alert
- Tabs
- Dialog / Popover surface
- Table
- Progress
- Skeleton
- Token/utility helpers

## Theming

Light theme is defined on `:root`. Enable dark theme with either:

- `.dark` on an ancestor, or
- `[data-theme="dark"]` on an ancestor.

All component colors, radii, shadows, and behavioral values come from `--st-*` variables so you can map these to your brand system without overriding Tailwind’s own color/font tokens.

# AGENTS.md

This is a personal portfolio and blog site built with Next.js 16 (App Router), React 19, and TypeScript. It uses a cool, near-monochrome gallery palette: Newsreader for display, Geist for body, ink on white in light mode and charcoal in dark.

## Tech Stack

- **Framework:** Next.js 16 (App Router) with React 19 and React Compiler
- **Language:** TypeScript (strict mode, strictNullChecks)
- **Styling:** Tailwind CSS v4 (configured via CSS, no tailwind.config file)
- **Content:** Content Collections with MDX, validated by Zod v4
- **Linting/Formatting:** Biome (no ESLint or Prettier)
- **Icons:** Lucide React
- **UI:** @base-ui/react (headless components for tooltips)
- **Runtime:** Bun (for dev/build/start)
- **Package Manager:** bun
- **Deployment:** Vercel

## Build / Lint / Test Commands

```bash
bun dev              # Start dev server (uses Bun runtime)
bun build            # Production build
bun start            # Start production server

bun lint             # Run Biome linter
bun format           # Format all files with Biome
bun check            # Run all Biome checks (lint + format + organize imports)
bun check:fix        # Auto-fix all Biome issues (safe fixes)
bun check:fix:unsafe # Auto-fix including unsafe fixes
```

There is no test framework configured. No unit tests, integration tests, or e2e tests exist.

## Project Structure

```
app/                        # Next.js App Router
  blog/
    [slug]/page.tsx         # Dynamic blog post page
    posts/*.mdx             # MDX blog posts (filename is the URL slug)
    demos/*.tsx             # Interactive blog demos (client components)
  components/
    ui/                     # Design system primitives (Window, Dock, MenuBar, etc.)
      index.ts              # Barrel export for UI components
    mdx.tsx                 # MDX rendering components
    theme-provider.tsx      # Theme context provider
  utils/
    cx.ts                   # classname merge utility (simple filter+join)
    mdx.ts                  # Date formatting helpers
  global.css                # Tailwind imports + design tokens + theme variables
  layout.tsx                # Root layout
  page.tsx                  # Home page
content-collections.ts      # Content Collections config (Zod schema + MDX transform)
biome.json                  # Biome linter/formatter config
```

## Code Style

### Formatting (enforced by Biome)

Always run `bun check:fix` before committing to ensure formatting compliance.

### Imports

```ts
// Correct import style
import { Window } from 'app/components/ui/window'
import { cx } from 'app/utils/cx'
import { allPosts } from 'content-collections'
import type { Metadata } from 'next'
import { Comments } from './comments'
```

### React Components

- **Server Components by default.** Only add `'use client'` when the component needs interactivity (event handlers, hooks, browser APIs)
- Use `function` declarations for React components (not arrow functions)

### Naming Conventions

- **Files:** kebab-case (`theme-provider.tsx`, `skip-link.tsx`)
- **Components:** PascalCase (`Window`, `ThemeToggle`, `MenuBar`)
- **Functions/variables:** camelCase (`formatDate`, `baseUrl`)
- **Types/interfaces:** PascalCase (`WindowProps`, `WindowVariant`)
- **CSS custom properties:** kebab-case with semantic names (`--color-text-primary`, `--color-bg-secondary`)
- **Blog post files:** kebab-case MDX named after the URL slug (`responsive-variants.mdx`), with no date prefix. The publish date lives in `publishedAt`; `updatedAt` is optional and only set when the article body actually changed. Renaming a post file changes its URL, so add a 301 to `datedPostUrls`-style redirects in `next.config.ts`.

### Styling

- Use the custom `cx()` utility from `app/utils/cx` for conditional classnames (not clsx or classnames)
- Use semantic CSS custom properties for colors (defined in `global.css`), not raw Tailwind color values
- Dark mode: class-based strategy (`.dark` / `.light` classes on `<html>`)
- Support `prefers-reduced-motion` for animations
- Support `pointer-coarse` / `pointer-fine` for touch vs mouse interactions

### Accessibility

- Use semantic HTML elements (`<main>`, `<nav>`, `<article>`, `<section>`, `<footer>`, `<header>`)
- Add `aria-label` to interactive elements without visible text labels
- Add `aria-hidden="true"` to decorative elements (icons, window controls)
- Include skip links for keyboard navigation
- Use `focus-visible` styles (not `focus`) for keyboard-only focus indicators
- Respect `prefers-reduced-motion` for all animations

### MDX Blog Posts

Blog posts live in `app/blog/posts/` as `.mdx` files with this frontmatter schema:

```yaml
---
title: "Post Title"
publishedAt: "YYYY-MM-DD"
updatedAt: "YYYY-MM-DD" # optional; only when the article body actually changed
summary: "A brief description of the post."
image: "/optional/og-image.png" # optional, falls back to auto-generated OG
---
```

The schema is validated by Zod in `content-collections.ts`. The `content` field is auto-populated.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->

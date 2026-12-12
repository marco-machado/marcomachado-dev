# marcomachado.dev

Personal blog and portfolio built with Next.js (App Router, static export), React, and Tailwind CSS v4. English only.

## Commands

Run `npm run lint && npm run typecheck && npm run build` before finishing code changes.

- `npm run dev` — Start dev server
- `npm run build` — Build static site to `./out` (validates article frontmatter)
- `npm run lint` — Run ESLint
- `npm run typecheck` — Run TypeScript checks
- `npm run lighthouse` — Lighthouse across pages against a running server (`LH_BASE_URL`, default `http://localhost:3000`; `CHROME_PATH` picks the browser; fails below 95)
- `node scripts/screenshots.mjs <outDir> [paths] [widths]` — Full-page screenshots against a running server (`SHOT_BASE_URL`, default `http://localhost:3000`)
- `node scripts/brand-assets.mjs` — Render `public/favicon.ico` and `public/images/og-default.png` from `public/favicon.svg`
- `npm run design-system` — Build design system artifacts to `design-system/dist/project` (see `design-system/README.md`)

## Hosting / Deployment

- Cloudflare Workers static assets serving `./out` (`wrangler.toml`) at `https://marcomachado.dev`; pushing to `main` auto-deploys
- Manual deploy: `npm run build && npx wrangler deploy`
- **Umami analytics** — Loaded by `src/components/umami-analytics.tsx` only when `NODE_ENV=production` and both `NEXT_PUBLIC_UMAMI_URL` (no trailing slash) and `NEXT_PUBLIC_UMAMI_WEBSITE_ID` are set (see `.env.example`)

## Architecture

- **Static export** — `next.config.ts` sets `output: "export"`, `trailingSlash: true`, `images.unoptimized: true`, and `experimental: { viewTransition: true }`. No runtime server, server actions, or request-time rendering
- **Routes** — `/`, `/about`, `/uses`, `/ai-tools`, `/blog`, `/blog/[slug]`, plus generated `/rss.xml`, `/sitemap.xml`, `/robots.txt` in `src/app/`
- **Site data** — `src/lib/site.ts` (metadata, nav, contact links), `src/lib/data.ts` (Uses and AI Tools entries), `src/lib/showcase.ts` (home hero, tool picks, projects)
- **Articles** — Markdown in `content/blog/`, validated at build time by `src/lib/posts.ts` (strict Zod schema). Slug = filename minus `.md`. Drafts are excluded from pages, lists, RSS, and sitemap
- **Markdown** — Rendered at build time by `src/lib/markdown.ts` (unified + remark-gfm + Shiki, `github-dark`). No client-side highlighting runtime
- **Components** — Server Components by default; the only Client Component is `src/components/main-nav.tsx`. shadcn/ui primitives go in `src/components/ui/` if needed (`npx shadcn add <name>`); none are in use
- **Design & styling** — One dark design, Terminal (no theme switcher). Tokens live on `:root` in `src/app/globals.css` (oklch, green accent, WCAG 4.5:1 contrast) and map to Tailwind via `@theme inline`. Semantic component styles live in `src/styles/site.css` (in the `site` layer, above Tailwind utilities) and motion in `src/styles/motion.css`; use Tailwind utilities for layout glue only (no CSS modules). `docs/design.md` and `src/styles/site.css` are the source of truth (`design-system/` may lag behind)
- **Fonts** — Self-hosted in `src/fonts/` (SIL OFL) via `next/font/local`: IBM Plex Mono for all text

## Conventions

- **Imports** — Use `@/*` path alias (maps to `src/*`)
- **Props** — TypeScript interfaces or inline types for component props
- **External links** — Always use `<ExternalLink>` (`src/components/external-link.tsx`) for outbound links (handles new tab, `↗` marker, and screen-reader text)
- **Page metadata** — Use `pageAlternates(canonical)` from `@/lib/site` whenever setting `metadata.alternates` so Next.js's shallow merge does not drop the layout's RSS autodiscovery link
- **Article fetching** — `getPublishedArticles()` from `@/lib/posts` (draft-filtered, sorted by `pubDate` desc)
- **Date formatting** — `formatDate()` from `@/lib/site` (uses `timeZone: "UTC"` to avoid off-by-one from UTC midnight coercion)
- **List ordering** — Sort items by relevance/importance, not alphabetically
- **Domain terms** — Article, Cover Image, Social Image, Uses, AI Tools

## Content Schema

Article frontmatter (strict — extra fields fail the build): `title`, `description`, `pubDate`, `updatedDate?`, `tags[]` (default `[]`; kebab-case slugs formatted via `formatTag()`), `draft` (default `false`), `coverImage?`, `coverImageAlt?` (required when `coverImage` is set), `ogImage?`

## Commit Strategy

- Use small, atomic commits grouped into logical blocks; avoid bundling unrelated changes
- Write imperative, human-readable commit messages (`Add ...`, `Fix ...`, `Remove ...`, `Update ...`, `Refine ...`); do not use Conventional Commits prefixes (`feat:`, `fix:`, etc.)
- Commit planning/design docs before implementation for larger work

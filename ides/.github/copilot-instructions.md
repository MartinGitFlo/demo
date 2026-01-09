# Repo assistant guide — ides

Purpose: Help AI coding agents become productive quickly in this Next.js + Tailwind project.

- **Big picture**: This is a Next.js app (App Router) located under `src/app`. It uses the App Router conventions (server components by default), Google fonts via `next/font/google`, and Tailwind for styling. Deploys to Vercel easily; `next.config.mjs` is intentionally minimal.

- **Key files**:
  - [ides/README.md](ides/README.md) — repository README and dev entry instructions.
  - [package.json](package.json) — scripts: `dev`, `build`, `start`, `lint`.
  - [src/app/page.js](src/app/page.js) — main route example and UI patterns.
  - [src/app/layout.js](src/app/layout.js) — global layout, font setup and `metadata`.
  - [src/app/globals.css](src/app/globals.css) — Tailwind import, CSS variables, dark-mode via `prefers-color-scheme`.
  - [jsconfig.json](jsconfig.json) — path alias `@/*` → `src/*`.

- **Developer workflows (explicit commands)**:
  - Start dev server: `npm run dev` → open `http://localhost:3000`.
  - Build for production: `npm run build` then `npm start`.
  - Run linter: `npm run lint` (uses `eslint`).

- **Project-specific conventions**:
  - Location: All application routes and UI live under `src/app`. To add a route create `src/app/<name>/page.js` (server component by default).
  - Fonts: `layout.js` creates CSS variables (`--font-geist-sans`, `--font-geist-mono`) which `globals.css` consumes.
  - Styling: Tailwind utility classes are used inline in React components (see `page.js`). `globals.css` also defines site CSS variables and respects `prefers-color-scheme` for dark mode.
  - Assets: Static images live in `public/` and are referenced by absolute paths (e.g. `/next.svg`, `/vercel.svg`).
  - Path aliasing: Use `@/...` to import files from `src/` (configured in `jsconfig.json`).

- **Patterns and examples**:
  - Example route component: `src/app/page.js` — minimal, uses `Image` from `next/image`, Tailwind classes, and external links.
  - Layout example: `src/app/layout.js` — sets `metadata` and wraps children with fonts applied via CSS variables.

- **Integration points & external deps**:
  - Next.js (`next` v16), React (`react` v19). Tailwind (`tailwindcss`) and PostCSS plugin present.
  - Vercel is the expected deployment platform; `next.config.mjs` can be modified for platform-specific features.

- **What I can do automatically**:
  - Add new routes under `src/app` following the existing `page.js` pattern.
  - Update `layout.js` and `globals.css` consistently when changing fonts or global variables.
  - Wire new components using `@/` imports and update `jsconfig.json` only if new aliases are needed.

- **What I won't assume**:
  - There are no test files or CI configs to modify — don't add test infra without explicit instruction.
  - `next.config.mjs` is empty on purpose; propose changes before editing for build tweaks.

If anything here is unclear or you'd like me to expand any section (examples, common PR edits, or CI notes), tell me which area to update.

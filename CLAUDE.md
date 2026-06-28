# CLAUDE.md

This file gives AI assistants (Claude Code and similar tools) the context needed to work in this repository.

## Project overview

This is the **Astro Supabase Starter** — a Netlify template demonstrating how to integrate Supabase into an Astro project deployed on Netlify. The app is a single demo feature: a list of web frameworks that visitors can vote ("like") on, backed by a Supabase Postgres table.

- **Framework:** Astro 5 (SSR/server-rendered pages, no client-side JS framework)
- **Styling:** Tailwind CSS v4 (via `@tailwindcss/vite`), plus `@tailwindcss/typography` for the `prose` classes used in guide content
- **Backend:** Supabase (Postgres + JS client `@supabase/supabase-js`)
- **Deployment:** Netlify, via `@astrojs/netlify` adapter
- **Language:** TypeScript (`astro/tsconfigs/strict`)

## Repository structure

```
src/
  components/        Astro components (Layout, Header, Footer, Alert, Guide, TableRow)
  content/guides/     Markdown content collection — onboarding guides shown when Supabase isn't configured
  content.config.ts   Astro content collection schema (defines the "guides" collection)
  pages/
    index.astro                       Home page — lists frameworks and lets users vote
    frameworks/[id].astro             Framework detail page
    api/frameworks/[id]/like.ts       POST endpoint that increments a framework's like count
  styles/globals.css  Tailwind entry point
  utils/database.ts   Creates the Supabase client from env vars
supabase/
  migrations/          SQL migrations (run manually via the Supabase SQL editor)
  seed.csv             Sample data for the `frameworks` table
  types.ts             Generated Supabase TypeScript types (Database, Tables<>, etc.)
public/                Static assets (framework logos, guide screenshots)
```

## Key conventions

- **`supabase` client can be `null`.** `src/utils/database.ts` only creates the client if `SUPABASE_DATABASE_URL` and `SUPABASE_ANON_KEY` are both set; otherwise it exports `null`. Every page/API route that uses `supabase` must guard against this (see `index.astro`, `[id].astro`) so the site degrades gracefully to the setup guides when Supabase isn't configured yet. Always preserve this pattern when touching data-fetching code.
- **`export const prerender = false`** is set on every page/route that talks to Supabase, since data is fetched per-request (SSR), not at build time.
- **Database types** live in `supabase/types.ts` and are imported via the `Tables<"frameworks">` helper (see `TableRow.astro`) rather than hand-written interfaces. If the schema changes, regenerate this file via the Supabase CLI (`supabase gen types typescript`) rather than editing it by hand.
- **Migrations** in `supabase/migrations/` are applied manually through the Supabase SQL editor (per `README.md`) — there's no automated migration runner wired into this project. Name new migration files with the `<timestamp>_<description>.sql` pattern already used (e.g. `20240928104250_init-pets.sql`).
- **Content collections**: onboarding guides are Markdown files in `src/content/guides/`, validated by the schema in `src/content.config.ts` (currently just `title: z.string()`). Rendered via the `<Guide>` component using `astro:content`'s `render()`.
- **Styling**: utility classes only (Tailwind), dark theme (`bg-neutral-800`, white text, green accent `green-500`). No CSS modules or scoped `<style>` blocks are used in existing components — follow the same utility-class approach.
- **Images**: framework logos are served through Netlify's image CDN endpoint (`/.netlify/images?url=/images/<logo>`), not directly from `/public`.

## Environment variables

Defined in `.env-example`:

```
SUPABASE_DATABASE_URL=
SUPABASE_ANON_KEY=
```

These are normally injected automatically by the **Supabase extension for Netlify** (see `netlify.toml`'s `required-extensions = ["supabase"]`). For local development without the extension, set them manually in `.env`.

## Development workflow

```bash
npm install              # install dependencies
npm run dev               # astro dev — local dev server at localhost:4321
npm run build             # astro check && astro build — type-checks then builds to ./dist
npm run preview            # preview the production build locally
npm run astro -- <args>   # run any Astro CLI command (e.g. astro check, astro add)
```

For full local parity with the deployed site (so the Supabase extension's env vars are available), the project is normally run through the Netlify CLI instead:

```bash
netlify link                       # link to the deployed Netlify site
netlify dev --target-port 4321     # runs the Astro dev server with Netlify env vars injected
```

There is no test suite or linter configured in this repo. `npm run build` (which runs `astro check`) is the main correctness gate — run it after making changes to verify type correctness.

### Setting up the database (for full functionality)

1. Create a Supabase project.
2. Run the SQL in `supabase/migrations/` via the Supabase SQL editor to create the `frameworks` table.
3. Import `supabase/seed.csv` via the Supabase Table Editor to seed sample data.
4. Either install the Supabase Netlify extension (auto-injects env vars) or set `SUPABASE_DATABASE_URL`/`SUPABASE_ANON_KEY` manually in `.env`.

See `USAGE.md` for the full step-by-step guide with screenshots.

## Notes for AI assistants

- The `frameworks` table/migration is named `init-pets.sql` for historical reasons — it actually defines the `frameworks` table, not a pets table. Don't be confused by the filename; the schema is the source of truth.
- This is a template/starter repo intended to be forked and customized, so favor minimal, focused changes over large refactors unless asked.
- When adding new pages or API routes that read/write Supabase data, follow the existing null-check + `prerender = false` pattern rather than introducing new data-fetching abstractions.

# Repository Guidelines

This is an Astro 6 SSR app with React islands, TypeScript, Tailwind 4, Supabase auth, and Cloudflare Workers deployment. Use @README.md for setup depth and @context/foundation/prd.md for product intent.

## Hard Rules

- Do not edit anything under `context/archive/`; archived changes are immutable.
- Keep Supabase secrets server-only. `SUPABASE_URL` and `SUPABASE_KEY` are declared in @astro.config.mjs and read through `astro:env/server`; do not expose them through client code.
- Add protected routes by editing `PROTECTED_ROUTES` in @src/middleware.ts, not by duplicating auth checks page by page.
- For Cloudflare SSR, API handlers should export typed uppercase methods such as `POST: APIRoute`, matching @src/pages/api/auth/signin.ts; add `export const prerender = false` only for routes that would otherwise be prerendered.

## Commands

- `npm run dev` starts Astro locally with the Cloudflare workerd runtime.
- `npm run build` creates the production server build; CI runs this with Supabase secrets.
- `npm run lint` runs type-aware ESLint rules from @eslint.config.js.
- `npm run format` runs Prettier with Astro and Tailwind plugins.
- `npm run preview` previews the built app.

## Project Structure

- `src/pages/` contains Astro pages and file-based API routes.
- `src/components/` holds Astro components plus React components for interactive islands; auth form components live in `src/components/auth/`.
- `src/components/ui/` is for shadcn-style primitives, currently @src/components/ui/button.tsx.
- `src/lib/` contains cross-cutting helpers such as Supabase client creation and config status.
- `supabase/` holds local Supabase config; `wrangler.jsonc` holds Cloudflare deployment config.

## Coding Conventions

Use the `@/*` path alias from @tsconfig.json for source imports. Prefer Astro components for static/layout work and React only where client interactivity is required. Use `cn()` from @src/lib/utils.ts for conditional Tailwind class composition instead of manual class string concatenation. Use default exports for page-level React islands such as @src/components/auth/SignInForm.tsx, and named exports for reusable shared components such as @src/components/auth/FormField.tsx.

## Testing And CI

No test runner is configured yet. Before handing off code, run `npm run lint` and `npm run build`; GitHub Actions in @.github/workflows/ci.yml runs `npm ci`, `npx astro sync`, lint, and build on pushes and PRs to `master`.

## Configuration

Use Node `22.14.0` from @.nvmrc. Copy @.env.example to `.env` for local Node/Astro use and to `.dev.vars` for Cloudflare local secrets. Do not commit either secrets file.

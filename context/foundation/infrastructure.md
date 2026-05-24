---
project: n8n-notification-center
researched_at: 2026-05-24T13:28:54Z
recommended_platform: Cloudflare Workers
runner_up: Vercel
context_type: mvp
tech_stack:
  language: TypeScript
  framework: Astro 6 SSR with React islands
  runtime: Cloudflare Workers via @astrojs/cloudflare and Wrangler
---

## Recommendation

**Deploy on Cloudflare Workers.**

Cloudflare Workers is the best MVP target because the scaffold already uses `@astrojs/cloudflare`, `output: "server"`, `wrangler.jsonc`, and `wrangler` as the deployment tool. The interview answers do not require persistent processes, co-located data services, or multi-region architecture, so an edge/serverless Worker with external Supabase fits the request/response MVP while keeping agent operations CLI-first.

## Platform Comparison

| Platform | CLI-first | Managed/Serverless | Agent-readable docs | Stable deploy API | MCP / Integration | Total |
|---|---|---|---|---|---|---|
| Cloudflare Workers | Pass | Pass | Pass | Pass | Pass | 5/5 |
| Vercel | Pass | Pass | Pass | Pass | Pass (beta) | 4.5/5 |
| Netlify | Pass | Pass | Pass | Pass | Pass | 4.5/5 |
| Railway | Pass | Pass | Pass | Partial | Pass | 4/5 |
| Render | Partial | Pass | Pass | Pass | Partial | 3.5/5 |
| Fly.io | Pass | Partial | Pass | Pass | Partial | 3.5/5 |

Cloudflare Workers wins because it matches the existing adapter and Wrangler config. Its docs expose Markdown/agent surfaces, Wrangler covers deploy/secrets/logs/rollback, Workers Logs and Tail Workers cover runtime inspection, and Cloudflare provides managed MCP servers for docs, Workers Builds, observability, and API operations.

Vercel is a strong alternative with Astro SSR support, CLI deploy/logs/rollback, and Vercel MCP in public beta. It loses to Cloudflare for this project because it requires changing adapters and middleware/runtime assumptions.

Netlify is also viable for Astro SSR through the Netlify adapter and has a Netlify MCP server. It loses because it still requires an adapter switch and is less aligned with the generated `wrangler.jsonc` deployment path.

Railway, Render, and Fly.io can all run Astro, but they introduce more container/PaaS shape than this MVP currently needs. They are better fits if the app later needs always-on workers, container-only dependencies, or co-located platform databases.

### Shortlisted Platforms

#### 1. Cloudflare Workers (Recommended)

Best aligned with the scaffold. Deploy with `npx wrangler deploy`, configure Workers secrets with `npx wrangler secret put`, inspect logs through Workers Logs or `npx wrangler tail`, and roll back with `npx wrangler rollback`.

#### 2. Vercel

Strong managed platform and agent story. Use only if you intentionally switch from `@astrojs/cloudflare` to `@astrojs/vercel/serverless` and accept Vercel-specific middleware/config differences.

#### 3. Netlify

Good Astro support and official MCP. Use only if you intentionally switch to the Netlify adapter and want Netlify deploy previews/build workflow over Cloudflare's Worker-native path.

## Anti-Bias Cross-Check: Cloudflare Workers

### Devil's Advocate — Weaknesses

1. The tech-stack hand-off says `cloudflare-pages`, but the actual scaffold is a Worker with assets; using Pages commands would be the wrong deploy path.
2. Supabase is external, so runtime reliability depends on both Cloudflare and Supabase.
3. Worker CPU limits can matter if deduplication, routing, or email delivery becomes too synchronous.
4. Worker rollback restores Worker code/config versions, but not external Supabase data, email provider state, or manually changed secrets.
5. Production bindings and secrets still need explicit verification even if local `npm run dev` works.

### Pre-Mortem — How This Could Fail

The team deployed to Cloudflare Workers and assumed the starter's defaults were enough. The first deploy worked, but they used the wrong mental model: "Pages app" instead of "Worker with assets." Secrets were set in GitHub for build but not correctly in Workers, so auth and Supabase access failed after release. Later, deduplication logic grew and started doing too much synchronous work inside request handling, pushing against Worker CPU/runtime limits. A rollback restored code but not a changed secret or Supabase-side state, so recovery took manual diagnosis. The failure was not that Cloudflare was a bad fit; it was that the deploy plan treated Cloudflare as a generic static host instead of the exact Workers runtime the scaffold uses.

### Unknown Unknowns

- `wrangler deploy`, not Pages deploy commands, is the correct path for this scaffold.
- Astro's Cloudflare adapter can use Workers KV for sessions; verify whether this project needs the generated `SESSION` binding before production.
- Workers Free is generous for low traffic, but the Workers Paid plan is a separate minimum charge if the app outgrows Free.
- Cloudflare rollback does not roll back external Supabase data or provider-side email events.
- Cloudflare MCP/API access is powerful; grant the narrowest token scopes if an agent will operate it.

## Operational Story

- **Preview deploys**: Use GitHub PR checks for lint/build first. Cloudflare Workers Builds or manual Wrangler preview environments can be added later; protect any public preview URL if it exposes real events.
- **Secrets**: Store `SUPABASE_URL` and `SUPABASE_KEY` as Workers secrets with `npx wrangler secret put`. Keep GitHub Secrets only for CI build-time needs.
- **Rollback**: Use `npx wrangler deployments list` to identify versions and `npx wrangler rollback` to restore the previous Worker version. Validate Supabase state separately.
- **Approval**: Agent may run read-only checks and draft commands. Human approval is required before first production deploy, secret rotation, rollback, or destructive Cloudflare/Supabase action.
- **Logs**: Use `npx wrangler tail` for live runtime logs and Workers Logs / Cloudflare Observability for stored log queries. CI logs remain in GitHub Actions.

## Risk Register

| Risk | Source | Likelihood | Impact | Mitigation |
|---|---|---:|---:|---|
| Wrong deploy command family: Pages instead of Workers | Unknown unknowns | M | H | Treat `wrangler.jsonc` as source of truth and use `npx wrangler deploy`. |
| Missing production Workers secrets | Pre-mortem | M | H | Add `SUPABASE_URL` and `SUPABASE_KEY` with `npx wrangler secret put`; verify `/auth/signin` after deploy. |
| Request handler grows beyond Worker-friendly CPU budget | Devil's advocate | M | M | Keep intake work minimal: validate, store, enqueue/defer email if processing grows. |
| Rollback does not restore external state | Devil's advocate | M | M | Document Supabase/email rollback separately; treat Worker rollback as code/config only. |
| Over-scoped Cloudflare token for agents | Unknown unknowns | M | H | Use narrow Cloudflare API token scopes and prefer read-only MCP access until deploy execution is approved. |
| Generated session KV binding surprises deploy | Research finding | L | M | Check Workers bindings after first deploy and remove/session-configure only with a deliberate change. |

## Getting Started

1. Confirm the local production build still passes: `npm run build`.
2. Authenticate Wrangler: `npx wrangler login`.
3. Set production secrets: `npx wrangler secret put SUPABASE_URL` and `npx wrangler secret put SUPABASE_KEY`.
4. Deploy the Worker with assets: `npx wrangler deploy`.
5. Verify the deployed app: open the `workers.dev` or custom-domain URL, check `/auth/signin`, then tail logs with `npx wrangler tail`.

## Research Notes

- Cloudflare Workers Astro guide: https://developers.cloudflare.com/workers/framework-guides/web-apps/astro/
- Cloudflare Wrangler commands: https://developers.cloudflare.com/workers/wrangler/commands/workers/
- Cloudflare Workers pricing: https://developers.cloudflare.com/workers/platform/pricing/
- Cloudflare Workers rollback: https://developers.cloudflare.com/workers/configuration/versions-and-deployments/rollbacks/
- Cloudflare MCP servers: https://developers.cloudflare.com/agents/model-context-protocol/mcp-servers-for-cloudflare/
- Vercel Astro docs: https://vercel.com/docs/frameworks/frontend/astro
- Vercel MCP beta: https://vercel.com/docs/agent-resources/vercel-mcp
- Netlify Astro docs: https://docs.netlify.com/integrations/frameworks/astro/
- Netlify MCP: https://docs.netlify.com/build/build-with-ai/netlify-mcp-server/
- Railway CLI and pricing: https://docs.railway.com/cli and https://docs.railway.com/pricing
- Fly.io Astro guide: https://fly.io/docs/js/frameworks/astro/
- Render pricing/API/MCP: https://render.com/pricing, https://render.com/api, https://render.com/docs/mcp-server

## Out of Scope

The following were not evaluated in this research:

- Docker image configuration
- CI/CD pipeline setup
- Production-scale architecture: multi-region HA, disaster recovery, and formal SLA design

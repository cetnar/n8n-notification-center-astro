---
bootstrapped_at: 2026-05-24T10:31:35Z
starter_id: 10x-astro-starter
starter_name: "10x Astro Starter (Astro + Supabase + Cloudflare)"
project_name: n8n-notification-center
language_family: js
package_manager: npm
cwd_strategy: git-clone
bootstrapper_confidence: first-class
phase_3_status: ok
audit_command: "npm audit --json"
---

## Hand-off

```yaml
---
starter_id: 10x-astro-starter
package_manager: npm
project_name: n8n-notification-center
hints:
  language_family: js
  team_size: solo
  deployment_target: cloudflare-pages
  ci_provider: github-actions
  ci_default_flow: auto-deploy-on-merge
  bootstrapper_confidence: first-class
  path_taken: standard
  quality_override: false
  self_check_answers: null
  has_auth: true
  has_payments: false
  has_realtime: false
  has_ai: false
  has_background_jobs: false
---
```

### Why this stack

This project is a small, after-hours web app MVP with direct n8n event intake, retained event records, fixed routing configuration, deduplication, email delivery, and a lightweight access-key model. The recommended JavaScript/TypeScript web starter, 10x Astro Starter, fits because it gives the project an opinionated full-stack base with TypeScript contracts, Supabase-backed persistence/auth primitives, and Cloudflare deployment without adding framework choice overhead. The optional queued ingress path is intentionally deferred by the PRD, so the scaffold should focus on the direct intake path first. GitHub Actions with auto-deploy-on-merge keeps the delivery flow simple for a solo/small project, and the starter's bootstrapper confidence is first-class.

## Pre-scaffold verification

| Signal | Value | Severity | Notes |
| --- | --- | --- | --- |
| npm package | not run | n/a | Starter command uses `git clone`, not an npm `create-*` package. |
| GitHub repo | `przeprogramowani/10x-astro-starter` last pushed 2026-05-17T10:33:39Z | fresh | From registry `docs_url`; checked with `gh api`. |

## Scaffold log

**Resolved invocation**: `git clone https://github.com/przeprogramowani/10x-astro-starter .bootstrap-scaffold && cd .bootstrap-scaffold && npm install`

**Strategy**: git-clone

**Exit code**: 0

**Files moved**: 31392

**Conflicts (.scaffold siblings)**: none

**.gitignore handling**: moved silently

**.bootstrap-scaffold cleanup**: deleted

**Install notes**: `npm install` completed and reported 10 vulnerabilities: 0 critical, 1 high, 9 moderate, 0 low. The formal audit below records the parsed result.

## Post-scaffold audit

**Tool**: `npm audit --json`

**Summary**: 0 CRITICAL, 1 HIGH, 9 MODERATE, 0 LOW

**Direct vs transitive**: 0/0/2/0 direct of total 0/1/9/0. Direct moderate findings are `@astrojs/check` and `wrangler`; the high finding is transitive.

### CRITICAL findings

None.

### HIGH findings

| Package | Direct | Advisory | Range | Fix |
| --- | --- | --- | --- | --- |
| `devalue` | no | GHSA-77vg-94rm-hx3p, "Svelte devalue: DoS via sparse array deserialization" | `5.6.3 - 5.8.0` | fix available |

### MODERATE findings

| Package | Direct | Via | Range | Fix |
| --- | --- | --- | --- | --- |
| `@astrojs/check` | yes | `@astrojs/language-server` | `>=0.9.3` | `@astrojs/check@0.9.2`, semver-major downgrade |
| `@astrojs/language-server` | no | `volar-service-yaml` | `>=2.14.0` | via `@astrojs/check@0.9.2`, semver-major downgrade |
| `@cloudflare/vite-plugin` | no | `miniflare`, `wrangler`, `ws` | `<=0.0.0-fff677e35 || 0.0.7 - 1.37.2` | fix available |
| `miniflare` | no | `ws` | `<=0.0.0-fff677e35 || 3.20250204.0 - 4.20260518.0` | fix available |
| `volar-service-yaml` | no | `yaml-language-server` | `<=0.0.70` | via `@astrojs/check@0.9.2`, semver-major downgrade |
| `wrangler` | yes | `miniflare` | `<=0.0.0-kickoff-demo || 3.108.0 - 4.93.0` | fix available |
| `ws` | no | GHSA-58qx-3vcg-4xpx, "ws: Uninitialized memory disclosure" | `8.0.0 - 8.20.0` | fix available |
| `yaml` | no | GHSA-48c2-rrv3-qjmp, "yaml is vulnerable to Stack Overflow via deeply nested YAML collections" | `2.0.0 - 2.8.2` | via `@astrojs/check@0.9.2`, semver-major downgrade |
| `yaml-language-server` | no | `yaml` | `1.11.1-08d5f7b.0 - 1.21.1-f1f5a94.0 || 1.22.1-0ae5603.0 - 1.22.1-fc5f874.0` | via `@astrojs/check@0.9.2`, semver-major downgrade |

### LOW / INFO findings

None.

## Hints recorded but not acted on

| Hint | Value |
| --- | --- |
| bootstrapper_confidence | first-class |
| quality_override | false |
| path_taken | standard |
| self_check_answers | null |
| team_size | solo |
| deployment_target | cloudflare-pages |
| ci_provider | github-actions |
| ci_default_flow | auto-deploy-on-merge |
| has_auth | true |
| has_payments | false |
| has_realtime | false |
| has_ai | false |
| has_background_jobs | false |

## Next steps

Next: a future skill will set up agent context (CLAUDE.md, AGENTS.md). For now, your project is scaffolded and verified.

Useful manual steps in the meantime:

- Review any audit findings per your project's risk tolerance; the full breakdown is in this log.
- Review the starter's `CLAUDE.md` and your existing `AGENTS.md` before using agent context from both.
- Commit the scaffolded baseline once you are satisfied with the generated files.

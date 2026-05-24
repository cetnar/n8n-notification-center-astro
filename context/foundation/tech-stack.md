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

## Why this stack

This project is a small, after-hours web app MVP with direct n8n event intake, retained event records, fixed routing configuration, deduplication, email delivery, and a lightweight access-key model. The recommended JavaScript/TypeScript web starter, 10x Astro Starter, fits because it gives the project an opinionated full-stack base with TypeScript contracts, Supabase-backed persistence/auth primitives, and Cloudflare deployment without adding framework choice overhead. The optional queued ingress path is intentionally deferred by the PRD, so the scaffold should focus on the direct intake path first. GitHub Actions with auto-deploy-on-merge keeps the delivery flow simple for a solo/small project, and the starter's bootstrapper confidence is first-class.

---
project: "n8n-notification-center"
version: 1
status: draft
created: 2026-05-21
context_type: greenfield
product_type: web-app
target_scale:
  users: small
  qps: null
  data_volume: null
timeline_budget:
  mvp_weeks: 4
  hard_deadline: null
  after_hours_only: true
---

## Vision & Problem Statement

Automation engineers maintaining n8n workflows struggle with error and warning handling because notification channels must be embedded inside workflows, while different environments need different logging and alerting levels. Cost today: unnecessary alerts are harder to reduce, and finding a specific problem is harder than it should be.

The product insight is that notification routing should be centralized outside individual n8n workflows, and the same event should route differently depending on environment and severity. At 100x scale, fixed routing configuration would no longer be enough; routing rules would need to be defined and managed in the web app.

## User & Persona

Primary persona: automation engineer maintaining n8n workflows.

Moment they reach for this product: an n8n workflow emits an error or warning, and the engineer needs to route, deduplicate, store, and inspect the event without hardcoding notification behavior into each workflow.

## Success Criteria

### Primary

- n8n can send an event to a direct event intake endpoint, and the event is stored, deduplicated, routed by fixed category configuration, and delivered by email.
- The MVP reduces unnecessary alerts and makes a specific n8n problem easier to find.

### Secondary

# TODO: secondary success criterion — see Open Questions

### Guardrails

# TODO: guardrail — see Open Questions

## User Stories

### US-01: n8n event reaches routed notification flow

- **Given** an n8n workflow emits an error or warning event
- **When** the workflow sends the event to the notification-center intake endpoint
- **Then** the automation engineer can inspect the deduplicated event and receive the routed email notification

#### Acceptance Criteria

- Incoming events are available for later inspection.
- Repeated events are deduplicated.
- Matching events are routed to email according to fixed category routing configuration.

## Functional Requirements

- FR-001: Automation engineer can send an n8n event to a direct event intake endpoint. Priority: must-have
  > Socrates: Counter-argument considered: "No counter-argument; it stands as written." Resolution: kept; the notification center will not be implemented inside n8n, it will be a completely new web service.
- FR-002: Automation engineer can store incoming events for later inspection. Priority: must-have
  > Socrates: Counter-argument considered: "Storage could duplicate the role of an external observability tool later." Resolution: kept; internal storage may be useful in the MVP and during testing.
- FR-003: Automation engineer can deduplicate repeated events. Priority: must-have
  > Socrates: Counter-argument considered: "No counter-argument; it stands as written." Resolution: kept; not a problem now, and it may be partially solved by an optional queued ingress path or by extended deduplication logic after MVP when needed.
- FR-004: Automation engineer can browse events by category. Priority: nice-to-have
  > Socrates: Counter-argument considered: "Category browsing may require a polished UI that delays the alerting core." Resolution: demoted to nice-to-have.
- FR-005: Automation engineer can configure fixed routing rules for event categories. Priority: must-have
  > Socrates: Counter-argument considered: "Rule editing may be overkill if the first version can use fixed configuration." Resolution: revised to fixed routing configuration.
- FR-006: Automation engineer can send routed notifications to email. Priority: must-have
  > Socrates: Counter-argument considered: "Email may be a simpler first channel." Resolution: revised from a chat notification channel to email.
- FR-007: Automation engineer can use an optional queued ingress path. Priority: nice-to-have
  > Socrates: Counter-argument considered: "Even as nice-to-have, it may distract from keeping public deployment simple." Resolution: kept as nice-to-have; anything that makes public deployment difficult stays out of MVP.

## Non-Functional Requirements

- Incoming event receives an acknowledgement within 10 seconds.
- Duplicate bursts do not create more than 2 notifications in 30 seconds.
- Stored events are retained for 30 days.
- No notification payload exposes secrets from the original n8n event.

## Business Logic

The app classifies incoming n8n events by category and applies fixed routing rules so only relevant deduplicated events generate email notifications.

Inputs consumed by the rule: incoming n8n error and warning events.

Output produced by the rule: a deduplicated event record and, when a routing rule matches, an email notification.

How the user encounters the rule: the automation engineer sends events from n8n to the notification center and receives fewer, more relevant notifications while retaining stored events for later inspection.

## Access Control

Access key model: users enter with an access key or shared token rather than a full account login.

Role model: flat user model. Anyone with valid access can inspect events and manage routing rules.

## Non-Goals

- A queued ingress path is not required for the MVP; direct event intake is the MVP path.
- Additional chat and observability delivery channels are not part of the MVP; email is the first notification channel.
- Routing-rule editor is not part of the MVP; fixed routing configuration is enough until usage grows.
- Complex event-handling workflow is not part of the MVP; no incident workflow, assignment, escalation, or status lifecycle.
- Complex team structure, SSO, and OAuth are not part of the MVP; access key and flat user model only.
- Public deployment requirements that make the service difficult to ship are not part of the MVP.

## Open Questions

1. **What secondary success criterion should be used, if any?** — Owner: user. Block: no.
2. **What guardrail should the MVP preserve?** — Owner: user. Block: no.

# Lean PRD: DevOps Mission Control

## Summary
Build a local-first web app that gives one place to configure, monitor, deploy, migrate, and alert on multiple software projects across providers like Railway, Supabase, Resend, and later AWS.

The first version should support the full loop: project setup, live/service health monitoring, provider-triggered deploys, migration actions, email notifications, and deployment history. It should be flexible enough that new provider setups can be added without scary schema rewrites.

## Product Goals
- Give a clear dashboard of all active projects, environments, services, and provider health.
- Allow project-specific configuration for mixed infrastructure setups, such as Railway app + Supabase backend + Resend email, or Railway-only stacks.
- Support one-click provider-triggered deploys per service, per environment, or for an entire project.
- Support migration runs where applicable, with visible status, logs, and safety prompts.
- Send email notifications through Resend when monitored services fail, recover, or deployments/migrations complete or fail.
- Keep the app usable for a non-expert technical user: clear labels, guided setup, and minimal raw infrastructure jargon.

## Core MVP
- **Project Registry**
  - Create and edit projects.
  - Each project can have multiple environments, such as local, staging, and production.
  - Each environment can have multiple services/resources: frontend, backend, database, auth, email, cron, workers, storage, etc.

- **Provider Integrations**
  - Start with Railway, Supabase, and Resend.
  - Add AWS later through the same integration model.
  - Store provider credentials through local `.env` files for v1.
  - The app should reference secrets by name, not copy or expose secret values in the UI.

- **Monitoring**
  - Show health per project, environment, service, and provider.
  - Support health checks from provider APIs plus configurable HTTP checks.
  - Track current state: healthy, degraded, failing, unknown, deploying, migration running.
  - Keep a historical event timeline for deploys, failures, recoveries, migrations, and alerts.

- **Deployments**
  - Trigger deploys through provider APIs/CLIs rather than building a custom CI/CD system.
  - Support deploy actions at service level and project/environment level.
  - Show deployment status, timestamps, provider, target environment, actor, and logs or links when available.
  - Require confirmation for production deploys.

- **Migrations**
  - Allow a configured migration action per service/environment.
  - Migrations may be provider-triggered or command-backed later, but v1 should model them generically.
  - Require confirmation before production migrations.
  - Record migration run status, output summary, failure reason, and rollback notes if provided.

- **Notifications**
  - Use Resend for email alerts.
  - Configurable notification rules per project/environment.
  - Initial alert types: service down, service recovered, deploy failed, deploy succeeded, migration failed, migration succeeded.

## Flexible Data Model
Use a schema designed around generic resources and provider capabilities rather than hardcoding each stack shape.

Core entities:
- `Project`: top-level app/product being monitored.
- `Environment`: local, staging, production, or custom.
- `Service`: frontend, backend, database, auth, email, worker, cron, or custom.
- `Integration`: provider connection such as Railway, Supabase, Resend, AWS.
- `ProviderResource`: the provider-specific object linked to a service, with flexible JSON metadata.
- `HealthCheck`: provider, HTTP, or custom check definition.
- `ActionDefinition`: deploy, migrate, restart, rollback, or custom action.
- `ActionRun`: every deploy/migration/action execution and its result.
- `Event`: append-only timeline of health changes, deploys, migrations, alerts, and manual notes.
- `NotificationRule`: when and where to send alerts.

Important schema principle: provider-specific fields should live in versioned JSON metadata attached to generic entities, while common fields like status, environment, timestamps, and relationships stay normalized.

## UX Requirements
- First screen is an operational dashboard, not a marketing page.
- Dashboard shows project cards/rows with health, active incidents, last deploy, last migration, and quick actions.
- Project detail page shows environments, services, provider resources, health checks, action history, and configuration.
- Admin/config area uses guided forms for adding projects, integrations, services, checks, deploy actions, migration actions, and notification rules.
- Dangerous actions like production deploy/migrate require confirmation and clearly show the target.

## Non-Goals for V1
- No full CI/CD pipeline builder.
- No multi-user role system unless added later.
- No hosted SaaS requirement; local-first is the default.
- No secret vault beyond `.env`-based configuration in v1.
- No automatic infrastructure provisioning unless a provider action explicitly supports it later.

## Success Criteria
- User can configure at least two projects with different provider setups.
- User can see current health for each project and service in one dashboard.
- User can trigger a Railway deployment from the app and see its status/history.
- User can run or trigger a configured migration action and see the result.
- User receives a Resend email when a configured failure or deployment event occurs.
- Adding a new provider type later does not require redesigning the core project/service schema.

## Test Plan
- Configure a Railway + Supabase + Resend project and verify dashboard state.
- Configure a Railway-only project and verify the same UI model works.
- Simulate healthy, failing, degraded, and unknown service states.
- Trigger service-level and project-level deploy actions.
- Trigger successful and failed migration runs.
- Verify production deploy/migration confirmation behavior.
- Verify Resend notifications for failure, recovery, deploy success/failure, and migration success/failure.
- Verify provider-specific metadata can evolve without changing core entities.

## Assumptions
- Product name for now: **DevOps Mission Control**.
- First version runs locally.
- MVP includes the full loop: monitoring, deploys, migrations, and alerts.
- Deploy automation uses provider-triggered deploys.
- Secrets are read from local environment files in v1.
- Railway, Supabase, and Resend are first-class initial providers; AWS comes later.

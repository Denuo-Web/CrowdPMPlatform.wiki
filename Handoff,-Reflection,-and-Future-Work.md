Owner(s): CrowdPM team | Last updated: 2026-03-08 | Status: Updated draft

# Handoff, Reflection, and Future Work

## Purpose

This page is for the next developer, reviewer, or maintainer who needs to understand what the project currently is, where it is rough, and what should happen next.

## What has been achieved

The current repository represents more than a prototype UI. It contains a working vertical slice with:

- authenticated and role-aware web access;
- secure device onboarding and ingest;
- retained raw ingest artifacts;
- processed batch and measurement persistence;
- moderation-aware access control;
- a presentable map and dashboard experience;
- local/demo/production operational documentation.

## Read this first when taking over the project

Recommended onboarding sequence:

1. `README.md`
2. `docs/development.md`
3. [[Requirements & Scope]]
4. [[System Design (with diagrams)]]
5. [[Developer Setup & Project Conventions]]
6. [[Demo Scripts]]
7. `functions/src/index.ts`
8. `functions/src/openapi.yaml`

## Practical handoff checklist

A new maintainer should confirm all of the following early:

- can run `pnpm dev` successfully;
- understands `frontend/.env.local`, `functions/.env.local`, and `functions/.secret.local`;
- can use the default local auth user or override it;
- can run the smoke test from the dashboard;
- can distinguish owner, public, moderator, and super-admin flows;
- knows where demo and production release procedures live.

## Current system limits

The most important current limits are operational and documentation-related rather than purely conceptual.

### 1. Documentation split requires discipline

The project now has a real split between wiki documentation and repository runbooks. This is useful, but it introduces drift risk. Setup, deploy, or route changes must update both places.

### 2. Local setup still requires explicit secret management

The local stack is reproducible, but it is not zero-config. A contributor still needs to understand local env files, Google Maps keys, and `functions/.secret.local`.

### 3. Demo/project initialization has real cloud prerequisites

A fresh demo Firebase project is not instantly ready. Firestore API enablement, database creation, and Storage bucket provisioning must happen before the demo environment works fully.

### 4. Role-aware behavior is more complex than the early wiki implied

The system should be maintained and documented in terms of guest, owner, moderator, and super-admin behavior. Simplifying this too aggressively in docs will create confusion.

### 5. Public data exposure is intentionally constrained

Anonymous access is not a generic dump of all ingest. Public views are meant for approved public data, which is a feature, not a limitation to remove casually.

## Reflection on what worked well

### Durability-first ingest was the right design choice

Retaining raw payloads gives the project a stronger operational and debugging foundation than a purely transient pipeline would have.

### Emulator-first development improved demonstrability

The ability to run a seeded local smoke test without hardware is one of the strongest qualities of the project from a grading and contributor-onboarding perspective.

### Route separation improved clarity

Separate public, owner, moderation, and admin route families provide a cleaner base for future growth than an all-purpose monolithic API would.

## Reflection on what remains rough

### Operational knowledge is still partly tribal

Some important details still live in the README, `/docs`, and source tree rather than being obvious from the wiki alone.

### Wiki placeholders created false incompleteness

Several wiki pages were previously placeholders even though the repository already contained concrete behavior and runbooks. That mismatch should not return.

### Long-term product boundaries remain open

The current repository clearly supports a strong vertical slice, but the future direction for exports, broader analytics, research-facing features, and operational tooling still needs prioritization.

## Recommended next work

### High-priority

1. keep wiki and repo docs synchronized whenever env variables, route families, or deploy steps change;
2. maintain the smoke test as a first-class regression tool;
3. keep role terminology precise in both docs and UI;
4. expand automated test coverage around ingest, moderation, and public/private boundaries.

### Medium-priority

1. improve contributor discoverability for device-emulator and simulation scripts;
2. strengthen hosted-environment validation checklists;
3. improve documentation around batch moderation state and visibility semantics;
4. document or expose more observability/logging guidance for operators.

### Longer-term opportunities

1. richer export or analytics workflows;
2. broader device-operations tooling;
3. more advanced public exploration or storytelling tools on the map;
4. stronger production-grade alerting, monitoring, and audit playbooks.

## What should be protected during future refactors

- DPoP-based device proof model;
- raw-ingest retention;
- emulator-first smoke test path;
- public/private/moderation separation;
- clear distinction between local, demo, and production environments.

## Final handoff note

If a future maintainer changes any of the following, they should treat the wiki update as mandatory work, not optional cleanup:

- route families;
- environment variables;
- smoke-test flow;
- deployment process;
- role/claim semantics;
- batch visibility/moderation behavior.

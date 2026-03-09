Owner(s): CrowdPM team | Last updated: 2026-03-08 | Status: Updated draft

# Release Plan & Notes (milestones/demos)

## Purpose

This page tracks what the project can currently demonstrate, what should be included in the next release narrative, and which release checkpoints matter operationally.

## Current repository-aligned release state

The current repository supports a meaningful end-to-end vertical slice consisting of:

- secure device pairing/activation flow;
- DPoP-bound access token workflow for ingest;
- raw payload retention to Cloud Storage;
- batch processing into Firestore;
- owner batch and measurement views;
- anonymous public batch views for approved public data;
- moderation and admin route families;
- React + Google Maps + deck.gl frontend;
- local emulator-based smoke testing;
- documented demo and production release runbooks.

## Suggested milestone framing

### Milestone A — Core ingest and processing

Success criteria:

- device onboarding path exists;
- ingest succeeds;
- raw payload is retained;
- processed records appear in Firestore.

### Milestone B — Visualization and owner workflows

Success criteria:

- frontend loads and authenticates;
- owner/device views work;
- map renders processed data;
- time-based playback behavior is visible.

### Milestone C — Moderation and public separation

Success criteria:

- public route family exists;
- non-public/quarantined content is not exposed anonymously;
- moderation routes are available to privileged roles;
- user role management exists for super admins.

### Milestone D — Operability and release readiness

Success criteria:

- `pnpm dev` supports full local work;
- smoke test is reproducible;
- demo deployment runbook is usable;
- production release runbook is documented.

## Recommended current release notes summary

Use language like the following for the current release summary:

> CrowdPM Platform now supports secure device onboarding, DPoP-bound ingest, raw-payload retention, Firestore-backed batch processing, role-aware moderation/public separation, and a map-centric frontend with emulator-driven smoke testing.

## Demo checkpoints to record per release

For each demo or milestone presentation, capture:

- commit or tag shown;
- environment shown (local, demo, or production);
- whether smoke test succeeded;
- whether public/moderation separation was demonstrated;
- any failures, workarounds, or degraded paths.

## Release checklist

### Before a demo release

- code merged and CI green;
- documentation synchronized;
- demo script rehearsed;
- seeded/fallback data ready;
- environment variables verified.

### Before a production release

- demo validation complete;
- release notes drafted;
- secrets verified;
- project context verified;
- fresh build artifacts produced;
- rollback/backup considerations confirmed.

## What not to over-claim in release notes

Do not present the following as complete unless separately verified and documented:

- rich export/reporting platform;
- mature public research API;
- advanced media/export pipeline for map playback;
- fully complete device-operations console beyond the current surfaced admin capabilities.

## Recommended release-note sections

For each milestone/demo, use this structure:

### Summary

One paragraph describing what became demonstrably true in this release.

### Added

List newly verifiable capabilities.

### Changed

List behavior changes affecting setup, demos, or deployment.

### Fixed

List meaningful defects removed from the flow.

### Known limitations

List remaining constraints honestly.

### Demo evidence

Note which smoke test, route, UI flow, or environment was used to verify the release.

## Current known limitations worth tracking

- local setup still depends on manual secret and key provisioning;
- docs can drift unless wiki and `/docs` are updated together;
- hosted environment preparation still requires several first-run Firebase console steps;
- future analytics/export/reporting work remains largely outside the currently documented shipped slice.

## Companion pages

- [[Demo Scripts]]
- [[Deployment Guide]]
- [[Handoff, Reflection, and Future Work]]

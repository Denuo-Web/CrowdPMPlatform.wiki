Owner(s): CrowdPM team | Last updated: 2026-03-08 | Status: Updated draft

# Requirements & Scope

## Purpose of this page

This page describes the **current documented scope** of the project based on the repository, API surface, and operational docs. It should distinguish between:

- features that are implemented and demonstrable now;
- capabilities that are operationally supported but still rough around the edges;
- future work that should not be described as finished.

## Scope statement

CrowdPM Platform currently supports secure device onboarding, ingest, storage, processing, moderation-aware access, and map-centric visualization of PM2.5 measurements.

The present scope is a **working platform slice**, not a complete long-term civic data platform.

## Actors

### 1. Guest

A guest is an unauthenticated viewer.

Current scope:

- may access anonymous public batch views;
- may explore public-approved data exposed through the public-facing surfaces;
- may not access owner-only, quarantined, or moderation-sensitive data.

### 2. Authenticated user / device owner

A signed-in user owns one or more devices and interacts with the dashboard and authenticated APIs.

Current scope:

- create and manage device-related workflows exposed through the frontend/API;
- access owner views of device and batch data;
- run smoke-test workflows in supported development/demo environments;
- complete human approval steps required by the device activation flow.

### 3. Moderator

A moderator is a higher-trust operator.

Current scope:

- review submissions through moderation routes;
- inspect moderation-relevant batch state;
- access data hidden from ordinary users when necessary for moderation work.

### 4. Super admin

A super admin is the highest-trust operator currently reflected in the documented API surface.

Current scope:

- all moderator capabilities;
- user moderation and role updates;
- broader administrative control over privileged workflows.

### 5. Device

A device is a non-human actor participating in the platform.

Current scope:

- begins onboarding through the device authorization flow;
- proves possession of its key material via DPoP;
- obtains short-lived tokens;
- submits ingest batches to the platform.

## Functional requirements

### FR-1 Secure device onboarding

The system shall support a device authorization and activation flow that binds device actions to key material rather than a simple static credential.

### FR-2 Ingest gateway

The system shall accept device-submitted measurement batches through an authenticated API path.

### FR-3 Raw payload retention

The system shall persist raw ingest payloads to Cloud Storage before or alongside downstream processing so ingest is auditable.

### FR-4 Batch processing

The system shall process retained data into Firestore-backed measurement structures suitable for downstream querying and visualization.

### FR-5 Batch metadata and visibility state

The system shall record batch-level metadata, including visibility and moderation-related state, so public and private views can diverge correctly.

### FR-6 Owner data access

The system shall support owner views of devices, measurements, and batches.

### FR-7 Public data access

The system shall expose anonymous public batch views only for data that is both public and approved.

### FR-8 Moderation workflow

The system shall support moderator review and update of submission state.

### FR-9 User administration

The system shall support super-admin updates to user roles and related moderation controls.

### FR-10 Map visualization

The frontend shall present processed data through a Google Maps + deck.gl experience with time-oriented playback behavior.

### FR-11 Emulator-first demonstration

The project shall be runnable locally through the Firebase Emulator Suite and frontend dev server with a reproducible smoke-test flow.

## Documented API-aligned feature surface

The current wiki should treat the following route families as part of implemented scope:

- `/health`
- `/v1/devices`
- `/v1/measurements`
- `/v1/batches`
- `/v1/public/batches`
- `/v1/admin/submissions`
- `/v1/admin/users`
- pairing and activation routes
- device-activation routes

This page should not describe only a vague “user/admin” application when the codebase already exposes a more specific operational surface.

## Data scope

### In scope

- PM2.5 measurement batches submitted by nodes;
- device metadata and calibration-related metadata;
- batch moderation state and visibility metadata;
- raw ingest payloads retained for auditing/replay;
- processed measurement rows bucketed for query efficiency.

### Explicitly not established as shipped in current docs/code surface

Unless later verified and documented, do **not** present the following as current shipped features:

- generalized research export pipeline;
- polished reporting/export subsystem;
- video render/export pipeline for map playback;
- full mobile-native client;
- enterprise-grade observability stack and alerting program.

## Non-functional requirements

### Security

- device access shall require the documented authorization flow and DPoP proofing;
- privileged routes shall require authenticated users with appropriate claims;
- public views shall not reveal quarantined or non-public data;
- local secrets shall remain outside version control.

### Reliability

- ingest should remain durable through raw-payload retention;
- local smoke testing should provide a repeatable sanity check after ingest changes;
- demo and production deployment procedures should be documented separately from local setup.

### Maintainability

- frontend and backend should remain aligned through a monorepo structure and shared tooling;
- the wiki, `/docs`, env examples, and code should be updated together when operational behavior changes;
- route behavior should remain discoverable through the OpenAPI scaffold and source tree.

### Demonstrability

- the project must be presentable without requiring physical hardware;
- a seeded emulator user and smoke-test workflow should remain available for local validation.

## Scope boundary summary

### In current scope

- secure pairing and ingest;
- raw payload storage;
- processed measurement persistence;
- authenticated owner flows;
- public approved feed;
- moderation and admin routes;
- interactive map UI;
- emulator-based smoke test and deployment runbooks.

### Future scope, not promised as finished now

- richer analytics/export workflows;
- more advanced playback and storytelling tools;
- stronger observability and incident operations;
- more polished device operations UX;
- broader research/public-data integrations.

## Acceptance lens for this release

A reviewer should be able to conclude the release meets scope if they can verify:

1. a device can be paired or simulated;
2. ingest produces retained raw payloads and processed records;
3. the map renders the resulting route/data;
4. moderation/public separation is present;
5. local development and smoke test are reproducible from docs.

Owner(s): CrowdPM team | Last updated: 2026-03-08 | Status: Updated draft

# System Design (with diagrams)

## Overview

CrowdPM Platform is structured as a Firebase-centered system with a web frontend, a Fastify-based HTTPS API, a DPoP-aware device onboarding path, Cloud Storage for raw ingest, and Firestore for processed/queryable data.

## High-level architecture

```mermaid
flowchart LR
    D[Device / Emulator] -->|DPoP + token flow| A[Pairing / Activation API]
    D -->|ingest batch| G[Ingest Gateway]
    U[User / Moderator / Super Admin] --> F[React + Vite Frontend]
    F -->|Firebase Auth + HTTPS API| API[Fastify HTTPS API]
    A --> API
    G --> S[Cloud Storage raw payloads]
    G --> P[Shared batch processor]
    P --> DB[Firestore devices / batches / measures]
    API --> DB
    API --> S
    F --> M[Google Maps + deck.gl overlay]
    DB --> API
    API --> F
```

## Major components

### Frontend

The frontend is a React + Vite application that presents at least two core user-facing surfaces:

- a map-centric visualization page using Google Maps and deck.gl;
- a user dashboard for operational/testing workflows, including the smoke test in local development.

### HTTPS API

The backend exposes a Fastify-based HTTPS API packaged as a Firebase function.

Documented route families include:

- health endpoint;
- devices routes;
- measurements routes;
- batches routes;
- public batch routes;
- admin submission routes;
- admin user routes;
- user settings routes;
- pairing routes;
- activation routes.

### Pairing and activation

The platform uses a device authorization grant style flow with DPoP-bound proof of possession. A human user participates in approval through the activation UI, after which the device can register and obtain short-lived access tokens.

### Ingest pipeline

The ingest path follows a durability-first design:

1. device submits a payload;
2. gateway validates required credentials/proofs;
3. raw payload is retained in Cloud Storage;
4. shared processing normalizes and writes queryable data to Firestore;
5. batch metadata is updated so owner/public/moderation views can query by state.

### Firestore

Firestore stores:

- device metadata;
- calibration-related fields;
- batch metadata and moderation/visibility fields;
- processed measurement rows organized for efficient retrieval.

### Cloud Storage

Cloud Storage stores raw ingest JSON payloads for auditing, debugging, and possible replay.

## Request/processing flow

```mermaid
sequenceDiagram
    participant Dev as Device / Emulator
    participant Pair as Pairing API
    participant User as Human approver
    participant API as Fastify API
    participant Store as Cloud Storage
    participant DB as Firestore

    Dev->>Pair: start device flow
    Pair-->>Dev: verification details / pending state
    User->>Pair: approve activation via UI
    Dev->>Pair: token/register/access-token steps
    Pair-->>Dev: short-lived device token
    Dev->>API: submit ingest batch + DPoP proof
    API->>Store: persist raw payload
    API->>DB: process/update batches and measurements
    API-->>Dev: ingest result
```

## Route-level design summary

### Public and low-trust access

- public-approved batch views;
- health checks;
- activation-related pages/steps that are intentionally exposed as part of onboarding.

### Authenticated user access

- device creation/listing and owner views;
- measurements query flows;
- owner batch views;
- dashboard-driven smoke-test UX in local/dev contexts.

### Moderator and super-admin access

- submission moderation;
- role/user updates;
- privileged visibility over hidden or moderated content.

## Data model summary

### Devices

Device documents hold metadata about nodes and may also contain calibration-related fields used during processing.

### Batches

Batch documents track ingest outcomes and state such as:

- count;
- processed timestamps;
- visibility;
- moderation state;
- moderation and audit metadata.

### Measurements

Processed readings are written under per-device measurement collections using hour-bucket organization for query efficiency.

### Raw ingest artifacts

Raw JSON payloads are stored under the ingest storage path so debugging and replay remain possible.

## Security design

### Human authentication

Human users authenticate through Firebase Auth.

### Device authentication

Devices do not rely solely on a long-lived shared secret. Instead, the flow uses DPoP-bound proofs plus short-lived tokens derived from the onboarding/activation process.

### Authorization

Privileged routes are claim-gated. The important operational distinction is not merely “admin” but the existence of at least:

- `moderator`
- `super_admin`

That distinction should be reflected consistently throughout the docs.

## Operational environments

### Local development

- uses Firebase Emulator Suite;
- uses `pnpm dev` to start frontend, functions emulator, and build watcher;
- uses local `.env.local` files and `functions/.secret.local`;
- includes a seeded default auth user and smoke-test flow.

### Demo environment

- intended for shared demonstration after code review and CI success;
- requires deployment secrets and Firebase project preparation;
- is documented operationally in the repository demo guide.

### Production environment

- should be deployed only through the controlled release process;
- requires verified secrets, project targeting, and fresh build artifacts.

## Design choices worth preserving

- durability-first ingest;
- emulator-first contributor workflow;
- role-aware public/private/moderation separation;
- explicit deployment docs for local, demo, and production contexts;
- map visualization decoupled from raw storage details via processed/queryable measurement structures.

## Diagram maintenance note

Whenever route families, data collections, or ingest flow change, update this page and the companion pages:

- [[Requirements & Scope]]
- [[Developer Setup & Project Conventions]]
- [[Deployment Guide]]
- [[How We Use Deck.gl]]

_Owner(s): Skylar Soon, Jack Armstrong_ | Last updated: 2026-02-10 | _Status: Draft_

<p align="center">
  <img
    src="https://developers.google.com/static/codelabs/maps-platform/maps-deck-gl/img/d01802e265548be1.png"
    alt="Representative geospatial visualization (deck.gl on Google Maps)"
    width="900"
  /><br>
*Source: Google Developers — “Maps Platform: deck.gl” codelab image. Representative Map. Accessed 2026-02-10.*
</p>

CrowdPM Platform is a **crowd-sourced PM2.5 air-quality monitoring stack** that securely ingests hyper-local sensor readings and presents them as an interactive, time-navigable **3D WebGL map**.

**Quick links**
- Repository: https://github.com/Denuo-Web/CrowdPMPlatform
- Start with: [Project Overview & Goals](<Project Overview & Goals>) → [Requirements & Scope](<Requirements & Scope>) → [System Design (with diagrams)](<System Design (with diagrams)>)
- Local setup: [Developer Setup & Project Conventions](<Developer Setup & Project Conventions>)
- Demo readiness: [Release Plan & Notes (milestones - demos)](<Release Plan & Notes (milestones - demos)>) + [Demo Scripts](<Demo Scripts>)

1. [What is CrowdPM Platform?](#what-is-crowdpm-platform)
2. [What is CrowdPM Platform for?](#what-is-crowdpm-platform-for)
3. [What problem does CrowdPM Platform solve?](#what-problem-does-crowdpm-platform-solve)
4. [What design principles underlie CrowdPM Platform?](#what-design-principles-underlie-crowdpm-platform)
5. [How does CrowdPM Platform work?](#how-does-crowdpm-platform-work)
6. [Where should I start?](#where-should-i-start)
7. [Wiki map](#wiki-map)

---

## What is CrowdPM Platform?

CrowdPM Platform is a full-stack platform for collecting and visualizing **crowd-sourced PM2.5 measurements**, built around:
- A **Firebase-native backend** (Functions + Firestore + Cloud Storage + Pub/Sub + Hosting)
- A **React + deck.gl** frontend for high-performance map rendering (WebGL)

At a high level, the platform provides:
- **Secure telemetry ingest** from devices (DPoP-bound device access tokens)
- **Durable, event-driven processing** (store-first ingestion, Pub/Sub-driven workflows)
- **Role-aware UX** (Guest/User/Admin)
- **Interactive geospatial visualization** with time controls and click-to-inspect cards
- **Repeatable demos** via a minimal device emulator (hardware not required for the main demo path)

See also:
- [Project Overview & Goals](<Project Overview & Goals>)
- [Requirements & Scope](<Requirements & Scope>)
- [System Design (with diagrams)](<System Design (with diagrams)>)

#### Documentation model (hybrid)

This project uses a **hybrid docs approach**:
- The **wiki** is the top-level “single source of truth” for scope, architecture, decisions, and demo expectations.
- The repository (including `/docs` and README content) holds development/deployment specifics when appropriate.

Design decision tracking:
- [Decision Log (short design notes)](<Decision Log (short design notes)>)
- [Architecture Decision Records (ADRs)](<Architecture Decision Records (ADRs)>)

---

## What is CrowdPM Platform for?

CrowdPM Platform is intended to make **hyper-local PM2.5 information** accessible, explorable, and useful for real decisions.

Typical beneficiaries include:
- **Schools, advocates, outdoor workers**: detect elevated PM2.5 events and reduce exposure.
- **Local governments**: fill coverage gaps between fixed monitoring stations.
- **Researchers**: access timestamped, quality-controlled hyper-local measurements.
- **Cyclists, runners, and the general public**: identify polluted areas to avoid.

---

## What problem does CrowdPM Platform solve?

PM2.5 (particulate matter smaller than 2.5 µm) is a well-established public health risk. Traditional monitoring networks can be **sparse** and **not sufficiently local** to answer “what is the air like right here, right now?”

CrowdPM Platform addresses this by:
- enabling a crowd-sourced network of low-cost sensors to contribute readings, and
- presenting a public-facing visualization that supports both “present conditions” and “recent history” exploration.

<p align="center">
  <img
    src="https://learn.kaiterra.com/hs-fs/hubfs/Particulate%20Matter%20Sizes%20%282%29.png?name=Particulate+Matter+Sizes+%282%29.png&width=1100"
    alt="Particulate matter sizes (PM10 vs PM2.5)"
    width="700"
  /><br>
*Source: Kaiterra (Air Academy) — “A Guide to Understanding Particulate Matter (PM)” image: “Particulate Matter Sizes.” Accessed 2026-02-10.*
</p>

---

## What design principles underlie CrowdPM Platform?

CrowdPM Platform is designed around the following principles:

- **Store-first ingestion (durability first)**  
  Persist raw device payloads to storage before acknowledging ingest to reduce data loss risk.

- **Asynchronous pipelines by default**  
  Ingest, normalization, and presentation are decoupled through Pub/Sub-driven processing to reduce tight coupling.

- **Dual authentication model**  
  Humans authenticate via **Firebase Auth**; devices authenticate using **DPoP-bound access tokens**.

- **Role-aware access**  
  Guest access is optimized for “view and explore,” while operator/admin access supports device and system-status workflows.

- **Demo-first operability**  
  The emulator path is treated as a first-class demo and validation mechanism (no dependency on physical hardware for grading/demo).

- **Firebase-native deployment**  
  Use Firebase primitives (Functions, Firestore, Storage, Hosting) to reduce operational overhead while retaining scale potential.

Non-functional targets (see [Requirements & Scope](<Requirements & Scope>)):
- Availability: 99.9%
- Ingest: 99% of samples ingested in < 2000ms
- UI: map render < 2000ms 99% of the time
- TLS protection for telemetry ingest
- Elastic scalability for device growth and user growth

---

## How does CrowdPM Platform work?

High-level flow (see [System Design (with diagrams)](<System Design (with diagrams)>)):

1. **Device ingestion**  
   Devices submit PM2.5 + location readings to `POST /ingest` using DPoP authentication + access tokens.

2. **Store-first processing**  
   The ingest service:
   - writes raw payloads to Cloud Storage (e.g., `ingest/{deviceId}/{batchId}.json`)
   - publishes batch metadata to a Pub/Sub topic (e.g., `ingest.raw`)
   - writes batch/index records to Firestore for queryability

3. **Frontend retrieval + visualization**  
   The React frontend queries measurement/device endpoints (e.g., `/v1/measurements`, `/v1/devices`) and renders:
   - time-windowed data (initially focused on “past hour” views)
   - interactive markers that open an AQI details card
   - 3D geospatial overlays via deck.gl on Google Maps 3D tiles

Device lifecycle (reference summary):
- `/device/start` → human approval at `/activate` → `/device/token` → `/device/register` → `/device/access-token`

---

## Where should I start?

Choose the path that matches your role.

### I am new to the project (overview)
1. Read: [Project Overview & Goals](<Project Overview & Goals>)
2. Confirm scope and targets: [Requirements & Scope](<Requirements & Scope>)
3. Understand the architecture: [System Design (with diagrams)](<System Design (with diagrams)>)
4. Review working rules: [Team Standards for Development](<Team Standards for Development>)

### I need to run the stack locally (developer setup)
1. Follow: [Developer Setup & Project Conventions](<Developer Setup & Project Conventions>)
2. Baseline sanity checks:
   - `pnpm -r build`
   - `pnpm lint`
   - `pnpm -r test`

### I am preparing for a milestone demo
1. Milestone targets and “how to try it”: [Release Plan & Notes (milestones - demos)](<Release Plan & Notes (milestones - demos)>)
2. Step-by-step acceptance flow: [Demo Scripts](<Demo Scripts>)
3. Capture decisions and tradeoffs:
   - [Decision Log (short design notes)](<Decision Log (short design notes)>)
   - [Architecture Decision Records (ADRs)](<Architecture Decision Records (ADRs)>)

---

## Wiki map

Use this as the “directory” for project documentation.

### Product framing
- [Project Overview & Goals](<Project Overview & Goals>)
- [Requirements & Scope](<Requirements & Scope>)
- [Release Plan & Notes (milestones - demos)](<Release Plan & Notes (milestones - demos)>)

### Architecture and design
- [System Design (with diagrams)](<System Design (with diagrams)>)
- [How We Use Deck.gl](<How We Use Deck.gl>)
- [Architecture Decision Records (ADRs)](<Architecture Decision Records (ADRs)>)
- [Decision Log (short design notes)](<Decision Log (short design notes)>)

### Development and engineering process
- [Developer Setup & Project Conventions](<Developer Setup & Project Conventions>)
- [Team Standards for Development](<Team Standards for Development>)
- [Meeting Notes & Decisions Log](<Meeting Notes & Decisions Log>)
- [Wiki Editing & File Naming Notes](<Wiki Editing & File Naming Notes>)

### Operations, deployment, and demos
- [Deployment Guide](<Deployment Guide>)
- [Demo Scripts](<Demo Scripts>)

### Compliance and handoff
- [GenAI Usage Log & Citations](<GenAI Usage Log & Citations>)
- [Handoff, Reflection, and Future Work](<Handoff, Reflection, and Future Work>)
_Owner: Skylar Soon | Last updated: 2026-01-12 | Status: Initial Draft_

# Requirements & Scope

> Your key project requirements in condensed form. Include any important user stories, features or detailed specifications, metrics (e.g., responsiveness, reliability, projected number of users), project risks, plus links to important resources (Requirements Doc). Keeps the project feasible and ties testing back to intent.

## Condensed requirements
### Functional requirements
1. Participating sensor nodes shall submit PM2.5 and location readings at regular intervals. 
2. The system shall organize and summarize these readings, then present them on an interactive map with a time control. 
3. Users shall be able to view present conditions and recent history and compare areas of interest. 
4. Basic device information and system status shall be available to authorized operators.

### Non-functional requirements (metrics)
- Availability: 99.9% availability.
- Latency & Performance: 
- Ingest: 99% of samples will be ingested in < 2000ms
- UI Map will fully render < 2000ms 99% of the time
- Secure: Ingestion of telemetry protected by TLS
- Scalability: Platform will elastically scale to meet growth in ingestion devices & map users.


## Key user stories
- As a non-logged in visitor, I want to view the map, legend, and time slider for any area, so that I can plan my schedule around air quality.
- As a device owner, I want to view device status and recent submissions, so that I can manage my data and contribute to the system in a meaningful way.
- As a researcher, I want to be able to request limited data exports for defined areas and dates for research purposes.
- As an admin/engineer, I want to perform management actions in order to keep the system operating safely, efficiently, and securely.

## Scope
### In-scope (this term)
- AuthN/AuthZ & Roles: role-aware UI and API enforcement for Guest/User/Admin.
- Device lifecycle: pairing/activation + token/authorization path sufficient for ingest.
- Ingest-to-visibility pipeline: device → ingest → persistence/processing → query → frontend display (last-hour public view).
- Public map interaction: map visualization + clickable items + details card suitable for demo narrative.
- MVP prototypes: playback + camera tracking and export-to-video pipeline available as end-to-end thin slices.
- Repeatability: emulator-driven dataset generation and smoke tests supporting “demo on demand”.

### Out-of-scope
- Social media components (following users, feeds, comments, etc.).
- Reliance on a physical node to verify platform capabilities (emulator is the primary demo path).
- Live capability (real-time upload streaming / real-time view).
- Load testing and chaos testing (only basic performance sanity and smoke testing).


## Project risks (high-level)
- Risk: User data security (see docs)


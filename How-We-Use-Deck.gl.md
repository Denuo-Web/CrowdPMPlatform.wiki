Owner(s): CrowdPM team | Last updated: 2026-03-08 | Status: Updated draft

# How We Use Deck.gl

## Purpose

This page explains the role of deck.gl in the current CrowdPM frontend and how it fits with Google Maps.

## Why deck.gl is in the stack

CrowdPM is not only a table or dashboard application. The project needs to present spatial and time-oriented PM2.5 data in a way that is visually interpretable.

Deck.gl is used because it provides:

- GPU-accelerated rendering for map overlays;
- a clean model for plotting spatial data on top of a basemap;
- a good fit for route/path and point-style time-aware visualization;
- a natural companion to the Google Maps WebGL overlay workflow used by the frontend.

## Current frontend role of deck.gl

In the current repository-aligned design, deck.gl is part of the map visualization layer that sits on top of Google Maps.

The map experience is intended to support:

- rendering processed PM2.5 spatial data;
- path/route-oriented visual feedback for ingested data;
- time-based playback behavior;
- click or inspect flows tied to rendered map entities.

## What the smoke test demonstrates

The documented local smoke test gives the clearest example of deck.gl’s role:

- a seeded device path is generated;
- the map auto-selects the device;
- the path is drawn;
- a timeline slider advances a single sphere along the route;
- rendered state reflects sample GPS accuracy and altitude values.

This is important because it shows deck.gl is not a decorative dependency. It is part of the core demonstration of the platform’s value.

## Architectural position

```mermaid
flowchart LR
    DB[Processed measurement + batch data] --> API[API / query layer]
    API --> FE[React frontend]
    FE --> GM[Google Maps basemap]
    FE --> DGL[deck.gl overlay]
    DGL --> USER[Interactive spatial inspection]
```

## Why Google Maps + deck.gl together

Google Maps provides:

- familiar basemap context;
- hosted map primitives and styles;
- vector map support required by the current WebGL-oriented setup.

Deck.gl provides:

- flexible high-performance overlay rendering;
- spatial layer composition;
- visualization structures better suited to the application than basic map markers alone.

## Practical design constraints

### Accurate frontend env configuration matters

Deck.gl usage depends on the frontend environment being configured correctly, especially:

- `VITE_GOOGLE_MAPS_API_KEY`
- `VITE_GOOGLE_MAP_ID`
- `VITE_API_BASE`

### The map depends on processed data, not raw blobs directly

Deck.gl does not read raw ingest files from Cloud Storage. It depends on data that has already moved through the processing/query layer.

### Time-aware behavior is part of the UX contract

Because the current demo flow highlights a path and moving playback state, any major deck.gl refactor should preserve the time-oriented narrative unless intentionally redesigned.

## Documentation implications

When deck.gl usage changes materially, the following pages should be reviewed together:

- [[Home]]
- [[Requirements & Scope]]
- [[System Design (with diagrams)]]
- [[Demo Scripts]]

## Future enhancement directions

Potential future improvements could include:

- richer layer controls or legends;
- better filtering controls for device/time windows;
- stronger moderation/public visualization cues;
- improved storytelling or playback UX.

These should be documented only when implemented, not pre-claimed.

_Owner: Skylar Soon | Last updated: 2026-01-12 | Status: Initial Draft_

# System Design (with diagrams)

## Big picture
See our [requirements document](https://docs.google.com/document/d/1i0fjx2_IagNerPkSPpG9JzbErKNKuu0caAm-F-koBTo/edit?usp=sharing) and our [deepwiki](https://deepwiki.com/Denuo-Web/CrowdPMPlatform) for more information.
### Components
- Client/UI: React SPA
- API/service(s): Firebase Functions including ingestGateway for device data ingestion, crowdpmApi REST API for user operations, and supporting services like IngestService, DevicesService, and MeasurementsService
- Data store(s): Firestore for structured data (devices, measurements, batches), Cloud Storage for raw JSON payloads, and Pub/Sub for async processing
- External dependencies: Google Maps API for 3D visualization, IoT sensor devices for PM2.5 measurements, Firebase Auth for user authentication
### Data flow
1. Device Ingestion: IoT devices submit PM2.5 measurements via POST to /ingest endpoint with DPoP authentication and access tokens
2. Store-First Processing: IngestService persists raw payloads to Cloud Storage (ingest/{deviceId}/{batchId}.json), publishes batch metadata to Pub/Sub topic ingest.raw, and writes batch records to Firestore
3. Frontend Retrieval: React app queries Firestore via /v1/measurements and /v1/devices endpoints, renders data using deck.gl overlays on Google Maps 3D tiles


## Diagram

<img width="1724" height="686" alt="Screenshot 2026-01-12 at 2 17 07 PM" src="https://github.com/user-attachments/assets/cc53b251-5bc9-4e08-9806-7f8bba9eeb2a" />




## Key assumptions
- Store-first ingestion: Raw payloads are persisted to Cloud Storage before acknowledgment to prevent data loss
- Dual authentication model: Users authenticate via Firebase Auth ID tokens, devices use DPoP-bound access tokens with Ed25519 keys 
- Eventual consistency: Pub/Sub-driven async processing separates ingestion from measurement normalization and storage
- Firebase-native deployment: Entire stack runs on Firebase infrastructure (Functions, Firestore, Storage, Hosting) for simplicity and scalability

## Notes
- The system implements a store-first pattern where raw sensor data is immediately persisted to Cloud Storage before any processing occurs 
- Device pairing follows a multi-step flow: /device/start → human approval at /activate → /device/token → /device/register → /device/access-token
- Frontend uses React Query with stale-while-revalidate strategy for optimal UX (30s stale time for batches, 60s for measurements)
- All API contracts are defined in functions/src/openapi.yaml and implemented in Fastify-based HTTP functions


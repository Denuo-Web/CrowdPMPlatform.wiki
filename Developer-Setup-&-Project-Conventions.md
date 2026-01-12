_Owner: Skylar Soon | Last updated: 2026-01-12 | Status: Initial Draft_

# Developer Setup & Project Conventions

> Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”

## Quick start (step-by-step)
1. Clone the repo
2. Install prerequisites
3. Configure environment
4. Run locally
5. Run tests

## 2. Prerequisites (install once on your machine)
- **Python 3.12**
- **Node.js 24.x** – install with nvm, Volta, fnm, Homebrew, or download from nodejs.org.
- **pnpm 10.x** – `npm install -g pnpm@10`.
- **Firebase CLI** – `npm install -g firebase-tools`; authenticate with `firebase login`.
- **Google Cloud CLI** – `curl -fsS https://sdk.cloud.google.com | bash`, then `gcloud auth login` if you plan to inspect Pub/Sub emulator logs.
- **Git** – any modern version (2.34+).
- **Java JDK 25** – required by Firebase emulators. Visit [Install guide](docs/INSTALL-openjdk25-linux.md)


## Clone the Repository
```bash
git clone git@github.com:denuoweb/CrowdPMPlatform.git
cd CrowdPMPlatform
```
(Use HTTPS if you prefer: `git clone https://github.com/denuoweb/CrowdPMPlatform.git`.)

Optional Git configuration for this repo:
```bash
git config user.name "Full Name"
git config user.email "you@email.com"
```
## Configure Firebase CLI for Local Emulators Only
The emulator needs a project ID to namespace data. Use a fake local project so you never point at real Firebase projects by accident.

1. Copy the provided example and tweak it if you already have other projects configured:
   ```bash
   cp .firebaserc.example .firebaserc
   ```
2. Login to firebase (one time):
   ```bash
   firebase login
   ```

The example `.firebaserc` maps `local` to `demo-crowdpm`, satisfying Firebase's guidance to use IDs prefixed with `demo-` so the CLI treats it as a safe fake project.

All subsequent commands in this guide assume the `local` alias is active.

> **Important:** Never deploy using this alias. It is solely for emulator usage and will not map to a real Firebase project.


```bash
pnpm install
```

This installs the dependencies for `frontend` and `functions` in a single step. Expect the first run to take a few minutes.

## Environment variables
## Create Local Environment Files
You need two `.env.local` files—one for the frontend and one for Cloud Functions. Do not commit these files. 

We will be using individual API keys (should be within the free tier of use).


## Create Local Environment Files
You need two `.env.local` files—one for the frontend and one for Cloud Functions. Do not commit these files. 

We will be using individual API keys (should be within the free tier of use).

### `frontend/.env.local`
```bash
cp frontend/.env.example frontend/.env.local
```
- Update `VITE_GOOGLE_MAPS_API_KEY` with your valid key.
- Set `VITE_GOOGLE_MAP_ID` to a vector map style ID from the Google Cloud Console (required for WebGL overlays). See below for specifics.
   - In the Google Maps Platform -> Map management -> Create map ID
   - Fill in the name and optional description.
   - Map type: Javascript -> Vector.
   - Optionally allow Tilt and Rotation.
   - Save and copy the Map ID (looks like abcd1234efgh5678).
- Populate the Firebase web app configuration values so email/password authentication can connect to your project:
   - `VITE_FIREBASE_API_KEY`
   - `VITE_FIREBASE_AUTH_DOMAIN`
   - `VITE_FIREBASE_PROJECT_ID`
   - `VITE_FIREBASE_STORAGE_BUCKET`
   - `VITE_FIREBASE_MESSAGING_SENDER_ID`
   - `VITE_FIREBASE_APP_ID`
   - `VITE_FIREBASE_AUTH_EMULATOR_HOST` (set to `127.0.0.1:9099` so the web app talks to the Auth emulator)
   - You can find these in the Firebase Console under **Project settings → General → Your apps → Firebase SDK snippet** (pick the Web app template).


- Restart the Vite dev server after editing; Vite reads env variables only at startup.

### `functions/.env.local`
```bash
cp functions/.env.example functions/.env.local
```
- Replace the placeholder `DEVICE_TOKEN_PRIVATE_KEY` with a real Ed25519 private key (PKCS8 PEM). The emulator can reuse the sample key from `.env.example`, but production-like flows should generate their own.
- Adjust `DEVICE_ACTIVATION_URL`, `DEVICE_VERIFICATION_URI`, and `INGEST_TOPIC` only when testing alternative activation sites or Pub/Sub topics.
- (Optional) Override the default Auth emulator test account with `DEV_AUTH_USER_EMAIL`, `DEV_AUTH_USER_PASSWORD`, and `DEV_AUTH_USER_DISPLAY_NAME`. If you leave them unset, the emulator seeds `smoke-tester@crowdpm.dev / crowdpm-dev` for you each time `pnpm dev` runs.

---

## Start the Local Stack
From the repo root:
```bash
pnpm dev
```

## Repo layout (conventions)
- /frontend – Vite + React client, Google Maps visualization, admin UI
- /functions – Firebase Functions (REST API, ingest gateway, Pub/Sub worker), shared auth/lib utilities, Vitest suites
- /docs – Developer guides (development.md and supporting installation notes)
- /scripts – Build preparation scripts for monorepo dependencies
- /infra – CI configuration and automation assets

## Wiki editing workflow (optional but recommended)
- Decide whether edits happen in GitHub UI or via a local git workflow.
- If using git locally, clone the wiki repo and push changes to the default branch to publish.


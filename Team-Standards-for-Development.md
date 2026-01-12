_Owner: Skylar Soon | Last updated: 2026-01-11 | Status: Initial Draft_

# Team Standards for Development

- A concise summary of the most important working rules for your team, especially as they apply to development. Should cover:
  - Team Communication Standards – Concise summary of 461 policy. Update if necessary.
  - Coding Standards – language/style guides, linting, formatting, comments, etc.
  - Testing Plan & How to Run Tests – What you test (unit, integration, manual checks), test data, and how to run everything.
  - Branching & Release – git flow, versioning, tagging, release checklist.
  - Coding Review – when and how is code reviewed, using pull-requests, formal review sessions, pair-programming, etc.
  - CI/CD – policy and pipeline overview, who builds what and when, what runs where.

## Team Communication Standards (461 policy summary)
- Primary channel: Discord
- Response expectations: 48 hours
- Meeting cadence: Weekly check-ins
- Decision capture: Decision Log (short design notes)

## Coding Standards
- Languages & style guides: 
  - React + Typescript
  - Python 3.12
  - Node.js 24.x
  - pnpm 10.x
  - Firebase CLI
  - Google Cloud CLI
  - Git (2.34+)
  - Java JDK 25 (required by Firebase emulators) 
- Linting: Run before push (eslint)(pnpm lint)
- Commenting & documentation: GitHub will be the repository for all product documentation.

## Testing Plan & How to Run Tests
### What we test

- Workspace tests: pnpm -r test 
- Manual checks: 
 - We verify everything is running manually every time we start the stack.
 - Optional ingest pipeline smoke test (See docs)

### Test data
- Seed data strategy: TBD
- Fixtures strategy: TBD
- Sensitive data policy: TBD

### How to run tests
```bash
# All workspace tests
pnpm -r test

# Static analysis
pnpm lint

# Build TypeScript outputs (catches compile errors)
pnpm -r build
```
Add Vitest suites in `functions/` and `frontend/` as new behavior is introduced.

## Branching & Release
- Branch model: feature branches → PR → review → protected main.
- Branch naming: Name centered around what feature is.
- Release checklist:
  - [ ] Build
  - [ ] Lint/format
  - [ ] Test suite
  - [ ] Demo script updated
  - [ ] Release notes updated

## Coding Review
- PR required: Yes
- Required approvals: TBD
- Review checklist: correctness, tests, security, maintainability
- When pair-programming is used: TBD

## CI/CD
- Pipeline triggers: 
 - Lint (pull request on Main)
 - Deploy Demo Firebase (push on Main)
- Stages: build → lint → test → package → deploy
- Environments: dev -> demo -> prod
- Ownership: Jaron


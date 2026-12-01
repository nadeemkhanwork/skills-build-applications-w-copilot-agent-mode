# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

Record your plan here before editing code.

- Presentation tier decision: Keep route components focused on rendering and use the shared `src/api/client.ts` for relative `/api` requests. Each capability must expose accessible loading, error, empty, and populated states.
- Logic tier decision: Keep Express routes thin and put validation and business behavior in service functions. Return deliberate 4xx responses for invalid input, missing records, and malformed IDs; do not add authentication.
- Data tier decision: Enforce required fields, references, and valid values in Mongoose schemas. Seed stable demo records with upserts, preserve unrelated records, and reconcile a demo user's prior team membership when moving that fixture.
- Activity tracking approach: Validate activity type, positive minutes, well-formed user/team IDs, and that both referenced records exist. Store the submitted references and type, compute points as one point per minute, and set `occurredAt` on creation.
- Team management approach: Require a non-empty name and mascot, validate submitted member IDs, and persist members as user references. Return teams with their members and use 4xx responses for invalid input or missing members.
- Leaderboard approach: Sum activity points by team, include teams with no activity at zero points, sort by total points descending with team name as a deterministic tie-breaker, and assign sequential 1-based ranks.
- Workout suggestions approach: Find the user by email and return 404 when no user matches. Prefer workouts matching the user's fitness goal, fall back to their most recent activity pattern when needed, and include a reason tied to the goal or activity.

## Test plan

The red baseline was captured before implementation with the full backend and frontend suites:

- `cd octofit-tracker/backend && npm test` — baseline: 8 failed, 1 passed. The four data-contract failures indicate missing Mongoose validation; the seed/idempotence test passes. The four API-contract failures indicate unimplemented creation endpoints (501), leaderboard aggregation, and workout rationale.
- `cd octofit-tracker/frontend && npm test` — baseline: 15 failed. Failures indicate missing API rendering/request behavior and loading, empty, and error states across the four routes.

After implementation, run focused checks in data-to-logic-to-presentation order:

- Data tier: `npm run test:data --prefix octofit-tracker/backend` — validates schema constraints and seed behavior.
- Logic tier: `npm run test:api --prefix octofit-tracker/backend` — validates API responses, input handling, and business behavior.
- Presentation tier: `npm test --prefix octofit-tracker/frontend` — validates API rendering and accessible UI states.
- Backend build: `npm run build --prefix octofit-tracker/backend` — catches TypeScript errors.
- Frontend build: `npm run build --prefix octofit-tracker/frontend` — catches TypeScript and Vite build errors.

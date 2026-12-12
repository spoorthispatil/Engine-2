# Progress

Work log for the dispatch logic module (severity ranking, hospital readiness matching, ambulance search).

## 15 Nov 2026 – Severity ranking

- Added `priorityQueue.ts`: `priorityScore = severityWeight × 1000 + min(waitingMinutes, 999)` with deterministic tie-breaks (older `createdAt`, then request ID).
- Added `queueService.ts`, `types.ts` and the client `severity.ts` helpers.
- Added `rank-check.ts` to verify and print the ranking.

## 16 Nov 2026 – Readiness matching and assignment

- Added `readinessService.ts`: readiness /100 = blood 40 + medicine 40 + nearness 20 (25 km radius).
- Added `hospitalMatchService.ts`, `assignmentService.ts` (transactional assign and close) and `dashboardService.ts`.
- Added `readiness-check.ts` to verify the scoring.

## 20 Nov 2026 – Ambulance search

- Updated `ambulanceService.ts`: fleet registration and Haversine search over `AVAILABLE` vehicles, nearest first, with ETA.

## 10 Dec 2026 – Dispatch backend: automatic dispatch, routing and API

- Added `autoDispatchService.ts`: a new call is matched at once to the nearest `AVAILABLE` ambulance and the best-scoring hospital with a free bed, through the same `createAssignment` path as manual dispatch. If nothing is free the call stays `QUEUED` and is retried when an ambulance or bed is released.
- Added `routingService.ts` (TomTom with live traffic, else OSRM, else a clearly labelled straight-line estimate) and `geocodeService.ts` (Nominatim address search with caching).
- Updated `assignmentService.ts`, `ambulanceService.ts`, `hospitalMatchService.ts`, `readinessService.ts`, `priorityQueue.ts`, `queueService.ts` and `geo.ts` to the latest project versions.
- Added validation: `hospitalMatch.ts`, `ambulanceSearch.ts`, `assignment.ts`.
- Added API routes: `queue.ts`, `hospitals.ts` (match), `assignments.ts`, `ambulances.ts`, `dispatchTools.ts` (route and address search).

## 12 Dec 2026 – Dispatcher screens, tests and documentation

- Added client pages: Priority Queue, Hospital Match, Ambulance Search, Assignment Desk, Routing and Fleet.
- Added their components: `QueueTable`, `PriorityQueueTable`, `HospitalMatchTable`, `NearbyAmbulanceTable`, `AssignmentList`, `FleetPanel` and the `AddressSearch` input.
- Added unit tests: `priorityQueue.test.ts`, `readiness.test.ts`, `geo.test.ts` (server) and `severity.test.ts` (client).
- Added `ENGINE2_README.md` listing every Engine 2 file and what it needs from Engines 1, 3 and 4.
- Synced the repository with the full GoldenHour project and updated this log.

## Status

- Ranking, readiness scoring, ambulance search, automatic dispatch, routing and address search implemented.
- Dispatcher screens for queue, hospital match, ambulance search, assignment, routing and fleet added.
- `npm run check` runs both verification scripts.
- Engine 2 depends on files owned by other engines (database types, auth, realtime); see `ENGINE2_README.md`.

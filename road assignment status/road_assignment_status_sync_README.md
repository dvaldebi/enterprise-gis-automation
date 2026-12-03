# Road Assignment Status Synchronization

Python workflow for synchronizing authoritative road section statuses from the latest valid work log for an active assignment.

## Architecture
ArcGIS Online Notebook → OAuth-authenticated Enterprise feature service → road sections, assignment layer and work log table → validated status update.

## Features
- GUID and active task matching
- Timestamp fallback and deterministic latest-log selection
- Conflicting status detection and coded-value domain validation
- Pre-write revalidation and post-write verification
- Dry-run preview

## Setup
Use ArcGIS Notebook Runtime 15 and authorized demonstration services. Replace placeholder endpoints and component IDs/names as needed. Register DEMO_CLIENT_ID and DEMO_CLIENT_SECRET as notebook secrets with appropriate access. Uncomment main() only after configuration; retain DRY_RUN=True until reviewed.

## Limitations
No live execution verified. Repeated full-table queries may limit scalability. Pre-write checks are not atomic concurrency protection. The timestamp fallback uses the first populated field, not the maximum across fields. Updates target FinalRoadSections, not a separate Assigned Roads layer. Obtain authorization before publishing employer-developed code.

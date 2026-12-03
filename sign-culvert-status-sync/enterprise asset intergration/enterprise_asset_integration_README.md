# Enterprise Asset Data Integration

Incremental, append-only transfer of sign and culvert inventory from ArcGIS Online to ArcGIS Enterprise using ArcGIS Notebooks.

## Features
- Notebook secret-based authentication and TLS verification
- Case-insensitive field mapping and schema validation
- Geometry reprojection and business-ID duplicate checks
- Batches of up to 50 features with rollback requested
- Post-insert ID verification, execution logs and JSON reports

## Setup
Use an authorized ArcGIS Online Notebook environment with the ArcGIS API for Python. Replace example URLs and configure DEMO_ENTERPRISE_USERNAME and DEMO_ENTERPRISE_PASSWORD secrets. Keep DRY_RUN enabled for initial validation. Execute cells in order. Only enable live writes on authorized test services after review.

## Limitations
This is one-way append-only integration, not full synchronization of edits, deletions, attachments or relationships. Duplicate prechecks are not atomic; run serially. Field mapping requires matching names ignoring case and matching types. Failed batches may leave earlier batches committed, and fatal errors may omit partial layer statistics from the JSON report. Syntax checked only; no live execution verified.

# Sign & Culvert Status Synchronization

Python automation for aggregating child maintenance task statuses into parent work orders.

## Implementation
- Secure notebook secret retrieval and certificate verification
- Dynamic layer discovery and schema validation
- GUID and work order matching
- Status aggregation and domain validation
- Pre-edit rechecks and post-edit verification

## Usage
Use an authorized ArcGIS Online Notebook with demonstration Enterprise services and configured ENTERPRISE_USERNAME and ENTERPRISE_PASSWORD secrets. Replace example endpoints and adapt the schema. Dry run is enabled by default.

## Limitations
Syntax checked only; no live execution verified. The original script documents an hourly schedule. Re-reading the full child table for each update may limit scalability. Pre-edit checks are not atomic concurrency protection.

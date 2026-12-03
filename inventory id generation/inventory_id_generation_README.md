# Automated Asset Identification

Python workflow for filling missing road sign and culvert identifiers in ArcGIS Online.

## Implementation
- Discover fields using case-insensitive names.
- Scan existing identifiers and extract sequence numbers with regular expressions.
- Generate CUL identifiers and classification-based sign identifiers with a minimum four-digit sequence.
- Preserve populated IDs and avoid collisions with existing IDs within each inventory.
- Preview changes or submit batches of up to 100 updates and inspect edit responses.

## Configuration
Use an authorized ArcGIS Notebook environment with the ArcGIS API for Python. Replace the placeholder service URLs with test services. Keep `DRY_RUN = True` until reviewed.

## Limitations
Existing duplicates are not repaired. Concurrent executions may generate conflicting IDs. Unmapped sign types stop sign updates, but culvert updates may already have been committed. No post-write requery is implemented. Syntax and notebook structure validated; no live service testing performed.

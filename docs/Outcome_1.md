# Outcome 1: Devon Stagecoach Bronze & Silver Delta Tables

## Business Goal
Ingest raw Devon Stagecoach timetable data locally in VS Code and transform it into clean, contract-validated Silver Delta tables for routes, stops, and scheduled stop times.

## Acceptance Criteria

### AC 1.1: Ingest Raw Timetable Source Locally
- **Given** a configured Devon Stagecoach timetable source (BODS dataset/feed or local test fixture) and a local landing directory
- **When** the ingestion job runs
- **Then** raw timetable files are saved locally with run metadata (source identifier, checksum, and ingestion timestamp)
- **And** unchanged source inputs do not create duplicate raw batches.

### AC 1.2: Enforce Data Contracts into Silver Delta Tables
- **Given** raw timetable records and a versioned schema/data contract (defining required fields, types, coordinate bounds, and `HH:MM:SS` time format)
- **When** the Silver transformation pipeline executes
- **Then** valid records are written to `silver_routes`, `silver_stops`, and `silver_stop_times` Delta tables filtered to Devon
- **And** records violating the data contract are quarantined with a rejection reason rather than silently corrupting Silver tables.
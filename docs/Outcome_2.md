# Outcome 2: Contract-Backed API Layer Reading Delta Data

## Business Goal
Expose curated Devon bus route, stop, and timetable data from local Delta tables through a lightweight Python API governed by explicit response contracts.

## Acceptance Criteria

### AC 2.1: Serve Routes and Stops from Delta
- **Given** populated Silver Delta tables for Devon routes, stops, and stop times
- **When** a client requests available Devon routes or stops for a selected route via the local Python API
- **Then** the API reads from the Delta tables and returns matching route and stop records within a predictable response structure.

### AC 2.2: Serve Stop Timetables Under a Strict API Contract
- **Given** a valid `stop_id` (and optional `route_id` or day filter)
- **When** the API timetable endpoint is called
- **Then** it returns ordered scheduled stop times conforming to the published API schema contract (explicit field names, types, and non-null guarantees)
- **And** invalid parameters or missing stops return structured error responses matching the error contract.
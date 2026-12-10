# Outcome 4: Let other parts of the project ask for bus information

## Business Goal

Give the map and other project tools a simple way to ask for Devon routes, stops, and bus times and get answers in a clear, dependable format.

## Acceptance Criteria

### AC 4.1: Find Devon routes

- **Given** the clean Devon route table is ready
- **When** a project tool asks the Python API for routes
- **Then** the API returns the Devon routes in its published answer format.

### AC 4.2: Find stops on a chosen route

- **Given** the clean Devon stop table is ready
- **When** a project tool asks the Python API for stops on a chosen route
- **Then** the API returns the matching stops in its published answer format.

### AC 4.3: Find the times for a bus stop

- **Given** a real stop number and an optional route or day
- **When** a project tool asks the API for that stop's timetable
- **Then** the API returns the scheduled times in order and follows the published answer rules.

### AC 4.4: Explain when a request cannot be answered

- **Given** a request has an incorrect choice or names a stop that does not exist
- **When** the API receives the request
- **Then** it returns a clear error answer that follows the published error rules.

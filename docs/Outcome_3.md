# Outcome 3: Lightweight Python Map App for Devon Routes

## Business Goal
Give a young learner an interactive, lightweight Python map app in the browser to explore Devon Stagecoach routes, stops, and timetables backed by the API and Delta tables.

## Acceptance Criteria

### AC 3.1: Display Devon Routes on an Interactive Map
- **Given** the lightweight Python web app is running locally and connected to the Delta API
- **When** the map page loads
- **Then** Devon bus routes and stops are rendered on an interactive map centered on Devon
- **And** selecting or filtering a route highlights or isolates that route's stops and path.

### AC 3.2: Inspect Stop Timetables from the Map
- **Given** bus stop markers are displayed on the map for a chosen route
- **When** a user selects a stop marker
- **Then** the app fetches stop timetable data via the API and displays the stop name and upcoming scheduled times clearly.
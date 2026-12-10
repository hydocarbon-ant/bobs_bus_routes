# Outcome 3: Keep clean Devon bus timetables ready for the app

## Business Goal

Get the latest Devon Stagecoach timetable data from BODS, keep the original JSON safe in the project data lake, and make clean route, stop, and bus-time tables for the app.

## Acceptance Criteria

### AC 3.1: Save timetable data as JSON in the data lake

- **Given** a BODS dataset ID, an API key in Key Vault, and a private project data lake
- **When** the learner runs the approved timetable download
- **Then** the BODS timetable response is saved as a JSON file in the private data lake.

### AC 3.2: Record where the timetable file came from

- **Given** a BODS timetable has been saved
- **When** the download record is checked
- **Then** it shows the dataset ID, download time, and file fingerprint.

### AC 3.3: Avoid extra copies of unchanged timetables

- **Given** a timetable file has already been saved
- **When** the same unchanged timetable is downloaded again
- **Then** the project does not create another copy of that raw batch.

### AC 3.4: Put valid Devon bus information in the clean tables

- **Given** the saved timetable data and the project's data rules
- **When** Databricks cleans the timetable data
- **Then** valid Devon records appear in the `silver_routes`, `silver_stops`, and `silver_stop_times` tables

### AC 3.5: Keep bad timetable records separate

- **Given** a timetable record breaks one of the project's data rules
- **When** Databricks cleans the timetable data
- **Then** the record is kept separately with a reason instead of going into a clean table.

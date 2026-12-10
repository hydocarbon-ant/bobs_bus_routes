# Outcome 2: Databricks has the bus tools it needs

## Business Goal

Help the learner set up Databricks jobs and the safe connection to the project data lake, so the bus timetable data can be cleaned and used by the app.

## Acceptance Criteria

### AC 2.1: Set up Databricks project tools

- **Given** the Databricks workspace and access connector are ready
- **When** the learner runs the approved Databricks deployment
- **Then** the project jobs and data connections described by the project bundle are available in the workspace.

### AC 2.2: Let Databricks use the project data lake

- **Given** the project data lake is private and the access connector has the approved permissions
- **When** a project Databricks job reads or writes a project file
- **Then** it can use the project container without needing a storage account password.

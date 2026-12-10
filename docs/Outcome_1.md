# Outcome 1: A child can build a safe cloud workshop

## Business Goal

With an adult preparing the Azure subscription and project users, help a young learner use approved GitHub buttons to build the safe cloud tools for the bus project and see when the setup is ready.

## Acceptance Criteria

### AC 1.1: Prepare the bus project's cloud tools

- **Given** an adult has prepared the subscription, users, GitHub sign-in trust, and approved project settings
- **When** the learner runs the approved cloud setup workflow
- **Then** the project has its resource group, Key Vault, private data lake container, Databricks workspace, and Databricks access connector.

### AC 1.2: Ask for an adult's approval before setup

- **Given** the learner can start the cloud setup workflow
- **When** the workflow is ready to change Azure resources
- **Then** GitHub asks the required adult reviewer to approve it.

### AC 1.3: Keep the normal workflow inside the project

- **Given** the normal setup workflow has permission to change resources in the project resource group
- **When** it tries to change a resource outside that group
- **Then** Azure blocks the change.

### AC 1.4: Keep passwords and API keys private

- **Given** the BODS API key is stored in Key Vault
- **When** a project workflow uses the key
- **Then** the key is not saved in project files or shown in workflow logs.

### AC 1.5: Help the learner check the setup

- **Given** a cloud setup guide is ready for the learner
- **When** the learner reads the guide
- **Then** it shows which steps need an adult, how to start the approved workflow, and how to check the result.

### AC 1.6: Stop if the free Databricks trial is unavailable

- **Given** the Azure subscription cannot use the Databricks trial tier
- **When** the setup workflow tries to create the workspace
- **Then** it explains that setup could not continue and does not quietly choose a paid tier.

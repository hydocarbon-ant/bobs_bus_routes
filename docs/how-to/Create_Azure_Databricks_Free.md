# How our automation creates an Azure Databricks workspace

## What it does

Azure Databricks is a cloud workspace for notebooks and Spark jobs. The Azure Python provisioning program can create the workspace after the project owner prepares the subscription and confirms the trial or pricing option.

The Databricks free-trial offer is time-limited, not permanently free. Microsoft currently describes a 14-day trial, and eligibility depends on the Azure subscription.

## What you set up first

- The project owner creates the Azure subscription and project users.
- The project owner confirms the subscription meets Databricks trial requirements and accepts any billing or spending-limit changes.
- Complete [How our automation creates an Azure resource group](Create_Azure_Resource_Group.md).
- Set up GitHub Actions OIDC and grant the workflow the approved workspace-creation permissions.

## What the Python provisioning program does

Using the Azure Databricks management SDK or Azure Resource Manager API, the program creates the workspace in the project resource group and approved region.

The workspace name, region, resource group, and pricing tier come from deployment configuration. Do not hard-code subscription-specific values into reusable Python code.

The workflow must stop with a clear error if the requested trial tier is not available or the subscription is not eligible. It must not silently switch to a paid tier.

## What happens after the workspace exists

The project owner or approved Databricks administrator connects the workspace to its Unity Catalog metastore and configures the GitHub Actions identity for Databricks access. Then deploy Databricks resources using [Declarative Automation Bundles](Deploy_Databricks_Components.md).

Azure may create a separate managed resource group for Databricks. Do not remove it while the workspace is in use.

## Watch costs

- Check Azure and Databricks usage regularly.
- Stop compute when it is not being used.
- Keep destroy and cleanup steps separate from normal deployment.
- Require a human approval before deploying or deleting billable resources.

Official help: [Sign up for Azure Databricks for free](https://learn.microsoft.com/en-us/azure/databricks/getting-started/free-trial).

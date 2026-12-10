# How our automation creates an Azure resource group

## What it does

An Azure resource group is a labelled box for related Azure resources. Our Python provisioning program will create the project resource group before it creates the Key Vault, storage account, Databricks workspace, and access connector.

## What you set up first

The project owner:

- creates the Azure subscription and project users
- chooses the subscription and approved Azure region
- sets up GitHub Actions authentication with Azure OIDC
- gives the GitHub workflow identity permission to create resources at the agreed scope

The workflow must not run with a subscription-wide Owner role just for convenience.

## What the Python provisioning program does

The program uses the Azure Python management SDK. It reads configuration such as the subscription ID, resource group name, and region from GitHub Actions variables, then creates or updates the resource group.

Use one consistent name, for example `rg-bobs-bus-routes-dev`. Re-running the workflow should safely find or update the same group, not create a new group every time.

## Check that it worked

The workflow should report the created resource group name and region, without printing credentials. The project owner can also confirm the group in the Azure portal.

## Clean up later

Deleting the resource group deletes the resources inside it. Keep deletion out of the normal deploy workflow. Use a separate, manually approved cleanup workflow.

Official help: [Manage Azure resource groups](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/manage-resource-groups-portal).

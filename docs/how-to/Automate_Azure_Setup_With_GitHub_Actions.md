# How to automate Azure setup with GitHub Actions and Python

## What we are building

GitHub Actions will run Python code to create the Azure resources for the bus routes project. The project owner prepares the subscription and users. A GitHub workflow identity then gets permission to create only the agreed project resources.

The Azure SDK for Python has management libraries for creating and updating Azure resources. A workflow can use these libraries after it signs in to Azure.

Official help:

- [Azure SDK for Python](https://learn.microsoft.com/en-us/azure/developer/python/sdk/azure-sdk-overview)
- [Authenticate to Azure from GitHub Actions](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure)
- [Set up Azure OIDC trust for this repository](Configure_GitHub_Azure_OIDC.md)

## What the project owner does once

These are account and identity setup tasks. They are intentionally not performed by the ordinary deployment workflow:

1. Create the Azure subscription and project users.
2. Follow [Set up Azure OIDC trust for this repository](Configure_GitHub_Azure_OIDC.md) to create the GitHub Actions identity and federated trust.
4. Assign the workflow identity only the Azure permissions approved for the project.
5. Add a protected GitHub environment, such as `dev`, and require approval before resource-changing jobs run.
6. Configure a separate Databricks service principal and federation policy for Databricks deployments.

GitHub Actions uses OIDC to obtain short-lived access. Do not save an Azure client secret in GitHub.

## Give the workflow the right permissions

The workflow needs GitHub's OIDC token permission:

```yaml
permissions:
  contents: read
  id-token: write
```

For Azure login, the workflow uses the maintained `azure/login` action with the application or managed identity client ID, tenant ID, and subscription ID. These identifiers are configuration, not passwords. Store them as GitHub environment variables, not in Python source code.

The Azure Python program can then use `AzureCliCredential` after `azure/login` has authenticated the runner. Do not print access tokens or authenticated request URLs.

## Split the work into safe jobs

### Job 1: Check the change

Run Python formatting, type checks, and tests. This job should not have Azure deployment permissions.

### Job 2: Provision Azure

After a protected-environment approval, run the Python provisioning program to create or update:

- the resource group
- the Key Vault
- the ADLS Gen2 storage account and private container
- the Azure Databricks workspace, if the subscription is eligible for the selected pricing tier
- the Databricks access connector
- approved role assignments

Keep the deployment idempotent: running it again should converge on the same configured resources rather than making duplicates.

### Job 3: Deploy Databricks workspace resources

After the workspace exists, authenticate to Databricks with workload identity federation and deploy the bundle. This is described in [How to deploy Databricks components](Deploy_Databricks_Components.md).

## Azure permissions and safety

Azure `Contributor` can manage resources but cannot assign Azure RBAC roles. Role assignment needs additional permission. The project owner should either:

- assign the connector role separately; or
- grant a separate protected job the narrow role-assignment permissions it needs at the storage scope.

Do not give the ordinary workflow subscription-wide `Owner`. Do not run deployment with privileged tokens for unreviewed pull requests.

## Keep deployment and cleanup separate

Normal deployment should create or update resources only. Deleting the resource group can delete the whole project environment, so cleanup must be a separate manually approved workflow with a clear resource list.

## Provisioning pieces used by this project

- [Resource group](Create_Azure_Resource_Group.md)
- [Key Vault](Create_Azure_Key_Vault.md)
- [ADLS Gen2 storage](Create_ADLS_Gen2_Storage.md)
- [Azure Databricks workspace](Create_Azure_Databricks_Free.md)
- [Databricks access connector and permissions](Create_Databricks_Access_Connector.md)

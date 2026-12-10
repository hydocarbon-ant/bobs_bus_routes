# How our automation connects Databricks to Azure storage

## What it does

A Databricks access connector gives Databricks a managed identity: a robot identity that can be granted permission to read and write files in Azure Data Lake Storage.

Azure RBAC grants the identity access to the storage. Unity Catalog then uses the connector through a storage credential and an external location.

## What you set up first

- The project owner creates the Azure subscription and users.
- Create the project resource group, ADLS Gen2 account, and Databricks workspace using their automation guides.
- Make sure the workspace is attached to Unity Catalog.
- Configure the GitHub Actions identity separately for Azure and Databricks.

Official help: [Connect Databricks to ADLS Gen2](https://learn.microsoft.com/en-us/azure/databricks/connect/unity-catalog/cloud-storage/external-locations-adls).

## What the Azure provisioning program does

Using the Azure Databricks management SDK or Azure Resource Manager API, the program:

1. Creates an Access Connector for Azure Databricks in the project resource group.
2. Enables a system-assigned managed identity.
3. Assigns `Storage Blob Data Contributor` to that identity on the project container or storage account.
4. Reports the connector resource ID and identity principal ID without printing credentials.

Prefer assigning the data role to the one container Databricks needs, rather than the whole storage account.

## Who can assign the roles?

The workflow identity needs permission to create the connector. Assigning Azure RBAC roles is more powerful. A normal Azure `Contributor` can create resources but cannot assign roles.

The project owner can choose one of two safe patterns:

- Have an administrator create the access connector's storage role assignment outside the normal workflow; or
- Set up a separate, protected provisioning job with only the required role-assignment permission at the storage scope.

Do not give the regular deployment workflow subscription-wide `Owner` just to make role assignment work.

## What the Databricks deployment does

Declarative Automation Bundles describe workspace resources such as jobs and pipelines in YAML. The Databricks CLI deploys those definitions.

The Databricks bundle or a Python program using the Databricks SDK creates:

1. A Unity Catalog storage credential that points to the connector resource ID.
2. An external location that points to the ADLS container.
3. The needed Unity Catalog grants for the project users and jobs.

Creating these items requires Unity Catalog privileges such as `CREATE STORAGE CREDENTIAL` and `CREATE EXTERNAL LOCATION`.

## RBAC and privilege checklist

| Identity or user | Where | Role or privilege | Purpose |
| --- | --- | --- | --- |
| GitHub Azure provisioning identity | Project resource group | Scoped resource creation permission | Create the connector and Azure resources |
| Approved role administrator | Storage account or container | Owner, User Access Administrator, or narrowly scoped role-assignment permission | Assign the connector's storage role |
| Access connector managed identity | Project container | Storage Blob Data Contributor | Read and write project files |
| Databricks deployment service principal | Databricks workspace/account | Required workspace access and Unity Catalog privileges | Deploy bundle resources and storage objects |
| Data-download identity | Key Vault | Key Vault Secrets User | Read BODS API key, only if that job needs it |

## Test the connection

After deployment, use a small private test path and verify the Databricks job can write and read it. Keep the test inside the project container. Remove the test file when it is no longer needed.

Do not give every user or notebook a storage account key. Use the connector identity and Unity Catalog permissions instead.

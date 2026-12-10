# How our automation creates Azure Data Lake Storage

## What it does

Azure Data Lake Storage Gen2 is storage for project files and data folders. It uses an Azure Storage account with the hierarchical namespace switched on.

Azure calls this Data Lake Storage Gen2. There is no separate “ADLS Gen3” account type.

## What you set up first

- The project owner creates the Azure subscription and users.
- Complete [How our automation creates an Azure resource group](Create_Azure_Resource_Group.md).
- Set up GitHub Actions OIDC with the agreed permissions.

## What the Python provisioning program does

Using Azure's Python management SDK, the program creates:

1. A Standard, general-purpose v2 storage account with hierarchical namespace enabled.
2. A private container for the project, such as `bobs-bus-routes`.

The storage account name must be globally unique and use only lowercase letters and numbers. Keep the account in the same Azure region as Databricks when practical.

The workflow should report the account and container names, not account keys or secrets. Do not enable public container access.

## Check that it worked

The provisioning check should confirm that:

- the storage account exists in the expected resource group
- hierarchical namespace is enabled
- the project container exists and is private

The [Databricks access connector guide](Create_Databricks_Access_Connector.md) explains how Databricks gets permission to use this storage.

Official help:

- [Azure Data Lake Storage overview](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction)
- [Create a Data Lake Storage account](https://learn.microsoft.com/en-us/azure/storage/blobs/create-data-lake-storage-account)

# How our automation creates an Azure Key Vault

## What it does

Azure Key Vault is a secure cupboard for passwords and API keys. The Python provisioning program will create the vault. The BODS API key will be stored there, not in Python source code or GitHub.

## What you set up first

- The project owner creates the Azure subscription and users.
- Complete [How our automation creates an Azure resource group](Create_Azure_Resource_Group.md).
- Set up GitHub Actions OIDC and give the workflow only the Azure permissions it needs.

## What the Python provisioning program does

Using Azure's Python management SDK, the program creates a Key Vault in the project resource group. The configuration should:

- use a globally unique vault name
- use the approved region
- use Azure RBAC for vault access
- keep soft delete and purge protection enabled

The workflow reports the vault name and URI, but never secret values.

## Add the BODS API key safely

The project owner adds `BODS-API-KEY` to Key Vault using an approved secret-entry method. Do not put the key in GitHub workflow YAML, repository files, logs, or command-line arguments.

The Python data-download job reads the secret at run time using its own identity and the `Key Vault Secrets User` role. It should not use the infrastructure provisioning identity for routine data downloads.

## Key Vault roles

| Identity | Role | Purpose |
| --- | --- | --- |
| Project owner or secret administrator | Key Vault Secrets Officer | Add or update secrets |
| Data-download identity | Key Vault Secrets User | Read the BODS API key |
| Infrastructure workflow identity | Only the minimum required management role | Create or configure the vault; it does not need to read secret values |

`Key Vault Contributor` manages the vault resource but does not grant access to secret values. Avoid giving an application `Key Vault Administrator` when it only needs to read a secret.

Official help: [Create an Azure Key Vault](https://learn.microsoft.com/en-us/azure/key-vault/general/quick-create-portal) and [Key Vault RBAC](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide).

# How to let GitHub Actions sign in to Azure with OIDC

## What this does

GitHub Actions needs an identity to create Azure resources. OpenID Connect (OIDC) lets GitHub prove who is running a workflow without storing an Azure password in GitHub.

There are two parts:

1. Microsoft Entra trusts a specific GitHub repository and environment.
2. Azure RBAC gives that identity permission to use selected Azure resources.

Signing in does not automatically grant permission to create or change resources.

## What you set up

This guide uses:

- GitHub repository: `hydocarbon-ant/bobs_bus_routes`
- GitHub environment: `dev`
- Microsoft Entra application: a project-specific GitHub Actions identity

The project owner must have permission to create an app registration and assign Azure roles. If the menus or buttons are unavailable, ask the subscription or Entra administrator.

Official help: [Authenticate to Azure from GitHub Actions with OIDC](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure-openid-connect).

## 1. Create a GitHub environment

1. Open the repository on GitHub.
2. Select **Settings**.
3. Under **Environments**, select **New environment**.
4. Name it `dev`.
5. Add a required reviewer if the repository plan offers that setting.
6. Save the environment.

The environment lets the project protect resource-changing jobs with approval.

## 2. Create a Microsoft Entra application

1. Open the [Microsoft Entra admin center](https://entra.microsoft.com).
2. Open **Identity** > **Applications** > **App registrations**.
3. Select **New registration**.
4. Give it a name such as `github-bobs-bus-routes-dev`.
5. Select the single-tenant account option for the project organization.
6. Select **Register**.
7. On the app's **Overview** page, record:
   - **Application (client) ID**
   - **Directory (tenant) ID**

The app registration creates an application identity. It does not create an Azure password or grant Azure resource permissions.

## 3. Add the GitHub trust rule

1. In the app registration, open **Certificates & secrets**.
2. Select **Federated credentials**.
3. Select **Add credential**.
4. Choose the GitHub Actions deployment credential option.
5. Enter:
   - **Organization:** `hydocarbon-ant`
   - **Organization ID:** `367614245`
   - **Repository:** `bobs_bus_routes`
   - **Repository ID:** `1491904570`
   - **Entity type:** Environment
   - **Environment:** `dev`
   - **Audience:** `api://AzureADTokenExchange`
6. Create the credential.

The workflow run reports this subject claim for this repository and environment:

```text
repo:hydocarbon-ant@367614245/bobs_bus_routes@1491904570:environment:dev
```

The issuer is:

```text
https://token.actions.githubusercontent.com
```

Use the organization and repository IDs shown in the workflow run when creating the federated credential. If sign-in reports a subject mismatch, compare the full subject claim with the Entra credential. Do not widen the rule to trust every repository or branch.

## 4. Find the service principal object ID

The application **client ID** is used by the GitHub workflow to sign in. Azure role assignments need the service principal's **object ID**.

1. In the Entra admin center, open **Enterprise applications**.
2. Find `github-bobs-bus-routes-dev`.
3. Open its **Overview** page.
4. Record the **Object ID** for the role-assignment step.

Do not confuse the client ID with the object ID; they are different values.

## 5. Add GitHub environment variables

In the GitHub repository:

1. Open **Settings** > **Environments** > **dev**.
2. Add these environment variables:
   - `AZURE_CLIENT_ID` = the app's Application (client) ID
   - `AZURE_TENANT_ID` = the app's Directory (tenant) ID
   - `AZURE_SUBSCRIPTION_ID` = the project subscription ID
3. Save the variables.

These are identifiers, not passwords. Do not add a client secret; OIDC does not need one.

## 6. Test the sign-in

Add a manual test workflow at `.github/workflows/test-azure-oidc.yml`:

```yaml
name: Test Azure OIDC

on:
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

jobs:
  check-azure-login:
    runs-on: ubuntu-latest
    environment: dev
    steps:
      - name: Sign in to Azure using GitHub OIDC
        uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}

      - name: Show the signed-in subscription
        run: az account show --query "{name:name,id:id}" --output table
```

Before running this test, complete the resource-group role assignment in step 7. The workflow asks Azure to select a subscription, so the service principal needs access to it. Then commit this workflow to the repository's default branch and run **Test Azure OIDC** from GitHub's **Actions** tab. It should show the expected subscription name and ID.

The workflow uses `id-token: write` so GitHub can issue an OIDC token. This permission does not itself give the job write access to the repository.

## 7. Grant Azure permissions separately

Give the service principal only the Azure permissions it needs. In Azure role assignments, select the service principal by its name or **Object ID**, not by its client ID.

Azure `Contributor` can create and manage resources at its assigned scope, but it cannot assign Azure RBAC roles.

For the resource group:

- **Safest simple bootstrap:** before running the test in step 6, have the project owner create the empty project resource group `bob_bus_routes_rg_dev`, then assign `Contributor` to this GitHub identity at that resource-group scope. The workflow can then create the Key Vault, storage, workspace, and connector inside it.
- **If the first workflow must create the resource group too:** ask an Azure administrator to create a narrowly scoped, temporary custom role for resource-group creation. Use it only for the protected bootstrap run, then remove it and assign `Contributor` at the `bob_bus_routes_rg_dev` resource-group scope.

To automate storage role assignments for the access connector, the provisioning identity needs additional role-assignment permission. Keep that in a separate, approved setup step or a separately protected job scoped to the storage resource. Do not give the everyday workflow subscription-wide `Owner`.

## Troubleshooting

- **No OIDC token permission:** confirm `id-token: write` is in the workflow permissions.
- **Subject or issuer mismatch:** compare the exact GitHub repository, environment name, issuer, and subject with the Entra federated credential.
- **No subscriptions found:** check that `AZURE_SUBSCRIPTION_ID` is the project subscription in the app's tenant, and that the service principal has an Azure role assignment at a scope in that subscription.
- **Sign-in succeeds but resource creation is denied:** the trust is working; the Azure role assignment or its scope still needs attention.
- **Variables are empty:** confirm they were added to the `dev` environment and the job has `environment: dev`.
- **Trial workspace creation is denied:** check subscription and Databricks trial eligibility separately. OIDC does not grant trial eligibility.

Once this test works, use the same protected environment and OIDC identity in the [Azure provisioning workflow](Automate_Azure_Setup_With_GitHub_Actions.md). Configure a separate Databricks service principal and trust rule for [Databricks deployments](Deploy_Databricks_Components.md).

# How to automate Databricks workspace components

## What it does

After the Azure Databricks workspace exists, we need to create its internal project resources: jobs, pipelines, permissions, and related files.

Use Declarative Automation Bundles as the main, version-controlled description of these resources. Use the Databricks Python SDK when Python code needs to call Databricks APIs, inspect results, or perform tasks that are not a good fit for bundle configuration.

Bundles are deployed by the Databricks CLI. The Python SDK does not replace the CLI bundle deploy command.

Official help:

- [Declarative Automation Bundles](https://docs.databricks.com/aws/en/dev-tools/bundles/)
- [GitHub Actions workload identity federation](https://docs.databricks.com/aws/en/dev-tools/auth/provider-github)
- [Databricks SDKs](https://docs.databricks.com/aws/en/dev-tools/sdks)

## What the project owner sets up once

1. Create or approve a Databricks service principal for automation.
2. Add a workload identity federation policy that trusts this repository and a protected GitHub environment.
3. Give the service principal only the workspace and Unity Catalog permissions needed for deployment.
4. Put the workspace URL and service principal client ID in GitHub environment variables.

OIDC is recommended so the workflow does not need a long-lived Databricks secret.

## Describe resources in a bundle

The repository will contain a `databricks.yml` file. It describes bundle metadata, deployment targets, and Databricks resources in YAML.

Typical project resources include:

- a job that runs the timetable ingestion and transformation
- a pipeline for the Silver tables, if using a Databricks pipeline
- job permissions for the project users or service principal
- source files and tests used by those resources

Keep the bundle configuration as the source of truth for resources that it manages. Avoid also creating the same job manually through Python, because two controllers can overwrite each other's changes.

## Deploy from GitHub Actions

A protected GitHub Actions job should:

1. Check out the reviewed project revision.
2. Install a supported Databricks CLI version.
3. Set `DATABRICKS_AUTH_TYPE` to `github-oidc`, and provide `DATABRICKS_HOST` and `DATABRICKS_CLIENT_ID`.
4. Give the job `id-token: write` permission.
5. Run `databricks bundle validate`.
6. After approval, run `databricks bundle deploy --target dev`.

Use a protected GitHub environment for deployment approval. Do not let unreviewed pull-request code run with deployment credentials.

## Use the Python SDK where it helps

Add the `databricks-sdk` package when Python code needs to call Databricks APIs directly. Configure the SDK to use the same GitHub OIDC service principal. Keep SDK calls focused on tasks such as checking a deployment result or interacting with an API that is not represented by the bundle.

Do not put workspace tokens or client secrets in Python files or GitHub logs.

## Connect the bundle to ADLS Gen2

The Azure access connector and storage role are created by the Azure provisioning workflow. The Databricks deployment then creates the Unity Catalog storage credential and external location that refer to that connector and the private storage container.

The deploying principal needs the Unity Catalog privileges required to create those objects. Grant project users and jobs only the data permissions they need.

## Check and clean up

After deployment, verify the expected jobs, pipelines, and storage objects exist in the workspace. Test with a small non-sensitive input.

Use the bundle to update or remove resources it owns. Keep deletion behind a separate reviewed and approved workflow.

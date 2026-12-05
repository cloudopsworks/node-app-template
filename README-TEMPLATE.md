<!--
##
# (c) 2021-2026
#     Cloud Ops Works LLC - https://cloudops.works/
#     Find us on:
#       GitHub: https://github.com/cloudopsworks
#       WebSite: https://cloudops.works
#     Distributed Under Apache v2.0 License
#
-->

# Node App Template Usage Guide

## Agent command policy

Use the Tronador CLI (`tronador-cli`, installed as `tronador`) directly for project
initialization, README generation, and version workflows. The root `Makefile` is
retained only for compatibility.

- Run `tronador readme build` to render README output. If committed target/dependency
  documentation also needs refresh, run `tronador docs targets` first.
- Use `tronador versions` for branch and version workflows. Before starting a
  feature, verify that the active GitVersion configuration declares the intended
  `# Agents: WayOfWork=...` policy. Missing or contradictory metadata blocks a
  release, except for the verified template source described under [Release Workflow](#release-workflow--use-cw-release).
  `tronador versions feature start "<slug>"` starts from `develop` for GitFlow and
  from the configured primary branch for GitHub Flow or trunk-based development.
  Use the matching `publish` and `finish` subcommands, and use
  `tronador versions tag --publish` when creating and publishing a version tag.
- For destructive cleanup after a verified merge, use
  `tronador versions feature purge ... --allow-network`,
  `tronador versions hotfix purge ... --allow-network`, or
  `tronador versions release purge ... --allow-network`. Fail closed if the
  WayOfWork policy, merge evidence, authentication, or remote state is missing or
  contradictory; do not fall back to Make. For a GitFlow release merged into
  `support/*`, the release must also be back-integrated into `develop` before purge;
  otherwise Tronador intentionally refuses deletion. CI jobs must install the CLI first with
  `uses: cloudopsworks/install-tronador-cli@v1`.
- Run `tronador project version --generate --yes` only after verified GitHub-template
  or source-owner policy explicitly makes `_VERSION` writable. When authorized, the
  command only writes the guarded file; review, stage, and commit it through the normal
  feature-branch and pull-request flow. In downstream implementations `_VERSION` remains
  a protected template marker; marker presence or inherited prose never grants authority.

This repository is a **starter template** for Node.js services that use the Cloud Ops Works GitHub Actions and deployment conventions.
It is not an example application by itself; you are expected to copy it, rename it, and fill in the Cloud Ops Works configuration files for your target platform.

## What this template gives you

- A Node.js package skeleton in `package.json`
- Cloud Ops Works CI/CD configuration in `.cloudopsworks/`
- GitHub Actions workflows in `.github/workflows/`
- Deployment input samples for multiple targets under `.cloudopsworks/vars/`
- AWS API Gateway and Azure API Management sample definitions under `apifiles/`
- Deprecated Make compatibility wrappers for release/version operations

## Repository layout

```text
.
├── .cloudopsworks/
│   ├── _VERSION
│   ├── cloudopsworks-ci.yaml
│   ├── gitversion_gitflow.yaml
│   ├── gitversion_githubflow.yaml
│   └── vars/
├── .github/workflows/
├── apifiles/
├── Makefile
├── README-TEMPLATE.md
└── package.json
```

## Quick start

### 1. Create a repository from the template

Use GitHub's **Use this template** flow or copy the repository into a new repo.

After cloning your new repository locally:

```bash
git clone <your-new-repo-url>
cd <your-new-repo>
```

### 2. Bootstrap the package metadata

The Tronador CLI `project init` capability updates `package.json` using the current repository owner and folder name. Install Tronador CLI v0.5.0 or newer and GitHub CLI, then authenticate `gh` (`gh auth status` must succeed). The owner lookup uses GitHub, so network access must be explicit:

```bash
tronador project init --allow-network
```

What it does:

- sets `package.json.name` to `@<github-owner>/<repo-name>`
- sets `package.json.version` from GitVersion's `MajorMinorPatch`

### 3. Set the base application metadata

Review and update at least:

- `package.json`
- `README.md`
- `README-TEMPLATE.md` if you keep it in derived repos

At minimum, change:

- package name
- description
- scripts (`build`, `test`, `start`, etc.)
- dependencies/devDependencies

## How versioning works

This template now ships **two GitVersion presets**:

- `.cloudopsworks/gitversion_gitflow.yaml`
- `.cloudopsworks/gitversion_githubflow.yaml`

### Which one should you use?

Use **GitFlow** when your delivery process uses branches such as:

- `develop`
- `feature/*`
- `release/*`
- `hotfix/*`
- `support/*`

Use **GitHub Flow** when your delivery process is centered on:

- `main` / `master`
- short-lived feature branches
- pull requests
- optional `release/*` branches only

### Important note about the split config

This repository stores the two strategies as separate presets. If your downstream automation expects a single `gitversion.yaml`, copy the preset you want into the expected filename or update that automation to point to the desired preset explicitly.

Example:

```bash
cp .cloudopsworks/gitversion_gitflow.yaml .cloudopsworks/gitversion.yaml
```

or:

```bash
cp .cloudopsworks/gitversion_githubflow.yaml .cloudopsworks/gitversion.yaml
```

### Local version helper

Use the Tronador CLI directly; the root `Makefile` is retained only for compatibility:

```bash
tronador project version
```

This writes the computed version to `VERSION` and updates `package.json` without creating a git tag.

## Cloud Ops Works configuration

The main repository-level configuration lives in:

```text
.cloudopsworks/cloudopsworks-ci.yaml
```

This file controls:

- repository protection and reviewer configuration
- GitFlow enablement
- deployment environment mapping (`develop`, `test`, `release`, `prerelease`, `hotfix`, `support`)

### Key sections to review

#### `config`
Use this section to tune:

- branch protection
- required reviewers
- owners/reviewers
- contributor access
- GitFlow support

#### `cd`
Use this section to define how branches and tags map to environments such as:

- `dev`
- `uat`
- `prod`
- `demo`
- `hotfix`

## Environment input files

Template deployment inputs live in:

```text
.cloudopsworks/vars/
```

### Required starting point: `inputs-global.yaml`

Update this file first. It defines shared settings such as:

- `repository_owner`
- `frontend`
- Node version overrides
- Snyk / Semgrep / Trivy / SonarQube toggles
- JIRA integration
- Dependency Track
- preview environments
- observability
- target cloud and `cloud_type`

**Artifact packaging:** `zipGlobs` (files to include) and `excludeGlobs` (files
to omit) have moved out of `.cloudopsworks/cloudopsworks-ci.yaml`. If your
project needs additional patterns, set either key as a top-level list in
`.cloudopsworks/vars/inputs-global.yaml`. Each list is merged with the
[blueprint defaults](https://github.com/cloudopsworks/blueprints/blob/v5.10/artifacts/config/nodejs.yaml)
rather than replacing them. Omit both keys to use the defaults unchanged.

### Choose one deployment target file

Pick the file that matches the platform you will deploy to and fill it in:

- `inputs-BEANSTALK-ENV.yaml` for AWS Elastic Beanstalk
- `inputs-LAMBDA-ENV.yaml` for AWS Lambda
- `inputs-KUBERNETES-ENV.yaml` for Kubernetes/EKS/AKS/GKE-style deployments
- `inputs-CLOUDRUN.yaml` for Google Cloud Run
- `inputs-APPENGINE.yaml` for Google App Engine
- `inputs-LIB-ENV.yaml` for library-style packaging

Typical values you must replace include placeholders such as:

- `REGISTRY`
- `CLUSTER_NAME`
- `NAMESPACE`
- `AWS_REGION`
- `VERSIONS_BUCKET`
- `ORG_NAME`
- `REPO_OWNER`

## Deployment target guidance

### Kubernetes-style deployments

Use `inputs-KUBERNETES-ENV.yaml` when the application is containerized and deployed through Helm/Kubernetes.

Common fields:

- `container_registry`
- `cluster_name`
- `namespace`
- `helm_values_overrides`
- cloud-specific secret/identity sections under `aws`, `azure`, or `gcp`

### Lambda deployments

Use `inputs-LAMBDA-ENV.yaml` when the application is an AWS Lambda service.

Common fields:

- `versions_bucket`
- `container_registry` (if needed)
- `aws.region`
- `lambda.handler`
- `lambda.runtime`
- `lambda.environment.variables`
- optional schedules, VPC settings, tracing, and triggers

## API definitions

Sample API Gateway and Azure API Management OpenAPI files are stored in:

```text
apifiles/
```

AWS API Gateway examples:

- `sample-http.yaml`
- `sample-rest-custom-sqs.yaml`
- `sample-rest-lambda.yaml`
- `sample-rest-vpc-link.yaml`

For Azure API Management, [`azure/test.yaml`](apifiles/azure/test.yaml)
defines `GET /test`, and [`azure/status.json`](apifiles/azure/status.json)
defines an optional `GET /status` API. They use OpenAPI 3.0.1 and do not
contain AWS integration extensions.

If your service publishes APIs through the Cloud Ops Works gateway flow:

1. copy the closest sample
2. rename it for your service
3. replace the placeholder integrations and schema details
4. enable API deployment in `inputs-global.yaml` if needed

If your API specs live somewhere else, set:

```yaml
api_files_dir: "relative-path-to-apidefs"
```

## GitHub Actions in this template

The workflows under `.github/workflows/` provide the automation surface for:

- pull request builds
- main branch builds
- deploys
- security scanning
- automerge helpers
- environment cleanup/unlock
- JIRA integration
- slash-command flows

You usually do **not** edit all workflows immediately. Start by configuring the Cloud Ops Works input files; many workflow behaviors are driven from those files.

## Recommended onboarding sequence for a derived repository

1. Create a repo from this template.
2. Run `tronador project init --allow-network`.
3. Update `package.json` scripts and dependencies.
4. Choose your branching model and GitVersion preset.
5. Configure `.cloudopsworks/cloudopsworks-ci.yaml`.
6. Fill in `.cloudopsworks/vars/inputs-global.yaml`.
7. Fill in the target-specific `inputs-*.yaml` file you actually use.
8. Add or replace API specs in `apifiles/` if your service exposes APIs.
9. Update `README.md` to describe the real service.
10. Open the first PR and validate CI/CD behavior.

## Minimum checklist before first release

- [ ] `package.json` name, description, scripts, and dependencies are real
- [ ] one GitVersion strategy is selected for your automation
- [ ] `.cloudopsworks/cloudopsworks-ci.yaml` matches your repo rules
- [ ] placeholders in `.cloudopsworks/vars/*.yaml` are replaced
- [ ] unused deployment target files are either ignored or clearly left as templates
- [ ] `README.md` describes your actual service
- [ ] CI passes on a pull request

## Notes for maintainers of this template

When changing template behavior:

- keep `README-TEMPLATE.md` aligned with files that actually exist
- document any new required placeholders or bootstrap steps
- document changes to branching/versioning conventions
- call out whether downstream repos must copy, rename, or select new preset files manually

---

### Native Azure and DigitalOcean deployments

**Existing applications:** Azure's new federated deployments are opt-in. Set
the GitHub Actions configuration variable `AZURE_NATIVE_DEPLOYMENTS=true` at
repository or organization scope, not just on a GitHub Environment, so the
initial unprivileged job can select the Azure path. Select `cloud: azure` and
a supported target in `inputs-global.yaml`. Without the variable, legacy Azure
GHCR and client-secret registry publication keep their original credentials;
Azure application, API and preview deployment do not run. DigitalOcean uses
its native path when `cloud: digitalocean` is selected and does not use OIDC.
Close outstanding previews with their original provider, opt-in setting, state backend,
namespace and credentials before changing any of them. A template rollback does not remove a preview.

**Patch upgrade for existing native Azure repositories:** Before running the upgraded
workflows, change the common deployment caller's
`id-token: none` to `write` in `.github/workflows/main-build.yml` and, when
publishing preview images, in `.github/workflows/pr-build.yml`. GitHub permissions
apply to the entire job, not to a provider step. Leave this permission disabled for
AWS, GCP and DigitalOcean. Never grant it to the untrusted PR build job itself.
Recheck these permissions after each template upgrade.

For GCP deployment, destruction, and state unlock, set the GitHub Actions
secret `DEPLOY_GCP_CREDENTIALS` to the service account JSON. The workflows pass
it as the Blueprint input `gcp_credentials`; `GOOGLE_CREDENTIALS` is an
environment variable for tooling, not a GitHub secret name.

GCP image publication uses `BUILD_GCP_CREDENTIALS`. GCP preview deployment and
teardown pass `PREVIEW_GCP_CREDENTIALS` to Blueprint. The PR preview job also
uses `DEPLOY_GCP_CREDENTIALS` for its separate `GOOGLE_CREDENTIALS` environment
mapping; it does not replace the preview credential passed to Blueprint.

Custom callers of this template's reusable deployment or registry workflow must
pass `native_azure: true` and grant their Azure-only calling job
`permissions: {id-token: write}` **in addition to their other required
permissions**. Do not add this permission to shared AWS/GCP or PR-build jobs.

Set one `cloud` and `cloud_type` in `.cloudopsworks/vars/inputs-global.yaml`, then copy the matching catalog from the [upgrade mapping below](#step-2--identify-the-deployment-type-for-each-environment-file)
to `.cloudopsworks/vars/inputs-<environment>.yaml` and replace its placeholders.
Only the Kubernetes deployment catalog is shared across clouds. The existing deployment and
preview jobs call the provider-specific Blueprint actions alongside AWS and GCP. Terragrunt
uses Terraform/OpenTofu to manage only application resources; provision
the selected target and its registry/state dependencies first.

The Azure and DigitalOcean target files already identify the cloud: put the
target settings at the root under their workload key, without an outer
`azure` or `digitalocean` key. Use existing resource names where possible;
the examples show optional ID alternatives. In the shared Kubernetes and
preview inputs, put settings directly under `azure`, `digitalocean` or `gcp`.
These examples require Blueprint v5.10.117 or later. Template workflows follow the
`v5.10` tag for both the checkout action and the Blueprint code, so new patches
on that line take effect without another template upgrade.

For Kubernetes secrets, use [Azure Key Vault](https://external-secrets.io/latest/provider/azure-key-vault/)
on AKS or [Google Secret Manager](https://external-secrets.io/latest/provider/google-secrets-manager/)
on GKE with the External Secrets Operator. Use an existing store backed by
a workload identity, or configure a namespaced store with an existing
federated service account where supported. Explicit mappings in
`inputs-KUBERNETES-ENV.yaml` keep payloads out of Terraform plans and state.
Previews can reuse a platform-owned `ClusterSecretStore` scoped to trusted
preview namespaces and preview-only secrets.

- **Images:** AKS, DOKS, Azure Container Apps, Azure Web App in `image` mode, and
  DigitalOcean App Platform use the published image digest, never `latest`. DOKS needs
  DOCR image pull access in the target namespace (including ephemeral preview namespaces).
  App Platform uses the connected account's DOCR and runs a service or worker, not a Function.
- **ZIPs and static builds:** Set the top-level `artifact_path` in the environment
  file to the prebuilt ZIP or static directory relative to the checkout root. Azure Web App selects `webapp.artifact_mode: package`
  for a ready-to-run ZIP and an explicit Linux runtime; Functions ZIPs must include
  root-level `host.json`. Static builds need `index.html` and dedicated Storage/Spaces;
  DigitalOcean Spaces does not configure CDN, DNS, or routing.
- **Application APIs (AWS and Azure):** Enable `apis.enabled` in
  `.cloudopsworks/vars/inputs-global.yaml`. Both providers use the same
  [API list](.cloudopsworks/vars/apigw/apis-global.yaml) and environment
  files: [dev](.cloudopsworks/vars/apigw/apis-dev.yaml),
  [uat](.cloudopsworks/vars/apigw/apis-uat.yaml), and
  [prod](.cloudopsworks/vars/apigw/apis-prod.yaml). Add each `name` and
  `version` to the shared list. In every API-enabled environment, add a matching
  entry for each API under `apigw_definitions` for AWS or `azure_apim` for Azure.
  The deployment uses only the list for the selected cloud. Set each entry's
  `file_name` to a **stem relative to** the shared `api_files_dir`
  (default: `apifiles`), without a file extension. Keep AWS artifacts at the
  top of that directory (for example, `file_name: test` for
  `apifiles/test.yaml`). Azure reads specs from the checkout and can use
  `file_name: azure/test` for `apifiles/azure/test.yaml`.
  The commented `status/v1` examples show where to add a second API: enable it in
  the shared list and in the selected provider list for each API-enabled environment.
- **Provider settings:** AWS uses `mapping` and the existing AWS settings.
  For Azure, set `azure.resource_group` and `azure.api_management_name` once per
  environment to select an existing APIM service. Set optional defaults under
  `azure`: `service_url`, `subscription_required`, `required_product_ids`, and
  `policy_xml`. Set the same field directly on an `azure_apim` entry to replace
  its default for that API, including `subscription_required: false` or
  `required_product_ids: []`. Product IDs are read-only prerequisites. A
  default `policy_xml` is applied to each API separately, never to the service.
  Each API's `path` defaults to `name/version`; AWS `mapping` has no effect on
  it. Use a distinct route for each API/version. Adding a version does not
  create an APIM version set. The platform Terragrunt project owns the APIM
  service, global policies, products and product associations. If an application
  already manages a singleton Azure API, keep its existing configuration until the
  Terraform state handoff has been reviewed. The catalog uses the same backend
  and will not silently replace the old API.
- **Try the Azure samples in a test environment:** Fresh templates include
  [test.yaml](apifiles/azure/test.yaml) and [status.json](apifiles/azure/status.json).
  `tronador repos upgrade` preserves application-owned API files: in an existing
  repository, copy these two samples into `<api_files_dir>/azure/` yourself
  before enabling the demo. If the catalog files are missing too, copy
  `apis-global.yaml` and the desired `apis-<environment>.yaml` into
  `.cloudopsworks/vars/apigw/`. Do not overwrite production specs or singleton
  overlays. Select your existing APIM
  service by uncommenting the Azure catalog example in `apis-dev.yaml` (remove one
  leading `# ` from each example line). Leave the UAT/prod examples commented.
  Enable `status/v1` in both the shared list and
  the dev Azure list to publish both specs. Use an HTTPS `azure.service_url`
  that serves `/test` and `/status`, or temporarily set the following
  [mock-response policy](https://learn.microsoft.com/azure/api-management/mock-response-policy)
  under `azure:` to test both APIs without a backend:

  ```yaml
  policy_xml: |-
    <policies>
      <inbound>
        <base />
        <mock-response status-code="200" content-type="application/json" />
      </inbound>
      <backend><base /></backend>
      <outbound><base /></outbound>
      <on-error><base /></on-error>
    </policies>
  ```

  Use your gateway hostname to request `GET /test-apis/api/2.0/test`
  and `GET /status/v1/status`. Send your `Ocp-Apim-Subscription-Key` header
  when the API requires a key. To test an override, place `subscription_required: false`
  or a different `policy_xml` on the `status/v1` entry; the test API still
  inherits the shared settings. Remove the mock policy before configuring
  a real backend.
- **Previews:** Set `preview.enabled: true` and `preview.kubernetes: true` and
  configure `preview/inputs.yaml` and `preview/values.yaml` for the existing AKS
  or DOKS cluster. Previews use a PR-specific namespace and state. Do not enable
  native blue/green on these targets.
- **Unsupported on DigitalOcean:** Functions, API Gateway policies (including
  `apis.enabled: true`), and device testing. Do not select these routes.

**Environment credentials and state:** Use the protected GitHub deployment environment,
not committed inputs. In Azure, configure OIDC federation with `AZURE_CLIENT_ID`,
`AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, optional `AZURE_RESOURCE_GROUP`, and
`AZURE_REGISTRY_CLIENT_ID` for image publication. In DigitalOcean, use scoped
`DIGITALOCEAN_TOKEN` and (for DOCR publishing) `DIGITALOCEAN_REGISTRY_TOKEN`.
Set separately scoped `DO_STATE_ACCESS_KEY_ID`/`DO_STATE_SECRET_ACCESS_KEY` and,
only for Spaces uploads, `SPACES_ACCESS_KEY_ID`/`SPACES_SECRET_ACCESS_KEY`.

Set `DEPLOYMENT_STATE_CONF` in the same environment, without secrets:

```json
{"type":"azurerm","resource_group_name":"state-rg","storage_account_name":"examplestate","container_name":"tfstate"}
```

Or for DigitalOcean:

```json
{"type":"spaces","region":"nyc3","bucket":"example-dedicated-state"}
```

## Upgrading from the Template

Repositories derived from this template stay in sync with upstream releases using the
`tronador repos` command set. An agent asked to "upgrade", "update from template",
"sync with template", "apply template changes", or "bump template version" should use
these commands — never fetch or apply template changes manually.

### Available upgrade commands

| Command | When to use |
|---|---|
| `tronador repos upgrade` | **Default — patch upgrade.** Pulls the latest patch within the **same minor version** (e.g. `v5.9.21 → v5.9.22`). No breaking changes. Use for routine maintenance. |
| `tronador repos upgrade major` | Pulls the latest release within the **same major version** (e.g. `v5.9.x → v5.10.y`). May include workflow-level changes. |
| `tronador repos upgrade master` | Pulls from the template's `master` branch tip. Use only when explicitly asked to track the latest unreleased template state. |
| `tronador repos upgrade develop` | Pulls from the template's `develop` branch. Use only for pre-release or preview upgrades. |
| `tronador repos available` | Lists the latest available patch and major versions without modifying anything. Run this first to see what is available. |

### Upgrade workflow for agents

1. Run `tronador repos available` to see the current and latest available versions.
2. Choose the appropriate command (default: `tronador repos upgrade` for a routine patch upgrade).
3. Review the diff — the upgrade overwrites `.github/workflows/` and selected `.cloudopsworks/` metadata; application source files are never touched.
4. Commit the result with: `chore: upgrade from <template-name> <old-version> → <new-version> +semver: patch`
5. Use `/cw-release` to create and merge the hotfix PR (see [Release Workflow — use `cw-release`](#release-workflow--use-cw-release)).

> **Note:** `Makefile`, `.github/`, `.cloudopsworks/labeler.yml`,
> and `.cloudopsworks/LICENSE` are owned by the template and will be overwritten on every upgrade.
> Do not edit these files manually in derived repositories.

---

## AI-assisted upgrade of `.cloudopsworks/vars` configuration files

This section is a machine-readable protocol for AI agents performing a seamless, non-destructive upgrade of all configuration files under `.cloudopsworks/vars/` when a new template version is released. Follow the steps below in order.

### Upgrade overview

The template version locked into this repository is recorded in `.cloudopsworks/_VERSION`. The canonical upstream source is the GitHub repository `cloudopsworks/node-app-template`, pinned to the tag that matches the content of `_VERSION`.

An upgrade merges new keys, updated comments, and structural changes from the upstream template into local files **without overwriting values the operator has already set**.

---

### Step 1 — determine current and target versions

1. Read `.cloudopsworks/_VERSION` to get the **current locked version** (e.g., `v1.4.15`).
2. The **target version** is either supplied by the operator or is the latest release tag on `cloudopsworks/node-app-template`.
3. Fetch any upstream file from GitHub using the pattern:
   ```
   https://raw.githubusercontent.com/cloudopsworks/node-app-template/<version>/<path>
   ```
   Example:
   ```
   https://raw.githubusercontent.com/cloudopsworks/node-app-template/v1.4.15/.cloudopsworks/vars/inputs-global.yaml
   ```

---

### Step 2 — identify the deployment type for each environment file

Each `inputs-<name>.yaml` file under `.cloudopsworks/vars/` maps to a specific upstream template. Determine the type using the following priority order:

**Priority 1 — `Agents:` header comment**

If the file contains an `# Agents:` line in its header block, read `cloud` and `cloud_type` directly from it:

```yaml
# Agents: cloud=aws ; cloud_type=lambda
```

Multiple valid combinations may be listed separated by `|`:

```yaml
# Agents: cloud=aws|gcp|azure|digitalocean ; cloud_type=kubernetes
```

**Priority 2 — fallback to `inputs-global.yaml`**

If no `# Agents:` line is present, read the active `cloud` and `cloud_type` values from `.cloudopsworks/vars/inputs-global.yaml` and apply the mapping table below.

**`cloud` / `cloud_type` → upstream template file:**

| `cloud`                  | `cloud_type`                   | Upstream template file         |
|--------------------------|--------------------------------|--------------------------------|
| `aws`                    | `eks` or `kubernetes`          | `inputs-KUBERNETES-ENV.yaml`   |
| `azure`                  | `aks` or `kubernetes`          | `inputs-KUBERNETES-ENV.yaml`   |
| `gcp`                    | `gke` or `kubernetes`          | `inputs-KUBERNETES-ENV.yaml`   |
| `aws`                    | `lambda`                       | `inputs-LAMBDA-ENV.yaml`       |
| `aws`                    | `beanstalk`                    | `inputs-BEANSTALK-ENV.yaml`    |
| `gcp`                    | `appengine`                    | `inputs-APPENGINE.yaml`        |
| `gcp`                    | `cloudrun`                     | `inputs-CLOUDRUN.yaml`         |
| `aws` / `gcp` / `azure`  | `none` or library mode         | `inputs-LIB-ENV.yaml`          |
| `digitalocean` | `doks` or `kubernetes` | `inputs-KUBERNETES-ENV.yaml` |
| `azure` | `webapp` | `inputs-AZURE-WEBAPP-ENV.yaml` |
| `azure` | `function` | `inputs-AZURE-FUNCTION-ENV.yaml` |
| `azure` | `containerapp` | `inputs-AZURE-CONTAINERAPP-ENV.yaml` |
| `azure` | `static` | `inputs-AZURE-STATIC-ENV.yaml` |
| `digitalocean` | `appplatform` | `inputs-DIGITALOCEAN-APPPLATFORM-ENV.yaml` |
| `digitalocean` | `static` | `inputs-DIGITALOCEAN-STATIC-ENV.yaml` |

`inputs-global.yaml` always maps to the upstream `inputs-global.yaml` regardless of cloud type.

---

### Step 3 — upgrade deployment target files

The deployment target files identified by the Step 2 mapping table — such as `inputs-KUBERNETES-ENV.yaml`, `inputs-LAMBDA-ENV.yaml`, `inputs-BEANSTALK-ENV.yaml`, `inputs-APPENGINE.yaml`, `inputs-CLOUDRUN.yaml`, `inputs-LIB-ENV.yaml`, and mobile equivalents such as `inputs-ANDROID-ENV.yaml` and `inputs-XCODE-ENV.yaml` — are **scaffolding templates**. They provide placeholder structures and documented examples, not finalized operator configuration.

**Do not merge these files. Overwrite them.**

Upgrade procedure for each deployment target file:

1. **Before overwriting** — inspect the local file and record any operator-configured values (keys that have been uncommented and set to non-placeholder values).
2. **Replace the file** — overwrite the local file entirely with the upstream template version.
3. **Re-apply operator values** — after overwriting, set each previously recorded operator-configured value at its corresponding key in the new file.
4. **Copy in absent files** — if a deployment target file is present in the upstream template but absent locally, copy it in from the upstream template as a new file.

---

### Step 4 — merge `inputs-global.yaml`

`inputs-global.yaml` requires special handling because it contains mandatory operator identity fields alongside a large body of optional commented-out sections.

Merge procedure:

1. **Retain the four mandatory identity fields** verbatim at the top of the file:
   ```yaml
   organization_name: "..."
   organization_unit: "..."
   environment_name: "..."
   repository_owner: "..."
   ```
2. **Retain `cloud` and `cloud_type`** exactly as the operator set them.
3. **For every optional commented-out section** in the upstream template, check the local file:
   - If the operator **has uncommented and configured it** — keep the operator's values; update only surrounding comment text if it changed upstream.
   - If the section **is still fully commented out locally** — replace the entire commented block with the upstream version, capturing any new fields or updated documentation within it.
4. **Append new optional sections** that appear in the upstream template but are entirely absent locally, in fully commented-out form, preserving their upstream position and comments.

---

### Step 5 — upgrade subdirectory files

Apply the merge rules from Step 4 to every file in the following subdirectories, matching each local file to its corresponding upstream file at the same relative path:

- `.cloudopsworks/vars/preview/inputs.yaml`
- `.cloudopsworks/vars/preview/values.yaml`
- `.cloudopsworks/vars/apigw/apis-global.yaml`
- `.cloudopsworks/vars/apigw/apis-dev.yaml`
- `.cloudopsworks/vars/apigw/apis-uat.yaml`
- `.cloudopsworks/vars/apigw/apis-prod.yaml`
- `.cloudopsworks/vars/helm/values-dev.yaml`
- `.cloudopsworks/vars/helm/values-uat.yaml`
- `.cloudopsworks/vars/helm/values-prod.yaml`

---

### Step 6 — verify the protected `_VERSION` marker

Do not write `.cloudopsworks/_VERSION` during a manual downstream merge. It is a protected template-generation marker and may change only through the repository's verified, authorized template-upgrade owner (for example `tronador repos upgrade`). After all merges are verified, confirm the authorized upgrade recorded the expected template version; otherwise leave the marker unchanged and report the mismatch.

---

### Upgrade invariants

An agent performing this upgrade must **never**:

- Overwrite a field the operator has explicitly set to a non-placeholder value.
- Remove a commented-out operator value without first reporting it.
- Change the YAML structure of any active (uncommented) operator section.
- Alter a file's opening description comment (`# This file contains...`) unless the upstream version changed it.
- Modify `.cloudopsworks/cloudopsworks-ci.yaml`, `gitversion_*.yaml`, or any file under `.github/workflows/` as part of a vars upgrade — those follow their own upgrade path.
- Hand-edit or stage `_VERSION`; only the verified, authorized template-upgrade owner may change it after the file merges are complete.

---

### Conflict resolution

When a merge cannot be resolved automatically (for example, the upstream template restructured a section that the operator has customized):

1. Emit a diff showing both the upstream template block and the local operator block side by side.
2. Pause and present the conflict to the operator, asking which version to keep or whether a manual merge is needed.
3. Never silently choose one side.

---

## Release Workflow — use `cw-release`

All releases **must** be performed using the `cw-release` skill from the CloudOps Works skill set. Do **not** create release branches, hotfix branches, version tags, or release PRs manually — the skill owns the full GitFlow-aware release lifecycle for this repository.

**Template source only:** When GitHub confirms the repository is the canonical
`cloudopsworks/node-app-template` template and `.cloudopsworks/gitversion.yaml`
is absent from the checkout, index and primary branch, release the template from
a feature branch based on `master`, using GitVersion defaults. Do not install a
preset just to release the template. For a patch, the branch calculation and
Tronador marker/tag previews must agree on the next patch after the last stable
release. After the PR merges, operator publication is permitted only if repository
Actions are disabled, no effective rules require checks, and no CI publisher owns
the release. If any condition changes, recheck release ownership before tagging.

This exception does not apply to generated applications or forks: select the
appropriate GitVersion preset there. It does not change their CI or their
`_VERSION` upgrade marker.

### When to invoke `cw-release`

Use it whenever you are asked to:
- Release, ship, or publish a new version (patch, minor, or major)
- Create a hotfix or patch release
- Create a release branch or feature-merge PR
- Tag and publish a version

### How to run it

In Claude Code (CLI, IDE extension, or web):

```
/cw-release
```

### What the skill does

1. Verifies the active GitVersion flow, or the canonical template-source exception above.
2. Reads the repo-local release policy from `.cloudopsworks/cloudopsworks-ci.yaml`.
3. Drives the shared `tronador` CLI / `gh` release path end-to-end.
4. Creates the correct branch, PR, tag, and GitHub Release in the right sequence.

> **Do not** run `git tag`, `gh release create`, or the legacy Make release target directly. Always let `cw-release` orchestrate these steps to keep version history and CI consistent.

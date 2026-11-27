# VeQMS staging

This is a separate copy of VeQMS for a staging build in Azure, with Adobe Sign and SharePoint as placeholders (mock mode). It does not touch the original repository, `VSKD-people/eQMS`.

## Where this copy came from

| | |
| --- | --- |
| Source repository | `VSKD-people/eQMS` (not changed) |
| Source branch | `claude/optimistic-babbage-noswyj` at `16f0900` (the full platform: API, web app, Bicep) |
| Staging change | Commit `c94f5f4` from the same branch, which was reverted there and is applied here |
| Git history | Not copied. This repository starts fresh |

`main` in the source repository has only the prototype and an early platform start, so this copy is based on the branch above.

## What the staging change does

- New Bicep parameter `deploymentStage` (`staging` or `production`, default `production`), passed to the apps as `VEQMS_STAGE`.
- With `VEQMS_STAGE=staging`, the API starts with Adobe Sign and SharePoint in mock mode. Production still refuses to start unless both are live. Both stages need real Entra ID sign-in.
- The web app shows a staging banner.
- The SharePoint job and the hash check skip themselves while SharePoint is in mock mode.
- Mock SharePoint keeps its files in the API container at `/data/storage`. These are lost when the container restarts, so treat them as throwaway.
- `platform/infra/main.parameters.staging.example.json` holds the staging settings with placeholders. Filled-in parameter files are git-ignored.
- The `Platform deploy` workflow asks for `staging` or `production` and now also updates the `veqms-anchor` and `veqms-sharepoint` jobs.

## Checks run on this copy (27 November 2026)

| Check | Result |
| --- | --- |
| `npm run typecheck` (all workspaces) | Passed |
| Domain unit tests | 16 of 16 |
| Database invariant tests (PostgreSQL 16) | All hold |
| Migrate twice, then seed | Second run a no-op; seed loaded |
| API config stages test | 10 of 10 |
| API flow test | 129 of 129 |
| Adobe Sign webhook route test | 12 of 12 |
| `bicep build` and `bicep lint` (Bicep 0.49.2) | Clean; staging parameters match the template |

Not run: anything in Azure, the Docker build, and the browser end-to-end tests.

## Before you push

- `.github/workflows/deploy-veqms.yml` deploys the old prototype to Azure Static Web Apps. It fails on every push to `main` until its secret is set. Disable it in the Actions tab, or delete it if staging doesn't need the prototype.
- Run a secret scan over the new repository before committing any real IDs.
- Fixes made here must be copied to the original repository by hand, and the other way round.

Next steps are in the VeQMS staging setup guide and `platform/docs/05-deployment-azure.md`.

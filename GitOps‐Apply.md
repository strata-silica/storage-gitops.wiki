# GitOps apply flow

**English** · [简体中文](GitOps-Apply-zh-CN)

The authoritative document lives in the repository: [docs/gitops-apply.md](https://github.com/strata-silica/storage-gitops/blob/main/docs/gitops-apply.md). This page is a quick overview and a guide to finding run records.

## Overview

```text
PR → main → validate.yml (build + attestation)
tag vX.Y.Z → version.yml (promote → cold-storage → deliver)
          → customer-reconcile.yml (plan → image admission → each writer)
          → ceph-static-release.yml / storage-static-release.yml (protected Environment + SSA)
          → customer-status.yml (read-only check every 6 hours)
```

## Where to find results

| Question | Look at |
| --- | --- |
| Was a version released? | [Releases](https://github.com/strata-silica/storage-gitops/releases) |
| Did a delivery finish? | [customer-reconcile runs](https://github.com/strata-silica/storage-gitops/actions/workflows/customer-reconcile.yml) |
| Are workloads ready now? | [customer-status runs](https://github.com/strata-silica/storage-gitops/actions/workflows/customer-status.yml) |
| Past reconcile summaries | the monthly reconcile journals in this Wiki |
| Questions about a result | [Discussions](https://github.com/strata-silica/storage-gitops/discussions) |

An installation receipt is not health, and health is not working application behavior. Each is recorded separately.

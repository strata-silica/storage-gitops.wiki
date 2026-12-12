# Release and health · 发布与运行状态

[Releases](https://github.com/strata-silica/storage-gitops/releases) · [Attestations](https://github.com/strata-silica/storage-gitops/attestations) · [Customer installation](https://github.com/strata-silica/storage-gitops/actions/workflows/customer-reconcile.yml) · [Runtime status](https://github.com/strata-silica/storage-gitops/actions/workflows/customer-status.yml)

A release identifies a verified build. An installation receipt identifies an applied customer bundle. A readiness report describes workloads at the observation time. Fresh functional tests exercise application behavior.

版本对应构建产物，安装回执对应客户实际部署的组件摘要。巡检反映观测时的工作负载状态，功能验收需要独立实测。

## RE8CH

[Six historical Redis and ComfyUI attempts](https://github.com/strata-silica/storage-gitops/issues/126#issuecomment-7660712174) include successful grant revocation and cleanup. Three GPU attempts failed verification. The final run measured a decrease from 106 MiB to zero in PyTorch reserved memory. These results apply only to those runs.

[Public customer register](https://github.com/strata-silica/storage-gitops/blob/main/customers/deployments.json) · [Discussions](https://github.com/strata-silica/storage-gitops/discussions)

Do not post credentials, endpoints, tenant payloads or raw logs here.

## v1.2.1 · RE8CH

[Build](https://github.com/strata-silica/storage-gitops/actions/runs/49036546072) · [Release](https://github.com/strata-silica/storage-gitops/releases/tag/v1.2.1) · [Installation](https://github.com/strata-silica/storage-gitops/actions/runs/49036698862) · [Ceph observation](https://github.com/strata-silica/storage-gitops/issues/133)

Six customer components completed reconciliation of their approved versions. Five passed the next readiness check. Ceph reported a warning on independent readback. The CLI package was verified separately.

六项组件均完成已批准版本的部署核对。后续巡检中五项就绪，Ceph 独立回读有告警。CLI 安装包已单独验证。

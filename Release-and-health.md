# Release and health · 发布与运行状态

[Releases](https://github.com/strata-silica/storage-gitops/releases) · [Attestations](https://github.com/strata-silica/storage-gitops/attestations) · [Customer installation](https://github.com/strata-silica/storage-gitops/actions/workflows/customer-reconcile.yml) · [Runtime status](https://github.com/strata-silica/storage-gitops/actions/workflows/customer-status.yml)

A release identifies a verified build. An installation receipt identifies an applied customer bundle. A readiness report describes workloads at the observation time. Fresh functional tests exercise application behavior.

版本对应构建产物，安装回执对应客户实际部署的组件摘要。巡检反映观测时的工作负载状态，功能验收需要独立实测。

## RE8CH

[Six historical Redis and ComfyUI attempts](https://github.com/strata-silica/storage-gitops/issues/126#issuecomment-7660712174) include successful grant revocation and cleanup. Three GPU attempts failed verification. The final run measured a decrease from 106 MiB to zero in PyTorch reserved memory. These results apply only to those runs.

[Public customer register](https://github.com/strata-silica/storage-gitops/blob/main/customers/deployments.json) · [Discussions](https://github.com/strata-silica/storage-gitops/discussions)

Do not post credentials, endpoints, tenant payloads or raw logs here.

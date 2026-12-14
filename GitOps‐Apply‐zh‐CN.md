# GitOps apply 流程

[English](GitOps-Apply) · **简体中文**

权威文档在仓库中：[docs/gitops-apply.zh.md](https://github.com/strata-silica/storage-gitops/blob/main/docs/gitops-apply.zh.md)。本页只给速览和查找运行记录的方法。

## 速览

```text
PR → main → validate.yml（构建 + attestation）
tag vX.Y.Z → version.yml（promote → cold-storage → deliver）
          → customer-reconcile.yml（plan → 镜像准入 → 逐个写入者）
          → ceph-static-release.yml / storage-static-release.yml（受保护 Environment + SSA）
          → customer-status.yml（只读巡检，每 6 小时）
```

## 去哪里看结果

| 想知道 | 看哪里 |
| --- | --- |
| 某个版本有没有发布 | [Releases](https://github.com/strata-silica/storage-gitops/releases) |
| 某次投递是否完成 | [customer-reconcile 运行](https://github.com/strata-silica/storage-gitops/actions/workflows/customer-reconcile.yml) |
| 当前工作负载是否就绪 | [customer-status 运行](https://github.com/strata-silica/storage-gitops/actions/workflows/customer-status.yml) |
| 历次 reconcile 摘要 | 本 Wiki 的月度 reconcile 日志 |
| 对结果有疑问 | [Discussions](https://github.com/strata-silica/storage-gitops/discussions) |

安装回执不等于健康，健康不等于业务可用。三者分别记录。

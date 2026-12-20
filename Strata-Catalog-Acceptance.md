# Strata Silica 服务目录与文件验收

[Discussion #199](https://github.com/strata-silica/storage-gitops/discussions/199) · [Issue #148](https://github.com/strata-silica/storage-gitops/issues/148) · [Storage GitOps Observations](https://github.com/orgs/strata-silica/projects/1)

2026-12-20，BiziOps Catalog 的 Strata Silica 组织页回读到 7 项已公开服务。下表链接均为公开计量配置，每项 v1 按一次 operation 收取 1 Credit。未做实际扣款。客户使用前还需资源授权和交付验证。

| 服务 | 计量项 | 验收目标 |
|---|---|---|
| [块存储](https://catalog.re8ch.com/#bifurcate/49ba7807-05db-4111-b1ff-16b423eb5d20) | `app.strata.rbd.operation` | 隔离 PVC 写入、重挂及摘要核对 |
| [共享文件存储](https://catalog.re8ch.com/#bifurcate/43a26a84-c989-4aec-a283-bc713a4b64fe) | `app.strata.cephfs.operation` | 跨客户端读写、权限隔离及快照恢复 |
| [对象存储](https://catalog.re8ch.com/#bifurcate/9c984c55-334c-4cfe-8d74-1d6077f63081) | `app.strata.s3.operation` | 恢复就绪端点，分片上传、读取、摘要、跨租户拒绝 |
| [镜像仓库](https://catalog.re8ch.com/#bifurcate/1460956a-0cdc-4beb-a9f6-eca3216fb870) | `app.strata.oci.operation` | 真实调用者推送、按摘要拉取、撤权后拒绝 |
| [外部存储挂载](https://catalog.re8ch.com/#bifurcate/0fad8c80-73ef-45e5-ae3c-bc7a9d9d890c) | `app.strata.rclone.operation` | 分后端挂载、读写、卸载与授权撤回 |
| [云盘网关](https://catalog.re8ch.com/#bifurcate/7d68b527-4243-4b9a-9794-22578719d726) | `app.strata.disk.operation` | 验证单次传输链接、过期拒绝和审计 |
| [快照与恢复](https://catalog.re8ch.com/#bifurcate/b3d2388e-ba5d-4a08-b61c-4e53db6ec278) | `app.strata.recovery.operation` | 待确认独立销售范围，核实校验和、实际数据损失窗口及恢复时间 |

## 如何复验

- **对象存储**　使用租户专属测试桶和唯一前缀，上传合成文件，按对象键下载并比较 SHA-256。再覆盖为不同长度的内容，读回后清除本次测试对象并确认不存在。参见[原生文件验收](https://github.com/strata-silica/storage-gitops/blob/8683ed5d08e393735d667519e82c23ab01ec431e/operations/interfaces/hotcheck.py#L143-L208)。
- **静态文件**　上传唯一命名的普通文件，从消费者地址下载并比较 SHA-256。另行验证未授权访问和清理。Harbor 的 OCI 配置对象单独记录。
- **新磁盘**　申请独立的 RBD 卷，确认绑定后挂载，写入合成文件并同步。使用第二个只读挂载重新计算 SHA-256。记录释放后的实际保留状态，申请到期不等同于数据删除。
- **仓库**　[Harbor 验收运行](https://github.com/strata-silica/storage-gitops/actions/runs/50570992550) 已通过，涵盖 OCI 配置和清单推拉、字节校验、匿名拒绝、漏洞报告、SBOM 和签名。测试制品留存。详见[工作流回执](https://github.com/strata-silica/storage-gitops/actions/runs/50570992550/artifacts/17343064047)。

最新实测和未通过项记录在 [#148](https://github.com/strata-silica/storage-gitops/issues/148)。仅分享合成数据摘要和脱敏结论。

## 2026-12-20 客户实测

[Harbor 回执](https://github.com/strata-silica/storage-gitops/actions/runs/50570992550)覆盖 133 字节 OCI 配置及清单。下方合成文本已通过 Wiki Git 静态下载、[云盘 HTTP](https://github.com/strata-silica/storage-gitops/issues/148#issuecomment-7886633690) 和 [Rclone](https://github.com/strata-silica/storage-gitops/issues/148#issuecomment-7886583779) 读回校验。云盘测试副本已清理，静态样本保留。

[平台修复](https://github.com/re8ch/service-backend/pull/5474)上线后，原失败申请已释放。新申请的 1 GiB PVC 已由首个消费者触发分配，卷已绑定，申请状态 Ready。独立的主机侧机械盘卷已完成写入、卸载、重挂和摘要比对。租户 Job 和 Deployment 均已创建 Pod，但私有仓库缺少只读拉取绑定，容器未启动。卷内写入、只读重挂和恢复仍待验收。[S3 部署](https://github.com/strata-silica/storage-gitops/actions/runs/50624000594) 缺少目标绑定，尚无成功上传或恢复证据。

## 跨存储复验样本

[下载合成文本](https://raw.githubusercontent.com/wiki/strata-silica/storage-gitops/fixtures/strata-148-v1.txt) · 48128 字节 · SHA-256 `7a547a4c764a84f08cf8193500f6bcfd1622cad041bf8c4636270cc58837e654`

可用同一文件比较 Git、静态文件、对象存储和新磁盘的读回结果。此样本托管在 Wiki Git，不代表其他存储路径已通过。


## 协议与证据

[离线验收工具](https://github.com/strata-silica/storage-gitops/pull/210) 分开检查 S3、OCI、CephFS、Rclone 的签封记录、CSI 实验室恢复报告及 HTTP PUT/GET 定义。云盘 HTTP 实测另见上方客户记录。缺少真实消费者回执时，保留待验状态。尚未确认 WebDAV 实现。

[分层盘点](https://github.com/strata-silica/storage-gitops/issues/207)按物理来源去重，避免把池、卷与文件系统重复累计。可重建缓存优先放机械盘，启动盘、关键恢复数据和唯一备份单独保护。

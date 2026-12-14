# storage-gitops Wiki

[English](Home) · **简体中文**

本 Wiki 是 Storage GitOps 的运行叙事层：reconcile 日志、发布与健康记录、经过脱敏的运行观察。期望状态、合同和授权留在仓库里，当前遥测留在可观测系统里。

## 页面

- [GitOps apply 流程](GitOps-Apply-zh-CN)：一次变更如何到达客户集群
- [发布与运行状态](Release-and-health)
- [运行上下文](Runtime-Context)
- [如何使用 Discussions](Discussions-Guide-zh-CN)
- GitOps reconcile 日志：[2026-12](GitOps-Reconcile-Journal-2026-12) · [2026-11](GitOps-Reconcile-Journal-2026-11)

## 约定

- 常规成功的 reconcile 由自动化按月写入日志页，请勿手动编辑。
- 失败以 Issue 跟踪，并出现在运营 Project 中。
- Git 是期望状态权威，Kubernetes 是运行状态权威。
- 不要在 Wiki 中粘贴凭据、端点、租户负载或原始日志。

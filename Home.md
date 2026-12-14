# storage-gitops Wiki

**English** · [简体中文](Home-zh-CN)

This Wiki is the narrative layer for Storage GitOps: reconcile journals, release and health notes, and sanitized runtime observations. Desired state, contracts and authority stay in the repository; current telemetry stays in the observability backend.

## Pages

- [GitOps apply flow](GitOps-Apply): how a change reaches a customer cluster
- [Release and health](Release-and-health)
- [Runtime context](Runtime-Context)
- [Using Discussions](Discussions-Guide)
- GitOps reconcile journal: [2026-12](GitOps-Reconcile-Journal-2026-12) · [2026-11](GitOps-Reconcile-Journal-2026-11)

## Conventions

- Routine successful reconciles are recorded in monthly journal pages by automation. Do not edit them by hand.
- Failures are tracked as Issues and surfaced in the operations Project.
- Git and Kubernetes remain the desired-state and runtime authorities.
- Never paste credentials, endpoints, tenant payloads or raw logs here.

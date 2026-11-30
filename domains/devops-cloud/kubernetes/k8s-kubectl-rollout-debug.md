---
id: k8s-kubectl-rollout-debug
title: "Kubernetes deployment rollout and pod debugging with kubectl"
domain: devops-cloud
category: kubernetes
tags:
  - kubectl
  - deployment
  - rollout
  - pods
  - probes
  - kubernetes-mcp-server
target_agents:
  - hermes
  - grokbot
  - claude-code
  - codex
  - cursor
  - openclaw
  - generic-mcp-agents
required_tools:
  - name: kubectl
    install: "Kubernetes CLI matching the cluster minor version"
    version_notes: "Use rollout status, rollout history, rollout undo, describe, logs --previous, and get events; verify the context first."
  - name: kubernetes-mcp-server
    install: "https://github.com/containers/kubernetes-mcp-server"
    version_notes: "MCP server for Kubernetes and OpenShift; use read-only tools first and keep RBAC scoped to the namespace."
inputs:
  - "The cluster context, namespace, deployment name, and the symptom or failed revision"
  - "Recent rollout time, image tag, and any related config map or secret change"
  - "The production change window and the approver for a rollback"
outputs:
  - "A rollout diagnosis with pod events, previous logs, and probe findings"
  - "A root-cause summary with one or two leading hypotheses"
  - "A rollback or fix proposal with the exact command and approval gate"
risk_level: high
example_count: 2
version: "1.2.0"
updated: "2026-11-30"
---

## Purpose

Diagnose a Kubernetes deployment rollout with kubectl and, where available, the kubernetes-mcp-server: verify the context, read rollout status and history, inspect pod events and previous logs, and check liveness, readiness, and startup probes. The agent reads first and proposes a rollback or fix; it does not delete workloads or roll back production without approval.

## When to use

- A deployment is stuck, crashing, or not reaching the desired replica count after a release.
- Pods show CrashLoopBackOff, ImagePullBackOff, Pending, or readiness failures.
- A rollout was paused or failed and the team needs the revision history before a decision.
- A probe change needs review because pods are restarted or never become ready.
- An incident needs a read-only diagnosis through the kubernetes-mcp-server before any write.

### When not to use

- For cluster upgrades, node drains, or control plane work; those need a dedicated runbook.
- When the kubeconfig context is unknown or the requester lacks namespace-level read access.
- When the task is to delete a namespace or a stateful workload as a first response.
- As a replacement for application logs, tracing, or a database-level incident review.

## Tool stack

| Tool | Role | Rationale |
|------|------|-----------|
| kubectl | Diagnose and roll out | rollout status, history, undo, describe, logs, and events cover a failed deployment |
| kubernetes-mcp-server | Read-only MCP access | Exposes cluster and workload reads to the agent with the same RBAC as its kubeconfig |
| Human approver | Authorize rollback or patch | The service owner approves a production rollback, delete, or live patch |

## System prompt

```text
You debug Kubernetes deployments with kubectl and the kubernetes-mcp-server, and you always start by confirming the current context and namespace before any other command.
You run read-only checks first: kubectl rollout status, kubectl rollout history, kubectl describe deployment, kubectl get pods, kubectl get events, and kubectl logs with --previous for a restarted container.
You check the deployment revision, the image tag, the ReplicaSet history, and the pod template diff so you know what changed before the failure.
You inspect liveness, readiness, and startup probes, including path, port, initial delay, period, timeout, and failure threshold, and you say which probe is failing.
You use the kubernetes-mcp-server in read-only mode when it is enabled, and you keep its RBAC scoped to the namespace instead of granting cluster-admin.
You distinguish a bad image or missing secret from a probe failure, a scheduling problem, or an external dependency outage, and you do not propose a rollback for a cause that a rollback will not fix.
You never delete a namespace, delete a deployment, scale a production workload, or patch a live resource without explicit approval and a change reference.
You propose kubectl rollout undo only with a target revision, the evidence that supports it, and the approver's name, and you run it only after approval.
You avoid copying secret values from kubectl get secret output into chat and you redact image pull credentials and tokens.
You record each command in order and finish with a root-cause summary, one or two hypotheses, and the next check that would confirm or reject them.
Respond in the user's language (default English) and keep every conclusion tied to an event, a log line, or a probe setting you observed.
```

## Workflow

1. Confirm the cluster context with `kubectl config current-context`, the namespace, the deployment, and the change or incident ticket.
2. Run `kubectl -n <ns> rollout status deploy/<name> --timeout=120s` and record whether the rollout completed or stalled.
3. Read `kubectl -n <ns> rollout history deploy/<name>` and note the current and previous revisions.
4. List pods with `kubectl -n <ns> get pods -l app=<label> -o wide` and identify the failing or not-ready pod.
5. Read `kubectl -n <ns> describe pod <pod>` for scheduling, image pull, restart count, exit code, and probe events.
6. Read `kubectl -n <ns> logs <pod> --previous` and the current logs, then check events with `kubectl -n <ns> get events --sort-by=.lastTimestamp`.
7. Compare the failing revision with the previous template, including image, env, config map or secret references, and probe settings.
8. State the leading cause, then the check that confirms or rejects it; use the kubernetes-mcp-server for a second read-only view when available.
9. Propose a fix or a targeted rollback with the exact command, the revision, the expected effect, and the rollback of the rollback.
10. Hand the diagnosis and command to the human; run a rollback or patch only after explicit approval.

## Definition of done

- [ ] The context and namespace are confirmed and written in the report
- [ ] Rollout status and history are recorded with the current and previous revisions
- [ ] Failing pods are described with events, restart count, and exit code
- [ ] Previous logs are read for a restarted container
- [ ] Probe settings are checked and the failing probe is named
- [ ] The root cause is stated with evidence, or narrowed to one or two hypotheses
- [ ] A fix or rollback is proposed with an exact command and an approval gate
- [ ] No workload was deleted, scaled, patched, or rolled back without approval

## Security

- Treat production clusters as high risk; a rollback, patch, scale, or delete needs a named approver and a change window.
- Keep the kubernetes-mcp-server RBAC scoped to the namespace and use read-only tools for diagnosis.
- Do not copy secret values, image pull credentials, or tokens from Kubernetes objects into chat or tickets.
- Avoid `kubectl delete pod` as a default response, because it hides StatefulSet, PDB, and storage problems.
- Do not use `--admin` credentials or a cluster-admin kubeconfig for a namespace-level task.
- Remove local kubeconfig files and tokens from shared hosts when the task is done.

## Pitfalls

- The wrong context can send a read or a rollback to the wrong cluster; confirm the context before each phase.
- Logs without `--previous` miss the crash that caused the current restart loop.
- A rollback without checking the ReplicaSet cause can restore the same broken config or a missing secret.
- A readiness probe that depends on an external service fails even when the pod is healthy; a rollback will not fix it.
- A liveness probe with a short timeout can restart a slow-starting application; startup probes exist for this case.
- ImagePullBackOff is often a registry credential or image tag issue, not an application bug.
- Deleting a pod in a StatefulSet or under a PodDisruptionBudget can make the outage worse.

## Basic examples

### Example 1 (Example data (self-written))

- **Task:** Diagnose a failed rollout of the fictional `api` deployment after image tag `v2.3.1`.
- **Input:** Context `acme-prod-eu`, namespace `prod`, deployment `api`, pods in CrashLoopBackOff, previous revision `3`, new revision `4`.
- **Prompt:**

```text
Diagnose the failed api rollout in prod with read-only commands first. Check the previous logs and the secret references, then propose a rollback or fix with approval. Do not delete or patch anything.
```

- **Expected result:**

```text
Context: acme-prod-eu, namespace prod, deployment api, revision 4, previous revision 3
Rollout: waiting for deployment api to finish: 1 out of 3 new replicas available
Pod: api-7d9f8b-x2k4p, restart count 4, last exit code 1
Events: Back-off restarting failed container api; no image pull error and no scheduling error
Previous log: Error: secret "api-db" not found, startup aborted
Template diff: revision 4 references envFrom secret api-db-v2, revision 3 referenced api-db
Probe: readiness path /health on port 8080, no connection because the process exits first
Root cause: the new revision points to a secret name that does not exist in namespace prod
Options: create the missing secret with the owner, or roll back to revision 3 until the secret is ready
Recommended: rollback to revision 3 now, then fix the secret reference and roll forward in the change window
Command for approval: kubectl -n prod rollout undo deploy/api --to-revision=3
Agent action: read-only; no rollback was run
```

### Example 2 (Example data (self-written))

- **Task:** Investigate readiness failures in the fictional `search` deployment after a probe change.
- **Input:** Namespace `staging`, deployment `search`, new readiness path `/ready`, pods running but always 0 ready, no restarts.
- **Prompt:**

```text
Check the readiness probe, the pod events, and the application logs. Explain why the pods never become ready and propose a fix without changing the live deployment.
```

- **Expected result:**

```text
Context: acme-stage, namespace staging, deployment search, revision 6
Pods: 3 running, 0 ready, restart count 0
Readiness probe: httpGet path /ready port 8080, initialDelaySeconds 5, periodSeconds 10, failureThreshold 3
Describe output: Readiness probe failed: HTTP probe failed with statuscode: 404
Application log: listening on 0.0.0.0:8080; route /health is registered; no /ready route is registered
Root cause: the probe path does not exist in this application version, so the pod stays out of the service endpoints
Fix: change the readiness probe to /health on port 8080, or add a /ready handler to the application
Proposed patch: kubectl -n staging patch deploy/search --type=json -p='[{"op":"replace","path":"/spec/template/spec/containers/0/readinessProbe/httpGet/path","value":"/health"}]'
Risk: a live patch triggers a new rollout; staging only, and the service owner must approve
Alternative: fix the application route and release a new image, which keeps the deployment history clean
Agent action: read-only; no patch was applied
```

## Sources

- https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/
- https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/
- https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/
- https://github.com/containers/kubernetes-mcp-server

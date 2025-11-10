Kubernetes RBAC Homework - README
Student: Nafisa Sabir
Course: COMP488
Assignment: Homework 4

Overview
This assignment implements Kubernetes RBAC including service accounts, roles, bindings, troubleshooting, and policy enforcement using OPA Gatekeeper.
Environment: Minikube on macOS

Assignment Summary

Part 1: Understanding Basics
Inspected default service accounts
Tested default permissions (got "Forbidden" error as expected)
Documented security principles

Part 2: Monitoring Application
Created read-only service account for monitoring namespace.
Files: monitoring-sa.yaml, monitoring-role.yaml, monitoring-rolebinding.yaml
Tests:
Can list pods/deployments
Cannot delete

Part 3: Log Collector
Created service account with cluster-wide read access.
Files: log-collector-sa.yaml, log-reader-clusterrole.yaml, log-collector-binding.yaml
Tests:
Can list pods across namespaces
Can list nodes
Cannot access secrets

Part 4: Troubleshooting
Fixed two errors in broken RBAC config:
Wrong API group: [""] → ["apps"]
Wrong namespace: default → production
File: corrected-deployment-rbac.yaml

Part 5: Real-World Design
Designed RBAC for three teams (Developers, QA, Ops).
File: task4.yaml

Bonus: Label-Based Access
Implemented OPA Gatekeeper to enforce label requirements on pods.
Files: automation-rbac.yaml, constraint-template.yaml, constraint.yaml, test-good-pod.yaml, test-bad-pod.yaml, BONUS-CHALLENGE.md
Tests:

Pod without managed-by: automation label → Denied
Pod with label → Allowed

Note: The screenshots and detail design explanations are included in a separate document.

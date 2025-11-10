# Bonus Challenge: Label-Based Access Control

## Problem Statement

Create a service account that can create and delete pods, but only if those
pods have the label `managed-by: automation`.

## Challenge

Kubernetes RBAC cannot filter permissions based on resource labels. RBAC only
controls access to resource types (pods, deployments), not specific instances.

## Solution: OPA Gatekeeper

I implemented this using OPA Gatekeeper, an admission controller that enforces
policies before resources are created.

### Implementation Steps

1. Created ServiceAccount `automation-sa` with pod create/delete permissions
2. Installed OPA Gatekeeper on the cluster
3. Created a ConstraintTemplate that checks for the required label
4. Created a Constraint that applies this rule to the automation-sa

### How It Works

1. User/ServiceAccount tries to create a pod
2. Request goes to Kubernetes API
3. Gatekeeper webhook intercepts the request
4. Checks: Is this from automation-sa? Does pod have the label?
5. If no label → deny request
6. If label exists → allow request

### Test Results

Pod with label: Successfully created
Pod wothout label: Rejected with error message
Other users: Not affected by this policy

### Files Created

- automation-rbac.yaml (ServiceAccount, Role, RoleBinding)
- constraint-template.yaml (Policy definition)
- constraint.yaml (Policy application)
- test-good-pod.yaml (Test case that succeeds)
- test-bad-pod.yaml (Test case that fails)

### Commands to Verify

```bash
# Should succeed
kubectl apply -f test-good-pod.yaml

# Should fail
kubectl apply -f test-bad-pod.yaml
```

### Screenshots

Screenshots are included in the PDF Document

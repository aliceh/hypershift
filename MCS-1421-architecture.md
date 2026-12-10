# MCS-1421 — Data plane diagnostics for hosted clusters

The HyperShift Operator runs a management-side observer and creates one internal
`DataPlaneDiagnosticsReport` per enrolled hosted cluster in its hosted control
plane namespace. The first check, `StructuralPodDisruptionBudgetDrain`, reports
at cluster scope when a customer `PodDisruptionBudget` could prevent eviction of
a worker Pod. The result is advisory. NodePool state and worker upgrade progress
are candidates for future checks.
[HyperShift implementation PR #10165](https://github.com/openshift/hypershift/pull/10165) ·
[Report schema](api/hypershift/v1beta1/dataplanediagnosticsreport_types.go)

## Deploy and enroll the observer

The management controller creates a separate observer Deployment in each
enrolled hosted control plane namespace. It runs
`hypershift-operator cluster-diagnostics-observer`
from the running HyperShift Operator image by default. Set the operator's
`--cluster-diagnostics-observer-image` flag to select a different management
image. For a private image, create a `kubernetes.io/dockerconfigjson` Secret in
the operator namespace with pull-only credentials scoped to the observer image
repository. Set `--cluster-diagnostics-observer-pull-secret` on the operator to its
name. The controller copies the registry configuration into each enrolled
control plane namespace, references the copy in the observer Pod, and refreshes
it during periodic maintenance. With the flag unset, the observer uses the
management cluster's node-level registry credentials or a publicly pullable
image. Validate a pull on a node without a cached observer image.

The management-side HyperShift Operator controls the observer image and rollout
independently of the hosted cluster's OpenShift release. Validate the internal
Kubernetes API connection, credential rotation, and required guest and
management APIs across supported versions before expanding enrollment.
[Diagnostics controller](hypershift-operator/diagnostics/controller/controller.go)

HyperShift Operator creates the control plane namespace and the
`HostedControlPlane`. After the `HostedControlPlane` exists, the management
controller creates the internal report and the observer resources, with
ownership tied to that `HostedControlPlane` UID. Use
`hypershift install --tech-preview-no-upgrade` to install the report
CustomResourceDefinition and enable the management-side `ClusterDiagnostics`
gate. Cluster provisioning proceeds while the observer waits for guest
credentials and its first result.

For the AWS pilot, management cluster administrators enroll a `HostedControlPlane`
by setting `hypershift.openshift.io/cluster-diagnostics: "true"` on it. Removing
the annotation opts it out. The controller owns the report's
`spec.observationPolicy`. Opt-out or switching to the Default feature set
disables the owned report, stops the observer, and removes its management
access. The controller retries guest access removal when the guest API is
unavailable. It removes the report and guest credential Secret after guest
cleanup succeeds. Retire any observer left from the HCCO proof of concept
before enrolling the same hosted control plane so the report has one writer.

The management controller uses `service-network-admin-kubeconfig` to provision
a dedicated guest service account and rotate its short-lived token. The observer
mounts the scoped kubeconfig and token from `cluster-diagnostics-kubeconfig` and
connects to the internal guest kube-apiserver Service. Its guest permissions are
limited to listing Pods, Nodes, and PodDisruptionBudgets. Its management identity
reads the named `HostedControlPlane` and report, lists Cluster API Machines and
drain rules in the control plane namespace, and patches the named report's
status. It prefers the Cluster API `v1beta2` Machine API and falls back to
`v1beta1` when required. A replacement `HostedControlPlane` requires a fresh
report tied to the new UID.
[Guest credential controller](hypershift-operator/diagnostics/controller/credentials.go)

## Exercise the observer

Enroll an existing PrivateLink test cluster and confirm the management
controller creates its report and starts the observer. Run a Deployment with
one Ready replica on a worker and a matching `PodDisruptionBudget` with
`maxUnavailable: 0`. Wait for the budget controller to observe the current
generation. On the management cluster, read the status of
`data-plane-diagnostics-report`. It should include the budget's namespace and
name for site reliability engineers.
Changing the fixture to `maxUnavailable: 1` should produce a fresh, complete
observation with no findings. Remove the enrollment annotation and confirm
that scans stop. Compare Machine templates and worker state before and after
activation and opt-out.

The observer checks explicit budgets that allow zero voluntary disruptions. It
checks for current status, no eviction headroom, and an eligible Pod on a
verified worker. It uses bounded reads on a jittered two-minute interval.
Observations expire five minutes after `checkedAt`. Scan limits or unavailable
input can leave coverage partial or unavailable. A fresh, complete empty
observation clears old findings. An incomplete empty scan retains any fresh
confirmed findings with their original expiry.
[Observer implementation](hypershift-operator/diagnostics/observer/observer.go)

## Relay the result with Advanced Cluster Management

The typed observation and its name-free feedback string are written together.
The string is a scalar so it can be selected by standard `ManifestWork`
feedback. The transport uses the observation timestamp and expiry from the
producer.

Version 1 of the feedback string carries `reportUID`,
`hostedControlPlaneUID`, `observedGeneration`, `checkName`, `checkedAt`,
`expiresAt`, `coverage`, `scope`, and `blockingPodDisruptionBudgetCount`.
Site reliability engineers can read exact resource names from the typed status
on the management cluster.

The draft Clusters Service endpoint reads one `ManifestWork` named
`<cluster-id>-00-diagnostics` in the assigned management cluster's namespace on
the ACM hub. For staging, create the work using the example below and grant the
ACM work agent scoped read access. In the proposed production lifecycle,
Clusters Service creates the work on enrollment and removes it on opt-out or
cluster deletion. Future checks can use the same work after the feedback schema
is extended.

The agent needs read access to the named report and its `HostedControlPlane`.
Both entries reference existing objects. HyperShift Operator creates the
control plane namespace, and the management controller creates the report
locally. Until those resources exist and a current observation is available,
the customer result is unknown. `Orphan` preserves the source objects when
Clusters Service deletes the ManifestWork.

Set `api.openshift.com/ignore: "true"` when creating the ManifestWork to filter
its events before they enter Clusters Service's lifecycle reconciliation queue.
An observation can refresh `checkedAt` and `expiresAt` while the findings stay
the same. The shared informer can still receive those updates. Omit the
lifecycle creation annotation and lifecycle label selectors. Use the name in the
example so the draft endpoint can look up the work directly.

```yaml
apiVersion: work.open-cluster-management.io/v1
kind: ManifestWork
metadata:
  name: <cluster-id>-00-diagnostics
  namespace: <registered-management-cluster-namespace>
  annotations:
    api.openshift.com/ignore: "true"
  labels:
    hypershift.openshift.io/cluster-diagnostics-feedback: "true"
spec:
  deleteOption:
    propagationPolicy: Orphan
  workload:
    manifests:
    - apiVersion: hypershift.openshift.io/v1beta1
      kind: DataPlaneDiagnosticsReport
      metadata:
        name: data-plane-diagnostics-report
        namespace: <hosted-control-plane-namespace>
    - apiVersion: hypershift.openshift.io/v1beta1
      kind: HostedControlPlane
      metadata:
        name: <hosted-control-plane-name>
        namespace: <hosted-control-plane-namespace>
  manifestConfigs:
  - resourceIdentifier:
      group: hypershift.openshift.io
      resource: dataplanediagnosticsreports
      name: data-plane-diagnostics-report
      namespace: <hosted-control-plane-namespace>
    updateStrategy:
      type: ReadOnly
    feedbackRules:
    - type: JSONPaths
      jsonPaths:
      - name: snapshot
        path: .status.feedbackSnapshot
      - name: observationPolicy
        path: .spec.observationPolicy
      - name: reportGeneration
        path: .metadata.generation
      - name: reportUID
        path: .metadata.uid
  - resourceIdentifier:
      group: hypershift.openshift.io
      resource: hostedcontrolplanes
      name: <hosted-control-plane-name>
      namespace: <hosted-control-plane-namespace>
    updateStrategy:
      type: ReadOnly
    feedbackRules:
    - type: JSONPaths
      jsonPaths:
      - name: hostedControlPlaneUID
        path: .metadata.uid
```

Check `status.resourceStatus.manifests[].statusFeedback` on the hub. Verify
that it carries the same timestamps as the report for both the blocker and the
fresh empty observation. Verify that feedback refreshes without queueing cluster
lifecycle reconciliation and that the report survives ManifestWork deletion.
Clean up the trial ManifestWork separately from cluster deletion.

## Read the result through OCM

Clusters Service checks cluster read access and the AWS ROSA HCP management
assignment before reading the ManifestWork. It then validates the relayed
`observationPolicy`, report UID and generation, `HostedControlPlane` UID, and
source timestamps. Observed opt-out and cluster replacement invalidate the
result. Source expiry bounds the age of feedback during relay delays.
[OCM endpoint implementation](https://github.com/openshift-online/rosa-clusters-service/pull/339) ·
[MCS-1736](https://redhat.atlassian.net/browse/MCS-1736)

With the draft endpoint and staging relay deployed, run the following command
using the OCM cluster ID.

```sh
ocm get "/api/clusters_mgmt/v1/clusters/$OCM_CLUSTER_ID/data_plane_diagnostics"
```

Valid feedback provides the check scope, coverage and timestamps, plus the
confirmed blocker count when known. A fresh, complete scan with zero blockers
returns `available` with a count of zero. A partial scan can return
`available` with a positive count. Incomplete scans without confirmed blockers
and missing, disabled, stale, or mismatched feedback return `unknown`.
Exact PodDisruptionBudget and workload names remain in the management-side
report.

## ROSA upgrade warning

The planned changes to `rosa upgrade cluster` and `rosa upgrade machinepool`
will use the OCM endpoint to warn about fresh, confirmed PDB blockers when
scheduling a ROSA HCP upgrade. The warning is advisory, and the existing
scheduling flow proceeds when diagnostics are disabled or unavailable.
[MCS-1753](https://redhat.atlassian.net/browse/MCS-1753)

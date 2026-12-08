# Platform components

What the playbook installs underneath the AI stack, and why each piece is configured the way it is. For what is on by default and how to re-run one piece, see the [playbook README](../README.md).

- [Operators (13 subscriptions)](#operators-13-subscriptions)
- [Service Mesh 3](#service-mesh-3)
- [Network Observability](#network-observability)
- [GPU Worker](#gpu-worker)
- [ODF (OpenShift Data Foundation)](#odf-openshift-data-foundation)
- [Quay Registry](#quay-registry)
- [Quay without ODF](#quay-without-odf)
- [Dev Spaces](#dev-spaces)
- [Gatus](#gatus)
- [Bookinfo Demo](#bookinfo-demo)
- [Zero Trust Workload Identity Manager (SPIFFE/SPIRE)](#zero-trust-workload-identity-manager-spiffespire)

## Operators (13 subscriptions)

| Operator | Namespace | Channel |
|----------|-----------|---------|
| Node Feature Discovery | openshift-nfd | stable |
| Red Hat OpenShift AI | redhat-ods-operator | stable-3.5 |
| NVIDIA GPU Operator | nvidia-gpu-operator | v26.7 |
| Red Hat Connectivity Link | openshift-operators | stable |
| Cluster Observability | openshift-observability-operator | stable |
| OpenShift Pipelines | openshift-operators | latest |
| Red Hat Quay | quay-enterprise | stable-3.18 |
| Web Terminal | openshift-operators | fast |
| OpenShift GitOps | openshift-gitops-operator | latest |
| Network Observability | openshift-operators | stable |
| Service Mesh 3 (Sail) | openshift-operators | stable |
| Kiali (OSSM) | openshift-operators | stable |
| Zero Trust Workload Identity Manager | zero-trust-workload-identity-manager | stable-v1 |

Three more operators are subscribed by the roles that need them rather than
up front, because each is only installed when its feature is enabled: ODF
(`odf`), Dev Spaces (`devspaces`) and Loki (`network_observability`, when
`netobserv_enable_loki` is true).

## Service Mesh 3

Deploys the full Istio service mesh stack:
- IstioCNI and Istio control plane in `istio-system`
- Kiali with OpenShift auth, integrated with Thanos Querier for Prometheus metrics
- OSSMConsole for OpenShift console integration
- PodMonitor and ServiceMonitor for Istio metrics scraping via user workload monitoring

## Network Observability

Deploys FlowCollector with an eBPF agent for network traffic visibility directly in the OpenShift console.

Flow records are stored in a LokiStack backed by NooBaa object storage, so the
console's **Traffic flows** table — the per-connection records, which is
usually the point of asking — is populated rather than empty. The bucket is
claimed with an ObjectBucketClaim, which means ODF has to be up first; the
role checks for the `ObjectBucketClaim` CRD by name and fails with that
explanation rather than dying thirty tasks later on a missing API. Backing it
with NooBaa rather than a cloud bucket also keeps it working on a
disconnected cluster.

Set `netobserv_enable_loki=false` to keep the FlowCollector without flow
records (topology still renders, from Prometheus metrics).

## GPU Worker

Creates GPU MachineSets by auto-discovering the cluster's AMI, security groups,
and region from existing worker MachineSets, plus a dedicated `gpu`
MachineConfigPool so GPU nodes get their own update rollout. Every type in
`gpu_machinesets` is created; only the ones with `replicas` above 0 get nodes.
The rest sit at 0, ready to scale up.

| Instance | GPUs | VRAM per card | vCPU | Notes |
|---|---|---|---|---|
| `g4dn.4xlarge` | 1 × T4 | 16 GB | 16 | Turing: fp16 only, no bf16 or FlashAttention 2 |
| `g6e.4xlarge` | 1 × L40S | 48 GB | 16 | the sample's default, at 1 replica |
| `g6e.12xlarge` | 4 × L40S | 48 GB | 48 | what the bf16 `qwen3.8-27b` preset needs |
| `g6.12xlarge` | 4 × L4 | 24 GB | 48 | 4-GPU fallback |
| `g5.12xlarge` | 4 × A10G | 24 GB | 48 | 4-GPU fallback |
| `g7e.2xlarge` / `4xlarge` / `8xlarge` | 1 × RTX PRO 6000 | 96 GB | 8 / 16 / 32 | Blackwell; sizes differ only in vCPU and RAM |
| `g7e.12xlarge` | 2 × RTX PRO 6000 | 96 GB | 48 | |
| `g7e.24xlarge` | 4 × RTX PRO 6000 | 96 GB | 96 | |
| `p4d.24xlarge` | 8 × A100 40GB | 40 GB | 96 | |
| `p4de.24xlarge` | 8 × A100 80GB | 80 GB | 96 | |

A 96 GB g7e card can hold a model that otherwise needs four L40S, and a 1-GPU
instance is far easier to get capacity for than four cards on one node.

**When AWS has no capacity.** GPU capacity is per availability zone and it
moves. The role tries each zone the cluster has workers in, in random order,
and waits for a failed zone's instances to terminate before trying the next
(a terminating instance still counts against the vCPU quota). If the requested
type is unavailable everywhere, `gpu_fallback_mode` decides: `auto` (the
default) moves to the next type in `gpu_instance_fallback` that can still fit
the model - `g6.12xlarge`, `g5.12xlarge`, `g6.4xlarge`, `g5.4xlarge`,
`g4dn.4xlarge` - while `ask` offers the choice and `never` fails instead. All
of these live in `roles/gpu_worker/defaults/main.yml`. Asking for two types at
once is worse odds than one: a zone only counts if every requested type comes
up in it.

**Who gets which GPU.** The served model and the GPU workbench both want a
card, and a card cannot be shared. With one GPU node, whichever is scheduled
first gets it and the other stays Pending. That's expected, not a fault. To give
the workbench its own card, raise a second `gpu_machinesets` entry to 1, or the
same entry to 2. With two GPU types the run pins them apart: the model goes to
the type with the most GPUs, the workbench to the type with the fewest. The run
reports which case it is in.

`gpu_instance_specs` in the role's defaults feeds the preflight fit check, and
its `gpu_memory_gb` is the **vendor GB figure, not the GiB AWS prints**:
`site.yml` converts with `× 0.9313` and then takes vLLM's default 0.9 of the
card. AWS lists the L40S as "44 GiB"; that is the same 48 GB card.

## ODF (OpenShift Data Foundation)

Deploys ODF with Ceph storage on all non-GPU worker nodes using dynamically provisioned gp3 EBS volumes (512Gi per OSD by default, `odf_storage_size`). Automatically excludes GPU nodes via label filtering. Device set count scales with the number of eligible workers. NooBaa is left alone to bootstrap and choose its own default backing store —
the role creates the StorageCluster and then only watches. Earlier revisions
patched `manualDefaultBackingStore`, created a sized pv-pool BackingStore and
repointed the default BucketClass while NooBaa was still coming up; that is
gone, along with a workaround for what turned out not to be a bug. ODF 4.22
is CNPG-native, so `noobaa-db-pg-0` never starts at all and its absence is
expected. Provides `ocs-storagecluster-ceph-rbd`, `ocs-storagecluster-cephfs`, and NooBaa storage classes.

## Quay Registry

Deploys Red Hat Quay backed by ODF managed object storage (NooBaa). Falls back to S3 config when ODF is unavailable.

## Quay without ODF

Without ODF, Quay needs external object storage. To deploy a QuayRegistry, provide S3 credentials:

```yaml
deploy_quay_registry: true
quay_s3_bucket: "my-quay-bucket"
quay_s3_region: "us-east-2"
quay_s3_access_key: "<key>"
quay_s3_secret_key: "<secret>"
```

Put them in `group_vars/all.yml`, which is untracked, rather than on the
command line (`-e` values are visible in the process table), then:

```bash
./run.sh --tags quay
```

**Never commit these values.** `all.yml` is the one file meant to hold them.

## Dev Spaces

Installs the Red Hat OpenShift Dev Spaces operator and a `CheCluster` instance in `openshift-devspaces`. Opening this repository as a workspace picks up the root [`devfile.yaml`](../../devfile.yaml), which on each workspace start:

- installs the **Claude Code CLI** (`@anthropic-ai/claude-code`) into `~/.npm-global`
- installs Ansible and the Kubernetes Python client

The **Kubernetes extension** (`ms-kubernetes-tools.vscode-kubernetes-tools`), plus the YAML and Ansible extensions, are recommended via `.vscode/extensions.json` and installed by the workspace editor.

When `deploy_external_dns` is true, a second Route `devspaces28.kubernetes.day` is created alongside the apps-domain URL.

> **Sign-in uses the apps-domain URL.** Dev Spaces ties its OAuth redirects to `status.cheURL`, so logging in via the custom hostname redirects back to `devspaces.<apps-domain>`. To make the custom name the canonical one instead, set `spec.networking.hostname` on the `CheCluster` — that moves the URL rather than adding a second one.

## Gatus

Deploys [Gatus](https://github.com/TwiN/gatus) health monitoring, exposed at `gatus.<apps-domain>`. Monitors Bookinfo, Kiali, the Operations Dashboard, the OpenShift Console and Dev Spaces. When `deploy_external_dns` is true it also monitors the public `*.kubernetes.day` hostnames.

> **Gatus has no Kubernetes service discovery.** Every endpoint is declared explicitly in the `gatus_core_endpoints` list in `roles/gatus/tasks/main.yml` — a new Route is *not* picked up automatically. Add it to that list and re-run `--tags gatus`.

## Bookinfo Demo

Deploys the Istio Bookinfo sample application with sidecar injection, all four microservices (productpage, details, ratings, reviews v1/v2/v3), Gateway, VirtualService, and a Route at `bookinfo.<apps-domain>`.

## Zero Trust Workload Identity Manager (SPIFFE/SPIRE)

Red Hat's SPIRE distribution, giving workloads short-lived cryptographic identities (SVIDs) instead of long-lived secrets. The role creates four cluster-scoped CRs, all named `cluster`, in `zero-trust-workload-identity-manager`:

| CR | What it runs |
|----|--------------|
| `ZeroTrustWorkloadIdentityManager` | holds `trustDomain` / `clusterName`; owns the three below |
| `SpireServer` | `spire-server` StatefulSet — the CA that issues SVIDs |
| `SpireAgent` | DaemonSet attesting workloads on every node |
| `SpiffeCSIDriver` | DaemonSet delivering SVIDs via an ephemeral CSI volume |
| `SpireOIDCDiscoveryProvider` | publishes JWKS at `oidc-discovery.<apps-domain>` |

Off by default — set `deploy_ztwim: true` to deploy it. Defaults live in `roles/ztwim/defaults/main.yml`.

The trust domain defaults to the cluster's apps domain, so SPIFFE IDs look like `spiffe://apps.ocp.<id>.sandbox<n>.opentlc.com/ns/<namespace>/sa/<serviceaccount>`.

> **`trustDomain` is immutable.** So are `clusterName`, `bundleConfigMap` and the `persistence` block. The webhook rejects edits, so changing any of them means deleting the `ZeroTrustWorkloadIdentityManager` CR — which cascades to every operand via owner references — and re-running. Decide before the first run.

Verify the OIDC endpoint:

```bash
curl -s https://oidc-discovery.$(oc get ingress.config/cluster -o jsonpath='{.spec.domain}')/.well-known/openid-configuration | jq .issuer
```

That `issuer` must match `ztwim_jwt_issuer` exactly, or relying parties reject the JWT-SVIDs.

To hand a workload an identity, create a `ClusterSPIFFEID` selecting its ServiceAccount, then mount the CSI volume:

```yaml
apiVersion: spire.spiffe.io/v1alpha1
kind: ClusterSPIFFEID
metadata:
  name: my-app
spec:
  spiffeIDTemplate: "spiffe://{{ .TrustDomain }}/ns/{{ .PodMeta.Namespace }}/sa/{{ .PodSpec.ServiceAccountName }}"
  workloadSelectorTemplates:
    - "k8s:ns:my-namespace"
```

> **sqlite3 is the default datastore**, on a 2Gi PVC from the cluster default StorageClass. That matches the operator's own default and is fine for a demo, but production should set `ztwim_datastore_type: postgres` with an external database.

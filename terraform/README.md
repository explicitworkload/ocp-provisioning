# Terraform: a full cluster from scratch

Builds an OpenShift cluster on AWS from nothing: a RHEL bastion host, then the
cluster itself through `openshift-install`, with GPU workers and the base
operators. Storage (ODF), Quay and everything else are left to the
[Ansible playbook](../ansible/README.md), which you run afterwards, so each
thing is configured in exactly one place.

Already have a cluster? Skip this and go straight to the
[Ansible playbook](../ansible/README.md).

**Order:** [prerequisites](#prerequisites) → [bastion](#bastion-host) →
[cluster](#openshift-cluster) → then `ansible/run.sh` against it.

Run the commands below from the repository root unless a step says otherwise.

Use this to provision a complete cluster from nothing, including the bastion host and the base operators. Storage (ODF) and Quay are left to the Ansible day-2 playbook, so they are configured in one place.

## Prerequisites

### AWS

- An AWS account with credentials configured (`AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`)
- An existing Route53 hosted zone for your base domain (e.g. `sandbox199.opentlc.com`)
- Sufficient EC2 quotas: 3x `m5.xlarge`, 6x `m5.4xlarge`, 1x `g4dn.4xlarge`, plus 1x `c6i.2xlarge` for the bastion
- Elastic IP quota of at least 10 in your target region

### Red Hat Pull Secret

A pull secret is required to install OpenShift. Download it from the [Red Hat Console](https://console.redhat.com/openshift/install/pull-secret) and save it as `terraform/cluster/pull-secret.json`.

> **Do not commit `pull-secret.json` to the repository.** It is listed in `.gitignore`.

### SSH Key Pair

An SSH key pair is needed in two places:

1. **Local machine** (`~/.ssh/id_rsa.pub`) — used by the bastion OpenTofu config to allow SSH access to the bastion host
2. **Bastion host** (`~/.ssh/id_rsa.pub`) — used by the cluster OpenTofu config and injected into all cluster nodes for SSH access

After the bastion is provisioned, copy your key to it:

```sh
scp ~/.ssh/id_rsa.pub ec2-user@<bastion_public_ip>:~/.ssh/id_rsa.pub
scp ~/.ssh/id_rsa ec2-user@<bastion_public_ip>:~/.ssh/id_rsa
```

### Tools

The following are required on your local machine:

- [OpenTofu](https://opentofu.org/docs/intro/install/) (>= 1.3.0)
- AWS CLI (for credential management)

All other tools (oc, kubectl, openshift-install, etc.) are installed automatically on the bastion host via Homebrew.

## Bastion Host

Provisions a RHEL 10 bastion host on AWS pre-loaded with OpenShift tooling.

**What it creates:**

- EC2 instance running RHEL 10 (`c6i.2xlarge` by default — 8 vCPU / 16 GB, compute-optimised rather than burstable so long mirror and install runs are not throttled) with a 100 GB gp3 root volume
- Security group allowing inbound SSH and all outbound traffic
- SSH key pair imported from your local machine

**Pre-installed tools:**

- OpenShift CLI (`oc`), `oc-mirror`, and `openshift-install`
- AWS CLI, `kubectx`, `kubectl`, OpenTofu, and `helm` (via Homebrew)
- tmux with [TPM](https://github.com/tmux-plugins/tpm) and powerline
- Git, wget, curl, jq, and other common utilities

### Deploy Bastion

```sh
export AWS_ACCESS_KEY_ID="<your-access-key>"
export AWS_SECRET_ACCESS_KEY="<your-secret-key>"

cd terraform/bastion
tofu init && tofu apply
ssh ec2-user@<bastion_public_ip>
```

## OpenShift Cluster

Provisions an OpenShift cluster via IPI (`openshift-install`) orchestrated by OpenTofu. Run this **from the bastion host** inside a tmux session.

### Cluster Topology

| Role | Instance Type | Count | Notes |
|------|---------------|-------|-------|
| Master | `m5.xlarge` (4 vCPU, 16 GB) | 3 | Control plane |
| CPU Worker | `m5.4xlarge` (16 vCPU, 64 GB) | 6 | Default root volume only |
| GPU Worker | `g4dn.4xlarge` (16 vCPU, 64 GB, 1x T4) | 1 | NVIDIA GPU workloads |
| GPU Worker | `p4de.24xlarge` (96 vCPU, 1.1 TB, 8x A100 80GB) | 0 | Scale-up ready (set replicas to 1) |

### Provisioning Phases

| Phase | Resource | Description |
|-------|----------|-------------|
| 1 | `generate_manifests` | Generate install manifests from `install-config.yaml` |
| 2 | `cluster_install` | Run `openshift-install create cluster` |
| 3 | `gpu_machineset` | Apply GPU worker MachineSets and patch security groups |
| 4 | `operators` | Install all operator subscriptions |
| 5 | `nfd_instance` | Create NodeFeatureDiscovery instance for hardware detection |
| 6 | `gpu_clusterpolicy` | Create NVIDIA ClusterPolicy for container AI workloads |
| 7 | `openshift_ai` | Configure OpenShift AI (DataScienceCluster + Dashboard) |
| 7 | `console_plugins` | Enable console plugins |
| 7 | `lightspeed_config` | Configure Lightspeed against Azure OpenAI (skipped unless the `azure-api-keys` Secret exists) |

The last three share a number because they share a dependency: each one waits
only on `operators`, so OpenTofu runs them concurrently rather than in the
order they happen to be written in `main.tf`.

### Operators

| Operator | Channel | Purpose |
|----------|---------|---------|
| Node Feature Discovery | stable | Hardware feature detection for GPU scheduling |
| NVIDIA GPU Operator | v26.7 | GPU drivers, device plugin, and monitoring |
| OpenShift AI (RHOAI) | stable-3.5 | KServe, OGX, AI Gateway, TrustyAI |
| Red Hat Lightspeed | stable | AI assistant for OpenShift console |
| Cluster Observability Operator | stable | Monitoring and observability |
| OpenShift Pipelines | latest | Tekton-based CI/CD pipelines |
| Red Hat Connectivity Link | stable | Kuadrant API gateway policies |
| OpenShift GitOps | latest | Argo CD-based GitOps |
| Web Terminal | fast | In-console terminal |

**Console plugins enabled:** pipelines-console-plugin, gitops-plugin, kuadrant-console-plugin

### OpenShift Lightspeed (Azure OpenAI)

> **Prerequisite — create the credentials Secret by hand before provisioning.**
> Terraform deliberately does **not** create it.

Anything passed to Terraform as a variable is written into `terraform.tfstate`
in **plaintext** — `sensitive = true` only hides it from CLI output, not from
state. Creating the Secret out of band keeps the credential out of state, out
of any plan file, and out of this repo entirely.

The same `azure-api-keys` Secret is also consumed by the Ansible `litellm`
role, so it is a shared prerequisite rather than Lightspeed-only.

```bash
oc create namespace openshift-lightspeed --dry-run=client -o yaml | oc apply -f -

read -rs AZ_CLIENT_ID; read -rs AZ_TENANT_ID; read -rs AZ_CLIENT_SECRET
oc create secret generic azure-api-keys -n openshift-lightspeed \
  --from-literal=client_id="$AZ_CLIENT_ID" \
  --from-literal=tenant_id="$AZ_TENANT_ID" \
  --from-literal=client_secret="$AZ_CLIENT_SECRET"
```

Using `read -rs` keeps the values out of shell history. Then run
`terraform apply`: the `lightspeed_config` phase detects the Secret and applies
an `OLSConfig` referencing it.

**If the Secret is missing the phase skips with instructions rather than
failing**, so a cluster build never blocks on it — create the Secret and
re-run `terraform apply` to pick it up.

Endpoint, deployment and model are plain variables (no secrets):

| Variable | Default |
|----------|---------|
| `lightspeed_azure_url` | `https://llm-gpt4-lightspeed.cognitiveservices.azure.com/` |
| `lightspeed_azure_deployment` | `gpt-4` |
| `lightspeed_azure_model` | `gpt-4` |

> The console can also create an `OLSConfig` — **Operators → Installed
> Operators → OpenShift Lightspeed → OLSConfig → Create** — but the Secret must
> exist first either way, and a console-created config is overwritten on the
> next `terraform apply`.

### Networking

| Network | CIDR | Purpose |
|---------|------|---------|
| Machine Network | `10.0.0.0/16` | VPC subnet for node IPs |
| Cluster Network | `10.128.0.0/14` (hostPrefix `/23`) | Pod IPs (510 pods max per node) |
| Service Network | `172.30.0.0/16` | ClusterIP service IPs |

CNI: OVNKubernetes

### Deploy Cluster

From the bastion host:

```sh
export AWS_ACCESS_KEY_ID="<your-access-key>"
export AWS_SECRET_ACCESS_KEY="<your-secret-key>"

tmux new -s ocp

cd ~/ocp-provisioning/terraform/cluster

# Save your Red Hat pull secret (download from https://console.redhat.com/openshift/install/pull-secret)
vi pull-secret.json

tofu init
tofu apply
```

A random cluster name (e.g. `jgoh742`) is generated automatically. The cluster will be available at `jgoh742.sandbox199.opentlc.com`.

### Cluster Outputs

After deployment, OpenTofu will output:

- **Cluster name** — the generated name (e.g. `jgoh742`)
- **Console URL** — `https://console-openshift-console.apps.<name>.sandbox199.opentlc.com`
- **Kubeconfig path** — `terraform/cluster/install-dir/auth/kubeconfig`
- **Kubeadmin password** — `terraform/cluster/install-dir/auth/kubeadmin-password`

### Destroy Cluster

```sh
cd ~/ocp-provisioning/terraform/cluster
tofu destroy
rm -rf install-dir
```

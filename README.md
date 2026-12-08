# ocp-provisioning

Repeatable OpenShift AI demo environments on AWS. Point it at a cluster, run
one command, and about 90 minutes later you have GPU workers, OpenShift AI with
a served model, RAG and vector search, coding agents in sandboxes, an
operations dashboard, and seven demos with real results in them.

## Which path?

| You have… | Do this |
|---|---|
| **an OpenShift 4.22+ cluster on AWS** (e.g. an RHDP sandbox) | the [Ansible playbook](ansible/README.md), the usual case |
| **only an AWS account** | build a cluster with [Terraform](terraform/README.md), then run the playbook |

## Quick start (existing cluster)

You need `oc`, `python3`, `helm` and `git` on the machine you run from, and a
cluster-admin login. [Details and install commands](ansible/README.md#before-you-start).

```bash
git clone https://github.com/explicitworkload/ocp-provisioning.git
cd ocp-provisioning/ansible
python3 -m venv .venv && source .venv/bin/activate && pip install ansible kubernetes
oc login https://api.<cluster>:6443 -u <admin> -p <password>
./run.sh
```

`./run.sh` shows the cluster and what it will deploy, and asks for any
credentials it needs, such as the MaaS API key. **Check the cluster line**,
then press Enter. It ends by printing every URL and generated credential.
`./run.sh --tags summary` reprints them.

Then do the [three post-run steps](ansible/README.md#after-the-first-run) the
run can't do for you: the Gen AI playground, a GitHub token for Omnigent, and
a second GPU if you want the GPU workbench.

If something fails, the full log is on the cluster, readable from anywhere
with `oc`:

```bash
oc extract configmap/ansible-run-log -n dashboard --keys=run.log --to=- | tail -60
```

Then see [Troubleshooting](ansible/README.md#troubleshooting).

## Documentation

| I want to… | Read |
|---|---|
| deploy, re-run part of it, fix a failed run | [ansible/README.md](ansible/README.md) |
| change a setting, and know what it does | [ansible/group_vars/all.README.md](ansible/group_vars/all.README.md) |
| understand the platform pieces (GPU, ODF, mesh, Quay…) | [ansible/docs/platform.md](ansible/docs/platform.md) |
| understand the AI pieces (model, LiteLLM, RAG, Milvus) | [ansible/docs/ai.md](ansible/docs/ai.md) |
| use Omnigent and OpenShell | [ansible/docs/agents.md](ansible/docs/agents.md) |
| use the Operations Dashboard, or add public DNS | [ansible/docs/dashboard.md](ansible/docs/dashboard.md) |
| present a demo | [demos/README.md](demos/README.md) |
| build a cluster from scratch | [terraform/README.md](terraform/README.md) |

## Repository layout

```
ocp-provisioning/
├── ansible/        # the day-2 playbook: run.sh, roles, settings, docs
├── terraform/      # bastion host and cluster from scratch (OpenTofu)
├── demos/          # seven MLflow / RHOAI demos, each with a README and walkthrough
├── dashboard/      # the Operations Dashboard (Flask), built on-cluster from this repo
└── devfile.yaml    # Dev Spaces workspace for this repo (installs the Claude Code CLI)
```

**Credentials never go in this repo.** They live in `ansible/group_vars/all.yml`
(untracked) or in cluster Secrets.

## License

[MIT](LICENSE)

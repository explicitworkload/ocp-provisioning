# OpenShift day-2 playbook

Turns an existing OpenShift 4.22+ cluster on AWS into a complete AI demo
platform: GPU workers, storage, OpenShift AI, a served model behind LiteLLM,
RAG and vector search, coding agents, an operations dashboard and seven
working demos. One command, `./run.sh`, does all of it and can be re-run
safely.

It does **not** create the cluster. For that, see
[terraform/README.md](../terraform/README.md) first.

**Contents**

1. [What it deploys](#what-it-deploys)
2. [Before you start](#before-you-start)
3. [First run](#first-run)
4. [After the first run](#after-the-first-run): a few steps the run can't do for you
5. [Everyday use](#everyday-use): re-running one part, the run log, checking a cluster
6. [Troubleshooting](#troubleshooting)
7. [Configuration](#configuration)
8. [How the playbook is organised](#how-the-playbook-is-organised)

Component details live in [`docs/`](docs/):
[platform](docs/platform.md) ·
[AI](docs/ai.md) ·
[Omnigent and OpenShell](docs/agents.md) ·
[dashboard and DNS](docs/dashboard.md).
Every setting is described in
[group_vars/all.README.md](group_vars/all.README.md).

---

## What it deploys

| Component | Default | Tag | Details |
|---|---|---|---|
| 13 operators (RHOAI, GPU, Service Mesh, Quay, GitOps, …) | on | `operators` | [platform](docs/platform.md#operators-13-subscriptions) |
| ODF storage (Ceph on gp3, NooBaa object storage) | on | `odf` | [platform](docs/platform.md#odf-openshift-data-foundation) |
| Service Mesh 3 + Kiali, Bookinfo sample, Gatus health checks | on | `service-mesh`, `bookinfo`, `gatus` | [platform](docs/platform.md#service-mesh-3) |
| Network Observability (eBPF flows, stored in Loki on NooBaa) | on | `network-observability` | [platform](docs/platform.md#network-observability) |
| GPU worker nodes, with capacity fallback across zones and types | on | `gpu` | [platform](docs/platform.md#gpu-worker) |
| OpenShift AI 3.5 (KServe, Gen AI studio, MCP server, MLflow) | on | `openshift-ai` | [AI](docs/ai.md#openshift-ai-35) |
| One model served on vLLM (`model_preset`) | on | `model-serving` | [AI](docs/ai.md#model-serving) |
| LiteLLM, one endpoint for every model (local, MaaS, Azure) | on | `litellm` | [AI](docs/ai.md#litellm-proxy) |
| Gen AI playground config fixes | on | `genai-playground` | [AI](docs/ai.md#genai-studio-playground-ogx) |
| OpenRAG (OpenSearch, docling, Langflow) | on | `openrag` | [AI](docs/ai.md#openrag--on-by-default) |
| Milvus vector database + Attu UI | on | `milvus` | [AI](docs/ai.md#milvus--on-by-default) |
| Omnigent, a web UI for coding agents | on | `omnigent` | [agents](docs/agents.md#omnigent) |
| OpenShell, the sandbox Omnigent's agents run in | on | `openshell` | [agents](docs/agents.md#openshell) |
| Seven MLflow / RHOAI demos, run so their dashboards have data | on | `demos` | [demos/](../demos/README.md) |
| Operations Dashboard | on | `dashboard` | [dashboard](docs/dashboard.md) |
| Dev Spaces, with this repo as a one-click workspace | on | `devspaces` | [platform](docs/platform.md#dev-spaces) |
| Quay registry | on | `quay` | [platform](docs/platform.md#quay-registry) |
| SPIFFE/SPIRE workload identity | **off** | `ztwim` | [platform](docs/platform.md#zero-trust-workload-identity-manager-spiffespire) |
| Public DNS through Cloudflare | **off** | `external-dns` | [dashboard](docs/dashboard.md#external-dns-cloudflare--optional-off-by-default) |

It finishes by **verifying** what it built (`verify`) and printing every URL
and generated credential (`summary`).

---

## Before you start

**The cluster:** OpenShift **4.22+** on **AWS**, and a login that is
**cluster-admin**. A fresh RHDP or sandbox cluster is exactly right.

**The machine you run from**, called "the run host" below. It can be a laptop
or a bastion:

| Tool | Why | Install |
|---|---|---|
| `oc` | talks to the cluster | [OpenShift CLI](https://docs.openshift.com/container-platform/latest/cli_reference/openshift_cli/getting-started-cli.html) |
| `python3` | runs Ansible | system package |
| `helm` | OpenRAG, Milvus and OpenShell, **all on by default** | `brew install helm`, or on RHEL the command below |
| `git` | OpenRAG fetches its chart | `brew install git` / `sudo dnf install -y git` |

```bash
# helm on RHEL, from Red Hat's mirror
sudo curl -fsSL -o /usr/local/bin/helm \
  https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/helm/latest/helm-linux-amd64
sudo chmod +x /usr/local/bin/helm
```

The run checks for `helm` and `git` before it touches the cluster, so a
missing one fails in seconds, not an hour in.

**Have these ready** (all optional; `./run.sh` asks, and Enter skips):

| | what you lose without it |
|---|---|
| **MaaS API key** (`maas-rhdp`) | the hosted models: Omnigent's agents and the demos use them |
| Hugging Face token | only the `qwen3.8-27b-fp8` model preset needs one |
| AWS access key + secret | the dashboard's node Stop/Start tests (everything else works) |
| GitHub token | Omnigent sessions on a repository. Added after the run, see [below](#after-the-first-run) |

---

## First run

```bash
git clone https://github.com/explicitworkload/ocp-provisioning.git
cd ocp-provisioning/ansible

python3 -m venv .venv                 # run.sh activates this automatically
source .venv/bin/activate
pip install ansible kubernetes

oc login https://api.<cluster>:6443 -u <admin> -p <password>

./run.sh
```

`./run.sh` creates `group_vars/all.yml` from the sample if it doesn't exist,
untracked and at mode 600, then shows what it's about to deploy:

```
 ------------------------------------------------------------------
  cluster     default/api-ocp-4f7lv-sandbox897-opentlc-com:6443/admin
  model       qwen3-4b                     gpu       g6e.4xlarge x1
  openrag     yes                          milvus    yes
  demos       yes (8 of 8)                 omnigent  yes
  hf_token    (not set)                    maas key  (set, 25 chars)
  aws keys    (not set)                    maas models 6
 ------------------------------------------------------------------
  Deploy with these? [Y/n]
```

**Check the `cluster` line is the cluster you mean**, then press Enter. `n`
walks through each setting instead: cluster, model, GPU type, OpenRAG and
Milvus, demos, Omnigent, and the credentials. On a first run it asks for any
credential that is still empty. Answers are saved to `all.yml`, so later runs
reuse them; secrets are never echoed or put on the command line.

A full run takes **about 90 minutes** on a fresh cluster, mostly waiting for
ODF, the GPU node and the model. It's safe to stop and run again: every step
is idempotent. At the end it prints every URL and credential. The same list
is on the dashboard's **Access** page, and `./run.sh --tags summary` reprints
it at any time.

---

## After the first run

Three things the run can't do for you:

1. **Gen AI playground.** RHOAI only creates the playground the first time
   someone opens it. Open **Gen AI studio** in the OpenShift AI dashboard once,
   then:
   ```bash
   ./run.sh --tags genai-playground
   ```
   Until you do, the playground and AutoRAG use RHOAI's own config, which is
   broken in five ways. [Why](docs/ai.md#genai-studio-playground-ogx).

2. **GitHub repositories in Omnigent.** Without a token, picking a repository
   in a session fails with `git clone … exit 128`, even for public repos.
   Supply your own token; don't commit it or paste it anywhere shared:
   ```bash
   oc create secret generic openshell-github-token -n openshell-poc \
     --from-literal=token='<your GitHub token>'
   ./run.sh --tags openshell,omnigent
   ```
   Then start a **new** Omnigent session. [Details](docs/agents.md#working-on-a-github-repository).

3. **A second GPU, if you want the GPU workbench.** With one GPU node, the
   served model takes the card and `rag-eval-workbench-0` stays **Pending**.
   That's expected. Set the GPU entry in `gpu_machinesets` to `replicas: 2`
   and re-run. [Details](docs/platform.md#gpu-worker).

To look inside OpenShell, run `tools/openshell-tui.sh`. Don't run
`openshell term` through a port-forward: from a laptop it silently shows
empty tables. [Why](docs/agents.md#watching-it-the-tui-and-the-cli).

---

## Everyday use

**Always run through `./run.sh`**, not `ansible-playbook`. It activates the
venv, installs the collections and keeps the [run log](#the-run-log). Any
argument skips the setup questions.

| To | Run |
|---|---|
| change settings (model, GPU, credentials…) | `./run.sh` and answer `n` |
| re-run one part | `./run.sh --tags <tag>` (see below) |
| reprint URLs and credentials | `./run.sh --tags summary` |
| check a cluster without changing it | `./run.sh --tags verify` |
| report problems without failing | `./run.sh --tags verify -e verify_fail_on_error=false` |
| refuse to run unless the API URL matches | `./run.sh -e ocp_expected_api=sandbox897` |
| run unattended (CI, nohup) | `RUN_SH_NO_PROMPT=1 ./run.sh` |

**Tags**, in the order the playbook runs them. Several can be combined
(`--tags openshell,omnigent`). Preflight checks always run.

| Tag | Role | Tag | Role |
|---|---|---|---|
| `operators` | operator subscriptions | `devspaces` | Dev Spaces |
| `odf` | ODF storage | `openrag` | OpenRAG |
| `service-mesh` | Istio, Kiali | `milvus` | Milvus, Attu |
| `gpu` | GPU nodes, NFD, NVIDIA | `openshell` | OpenShell |
| `network-observability` | flows + Loki | `genai-playground` | playground config fixes |
| `openshift-ai` | RHOAI, MCP server, MLflow | `omnigent` | Omnigent |
| `console` | console plugins | `dashboard` | Operations Dashboard |
| `bookinfo` | Bookinfo sample | `quay` | Quay |
| `gatus` | health checks | `ztwim` | SPIFFE/SPIRE |
| `model-serving` | the served model | `external-dns` | Cloudflare DNS |
| `litellm` | LiteLLM | `demos` | the seven demos |
| | | `verify` / `summary` | check / print results |

To resume after a failure, re-run from the role that failed, plus everything
after it. Earlier roles are already applied.

### The run log

Every run writes its full log to `logs/run-<timestamp>.log` on the run host
(gitignored; the last 20 are kept), and copies it to the cluster, refreshed
every minute and once at the end. So a failed run can be read **from any
machine with `oc` access**, without copying text out of a terminal:

```bash
oc get configmap ansible-run-log -n dashboard \
  -o jsonpath='{.data.status} exit={.data.exit_code} commit={.data.commit}{"\n"}'
oc extract configmap/ansible-run-log -n dashboard --keys=run.log --to=- | tail -60
```

`status` is `running`, `succeeded`, `failed` or `interrupted`. Credentials are
**removed** from the cluster copy: the summary's credential list and anything
shaped like a token. The local file keeps everything. `RUN_LOG_UPLOAD=0` keeps
the log local only.

---

## Troubleshooting

**Start with the run log** (above): the last `TASK [...]` before `fatal:` names
the role and the step. Then:

| Symptom | Cause | Fix |
|---|---|---|
| `helm` / `git` not found, seconds into the run | a prerequisite is missing | install it ([table](#before-you-start)) |
| run went to the wrong cluster | it follows `oc config current-context` | pin `ocp_context` in `all.yml`, or use `-e ocp_expected_api=…` |
| `InsufficientInstanceCapacity` at the GPU step | AWS has no capacity for that type in any zone | the role falls back to other types automatically; or choose another GPU in `./run.sh` → `n` |
| `failed calling webhook "servingruntime.kserve-webhook-server…"` … `x509: certificate signed by unknown authority` | KServe's webhook certificate still settling on a fresh RHOAI install | the model role now retries for ~2 minutes; on an older checkout, `git pull` or just re-run from `model-serving` |
| `namespaces "netobserv"` / `"omnigent" not found` | fixed bugs on a fresh cluster | `git pull` and re-run |
| `unsupported operand … NoneType` in the litellm role, or MaaS models missing | the run host's `python3` lacked PyYAML and setup wiped the MaaS entry (fixed) | `git pull`, then `./run.sh` with no arguments and enter the MaaS key again |
| `Refuse header auth together with managed sandboxes` | `omnigent_auth: true` in an older `all.yml` | delete that line from `all.yml`, or set it to `false` |
| Gen AI playground or AutoRAG: 401s, missing models, Docling picked | the playground config hasn't been corrected yet | open Gen AI studio once, then `./run.sh --tags genai-playground` |
| `rag-eval-workbench-0` Pending | one GPU card, already taken by the model | expected; add a second GPU node ([after the first run](#after-the-first-run)) |
| Omnigent: `Sandbox launch failed … git clone … exit 128` | no GitHub token | create `openshell-github-token`, re-run `openshell,omnigent`, new session |
| Omnigent: the model never answers, or `ContextWindowExceeded` | an old session from before a settings change, or a very long conversation | start a new session |
| Omnigent stopped responding just after a run | the run restarted its server | reload the tab; start a new session if one is stuck |
| Omnigent offers only one or two models | by design, only models that work through Claude Code | see [which models](docs/agents.md#which-models-agents-use) |
| `openshell term` shows no providers or sandboxes | the TUI times out over a slow port-forward | use `tools/openshell-tui.sh` |
| `broken pipe` in `oc port-forward` output | the client retrying on a slow link | harmless |

---

## Configuration

Settings live in **`group_vars/all.yml`**, which `./run.sh` creates from
`group_vars/all.yml.sample`. It's untracked so it can hold credentials. **Never
commit a key, token or pull secret.** `all.yml` is the only place they belong.
Every setting is explained in
[group_vars/all.README.md](group_vars/all.README.md).

The ones you're most likely to change:

| Setting | Default | What it does |
|---|---|---|
| `ocp_context` | empty (current context) | pin the cluster |
| `gpu_machinesets` | one `g6e.4xlarge` | GPU node types and counts |
| `model_preset` | `qwen3-4b` | which model to serve |
| `litellm_extra_models` | set by `./run.sh` | the MaaS endpoint and its models |
| `deploy_openrag`, `deploy_milvus`, `deploy_demos` | `true` | the RAG stack and demos |
| `deploy_omnigent` | `true` | Omnigent |
| `deploy_openshell` + `omnigent_sandbox_provider` | `true` + `openshell` | set both to `false` + `kubernetes` for plain-pod sandboxes |
| `deploy_ztwim`, `deploy_external_dns` | `false` | optional extras |

Settings not in the sample (role defaults, like `omnigent_litellm_models`)
are documented in each role's `defaults/main.yml`, which is authoritative.

---

## How the playbook is organised

```
ansible/
├── run.sh                    # entry point: setup questions, run log, then site.yml
├── site.yml                  # preflight checks, then the roles in order
├── group_vars/
│   ├── all.yml.sample        # every setting, copied to all.yml (untracked)
│   └── all.README.md         # what each setting does
├── lib/
│   ├── configure.sh          # the setup questions
│   ├── configure.test.sh     # their tests: ./lib/configure.test.sh, no cluster needed
│   └── runlog.sh             # the run log upload
├── tools/openshell-tui.sh    # OpenShell's TUI, run inside the cluster
├── docs/                     # component details
├── logs/                     # local run logs (gitignored)
└── roles/                    # one per component, in site.yml order:
      operators, odf, service_mesh, gpu_worker, nfd, network_observability,
      openshift_ai, console_plugins, bookinfo_demo, gatus, nvidia_gpu,
      model_serving, litellm, devspaces, openrag, milvus, openshell,
      genai_playground, omnigent, dashboard, quay, ztwim, external_dns,
      demos, verify, summary
```

The order matters. Storage comes before anything that claims a bucket,
LiteLLM before its consumers, OpenShell before Omnigent, verify and summary
last.

**Changing a setting?** Add it to `all.yml.sample` and describe it in
`all.README.md`. The sample is copied into every new `all.yml`, so it's how
a new setting reaches anyone.

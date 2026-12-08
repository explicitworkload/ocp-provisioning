# AI components

OpenShift AI, model serving, LiteLLM, the Gen AI playground, OpenRAG and Milvus - the pieces that serve and search with models - plus how the demos are deployed. Omnigent and OpenShell have their own page, [agents.md](agents.md).

- [OpenShift AI 3.5](#openshift-ai-35)
- [Model Serving](#model-serving)
- [GenAI Studio Playground (OGX)](#genai-studio-playground-ogx)
- [LiteLLM Proxy](#litellm-proxy)
- [OpenRAG — on by default](#openrag--on-by-default)
- [Why the OpenRAG chart is pinned](#why-the-openrag-chart-is-pinned)
- [Seeing what OpenRAG chunked](#seeing-what-openrag-chunked)
- [Milvus — on by default](#milvus--on-by-default)
- [Where Milvus keeps its data](#where-milvus-keeps-its-data)
- [Demos — on by default](#demos--on-by-default)

## OpenShift AI 3.5

Configures DSCInitialization, DataScienceCluster (v2 API), and OdhDashboardConfig with:
- KServe (Standard deployment mode) with external endpoints and bearer token auth
- OGX (GenAI Studio playground), AI Gateway, and MCP Lifecycle Operator
- Model registry, hardware profiles with GPU accelerator
- Auto-discovers cluster apps domain for GenAI Studio `clusterDomains` config
- OpenShift MCP Server deployment with cluster-wide read-only access

## Model Serving

Deploys one model, chosen with `model_preset`, using the pre-installed RHOAI
vLLM CUDA ServingRuntime on a GPU node. One name sets the image, the GPU
count, the context length and the resource limits together:

| Preset | Source | GPUs | Weights | Context | Native max | Instance needed |
|--------|--------|------|---------|---------|------------|-----------------|
| `qwen3-4b` | modelcar, bf16 | 1 | 8 GB | 32k | 40k | any GPU node |
| `qwen3-8b` | modelcar, bf16 | 1 | 16 GB | 40k | 40k | 48 GB card |
| `qwen3-14b` | modelcar, bf16 | 1 | 29 GB | 40k | 40k | 48 GB card |
| `qwen3.8-27b` | modelcar, bf16 | 4 | 56 GB | 256k | 256k | `g6e.12xlarge` |
| `qwen3.8-27b-fp8` | Hugging Face | 1 | 31 GB | 64k | 256k | 48 GB card + `hf_token` |

Context is sized per model against two separate ceilings, and set to what the
pair will actually carry rather than to a round number.

The first is `max_position_embeddings` from the model's own `config.json` —
the "native max" column. Going past it needs rope scaling, and vLLM refuses
to start without it. The dense Qwen3 models stop at 40960; `qwen3.8-27b` is
natively 262144, so it needs no rescaling to serve a quarter-million tokens.

The second is KV cache: vLLM will not start unless the cache holds one whole
`max_model_len` sequence, so context trades directly against VRAM at
`2 x full_attention_layers x kv_heads x head_dim x bytes` per token. Note
**full-attention** layers. `qwen3.8-27b` is a hybrid — only 16 of its 64
layers are attention at all (`full_attention_interval: 4`), and the other 48
are gated DeltaNet, whose state is a fixed ~148 MB per sequence however long
that sequence runs. So it costs 64 KB per token, not the 256 KB that counting
all 64 layers suggests, and a full 256k sequence is 16 GiB rather than 64.
Correcting that is what let these numbers go up. The flip side is that the
per-sequence state, not the cache, is what bounds concurrency: at vLLM's
default of 256 sequences it alone would want 37 GiB, so both 27B presets pin
`max_num_seqs` (128 on four cards, 16 on one).

Only `qwen3-4b` sits below its native length, and the card is why: the default
`g4dn.4xlarge` has a 16 GB T4, and 7.5 GiB of weights plus 4.5 GiB of KV at
32k is all of it. On a 48 GB card it will take 40960.

The run prints the whole budget before it creates anything — weights, KV at
the chosen context, and per-sequence state — against each instance you asked
for, so an over-ambitious context shows up as `DOES NOT FIT` rather than as a
pod that never becomes ready.

To push a dense model past 40960, Qwen document YaRN to 131072:

```bash
./run.sh -e model_max_model_len=131072 \
  -e '{"model_rope_override": {"rope_scaling": {"rope_type": "yarn",
       "factor": 4.0, "original_max_position_embeddings": 32768}}}'
```

Static YaRN applies at every length, so it costs some accuracy on short
prompts too — Qwen suggest enabling it only when long inputs are genuinely
expected. Neither 27B preset needs it.

**Tool-call and reasoning parsers are per-model, and a mismatch is silent.**
The dense Qwen3 models emit Hermes JSON inside `<tool_call>`; Qwen3.8 emits
Qwen's XML form, `<tool_call><function=name>`. Parse the second with `hermes`
and vLLM finds no tool call, returns `finish_reason: "stop"`, and leaves the
unparsed markup in `content` — so a caller that was waiting on a tool result
simply hangs, with nothing in any log to say why. This was seen in the Gen AI
playground against the MCP server: the model called `pods_top`, and the
answer never came. `qwen3_xml` fixes it. `--reasoning-parser=qwen3` is set
alongside so `</think>` stops leaking into `content`.

The modelcar catalog has no FP8 Qwen, so that preset pulls from Hugging Face
through KServe's `hf://` storage initializer and needs `hf_token`. Selecting
it without one fails before anything is created rather than after a 28 GB
download returns 401.

`--tensor-parallel-size` follows the preset's GPU count, so the four-GPU
preset actually shards rather than trying to load 55 GB onto one card.

The 27B presets are named `qwen38-27b-selfhosted` and
`qwen38-27b-fp8-selfhosted`, with the readable form in
`openshift.io/display-name`. A dot is not valid in a DNS-1123 object name,
and plain `qwen38-27b` would collide with the model the MaaS endpoint serves
through LiteLLM — the AI asset endpoint drops a remote model when an
InferenceService claims the same name or display name, so the remote one
would have vanished from the picker.

The InferenceService is configured with:
- External endpoint via `networking.kserve.io/visibility: exposed`
- Bearer token auth via `security.opendatahub.io/enable-auth`
- GenAI Studio integration via `opendatahub.io/genai-asset` label
- `Recreate` deployment strategy to avoid GPU contention during rollouts
- RBAC (ClusterRole + RoleBinding) for ServiceAccount-based token access
- Tool/function calling via `--enable-auto-tool-choice`, with the tool-call parser the preset needs (see above)

## GenAI Studio Playground (OGX)

The playground runs on an OGXServer that **RHOAI only creates the first time
someone opens Gen AI studio** in the dashboard - not during install, and not
by this playbook. So on a fresh cluster there is nothing to configure yet,
and the `genai_playground` role says so and skips. That is expected.

**After the first run:** open Gen AI studio once, then

```bash
./run.sh --tags genai-playground
```

That matters, because the config RHOAI generates for the playground was wrong
in five ways at once on sandbox544, and every one surfaced as an AutoRAG run
failing minutes in: no API key on the LiteLLM provider (every call 401), the
same provider declared a dozen times, Milvus missing from the Vector I/O
choices, a placeholder `fake` token, and Docling offered as a chat model. The
role reads RHOAI's output, corrects all five, and points the OGXServer at the
corrected copy, so RHOAI can keep regenerating its own without undoing the
fixes. Details: `roles/genai_playground/defaults/main.yml`.

The model serving role also prepares a **pgvector PostgreSQL** for the
playground's RAG - PVC-backed, with the `vector` extension installed and the
`gen-ai.opendatahub.io/pgvector` labels the provisioner looks for.

## LiteLLM Proxy

One OpenAI-compatible endpoint in front of every model the cluster can use,
so OpenRAG, the Gen AI playground, the Ops Dashboard, the demos and Omnigent
all see the same list. PostgreSQL holds its keys, budgets and usage; it is
exposed on an edge-TLS Route; the master key and UI password are generated
once and kept in cluster Secrets (the end-of-run summary prints them).

Where its models come from:

- **The cluster's own model** - whatever `model_preset` deployed, proxied
  from its InferenceService.
- **Extra OpenAI-compatible endpoints** from `litellm_extra_models` - in
  practice the `maas-rhdp` MaaS endpoint, whose key `./run.sh` asks for and
  whose model list it fetches from the endpoint itself. An entry with an
  empty key is skipped, and an empty `litellm_extra_models:` means no extra
  endpoints.
- **An Azure-hosted model** (`litellm_azure_model_name`), via a reusable
  credential, when the `azure-api-keys` Secret exists.

Every model is also published to Gen AI studio as an **AI asset endpoint**,
backed by a LiteLLM virtual key. Omnigent gets its own virtual key restricted
to the models that work through Claude Code; see [agents.md](agents.md).

## OpenRAG — on by default

Deploys [OpenRAG](https://github.com/langflow-ai/openrag) and its dependencies:
a three-node OpenSearch cluster, docling-serve for document conversion,
text-embeddings-inference serving `BAAI/bge-small-en-v1.5` on CPU, Langflow,
Postgres, and the OpenRAG chart itself.

Needs `helm` and `git` on the control host — `helm` is shared with the
Milvus role, `git` is needed by this one alone, to check the chart out.
Both are asserted in `site.yml`'s `pre_tasks` before the run touches the
cluster. On by default; `deploy_openrag=false` skips it.

Chat and embeddings both go through LiteLLM rather than straight to a model,
so OpenRAG, the Gen AI playground and the Ops Dashboard all serve the same
model list. The role reads the LiteLLM key from the cluster rather than
inheriting it, which is what makes `--tags openrag` runnable on its own.

Two deployment-specific details worth knowing, because neither is obvious
from the upstream project:

- **Langflow gets its own Route.** The "Edit in Langflow" buttons open the
  flow editor in a new tab, and upstream resolves that link through
  `LANGFLOW_PUBLIC_URL` before falling back to `same-host:7860` — a port
  nothing serves behind the OpenShift router. The chart's ingress block
  renders only its frontend and backend hosts, so the Route is created
  directly and the variable set to match. `openrag_expose_langflow=false`
  keeps Langflow in-cluster.
- **`openrag-backend` is made resolvable from the OpenSearch namespace.**
  OpenRAG authenticates per-user reads to OpenSearch with a JWT, and
  OpenSearch validates it by fetching OpenRAG's JWKS from
  `http://openrag-backend:8000/...` — a docker-compose hostname baked into
  the OpenSearch image. A bare service name resolves only within its own
  namespace, so without an ExternalName service pointing at the real one,
  the Knowledge page returns 401 and OpenRAG reports it as "OpenSearch
  rejected the credential", which is misleading: ingestion works, because
  that path uses basic auth.

## Why the OpenRAG chart is pinned

`openrag_git_version` is a release tag (`v0.8.0`), not `main`, and that matters
more than it looks.

The chart carries OpenRAG's starter flows, and **each flow embeds a snapshot of
its components' Python source**. The image carries the components that actually
execute. `LANGFLOW_ALLOW_CUSTOM_COMPONENTS=false`, so the server always runs its
own copy and ignores the flow's — which is the right security posture, but it
means the two must agree.

Track `main` and they drift, because `langflowai/openrag-langflow:latest` is
rebuilt far less often than the repo moves. Observed on sandbox3270: the chart's
flow was 8 days ahead of the image, so every run logged

> Custom components are disabled on this server … This run uses the server's
> component code instead of the code saved in the flow

and the newer code in the flow — a CJK normalisation fix for PDF text — never
ran at all.

**Do not fix this by clicking Update in the flow editor.** It rewrites the
node's type from `ext:openrag:<Class>@extra` to a bare `<Class>`, Langflow then
cannot resolve it to a bundled component, and the flow stops building entirely
with `custom components are not allowed`. A cosmetic warning becomes a dead
flow. Recovery is restoring the flow's previous `data` JSON.

At `v0.8.0` the chart's four starter flows embed code byte-identical to the
image's `custom_components/openrag/opensearch_multimodal.py`, so there is no
warning and no skew. When bumping, check the published image first and move the
tag and the image together — `opensearch_image_tag` is already on the same
release.

## Seeing what OpenRAG chunked

OpenRAG's Knowledge page lists documents. To see the *chunks* they were split
into, use OpenSearch Dashboards, which deploys with OpenRAG by default. Log
in as `admin` with the OpenSearch password the summary prints, then
**Discover** on the `documents` index.

To deploy it on a cluster that does not have it yet:

```bash
./run.sh --tags opensearch-dashboards -e deploy_openrag=true
```

Set `openrag_deploy_dashboards=false` to leave it out; it costs a Deployment
and 2 GB of limits. Note that the alternative to this UI is not "no UI" —
it is exposing OpenSearch's REST API on `:9200` through a Route and curling
the indices by hand, which publishes the admin API to do a job this already
does. Dashboards is the supported way in.

Each OpenSearch document *is* a chunk: `text`, `page`, `chunk_size`,
`chunk_overlap`, `filename`, the ACL fields OpenRAG enforces per user, and
the embedding vector. Note the mapping carries one vector field *per
embedding model* — `chunk_embedding` at 1536 dims alongside
`chunk_embedding_rhoai_bge_small_en_v1_5` at 384 — so which field is
populated tells you which model actually did the embedding.

Unlike Attu this needs no proxy in front: OpenSearch runs the security
plugin, so Dashboards serves its own login. Two things that will otherwise
cost an afternoon, both handled in the role: `OPENSEARCH_HOSTS` must be a
JSON **array** or it is silently ignored and Dashboards looks for
`localhost:9200`; and the pod must ask for `runAsUser: 1000` explicitly, or
OpenShift assigns an arbitrary UID that cannot execute the image's
entrypoint and it crash-loops on `Permission denied` with nothing naming SCC
as the cause.

The image tag must track the OpenSearch server's major line — both are
3.8.0 as shipped.

## Milvus — on by default

A vector database with [Attu](https://github.com/zilliztech/attu) as its UI,
published to RHOAI's **Gen AI studio → AI asset endpoints → Vector stores**.
Needs the `helm` CLI, like OpenRAG; set `deploy_milvus=false` to skip it.
Demo 1 exists to compare it against OpenSearch and demo 7 uses it as
AutoRAG's vector store, so turning it off leaves both with nothing to
measure.

```bash
./run.sh --tags milvus -e deploy_milvus=true
```

Milvus is **in no operator catalog** on OpenShift — not certified, not
community, not Red Hat — so the operator comes from the upstream zilliztech
Helm chart (pinned, `milvus_operator_version`) and carries no Red Hat support
path. That is the trade for having it.

It runs in `standalone` mode: one Milvus pod plus one etcd. Cluster mode would
be rootcoord/proxy/querynode/datanode/indexnode as separate deployments, which
on a sandbox demonstrates an architecture rather than a database. Milvus 2.6
embeds its own WAL (woodpecker), so neither mode needs Pulsar or Kafka.

Object storage is the cluster's **NooBaa**, claimed with an
`ObjectBucketClaim`, rather than the MinIO the chart would otherwise deploy —
one less MinIO and one less SCC argument. The OBC writes
`AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY` and Milvus reads
`accesskey`/`secretkey`, so the role copies them across. The S3 endpoint is
NooBaa's in-cluster HTTP port; see `milvus_s3_endpoint` for the TLS note.

**Three SCC bindings, each for a different reason.** None of these images were
built for OpenShift's restricted SCC:

| Workload | Needs | Why |
|---|---|---|
| operator | `nonroot-v2` | image asks for UID 65532, outside the namespace range |
| etcd | `nonroot-v2` | runs as UID 1001 with `fsGroup` 1001 |
| Milvus | `anyuid` | image declares no `USER`; `/milvus` is root-owned |

Only Milvus genuinely needs root, so it gets its own ServiceAccount and
everything else in the namespace stays non-root. The proper fix for that one
is a derived image doing `chgrp -R 0 /milvus && chmod -R g=u /milvus`, which
would run unmodified under `restricted-v2` — at the cost of a BuildConfig to
maintain across Milvus upgrades.

**Attu sits behind OpenShift's `oauth-proxy`** (`milvus_attu_auth`, on by
default). Attu has no authentication of its own and talks to Milvus with the
credentials Milvus has — none — so an open route would let anyone who found it
read and drop collections.

The proxy runs as a sidecar, the Service publishes only its HTTPS port so the
Route cannot reach Attu directly, the certificate comes from `service-ca` and
the Route reencrypts. The image is resolved from the cluster's own
`oauth-proxy` imagestream so it tracks the OpenShift version. Access is gated
on a SubjectAccessReview — as shipped, "can you `get` the `attu` Service in
its namespace", which admins pass and a random authenticated user does not;
widen or narrow it with `milvus_attu_oauth_sar`. Note that an unauthenticated
request returns **403 with the sign-in page in the body**, which is
oauth-proxy's normal behaviour rather than a misconfiguration.

Attu still listens on 3000 inside the pod, so it is reachable by pod IP from
within the cluster; a NetworkPolicy is the next step if that matters.

## Where Milvus keeps its data

Split, deliberately:

| Data | Where | ODF? |
|---|---|---|
| Segments (the bulk) | NooBaa bucket via `ObjectBucketClaim` | yes |
| etcd metadata | PVC, cluster default storage class | no — `gp3-csi`, AWS EBS |
| Milvus scratch | `emptyDir` | n/a, ephemeral |

The Milvus pod mounts no PVC at all. Only etcd has one, and its contents are
not incidental: collection schemas and segment indexes live there, so losing
it loses the database logically even though every segment is still in the
bucket. Set `milvus_etcd_storage_class: ocs-storagecluster-ceph-rbd` to put it
on ODF as well — but a storage class cannot be changed on an existing PVC, so
switching on a live cluster means deleting `data-milvus-etcd-0` and with it
every collection definition.

The vector store is registered under `gen-ai-aa-vector-stores`, which is one
of exactly three ConfigMap names the Gen AI BFF has compiled in. Note the
three do **not** share a schema: the MCP one is keyed by server name with a
JSON body, while this and the model endpoints are llama-stack shaped under a
single `config.yaml`. `vector_store_name` is what the tab displays —
`metadata.display_name` is read for models but not here, and without it the
row renders nameless. This registers the store with the dashboard; it is not
merged into the llama-stack distribution's own config, which still lists only
the built-in pgvector.

`milvus_embedding_model` and `milvus_embedding_dimension` must agree with each
other and with whatever writes the vectors — `bge-small-en-v1.5` is 384-wide.

## Demos — on by default

Seven demonstrations of what the platform can be shown doing, deployed as a
role rather than as a page of `oc` commands. They live in [`demos/`](../../demos/)
at the repo root, one directory each with a README and a presenter's
walkthrough; the role applies them.

```bash
./run.sh --tags demos
```

| # | Demo | Shows |
|---|------|-------|
| 1 | rag-eval | retrieval A/B: OpenSearch BM25 vs OpenSearch kNN vs Milvus |
| 2 | rag-judge | tracing plus LLM judges scoring answer quality |
| 3 | prompt-versions | Prompt Registry, three versions compared |
| 4 | tabular-mlops | sklearn grid, autologged, winner registered |
| 5 | model-serving | that registered model served on KServe |
| 6 | workbench | Jupyter, CPU and GPU |
| 7 | autorag | AutoRAG running demo 1's sweep automatically, over a far larger space |

`deploy_demos` gates the lot and each has its own switch
(`demos_rag_eval`, `demos_autorag`, …), all `true`. The role refuses to
proceed without MLflow, which every demo writes to.

**`demos_run_jobs`, also `true`, is the one worth understanding.** It
decides whether the Jobs are run or merely created. A demo that has never
run shows empty panels, which is worse than no demo at all — the
experiments, traces, judges and registered model only exist once something
has executed. It costs roughly ten minutes and some MaaS tokens.

**`demos_workbenches` is the one to think about.** The GPU workbench holds
its card for as long as it runs, idle or not, and it is pinned to whichever
GPU type the run provisioned. With a single GPU node the served model usually
has the card and the workbench stays Pending; see "Who gets which GPU" in
[platform.md](platform.md#gpu-worker).

Demo 5 needs demo 4 to have run — it serves what that one registers. Demos
1-3 need OpenRAG with an ingested corpus; demo 1 also needs Milvus. Demo 7
needs ODF for its buckets and the Gen AI playground as its Llama-stack
server, and is the only one whose run is started by hand, from the
dashboard — see [demos/autorag/README.md](../../demos/autorag/README.md),
which also lists the seven things that had to be fixed to make a run
finish.

Generation defaults to a MaaS model rather than the cluster's own GPU
model, so the demos survive the GPU node going away — which it did, twice,
while they were being written.

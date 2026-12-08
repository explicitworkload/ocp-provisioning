# Omnigent and OpenShell

Omnigent gives the cluster a web UI for coding agents (Claude Code, Codex,
OpenCode and others). OpenShell is the sandbox those agents run in. Both are
**on by default**.

- [Omnigent](#omnigent)
  - [Signing in](#signing-in)
  - [Where agent sessions run](#where-agent-sessions-run)
  - [Which models agents use](#which-models-agents-use)
  - [Working on a GitHub repository](#working-on-a-github-repository)
  - [Smart routing (off)](#smart-routing-off)
  - [What applying the role does to open sessions](#what-applying-the-role-does-to-open-sessions)
  - [Where this differs from upstream](#where-this-differs-from-upstream)
- [OpenShell](#openshell)
  - [Watching it: the TUI and the CLI](#watching-it-the-tui-and-the-cli)
  - [Providers](#providers)
  - [The kernel requirement](#the-kernel-requirement)
  - [Security posture](#security-posture)

## Omnigent

[Omnigent](https://omnigent.ai) is an open-source (Apache-2.0) *meta-harness*:
one server that runs agent CLIs behind a shared web UI, with policies,
sandboxing and live session sharing. It's at `omnigent-omnigent.<apps-domain>`.

```bash
./run.sh --tags omnigent        # deploy or update it on its own
```

It uses the cluster's **LiteLLM as its model gateway**, so agents need no
Anthropic or OpenAI key. Everything they call goes through LiteLLM to the
models this cluster serves.

### Signing in

With sandboxes on, which is the default, you sign in with **Omnigent's built-in
`admin` account**. Its password is generated on first boot and shown in the
end-of-run summary and on the Ops Dashboard's **Access** page (Secret
`omnigent-admin` in `omnigent`).

`omnigent_auth` follows `omnigent_sandboxes`. OpenShift sign-in, an
oauth-proxy passing your identity as a header, can't be combined with
sandboxes: header mode can't mint the token a sandbox's runner needs for its
callbacks, so every session would reach "host online" and then fail with
HTTP 401. Turn sandboxes off and Omnigent goes back to OpenShift sign-in. Set
`omnigent_auth: true` with sandboxes on and the role refuses to deploy,
rather than letting you find that out from a broken session.

### Where agent sessions run

`omnigent_sandbox_provider` picks the runtime, and it must agree with
`deploy_openshell`:

| | `openshell` (default) | `kubernetes` |
|---|---|---|
| set with | `omnigent_sandbox_provider: openshell` + `deploy_openshell: true` | `omnigent_sandbox_provider: kubernetes` + `deploy_openshell: false` |
| each session is | a sandbox under [OpenShell](#openshell) in `openshell-poc` | a plain Pod in `omnigent-sandboxes` |
| confinement | Landlock, seccomp, deny-by-default egress, brokered credentials | RBAC and the namespace only |
| Omnigent server image | aicatalyst fork `omnigent-server-openshell:v0.0.14` | upstream `omnigent-server-kubernetes:v0.18.0` |
| database | `omnigent_openshell` | `omnigent` |

The OpenShell path uses the aicatalyst team's fork because only it can attach
OpenShell providers to a sandbox. Without a provider, a sandbox can't reach
any model. The fork is on an older upstream base, so it gets its own database.
**Switching provider doesn't carry sessions across**: each database keeps
its own.

On the `kubernetes` path, upstream hardcodes each pod's UID to `1000660000`,
the user baked into its image, which OpenShift's default SCC refuses. The
role grants `nonroot-v2` to the sandbox namespace's `default` ServiceAccount.
`nonroot-v2` rather than `anyuid`, because `anyuid` allows no seccomp
profile and upstream always sets one. The pod still runs non-root with no
mounted token.

### Which models agents use

Omnigent sees only the models in **`omnigent_litellm_models`**, enforced by a
LiteLLM virtual key the role creates and keeps in step with that list. As
shipped:

| model | through Claude Code |
|---|---|
| `qwen36-35b-a3b` | answers and calls tools: the default model |
| `qwen38-27b` | answers and calls tools |

They're the only two of the cluster's models that passed Claude Code's real
request shape (a ~48k-token prompt, 16k output, a tool call). The others were
left out for a reason: they ignore tools, have too small a context window,
or fail the request outright. The measurements are in
`roles/omnigent/defaults/main.yml`. Re-test a model before adding it there.

Claude Code is configured for this cluster:

| setting | value | why |
|---|---|---|
| `ANTHROPIC_MODEL` | `qwen36-35b-a3b` | `omnigent_anthropic_model` |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | `16384` | Claude Code's default of 32k plus its ~33.5k-token prompt overflows a 64k window on every turn |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | `qwen36-35b-a3b` | its background jobs otherwise ask for `claude-haiku-…`, which nothing here serves |

A long conversation on a 64k model still fills up eventually. Once the history
passes roughly 49k tokens, requests fail again. Start a new session.

### Working on a GitHub repository

To pick a repository in a session, OpenShell needs a GitHub token. Its egress is
deny-by-default, so **even public repositories fail to clone without one**,
with `git clone … exit 128`. On the run host:

```bash
oc create secret generic openshell-github-token -n openshell-poc \
  --from-literal=token='<your GitHub token>'
./run.sh --tags openshell,omnigent
```

A read-only token is enough: fine-grained with *Contents: read*, or classic
with `repo` scope for private repositories. The role creates the
`sandbox-github` provider and Omnigent attaches it to every new sandbox. The
policy allows clone and fetch but **denies `git push`**, so agents can't push
even if the token could. Start a new session afterwards.

### Smart routing (off)

Omnigent can route each prompt, and each subagent a session spawns, to a
different model or harness. Setting `omnigent_routing_model` switches that on.
**It's off by default because no model on this cluster can do the
routing.** Omnigent's router asks a model to choose, through the Responses API,
within nine seconds, and reads the first item of the reply. Every chat model
here reasons first: it takes 12 to 26 seconds, and its first item is the
reasoning. LiteLLM drops the switch that turns reasoning off on that API, and
Mistral, which doesn't reason, has no Responses API. Left on, every first
message would wait nine seconds for a router that always fails. Turn it on
once a model can answer that call with a plain message inside nine seconds.

### What applying the role does to open sessions

Most changes to the omnigent role **restart the Omnigent server**, because the
server reads its sandbox config only at startup. The restart drops open
sessions and any pending approval prompt. After an apply, reload the tab, and
start a **new** session to pick up new models, credentials or providers.
Existing sandboxes keep what they started with.

### Where this differs from upstream

- **Admin credentials** are written inside the artifacts volume
  (`/data/artifacts/admin-credentials`). Upstream writes them outside it,
  where they're lost on restart, and on OpenShift the write fails outright.
- **A startupProbe**, so first-boot database migrations aren't killed
  half-way, which leaves a half-applied schema and a crash loop.
- **Pinned versions**: `v0.18.0` upstream and `v0.0.14` for the fork, never
  `latest`. This software runs model-written code with real credentials.

## OpenShell

[NVIDIA OpenShell](https://github.com/NVIDIA/OpenShell) sandboxes AI agents
with kernel-level policy: Landlock on the filesystem, seccomp on syscalls, and
a deny-by-default egress proxy that **brokers credentials**, so the agent holds
placeholders rather than keys. It's here for Omnigent, and on by default. It
needs the **`helm` CLI** on the run host.

The role checks the kernel, installs the kubernetes-sigs **Agent Sandbox**
controller (cluster-scoped: one CRD plus a controller in
`agent-sandbox-system`), installs the **gateway** chart (0.1.4) in
`openshell-poc`, aliases the sandbox image's expected LiteMaaS hostname onto
this cluster's LiteLLM, creates the providers, and registers the gateway for
the Omnigent server. It follows the aicatalyst team's working POC
([omnigent-poc](https://github.com/aicatalyst-team/omnigent-poc)). The few
deliberate differences are marked `DIVERGES` in
`roles/openshell/defaults/main.yml`.

The sandbox image (`quay.io/aicatalyst/omnigent-host-openshell:v0.1.19`)
carries the egress policy baked in, so changing what a sandbox may reach means
building an image.

### Watching it: the TUI and the CLI

```bash
ansible/tools/openshell-tui.sh            # OpenShell's TUI, run inside the cluster
ansible/tools/openshell-tui.sh --delete   # remove its helper pod when done
```

**Don't run `openshell term` on your laptop through a port-forward.** The TUI
gives up on slow requests and silently draws empty tables ("No providers
found", "No sandboxes"). Through a port-forward from a laptop, each call took
2.2 seconds, against 22 ms inside the cluster. The script keeps a small pod
beside the gateway and opens the TUI there. It holds no credentials.

The CLI is patient and works fine through a port-forward:

```bash
oc port-forward -n openshell-poc svc/openshell 18080:8080   # in one terminal
openshell provider list                                      # in another
openshell sandbox list
openshell logs <sandbox>
```

`broken pipe` lines in the port-forward's output are the client retrying on a
slow link, not a failure.

### Providers

A provider is one credential the gateway brokers, plus the hosts it may be
sent to. Providers don't attach automatically, and a sandbox with none
attached can't reach any model.

| provider | created when | lets a sandbox reach |
|---|---|---|
| `sandbox-litemaas` | always | this cluster's LiteLLM, brokering its key |
| `sandbox-github` | Secret `openshell-github-token` exists | GitHub, for clone and fetch only (see [above](#working-on-a-github-repository)) |

The names are `<openshell_provider_prefix>-<profile>`, and the prefix is
`sandbox`. A cluster deployed before that changed may also have
`sandbox544-litemaas`. The provider Job copes with it, and once nothing is
attached you can remove it with `openshell provider delete sandbox544-litemaas`.

### The kernel requirement

OpenShell's upstream docs say it needs kernel 5.19+, and therefore that
OpenShift needs an irreversible migration to RHCOS 10. **It doesn't.** Red Hat
backported Landlock: OCP 4.22 on RHCOS 9.8 reports **Landlock ABI 6**
(mainline 6.12 level) on its 5.14 kernel. The role asks the kernel directly
and refuses below ABI 2, rather than trusting a version number.

### Security posture

- The **gateway runs as root**, with `anyuid` granted to its own
  ServiceAccounts only, matching the POC.
  `openshell_run_as_root: false` is the stricter alternative.
- The gateway is **plaintext and unauthenticated, with no Route**. It's
  reachable only inside the cluster, and its only client is the Omnigent
  server. On a shared cluster that's a real exposure, and it should become
  TLS plus OIDC. See `openshell_disable_tls`.
- Like the provider Job's CLI and the TUI script, the Agent Sandbox controller
  is **fetched from GitHub**, so it needs mirroring before the cluster goes
  air-gapped.

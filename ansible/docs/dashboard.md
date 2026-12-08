# Operations Dashboard and public DNS

The Flask dashboard the playbook builds from `dashboard/`, how you sign in to it, the node resiliency tests, and the optional Cloudflare DNS that gives it and Dev Spaces a public name.

- [Operations Dashboard](#operations-dashboard)
- [Dashboard password](#dashboard-password)
- [Node resiliency testing](#node-resiliency-testing)
- [External DNS (Cloudflare) — optional, off by default](#external-dns-cloudflare--optional-off-by-default)
- [Cloudflare API token](#cloudflare-api-token)

## Operations Dashboard

A self-service operations dashboard built with Flask and deployed via OpenShift BuildConfig from this repo's `dashboard/` directory. Exposed at `dashboard.<apps-domain>`.

**Authentication — `dashboard_auth_mode`, default `oauth-proxy`.** You sign in
with your OpenShift identity; the app's own password login is turned off. The
integration is one line of behaviour: the app's `login_required` decorator
passes straight through when `DASHBOARD_PASSWORD` is empty, so the role blanks
it and the proxy becomes the only login rather than a second one stacked in
front. No shared password then exists, and the summary stops printing one.

Set `dashboard_auth_mode=password` for the old behaviour — the app's own login
page with a generated password. That is also the rollback if SSO misbehaves:

```bash
./run.sh --tags dashboard -e dashboard_auth_mode=password
```

In `oauth-proxy` mode the Service publishes **only** the proxy's HTTPS port, so
neither Route can reach the app directly; the certificate comes from
`service-ca` and the Routes reencrypt. Access is gated on a SubjectAccessReview
for **`patch` on MachineSets** (`dashboard_oauth_sar`) rather than a softer
"can you read this Service" check — this dashboard scales MachineSets, deletes
Machines, shifts mesh traffic and can shut the cluster down, and the proxy
should not hand anyone authority they do not already hold.

Three things that are easy to get wrong and are handled in the role: **both**
Routes need their own `oauth-redirectreference` annotation (miss the
custom-domain one and its login silently never completes); the annotation goes
on the **`default`** ServiceAccount, because the role already binds all four of
the dashboard's ClusterRoles to it; and the session secret is generated once
and read back, since regenerating it would invalidate every live session.

Caveats worth knowing. An unauthenticated request returns **403 with the
sign-in page in the body** — that is oauth-proxy's normal behaviour, not a
fault. The app still listens on 8080 inside the pod, so it is reachable by pod
IP from within the cluster; a NetworkPolicy is the next step if that matters.
And `/logout` hits the proxy's `/oauth/sign_out`, which ends the session with
*this dashboard* but not with the cluster — the OpenShift SSO cookie survives,
so signing back in usually will not re-prompt. A full logout would need a POST
to the OAuth server's `/logout`, which answers 405 to a redirect's GET.

Features:
- **Sidebar navigation** — Dashboard, Platform Admin, AI, Health, Access, Help, and Logout
- **Traffic generator** — burst mode (fixed request count) or sustained mode (continuous for up to 60 minutes) with configurable concurrency (1–50 threads)
- **Traffic shifting** — route traffic across Reviews v1/v2/v3 by percentage for canary deployment demos
- **Fault injection** — inject delays or HTTP errors into the ratings service to test resilience
- **Circuit breaker** — limit connections to the reviews service to demonstrate cascading failure prevention
- **Request timeout & retries** — set timeouts and auto-retries on the reviews service
- **Platform Admin** — view and scale worker/GPU MachineSets, node status, cluster shutdown (separate page)
- **Resiliency testing** — select one or two worker nodes and **Stop** them (powers the EC2 instance off so the node goes NotReady), **Start** them again, or **Destroy & Rebuild** (deletes the Machine so its MachineSet provisions a replacement). Control-plane nodes are refused
- **AI Assistant** — summarization and chat with models served via LiteLLM, MCP server discovery and tool use for live cluster interaction (separate page)
- **Floating task log** — pinned bottom-right panel with live progress, toast notifications for all actions
- **Access page** — every URL and generated credential for the cluster, the same set the `summary` role prints. Passwords are masked, with show/copy per row. It reads a single Secret, `ops-dashboard-summary`, published by the `summary` role; a `resourceNames`-scoped Role grants the dashboard `get` on that one object, so it gains no ability to read secrets generally. Re-run `./run.sh --tags summary` after rotating anything
- **Help page** — built-in guide with demo scenarios for each feature
- Links to Gatus health monitor

## Dashboard password

**There is none by default.** `dashboard_auth_mode` defaults to `oauth-proxy`,
so you sign in with your OpenShift identity (see above). A password only exists
in `password` mode, where it is generated once, kept in the
`ops-dashboard-auth` Secret, and reused on later runs rather than rotated.

```bash
# switch to the password login (also the rollback if SSO misbehaves)
./run.sh --tags dashboard -e dashboard_auth_mode=password

# read the current password
oc get secret ops-dashboard-auth -n dashboard -o jsonpath='{.data.password}' | base64 -d
```

To set your own, change the Secret and restart the dashboard:

```bash
oc create secret generic ops-dashboard-auth -n dashboard \
  --from-literal=password="new-password" \
  --from-literal=secret-key="$(oc get secret ops-dashboard-auth -n dashboard -o jsonpath='{.data.secret-key}' | base64 -d)" \
  --dry-run=client -o yaml | oc apply -f -
oc rollout restart deployment/ops-dashboard -n dashboard
```

The end-of-run summary and the dashboard's **Access** page show it either way.

## Node resiliency testing

The dashboard's Platform page can simulate node failure:

| Action | Mechanism | Credentials needed |
|--------|-----------|--------------------|
| Destroy & Rebuild | Deletes the `Machine`; its MachineSet provisions a replacement | None — Kubernetes RBAC only |
| Stop / Start | `ec2:StopInstances` / `ec2:StartInstances` on the backing instance | AWS key (below) |

Destroy & Rebuild works out of the box. Stop/Start needs an AWS key with `ec2:DescribeInstances`, `ec2:StopInstances` and `ec2:StartInstances` — the cluster's own machine-api credential is **not** reused, since the standard OpenShift IAM policy grants run/terminate but not stop/start:

`./run.sh` asks for this key in its setup questions and saves it to
`group_vars/all.yml` (untracked, mode 600) as `dashboard_aws_access_key_id`
and `dashboard_aws_secret_access_key`. To add it later, run `./run.sh` with no
arguments and answer that question, or set the two values in `all.yml`, then:

```bash
./run.sh --tags dashboard
```

Without it, Stop/Start returns a clear "credentials lack ec2:StopInstances" error and the rest of the dashboard is unaffected. Control-plane nodes are always refused, and at most two nodes can be targeted at once.

## External DNS (Cloudflare) — optional, off by default

Watches OpenShift Routes and publishes matching records to a Cloudflare zone (`kubernetes.day`), so any Route whose host falls in that zone gets a DNS record without manual Cloudflare edits.

This role is **disabled by default** and runs **last** in the playbook, after every Route it might publish already exists. Enable it explicitly:

Put the token in `group_vars/all.yml` as `cloudflare_api_token` (the file is
untracked; a value passed with `-e` would be visible in the process table),
then:

```bash
./run.sh --tags external-dns -e deploy_external_dns=true
```

> **Why not the Red Hat External DNS Operator?** That operator only supports AWS, GCP, Azure, BlueCat and Infoblox — its `ExternalDNS` CRD has no Cloudflare provider. This role therefore deploys upstream ExternalDNS directly, which does support Cloudflare.

Records are owned via a TXT registry keyed to the cluster's infrastructure name, so ExternalDNS only ever modifies records it created. The API token is **never stored in the repo** — Ansible writes it to the `cloudflare-credentials` Secret in the `external-dns` namespace (see [Cloudflare API token](#cloudflare-api-token)).

## Cloudflare API token

ExternalDNS needs a Cloudflare API token with **Zone:Read** and **DNS:Edit** on the managed zone. Create it at Cloudflare → My Profile → API Tokens, then pass it at runtime — **do not commit it**:

Supply it as described under [External DNS](#external-dns-cloudflare--optional-off-by-default) above - **do not commit it**.

Ansible stores the token in the `cloudflare-credentials` Secret in the `external-dns` namespace and the deployment reads it from there — it is never written to disk in this repo.

Routes whose host falls inside `external_dns_domain` are published automatically. The dashboard's `dashboard28.kubernetes.day` Route is one of them.

### TLS and the Cloudflare proxy

The cluster's default wildcard certificate only covers `*.apps.<cluster>`, so it does not match `dashboard28.kubernetes.day`. Records are therefore published **proxied** (orange cloud, `external_dns_cloudflare_proxied: true`) — Cloudflare terminates TLS with its own certificate for the zone, so the browser sees a valid cert.

> **Set the zone's SSL/TLS mode to "Full".** Cloudflare still has to reach the origin, and the OpenShift router serves HTTPS with a certificate that does not match this hostname:
>
> | Mode | Result |
> |------|--------|
> | **Full** | ✅ Cloudflare connects over HTTPS without validating the origin cert — correct for this setup |
> | Full (strict) | ❌ Fails — the router's cert does not match `kubernetes.day` |
> | Flexible | ❌ Redirect loop — Cloudflare calls the origin over HTTP and the Route redirects back to HTTPS |

To publish a plain unproxied record instead (grey cloud, direct to the router, with a browser cert warning), set `external_dns_cloudflare_proxied: false`.

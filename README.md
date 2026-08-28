# GitHub Actions + Private Networking: Options, Trade-offs & Discovery Questions

A decision aid for the recurring customer request that arrives as *"we need GitHub Actions to work with Private Link."*

**Last verified:** 28 August 2026 against GitHub Docs. Networking requirements change frequently — re-check the [Sources](#sources) before quoting anything here in a customer deliverable.

---

## 1. Start here: the request is almost always mis-worded

"Private Link" is an Azure product name. **GitHub SaaS does not expose an Azure Private Link endpoint.** The feature customers usually want is called **Azure private networking for GitHub-hosted runners** (informally "VNET injection").

Work out which of these the customer actually means before designing anything.

| # | What they might mean | Direction | Answer |
|---|---|---|---|
| **A** | Runners must reach *our* private resources (ACR, Key Vault, SQL, AKS API, on-prem Artifactory) | GitHub → customer network | ✅ Options 1–7 below. |
| **B** | Our network must reach github.com / GHE.com over a private endpoint | Customer network → GitHub | ⚠️ No private endpoint exists for GitHub SaaS. See below. |
| **C** | Deployments fail because the target is behind a private endpoint | GitHub → customer network | ✅ A symptom of A, not a separate requirement. |

**On requirement B — be precise rather than dismissive.** There is no Azure Private Link service for `github.com` or `GHE.com`. But "no private endpoint" is not the same as "nothing can be done":

- If the control permits **controlled public egress**, a forward proxy plus domain allow-listing usually satisfies it. Confirm against the actual control text, not the summary.
- If **all public connectivity is categorically prohibited**, GitHub SaaS cannot meet that requirement. **GitHub Enterprise Server (GHES)** — self-hosted in the customer's own network — is the product answer, and should at least be named. Otherwise the customer needs a documented control exception.

> The most valuable thing you can do in discovery is separate A from B. Finding out in week six that the customer meant B is expensive.

---

## 2. Gate zero: is the workflow code trusted?

**Ask this before selecting any option that attaches a runner to the network.** It is the most commonly skipped question and the most damaging to get wrong.

Ephemeral runners prevent *persistence* between jobs. They do **not** prevent a malicious or compromised workflow from scanning, pivoting or exfiltrating during the one job it is legitimately allowed to run. A network-attached runner is a foothold inside the network boundary for the duration of that job.

Treat as high risk:

- Public repositories, and any `pull_request_target` or fork-PR execution.
- Any repository where contributors can modify workflow files.
- Unpinned third-party actions and unvetted transitive dependencies.
- Runner groups shared broadly across an org.

If any apply, do **not** grant broad private-network reachability. Instead: scope runner groups to specific trusted repositories, require approval for workflow changes, use protected environments, pin actions to SHAs, restrict egress to a least-privilege destination list — or use an operation-level broker (Option 5) or a pull-based model (Option 7) so CI never gets a network route at all.

---

## 3. The seven options

### Option 1 — Larger runners with static IP ranges *(no VNET)*

Often overlooked, and frequently the right answer. GHEC customers can assign larger runners static IP ranges from GitHub's pool, then allow-list those ranges at the perimeter firewall.

**Pros**
- **By far the simplest.** No subnet, no delegation, no network team change window.
- Solves the very common real requirement: *"our firewall needs to know where CI is coming from."*
- Each runner pool autoscales to its max concurrency behind **one shared range** — no need to add runners just to add concurrency.
- Fully managed compute; keeps the hosted-runner security model.

**Cons**
- **GHEC only.** Not available on Team.
- **Maximum 10 pools** with static ranges across all larger runners (more by support request).
- **Ranges are deleted after 90 days of non-use and cannot be recovered** — a genuine operational trap for seasonal or DR-only pipelines.
- Not available for macOS larger runners.
- **Mutually exclusive with VNET injection** — you get static IPs *or* VNET injection, never both.
- Only helps if the target is reachable over the internet. Useless for a target that has no public listener at all.
- Larger-runner per-minute premium applies.

**Best for:** The target *is* internet-reachable but firewalled, and the requirement is really "allow-list our CI." Always evaluate this before designing a VNET.

---

### Option 2 — Azure VNET injection (GitHub-hosted larger runners)

GitHub deploys the runner's network interface card (NIC) into a subnet *you* delegate. The runner behaves like an internal Azure VM — your routes, NSGs, ExpressRoute, DNS and flow logs apply to it.

**Pros**
- No runner VMs to patch, scale or capacity-plan; GitHub manages compute lifecycle and base images.
- Ephemeral, clean VM per job — preserves the hosted-runner security model.
- Traffic to private targets originates from **your delegated subnet's CIDR**, which internal firewalls *can* allow-list. (This is the private-side answer to "we need a known source"; see the caveat in Option 1 for internet-side.)
- Reaches on-prem and other clouds too, wherever the VNET's routing already goes (ExpressRoute, VPN, peering).
- Available on **Team and Enterprise** at org level — a common misconception is that it is GHEC-only.
- Scoped per runner group, so network blast radius can differ per team.
- Failover subnet in a second region supported (public preview, manual cutover).

**Cons**
- **Larger runners only** (2–64 vCPU, Ubuntu and Windows). No standard runners, **no macOS**. Per-minute cost increase.
- **No static public IP.** Dynamic only, and mutually exclusive with Option 1. Public-internet egress needs an explicitly configured NAT Gateway or Azure Firewall to be stable.
- **TLS interception is incompatible.** Runner VMs do not trust your intermediate CA. Custom images *may* let you install it, but you must then validate every runtime's trust store (OS store, Node, Python, Java, Git, Docker) and own image currency — do not promise this as a simple fix.
- Region-limited (25 regions; 4 for GPU, 8 for arm64). The **delegated subnet** must be in a supported region — the *target* does not.
- Subnet must be empty, delegated to `GitHub.Network`, sized at max concurrency **+30%**.
- Needs Subscription Contributor + Network Contributor to configure, and adds two enterprise applications to the tenant (`GitHub CPS Network Service`, `GitHub Actions API`) — usually its own approval process.
- **GitHub cannot block inbound to the NIC.** `AllowVNetInBound` applies because it is your VNET; you must add an explicit deny.
- **You still own a lot:** subnet capacity, routes, DNS, NSGs, egress/NAT, lateral-movement controls, logging, custom images. "Managed" applies to the compute, not the network.
- Couples CI availability to one Azure region unless failover is designed.

**Best for:** Azure-centric customers on Team/Enterprise needing genuine network reachability, with a network team able to delegate a subnet, and no TLS interception on that path.

---

### Option 3 — Self-hosted runners on Azure VMs / VMSS

You own the machines, inside your own network.

**Pros**
- Runs in any adequately connected network — any cloud, any region, on-prem.
- Full control: configured stable egress, custom images, pre-installed and licensed tooling, specialist hardware.
- Compatible with TLS interception (you control the trust store).
- No larger-runner premium; can be cheaper at sustained high utilisation with reserved or spot capacity.

**Cons**
- **You own everything:** patching, image hygiene, autoscaling, capacity, monitoring, cost.
- **Not air-gapped.** A runner registered to github.com/GHE.com still needs outbound access to GitHub — `github.com`, `api.github.com`, `*.actions.githubusercontent.com`, artifact/cache blob storage, update endpoints and more. Restricted egress is not an air gap. True isolation means GHES.
- Persistent runners risk cross-job contamination. Ephemeral + JIT registration is strongly recommended and is additional work.
- **Version treadmill:** runners must be ≥ v2.329.0, enforced from March 2026. Stale fleets get cut off.
- Scale-to-zero is possible but **you build or buy it** — event-driven autoscaling plus JIT registration.
- Autoscaling controllers typically need a **long-lived GitHub App credential or PAT** to mint registration tokens.
- Idle VMs waste money; under-provisioning creates queue times developers notice immediately.
- macOS requires customer-controlled Apple hardware or a third-party provider — Azure does not offer it.

**Best for:** Multi-cloud or on-prem estates, hard TLS-interception constraints, specialist hardware, or customers already doing this well.

---

### Option 4 — Actions Runner Controller (ARC) on Kubernetes

Kubernetes-native autoscaling ephemeral runners.

**Pros**
- Genuine runner scale-to-zero; pods are ephemeral by design.
- Reuses existing Kubernetes operational capability, policy and container supply-chain controls.
- Sits naturally inside a private AKS cluster alongside private endpoints.
- Efficient bin-packing — can be compute-efficient at sustained scale.

**Cons**
- **Highest operational complexity here.** You are running a Kubernetes controller as CI infrastructure, and it needs real in-house Kubernetes maturity.
- **Do not co-locate CI runners with production workloads.** Repository-controlled code running in a shared cluster can reach node credentials, caches, service-account tokens, the Kubernetes API and adjacent workloads. Use a dedicated cluster, or at minimum strongly isolated node pools, identities, network policies and secret boundaries.
- **"Cheapest at scale" is not defensible** once you include the always-on cluster and controller footprint, isolation, egress, image maintenance, caching and platform operations.
- **Runner execution is Linux-container based.** No Windows or macOS host jobs. (Workflows can still deploy to or test against non-container targets.)
- Container builds need a deliberate mode — privileged DinD, rootless tooling, remote builders, or ARC's Kubernetes/container-hook mode — each with its own security and storage trade-offs. Privileged DinD is a frequent security-review blocker.
- **The controller normally holds a long-lived GitHub App credential or PAT** in the cluster.
- You still own runner version currency and image maintenance.

**Best for:** Platform teams with genuine Kubernetes maturity who can run CI on a properly isolated cluster.

---

### Option 5 — API gateway with OIDC

Rather than putting a runner in the network, expose a narrow authenticated door at the edge. The workflow presents a short-lived OIDC token; the gateway validates claims and acts on its behalf.

**Pros**
- **No long-lived workflow credentials.** Tokens are short-lived and claim-scoped (repo, ref, environment).
- Smallest attack surface of any option — you expose specific *operations*, not network reachability. This is the safest choice when workflow code is not fully trusted.
- Stateless and horizontally scalable.
- Runner-OS agnostic; works from standard hosted runners with no larger-runner premium.

**Cons**
- **You build and operate it.** GitHub's [reference implementation](https://github.com/github/actions-oidc-gateway-example) is explicitly not production-ready.
- Not "no infrastructure changes" — production use needs ingress, TLS, firewall/APIM configuration, authorization logic, rate limiting, logging, monitoring, availability engineering and an on-call owner.
- Only fits API-shaped interactions. It will not help `terraform apply` against a private endpoint, or a package restore from an internal registry.
- **Claim validation is a genuine footgun.** A weak `sub`/`iss`/`aud` policy can authorise unintended GitHub organisations, repositories, refs or workflows. Validate issuer, audience *and* the full repository/ref/environment claim set.

**Best for:** A small, well-defined set of internal API operations — especially where workflow code is not fully trusted.

---

### Option 6 — Network overlay (WireGuard or Tailscale)

Run a VPN client on the runner, peered into the private network. These two are usually lumped together but differ materially.

**WireGuard (raw)**
- Needs a reachable peer endpoint — public IP/port, gateway port-map, or dynamic DNS.
- **No NAT traversal.** Usually means exposing something to the internet.
- Requires UDP egress.
- Long-lived keys stored as Actions secrets — exactly the secret sprawl OIDC removes.

**Tailscale**
- **NAT traversal built in**; no exposed port required.
- Attempts direct UDP but **falls back to DERP relay, commonly over HTTPS** — so blocked UDP does not categorically rule it out, though it costs latency and throughput.
- Supports OAuth clients and ephemeral auth keys, so it need not inherit WireGuard's long-lived-key problem.
- Fastest option to prove a concept — a single workflow step.
- Adds a third-party dependency in the CI trust path.

**Shared cons**
- Point-to-point by default; HA and throughput are yours to engineer. Broad reachability requires a subnet router, which widens the blast radius considerably.
- Another moving part in the CI critical path.
- Raw WireGuard in particular rarely survives an enterprise security review as a production pattern.

**Best for:** Proofs of concept, pilots and lower environments. Tailscale is defensible in production with ephemeral auth and a tightly scoped subnet router; raw WireGuard usually is not.

---

### Option 7 — Pull-based deployment (GitOps / broker)

Invert the direction: CI never enters the network. An agent *inside* the boundary pulls signed artefacts or desired state and applies them — Flux/Argo CD, a queue consumer, or a purpose-built deployment worker.

**Pros**
- **CI gets no network route in at all.** Structurally the smallest trust boundary of any option here.
- No inbound path, no VPN, no delegated subnet, no runner in the network.
- Works from standard hosted runners — no larger-runner premium.
- Strong audit story: the agent authenticates, the artefact is signed, the action is logged inside the boundary.
- Unaffected by TLS interception, static IP and region constraints.

**Cons**
- **Only fits deploy-shaped work.** Does not help a build that must reach an internal package registry, or an integration test against a private database.
- Asynchronous — no direct pass/fail in the workflow without extra feedback plumbing, which developers dislike.
- Requires an agent inside the network, with its own lifecycle, credentials and monitoring.
- Often a real change to how teams deploy, not just a networking change — so it carries organisational cost.

**Best for:** Deployment scenarios, especially Kubernetes. **Ask early whether the target can pull**, before designing any network path.

---

## 4. Comparison at a glance

Read this as directional. Several cells are "possible with deliberate design" rather than yes/no.

| | 1. Static-IP LR | 2. VNET inject | 3. Self-hosted VM | 4. ARC/K8s | 5. OIDC GW | 6. Overlay | 7. Pull-based |
|---|---|---|---|---|---|---|---|
| Ops burden | **Very low** | Low | High | Very high | Medium | Low | Medium |
| Time to value | **Hours** | Days | Days–weeks | Weeks | Weeks | Hours | Weeks |
| Full network reachability | ✗ | ✓ | ✓ | ✓ | ✗ (ops only) | ✓ via subnet router | ✗ (pull only) |
| Stable source to **internet** target | ✓ native | Needs NAT GW/firewall | Needs configured egress | Needs configured egress | Gateway IP | Via stable exit node | n/a |
| Stable source to **private** target | n/a | ✓ subnet CIDR | ✓ | ✓ | n/a | Overlay range | n/a |
| TLS interception OK | n/a | ✗ (custom image, validate) | ✓ | ✓ | ✓ | ✓ | ✓ |
| Long-lived **workflow** secret | None | None | None | None | **None** | WG: yes / TS: no | None |
| Long-lived **control-plane** cred | None | None | Usually (autoscaler) | Usually (App/PAT) | n/a | Key/OAuth client | Agent cred |
| Runner OS | Ubuntu/Win/mac | Ubuntu/Win only | Any (mac needs Apple HW) | Linux containers | OS-agnostic | OS-agnostic | OS-agnostic |
| Scale to zero | ✓ | ✓ | Customer-engineered | Pods ✓ / cluster ✗ | n/a | Peer stays up | n/a |
| Safe with untrusted code | ✓ | ✗ | ✗ | ✗ | ✓ | ✗ | ✓ |
| Plan required | **GHEC** | Team/Ent | Any | Any | Any | Any | Any |

---

## 5. Decision guide

```
Is the ask "our network → GitHub privately"?
  ├─ Yes, and controlled public egress IS acceptable → proxy + domain allow-list.
  ├─ Yes, and public egress is categorically banned  → GHES, or a control exception.
  └─ No ↓

Can untrusted code run on this runner?
(public repo, fork PRs, contributors editing workflows, unpinned actions)
  └─ Yes → Do NOT attach a runner to the network.
           Use OIDC gateway (5) or pull-based (7), or first
           lock down runner-group scope, environments and action pinning.
  └─ No ↓

Can the target simply PULL instead? (GitOps, queue, agent)
  └─ Yes → Pull-based (7). Smallest trust boundary. Ask before designing a network.
  └─ No ↓

Is the target internet-reachable, just firewalled?
  └─ Yes, and on GHEC → Static-IP larger runners (1). Simplest thing that works.
  └─ No / not GHEC ↓

Is it a handful of API operations rather than real network access?
  └─ Yes → OIDC gateway (5).
  └─ No ↓

Is TLS break-and-inspect mandatory on that path?
  └─ Yes → Self-hosted (3) or ARC (4). VNET injection needs a custom image
           with every trust store validated — treat as a project, not a setting.
  └─ No ↓

Do jobs need macOS, or a non-Azure runner location?
  └─ Yes → Self-hosted (3).
  └─ No ↓

Can every target be reached from a dedicated subnet in a SUPPORTED Azure region,
with the required DNS, routes, peering/VPN/ExpressRoute and non-overlapping space?
(Note: the SUBNET must be in a supported region — the target need not be.)
  └─ No → Self-hosted (3) or ARC (4).
  └─ Yes ↓

Is the RTO compatible with single-region CI and public-preview MANUAL failover?
  └─ No → Design and validate multi-region first, whichever option you choose.
  └─ Yes ↓

On Team/Enterprise, with budget for larger runners?
  └─ Yes → VNET injection (2).
  └─ No  → Mature, isolatable Kubernetes platform? → ARC (4). Else self-hosted (3).
```

---

## 6. Landmines to raise early

1. **TLS interception breaks VNET injection.** Ask about break-and-inspect in the *first* conversation. Most regulated customers run it; most don't mention it unprompted.
2. **Untrusted code on a network-attached runner.** See [gate zero](#2-gate-zero-is-the-workflow-code-trusted). The most serious risk in this whole document.
3. **The IP-based NSG template is being retired.** GitHub documented that the static-IP-range `.bicep` template *"is closing down and will be removed on or after 1 July 2026"*, replaced by DNS/domain allow-listing via the [meta endpoint](https://api.github.com/meta). **That date has passed but a passed date is not proof of removal — verify current status before advising.** Do not recommend it for new builds. Customers who hard-coded that IP list into Terraform will break as ranges rotate.
4. **Domain allow-list maintenance is a real decision.** Explicit domain lists are least-privilege but new domains appear with only ~1 week's notice and no "last updated" timestamp — you need automated retrieval, diffing and approval. Wildcard lists are stable but broaden the trusted destination set. Make it a documented risk decision, not a default.
5. **Static IP ranges vanish after 90 days of non-use** and cannot be recovered. Seasonal, DR and release-only pipelines are exposed.
6. **Static IPs and VNET injection are mutually exclusive.** Choose one.
7. **Self-hosted runners below v2.329.0 are cut off** (enforced March 2026). Audit the fleet before promising a timeline.
8. **Subnet sizing:** max concurrency **+30%**. IP exhaustion presents as random, hard-to-diagnose job failures.
9. **Inbound is not blocked for you.** `AllowVNetInBound` means anything in the VNET can reach the runner NIC. Add an explicit deny — GitHub never needs inbound.
10. **Larger runners bill per minute and need a card on file plus a non-zero spending limit.** Settle the budget before the technical design.
11. **Larger runners have colder starts than standard runners** — warm pools are smaller. Expect queue-to-assign complaints in low-volume orgs.
12. **NIC visibility is changing** — NICs move to a GitHub service subscription while taking IPs from your subnet. Tooling that inventories NICs in the customer subscription will need updating.
13. **Two enterprise applications appear in the Azure tenant.** In regulated shops this is its own approval workflow — start it early.

---

## 7. Discovery questions

Full checklist in **[DISCOVERY-QUESTIONS.md](./DISCOVERY-QUESTIONS.md)**. The seven that matter most:

1. *"Walk me through the exact failure — which job, which endpoint, what error?"* Separates A from B faster than any abstract discussion.
2. *"Can untrusted code run in these workflows — public repos, fork PRs, or contributors editing workflow files?"* Gate zero.
3. *"Could the target pull instead of CI pushing to it?"* Frequently removes the whole problem.
4. *"Is the target reachable from the internet at all, just firewalled?"* If yes, Option 1 may end the conversation in an hour.
5. *"Does that path go through TLS inspection?"* Eliminates VNET injection if yes.
6. *"Where must the fixed source address be observed — internet, peered VNet, VPN or ExpressRoute?"* Different answers, different options.
7. *"Who owns the subnet and NSGs, and are they in the room?"* The network team is the usual critical path, not GitHub.

---

## Honesty notes

- Written from GitHub Docs and GitHub Changelog as at **28 August 2026**. Not validated end-to-end against a live tenant.
- **The option set is not exhaustive.** Notably absent: hybrid designs (e.g. static-IP runners for build plus pull-based deploy), third-party managed-runner vendors, and Azure DevOps-mediated patterns.
- **No formal threat model was produced.** The trust guidance in section 2 is a prompt to engage a security architect, not a substitute for one.
- Region lists, IP/domain guidance and preview status change frequently. Re-verify every specific before it reaches a customer.
- Cost commentary is directional and deliberately quotes no figures — larger-runner rates vary by SKU, OS and plan.
- Landmine #3 states the retirement as GitHub documented it. Because the date has passed without confirmed removal, treat the current state as unverified.
- WireGuard vs Tailscale behaviour is implementation-dependent; the matrix cells for Option 6 assume the documented reference patterns.
- The editorial judgements — that raw WireGuard rarely passes enterprise security review, and that ARC should not share a production cluster — are opinion informed by practice, not GitHub documentation.

## Sources

- [Private networking with GitHub-hosted runners](https://docs.github.com/en/actions/concepts/runners/private-networking)
- [About Azure private networking (organization)](https://docs.github.com/en/organizations/managing-organization-settings/about-azure-private-networking-for-github-hosted-runners-in-your-organization)
- [Configuring private networking (organization)](https://docs.github.com/en/organizations/managing-organization-settings/configuring-private-networking-for-github-hosted-runners-in-your-organization)
- [About Azure private networking (enterprise)](https://docs.github.com/en/enterprise-cloud@latest/admin/configuring-settings/configuring-private-networking-for-hosted-compute-products/about-azure-private-networking-for-github-hosted-runners-in-your-enterprise)
- [Larger runners reference — networking, static IPs, communication requirements](https://docs.github.com/en/actions/reference/runners/larger-runners)
- [Using an API gateway with OIDC](https://docs.github.com/en/actions/how-tos/manage-runners/github-hosted-runners/connect-to-a-private-network/connect-with-oidc)
- [Using WireGuard to create a network overlay](https://docs.github.com/en/actions/how-tos/manage-runners/github-hosted-runners/connect-to-a-private-network/connect-with-wireguard)
- [Better diagnostics for VNET injected runners and required self-hosted runner upgrades](https://github.blog/changelog/2025-12-12-better-diagnostics-for-vnet-injected-runners-and-required-self-hosted-runner-upgrades/)
- [GitHub meta endpoint](https://api.github.com/meta)

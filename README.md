# GitHub Actions + Private Networking: Options, Trade-offs & Discovery Questions

A decision aid for the recurring customer request that arrives as *"we need GitHub Actions to work with Private Link."*

**Last verified:** 28 August 2026 against GitHub Docs. Networking requirements change frequently — re-check the [Sources](#sources) before quoting anything here in a customer deliverable.

---

## 1. Start here: the request is almost always mis-worded

"Private Link" is an Azure product name. **GitHub SaaS does not expose an Azure Private Link endpoint.** The feature customers usually want is called **Azure private networking for GitHub-hosted runners** (informally "VNET injection").

Work out which of these the customer actually means before designing anything.

| # | What they might mean | Direction | Answer |
|---|---|---|---|
| **A** | Runners must reach *our* private resources (ACR, Key Vault, SQL, AKS API, on-prem Artifactory) | GitHub → customer network | ✅ Options 2–6 provide or mediate access, each with constraints. Option 7 removes the need for it. Option 1 applies **only** if the target turns out to be internet-reachable and merely IP-filtered. |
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

If any apply, do **not** grant broad private-network reachability.

**Be precise about what does and does not fix this.** Runner-group scoping, protected environments and SHA-pinned actions reduce *who* can reach the runner — they do not make fork-controlled or compromised code trusted. Nor does simply switching architecture:

- **An operation-level gateway (Option 5) helps only when** claims restrict access to protected refs and environments, *and* each exposed operation performs its own authorization. Untrusted code can still invoke anything its token legitimately authorises.
- **A pull-based model (Option 7) helps only when** an independent, trusted promotion step controls desired state, and the in-network agent verifies artefact identity, signature and policy before applying. Otherwise a compromised job simply publishes a malicious artefact and the agent dutifully deploys it.

The governing rule: **untrusted PR workflows must never be able to mint deployment-authorised tokens, publish promoted artefacts, or update watched GitOps state.** If you cannot guarantee that, escalate to a security architect rather than picking an option from this document.

---

## 3. The seven options

### Option 1 — Larger runners with static IP ranges *(no VNET)*

Often overlooked, and frequently the right answer. GHEC customers can assign larger runners static IP ranges from GitHub's pool, then allow-list those ranges at the perimeter firewall.

**Pros**
- **By far the simplest.** No delegated subnet, no `GitHub.Network` registration, no Azure routing change. *(A firewall or target allow-list change is still required — the network or security team is still involved, just far less deeply.)*
- Solves the very common real requirement: *"our firewall needs to know where CI is coming from."*
- Each runner pool autoscales to its max concurrency behind **one shared range** — no need to add runners just to add concurrency.
- Fully managed compute; keeps the hosted-runner security model.

**Cons**
- **GHEC only.** Not available on Team.
- **Maximum 10 pools** with static ranges across all larger runners (more by support request).
- **Ranges are deleted after 90 days of non-use and cannot be recovered** — a genuine operational trap for seasonal or DR-only pipelines.
- Not available for macOS larger runners.
- **Cannot be combined with VNET injection on the same larger runner.** GitHub-managed static IP ranges and Azure private networking are mutually exclusive per runner. *(A VNET-injected runner can still get stable public egress via customer-managed NAT Gateway or Azure Firewall — that is a different mechanism.)*
- **The range is shared by the whole pool, so it is not an identity boundary.** Every repository and job permitted to use that pool originates from the same allowed range; the target cannot distinguish trusted from untrusted jobs by source IP. Restrict which repositories can use the pool and keep strong target-side authentication regardless.
- Only helps if the target is reachable over the internet. Useless for a target that has no public listener at all.
- Larger-runner per-minute premium applies.

**Best for:** The target *is* internet-reachable but firewalled, and the requirement is really "allow-list our CI." Always evaluate this before designing a VNET.

---

### Option 2 — Azure VNET injection (GitHub-hosted larger runners)

GitHub deploys the runner's network interface card (NIC) into a subnet *you* delegate. The runner behaves like an internal Azure VM — your routes, NSGs, ExpressRoute, DNS and flow logs apply to it.

**Pros**
- No runner VMs to patch, scale or capacity-plan; GitHub manages compute lifecycle and base images.
- Ephemeral, clean VM per job — preserves the hosted-runner security model.
- Traffic to private targets originates from **your delegated subnet's CIDR**, so internal firewalls can allow-list a **known range**. ⚠️ This is a known *range*, not a fixed *address* — runner NICs are dynamic within it. A requirement for one stable private source IP needs SNAT through Azure Firewall, an NVA or a proxy.
- Reaches on-prem and other clouds too, wherever the VNET's routing already goes (ExpressRoute, VPN, peering).
- Available on **Team and Enterprise** at org level — a common misconception is that it is GHEC-only.
- Scoped per runner group, so network blast radius can differ per team.
- Failover subnet in a second region supported (public preview, manual cutover).

**Cons**
- **Larger runners only** (2–64 vCPU, Ubuntu and Windows). No standard runners, **no macOS**. Per-minute cost increase.
- **No GitHub-managed static IP.** Runner addresses are dynamic, and the Option 1 static-range feature cannot be enabled on the same runner. Stable *public* egress is still achievable with a customer-managed NAT Gateway or Azure Firewall.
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
- Attack surface is substantially narrower than network reachability **when operations are strictly scoped** — you expose specific operations, not a route. Usually the better choice when workflow code is not fully trusted, provided claims are properly enforced.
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
- **CI gets no network route in at all.** Removes runner ingress entirely — but shifts trust onto the promotion pipeline, the artefact/config source and the in-network agent.
- No inbound path, no VPN, no delegated subnet, no runner in the network.
- Works from standard hosted runners — no larger-runner premium.
- **Can** deliver a strong audit story — where the agent authenticates, desired state is protected, artefacts are signed, signatures and policy are enforced before deployment, and actions are logged inside the boundary. These are design requirements, not inherent properties.
- Avoids runner-side static-IP and VNET-injection region constraints. *(The agent itself still needs approved outbound connectivity, and may need the corporate CA installed if that path is intercepted.)*

**Cons**
- **Inverting the direction does not make malicious output safe.** A compromised CI job must not be able to promote arbitrary artefacts or modify watched desired state. Requires protected promotion, immutable digests, signature/provenance verification, admission policy and least-privilege agent credentials. **The in-network agent is itself a high-value deployment principal.**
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
| Ops burden | **Very low** | Low | High | Very high | Medium | Low (POC) / High (prod) | Medium |
| Time to value | **Hours** | Days | Days–weeks | Weeks | Weeks | Hours | Weeks |
| Full network reachability | ✗ | ✓ | ✓ | ✓ | ✗ (operations only) | ✓ via subnet router | ✗ (pull only) |
| Known source **range** | ✓ GitHub pool | ✓ subnet CIDR | ✓ | CNI/SNAT-dependent | Gateway IP | Exit-node range | n/a |
| **Single fixed** source IP | ✗ (pool range) | Needs FW/NVA SNAT | Static NIC or SNAT | Needs designed SNAT | Gateway IP | Exit-node SNAT | n/a |
| Stable **public** egress | ✓ native | NAT GW / Azure FW | Configured egress | Configured egress | Gateway IP | Stable exit node | n/a |
| TLS interception OK | n/a | ✗ (custom image + validate) | ✓ | ✓ | ✓ | ✓ | Agent path may need CA |
| Long-lived **workflow** secret | None | None | None | None | **None** | WG: yes / TS: no | None |
| Long-lived **control-plane** cred | None | None | Usually (autoscaler) | Usually (App/PAT) | n/a | Key / OAuth client | Agent cred |
| Runner OS | Ubuntu/Win *(no macOS)* | Ubuntu/Win only | Any (macOS needs Apple HW) | Linux containers | OS-agnostic | Client/action dependent | OS-agnostic |
| Scale to zero | ✓ | ✓ | Customer-engineered | Pods ✓ / cluster ✗ | n/a | Peer stays up | n/a |
| Safe with **untrusted** code | ✗ — allowed jobs still reach the target | ✗ | ✗ | ✗ | ⚠️ Conditional — strict claim scoping + per-op authz | ✗ | ⚠️ Conditional — trusted promotion + verification |
| Plan required | **GHEC** | Team/Ent | Any | Any | Any | Any | Any |

---

## 5. Decision guide

```
STEP 1 — Direction
Is the ask "our network → GitHub privately"?
  ├─ Yes, and controlled public egress IS acceptable → proxy + domain allow-list. Done.
  ├─ Yes, and public egress is categorically banned  → GHES, or a control exception. Done.
  └─ No ↓

STEP 2 — Trust (gate zero)
Can untrusted code run here?
(public repo, fork PRs, contributors editing workflows, unpinned actions)
  └─ Yes → Do NOT attach a runner to the network. Only two paths remain viable:
           • OIDC gateway (5) — ONLY with strict ref/environment claim scoping
             AND per-operation authorization.
           • Pull-based (7)   — ONLY with trusted promotion AND signature/policy
             verification before deployment.
           Cannot meet those conditions? → Stop. This needs a security architect,
           not a network design.
  └─ No ↓

STEP 3 — Can the requirement be removed entirely?
Could the target PULL instead of CI pushing to it? (GitOps, queue, agent)
  └─ Yes → PREFER pull-based (7) where the trust-boundary reduction justifies the
           deployment-model and operational change. If the customer cannot accept
           that change, continue ↓ — this is a preference gate, not a terminus.
  └─ No ↓

STEP 4 — Is a private network path even needed?
Is the target internet-reachable, and is the real blocker source-IP allow-listing?
  ├─ No source-IP requirement → standard hosted runners may already work.
  │                             Verify before designing anything further.
  ├─ Yes AND on GHEC AND the job runs Ubuntu/Windows AND the target can allow the
  │      assigned range → Static-IP larger runners (1). Simplest thing that works.
  └─ Otherwise ↓

STEP 5 — Is it operations rather than reachability?
A small, well-defined set of API operations?
  └─ Yes → OIDC gateway (5).
  └─ No ↓

STEP 6 — Host and path constraints
  • Job needs macOS?             → Self-hosted on Apple hardware/provider (3). Done.
  • Non-Azure runner location?   → Self-hosted (3), or ARC (4) on a suitably isolated
                                    Kubernetes cluster if jobs are Linux containers.
                                    Use the STEP 8 tie-break.
  • TLS break-and-inspect on the path? → Self-hosted (3) or ARC (4) via STEP 8.
                                    VNET injection would need a custom image with
                                    EVERY trust store validated — a project, not a
                                    setting.
  None of these ↓

STEP 7 — VNET injection feasibility
Can every target be reached from a dedicated subnet in a SUPPORTED Azure region,
with the required DNS, routes, peering/VPN/ExpressRoute and non-overlapping space?
(The SUBNET must be in a supported region — the target need not be.)
  ├─ Yes, and on Team/Enterprise with larger-runner budget → VNET injection (2)
  ├─ Yes, but no budget or not on Team+ → STEP 8
  └─ No → STEP 8

STEP 8 — Self-managed tie-break
Mature Kubernetes platform, able to run CI on a DEDICATED or strongly isolated
cluster, and all jobs are Linux containers?
  └─ Yes → ARC (4)
  └─ No  → Self-hosted VM/VMSS (3)

STEP 9 — Source-address check (applies to the option you landed on)
Does the target need a known CIDR, or one fixed address?
  • Known range  → subnet CIDR (2) or GitHub pool range (1) is sufficient.
  • Fixed single → design SNAT via Azure Firewall / NVA / proxy.
                   NAT Gateway solves the PUBLIC path only, never a private one.

STEP 10 — Availability gate (applies to the option you landed on)
Does it meet the stated CI RTO? Check per option:
  static-runner region and capacity · VNET single-region plus public-preview MANUAL
  failover · gateway multi-region · replicated queues/registries · multiple pull
  agents · credential and desired-state availability.
  └─ No → Do NOT issue a final recommendation until an option-specific multi-region
          design AND a tested failover procedure meet the RTO.
```

---

## 6. Landmines to raise early

1. **TLS interception breaks VNET injection.** Ask about break-and-inspect in the *first* conversation. Most regulated customers run it; most don't mention it unprompted.
2. **Untrusted code on a network-attached runner.** See [gate zero](#2-gate-zero-is-the-workflow-code-trusted). The most serious risk in this whole document.
3. **The IP-based NSG template is being retired.** GitHub documented that the static-IP-range `.bicep` template *"is closing down and will be removed on or after 1 July 2026"*, replaced by DNS/domain allow-listing via the [meta endpoint](https://api.github.com/meta). **That date has passed but a passed date is not proof of removal — verify current status before advising.** Do not recommend it for new builds. Customers who hard-coded that IP list into Terraform will break as ranges rotate.
4. **Domain allow-list maintenance is a real decision.** Explicit domain lists are least-privilege but new domains appear with only ~1 week's notice and no "last updated" timestamp — you need automated retrieval, diffing and approval. Wildcard lists are stable but broaden the trusted destination set. Make it a documented risk decision, not a default.
5. **Static IP ranges vanish after 90 days of non-use** and cannot be recovered. Seasonal, DR and release-only pipelines are exposed.
6. **GitHub-managed static IP ranges and VNET injection cannot both be enabled on the same larger runner.** Choose one. (VNET injection can still reach a stable *public* egress IP via customer-managed NAT Gateway or Azure Firewall.)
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
6. *"Does the target need a known source **range**, or one **fixed** address — and where is it observed?"* A range is easy; a single fixed address on a private path needs SNAT design.
7. *"Who owns the subnet and NSGs, and are they in the room?"* The network team is the usual critical path, not GitHub.

---

## Honesty notes

- Written from GitHub Docs and GitHub Changelog as at **28 August 2026**. Not validated end-to-end against a live tenant.
- Revised over **two adversarial review rounds**. Round one corrected seven materially misleading claims; round two corrected the source-address logic, the untrusted-code safety claims, and the static-IP mutual-exclusivity scope. Some judgements remain contested — see below.
- **No option is unconditionally safe with untrusted code.** Options 5 and 7 are *conditionally* safe and only when their stated preconditions hold. Do not read the matrix ticks as guarantees.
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

# Discovery Questions — GitHub Actions & Private Networking

Working checklist for a customer conversation. Ordered so the **architecture-selecting** questions come first — Rounds 1–3 should let you eliminate most options inside the first half hour. Rounds 4–8 size and de-risk the option you landed on.

Companion to [README.md](./README.md).

---

## Round 1 — Frame the requirement

- [ ] **"Describe the failure you're seeing today."** Which workflow, which step, which target endpoint, what error text? Concrete beats abstract every time.
- [ ] **"Which direction does traffic need to go?"** Runners reaching into your network, or your network reaching GitHub? *(If the latter: no private endpoint exists for GitHub SaaS. Surface it now.)*
- [ ] **"Which GitHub are you on — github.com, GHE.com with data residency, or GHES?"** Changes supported regions, IP ranges, plan eligibility and whether the question even applies.
- [ ] **"Which plan — Free, Team, or Enterprise Cloud?"** *(Static IP ranges are GHEC-only. VNET injection works on Team and Enterprise.)*
- [ ] **"Is controlled public egress permitted at all, or is it categorically prohibited?"** Total prohibition means GHES or a control exception — not a networking design.

## Round 2 — Trust model (gate zero)

Ask before recommending *any* runner attached to the network. A "yes" here should change the recommendation, not just add a caveat.

- [ ] **"Are any of these repositories public?"**
- [ ] **"Do workflows run on pull requests from forks?"** Especially `pull_request_target`.
- [ ] **"Who can modify workflow files, and is that change protected by review?"**
- [ ] **"Are third-party actions pinned to a commit SHA, or floating on tags?"**
- [ ] **"Which repositories would share this runner group?"** Scope defines blast radius.
- [ ] **"Does a compromised job on this runner have a route to anything it shouldn't reach?"** Ask them to walk the path.

## Round 3 — Disqualifiers

Any answer here eliminates or materially constrains options. Note that some of these *classify* the requirement rather than removing options — in particular, a known source CIDR is not the same thing as a single fixed source address.

- [ ] **"Could the target pull instead of CI pushing to it?"** GitOps agent, queue consumer, deployment worker. *(A "yes" may remove the networking requirement entirely — ask before designing anything.)*
- [ ] **"Is the target reachable from the internet at all, just firewalled?"** *(If yes and on GHEC → static-IP larger runners may be the whole answer.)*
- [ ] **"Is outbound traffic on that path subject to TLS interception / break-and-inspect?"** → Rules out VNET injection without a validated custom image.
- [ ] **"Does the target need a known source *range*, or one *fixed* address? And where is it observed — public internet, peered VNet, VPN, or ExpressRoute?"** A range can be a subnet CIDR or a GitHub pool range. A single fixed address on a private path needs SNAT via Azure Firewall, an NVA or a proxy — NAT Gateway solves the public path only.
- [ ] **"Have you enabled GitHub's IP allow list?"** *(Plain dynamic runner IPs can't be added. Check whether runner→GitHub traffic exits via a stable public IP that can be.)*
- [ ] **"Which host OS and architecture do the jobs need?"** *(Distinct from the deployment target's OS. macOS rules out VNET injection and ARC; ARC is Linux containers only.)*
- [ ] **"Which Azure region would the subnet live in?"** Cross-check the supported list — GPU and arm64 lists are far shorter.

## Round 4 — Targets and topology

- [ ] What exact resources must the runner reach? Resource types, FQDNs, ports — a written list.
- [ ] Are they all in Azure, or also on-prem / another cloud / a SaaS vendor?
- [ ] Is there existing ExpressRoute or VPN, and does the CI path need to traverse it?
- [ ] How is private DNS resolved — Azure Private DNS zones, custom forwarders, on-prem DNS?
- [ ] Hub-and-spoke with forced tunnelling through a firewall or NVA? What are the egress rules?
- [ ] Is there address-space overlap between the proposed subnet and anything it must reach?
- [ ] Is there an existing NAT Gateway or Azure Firewall, or would one need provisioning?

## Round 5 — Scale, cost and availability

- [ ] Peak concurrent jobs, now and projected? *(Drives subnet sizing at concurrency +30%.)*
- [ ] How many distinct runner pools would be needed? *(Documented limit is 10 static-IP pools; confirm whether a support-approved increase is available and acceptable.)*
- [ ] Would any pool sit idle for more than 90 days? *(Static IP ranges are deleted and unrecoverable.)*
- [ ] Is there an Actions budget, is a card on file, and is the spending limit above zero?
- [ ] Expected monthly Actions minutes and current spend?
- [ ] Is a cold start of a minute or two acceptable? *(Larger-runner warm pools are smaller than standard.)*
- [ ] **What is the CI RTO?** Does a single-region CI outage stop releases? *(If the chosen option cannot meet it, do not issue a final recommendation until an option-specific multi-region design and a tested failover procedure do.)*
- [ ] Is a second-region failover subnet required? *(Public preview, manual cutover — acceptable to the risk team?)*

## Round 6 — Security and compliance

- [ ] What specific control or standard is being satisfied? Get the clause text, not the summary.
- [ ] Is ephemeral / single-use runner execution mandated?
- [ ] Are network flow logs or CI traffic monitoring required?
- [ ] Who approves new enterprise applications in the Azure tenant? *(Two are added: `GitHub CPS Network Service`, `GitHub Actions API`.)* Start this early.
- [ ] Is OIDC federation already used for Azure auth, or are long-lived service principal secrets still in play?
- [ ] Any data residency or sovereignty constraint on where runners execute?
- [ ] For a domain allow-list: explicit least-privilege (needs weekly automated diffing) or wildcard (broader trust, more stable)? Whose risk decision is that?

## Round 7 — Ownership and operations

- [ ] **Who owns the VNET, subnets and NSGs — and are they engaged?** Usually the critical path.
- [ ] Who would operate self-hosted runners day to day?
- [ ] What is the team's genuine Kubernetes maturity? *(Honest answer required before recommending ARC.)*
- [ ] If ARC: dedicated cluster or shared with production? *(Shared is a security problem — push back.)*
- [ ] If ARC: are privileged pods permitted for container builds, and is the Kubernetes API exposure understood?
- [ ] If self-hosted or ARC: where does the runner-controller credential (GitHub App / PAT) live, and who rotates it?
- [ ] **Current self-hosted runner version?** *(Must be ≥ v2.329.0; enforced March 2026.)*
- [ ] Is any static Azure IP list hard-coded in IaC today? *(The IP-based NSG template is being retired in favour of domain allow-listing.)*
- [ ] Infrastructure managed via Terraform or Bicep? Who merges those changes?
- [ ] Who is on call when CI networking breaks at 2am?

## Round 8 — Delivery and priority

- [ ] What happens if this isn't solved? Distinguishes a blocked release from a documentation exercise.
- [ ] Where did the phrase "Private Link" originate — audit finding, security standard, architect, or vendor conversation? Tells you what will actually close it.
- [ ] What is the target date, and what is driving it?
- [ ] Is there a non-production environment to pilot in?
- [ ] Which single team or repo goes first?
- [ ] What does success look like — a green workflow, a signed-off design, or a closed audit finding?
- [ ] Who signs off, and what evidence do they need?

---

## Red flags

| Signal | What it likely means |
|---|---|
| "We need Private Link to GitHub" | Requirement B. No private endpoint exists. Reframe, and name GHES if public egress is banned outright. |
| "Security says no public internet from CI" | Probe what's actually prohibited — runners always need egress to GitHub itself. |
| Public repos + "give runners network access" | Stop. Gate zero. Escalate to a security architect. |
| "We already have self-hosted runners but they're painful" | Real requirement is ops burden, not connectivity. |
| "We just need a static IP" | Ask *where it must be observed*. Often simpler than they think. |
| Network team not in the conversation | The project will stall. Get them in the room. |
| "TLS inspection" mentioned casually, late | Re-open the design. Disqualifying, not a detail. |
| Nobody can name the target endpoints | The requirement isn't real yet. Send them away to write the list. |
| "Just put the runners on our AKS cluster" | Ask which cluster. Shared with production is a security problem. |

---

## One-paragraph summary to send afterwards

> Today, `<workflow>` fails when reaching `<endpoint>` because runners sit outside the network boundary. The customer is on `<github.com / GHE.com / GHES>`, plan `<plan>`, region `<region>`, with TLS interception `<yes/no>`, a fixed-source-IP requirement observed at `<internet / private path / none>`, and workflow code that is `<trusted / not fully trusted>`. Pull-based delivery `<is / is not>` viable. On that basis the recommended approach is `<option>`, because `<reason>`. Main open risks: `<risks>`. Next step is `<action>`, owned by `<name>`, by `<date>`.

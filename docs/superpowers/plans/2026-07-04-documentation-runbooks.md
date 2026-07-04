# MarsSplit — Documentation & Runbooks Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Produce the full documentation/runbook/diagram set for MarsSplit's documentation-only
sub-project, using the reference narrative in the approved spec as the single source of truth.

**Architecture:** Pure Markdown + Mermaid deliverables, no code. Each task creates one or a small
group of related files. Since there is no compiler/test runner for prose, "testing" a task means
running a grep-based consistency check confirming the required facts (account names, CIDRs,
workload names, dates) from the spec appear verbatim in the new file(s), plus a Mermaid syntax
sanity check for diagrams.

**Tech Stack:** Markdown, Mermaid (`.mmd`), git.

## Global Constraints

- Source spec: `docs/superpowers/specs/2026-07-04-documentation-runbooks-design.md` — every fact
  (account names, CIDRs, workload names, wave dates) MUST match this file exactly. Do not invent
  new names, CIDRs, or dates.
- No secrets, no real company data, no real public IPs.
- No code (Terraform/Python/Ansible/Kubernetes) in this sub-project — Markdown and `.mmd` only.
- `runbooks/06-cutover-plan.md` must include: prerequisites, roles & responsibilities, planning,
  change windows, detailed steps with indicative commands, checkpoints, go/no-go criteria,
  rollback, communication plan, hypercare handoff.
- ADRs follow format: Context / Decision / Consequences.
- Cutover date is the weekend of 2026-09-19 → 2026-09-20. Hypercare runs 2026-09-21 → 2026-10-20.
- Account names: `network-account`, `security-account`, `shared-services`, `source-company`,
  `target-entity-a` (Mars Mobility), `target-entity-b` (Mars Services).
- CIDRs: source `10.0.0.0/16`, target-entity-a `10.10.0.0/16`, target-entity-b `10.20.0.0/16`,
  shared-services `10.99.0.0/16`, network-account hub `10.254.0.0/24`.
- SAP names: `sap-app-mars-prd-01`, `hdb-mars-prd-01`/`-02` (source) → `hdb-mob-prd-01` (Mobility),
  `hdb-svc-prd-01`/`-02` (Services).
- EKS names: `mars-shared-eks` → `mobility-eks`, `services-eks`; namespaces `order-svc`,
  `billing-svc`, `partner-gateway`.
- Messaging names: SQS `mars-order-processing`, `mars-invoice-processing` (+ DLQ); RabbitMQ
  `mars-mq-shared` → `mobility-mq`, `services-mq`.
- Wave table (must appear consistently in architecture docs and runbooks):
  Wave 0 Discovery (2026-07), Wave 1 Network segregation (2026-08-01→08-15), Wave 2 SAP clone
  (2026-08-16→09-05), Wave 3 EKS migration (2026-09-06→09-15), Wave 4 Messaging cutover
  (2026-09-16→09-19), Wave 5 Cutover final (2026-09-19/20 weekend), Wave 6 Hypercare
  (2026-09-21→10-20).

---

### Task 1: Root README.md

**Files:**
- Modify: `README.md` (currently a near-empty placeholder)

**Interfaces:**
- Consumes: nothing (first task)
- Produces: the project's front door; later tasks' docs are linked from here but do not depend
  on its internal structure.

- [ ] **Step 1: Replace README.md content**

Write `README.md` with these sections, in order, using the exact facts from Global Constraints:
1. **Title + one-paragraph pitch** — MarsSplit as an AWS carve-out infrastructure lab simulating
   the split of MarsGroup into Mars Mobility and Mars Services.
2. **Why this project exists** — demonstrates senior AWS architect skills for SAP carve-out
   migrations without real SAP HANA cost.
3. **Architecture summary** — the 6-account landing zone table (copy from Global Constraints),
   one paragraph on network isolation via Transit Gateway.
4. **Diagrams** — embed Mermaid code fences referencing (but not yet containing, since diagrams
   are Task 8) `diagrams/context.mmd`, `diagrams/aws-accounts.mmd`, `diagrams/network-topology.mmd`
   by relative link, e.g. `See [context diagram](diagrams/context.mmd)`.
5. **Installation** — state clearly: "Terraform modules, the `carveoutctl` CLI, Ansible
   playbooks, and Kubernetes manifests are planned in future sub-projects and are not yet present
   in this repository. This sub-project delivers documentation and runbooks only." Do not
   describe install steps for code that doesn't exist.
6. **Planned commands** (clearly marked "planned, not yet implemented"): list the `carveoutctl`
   command examples from the original request (inventory validate, network validate, cutover
   plan, etc.) as a preview of what's coming.
7. **Demo** — point to `runbooks/06-cutover-plan.md` as the most complete artifact to read first.
8. **Livrables** — bullet list of what exists today: docs/, runbooks/, diagrams/, ADRs.
9. **Limites** — no real AWS resources deployed yet in this sub-project; SAP/EKS/messaging are
   narrative simulations pending Terraform implementation.
10. **Coût AWS** — $0 for this sub-project (documentation only); link to `docs/cost-control.md`
    for the target cost model once infra exists.
11. **Sécurité** — link to `docs/security-model.md`; state no secrets are stored in this repo.

- [ ] **Step 2: Consistency check**

Run:
```bash
grep -c "target-entity-a\|target-entity-b\|network-account\|security-account" README.md
```
Expected: count >= 4 (all four core account names present).

- [ ] **Step 3: Commit**

```bash
git add README.md
git commit -m "docs: write project README with carve-out narrative and roadmap"
```

---

### Task 2: docs/architecture.md

**Files:**
- Create: `docs/architecture.md`

**Interfaces:**
- Consumes: Global Constraints (account/CIDR/workload facts)
- Produces: the canonical architecture narrative that `docs/aws-multi-account-strategy.md`,
  `docs/network-segregation.md`, and runbooks link back to via relative Markdown links
  (`../docs/architecture.md` from `runbooks/`, `architecture.md` from other `docs/` files).

- [ ] **Step 1: Write docs/architecture.md**

Sections, in order:
1. **Contexte source** — MarsGroup pre-split state: single shared AWS org, shared SAP, shared
   EKS cluster `mars-shared-eks`, shared messaging `mars-mq-shared`.
2. **Architecture cible** — end state: two independent entities, each with dedicated account,
   VPC, EKS cluster, SAP clone, messaging broker.
3. **Séparation des comptes** — reproduce the 6-account table from the spec verbatim (name, role,
   CIDR).
4. **Réseau** — subnet layout per VPC (`public/24`, `app-private/20`, `data-private/20`,
   `tgw-attach/28` × 3 AZ), and the isolation rule: no direct source↔target routes after Wave 3,
   segregated TGW route tables per entity.
5. **Identité** — reference that IAM/AD separation is detailed in
   `docs/identity-and-access.md`.
6. **SAP** — the four SAP hostnames (source + two targets), reference to
   `docs/sap-on-aws-design.md`.
7. **EKS** — cluster split reference to `docs/eks-migration.md`.
8. **Messaging** — SQS/RabbitMQ split reference to `docs/messaging-migration.md`.
9. **Observability** — reference to `docs/observability.md`.
10. Embed a Mermaid code fence with a simple account-boundary diagram (can duplicate a
    simplified version of what `diagrams/aws-accounts.mmd` will contain in Task 8 — this file's
    fence is self-contained, not a file include).

- [ ] **Step 2: Consistency check**

```bash
grep -c "10.10.0.0/16\|10.20.0.0/16\|10.0.0.0/16" docs/architecture.md
```
Expected: count >= 3.

- [ ] **Step 3: Commit**

```bash
git add docs/architecture.md
git commit -m "docs: add architecture.md with target/source topology"
```

---

### Task 3: docs/aws-multi-account-strategy.md + docs/network-segregation.md

**Files:**
- Create: `docs/aws-multi-account-strategy.md`
- Create: `docs/network-segregation.md`

**Interfaces:**
- Consumes: `docs/architecture.md` (Task 2) for cross-links
- Produces: detailed rationale that `docs/decisions/ADR-001` and `ADR-002` (Task 11) will cite by
  file path.

- [ ] **Step 1: Write docs/aws-multi-account-strategy.md**

Sections:
1. **Pourquoi multi-comptes** — blast radius isolation, billing separation per entity, IAM
   boundary as the strongest isolation primitive in AWS.
2. **Comptes et rôles** — reproduce the 6-account table.
3. **Organisation AWS (SCP niveau conceptuel)** — describe a simple OU structure:
   `Root` → `Security`, `Network`, `Workloads` (containing `shared-services`, `source-company`,
   `target-entity-a`, `target-entity-b`).
4. **Delegated admin** — GuardDuty/Security Hub delegated to `security-account`.
5. **Cycle de vie du compte source** — `source-company` decommissioned after hypercare ends
   (2026-10-20).

- [ ] **Step 2: Write docs/network-segregation.md**

Sections:
1. **Topologie réseau** — VPC per account, CIDR table, subnet layout (from Global Constraints).
2. **Transit Gateway** — hub in `network-account`, one attachment per workload VPC, route tables
   segregated per entity (`rtb-target-a`, `rtb-target-b`, no cross-propagation).
3. **DNS privé** — transitional shared Route53 Resolver in `network-account` during Wave 1-4,
   decommissioned per-entity private hosted zones after Wave 5.
4. **Règles de segregation par wave** — table mapping each wave (0-6) to what routing is allowed
   (e.g. Wave 1: source↔network only; Wave 5: target-a and target-b fully isolated from each
   other and from source).
5. **Flux partenaires externes** — external partner traffic ingresses via `network-account`
   only, never directly into workload accounts.

- [ ] **Step 2: Consistency check**

```bash
grep -l "tgw-attach\|Transit Gateway" docs/network-segregation.md && grep -l "source-company" docs/aws-multi-account-strategy.md
```
Expected: both files print their path (match found).

- [ ] **Step 3: Commit**

```bash
git add docs/aws-multi-account-strategy.md docs/network-segregation.md
git commit -m "docs: add multi-account strategy and network segregation docs"
```

---

### Task 4: docs/identity-and-access.md

**Files:**
- Create: `docs/identity-and-access.md`

**Interfaces:**
- Consumes: account table from Task 2/3
- Produces: IAM narrative referenced by `runbooks/02-network-segregation.md` (Task 12) and
  `docs/security-model.md` (Task 9).

- [ ] **Step 1: Write docs/identity-and-access.md**

Sections:
1. **État source** — single AWS Managed Microsoft AD in `shared-services`, shared IAM Identity
   Center permission sets across all workload accounts pre-split.
2. **État cible** — per-entity IAM Identity Center permission sets scoped to
   `target-entity-a`/`target-entity-b` only; `shared-services` AD remains the identity source
   for both during a transitional federation period (Wave 1-6), full split evaluated post-
   hypercare (explicitly out of scope for this lab, noted as a future decision).
3. **Rôles IAM standards** — list role naming convention: `mars-{entity}-{function}-role`, e.g.
   `mars-mobility-sap-admin-role`, `mars-services-eks-deploy-role`.
4. **Least privilege** — no wildcard `*:*` policies; instance profiles scoped per-workload
   (SAP EC2 instance profile can only read its own SSM parameters/S3 backup prefix).
5. **Federation simulée** — describe SAML/OIDC federation from `shared-services` AD to each
   target account's IAM Identity Center as the simulated mechanism (no real AD stood up in this
   sub-project).

- [ ] **Step 2: Consistency check**

```bash
grep -c "mars-{entity}-{function}-role\|IAM Identity Center" docs/identity-and-access.md
```
Expected: count >= 2.

- [ ] **Step 3: Commit**

```bash
git add docs/identity-and-access.md
git commit -m "docs: add identity and access design doc"
```

---

### Task 5: docs/sap-on-aws-design.md

**Files:**
- Create: `docs/sap-on-aws-design.md`

**Interfaces:**
- Consumes: SAP hostnames from Global Constraints
- Produces: SAP narrative referenced by `runbooks/03-sap-clone.md` (Task 12) and
  `docs/decisions/ADR-003` (Task 11).

- [ ] **Step 1: Write docs/sap-on-aws-design.md**

Sections:
1. **Avertissement coût** — explicitly state no real SAP HANA license/workload is deployed;
   everything is simulated via named EC2 instances and EBS volumes to demonstrate the design
   without cost.
2. **Topologie source** — `sap-app-mars-prd-01` (app tier), `hdb-mars-prd-01` (HANA primary),
   `hdb-mars-prd-02` (HANA replica), each with data/log/backup EBS volumes (simulated sizes:
   data 100GB gp3, log 50GB gp3, backup 200GB gp3 — labelled "simulated, not sized for real HANA").
3. **Stratégie de clonage** — Mobility keeps `hdb-mob-prd-01` in-place (rename/retag only);
   Services gets a fresh EBS-snapshot-based clone to `hdb-svc-prd-01`/`-02` during Wave 2.
4. **Validation post-clone** — healthcheck criteria: EBS volumes attached and mounted, simulated
   HANA service (systemd unit) active, replication lag simulated metric < threshold.
5. **Sécurité** — SAP EC2 security groups allow only app-tier→HANA-tier on the simulated HANA
   port, no public IP, EBS encrypted with KMS.
6. **Renvoi** — this design is implemented by the `sap-ec2-simulation` Terraform module and
   `ansible/sap-simulation` playbooks in a future sub-project.

- [ ] **Step 2: Consistency check**

```bash
grep -c "hdb-mars-prd-01\|hdb-mob-prd-01\|hdb-svc-prd-01" docs/sap-on-aws-design.md
```
Expected: count >= 3.

- [ ] **Step 3: Commit**

```bash
git add docs/sap-on-aws-design.md
git commit -m "docs: add SAP on AWS simulation design doc"
```

---

### Task 6: docs/eks-migration.md

**Files:**
- Create: `docs/eks-migration.md`

**Interfaces:**
- Consumes: EKS names from Global Constraints
- Produces: referenced by `runbooks/04-eks-migration.md` (Task 12).

- [ ] **Step 1: Write docs/eks-migration.md**

Sections:
1. **État source** — `mars-shared-eks` cluster, namespaces `order-svc`, `billing-svc`,
   `partner-gateway` shared by both future entities.
2. **Stratégie de migration** — blue/green: stand up `mobility-eks` and `services-eks` in
   parallel during Wave 3, deploy namespace copies to each, cut DNS/ingress traffic per
   namespace once healthchecks pass, decommission `mars-shared-eks` after hypercare.
3. **Répartition des namespaces** — table: which namespace goes to which cluster (all three
   namespaces exist in both clusters, since both entities need `order-svc`/`billing-svc`;
   `partner-gateway` stays only in `mobility-eks` since only Mobility retains partner integrations
   — call out this asymmetry explicitly as a business decision).
4. **IRSA** — each cluster gets its own OIDC provider, IRSA roles scoped per-entity IAM
   (`mars-mobility-*`, `mars-services-*`).
5. **Network policies** — default-deny namespace-to-namespace, explicit allow rules per service
   dependency (documented in `kubernetes/network-policies` in a future sub-project).
6. **Observability hooks** — reference `docs/observability.md`.

- [ ] **Step 2: Consistency check**

```bash
grep -c "mobility-eks\|services-eks\|mars-shared-eks" docs/eks-migration.md
```
Expected: count >= 3.

- [ ] **Step 3: Commit**

```bash
git add docs/eks-migration.md
git commit -m "docs: add EKS migration design doc"
```

---

### Task 7: docs/messaging-migration.md

**Files:**
- Create: `docs/messaging-migration.md`

**Interfaces:**
- Consumes: messaging names from Global Constraints
- Produces: referenced by `runbooks/05-messaging-migration.md` (Task 12).

- [ ] **Step 1: Write docs/messaging-migration.md**

Sections:
1. **État source** — SQS `mars-order-processing`/`mars-invoice-processing` (+ DLQ), RabbitMQ
   `mars-mq-shared`.
2. **Stratégie de bascule sans perte de message** — dual-write period during Wave 4: producers
   write to both source and target queues/brokers; consumers cut over first; producers cut over
   last; drain and compare in-flight counts before decommissioning source.
3. **SQS** — target queues per entity: `mobility-order-processing`, `mobility-invoice-processing`
   for Mobility; `services-order-processing`, `services-invoice-processing` for Services (both
   with DLQ, maxReceiveCount=5, matching the go/no-go criterion `MSG-001`).
4. **RabbitMQ** — target brokers `mobility-mq`, `services-mq`; queue mirroring disabled post-split
   (no cross-entity replication); vhost-per-entity convention `/mobility`, `/services`.
5. **Validation** — DLQ empty check, retry policy validated, consumer lag < threshold before
   Wave 4 exit.

- [ ] **Step 2: Consistency check**

```bash
grep -c "mobility-mq\|services-mq\|mars-mq-shared" docs/messaging-migration.md
```
Expected: count >= 3.

- [ ] **Step 3: Commit**

```bash
git add docs/messaging-migration.md
git commit -m "docs: add messaging migration design doc"
```

---

### Task 8: docs/security-model.md + docs/observability.md

**Files:**
- Create: `docs/security-model.md`
- Create: `docs/observability.md`

**Interfaces:**
- Consumes: account table, `docs/identity-and-access.md` (Task 4)
- Produces: referenced by `README.md` (Task 1) and `runbooks/06-cutover-plan.md` (Task 13).

- [ ] **Step 1: Write docs/security-model.md**

Sections:
1. **Principes** — least privilege, encryption by default (KMS for EBS/S3), no secrets in repo,
   defense in depth via account boundaries + SG + NACLs.
2. **Détection** — GuardDuty delegated to `security-account`, org-wide CloudTrail, AWS Config
   rules for encryption/public-access checks.
3. **Logging** — VPC Flow Logs on all workload VPCs, centralized to `security-account` S3 log
   archive bucket (SSE-KMS, bucket policy deny non-TLS).
4. **Secrets** — `.env.example` only convention (no real secrets ever committed); SAP/RabbitMQ
   simulated credentials generated at runtime by Ansible, never stored in git.
5. **Incident response tie-in** — reference `docs/risk-register.md` for the top risks this model
   mitigates.

- [ ] **Step 2: Write docs/observability.md**

Sections:
1. **Objectifs** — visibility into cutover health per wave (SAP healthcheck, EKS pod readiness,
   queue depth).
2. **Métriques clés par domaine** — SAP (replication lag simulated metric), EKS (pod readiness,
   namespace-level error rate), messaging (queue depth, DLQ count, consumer lag).
3. **Alerting go/no-go** — tie each metric to a go/no-go criterion ID from the cutover-waves
   inventory (e.g. `SAP-001`, `EKS-001`, `MSG-001` — matching the example in the original
   request).
4. **Dashboards (conceptual)** — one dashboard per entity post-split, no shared cross-entity
   dashboard after Wave 5 (reinforces isolation principle).

- [ ] **Step 3: Consistency check**

```bash
grep -c "GuardDuty\|KMS" docs/security-model.md && grep -c "SAP-001\|EKS-001\|MSG-001" docs/observability.md
```
Expected: both commands print a count >= 1.

- [ ] **Step 4: Commit**

```bash
git add docs/security-model.md docs/observability.md
git commit -m "docs: add security model and observability docs"
```

---

### Task 9: docs/risk-register.md + docs/cost-control.md

**Files:**
- Create: `docs/risk-register.md`
- Create: `docs/cost-control.md`

**Interfaces:**
- Consumes: wave table, account table
- Produces: referenced by `runbooks/06-cutover-plan.md` (Task 13) and `runbooks/07-rollback-plan.md`
  (Task 14).

- [ ] **Step 1: Write docs/risk-register.md**

Table with columns: ID, Risk, Wave affected, Likelihood, Impact, Mitigation, Owner. Include at
least these 8 rows (use realistic carve-out risks):
1. `RISK-001` HANA replication lag exceeds threshold during clone (Wave 2, Medium, High,
   mitigation: pre-clone lag monitoring + go/no-go gate `SAP-001`, Owner: SAP Lead)
2. `RISK-002` TGW route table misconfiguration leaks cross-entity traffic (Wave 1, Low, Critical,
   mitigation: automated route table diff check, Owner: Network Lead)
3. `RISK-003` EKS namespace cutover causes service downtime (Wave 3, Medium, High, mitigation:
   blue/green with health-gated traffic shift, Owner: Platform Lead)
4. `RISK-004` Message loss during dual-write cutover (Wave 4, Low, Critical, mitigation: in-flight
   count reconciliation before consumer cutover, Owner: Messaging Lead)
5. `RISK-005` DNS cutover propagation delay beyond change window (Wave 5, Medium, Medium,
   mitigation: low TTL pre-staged 48h before cutover, Owner: Network Lead)
6. `RISK-006` IAM federation misconfiguration locks out admins post-split (Wave 1, Low, High,
   mitigation: break-glass IAM users provisioned per account, Owner: Security Lead)
7. `RISK-007` Rollback window insufficient if Wave 5 fails late (Wave 5, Low, Critical,
   mitigation: rollback plan pre-tested in Wave 2 dry-run, Owner: Cutover Manager)
8. `RISK-008` Hypercare incident volume exceeds support capacity (Wave 6, Medium, Medium,
   mitigation: on-call rotation + escalation matrix, Owner: Hypercare Lead)

- [ ] **Step 2: Write docs/cost-control.md**

Sections:
1. **Principe** — this lab must be demonstrable without real SAP HANA/production-grade EKS cost.
2. **Ce qui est simulé (gratuit ou quasi-gratuit)** — SAP as small EC2 (t3.medium class) + small
   EBS volumes instead of certified HANA instance types; RabbitMQ on small EC2 instead of Amazon
   MQ; EKS with minimal node groups (t3.small, 1-2 nodes) or `eksctl`/kind for local demo.
3. **Services optionnels coûteux** — GuardDuty, Config, a second NAT Gateway per AZ: all made
   `variable`-gated (`enable_guardduty`, `enable_nat_gateway`, etc.) in the future Terraform
   sub-project so the lab can run near-$0 when torn down between demos.
4. **Discipline d'exploitation** — tag all simulated resources `Project=MarsSplit`,
   `Ephemeral=true`; document a `terraform destroy` habit between demo sessions (to be enforced by
   the Makefile in a future sub-project).

- [ ] **Step 3: Consistency check**

```bash
grep -c "RISK-00" docs/risk-register.md
```
Expected: count >= 8.

- [ ] **Step 4: Commit**

```bash
git add docs/risk-register.md docs/cost-control.md
git commit -m "docs: add risk register and cost control docs"
```

---

### Task 10: docs/interview-pitch.md

**Files:**
- Create: `docs/interview-pitch.md`

**Interfaces:**
- Consumes: all prior docs (Tasks 1-9) for accurate summarization
- Produces: standalone reading, no downstream consumers.

- [ ] **Step 1: Write docs/interview-pitch.md**

Sections:
1. **Pitch 30 secondes** — 3-4 sentences: MarsSplit simulates a real AWS carve-out of a group
   splitting into two entities, covering multi-account landing zone, network segregation via
   TGW, SAP clone strategy, EKS migration, messaging cutover, and a full cutover/rollback/
   hypercare runbook set — built to demonstrate senior cloud architect judgment without real SAP
   HANA cost.
2. **Pitch 2 minutes** — expand with the 6-account structure, the wave-based timeline (Wave 0-6),
   and the specific hard problems solved (zero-message-loss cutover, TGW route segregation,
   go/no-go gating).
3. **Explication technique** — name the concrete artifacts: Terraform modules (planned),
   `carveoutctl` CLI (planned), Ansible SAP simulation (planned), this doc/runbook set
   (delivered).
4. **Explication architecture AWS** — why Transit Gateway over VPC peering at this scale (central
   segregation point, easier per-entity route table isolation).
5. **Explication sécurité** — least privilege IAM, KMS encryption, GuardDuty/CloudTrail
   centralization in `security-account`.
6. **Questions/réponses entretien** — at least 6 realistic Q&A pairs, e.g.:
   - "Why not use separate VPC peering instead of TGW?" → route table explosion at 3+ accounts,
     no central segregation point.
   - "How do you guarantee no message loss during the RabbitMQ cutover?" → dual-write + in-flight
     reconciliation before consumer cutover (Wave 4).
   - "What's your rollback trigger?" → any mandatory go/no-go criterion failing during Wave 5,
     documented in `runbooks/07-rollback-plan.md`.
   - "How do you keep this demonstrable without real SAP cost?" → EC2/EBS simulation documented
     in `docs/sap-on-aws-design.md` and `docs/cost-control.md`.
   - "How is IAM separated between the two entities?" → per-entity permission sets, shared AD
     during transition only, see `docs/identity-and-access.md`.
   - "What would you do differently in a real engagement?" → real HANA sizing exercise, real AD
     trust split, extended hypercare based on incident volume.

- [ ] **Step 2: Consistency check**

```bash
grep -c "Wave 0-6\|Transit Gateway\|go/no-go" docs/interview-pitch.md
```
Expected: count >= 3.

- [ ] **Step 3: Commit**

```bash
git add docs/interview-pitch.md
git commit -m "docs: add interview pitch doc"
```

---

### Task 11: ADR-001 through ADR-004

**Files:**
- Create: `docs/decisions/ADR-001-multi-account-strategy.md`
- Create: `docs/decisions/ADR-002-transit-gateway-design.md`
- Create: `docs/decisions/ADR-003-sap-simulation-approach.md`
- Create: `docs/decisions/ADR-004-cutover-strategy.md`

**Interfaces:**
- Consumes: `docs/aws-multi-account-strategy.md` (Task 3), `docs/network-segregation.md`
  (Task 3), `docs/sap-on-aws-design.md` (Task 5), wave table (Global Constraints)
- Produces: nothing downstream; terminal reference docs.

- [ ] **Step 1: Write all four ADRs**

Each ADR uses this exact structure: `# ADR-NNN: Title`, `## Status` (Accepted), `## Context`,
`## Decision`, `## Consequences`.

**ADR-001-multi-account-strategy.md** — Context: shared single-account MarsGroup environment
can't provide hard isolation for two independent entities. Decision: 6-account structure (from
Global Constraints) with OU-based grouping. Consequences: stronger blast-radius isolation and
billing separation, at the cost of more cross-account IAM/networking complexity (mitigated by
TGW and federated identity).

**ADR-002-transit-gateway-design.md** — Context: workload VPCs need selective connectivity
during the transition period without permanent full-mesh access. Decision: single TGW in
`network-account`, per-entity segregated route tables, no direct source↔target routes after
Wave 3. Consequences: centralized network control point and easier audit, at the cost of a
single logical hub to protect and monitor.

**ADR-003-sap-simulation-approach.md** — Context: real SAP HANA licensing/instance types are
cost-prohibitive for a portfolio lab. Decision: simulate SAP topology with named EC2 instances,
EBS volumes (data/log/backup), and Ansible-driven fake bootstrap instead of certified HANA AMIs.
Consequences: demonstrates the architecture and clone/validation workflow realistically, but
cannot validate real HANA performance/replication behavior — explicitly documented as a lab
limitation.

**ADR-004-cutover-strategy.md** — Context: the cutover must minimize downtime and data loss
across SAP, EKS, and messaging simultaneously. Decision: wave-based sequencing (Wave 0-6, exact
dates from Global Constraints) with mandatory go/no-go gates per wave and a pre-tested rollback
plan. Consequences: longer overall project timeline than a big-bang cutover, but each wave is
independently reversible and validated before the next begins.

- [ ] **Step 2: Consistency check**

```bash
grep -L "## Status" docs/decisions/ADR-00*.md
```
Expected: no output (empty = every ADR has a `## Status` section).

- [ ] **Step 3: Commit**

```bash
git add docs/decisions/
git commit -m "docs: add ADR-001 through ADR-004"
```

---

### Task 12: runbooks/01 through runbooks/05

**Files:**
- Create: `runbooks/01-discovery.md`
- Create: `runbooks/02-network-segregation.md`
- Create: `runbooks/03-sap-clone.md`
- Create: `runbooks/04-eks-migration.md`
- Create: `runbooks/05-messaging-migration.md`

**Interfaces:**
- Consumes: `docs/architecture.md`, `docs/network-segregation.md`, `docs/sap-on-aws-design.md`,
  `docs/eks-migration.md`, `docs/messaging-migration.md` (Tasks 2-7)
- Produces: referenced by `runbooks/06-cutover-plan.md` (Task 13) as prerequisite waves.

Each runbook uses this exact section structure: `# Runbook NN: Title`, `## Prérequis`,
`## Rôles et responsabilités`, `## Fenêtre de changement`, `## Étapes`, `## Points de contrôle`,
`## Critères go/no-go`, `## Rollback`, `## Communication`.

- [ ] **Step 1: Write runbooks/01-discovery.md**

Fenêtre: 2026-07 (Wave 0). Étapes: inventory all source workloads (SAP hosts, EKS namespaces,
SQS/RabbitMQ resources, IAM roles), populate `inventories/source-company.yml` (future
sub-project, note as dependency), classify workloads by target entity (Mobility vs Services vs
shared-during-transition). Go/no-go: `DISC-001` "100% of workloads classified with target
entity assigned" (mandatory).

- [ ] **Step 2: Write runbooks/02-network-segregation.md**

Fenêtre: 2026-08-01 → 2026-08-15 (Wave 1). Étapes: create `network-account` TGW, attach
`source-company` VPC, provision `target-entity-a`/`target-entity-b` VPCs with CIDRs from Global
Constraints, create segregated route tables, validate no premature cross-entity route exists.
Go/no-go: `NETWORK-001` "Target VPC routes validated" (mandatory, matches the example from the
original request).

- [ ] **Step 3: Write runbooks/03-sap-clone.md**

Fenêtre: 2026-08-16 → 2026-09-05 (Wave 2). Étapes: snapshot `hdb-mars-prd-01`/`-02` EBS volumes,
restore to `hdb-svc-prd-01`/`-02` in `target-entity-b`, rename/retag `hdb-mars-prd-01` in place
to `hdb-mob-prd-01` for `target-entity-a`, run simulated HANA healthcheck on both. Go/no-go:
`SAP-001` "HANA clone healthcheck passed" (mandatory, matches the example from the original
request).

- [ ] **Step 4: Write runbooks/04-eks-migration.md**

Fenêtre: 2026-09-06 → 2026-09-15 (Wave 3). Étapes: stand up `mobility-eks` and `services-eks`,
deploy namespace copies (`order-svc`, `billing-svc`, and `partner-gateway` only to
`mobility-eks`), validate pod readiness, shift ingress traffic per namespace. Go/no-go:
`EKS-001` "Critical services ready in target namespace" (mandatory, matches the example from the
original request).

- [ ] **Step 5: Write runbooks/05-messaging-migration.md**

Fenêtre: 2026-09-16 → 2026-09-19 (Wave 4). Étapes: create target SQS queues + DLQ and RabbitMQ
brokers `mobility-mq`/`services-mq`, enable dual-write from producers, cut consumers over first,
reconcile in-flight message counts, cut producers over last. Go/no-go: `MSG-001` "DLQ and retry
policy validated" (mandatory, matches the example from the original request).

- [ ] **Step 6: Consistency check**

```bash
grep -L "## Critères go/no-go" runbooks/0[1-5]-*.md
```
Expected: no output (every runbook has the section).

- [ ] **Step 7: Commit**

```bash
git add runbooks/01-discovery.md runbooks/02-network-segregation.md runbooks/03-sap-clone.md runbooks/04-eks-migration.md runbooks/05-messaging-migration.md
git commit -m "docs: add wave 0-4 runbooks (discovery through messaging migration)"
```

---

### Task 13: runbooks/06-cutover-plan.md

**Files:**
- Create: `runbooks/06-cutover-plan.md`

**Interfaces:**
- Consumes: all Wave 0-4 runbooks (Task 12) as prerequisites; `docs/risk-register.md` (Task 9)
- Produces: referenced by `runbooks/07-rollback-plan.md` (Task 14) and `runbooks/08-hypercare.md`
  (Task 14).

- [ ] **Step 1: Write runbooks/06-cutover-plan.md**

This is the most detailed runbook. Required sections, in order:

1. **Prérequis** — explicit checklist: Waves 0-4 all closed with their go/no-go criteria passed
   (`DISC-001`, `NETWORK-001`, `SAP-001`, `EKS-001`, `MSG-001` all green).
2. **Rôles et responsabilités** — table: Cutover Manager (overall go/no-go authority), Network
   Lead, SAP Lead, Platform Lead (EKS), Messaging Lead, Security Lead, Communication Lead — one
   row each with responsibility during the cutover window.
3. **Planning** — the full wave table from Global Constraints, with Wave 5 highlighted as this
   runbook's scope: weekend of 2026-09-19 → 2026-09-20.
4. **Fenêtre de changement** — exact window: Friday 2026-09-19 20:00 UTC start, Sunday
   2026-09-21 06:00 UTC hard stop (must be back to a stable state, either fully cut over or
   fully rolled back, by then).
5. **Étapes détaillées** — numbered sequence with indicative commands, e.g.:
   1. 20:00 UTC — Freeze changes on source environment (`carveoutctl cutover dry-run
      inventories/cutover-waves.yml` — planned CLI, note as future dependency).
   2. 20:30 UTC — Final SAP replication sync check on `hdb-svc-prd-01`.
   3. 21:00 UTC — Final message queue drain confirmation (`mars-order-processing` source queue
      depth = 0).
   4. 22:00 UTC — DNS cutover: lower TTL zones already pre-staged 48h prior; flip private
      hosted zone records for `target-entity-a` and `target-entity-b` to point at their own
      EKS ingress/SAP endpoints.
   5. 23:00 UTC — Traffic shift validation: synthetic transactions against both entities'
      `order-svc` namespace.
   6. 00:00-04:00 UTC (Saturday) — Extended monitoring window, no manual changes unless
      triggered by a go/no-go failure.
   7. 04:00 UTC Saturday — Go/no-go checkpoint meeting.
   8. If GO: proceed to source decommission scheduling (post-hypercare, Wave 6 handoff).
      If NO-GO: invoke `runbooks/07-rollback-plan.md` immediately.
6. **Points de contrôle** — checkpoint after each step above with explicit pass/fail owner
   (reuse the roles table).
7. **Critères go/no-go** — reproduce the full YAML block from the original request:
   ```yaml
   go_no_go:
     - id: NETWORK-001
       description: Target VPC routes validated
       mandatory: true
     - id: SAP-001
       description: HANA clone healthcheck passed
       mandatory: true
     - id: EKS-001
       description: Critical services ready in target namespace
       mandatory: true
     - id: MSG-001
       description: DLQ and retry policy validated
       mandatory: true
   ```
   plus two more specific to Wave 5 itself:
   ```yaml
     - id: CUTOVER-001
       description: DNS propagation confirmed under 5 minutes in both target entities
       mandatory: true
     - id: CUTOVER-002
       description: Synthetic transaction success rate >= 99% post traffic-shift
       mandatory: true
   ```
8. **Rollback** — one-line pointer: "Any mandatory criterion failing after the 04:00 UTC
   checkpoint triggers `runbooks/07-rollback-plan.md` in full — do not attempt partial manual
   fixes during the change window."
9. **Communication** — plan: T-48h stakeholder notice, T-1h go-live notice, hourly status
   updates during the window to a (simulated) `#marssplit-cutover` channel, final go/no-go
   announcement, Monday morning all-hands summary.
10. **Hypercare** — one paragraph handoff: "Upon successful cutover, proceed immediately to
    `runbooks/08-hypercare.md` for the 30-day post-cutover support period (2026-09-21 →
    2026-10-20)."

- [ ] **Step 2: Consistency check**

```bash
grep -c "NETWORK-001\|SAP-001\|EKS-001\|MSG-001\|CUTOVER-001\|CUTOVER-002" runbooks/06-cutover-plan.md
```
Expected: count >= 6.

- [ ] **Step 3: Commit**

```bash
git add runbooks/06-cutover-plan.md
git commit -m "docs: add detailed wave 5 cutover plan runbook"
```

---

### Task 14: runbooks/07-rollback-plan.md + runbooks/08-hypercare.md

**Files:**
- Create: `runbooks/07-rollback-plan.md`
- Create: `runbooks/08-hypercare.md`

**Interfaces:**
- Consumes: `runbooks/06-cutover-plan.md` (Task 13)
- Produces: nothing downstream; terminal runbooks.

- [ ] **Step 1: Write runbooks/07-rollback-plan.md**

Same section structure as other runbooks. Fenêtre: triggered any time during the
2026-09-19→09-21 change window if a mandatory go/no-go criterion fails. Étapes: revert DNS
records to source endpoints, re-enable dual-write producers to source queues/brokers, confirm
source SAP instances still authoritative (never decommissioned until hypercare completes),
re-validate `NETWORK-001`/`SAP-001`/`EKS-001`/`MSG-001` against the source environment. Explicit
statement: "`source-company` is never decommissioned before Wave 6 completes — this is what
makes rollback possible through Wave 5."

- [ ] **Step 2: Write runbooks/08-hypercare.md**

Fenêtre: 2026-09-21 → 2026-10-20 (Wave 6, 30 days). Sections include an on-call rotation table,
escalation matrix (L1 entity ops → L2 domain lead → L3 Cutover Manager), daily health report
covering SAP/EKS/messaging metrics from `docs/observability.md`, and explicit hypercare exit
criteria: zero P1/P2 incidents in the final 7 days, all go/no-go criteria still green, formal
sign-off from both entities' stakeholders before decommissioning `source-company`.

- [ ] **Step 3: Consistency check**

```bash
grep -c "source-company" runbooks/07-rollback-plan.md && grep -c "2026-10-20" runbooks/08-hypercare.md
```
Expected: both counts >= 1.

- [ ] **Step 4: Commit**

```bash
git add runbooks/07-rollback-plan.md runbooks/08-hypercare.md
git commit -m "docs: add rollback plan and hypercare runbooks"
```

---

### Task 15: Mermaid diagrams

**Files:**
- Create: `diagrams/context.mmd`
- Create: `diagrams/aws-accounts.mmd`
- Create: `diagrams/network-topology.mmd`
- Create: `diagrams/sap-clone-sequence.mmd`
- Create: `diagrams/eks-migration-sequence.mmd`
- Create: `diagrams/cutover-timeline.mmd`

**Interfaces:**
- Consumes: account/CIDR/workload/wave facts from Global Constraints
- Produces: linked from `README.md` (Task 1) and `docs/architecture.md` (Task 2).

- [ ] **Step 1: Write diagrams/context.mmd**

```mermaid
flowchart TB
    MarsGroup["MarsGroup (source, pre-split)"] -->|splits into| Mobility["Mars Mobility"]
    MarsGroup -->|splits into| Services["Mars Services"]
    Mobility --> SAPMob["SAP hdb-mob-prd-01"]
    Services --> SAPSvc["SAP hdb-svc-prd-01/02"]
    Mobility --> EKSMob["EKS mobility-eks"]
    Services --> EKSSvc["EKS services-eks"]
```

- [ ] **Step 2: Write diagrams/aws-accounts.mmd**

```mermaid
flowchart TB
    subgraph Org["AWS Organization"]
        NET["network-account\n(TGW hub, 10.254.0.0/24)"]
        SEC["security-account\n(CloudTrail, GuardDuty)"]
        SHARED["shared-services\n(AD, CI/CD, 10.99.0.0/16)"]
        SRC["source-company\n(10.0.0.0/16)"]
        TA["target-entity-a\nMars Mobility (10.10.0.0/16)"]
        TB["target-entity-b\nMars Services (10.20.0.0/16)"]
    end
    SRC -- TGW attach --> NET
    TA -- TGW attach --> NET
    TB -- TGW attach --> NET
```

- [ ] **Step 3: Write diagrams/network-topology.mmd**

```mermaid
flowchart LR
    subgraph target-entity-a ["target-entity-a 10.10.0.0/16"]
        A_pub["public /24"]
        A_app["app-private /20"]
        A_data["data-private /20"]
    end
    subgraph target-entity-b ["target-entity-b 10.20.0.0/16"]
        B_pub["public /24"]
        B_app["app-private /20"]
        B_data["data-private /20"]
    end
    TGW["Transit Gateway (network-account)"]
    A_app -- tgw-attach /28 --> TGW
    B_app -- tgw-attach /28 --> TGW
```

- [ ] **Step 4: Write diagrams/sap-clone-sequence.mmd**

```mermaid
sequenceDiagram
    participant Source as hdb-mars-prd-01/02
    participant Snap as EBS Snapshot
    participant Mob as hdb-mob-prd-01
    participant Svc as hdb-svc-prd-01/02
    Source->>Snap: Create snapshot (data/log/backup)
    Snap->>Svc: Restore volumes to target-entity-b
    Source->>Mob: Retag in place (target-entity-a)
    Svc->>Svc: Run healthcheck (SAP-001)
    Mob->>Mob: Run healthcheck (SAP-001)
```

- [ ] **Step 5: Write diagrams/eks-migration-sequence.mmd**

```mermaid
sequenceDiagram
    participant Shared as mars-shared-eks
    participant MobEks as mobility-eks
    participant SvcEks as services-eks
    Shared->>MobEks: Deploy namespace copies
    Shared->>SvcEks: Deploy namespace copies
    MobEks->>MobEks: Validate pod readiness (EKS-001)
    SvcEks->>SvcEks: Validate pod readiness (EKS-001)
    MobEks->>MobEks: Shift ingress traffic
    SvcEks->>SvcEks: Shift ingress traffic
```

- [ ] **Step 6: Write diagrams/cutover-timeline.mmd**

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title MarsSplit Cutover Timeline
    section Waves
    Wave 0 Discovery           :2026-07-01, 2026-07-31
    Wave 1 Network segregation :2026-08-01, 2026-08-15
    Wave 2 SAP clone           :2026-08-16, 2026-09-05
    Wave 3 EKS migration       :2026-09-06, 2026-09-15
    Wave 4 Messaging cutover   :2026-09-16, 2026-09-19
    Wave 5 Cutover final       :2026-09-19, 2026-09-20
    Wave 6 Hypercare           :2026-09-21, 2026-10-20
```

- [ ] **Step 7: Syntax sanity check**

```bash
for f in diagrams/*.mmd; do grep -q '```' "$f" && echo "FAIL: $f contains markdown fences, should be raw mermaid" || echo "OK: $f"; done
```
Expected: `OK:` for all six files (the `.mmd` files must contain raw Mermaid syntax without
surrounding code fences — the fences shown in Steps 1-6 above are for this plan's readability
only, do not copy them into the `.mmd` files themselves).

- [ ] **Step 8: Commit**

```bash
git add diagrams/
git commit -m "docs: add Mermaid diagrams for context, accounts, network, SAP, EKS, cutover"
```

---

### Task 16: Final cross-repo consistency check

**Files:**
- No new files; verification only.

**Interfaces:**
- Consumes: every file produced in Tasks 1-15.
- Produces: final sign-off that the sub-project is complete and internally consistent.

- [ ] **Step 1: Verify every planned file exists**

```bash
for f in README.md docs/architecture.md docs/aws-multi-account-strategy.md docs/network-segregation.md docs/identity-and-access.md docs/sap-on-aws-design.md docs/eks-migration.md docs/messaging-migration.md docs/security-model.md docs/observability.md docs/risk-register.md docs/cost-control.md docs/interview-pitch.md docs/decisions/ADR-001-multi-account-strategy.md docs/decisions/ADR-002-transit-gateway-design.md docs/decisions/ADR-003-sap-simulation-approach.md docs/decisions/ADR-004-cutover-strategy.md runbooks/01-discovery.md runbooks/02-network-segregation.md runbooks/03-sap-clone.md runbooks/04-eks-migration.md runbooks/05-messaging-migration.md runbooks/06-cutover-plan.md runbooks/07-rollback-plan.md runbooks/08-hypercare.md diagrams/context.mmd diagrams/aws-accounts.mmd diagrams/network-topology.mmd diagrams/sap-clone-sequence.mmd diagrams/eks-migration-sequence.mmd diagrams/cutover-timeline.mmd; do
  [ -f "$f" ] || echo "MISSING: $f"
done
```
Expected: no output (all files present).

- [ ] **Step 2: Verify no forbidden CIDR/name drift**

```bash
grep -rL "10.10.0.0/16" docs/architecture.md docs/network-segregation.md runbooks/02-network-segregation.md runbooks/06-cutover-plan.md
```
Expected: no output (the target-entity-a CIDR appears in all four core files).

- [ ] **Step 3: Verify no secrets or real-looking credentials committed**

```bash
grep -rniE "password\s*=|AKIA[0-9A-Z]{16}|secret_key\s*=" README.md docs/ runbooks/ diagrams/
```
Expected: no output.

- [ ] **Step 4: Final commit (if any fixups were needed)**

```bash
git status --short
```
If clean, no commit needed — the sub-project is complete. If fixups were made in Steps 1-3,
commit them:
```bash
git add -A
git commit -m "docs: fix cross-repo consistency issues found in final review"
```

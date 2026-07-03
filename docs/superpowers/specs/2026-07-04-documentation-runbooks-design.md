# MarsSplit — Sous-projet 1 : Documentation & Runbooks (design)

## Statut
Approuvé par l'utilisateur le 2026-07-04. Premier sous-projet d'une série ; les sous-projets
suivants (Terraform, CLI Python `carveoutctl`, Ansible, Kubernetes) seront brainstormés et
planifiés séparément une fois ce socle documentaire posé.

## Objectif

Poser le narratif métier et l'architecture cible de MarsSplit sous forme de documentation
d'architecte crédible (docs + runbooks + ADRs + diagrammes Mermaid), sans écrire de code
d'infrastructure. Ce socle sert de référence pour tous les sous-projets suivants (Terraform,
CLI, Ansible, Kubernetes) : noms de comptes, CIDR, noms de workloads, et calendrier de vagues
doivent rester cohérents avec ce document dans tout le reste du repo.

## 1. Contexte métier (narratif)

**MarsGroup** est un groupe historique qui se scinde en deux entités indépendantes à la date de
cutover simulée **2026-09-21** :

- **Mars Mobility** — activité véhicules/logistique. Conserve le legacy SAP ECC/S4 "core" en le
  faisant évoluer in-place vers son propre compte AWS.
- **Mars Services** — activité services/support. Reçoit un **clone complet** de la stack SAP
  ainsi qu'une nouvelle stack EKS indépendante.

Avant le cutover, le carve-out doit livrer :
- deux organisations AWS cloisonnées (réseau, IAM, DNS) ;
- deux copies validées de SAP (HANA + app tier) ;
- deux clusters EKS ;
- une messagerie dupliquée sans perte de message (SQS + RabbitMQ) ;
- un hypercare de 30 jours post-bascule avec plan de rollback documenté.

## 2. Structure des comptes AWS (landing zone)

Organisation AWS unique, 6 comptes :

| Compte | Rôle | CIDR VPC principal |
|---|---|---|
| `network-account` | Hub Transit Gateway, Route53 Resolver, DNS privé partagé transitoire | `10.254.0.0/24` (inspection/hub, pas de charge applicative) |
| `security-account` | CloudTrail organisationnel, GuardDuty delegated admin, Security Hub, bucket de log archive | — (pas de VPC applicatif) |
| `shared-services` | AD géré (simulé), CI/CD, registre d'artefacts | `10.99.0.0/16` |
| `source-company` (MarsGroup legacy) | Environnement source, **décommissionné après hypercare** (fin prévue 2026-10-20) | `10.0.0.0/16` |
| `target-entity-a` (Mars Mobility) | Cible carve-out A | `10.10.0.0/16` |
| `target-entity-b` (Mars Services) | Cible carve-out B | `10.20.0.0/16` |

Découpage subnet standard par VPC applicatif, répliqué sur 3 AZ :
- `public` `/24`
- `app-private` `/20`
- `data-private` `/20`
- `tgw-attach` `/28`

**Règle d'isolation réseau** : après la Wave 3 (voir §4), aucune route directe source↔target
n'est autorisée. Tout trafic inter-comptes transite par le Transit Gateway avec des route
tables ségréguées par entité (pas de route table partagée entre `target-entity-a` et
`target-entity-b`).

## 3. Workloads simulés (nommage de référence)

Ces noms sont la référence unique à réutiliser tel quel dans tout Terraform/Ansible/CLI futur.

**SAP**
- Source : `sap-app-mars-prd-01` (app server), `hdb-mars-prd-01` (HANA primary), `hdb-mars-prd-02` (HANA replica)
- Cible Mobility (in-place) : `hdb-mob-prd-01`
- Cible Services (nouveau clone) : `hdb-svc-prd-01` (primary), `hdb-svc-prd-02` (replica)

**EKS**
- Source : cluster partagé `mars-shared-eks`
- Cibles : `mobility-eks`, `services-eks`
- Namespaces applicatifs : `order-svc`, `billing-svc`, `partner-gateway`

**Messaging**
- SQS : `mars-order-processing`, `mars-invoice-processing` (+ DLQ associées)
- RabbitMQ : broker source `mars-mq-shared` → brokers cibles `mobility-mq`, `services-mq`

## 4. Vagues de migration (calendrier de référence)

| Wave | Contenu | Fenêtre |
|---|---|---|
| 0 | Discovery & inventaire | 2026-07 |
| 1 | Ségrégation réseau (comptes, TGW, DNS) | 2026-08-01 → 2026-08-15 |
| 2 | Clone SAP + validation HANA | 2026-08-16 → 2026-09-05 |
| 3 | Migration EKS (blue/green namespaces) | 2026-09-06 → 2026-09-15 |
| 4 | Bascule messagerie (SQS/RabbitMQ) | 2026-09-16 → 2026-09-19 |
| 5 | Cutover final (bascule DNS + trafic) | Week-end 2026-09-19 → 2026-09-20 |
| 6 | Hypercare | 2026-09-21 → 2026-10-20 (30 jours) |

## 5. Périmètre de ce sous-projet

Uniquement de la documentation (Markdown) et des diagrammes (Mermaid). Pas de Terraform, pas de
code Python, pas d'Ansible, pas de manifests Kubernetes — ces éléments feront l'objet de
sous-projets séparés, brainstormés individuellement, qui référenceront ce document comme source
de vérité pour la nomenclature.

### Fichiers à produire

- `README.md` (racine) — pitch, architecture résumée, installation (marquer clairement les
  parties "à venir" pour Terraform/CLI qui n'existent pas encore), commandes principales prévues,
  démo, livrables, limites, coût AWS, sécurité.
- `docs/architecture.md` — contexte source, architecture cible, séparation des comptes, réseau,
  identité, SAP, EKS, messaging, observability.
- `docs/aws-multi-account-strategy.md`
- `docs/network-segregation.md`
- `docs/identity-and-access.md`
- `docs/sap-on-aws-design.md`
- `docs/eks-migration.md`
- `docs/messaging-migration.md`
- `docs/security-model.md`
- `docs/observability.md`
- `docs/risk-register.md`
- `docs/cost-control.md`
- `docs/interview-pitch.md`
- `docs/decisions/ADR-001-multi-account-strategy.md`
- `docs/decisions/ADR-002-transit-gateway-design.md`
- `docs/decisions/ADR-003-sap-simulation-approach.md`
- `docs/decisions/ADR-004-cutover-strategy.md`
- `runbooks/01-discovery.md`
- `runbooks/02-network-segregation.md`
- `runbooks/03-sap-clone.md`
- `runbooks/04-eks-migration.md`
- `runbooks/05-messaging-migration.md`
- `runbooks/06-cutover-plan.md` (le plus détaillé : prérequis, rôles, planning, fenêtres de
  changement, étapes, commandes, points de contrôle, critères go/no-go, rollback, communication,
  hypercare)
- `runbooks/07-rollback-plan.md`
- `runbooks/08-hypercare.md`
- `diagrams/context.mmd`
- `diagrams/aws-accounts.mmd`
- `diagrams/network-topology.mmd`
- `diagrams/sap-clone-sequence.mmd`
- `diagrams/eks-migration-sequence.mmd`
- `diagrams/cutover-timeline.mmd`

### Critères d'acceptation

- Chaque document utilise la nomenclature exacte du §2/§3/§4 (comptes, CIDR, noms de workloads,
  dates de wave) — pas d'incohérence entre fichiers.
- `runbooks/06-cutover-plan.md` contient explicitement : rôles/responsabilités, fenêtre de
  changement précise, étapes numérotées avec commandes indicatives, points de contrôle, critères
  go/no-go (repris de l'exemple fourni par l'utilisateur), procédure de rollback, plan de
  communication, transition vers hypercare.
- Les ADR suivent un format court et standard (Contexte / Décision / Conséquences).
- Les diagrammes Mermaid sont syntaxiquement valides et reflètent les comptes/flux du §2-4.
- Aucun secret, aucune IP publique réelle, aucune donnée d'entreprise réelle.
- Le README ne prétend pas que du code existe s'il n'existe pas encore.

## 6. Hors périmètre (sous-projets futurs)

- Modules et environnements Terraform
- CLI Python `carveoutctl`
- Playbooks Ansible
- Manifests Kubernetes/Helm
- Inventaires YAML détaillés (au-delà de ce qui est cité en exemple dans les runbooks)
- CI/CD GitHub Actions
- Fichiers `.claude/` (CLAUDE.md, skills, rules)

Chacun de ces éléments fera l'objet de son propre cycle brainstorming → spec → plan.

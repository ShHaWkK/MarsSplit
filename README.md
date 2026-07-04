# MarsSplit

MarsSplit est un laboratoire d'infrastructure AWS qui simule le carve-out d'un grand groupe,
**MarsGroup**, en deux entités indépendantes : **Mars Mobility** et **Mars Services**. Le projet
documente, de bout en bout, comment une équipe d'architecture cloud senior planifie, sécurise et
exécute la scission d'un environnement AWS partagé — réseau, comptes, données, applications SAP —
sans dépendre d'un ERP réel ni d'une infrastructure de production coûteuse.

## Pourquoi ce projet existe

Les migrations de carve-out SAP (séparation d'un environnement SAP HANA partagé entre deux
entités juridiques distinctes) sont parmi les projets d'infrastructure les plus complexes et les
plus risqués du cloud d'entreprise : fenêtres de bascule ("cutover") courtes, zéro tolérance à la
perte de données, dépendances réseau enchevêtrées, et budgets de licences SAP HANA qui rendent tout
bac à sable prohibitif. MarsSplit reproduit la démarche d'architecture — landing zone multi-comptes,
isolation réseau, plan de bascule, gestion de l'hypercare — sans provisionner de réelle instance SAP
HANA, afin de démontrer des compétences d'architecte AWS senior sur ce type de programme, à coût
d'infrastructure nul pour ce sous-projet.

## Architecture summary

La landing zone cible s'appuie sur une architecture à 6 comptes AWS, isolés et interconnectés via
un hub réseau central :

| Compte | Rôle | CIDR |
|---|---|---|
| `network-account` | Hub réseau central (Transit Gateway, DNS partagé, inspection) | `10.254.0.0/24` |
| `security-account` | Centralisation logs, GuardDuty, Security Hub, audit | — |
| `shared-services` | Services partagés inter-entités (CI/CD, artefacts, outillage transverse) | `10.99.0.0/16` |
| `source-company` | Environnement MarsGroup avant scission (source du carve-out) | `10.0.0.0/16` |
| `target-entity-a` | Mars Mobility — première entité cible post-scission | `10.10.0.0/16` |
| `target-entity-b` | Mars Services — seconde entité cible post-scission | `10.20.0.0/16` |

L'isolation réseau entre comptes repose sur un **AWS Transit Gateway** hébergé dans
`network-account` : chaque compte cible (`target-entity-a`, `target-entity-b`) dispose de son
propre attachement VPC, avec des tables de routage dédiées qui empêchent toute communication
directe inter-entités après la bascule, tout en conservant transitoirement les routes nécessaires
vers `source-company` et `shared-services` pendant la période de transition.

## Diagrams

Les diagrammes d'architecture (Mermaid) seront livrés dans une tâche ultérieure (Task 8). Une fois
présents, ils seront consultables directement dans le dépôt :

```mermaid
%% See diagrams/context.mmd for the full system context diagram
```

See [context diagram](diagrams/context.mmd).

```mermaid
%% See diagrams/aws-accounts.mmd for the 6-account landing zone diagram
```

See [AWS accounts diagram](diagrams/aws-accounts.mmd).

```mermaid
%% See diagrams/network-topology.mmd for the Transit Gateway network topology
```

See [network topology diagram](diagrams/network-topology.mmd).

## Installation

Terraform modules, the `carveoutctl` CLI, Ansible playbooks, and Kubernetes manifests are planned
in future sub-projects and are not yet present in this repository. This sub-project delivers
documentation and runbooks only.

## Planned commands (planned, not yet implemented)

Aperçu de l'interface en ligne de commande `carveoutctl` prévue dans un sous-projet futur :

```bash
# Validate the target account inventory against the landing zone spec
carveoutctl inventory validate --account target-entity-a

# Validate network isolation rules (Transit Gateway routes, security groups)
carveoutctl network validate --from source-company --to target-entity-b

# Generate and validate the cutover execution plan
carveoutctl cutover plan --window 2026-09-19..2026-09-20

# Check hypercare status across all target accounts
carveoutctl hypercare status --since 2026-09-21
```

## Demo

L'artefact le plus abouti à lire en premier est le
[plan de bascule (`runbooks/06-cutover-plan.md`)](runbooks/06-cutover-plan.md), qui détaille le
déroulé du weekend de cutover (2026-09-19 → 2026-09-20) et la période d'hypercare qui suit
(2026-09-21 → 2026-10-20).

## Livrables

Ce sous-projet livre uniquement de la documentation et des runbooks :

- `docs/` — modèles de coût, modèle de sécurité, décisions d'architecture (ADRs)
- `runbooks/` — procédures opérationnelles pas-à-pas, dont le plan de bascule
- `diagrams/` — diagrammes Mermaid (contexte, comptes AWS, topologie réseau) — à venir (Task 8)
- ADRs — décisions d'architecture documentées et justifiées

## Limites

Aucune ressource AWS réelle n'est déployée dans ce sous-projet : c'est une démarche 100%
documentaire. SAP HANA, EKS et la messagerie inter-applicative sont des **simulations
narratives**, en attente d'une implémentation Terraform dans un sous-projet ultérieur.

## Coût AWS

**$0** pour ce sous-projet : aucune infrastructure n'est provisionnée, uniquement de la
documentation. Voir [`docs/cost-control.md`](docs/cost-control.md) pour le modèle de coût cible
une fois l'infrastructure réellement déployée.

## Sécurité

Voir [`docs/security-model.md`](docs/security-model.md) pour le modèle de sécurité complet.
Aucun secret n'est stocké dans ce dépôt.

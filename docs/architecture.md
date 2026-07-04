# Architecture MarsSplit

Ce document est la référence architecturale canonique du projet MarsSplit. Il décrit l'état
source (MarsGroup), l'état cible (Mars Mobility / Mars Services) et les principes de séparation
appliqués à travers le réseau, l'identité, SAP, EKS, la messagerie et l'observabilité. Les
documents détaillés de chaque domaine complètent ce narratif et y renvoient (et inversement).

## 1. Contexte source

Avant le carve-out, MarsGroup opère une organisation AWS unique et partagée. Les charges de
travail SAP, la plateforme Kubernetes et la messagerie applicative sont mutualisées entre ce qui
deviendra plus tard deux entités distinctes :

- Un paysage SAP unique, avec un serveur applicatif `sap-app-mars-prd-01` adossé à deux instances
  HANA en scale-out, `hdb-mars-prd-01` et `hdb-mars-prd-02`.
- Un cluster Kubernetes partagé, `mars-shared-eks`, hébergeant les charges applicatives des deux
  futures entités.
- Une messagerie partagée : des files SQS (`mars-order-processing`, `mars-invoice-processing`) et
  un broker RabbitMQ partagé, `mars-mq-shared`.
- Un compte AWS `source-company` unique (CIDR `10.0.0.0/16`), sans séparation réseau ni IAM entre
  les futurs périmètres Mars Mobility et Mars Services.

Cet existant constitue le point de départ du carve-out : chaque section suivante décrit comment
cet état partagé est décomposé en deux entités indépendantes.

## 2. Architecture cible

L'état cible du carve-out sépare MarsGroup en deux entités indépendantes, chacune disposant de sa
propre chaîne de bout en bout :

- **Mars Mobility** (`target-entity-a`) : compte AWS dédié, VPC dédié (`10.10.0.0/16`), cluster
  EKS dédié (`mobility-eks`), clone SAP dédié (`hdb-mob-prd-01`) et broker de messagerie dédié
  (`mobility-mq`).
- **Mars Services** (`target-entity-b`) : compte AWS dédié, VPC dédié (`10.20.0.0/16`), cluster
  EKS dédié (`services-eks`), clone SAP dédié avec haute disponibilité (`hdb-svc-prd-01` /
  `hdb-svc-prd-02`) et broker de messagerie dédié (`services-mq`).

Les deux entités partagent uniquement les services transverses de la landing zone (réseau hub,
sécurité, services partagés), sans jamais partager directement leurs charges applicatives, leurs
comptes ou leurs plages IP. Le compte source (`source-company`) est décommissionné une fois la
période d'hypercare terminée, le 2026-10-20.

## 3. Séparation des comptes

La landing zone cible repose sur six comptes AWS, dont les rôles et plages d'adressage sont fixés
comme suit :

| Nom du compte      | Rôle                                   | CIDR             |
|---------------------|-----------------------------------------|------------------|
| `network-account`   | Hub réseau (Transit Gateway)            | `10.254.0.0/24`  |
| `security-account`  | Sécurité transverse (pas de VPC)        | —                |
| `shared-services`   | Services partagés                       | `10.99.0.0/16`   |
| `source-company`    | MarsGroup source (décommissionné après hypercare, fin le 2026-10-20) | `10.0.0.0/16` |
| `target-entity-a`   | Mars Mobility                           | `10.10.0.0/16`   |
| `target-entity-b`   | Mars Services                           | `10.20.0.0/16`   |

Cette table est la référence canonique des comptes et CIDR pour l'ensemble du projet ; tout
document ultérieur (réseau, IAM, SAP, EKS, messagerie) doit s'y aligner.

## 4. Réseau

Chaque VPC (`source-company`, `target-entity-a`, `target-entity-b`) suit le même plan
d'adressage en sous-réseaux, répliqué sur 3 zones de disponibilité :

- `public/24` — sous-réseaux publics (bastions, NAT gateways, load balancers externes).
- `app-private/20` — sous-réseaux privés applicatifs (EKS, SAP application servers).
- `data-private/20` — sous-réseaux privés données (HANA, bases de données managées).
- `tgw-attach/28` — sous-réseaux dédiés à l'attachement au Transit Gateway.

Le compte `network-account` héberge le Transit Gateway (TGW) qui interconnecte l'ensemble des
VPC via des attachements dédiés. La règle d'isolation cible est stricte : **après la Wave 3 de la
bascule, aucune route directe source↔cible ne doit exister**. Le TGW applique des tables de
routage segrégées par entité, de sorte que `target-entity-a` et `target-entity-b` ne peuvent pas
communiquer directement entre elles, ni avec `source-company` une fois cette étape franchie. Le
détail des tables de routage, des attachements et du séquencement des vagues est décrit dans
`docs/network-segregation.md`.

## 5. Identité

La séparation des identités et des annuaires (IAM, Active Directory, fédération SSO) entre Mars
Mobility et Mars Services est traitée en détail dans `docs/identity-and-access.md`. Ce document
architectural se limite à rappeler que chaque entité cible dispose de son propre périmètre
d'identité, aligné sur son compte AWS dédié, sans partage de rôles ou de comptes de service entre
les deux entités après la bascule.

## 6. SAP

Le paysage SAP source est constitué d'un serveur applicatif unique et d'une base HANA en
scale-out :

- `sap-app-mars-prd-01` (serveur applicatif source)
- `hdb-mars-prd-01` / `hdb-mars-prd-02` (nœuds HANA source)

Après le carve-out, chaque entité dispose de son propre clone SAP :

- Mars Mobility : `hdb-mob-prd-01`
- Mars Services : `hdb-svc-prd-01` / `hdb-svc-prd-02`

La stratégie de clonage, de bascule et de validation du paysage SAP est détaillée dans
`docs/sap-on-aws-design.md`.

## 7. EKS

Le cluster Kubernetes partagé `mars-shared-eks` est scindé en deux clusters indépendants, un par
entité cible : `mobility-eks` pour Mars Mobility et `services-eks` pour Mars Services. Le détail
de la migration (répartition des charges, séquencement, données persistantes) est décrit dans
`docs/eks-migration.md`.

## 8. Messaging

La messagerie applicative partagée est également scindée par entité :

- Les files SQS `mars-order-processing` et `mars-invoice-processing` sont réparties entre les
  deux entités cibles.
- Le broker RabbitMQ partagé `mars-mq-shared` est scindé en `mobility-mq` (Mars Mobility) et
  `services-mq` (Mars Services).

Le détail de la migration de la messagerie (mapping des files, séquencement, double-écriture
éventuelle) est décrit dans `docs/messaging-migration.md`.

## 9. Observability

La stratégie d'observabilité (métriques, logs, traces, alerting) applicable à la landing zone et
aux deux entités cibles est détaillée dans `docs/observability.md`.

## 10. Diagramme de principe

Le diagramme ci-dessous illustre de façon simplifiée les limites de comptes et les flux réseau
autorisés après la Wave 3 (isolation source↔cible complète, tables de routage TGW segrégées par
entité).

```mermaid
graph TB
    subgraph network-account["network-account (10.254.0.0/24)"]
        TGW[Transit Gateway]
    end

    subgraph security-account["security-account"]
        SEC[Sécurité transverse]
    end

    subgraph shared-services["shared-services (10.99.0.0/16)"]
        SHARED[Services partagés]
    end

    subgraph source-company["source-company (10.0.0.0/16)"]
        SRC_SAP["sap-app-mars-prd-01\nhdb-mars-prd-01/02"]
        SRC_EKS["mars-shared-eks"]
        SRC_MQ["mars-mq-shared"]
    end

    subgraph target-entity-a["target-entity-a / Mars Mobility (10.10.0.0/16)"]
        MOB_SAP["hdb-mob-prd-01"]
        MOB_EKS["mobility-eks"]
        MOB_MQ["mobility-mq"]
    end

    subgraph target-entity-b["target-entity-b / Mars Services (10.20.0.0/16)"]
        SVC_SAP["hdb-svc-prd-01/02"]
        SVC_EKS["services-eks"]
        SVC_MQ["services-mq"]
    end

    source-company -- attachement TGW --> TGW
    target-entity-a -- attachement TGW --> TGW
    target-entity-b -- attachement TGW --> TGW
    TGW -.->|"route table Mobility (isolée)"| target-entity-a
    TGW -.->|"route table Services (isolée)"| target-entity-b
    TGW -.->|"aucune route directe source <-> cible après Wave 3"| source-company
```

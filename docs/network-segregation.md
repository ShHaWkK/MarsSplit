# Ségrégation réseau

Ce document détaille la topologie réseau, la conception du Transit Gateway (TGW) et les règles de
ségrégation appliquées au fil des vagues de bascule de MarsSplit. Il complète `docs/architecture.md`
(section 4, « Réseau »), qui reste la référence canonique pour les CIDR de comptes et la règle
d'isolation cible.

## 1. Topologie réseau

Chaque compte porteur de charge (`source-company`, `target-entity-a`, `target-entity-b`) héberge
un VPC dédié, dimensionné selon la table de CIDR suivante (reprise de `docs/architecture.md`) :

| Compte              | CIDR VPC         |
|---------------------|------------------|
| `source-company`    | `10.0.0.0/16`    |
| `target-entity-a`    | `10.10.0.0/16`   |
| `target-entity-b`    | `10.20.0.0/16`   |
| `network-account`   | `10.254.0.0/24`  |
| `shared-services`   | `10.99.0.0/16`   |

Chacun de ces VPC (à l'exception de `network-account`, dont le rôle se limite au hub TGW, et de
`security-account`, qui ne porte aucun VPC) suit le même plan de sous-réseaux, répliqué sur 3
zones de disponibilité :

| Sous-réseau      | Taille | Usage                                                     |
|------------------|--------|------------------------------------------------------------|
| `public`         | `/24`  | Bastions, NAT gateways, load balancers externes             |
| `app-private`    | `/20`  | Charges applicatives (EKS, serveurs applicatifs SAP)         |
| `data-private`   | `/20`  | Données (HANA, bases de données managées)                    |
| `tgw-attach`     | `/28`  | Sous-réseau dédié à l'attachement au Transit Gateway          |

Ce plan d'adressage identique (public/24, app-private/20, data-private/20, tgw-attach/28, × 3 AZ)
sur chacun des VPC de charge garantit qu'aucun chevauchement de CIDR n'existe entre
`source-company`, `target-entity-a` et `target-entity-b`, condition nécessaire à toute
interconnexion via le Transit Gateway.

## 2. Transit Gateway

Le compte `network-account` héberge le Transit Gateway (TGW), point d'interconnexion unique de la
landing zone :

- Chaque VPC de charge (`source-company`, `target-entity-a`, `target-entity-b`, et
  potentiellement `shared-services`) dispose d'un **attachement TGW dédié**, réalisé depuis son
  sous-réseau `tgw-attach/28` sur chacune des 3 AZ.
- Le TGW n'utilise pas une table de routage unique partagée : il applique des **tables de routage
  segrégées par entité**, distinctes de la table de routage par défaut :
  - `rtb-target-a` : table de routage associée à l'attachement de `target-entity-a`, ne propageant
    que les routes nécessaires à cette entité (réseau hub, services partagés, et, tant que la
    bascule n'a pas atteint la Wave 3, `source-company`).
  - `rtb-target-b` : table de routage équivalente pour `target-entity-b`, strictement isolée de
    `rtb-target-a`.
  - Aucune propagation croisée n'existe entre `rtb-target-a` et `rtb-target-b` : les routes de
    l'attachement `target-entity-a` ne sont jamais propagées dans `rtb-target-b`, et
    réciproquement. C'est cette absence de propagation croisée qui matérialise, au niveau du TGW,
    la règle d'isolation « aucune route directe source↔cible après la Wave 3 » énoncée dans
    `docs/architecture.md`.
- `network-account` reste le seul compte à administrer le TGW et ses tables de routage ; aucun
  compte de charge ne peut modifier une association ou une propagation de route, ce qui garantit
  que l'application de la ségrégation reste centralisée et auditable depuis un unique compte.

## 3. DNS privé

La résolution DNS privée suit une transition en deux temps, alignée sur le séquencement des
vagues :

- **Pendant les Waves 1 à 4**, un **Route 53 Resolver partagé transitoire** est hébergé dans
  `network-account`. Il centralise la résolution des noms internes pour l'ensemble des VPC
  connectés au TGW (`source-company`, `target-entity-a`, `target-entity-b`), via des règles de
  transfert (forwarding rules) associées à chaque VPC. Ce résolveur partagé permet aux charges qui
  n'ont pas encore été basculées de continuer à résoudre les noms des deux univers (source et
  cible) pendant la période de coexistence.
- **Après la Wave 5**, ce résolveur partagé est **décommissionné**, et chaque entité cible reçoit
  ses propres **zones hébergées privées (private hosted zones)** Route 53, créées et gérées dans
  son propre compte (`target-entity-a`, `target-entity-b`), sans partage de zone ni de règle de
  résolution entre les deux entités. Cette étape matérialise, au niveau DNS, la même isolation
  complète que celle appliquée au niveau des tables de routage TGW.
- Le compte `source-company` n'a plus besoin de résolution DNS partagée une fois son
  décommissionnement engagé en Wave 6, la résolution résiduelle éventuelle étant limitée à des
  besoins de rollback ponctuels.

## 4. Règles de ségrégation par wave

Le tableau suivant mappe chaque vague de bascule aux règles de routage réseau autorisées entre
comptes :

| Wave | Période                        | Règles de routage autorisées                                                                 |
|------|----------------------------------|-------------------------------------------------------------------------------------------------|
| Wave 0 — Discovery       | 2026-07                          | Aucun changement réseau ; `source-company` seul, pas encore d'attachement TGW vers les cibles.  |
| Wave 1 — Network segregation | 2026-08-01 → 2026-08-15     | `source-company` ↔ `network-account` uniquement (attachement TGW initial, préparation du hub).  |
| Wave 2 — SAP clone       | 2026-08-16 → 2026-09-05          | `source-company` ↔ `network-account` ↔ `target-entity-a`/`target-entity-b` autorisé de façon contrôlée pour la réplication SAP (flux HANA de clonage), toujours via TGW, jamais en direct.  |
| Wave 3 — EKS migration   | 2026-09-06 → 2026-09-15          | Bascule de la règle d'isolation cible : **plus aucune route directe source↔cible** ; les tables `rtb-target-a` / `rtb-target-b` cessent de propager vers `source-company` sauf flux de migration explicitement whitelistés le temps du transfert EKS.                                |
| Wave 4 — Messaging cutover | 2026-09-16 → 2026-09-19        | Isolation source↔cible maintenue ; derniers flux de double-écriture messagerie limités à des routes explicites et temporaires vers `network-account`, jamais directes entre entités.         |
| Wave 5 — Cutover final   | 2026-09-19/20 (weekend)          | `target-entity-a` et `target-entity-b` sont **fully isolées l'une de l'autre et de `source-company`** ; seules les routes vers `network-account` et `shared-services` subsistent.  |
| Wave 6 — Hypercare       | 2026-09-21 → 2026-10-20          | Isolation totale maintenue ; `source-company` conservé en lecture/secours minimal sans route de production, jusqu'à son décommissionnement le 2026-10-20.                                       |

La ligne directrice constante de ce tableau est que toute communication inter-comptes transite
exclusivement par le TGW de `network-account`, et que la fenêtre de tolérance aux flux
source↔cible se referme définitivement à la Wave 3, sans exception après la Wave 5.

## 5. Flux partenaires externes

Le trafic entrant en provenance de partenaires externes (interconnexions B2B, VPN, Direct Connect)
suit une règle d'ingress unique :

- Tout flux partenaire externe **entre exclusivement via `network-account`**, qui héberge les
  ressources de connectivité externe (VPN Gateway, Direct Connect Gateway, ou équivalent) associées
  au Transit Gateway.
- Aucun compte de charge (`target-entity-a`, `target-entity-b`, `source-company`,
  `shared-services`) ne reçoit de connexion partenaire directe : le trafic est systématiquement
  routé depuis `network-account` vers le VPC de destination via l'attachement TGW et la table de
  routage segrégée de l'entité concernée (`rtb-target-a` ou `rtb-target-b`).
- Cette centralisation garantit que les règles de pare-feu, d'inspection et de journalisation du
  trafic partenaire sont appliquées une seule fois, au niveau du hub, plutôt que dupliquées (et
  potentiellement incohérentes) dans chaque compte de charge. Elle garantit également qu'un
  partenaire configuré pour communiquer avec Mars Mobility ne peut, par construction, atteindre
  directement le VPC de Mars Services, et réciproquement.

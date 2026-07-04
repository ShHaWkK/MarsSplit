# Stratégie multi-comptes AWS

Ce document détaille la stratégie multi-comptes AWS de MarsSplit et complète
`docs/architecture.md` (section 3, « Séparation des comptes »), qui reste la référence canonique
pour la liste des comptes et des CIDR. Il approfondit le pourquoi de l'approche multi-comptes, la
structure d'organisation AWS retenue, la délégation des responsabilités de sécurité, et le cycle
de vie du compte source.

## 1. Pourquoi multi-comptes

Le choix d'une architecture multi-comptes AWS plutôt que d'un compte unique segmenté par VPC ou
par tag repose sur trois arguments principaux :

- **Isolation du blast radius** : un compte AWS constitue une frontière de sécurité et de panne
  bien plus étanche qu'une frontière logique interne (VPC, tag, compte IAM applicatif). Un
  incident (erreur de configuration, compromission, quota épuisé) dans `target-entity-a` ne peut
  pas se propager à `target-entity-b` ou à `source-company`, car ils ne partagent ni API AWS, ni
  quotas de service, ni espace de nommage de ressources.
- **Séparation de la facturation** : chaque entité cible (Mars Mobility, Mars Services) doit
  pouvoir justifier ses propres coûts d'infrastructure de façon indépendante, en vue de la
  séparation juridique et financière des deux sociétés issues du carve-out. Un compte AWS dédié
  par entité rend cette séparation triviale (Cost Explorer, Billing, tags de compte) sans devoir
  reconstruire une allocation de coûts a posteriori sur un compte partagé.
- **Frontière IAM comme primitive d'isolation la plus forte** : dans AWS, la frontière de compte
  est la primitive d'isolation la plus robuste disponible, plus forte qu'une policy IAM, un
  security group ou un OU-level SCP à elle seule. Elle garantit qu'aucun rôle IAM de
  `target-entity-a` ne peut, même par erreur de configuration, obtenir un accès implicite aux
  ressources de `target-entity-b`. C'est cette propriété qui permet à MarsSplit de traiter les deux
  entités cibles comme deux organisations indépendantes dès la fin de la bascule.

Ces trois arguments justifient que chaque domaine du carve-out (réseau, SAP, EKS, messagerie,
identité) soit conçu autour de comptes AWS séparés plutôt que d'un partitionnement interne à un
compte unique.

## 2. Comptes et rôles

La landing zone cible de MarsSplit repose sur six comptes AWS. Cette table reproduit celle de
`docs/architecture.md` (section 3) et en reste strictement dépendante :

| Nom du compte      | Rôle                                   | CIDR             |
|---------------------|-----------------------------------------|------------------|
| `network-account`   | Hub réseau (Transit Gateway)            | `10.254.0.0/24`  |
| `security-account`  | Sécurité transverse (pas de VPC)        | —                |
| `shared-services`   | Services partagés                       | `10.99.0.0/16`   |
| `source-company`    | MarsGroup source (décommissionné après hypercare, fin le 2026-10-20) | `10.0.0.0/16` |
| `target-entity-a`   | Mars Mobility                           | `10.10.0.0/16`   |
| `target-entity-b`   | Mars Services                           | `10.20.0.0/16`   |

Chacun de ces comptes a une responsabilité unique et non ambiguë : `network-account` ne porte
aucune charge applicative, `security-account` ne porte aucun VPC, et les comptes de charge
(`shared-services`, `source-company`, `target-entity-a`, `target-entity-b`) ne portent aucune
fonction de hub réseau ou de sécurité transverse. Cette séparation stricte des responsabilités
est ce qui permet la découpe en OU décrite ci-dessous.

## 3. Organisation AWS (SCP niveau conceptuel)

Les six comptes sont rattachés à une AWS Organization unique, structurée en unités
d'organisation (OU) reflétant leur fonction plutôt que leur ordre de création. La structure
retenue, à un niveau conceptuel (sans détail des SCP JSON, hors périmètre de ce document) :

```
Root
├── Security
│   └── security-account
├── Network
│   └── network-account
└── Workloads
    ├── shared-services
    ├── source-company
    ├── target-entity-a
    └── target-entity-b
```

- L'OU **Security** isole le compte de sécurité transverse, qui reçoit des SCP restreignant
  strictement les actions autorisées (pas de ressources applicatives, accès limité aux services de
  sécurité et d'audit).
- L'OU **Network** isole le compte hub réseau, avec des SCP autorisant la gestion du Transit
  Gateway et des ressources de connectivité, mais interdisant le déploiement de charges
  applicatives.
- L'OU **Workloads** regroupe l'ensemble des comptes porteurs de charges applicatives ou de
  services partagés : `shared-services`, `source-company` et les deux comptes cibles
  `target-entity-a` / `target-entity-b`. Des SCP communes au niveau de l'OU Workloads garantissent
  un socle de sécurité minimal (régions autorisées, interdiction de désactivation de CloudTrail,
  etc.), tandis que des SCP spécifiques à chaque compte enfant renforcent l'isolation entre
  entités (par exemple, interdiction pour les rôles de `target-entity-a` d'assumer des rôles dans
  `target-entity-b`).

Cette structure en OU par fonction (Security / Network / Workloads) plutôt que par entité
juridique permet d'appliquer des garde-fous transverses cohérents tout en laissant chaque compte
de charge évoluer indépendamment au sein de l'OU Workloads.

## 4. Delegated admin

Les services de sécurité transverses à l'organisation (Amazon GuardDuty, AWS Security Hub) sont
configurés en mode **delegated administrator**, avec le compte `security-account` comme compte
délégué :

- `security-account` reçoit la délégation d'administration GuardDuty et Security Hub au niveau de
  l'AWS Organization, ce qui lui permet d'agréger les findings de sécurité de l'ensemble des
  comptes membres (`network-account`, `shared-services`, `source-company`, `target-entity-a`,
  `target-entity-b`) sans qu'aucun de ces comptes n'ait besoin d'un accès croisé aux autres.
- Le compte de management de l'organisation (root) délègue cette responsabilité une fois, puis
  n'intervient plus dans la gestion quotidienne de la sécurité : toute la visibilité opérationnelle
  (findings GuardDuty, score Security Hub, standards de conformité) est consommée depuis
  `security-account`.
- Cette délégation reste stable à travers toutes les vagues de bascule (Wave 0 à Wave 6) : elle ne
  dépend pas de l'état d'avancement du carve-out réseau ou applicatif, et continue de couvrir
  `source-company` jusqu'à son décommissionnement.

## 5. Cycle de vie du compte source

Le compte `source-company` (CIDR `10.0.0.0/16`) n'est pas destiné à survivre indéfiniment : il
représente l'état pré-carve-out de MarsGroup et suit un cycle de vie borné dans le temps :

- Il reste actif et pleinement opérationnel pendant les vagues de bascule (Wave 0 à Wave 5), le
  temps que les charges (SAP, EKS, messagerie) soient progressivement migrées vers
  `target-entity-a` et `target-entity-b`.
- Pendant la Wave 6 (Hypercare, 2026-09-21 → 2026-10-20), `source-company` est maintenu en lecture
  ou en secours minimal, principalement pour permettre un retour arrière ou la validation finale
  de non-régression, mais ne porte plus de trafic de production.
- À l'issue de la période d'hypercare, le **2026-10-20**, `source-company` est décommissionné : ses
  ressources sont supprimées, son attachement au Transit Gateway est retiré, et le compte est
  fermé ou isolé conformément à la politique de fermeture de comptes AWS de l'organisation.

Ce cycle de vie fait de `source-company` un compte transitoire par construction, ce qui doit être
pris en compte dans tout document ou automatisation (IaC, CI/CD, monitoring) qui y référence des
ressources : aucune dépendance durable ne doit être créée sur ce compte après la fin de la Wave 6.

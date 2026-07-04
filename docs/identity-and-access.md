# Identité et accès (IAM)

Ce document détaille la stratégie d'identité et d'accès de MarsSplit et complète
`docs/architecture.md` (section 3, « Séparation des comptes »), qui reste la référence canonique
pour la liste des six comptes AWS. Il couvre l'état source, l'état cible, les conventions de
rôles IAM, le principe de moindre privilège et le mécanisme de fédération simulé pour ce
sous-projet.

## 1. État source

Avant le carve-out, MarsGroup repose sur un modèle d'identité centralisé et non segmenté par
entité :

- Un unique **AWS Managed Microsoft AD** est hébergé dans le compte `shared-services`. Il constitue
  la source d'identité unique (annuaire des utilisateurs, groupes, ordinateurs) pour l'ensemble de
  l'organisation MarsGroup, y compris le compte `source-company`.
- **AWS IAM Identity Center** est configuré une seule fois au niveau de l'AWS Organization, avec
  des **permission sets partagés** appliqués indistinctement à tous les comptes de charge
  (`shared-services`, `source-company`) : il n'existe pas, avant la bascule, de séparation entre
  utilisateurs qui devraient à terme appartenir à Mars Mobility ou à Mars Services.
- Cette configuration reflète l'état d'une entreprise unique (MarsGroup) où l'identité et les
  droits d'accès ne sont pas encore alignés sur une future frontière juridique entre deux
  sociétés : un même utilisateur peut, en théorie, accéder à des ressources qui seront réparties
  entre `target-entity-a` et `target-entity-b` après le carve-out.
- Aucun compte cible (`target-entity-a`, `target-entity-b`) n'existe encore à ce stade : l'annuaire
  et les permission sets sont donc mono-organisation par construction, pas seulement par
  configuration.

## 2. État cible

La cible de MarsSplit consiste à faire correspondre les droits d'accès à la frontière
organisationnelle des deux entités issues du carve-out, tout en conservant une source d'identité
technique commune pendant la période de transition :

- **Des permission sets IAM Identity Center distincts par entité** sont créés et scopés
  respectivement à `target-entity-a` (Mars Mobility) et `target-entity-b` (Mars Services) : un
  permission set donné n'accorde jamais d'accès simultané aux deux comptes cibles. Cette séparation
  est la traduction IAM directe de la séparation de facturation et de blast radius déjà actée dans
  `docs/aws-multi-account-strategy.md`.
- **`shared-services` reste, pendant toute la période transitoire (Wave 1 à Wave 6), la source
  d'identité unique** (AWS Managed Microsoft AD) pour les deux entités cibles. Autrement dit, Mars
  Mobility et Mars Services continuent, tout au long de la bascule, à authentifier leurs
  utilisateurs contre le même annuaire AD hébergé dans `shared-services` ; seuls les permission sets
  et les droits accordés après authentification sont désormais scopés par entité.
- Ce choix évite de dupliquer ou migrer l'annuaire AD en parallèle des vagues de bascule réseau,
  SAP, EKS et messagerie, qui sont déjà le chemin critique du carve-out.
- **La séparation complète de l'identité** (un AD indépendant par entité, ou une migration vers un
  fournisseur d'identité propre à Mars Mobility et à Mars Services) est explicitement **hors
  périmètre de ce lab**. Elle est notée comme une **décision future**, à évaluer après la période
  d'hypercare (post Wave 6, donc après le 2026-10-20), une fois que les deux entités auront un
  fonctionnement opérationnel stable et indépendant sur tous les autres domaines (réseau, SAP,
  EKS, messagerie).

## 3. Rôles IAM standards

Afin de garder une correspondance lisible entre un rôle IAM et l'entité/fonction qu'il sert,
MarsSplit adopte une convention de nommage unique pour tous les rôles IAM applicatifs :

```
mars-{entity}-{function}-role
```

où `{entity}` vaut `mobility` (pour `target-entity-a`) ou `services` (pour `target-entity-b`), et
`{function}` décrit la fonction technique portée par le rôle. Exemples concrets utilisés dans ce
lab :

- `mars-mobility-sap-admin-role` : rôle d'administration des instances SAP dans
  `target-entity-a`.
- `mars-services-eks-deploy-role` : rôle de déploiement des charges EKS dans `target-entity-b`.

Cette convention s'applique à tous les rôles applicatifs créés après la bascule, quel que soit le
domaine (SAP, EKS, messagerie, sauvegarde). Elle exclut volontairement les rôles transverses
propres à `network-account` et `security-account`, qui ne portent pas de préfixe `mars-{entity}-`
puisqu'ils ne sont rattachés à aucune des deux entités cibles.

## 4. Least privilege

Chaque rôle IAM créé dans le cadre de MarsSplit suit un principe strict de moindre privilège,
appliqué de façon uniforme aux deux entités cibles :

- **Aucune policy IAM `*:*`** (action et ressource toutes deux en wildcard) n'est autorisée sur un
  rôle applicatif, quel que soit le compte ou l'entité. Les policies sont systématiquement scopées
  à un service, une action, ou un préfixe de ressource précis.
- **Les instance profiles sont scopés par charge de travail** : un instance profile attaché à une
  instance EC2 SAP ne peut accéder qu'à ses propres ressources, jamais à celles d'une autre charge
  ou d'une autre entité. Concrètement, l'instance profile d'une instance EC2 SAP peut uniquement :
  - lire ses propres paramètres SSM Parameter Store (préfixe dédié à cette instance ou à ce
    workload SAP, pas un accès `ssm:GetParameter` sur `*`) ;
  - lire/écrire dans son propre préfixe S3 de sauvegarde (par exemple un préfixe
    `s3://.../sap/{entity}/{workload}/`), sans accès aux préfixes des autres charges ou des autres
    entités.
- Ce scoping par workload garantit qu'une compromission ou une erreur de configuration sur
  l'instance profile d'une charge SAP de `target-entity-a` ne peut pas être exploitée pour lire les
  sauvegardes ou les paramètres d'une charge de `target-entity-b`, en cohérence avec le principe
  d'isolation par compte déjà décrit dans `docs/aws-multi-account-strategy.md`.

## 5. Fédération simulée

Ce lab ne déploie pas d'infrastructure Active Directory réelle en dehors de l'AWS Managed
Microsoft AD déjà positionné dans `shared-services`. Le mécanisme de fédération est donc simulé de
la façon suivante :

- **Le principe retenu** est une fédération SAML/OIDC depuis l'AD de `shared-services` vers
  **AWS IAM Identity Center dans chacun des comptes cibles** (`target-entity-a` et
  `target-entity-b`). L'annuaire `shared-services` agit comme fournisseur d'identité (IdP) unique,
  et chaque compte cible consomme cette identité fédérée pour appliquer ses propres permission
  sets scopés (voir section 2).
- Concrètement, un utilisateur s'authentifie une seule fois contre l'AD de `shared-services` ; la
  fédération SAML/OIDC propage cette identité vers IAM Identity Center dans `target-entity-a` et/ou
  `target-entity-b` selon son appartenance de groupe, qui détermine le permission set attribué.
- **Aucun second Active Directory n'est provisionné** dans ce sous-projet : la fédération
  SAML/OIDC décrite ici est un mécanisme de conception documenté, pas une infrastructure
  effectivement déployée dans ce lab. Elle sert de base de référence pour un futur runbook ou une
  future implémentation Terraform, mais son exécution réelle (configuration du IdP SAML, mapping
  d'attributs, test de connexion fédérée) reste hors périmètre des livrables de ce lab.
- Cette fédération simulée reste stable pendant toute la période transitoire (Wave 1 à Wave 6) et
  n'est pas remise en cause par l'avancement des autres vagues de bascule (réseau, SAP, EKS,
  messagerie) : elle ne dépend que de la disponibilité de l'AD dans `shared-services`, qui n'est
  pas affecté par le décommissionnement de `source-company` prévu le 2026-10-20.

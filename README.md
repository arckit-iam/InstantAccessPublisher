# Instant Access Provider

Instant Access Provider (IAP) est une plateforme open source qui collecte, normalise et diffuse en temps réel les événements d'identité et d'accès (IAM) provenant de différentes sources (Active Directory, RACF, applications, LDAP...), et orchestre le provisioning automatique des droits dans les systèmes cibles.

> **Statut : projet en développement actif.** L'architecture et les contrats de messages (topics Kafka, payloads) peuvent encore évoluer. Ne pas considérer l'ensemble comme prêt pour la production sans évaluation préalable.

## À quoi ça sert ?

- Centraliser les événements d'identité et d'accès dans un format commun ARC (Agnostic Resources Centralizer).
- Faciliter la détection d'anomalies de sécurité (SOC, SIEM).
- Synchroniser les changements d'identités vers d'autres systèmes (ITSM, RH, Cloud...).
- Provisionner les accès dans les systèmes cibles (AD, RACF, applications).

## Pour qui ?

- Les équipes sécurité (SOC, RSSI) pour surveiller et réagir aux incidents.
- Les administrateurs IAM pour automatiser la gestion des droits.
- Les intégrateurs qui veulent connecter de nouvelles sources ou cibles d'identités.

## Points forts

- Modèle de données unifié et extensible (Identity / Entitlement / Assignment).
- Bus de messages Kafka (compatible Redpanda).
- Architecture hexagonale : chaque source ou cible s'ajoute par un adapter.
- Déploiement Kubernetes (Helm, FluxCD).

---

## Dépôts

| Dépôt | Rôle |
|---|---|
| [`InstantAccessPublisher`](https://github.com/arckit-iam/InstantAccessPublisher) (ce dépôt) | Vitrine, vue d'ensemble, agent collecteur (`agent/`) |
| [`arc-consolidator`](https://github.com/arckit-iam/arc-consolidator) | **Déprécié** : ses traductions ont été reprises par les agents (AD : `arc-agent-ad`). Conservé le temps de la transition |
| [`arc-publisher`](https://github.com/arckit-iam/arc-publisher) | Planifie les jobs de provisioning (REST + PostgreSQL) et publie les commandes sur `arc.provisioning.*` ; API protégée par jeton JWT |
| [`arc-auth`](https://github.com/arckit-iam/arc-auth) | Émet les jetons JWT (RS256, 15 minutes) après authentification dans l'annuaire LDAP / Active Directory ; publie les clés publiques (JWKS) |
| [`arc-agent-ad`](https://github.com/arckit-iam/arc-agent-ad) | Connecteur Active Directory : consomme `arc.provisioning.*` et exécute les opérations dans l'annuaire ; traduit les événements Windows relayés par WEF et les publie sur `arc.sync.*` (collecte à activer) |
| [`arc-agent-openldap`](https://github.com/arckit-iam/arc-agent-openldap) | Consomme `arc.provisioning.*` et exécute les opérations dans un annuaire LDAP (OpenLDAP, Apache DS) ; publie en temps réel les changements de l'annuaire directement sur `arc.sync.*` |
| [`product-manager`](https://github.com/arckit-iam/product-manager) (dossier `profile`) | Service métier : produits, profils (groupes) et comptes non utilisateurs (comptes de service) rattachés aux produits. API protégée par jeton JWT. Appelle `arc-publisher`, avec un compte de service, pour créer ou supprimer les groupes et comptes associés |
| [`identity-manager`](https://github.com/arckit-iam/identity-manager) | Service métier : identités humaines et comptes utilisateurs rattachés à une identité. Même modèle de sécurité et de types de compte que `product-manager` |
| [`arc-console`](https://github.com/arckit-iam/arc-console) | Console web : connexion par jeton JWT (`arc-auth`), gestion des produits, profils, identités et comptes |
| [`arc-docs`](https://github.com/arckit-iam/arc-docs) | Documentation d'architecture, modèle abstrait, collecte, SOC |

Le dossier [`agent/`](agent/) contient le collecteur technique d'événements (WEF, DirSync/LDAP, webhook, syslog) : il dépose les événements bruts sur un topic technique de l'agent concerné, qui les traduit au modèle commun.

---

## Flux de données

```text
Source (AD, LDAP, RH, achats, ...)
        |
        v
   Agent (connecteur de la source)   <-- traduit la source vers le contrat ARC
        |
        v
  arc.sync.identity | arc.sync.assignment | arc.sync.entitlement   (contrat public)
  arc.ref.{domaine}                                                (référentiels, prévu)

arc-console --JWT--> product-manager / identity-manager
                         ^  (comptes découverts, classés par expression régulière)
                         |  arc.sync.identity

product-manager / identity-manager --POST /jobs--> arc-publisher --> arc.provisioning.identity
                                              --> arc.provisioning.assignment
                                              --> arc.provisioning.entitlement
                                                         |
                                       +-----------------+-----------------+
                                       v                 v                 v
                                 arc-agent-ad     arc-agent-openldap   arc-agent-{app}
                                (ad://...)        (ldap://...)         (app://...)
```

## Convention de nommage des topics Kafka

### Topics techniques des agents

Un agent peut avoir besoin d'un topic d'entrée qui lui est propre (par exemple `iam.raw.activedirectory`, où le collecteur WEF dépose les événements Windows bruts). Ces topics ne font pas partie du contrat : seuls les agents les lisent.

### `arc.sync.*` : événements au modèle commun (contrat public)

Publiés directement par les agents (`arc-agent-ad`, `arc-agent-openldap`, ou un agent écrit par le client).

| Topic | Domaine |
|---|---|
| `arc.sync.identity` | Identités |
| `arc.sync.assignment` | Affectations de droits |
| `arc.sync.entitlement` | Droits / habilitations |

Ces topics représentent la vue normalisée du référentiel IAM, indépendamment de la source.

### `arc.provisioning.*` : commandes de provisioning (arc-publisher vers arc-agent-*)

| Topic | Domaine |
|---|---|
| `arc.provisioning.identity` | Provisioning d'identités |
| `arc.provisioning.assignment` | Provisioning d'affectations |
| `arc.provisioning.entitlement` | Provisioning de droits |

Les actions portées par un job sont `CREATE`, `MODIFY` et `DELETE`. Chaque événement contient un champ `system` (ex : `ad://corp.example.com`) qui permet à chaque agent de filtrer les messages qui le concernent.

## arc-agent-{cible}

Un agent est un composant autonome, le **connecteur** d'un système (annuaire, application, RH, achats, contrats...). Il fait le travail dans les deux sens : il **publie** sur le bus les changements de son système au format du contrat ARC (`arc.sync.*`), et il **exécute** les commandes de provisioning (`arc.provisioning.*`) adressées à son système, dans son propre consumer group, en filtrant par système cible. Il n'y a pas d'étape intermédiaire : l'agent est responsable de la traduction. Un agent est remplaçable ou modifiable par le client, tant qu'il respecte l'interface Kafka (voir le document 11 d'[arc-docs](https://github.com/arckit-iam/arc-docs)). [`arc-agent-ad`](https://github.com/arckit-iam/arc-agent-ad) (`ProvisioningHandlerPort`) sert d'implémentation de référence pour le provisioning.

---

## Démarrage rapide

Un `docker compose` de démonstration ([`demo/`](demo/)) lance toute la chaîne en local : Redpanda, PostgreSQL, `arc-auth`, `arc-publisher`, `product-manager`, `identity-manager`, `arc-console`, `arc-agent-ad` et `arc-agent-openldap`. L'agent AD tourne en mode **dry-run** : il journalise les opérations sans toucher à un Active Directory, aucun AD n'est donc nécessaire. L'agent OpenLDAP écrit réellement dans un Apache Directory Server local (`dc=arc,dc=local`, `ou=people`, `ou=groups`) lancé par le même `docker compose`.

Prérequis : Docker avec Compose v2. Les services ARC utilisent les images stables publiées sur GHCR (`ghcr.io/arckit-iam/<service>:stable`, architecture `linux/amd64`, émulée sur les machines ARM). `product-manager`, `identity-manager` et `arc-console` sont, tant qu'aucune version stable n'est publiée, construits depuis leurs dépôts (`docker compose up -d --build` ; ajouter `COMPOSE_BAKE=false` si la construction échoue sur `bake`).

```bash
# 1. Démarrer la pile
docker compose -f demo/docker-compose.yml up -d

# 2. Injecter un événement brut Active Directory (création de compte, EventID 4720)
docker compose -f demo/docker-compose.yml exec -T redpanda \
  rpk topic produce iam.raw.activedirectory < demo/ad-event.jsonl

# 3. Lire l'événement normalisé produit par arc-agent-ad
docker compose -f demo/docker-compose.yml exec -T redpanda \
  rpk topic consume arc.sync.identity -o start -n 1

# 4. Obtenir un jeton auprès d'arc-auth (compte de démonstration alice, rôle ARC_ADMIN)
TOKEN=$(curl -s -X POST http://127.0.0.1:8082/token -H 'Content-Type: application/json' \
  -d '{"username":"alice","password":"arc-demo-alice"}' | sed -E 's/.*"access_token":"([^"]+)".*/\1/')

# 5. Créer un job de provisioning (API arc-publisher, locale uniquement)
curl -X POST http://127.0.0.1:8081/jobs -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d '{
  "action": "CREATE",
  "targetType": "IDENTITY",
  "identityId": "jdoe",
  "identityName": "John Doe",
  "targetSystem": "ad://AD01",
  "executeAt": "2020-01-01T00:00:00Z"
}'

# 6. Constater l'exécution par l'agent (lignes [DRY-RUN])
docker compose -f demo/docker-compose.yml logs arc-agent-ad | grep DRY-RUN

# 7. Tout arrêter et supprimer les données
docker compose -f demo/docker-compose.yml down -v
```

Sous PowerShell, remplacer l'étape 2 par `Get-Content demo/ad-event.jsonl | docker compose -f demo/docker-compose.yml exec -T redpanda rpk topic produce iam.raw.activedirectory`, et l'étape 4 par `$TOKEN = (Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8082/token -ContentType 'application/json' -Body '{"username":"alice","password":"arc-demo-alice"}').access_token`.

Sans jeton, l'API répond `401`. Avec le compte `bob` (mot de passe `arc-demo-bob`, rôle `ARC_READER`), la lecture (`GET /jobs`) est permise mais la création répond `403`.

Pour provisionner l'annuaire LDAP local, envoyer les jobs avec `"targetSystem": "ldap://LDAP01"` (`targetType` `IDENTITY`, `ENTITLEMENT` pour un groupe, `ASSIGNMENT` pour l'ajout d'une identité à un groupe ; `entitlementId` est le `cn` du groupe), puis relire le résultat (une identité déjà présente dans l'annuaire, comme `alice` ou `bob` du jeu de données initial, n'est pas recréée) :

```bash
docker compose -f demo/docker-compose.yml exec -T apacheds ldapsearch -x -LLL \
  -H ldap://localhost:10389 -D uid=admin,ou=system -w arc-demo-admin \
  -b dc=arc,dc=local "(objectClass=groupOfNames)" dn member
```

La console web est disponible sur http://127.0.0.1:3000 (connexion avec `alice` / `arc-demo-alice`). Elle permet de créer des produits et des profils, de gérer les identités et les comptes, et de suivre les comptes **découverts** dans l'annuaire : un compte ajouté dans l'annuaire apparaît (sous 30 secondes environ) dans `product-manager` s'il correspond au motif des comptes de service (`svc-<produit>-<usage>`) ou dans `identity-manager` s'il correspond au motif des comptes utilisateurs. Les types de compte, leur motif et leurs champs de métadonnées sont définis par la configuration (variables `ARC_ACCOUNTS_TYPES_*`). Les comptes de service `svc-product-manager` et `svc-identity-manager` (mot de passe `arc-demo-service`, groupe `arc-publishers`) sont fictifs et publics.

> Cette démonstration est destinée à un usage local : l'API n'écoute que sur `127.0.0.1`, sans TLS ; les identifiants et les mots de passe de `alice`, `bob` et des comptes de service sont fictifs et publics, la clé de signature d'`arc-auth` est éphémère, et rien n'est durci pour la production.

---

## Intégration et déploiement

Le déploiement GitOps (Helm, FluxCD) est géré dans un dépôt privé. L'intégration et la mise en production de la plateforme sont proposées par Dédale Solutions en **service payant** : pour en discuter, contactez-nous à [etiennsalle@gmail.com](mailto:etiennsalle@gmail.com).

---

## Documentation

- [arc-docs](https://github.com/arckit-iam/arc-docs) : architecture, modèle abstrait IAM, collecte, SOC.
- Chaque dépôt contient son propre README (configuration, build, tests).

## Contribuer

Les contributions sont les bienvenues : voir [CONTRIBUTING.md](CONTRIBUTING.md). Pour signaler une vulnérabilité, voir [SECURITY.md](SECURITY.md).

## Licence

Copyright © 2026 Dédale Solutions

Le code est distribué sous la licence [EUPL-1.2](LICENSE) (European Union Public Licence v. 1.2). La documentation (dépôt `arc-docs`) est sous licence CC-BY-4.0. La conformité est vérifiable avec [REUSE](https://reuse.software).

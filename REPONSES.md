# TP4 — Dépôts d'artefacts avec Nexus

## Q1 — Rôle des trois dépôts npm

- npm-proxy : récupère les paquets publics depuis npmjs.org et les met en cache.
- npm-hosted : stocke les paquets internes publiés par les développeurs.
- npm-group : regroupe les deux dépôts derrière une adresse unique.

Les clients qui installent les dépendances utilisent npm-group.

## Q2 — Ordre des membres de npm-group

npm-hosted est placé avant npm-proxy pour donner la priorité aux artefacts internes en cas de collision.

Si le même paquet existe sur npmjs.org, cette priorité protège notamment contre une collision de version. Toutefois, des versions publiques différentes peuvent être proposées par les métadonnées du groupe : cet ordre ne constitue pas à lui seul une protection complète contre la confusion de dépendances.

## Q3 — Utilisateur deployer et lecture anonyme

L'utilisateur deployer possède uniquement les permissions nécessaires à la publication et à la lecture, conformément au principe du moindre privilège.

La lecture anonyme permet aux développeurs et aux builds Docker de récupérer les dépendances sans utiliser de secret.

## Q4 — Cache npm et package-lock.json

Après npm ci, npm-proxy contient les dépendances publiques récupérées, notamment Next.js, React, Vitest et leurs dépendances transitives.

Le premier npm ci a installé 140 paquets en deux minutes.

Le package-lock.json reste inchangé car npm ci respecte les versions et les empreintes d'intégrité déjà enregistrées. La configuration du registre npm permet de récupérer les dépendances concernées via Nexus.

## Q5 — Indisponibilité de npmjs.org

Les dépendances déjà présentes dans le cache Nexus peuvent être installées même si npmjs.org est indisponible, sous réserve que les artefacts et métadonnées nécessaires soient disponibles localement.

Un paquet absent du cache ne pourra pas être récupéré tant que le registre distant reste indisponible.

## Q6 — Configuration npm et secrets

frontend/.npmrc est commité afin que tous les développeurs et les builds utilisent le même registre npm-group.

Le build Docker ne nécessite aucun secret puisque la lecture anonyme est autorisée.

## Q7 — Champs files et publishConfig

Le champ files sélectionne les fichiers distribués dans le paquet, ici le dossier dist contenant le JavaScript compilé et les déclarations TypeScript.

Le champ publishConfig indique le registre de publication npm-hosted.

Sans publishConfig, npm publish utiliserait le registre configuré par défaut, ici npm-group, qui n'est pas destiné à recevoir des publications.

## Q8 — Refus de republication

Message obtenu :

npm error code E409
npm error 409 Conflict
cannot be updated as asset already exists and redeploy is not allowed

Nexus refuse la republication de la version 0.1.0 car la politique Disable redeploy interdit la modification d'un artefact existant.

Cela garantit que les utilisateurs ayant verrouillé cette version continuent à récupérer le même contenu. Une modification pourrait notamment provoquer une erreur d'intégrité du lockfile.

## Q9 — Choix de la version 0.2.0

La fonction formatLevel constitue une nouvelle fonctionnalité compatible avec les fonctionnalités existantes.

La version mineure passe donc de 0.1.0 à 0.2.0.

Une version 0.1.1 correspondrait plutôt à une correction. La version 1.0.0 annoncerait une première version stable de l'API.

## Q10 — Plage de versions ^0.2.0

Cette plage accepte les versions supérieures ou égales à 0.2.0 et strictement inférieures à 0.3.0.

La version 0.2.1 est compatible, contrairement à 0.3.0.

npm install peut conserver la version 0.2.0 déjà verrouillée. Une mise à jour de la dépendance permet de sélectionner 0.2.1.

npm ci installe strictement la version enregistrée dans package-lock.json, sans mettre à jour le fichier.

## Q11 — Protection de NPM_AUTH

NPM_AUTH est stocké dans le fichier local .env, exclu de Git par .gitignore.

Le fichier .npmrc contient uniquement une référence à la variable ${NPM_AUTH}.

La valeur est encodée en Base64, ce qui ne constitue pas un chiffrement.

Si un secret est commité par erreur, il faut immédiatement le révoquer ou changer le mot de passe, puis supprimer le secret de l'historique Git et coordonner la mise à jour du dépôt distant.

## Q12 — Adresse d'une image Docker

Dans localhost:18082/cours-frontend:1.0.0 :

- localhost:18082 : adresse du registre Docker.
- cours-frontend : nom du dépôt de l'image.
- 1.0.0 : tag de l'image.

Le port 18082 correspond à docker-hosted, qui reçoit les publications.

Le port 18083 correspond à docker-group, qui permet de récupérer les images internes et publiques.

Les ports externes 18082 et 18083 remplacent les ports 8082 et 8083 de l'énoncé pour éviter les conflits locaux.

## Q13 — Comparaison des digests

Digest obtenu lors du push :

sha256:2e0496bf4ce75a437276446a3b5ced586133d5a39ef02691c25cc8ff6d289338

Digest obtenu lors du pull :

sha256:2e0496bf4ce75a437276446a3b5ced586133d5a39ef02691c25cc8ff6d289338

Les deux digests sont strictement identiques.

Le digest identifie le contenu de manière cryptographique. Contrairement à un tag, il ne peut pas désigner un contenu différent sans changer de valeur.

## Q14 — Limites du tag latest

Le tag latest peut être réattribué à une nouvelle image.

Son utilisation seule ne garantit donc pas la reproductibilité des déploiements et complique les retours aux versions précédentes.

Il est préférable d'utiliser des versions explicites et, pour une identification immuable, des digests.

## Q15 — HTTP et HTTPS

Docker accepte ici HTTP car les registres sont accessibles via localhost, dans un environnement local de développement.

Pour un Nexus partagé par une équipe, il faudrait utiliser HTTPS avec un certificat TLS reconnu, une authentification sécurisée et des permissions adaptées.

## Q16 — Build once, deploy many

L'image du frontend est construite une seule fois à partir du code source et du Dockerfile.

Elle est publiée dans docker-hosted sous le tag 1.0.0, puis récupérée via docker-group.

Le docker-compose.yml utilise directement :

image: localhost:18083/cours-frontend:1.0.0

Le bloc build du frontend a été supprimé.

PostgreSQL est également récupéré via Nexus :

image: localhost:18083/library/postgres:16-alpine

Un serveur d'intégration continue devrait notamment automatiser :

1. L'exécution des tests et la construction des artefacts.
2. La publication des paquets npm et des images Docker validés dans Nexus.

## Bilan des validations

- Tests initiaux du frontend : 19/19 réussis.
- Tests du paquet npm 0.1.0 : 11/11 réussis.
- Tests du paquet npm 0.2.0 : 12/12 réussis.
- Tests du frontend après migration : 8/8 réussis.
- Publication des deux versions npm : réussie.
- Refus de republication : HTTP 409.
- Compilation TypeScript : réussie.
- Publication et récupération Docker : réussies.
- Digests Docker : identiques.
- Cache PostgreSQL dans Nexus : vérifié.
- Déploiement final depuis Nexus : opérationnel.
- Historique du fichier .env : aucun commit.
- Historique des fichiers .npmrc : aucun secret en clair.

## Adaptations de l'environnement

Les ports externes utilisés sont :

- Frontend : 3002
- Strapi : 1339
- pgAdmin : 5052
- Nexus : 18081
- Docker hosted : 18082
- Docker group : 18083

Le Dockerfile de Strapi utilise node:22-bookworm-slim pour éviter les problèmes de compatibilité rencontrés précédemment avec Alpine.

Ces adaptations permettent de réaliser le TP4 sans conflit avec les autres projets de la machine.

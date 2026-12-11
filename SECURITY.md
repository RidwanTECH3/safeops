# Politique de sécurité - SafeOps

## Contexte

L'application reprise, VAmPI (dans `vampi/`), est une API Flask **volontairement vulnérable**. Notre test d'intrusion y a confirmé notamment : exposition des mots de passe en clair via `/users/v1/_debug`, élévation de privilèges à l'inscription (*mass assignment*), injection SQL, secret JWT faible codé en dur, accès aux données d'autres utilisateurs (BOLA) et énumération des comptes.
Le détail des failles et de leur exploitation est dans [docs/pentest-vampi.md](docs/pentest-vampi.md).
Un re-test a été effectué après la mise en place des mécanismes ci-dessous (bascule `vulnerable=0` par défaut, `SECRET_KEY` par variable d'environnement, durcissement Docker) : 6 des 7 failles d'origine sont corrigées (V1, `/users/v1/_debug`, reste présente), mais ce re-test a mis en évidence une divulgation critique de la trace d'exécution (mode debug Flask toujours actif, indépendant du drapeau `vulnerable`) et un déni de service persistant. Détails dans [docs/pentest-vampi-post-durcissement.md](docs/pentest-vampi-post-durcissement.md).
Notre objectif n'est pas de réécrire l'application, mais d'empêcher que du code non vérifié atteigne `main`. Ce document décrit les mécanismes en place pour cela.

## Mécanismes de sécurité

### Fonctionnement commun des hooks pre-commit

Les mécanismes 2 à 7 sont des hooks déclarés dans `.pre-commit-config.yaml` et exécutés par l'outil [pre-commit](https://pre-commit.com) à chaque `git commit`. Si un hook échoue, le commit est refusé.

Limites communes à tous ces hooks :
- ils s'exécutent **uniquement sur le poste du développeur** : `git commit --no-verify` les contourne, et ils sont inactifs tant qu'un membre n'a pas lancé `pre-commit install` (variantes par système dans [CONTRIBUTING.md](CONTRIBUTING.md)) ;
- ils seront donc **rejoués côté serveur par la CI** (phase 4), seul contrôle qu'un développeur ne peut pas désactiver ;
- les versions des hooks sont épinglées par SHA de commit (`rev: <sha>  # frozen: <tag>`) : le code exécuté ne peut pas changer à notre insu, même si le mainteneur déplace un tag. En contrepartie, les mises à jour ne sont plus automatiques et doivent être faites volontairement (`pre-commit autoupdate --freeze`), puis testées.

### 1. `.gitignore`

- **But** : éviter de versionner par erreur des fichiers sensibles (`.env`, clés privées `*.pem`/`*.key`, bases SQLite contenant les comptes et mots de passe en clair de VAmPI) ou inutiles (caches Python, environnements virtuels, logs, fichiers d'IDE et système).
- **Méthode et outil** : liste d'exclusion par motifs de noms de fichiers, appliquée par Git. Seul `.env.example` est réintégré, comme modèle sans valeurs.
- **Limites** : ne bloque rien (`git add -f` passe outre) ; n'agit pas sur un fichier déjà versionné ; ne regarde que le nom, jamais le contenu (un secret dans `config.py` n'est pas concerné).

### 2. `no-commit-to-branch`

- **But** : empêcher les commits directs sur `main` et `develop`, pour que toute modification passe par une branche de tâche et une Pull Request relue.
- **Méthode et outil** : hook `no-commit-to-branch` de `pre-commit-hooks`, configuré avec `--branch main --branch develop`. Il refuse le commit si la branche courante est l'une des deux.
- **Limites** : ne bloque pas un merge fait depuis l'interface GitHub, ni un push direct vers `main` ou `develop` ; ne s'exécute pas lors d'un `git merge` local, qui ne déclenche pas le hook de pre-commit.

### 3. `check-yaml` / `check-json`

- **But** : garantir que les fichiers de configuration (YAML, JSON) sont syntaxiquement valides, pour éviter qu'un fichier cassé fasse échouer ou se comporter anormalement un outil (Compose, workflows, spécification OpenAPI).
- **Méthode et outil** : hooks `check-yaml` et `check-json` de `pre-commit-hooks`, qui analysent chaque fichier `.yaml`/`.yml`/`.json` modifié et refusent le commit en cas d'erreur de syntaxe.
- **Limites** : vérifient la syntaxe seulement, pas le sens : une clé mal nommée, une valeur incohérente ou une configuration non sécurisée (port exposé, mode debug) passent.

### 4. `check-merge-conflict`

- **But** : empêcher de commiter des marqueurs de conflit (`<<<<<<<`, `=======`, `>>>>>>>`), qui produisent un code cassé ou mélangeant deux versions sans relecture.
- **Méthode et outil** : hook `check-merge-conflict` de `pre-commit-hooks`, qui recherche ces marqueurs dans les fichiers commités.
- **Limites** : ne s'active que pendant un merge ou un rebase en cours ; ne détecte pas un conflit « logique » (deux changements compatibles textuellement mais incohérents fonctionnellement).

### 5. `end-of-file-fixer` / `trailing-whitespace`

- **But** : normaliser les fichiers (un saut de ligne final, pas d'espaces en fin de ligne) pour que les diffs ne contiennent que de vrais changements, ce qui rend la relecture en Pull Request plus fiable.
- **Méthode et outil** : hooks `end-of-file-fixer` et `trailing-whitespace` de `pre-commit-hooks`. Ils corrigent eux-mêmes le fichier et bloquent le commit : il suffit de refaire `git add` puis `git commit`. Le dossier `reports/` est exclu des deux hooks, car les rapports de scan sont des sorties brutes d'outils et doivent rester identiques à ce que l'outil a produit.
- **Limites** : mise en forme uniquement, aucune vérification de sécurité.

### 6. `check-added-large-files`

- **But** : empêcher l'ajout de fichiers volumineux (binaires, archives, dumps de base de données) qui alourdissent définitivement l'historique et peuvent contenir des données sensibles.
- **Méthode et outil** : hook `check-added-large-files` de `pre-commit-hooks`, qui refuse tout nouveau fichier de plus de 500 Ko (seuil par défaut).
- **Limites** : ne contrôle que la taille, pas le contenu (un petit fichier sensible passe) ; ne vérifie que les fichiers nouvellement ajoutés, pas un fichier existant qui grossit.

### 7. Gitleaks (détection de secrets)

- **But** : empêcher qu'un secret (token, mot de passe, clé d'API, clé privée) soit commité, car un secret présent dans l'historique doit être considéré comme compromis.
- **Méthode et outil** : détection de secrets par [Gitleaks](https://github.com/gitleaks/gitleaks), exécuté en hook sur les changements indexés. Il combine des règles (expressions régulières propres à chaque type de secret connu) et un calcul d'entropie (caractère aléatoire de la chaîne).
- **Limites** : faux positifs possibles (exemples de tokens dans une documentation) ; ne détecte pas les secrets « faibles » sans motif reconnaissable (ex. `SECRET_KEY='random'` dans `vampi/config.py`) ; n'analyse que les changements du commit, pas l'historique déjà présent.

### 8. Revue de code obligatoire par Pull Request

- **But** : garantir qu'aucune modification n'atteint `develop` ou `main` sans avoir été relue par un autre membre, pour détecter ce que les outils automatiques ne voient pas (logique, périmètre, secrets faibles).
- **Méthode et outil** : protection de branche par le ruleset GitHub `protect-main-develop` (SCRUM-57), actif sur `main` et `develop` du dépôt de travail. La liste de contournement est vide : les règles s'appliquent aussi à l'administrateur. Règles en place :
  - Pull Request obligatoire, donc aucun push direct ;
  - au moins 1 approbation, annulée si de nouveaux commits sont poussés ensuite ; une approbation de plus est demandée pour les Pull Requests ouvertes par Copilot sans être attribuées à un membre (réglage par défaut de GitHub) ;
  - merge commit uniquement (ni squash, ni rebase) ;
  - 5 checks de `sec_ci` au vert, acceptés seulement s'ils viennent de GitHub Actions : `Secret detection (SCRUM-25)`, `Static analysis (SCRUM-26)`, `Dependency analysis (SCRUM-27)`, `Build image (SCRUM-18)`, `Image scan (SCRUM-30)` ;
  - suppression de la branche et force push interdits.

  Les règles d'équipe (une branche par ticket Jira, points vérifiés par le relecteur) sont dans [CONTRIBUTING.md](CONTRIBUTING.md).
- **Limites** :
  - les checks sont requis par leur nom exact : renommer un job de `sec_ci` bloque toutes les Pull Requests, car le check attendu n'arrive jamais. Le ruleset doit être modifié en même temps ;
  - l'administrateur du dépôt ne peut pas contourner le ruleset, mais il peut le modifier ou le désactiver ;
  - les tags et les branches de tâche ne sont pas protégés : un force push y reste techniquement possible, seule la règle d'équipe l'interdit ;
  - le dépôt Epitech n'est pas couvert : le groupe n'y a pas les droits d'administration ;
  - une Pull Request en retard sur `develop` peut être mergée sans rejouer les checks sur le résultat du merge ;
  - un check requis ne vaut que ce que vaut son job : `Static analysis` est resté vert quoi que trouve Semgrep jusqu'à la correction de son gate le 11/12/2026 (mécanisme 14) ;
  - la qualité de la revue dépend toujours de l'attention du relecteur.

### 9. Image Docker durcie (`vampi/Dockerfile`)

- **But** : réduire ce qu'un attaquant peut exploiter ou obtenir s'il prend le contrôle de l'application dans le conteneur : moins de paquets vulnérables, pas de droits root, pas d'outils d'installation.
- **Méthode et outil** : Dockerfile multi-stage : une première étape installe les dépendances Python, l'image finale ne récupère que le résultat. L'image de base `python:3.11-alpine` est fixée par digest (`@sha256:...`), `apk upgrade --no-cache` applique les correctifs Alpine déjà publiés, et `pip`, `setuptools` et `wheel` sont retirés de l'image finale. L'application tourne avec un utilisateur dédié non-root (`vampi`, uid/gid 10001) : seul le dossier `database/` lui appartient, il ne peut pas modifier le code. Un `HEALTHCHECK` interroge `/` toutes les 30 secondes. Résultat vérifié avec Trivy (rapports du 07/12 dans `reports/`) : les 3 mauvaises configurations du Dockerfile d'origine ont disparu, et l'image passe de 82 à 23 vulnérabilités.
- **Limites** : à l'issue de la phase 3 il restait 23 vulnérabilités dans les dépendances de l'application (PyJWT, Flask, Werkzeug) ; SCRUM-29 les a ramenées à 4, dont 3 non bloquantes et 1 `HIGH` Werkzeug acceptée temporairement (voir « Dette de sécurité », D4, D5 et D7), car Connexion 2.14.2 interdit de monter Werkzeug ; l'application tourne sur le serveur de développement de Flask, qui n'est pas prévu pour la production, mais le débogueur interactif Werkzeug est désormais désactivé par défaut (`FLASK_DEBUG=1` pour l'activer) : le re-test [docs/pentest-vampi-post-durcissement.md](docs/pentest-vampi-post-durcissement.md) (R1) montrait qu'il exposait la trace d'exécution complète sur n'importe quelle erreur serveur, sans authentification ; le digest fige l'image de base, donc ses correctifs de sécurité demandent une mise à jour volontaire du digest ; à l'inverse, `apk upgrade` récupère les paquets du jour à chaque build **sans cache**, donc deux builds faits à des dates différentes ne donnent pas exactement la même image ; avec le cache Docker, sa couche est réutilisée telle quelle et reste figée à la date du premier build (vérifié le 09/12 : `sqlite-libs 3.53.4-r0` conservé alors qu'Alpine propose `3.54.1-r0`, soit 10 vulnérabilités de plus dans le scan — voir [docs/pentest-vampi-post-durcissement.md](docs/pentest-vampi-post-durcissement.md)) ; le job `build-image` de la CI exclut l'étape finale du cache (`no-cache-filters: runtime`), ce qui n'est pas le cas d'un `docker build` local.

### 10. `.dockerignore` (contexte de build)

- **But** : empêcher que des fichiers sensibles ou inutiles du dossier `vampi/` soient envoyés au build et copiés dans l'image par `COPY . /vampi/`, où toute personne disposant de l'image pourrait les lire.
- **Méthode et outil** : fichier `vampi/.dockerignore`, lu par Docker au moment du build. Il exclut les fichiers de build et de documentation (`Dockerfile`, `README.md`, fichiers compose, collection Postman) et, à toute profondeur, les fichiers secrets ou d'état local : `.env*`, clés `*.pem` et `*.key`, bases SQLite (`*.db`, `*.sqlite*`), caches Python et logs.
- **Limites** : ne protège que le build de l'image, pas le dépôt Git (rôle du `.gitignore`) ; n'empêche pas un secret écrit directement dans le code, qui est copié avec lui ; fonctionne par liste d'exclusion : un nouveau type de fichier sensible non listé entre dans l'image.

### 11. Docker Compose sécurisé (`vampi/docker-compose.yml`)

- **But** : lancer l'application avec une configuration sûre par défaut, sans secret dans les fichiers versionnés.
- **Méthode et outil** : Docker Compose. `SECRET_KEY` est obligatoire (`${SECRET_KEY:?...}`) : sans elle, Compose refuse de démarrer ; sa valeur vient de `vampi/.env`, jamais commité. Le service `vampi` tourne avec `vulnerable=0`. Son port n'est publié que sur `127.0.0.1:5001`, donc inaccessible depuis le réseau local. Toutes les capacités Linux du conteneur sont retirées (`cap_drop: ALL`), et `no-new-privileges` empêche un processus d'obtenir plus de droits.
- **Limites** : `vulnerable=0` ne corrige pas tout : `/users/v1/_debug` (mots de passe en clair), `/createdb` sans authentification, le stockage des mots de passe en clair et les comptes par défaut restent présents. Le re-test [docs/pentest-vampi-post-durcissement.md](docs/pentest-vampi-post-durcissement.md) montre que `/createdb`, combiné au mode debug Flask (mécanisme 9), forme une chaîne d'attaque non authentifiée menant à une divulgation critique d'informations, et qu'un déni de service par expression régulière reste exploitable dans la branche `vulnerable=0` elle-même.

### 12. Isolation réseau et profil `lab`

- **But** : séparer l'instance vulnérable de démonstration de l'instance normale, et éviter qu'elle soit lancée par erreur.
- **Méthode et outil** : dans `vampi/docker-compose.yml`, le service `vampi-vulnerable` ne démarre qu'avec le profil `lab` (`docker compose --profile lab up -d`). Il tourne sur son propre réseau Docker (`lab`), distinct de celui de `vampi` (`app`), et n'est publié que sur `127.0.0.1:5002`. Il garde `cap_drop: ALL` et `no-new-privileges`.
- **Limites** : les services `vampi` (réseau `app`) et `vampi-vulnerable` (réseau `lab`) sont sur deux réseaux séparés. Chacun ne peut donc pas trouver l'autre par son nom de service (testé : `wget: bad address`). En revanche, sur Docker Desktop (WSL2, Docker 29.9.2), le trafic passe encore si on vise directement l'IP du conteneur, et aussi par la machine hôte (`host.docker.internal:5001`) : séparer les réseaux ne suffit donc pas à isoler l'instance vulnérable. Passer `lab` en `internal: true` couperait ce trafic, mais aussi l'accès au port 5002 depuis le navigateur ; ce choix a été écarté pour garder la démo utilisable. Le test par IP sera refait sur un runner Ubuntu en phase 4.

### 13. Miroir du dépôt de travail vers le dépôt Epitech

- **But** : travailler sur un dépôt dont l'équipe a l'administration (`RidwanTECH3/safeops`, public depuis le 11/12/2026), tout en gardant le dépôt de rendu Epitech à jour automatiquement, sans que personne n'y pousse à la main.
- **Méthode et outil** : workflow GitHub Actions `.github/workflows/mirror.yml`, déclenché à chaque push (branche ou tag) sur le dépôt de travail, ou à la main (`workflow_dispatch`). Il pousse la branche qui l'a déclenché et tous les tags vers le dépôt Epitech en SSH, sans `--force` ni `--prune`. La condition `github.repository == 'RidwanTECH3/safeops'` l'empêche de tourner sur le dépôt Epitech, qui reçoit aussi le fichier. Le jeton du workflow est limité à `contents: read` : l'écriture passe uniquement par une clé SSH ed25519 dédiée (`safeops-mirror`), générée hors du dépôt. Sa partie privée n'existe que dans le secret `MIRROR_SSH_KEY` du dépôt de travail ; elle est écrite dans un dossier temporaire du runner, lisible par lui seul, puis supprimée en fin de job, même en cas d'échec. Les clés hôte de `github.com` sont épinglées dans le workflow (copiées depuis `https://api.github.com/meta`, empreintes vérifiées avec la documentation GitHub) et toute autre clé est refusée (`StrictHostKeyChecking=yes`) : pas de `ssh-keyscan`, qui accepterait n'importe quel serveur répondant à sa place. `actions/checkout` est épinglée par SHA de commit et ne conserve pas le jeton (`persist-credentials: false`). Un groupe `concurrency` par branche ou tag empêche deux miroirs de la même référence en parallèle. L'organisation Epitech impose le SSO SAML : la clé doit être autorisée pour l'organisation (GitHub, Settings, SSH keys, « Configure SSO »).
- **Rotation** : à chaque fin de phase, au départ d'un membre ayant eu accès aux secrets, ou immédiatement en cas de doute sur une fuite. Procédure : générer une nouvelle clé, l'ajouter au compte et l'autoriser pour le SSO, remplacer le secret `MIRROR_SSH_KEY`, lancer le workflow à la main pour le tester, puis retirer l'ancienne clé publique du compte.
- **Limites** :
  - la clé est ajoutée au compte GitHub de Ridwan : elle donne l'écriture sur **tous** les dépôts auxquels ce compte a accès, pas seulement sur le dépôt Epitech. Une clé limitée à un seul dépôt (*deploy key*) demande les droits d'administration du dépôt Epitech, que le groupe n'a pas ; ce risque est accepté et réduit par la clé dédiée, le secret stocké sur le seul dépôt de travail et la rotation ;
  - GitHub ne transmet pas le secret aux Pull Requests venant de forks, mais un membre ayant l'écriture pourrait lire `MIRROR_SSH_KEY` en poussant sur une branche de tâche un workflow qui l'utilise : ce workflow s'exécute dès le push, avant toute relecture, et la protection de branche (mécanisme 8) ne l'empêche pas. Risque accepté : l'écriture est limitée aux 3 membres de l'équipe, tous de confiance. En cas de doute, la clé est renouvelée (voir Rotation) ;
  - un push ou un merge fait directement sur le dépôt Epitech fait diverger les deux dépôts : le miroir, qui ne force jamais, est alors refusé sur la branche concernée et le workflow échoue jusqu'à ce que ces commits soient ramenés dans le dépôt de travail ;
  - les suppressions de branches ou de tags ne sont pas recopiées (pas de `--prune`), ce qui est cohérent avec la règle de ne jamais supprimer de branche ;
  - les Pull Requests, revues et approbations restent sur le dépôt de travail : le dépôt Epitech ne reçoit que les commits. Le dépôt de travail étant public, l'équipe pédagogique peut les consulter sans demander d'accès ;
  - la protection de branche (mécanisme 8) ne couvre que le dépôt de travail : sur le dépôt Epitech, l'interdiction de pousser ou de merger reste une règle d'équipe ;
  - si l'autorisation SSO de la clé est retirée par l'organisation Epitech, le miroir échoue.

### 14. Pipeline de sécurité CI/CD (`sec_ci.yml`, `sec_cd.yml`)

- **But** : rejouer côté serveur, sur chaque Pull Request et avant chaque publication, des contrôles qu'un développeur ne peut pas désactiver (contrairement aux hooks pre-commit), et ne publier une image que si tous ces contrôles ont réussi.
- **Méthode et outil** : deux workflows GitHub Actions, décrits dans [docs/ci-cd-architecture.md](docs/ci-cd-architecture.md). `sec_ci.yml` tourne sur chaque Pull Request vers `develop` ou `main` : détection de secrets, analyse statique, analyse des dépendances, construction et scan de l'image. `sec_cd.yml` tourne sur chaque push vers `main` : il rejoue `sec_ci`, puis publie l'image scannée, produit son SBOM, la signe sans clé, attache sa provenance et vérifie la signature (cosign, identité et émetteur attendus). La publication n'a lieu que sur le dépôt de travail. Le jeton `GITHUB_TOKEN` n'a aucun droit par défaut (`permissions: {}`) : chaque job déclare seulement ce qu'il utilise. Les actions sont épinglées par SHA de commit, et le dépôt de travail refuse toute action non épinglée (réglage « Require actions to be pinned to a full-length commit SHA »). `actions/checkout` ne conserve pas le jeton (`persist-credentials: false`). Les jobs tournent sur des runners GitHub éphémères (`ubuntu-24.04`), avec une durée maximale par job et une exécution à la fois par branche. Les fichiers sont validés avec actionlint (v1.7.12, image Docker fixée par digest, shellcheck inclus). Le job `secrets` est implémenté (SCRUM-25) : détection de secrets avec Gitleaks v8.24.2 (binaire épinglé et vérifié par checksum), scan de l'historique complet, rapport SARIF horodaté publié en artefact même en cas d'alerte, et échec du job si un secret est détecté.
- **Limites** :
  - état actuel : la construction et la publication de l'image sur GHCR (SCRUM-18), la détection de secrets (Gitleaks, SCRUM-25), l'analyse statique (Semgrep, SCRUM-26), l'analyse des dépendances (Trivy, SCRUM-27), le scan de l'image (Trivy, SCRUM-30), le SBOM de l'image publiée (Syft et cosign, SCRUM-31), puis sa signature et sa vérification (cosign, SCRUM-32) sont implémentés ; les quatre analyses font échouer la Pull Request au-delà de leur seuil. Seul le job de rapports (SCRUM-28) reste une étape provisoire qui réussit toujours ;
  - la signature et la vérification (cosign, SCRUM-32) sont implémentées. La signature se fait sans clé, avec le jeton OIDC du job `sign`, seul avec `sbom` à recevoir `id-token: write` ; `verify` n'a que `packages: read`. Il n'accepte qu'une identité, `sec_cd.yml` sur `main` du dépôt de travail, émise par GitHub Actions, et vérifie que les autres (autre branche, autre dépôt, autre émetteur) sont rejetées. Un échec de la signature ou de la vérification fait échouer `sec_cd` ;
  - la signature prouve l'origine de l'image, pas son innocuité (c'est le rôle de `image-scan`). La provenance est écrite par le job lui-même à partir des variables du runner : elle prouve d'où vient l'image (dépôt, commit, workflow, exécution), pas que le build est isolé, donc aucun niveau SLSA n'est revendiqué. Le certificat de signature est inscrit dans le journal public Rekor (nom du dépôt et du workflow), ce qui est sans effet pour un dépôt public. Un déploiement qui ne lance pas `cosign verify` avant d'utiliser l'image n'est pas protégé par la signature ;
  - la partie sans clé de `sign` et `verify` (jeton OIDC, Fulcio, Rekor, connexion à GHCR) ne s'exerce que sur GitHub, au premier push sur `main` ; le reste a été testé en local (docs/ci-cd-architecture.md, section « Signature, provenance et vérification ») ;
  - le gate de Semgrep n'a rien bloqué entre son ajout (PR #14) et sa correction le 11/12/2026 : il lisait la gravité dans un champ que Semgrep ne remplit pas. Aucun constat n'a été manqué sur `develop` (0 `ERROR` avec le gate corrigé). Un gate doit donc être testé avec un cas qui doit échouer, pas seulement avec un cas qui passe ;
  - Semgrep ne voit pas l'injection SQL volontaire de `vampi/models/user_model.py` (`get_user`) : la règle `avoid-sqlalchemy-text` reconnaît `text` importé de `sqlalchemy`, alors que VAmPI l'importe de `sqlalchemy.sql`. Les jeux de règles `p/flask`, `p/sql-injection`, `p/owasp-top-ten` et `p/default` ne la trouvent pas non plus. Un résultat à 0 ne prouve donc pas l'absence de faille : cette injection est connue par l'analyse du code (README) ;
  - les règles Semgrep sont téléchargées à chaque exécution et ne sont pas épinglées, contrairement à l'outil : une nouvelle règle peut faire échouer une Pull Request sans changement du code ;
  - le scan de l'image bloque sur les failles CRITICAL et HIGH qui ont un correctif (`--ignore-unfixed`), seuil de la section « Stratégie de seuils » (SCRUM-19) ; il passe depuis SCRUM-29, et une exception de `.trivyignore` expirée le ferait échouer de nouveau ;
  - un échec bloque le merge grâce à la protection de branche (mécanisme 8), mais seulement pour les 5 checks requis : `CI security reports` (SCRUM-28) et les jobs de `sec_cd`, qui tournent après le merge, n'en font pas partie ;
  - les workflows tournent aussi sur le dépôt Epitech, où le miroir pousse `main`, sans publication ; les réglages d'Actions de ce dépôt (actions autorisées, épinglage obligatoire) ne sont pas maîtrisés par le groupe.

### 15. Secret scanning et push protection (GitHub)

- **But** : arrêter un secret avant qu'il n'atteigne le dépôt, et repérer ceux qui y seraient déjà. Le dépôt de travail est public : un secret poussé est visible de tous et recopié vers le dépôt Epitech (mécanisme 13) avant que la CI ait terminé.
- **Méthode et outil** : détection par motifs, faite par GitHub et activée le 11/12/2026 (SCRUM-57). *Push protection* refuse le push qui contient un secret reconnu ; *secret scanning* analyse tout l'historique de toutes les branches et ouvre une alerte. Aucune alerte au 11/12/2026. Ce contrôle complète Gitleaks, exécuté sur le poste (mécanisme 7, contournable) puis en CI (mécanisme 14, après le push).
- **Limites** :
  - un membre ayant l'écriture peut passer outre le blocage en donnant une raison ; GitHub garde alors une alerte. Règle d'équipe : on ne passe pas outre, on retire le secret ;
  - seuls les formats reconnus sont détectés. Les motifs génériques (*non-provider patterns*) et la vérification de validité ne sont pas activés, et un secret faible comme `SECRET_KEY='random'` passe ;
  - une alerte ne révoque rien : le secret doit être révoqué à la main ;
  - le dépôt Epitech n'est pas couvert par ce réglage.

### 16. Alertes de dépendances et signalement privé (GitHub)

- **But** : être prévenu d'une vulnérabilité publiée entre deux exécutions de la CI, ou d'un paquet malveillant, et permettre à une personne extérieure de signaler une faille sans la rendre publique.
- **Méthode et outil** : *Dependabot alerts* compare les dépendances du dépôt aux avis de sécurité GitHub ; *Malware alerts* signale les paquets identifiés comme malveillants ; *Private vulnerability reporting* ajoute le bouton « Report a vulnerability » dans l'onglet Security et ouvre un échange privé avec l'équipe. Les deux derniers sont activés depuis le 11/12/2026 (SCRUM-57).
- **Limites** :
  - les alertes ne bloquent ni Pull Request ni publication : les gates restent ceux de la CI (mécanisme 14) ;
  - elles portent sur la branche par défaut, `main` : les vulnérabilités corrigées sur `develop` par SCRUM-29 y restent affichées jusqu'à la release de la phase 4 ;
  - Werkzeug, dépendance indirecte absente de `requirements.txt`, n'y apparaît pas : seul le scan d'image la voit ;
  - les alertes de paquets malveillants ne couvrent que les avis validés par GitHub, et pas les actions épinglées par SHA ;
  - un signalement privé n'est utile que si l'équipe lit ses notifications ; aucun délai de réponse n'est garanti.

### Fonctions GitHub laissées désactivées

Choix faits le 11/12/2026 (SCRUM-57), à revoir si le besoin change.

| Fonction | Raison | Conséquence acceptée |
|---|---|---|
| CodeQL *default setup* | l'analyse statique est faite par Semgrep (SCRUM-26), avec ses seuils et son fichier d'exceptions ; un second outil donnerait des résultats en double et une deuxième gestion des faux positifs | pas de seconde analyse pour confirmer ou compléter Semgrep |
| Dependabot *security updates* et *version updates* | les Pull Requests automatiques proposeraient des versions que Connexion 2.14.2 interdit (`flask < 2.3`, `werkzeug < 2.3`, dettes D4, D5 et D7) et ne suivraient pas la règle d'une branche par ticket | les montées de version, y compris celles des actions épinglées par SHA, sont faites à la main dans un ticket ; les alertes restent actives |
| Fonctions d'IA | leurs résultats ne sont pas reproductibles, alors qu'un contrôle doit donner le même verdict à chaque exécution ; chaque correction doit être comprise et justifiée par l'équipe | pas de suggestion automatique de correctif |

## Exceptions et faux positifs

VAmPI a été importé depuis le commit upstream `f16052d`. Au premier passage de `pre-commit run` sur les fichiers préparés pour l'import, trois hooks ont échoué : `gitleaks`, `end-of-file-fixer` et `trailing-whitespace`. Après les corrections ci-dessous, tous les hooks applicables sont passés lors d'un second lancement.

| Contrôle | Fichier | Traitement |
| --- | --- | --- |
| `gitleaks` (`jwt`) | `vampi/openapi_specs/openapi3.yml` | **Corrigé**. Le JWT présent dans un exemple OpenAPI a été remplacé par `<access_token>`. Aucune exception Gitleaks n’a été ajoutée pour cet exemple. |
| `end-of-file-fixer` | `vampi/README.md` | **Corrigé**. Suppression d’une ligne vide en fin de fichier. |
| `trailing-whitespace` | `vampi/README.md` | **Corrigé**. Suppression d’un espace en fin de ligne. |
| `end-of-file-fixer` | `vampi/api_views/books.py` | **Corrigé**. Ajout du saut de ligne final. |
| `trailing-whitespace` | `vampi/api_views/users.py` | **Corrigé**. Suppression des espaces sur une ligne vide. |
| `end-of-file-fixer` | `vampi/openapi_specs/VAmPI.postman_collection.json` | **Corrigé**. Ajout du saut de ligne final. |

Vérification des dossiers exclus à l'import : `git ls-files -- vampi/.github/ vampi/.git/` n'affiche rien, y compris sur le commit d'import `897f0bc`. Le `.git/` et le `.github/` (workflows) de VAmPI ne sont donc pas versionnés dans ce dépôt.

### Clé de signature faible non signalée dans `vampi/config.py`

Lors de l'import, le hook Gitleaks `v8.24.2` n'a pas signalé la clé de signature JWT codée en dur dans `vampi/config.py`. Les essais locaux avec la configuration par défaut ont confirmé ce faux négatif dans les conditions testées. Aucune exception Gitleaks n'a été ajoutée.

Le rapport de pentest documente l'impact de cette clé faible (V4).

**Statut — corrigé (SCRUM-47).** La clé est désormais chargée depuis la variable d'environnement SECRET_KEY, sans valeur par défaut. Un modèle est fourni dans .env.example.

### Fichiers Docker d'origine de VAmPI

Les fichiers Docker fournis par VAmPI (`Dockerfile`, `.dockerignore`, `docker-compose`) ont été modifiés sur place dans `vampi/`, par décision d'équipe, plutôt que remplacés par de nouveaux fichiers. Le fichier compose a été renommé de `docker-compose.yaml` en `docker-compose.yml`, nom exigé par le sujet.

### Exception Hadolint DL3064 dans `vampi/Dockerfile`

Règle : DL3064 (Hadolint), « Potentially sensitive data should not be used in the ARG or ENV commands ». Ligne concernée : `ENV tokentimetolive=60`. Justification : faux positif. Hadolint signale la variable parce que son nom contient « token », mais `tokentimetolive` est une durée de validité en secondes, pas un secret. Portée : l'exception (`# hadolint ignore=DL3064`) ne porte que sur cette instruction ; les autres `ENV` restent contrôlés. Vérifié avec Hadolint v2.15.1 : aucune alerte avec l'exception, DL3064 sur cette ligne sans elle.

## Stratégie de seuils

Principe : un contrôle ne bloque que ce qui est **grave et corrigeable** ; tout le reste est **signalé** dans les rapports et les métriques (résumé du job GitHub, SCRUM-28), sans faire échouer le pipeline. Les options exactes de chaque outil sont dans [docs/ci-cd-architecture.md](docs/ci-cd-architecture.md), section « Seuils à appliquer par job ».

| Contrôle | Outil | Bloquant | Signalé seulement |
|---|---|---|---|
| pre-commit | hooks pre-commit + Gitleaks | secret détecté, YAML/JSON invalide, commit sur `main` ou `develop` | - |
| Secrets CI | Gitleaks | tout secret détecté | - |
| SAST CI | Semgrep | sévérité `ERROR` | `WARNING`, `INFO` |
| SCA CI | Trivy (`trivy fs`) | `CRITICAL` et `HIGH` avec correctif disponible | `MEDIUM`, `LOW`, et toute vulnérabilité sans correctif |
| Scan d'image CI/CD | Trivy (`trivy image`) | `CRITICAL` et `HIGH` avec correctif disponible | `MEDIUM`, `LOW`, et toute vulnérabilité sans correctif |
| Signature CD | Cosign | échec de la signature ou de la vérification | - |

Les autres hooks pre-commit (mécanismes 4 à 6) refusent aussi le commit ; ils portent sur la qualité des fichiers, pas sur un niveau de sévérité.

### Justifications

- **Un secret est toujours bloquant, quelle que soit sa nature** : dès qu'il est poussé, il est dans l'historique et, par le miroir (mécanisme 13), sur le dépôt Epitech ; il doit être considéré comme compromis et révoqué. Il n'existe pas de secret « peu grave ».
- **pre-commit est contournable** (`git commit --no-verify`, hooks non installés) : il évite les erreurs, mais la vraie barrière est la CI, qu'un développeur ne peut pas désactiver.
- **On ne bloque que ce qui est grave et corrigeable** : `CRITICAL` et `HIGH` correspondent en général à un score CVSS de 7 ou plus. Une vulnérabilité sans correctif publié ne peut pas être corrigée par une montée de version : la bloquer arrêterait toutes les PR sans solution possible, et pousserait l'équipe à contourner ou désactiver le contrôle.
- **`MEDIUM` et `LOW` restent visibles** : elles figurent dans les rapports horodatés et les métriques, et sont corrigées avec les montées de version, sans arrêter le travail.
- **Même seuil pour la SCA et le scan d'image** : le scan d'image voit en plus les dépendances indirectes (Werkzeug, absente de `requirements.txt`) et les paquets Alpine, invisibles pour la SCA.
- **Semgrep `ERROR`** : c'est le niveau le plus élevé des règles Semgrep ; `WARNING` et `INFO` regroupent des constats plus dépendants du contexte (mauvaises pratiques, points à vérifier), où les faux positifs sont plus fréquents.

### Réponses aux questions du sujet

1. **Quels niveaux de sévérité font échouer le pipeline ?** Tout secret ; Semgrep `ERROR` ; Trivy `CRITICAL` et `HIGH` avec correctif disponible ; tout échec de signature ou de vérification Cosign.
2. **Quels mécanismes sont bloquants ?** Les trois niveaux : pre-commit bloque le commit en local (contournable, donc filet de sécurité) ; les gates CI font échouer la PR ; les gates CD empêchent la livraison (`publish` dépend de tous les contrôles de `sec_ci`, et une signature non vérifiée fait échouer la livraison). Depuis SCRUM-57, la protection de branche rend les gates CI réellement bloquants : un merge est impossible tant qu'un des 5 checks requis échoue (mécanisme 8).
3. **Quelle tolérance aux faux positifs ?** Aucun faux positif n'est toléré sans trace : chacun est soit corrigé dans le code, soit déclaré comme exception justifiée (voir ci-dessous). Un gate qui échoue doit toujours signaler un vrai problème, sinon l'équipe apprend à l'ignorer.
4. **Comment les gérer sans baisser les seuils globaux ?** Par des exceptions ciblées sur un identifiant précis (CVE, règle, empreinte de secret), jamais en baissant un niveau de sévérité, en désactivant une règle entière ou un job, ni avec `continue-on-error`, `|| true` ou `--no-verify`.
5. **Quelles vulnérabilités sont acceptables, et pourquoi ?** Celles qui ne s'appliquent pas à notre contexte d'exécution, et les failles volontaires de l'instance de démonstration, encadrées et inscrites dans la dette. Une seule `HIGH` est acceptée, temporairement : CVE-2024-34069 (débogueur Werkzeug, dette D4). Son correctif demande Werkzeug 3.0.3 ou plus, que Connexion 2.14.2 interdit (`werkzeug < 2.3`) sans réécrire l'application ; le débogueur est désactivé par défaut (`FLASK_DEBUG`), ce qui retire le vecteur d'exploitation. Détail dans « Vulnérabilités acceptables et non acceptables ».

### Gestion des faux positifs

- **Un fichier par outil** : `gitleaks.toml` (Gitleaks, SCRUM-25), `.semgrepignore` (Semgrep, SCRUM-26), `.trivyignore` (Trivy, SCRUM-19).
- **Chaque exception indique** : l'identifiant exact, la raison, l'auteur, la date et une date d'expiration. Trivy relit cette date (`exp:AAAA-MM-JJ`) : une fois passée, l'exception ne s'applique plus et le gate signale à nouveau la vulnérabilité, ce qui force une nouvelle revue. Gitleaks et Semgrep n'ont pas d'expiration native : la date est écrite en commentaire et vérifiée à chaque fin de phase.
- **Ajout uniquement par Pull Request relue** : une exception est une décision de risque, elle suit la même revue que le code.
- **On ne baisse jamais un seuil global** pour faire passer un résultat.

### Vulnérabilités acceptables et non acceptables

Analyse du scan d'image du 07/12 ([`reports/trivy-image-2026-12-07_1702.txt`](reports/trivy-image-2026-12-07_1702.txt), 23 vulnérabilités), vérifiée dans les avis officiels publiés par le projet Werkzeug (GitHub Security Advisories de `pallets/werkzeug`).

**Acceptables :**

- **CVE Werkzeug qui ne concernent que Windows** : l'image tourne sous Linux (Alpine) ; elles sont déclarées dans `.trivyignore`, avec une expiration au 2027-03-10.

  | CVE | Avis | Sévérité | Condition d'exploitation (avis officiel) |
  |---|---|---|---|
  | CVE-2024-49766 | GHSA-f9vj-2wh5-fj8j | MEDIUM | Python < 3.11 sous Windows (l'image utilise Python 3.11 sous Linux) |
  | CVE-2025-66221 | GHSA-hgf8-39gv-g3f2 | MEDIUM | application exécutée sous Windows |
  | CVE-2026-21860 | GHSA-87hc-h4r5-73f7 | MEDIUM | application exécutée sous Windows |
  | CVE-2026-27199 | GHSA-29vq-49wr-vm6x | MEDIUM | application exécutée sous Windows |
  | CVE-2026-102598 | GHSA-g6x2-hccm-hh4m | MEDIUM | application exécutée sous Windows, sur NTFS |

- **Failles volontaires du mode lab de VAmPI** (`vulnerable=1`) : désactivé par défaut, lancé seulement avec le profil `lab`, publié sur `127.0.0.1` et sur un réseau séparé (mécanisme 12, avec ses limites). Inscrites dans la dette de sécurité (D1).
- **Failles restantes de l'instance par défaut** (`vulnerable=0` : `/users/v1/_debug`, `/createdb`, ReDoS sur la mise à jour d'email) : acceptées temporairement, car les corriger demande de modifier le code de l'application, que le sujet interdit de réécrire ; l'exposition est limitée à `127.0.0.1`, sans déploiement en ligne (dette D8).

**Applicables mais non bloquantes :** CVE-2023-46136 (GHSA-hrfv-mqp8-q5rw) et CVE-2024-49767 (GHSA-q34m-jh98-gwm2), Werkzeug, `MEDIUM` : deux dénis de service sur le traitement des formulaires `multipart/form-data`, qui s'appliquent aussi sous Linux. Elles sont signalées et ne bloquent pas ; leur correctif demande Werkzeug 3.0.1 ou plus, impossible avec Connexion 2.14.2 (dette D5).

**Acceptée temporairement après SCRUM-29 :** CVE-2024-34069 (GHSA-2g68-c3qc-8985), Werkzeug, `HIGH` : exécution de code via le débogueur Werkzeug. Le correctif (Werkzeug 3.0.3 ou plus) est impossible : Connexion 2.14.2 impose `werkzeug < 2.3` et `flask < 2.3`, pip refuse la combinaison, et Connexion 2.14.2 ne s'importe pas avec Flask 2.3 ou plus (vérifié le 10/12) ; passer à Connexion 3 reviendrait à réécrire l'application. En revanche, le débogueur est désormais **désactivé par défaut** (`vampi/app.py` ne l'active que si `FLASK_DEBUG=1`, défini ni dans le Dockerfile ni dans `docker-compose`), ce qui retire ce qui rendait la faille exploitable : la chaîne du re-test R1 ne renvoie plus de débogueur. L'exception est déclarée dans `.trivyignore` jusqu'au 2027-03-10 (dette D4) et cesse d'être valable si `FLASK_DEBUG=1` est défini quelque part. Toutes les vulnérabilités `CRITICAL` et `HIGH` de PyJWT et de Flask sont corrigées (dettes D2 et D3, soldées).

### État actuel

- Avec ces seuils, l'état du 07/12 **échouerait** :
  - SCA : 7 vulnérabilités bloquantes (1 `CRITICAL` et 6 `HIGH` : PyJWT 6, Flask 1) ;
  - scan d'image : 8 vulnérabilités bloquantes (1 `CRITICAL` et 7 `HIGH` : PyJWT 6, Flask 1, Werkzeug 1).

  Elles avaient toutes un correctif publié.
- **Après SCRUM-29 (10/12)** : le scan de l'image n'a plus de vulnérabilité bloquante (0 `CRITICAL`, 0 `HIGH`) et le gate passe. Restent 3 vulnérabilités non bloquantes (2 `MEDIUM` Werkzeug, 1 `LOW` Flask, dettes D5 et D7), visibles dans le rapport, et 1 `HIGH` Werkzeug acceptée temporairement par une exception de `.trivyignore` (dette D4).
- **Activation des seuils** : les seuils de `secrets` (SCRUM-25), `image-scan` (SCRUM-30, SCRUM-29 ayant corrigé les dépendances) et `sca` (SCRUM-27) sont actifs. Celui de `sast` (SCRUM-26) l'est réellement depuis la correction de son gate le 11/12/2026. Ceux de `sign` et `verify` sont actifs depuis SCRUM-32 : tout échec de signature ou de vérification bloque la livraison.

## Dette de sécurité

Registre des vulnérabilités connues, non corrigées à ce jour et acceptées temporairement ou en attente de correction. Chaque ligne est revue à sa date de revue, et en tout cas avant la release `v1.0-automation`.

| ID | CVE ou règle | Composant | Risque | Raison du blocage | Décision | Date de revue |
|---|---|---|---|---|---|---|
| D1 | Failles volontaires de VAmPI en mode `vulnerable=1` (injection SQL, inscription en administrateur, BOLA, énumération des comptes ; voir [docs/pentest-vampi.md](docs/pentest-vampi.md)) | service `vampi-vulnerable` (profil `lab`) | compromission de l'instance de démonstration si elle est exposée | ces failles sont la raison d'être de VAmPI ; les supprimer reviendrait à réécrire l'application, ce que le sujet exclut | acceptée : désactivée par défaut, profil `lab`, `127.0.0.1`, réseau séparé (mécanisme 12) | 2027-01-10 |
| D4 | CVE-2024-34069 (`HIGH`) | Werkzeug 2.2.3 | exécution de code via le débogueur Werkzeug | le correctif demande Werkzeug 3.0.3 ou plus, impossible avec Connexion 2.14.2 (`werkzeug < 2.3`, `flask < 2.3`) ; passer à Connexion 3 reviendrait à réécrire l'application | acceptée temporairement : le débogueur est désactivé par défaut (SCRUM-29), ce qui retire le vecteur ; exception dans `.trivyignore`, invalide si `FLASK_DEBUG=1` est défini ; prolongée du 2027-01-10 au 2027-03-10, car la montée de version reste bloquée par Connexion 2.x et l'ancienne date tombait la veille de la soutenance | 2027-03-10 |
| D5 | CVE-2023-46136, CVE-2024-49767 (`MEDIUM`) | Werkzeug 2.2.3 | déni de service sur les formulaires multipart | corrigées seulement en Werkzeug 3.0.1 ou plus, impossible avec Connexion 2.14.2 (voir D4) | signalées, non bloquantes (`MEDIUM`) | 2027-01-10 |
| D7 | CVE-2026-27205 (`LOW`) | Flask 2.2.5 | divulgation d'informations via le cache | corrigée seulement en 3.1.3 : Connexion 2.14.2 ne s'importe pas avec Flask 3.x (`flask.json.JSONEncoder` supprimé, vérifié le 10/12) | signalée, non bloquante (`LOW`) | 2027-01-10 |
| D8 | Failles restantes en mode `vulnerable=0` : `GET /users/v1/_debug` (mots de passe en clair), `GET /createdb` sans authentification (R2), déni de service par expression régulière sur `PUT /users/v1/{username}/email` (R3) ; voir [docs/pentest-vampi-post-durcissement.md](docs/pentest-vampi-post-durcissement.md) | service `vampi` (instance par défaut) | fuite des mots de passe, réinitialisation de la base, indisponibilité de l'API | la correction demande de modifier le code de l'application, que le sujet interdit de réécrire | acceptée temporairement : exposition limitée à `127.0.0.1`, pas de déploiement en ligne ; correction possible plus tard si le temps le permet | 2027-01-10 |

### Dettes soldées (SCRUM-29)

Corrigées le 10/12 dans `vampi/requirements.txt` et vérifiées par un scan Trivy de l'image reconstruite (0 `CRITICAL`, 0 `HIGH`, voir « État actuel »). Le comportement de l'API (inscription, connexion JWT, accès authentifié, refus des jetons invalides) est identique avant et après, dans les deux modes `vulnerable`.

| ID | CVE | Composant | Correction |
|---|---|---|---|
| D2 | CVE-2026-102268 (`CRITICAL`), CVE-2026-102267, CVE-2026-102271, CVE-2026-32597, CVE-2026-48526, GHSA-pxh4-856f-4h89 (`HIGH`) | PyJWT 2.6.0 | PyJWT 2.15.1 |
| D3 | CVE-2023-30861 (`HIGH`) | Flask 2.2.2 | Flask 2.2.5 (reste en 2.x, compatible avec Connexion 2.14.2) |
| D6 | CVE-2026-101917, CVE-2026-101918, CVE-2026-102269, CVE-2026-102270, CVE-2026-102275, CVE-2026-48522 (`MEDIUM`), CVE-2026-48524 (`LOW`) | PyJWT 2.6.0 | PyJWT 2.15.1 |

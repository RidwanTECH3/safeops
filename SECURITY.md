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
- **Méthode et outil** : règle d'équipe définie dans [CONTRIBUTING.md](CONTRIBUTING.md) : une branche par ticket Jira, une Pull Request GitHub vers `develop`, au moins une approbation d'un autre membre avant le merge.
- **Limites** : règle organisationnelle, non imposée techniquement. Le groupe n'a pas les droits d'administration sur le dépôt de l'organisation Epitech : il ne peut pas activer les protections de branche GitHub (Pull Request obligatoire, approbation requise, contrôles requis avant merge, blocage du push direct). Un push direct ou un merge sans approbation reste donc possible ; l'efficacité dépend de la discipline de l'équipe et de l'attention du relecteur.

### 9. Image Docker durcie (`vampi/Dockerfile`)

- **But** : réduire ce qu'un attaquant peut exploiter ou obtenir s'il prend le contrôle de l'application dans le conteneur : moins de paquets vulnérables, pas de droits root, pas d'outils d'installation.
- **Méthode et outil** : Dockerfile multi-stage : une première étape installe les dépendances Python, l'image finale ne récupère que le résultat. L'image de base `python:3.11-alpine` est fixée par digest (`@sha256:...`), `apk upgrade --no-cache` applique les correctifs Alpine déjà publiés, et `pip`, `setuptools` et `wheel` sont retirés de l'image finale. L'application tourne avec un utilisateur dédié non-root (`vampi`, uid/gid 10001) : seul le dossier `database/` lui appartient, il ne peut pas modifier le code. Un `HEALTHCHECK` interroge `/` toutes les 30 secondes. Résultat vérifié avec Trivy (rapports du 07/12 dans `reports/`) : les 3 mauvaises configurations du Dockerfile d'origine ont disparu, et l'image passe de 82 à 23 vulnérabilités.
- **Limites** : il reste 23 vulnérabilités dans les dépendances de l'application (PyJWT, Flask, Werkzeug), traitées en phase 4 ; l'application tourne avec `debug=True` sur le serveur de développement de Flask, qui n'est pas prévu pour la production — le re-test [docs/pentest-vampi-post-durcissement.md](docs/pentest-vampi-post-durcissement.md) (R1) montre que cela expose le débogueur interactif Werkzeug et la trace d'exécution complète sur n'importe quelle erreur serveur, déclenchable sans authentification ; le digest fige l'image de base, donc ses correctifs de sécurité demandent une mise à jour volontaire du digest ; à l'inverse, `apk upgrade` récupère les paquets du jour à chaque build **sans cache**, donc deux builds faits à des dates différentes ne donnent pas exactement la même image ; avec le cache Docker, sa couche est réutilisée telle quelle et reste figée à la date du premier build (vérifié le 09/12 : `sqlite-libs 3.53.4-r0` conservé alors qu'Alpine propose `3.54.1-r0`, soit 10 vulnérabilités de plus dans le scan — voir [docs/pentest-vampi-post-durcissement.md](docs/pentest-vampi-post-durcissement.md)).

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

À définir en phase 4.

# SAFE OPS – Sécurisation de VAmPI

Projet DevSecOps : reprise de l'application **VAmPI** (commit de référence `f16052d`) afin de mettre en place des garde-fous et des pipelines sécurisés garantissant que seul du code validé et sécurisé atteint la branche `main`.


## Sommaire

1. [Présentation de l'application](#1-présentation-de-lapplication)
2. [Stack technique](#2-stack-technique)
3. [Composants](#3-composants)
4. [Architecture et flux de données](#4-architecture-et-flux-de-données)
5. [Points d'exposition](#5-points-dexposition)
6. [Constats de sécurité initiaux](#6-constats-de-sécurité-initiaux)
7. [Lancer l'application](#7-lancer-lapplication)
8. [Workflows CI/CD](#8-workflows-cicd)
9. [Rapports de sécurité](#9-rapports-de-sécurité)

---

## 1. Présentation de l'application

**VAmPI** (*Vulnerable API*) est une API REST développée en Python/Flask. Elle permet de gérer des **utilisateurs** et des **livres** (chaque livre possède un contenu secret et appartient à un utilisateur).

L'application est **volontairement vulnérable** : elle a été conçue pour évaluer des outils de sécurité et illustrer les failles de l'**OWASP API Security Top 10**.

Son comportement dépend de trois variables d'environnement :

| Variable | Rôle | Valeur par défaut |
|---|---|---|
| `vulnerable` | `1` = mode vulnérable, `0` = mode « sécurisé » | `1` |
| `tokentimetolive` | Durée de validité du token JWT (secondes) | `60` |
| `SECRET_KEY` | Clé de signature des JWT | Aucune : l'application refuse de démarrer si elle est absente ou vide (modèle dans [`.env.example`](.env.example)) |

> Attention : Même avec `vulnerable=0`, certaines failles restent présentes (ex. : route `/users/v1/_debug`).

---

## 2. Stack technique

| Couche | Technologie | Version |
|---|---|---|
| Langage | Python | 3.11 |
| Framework web | Flask | 2.2.2 |
| Routage / spécification API | Connexion (OpenAPI 3) | 2.14.2 |
| ORM | SQLAlchemy / Flask-SQLAlchemy | 2.0.2 / 3.0.3 |
| Base de données | SQLite (fichier local) | — |
| Authentification | JWT (PyJWT, algorithme HS256) | 2.6.0 |
| Validation des entrées | jsonschema | 4.17.3 |
| Documentation API | Swagger UI | — |
| Conteneurisation | Docker / Docker Compose (`python:3.11-alpine`) | — |

---

## 3. Composants

```
vampi/
├── app.py                  # Point d'entrée : lance le serveur (0.0.0.0:5000)
├── config.py               # Création de l'app, config BDD et clé secrète JWT
├── api_views/              # Contrôleurs (logique des routes)
│   ├── main.py             #   - accueil et initialisation de la BDD
│   ├── users.py            #   - gestion des utilisateurs et authentification
│   ├── books.py            #   - gestion des livres
│   └── json_schemas.py     #   - schémas de validation des requêtes
├── models/                 # Modèles de données (tables)
│   ├── user_model.py       #   - table users (username, password, email, admin)
│   └── books_model.py      #   - table books (book_title, secret_content, user_id)
├── database/               # Emplacement du fichier SQLite (database.db)
├── openapi_specs/
│   ├── openapi3.yml        # Définition de toutes les routes de l'API
│   └── VAmPI.postman_collection.json
├── requirements.txt        # Dépendances Python
├── Dockerfile
└── docker-compose.yml      # services vampi (5001) et vampi-vulnerable (5002, profil lab)
```

| Composant | Rôle |
|---|---|
| **Serveur API** (`app.py`, `config.py`) | Démarre Flask via Connexion et charge la spécification OpenAPI |
| **Routage** (`openapi3.yml`) | Associe chaque route HTTP à une fonction Python (`operationId`) et valide les requêtes |
| **Contrôleurs** (`api_views/`) | Traitent les requêtes, vérifient le token JWT, renvoient les réponses JSON |
| **Modèles** (`models/`) | Accès aux données via SQLAlchemy |
| **Base de données** (`database/database.db`) | Stockage des utilisateurs et des livres (SQLite) |

---

## 4. Architecture et flux de données

```mermaid
flowchart LR
    C[Client HTTP<br/>navigateur / Postman / Swagger UI] -->|HTTP :5000| X[Connexion<br/>openapi3.yml]
    X --> M[api_views/main.py]
    X --> U[api_views/users.py]
    X --> B[api_views/books.py]
    M --> MU[models/User]
    U --> MU
    B --> MB[models/Book]
    MU --> DB[(SQLite<br/>database.db)]
    MB --> DB
    U -. renvoie un JWT .-> C
```

**Déroulement d'une requête :**

1. Le client envoie une requête HTTP sur le port `5000`.
2. **Connexion** lit `openapi3.yml`, identifie la fonction associée dans `api_views/` et valide le format de la requête.
3. Le contrôleur interroge la base SQLite via les modèles de `models/`.
4. La réponse est renvoyée au format JSON.

**Flux d'authentification :**

```mermaid
sequenceDiagram
    participant C as Client
    participant API as VAmPI
    participant DB as SQLite
    C->>API: POST /users/v1/login (username, password)
    API->>DB: Recherche de l'utilisateur
    DB-->>API: Utilisateur (mot de passe en clair)
    API-->>C: auth_token (JWT signé avec SECRET_KEY)
    C->>API: GET /me<br/>Authorization: Bearer <token>
    API->>API: Vérification du JWT
    API-->>C: Informations de l'utilisateur
```

**Données sensibles manipulées :** mots de passe, emails, statut administrateur, contenu secret des livres, tokens JWT.

---

## 5. Points d'exposition

L'API expose **14 routes** sur le port `5000` (Swagger UI disponible sur `/ui`).

| Méthode | Route | Authentification | Description |
|---|---|:---:|---|
| GET | `/createdb` | Non | Réinitialise et remplit la base de données |
| GET | `/` | Non | Page d'accueil |
| GET | `/users/v1` | Non | Liste des utilisateurs |
| GET | `/users/v1/_debug` | Non | Liste des utilisateurs avec leurs mots de passe |
| POST | `/users/v1/register` | Non | Inscription |
| POST | `/users/v1/login` | Non | Connexion (renvoie un JWT) |
| GET | `/users/v1/{username}` | Non | Détails d'un utilisateur |
| GET | `/me` | Oui | Informations de l'utilisateur connecté |
| DELETE | `/users/v1/{username}` | Oui (admin) | Suppression d'un utilisateur |
| PUT | `/users/v1/{username}/email` | Oui | Modification de l'email |
| PUT | `/users/v1/{username}/password` | Oui | Modification du mot de passe |
| GET | `/books/v1` | Non | Liste des livres |
| POST | `/books/v1` | Oui | Ajout d'un livre |
| GET | `/books/v1/{book_title}` | Oui | Détails et secret d'un livre |

---

## 6. Constats de sécurité initiaux

Constats relevés lors de l'inspection manuelle du code (avant tout scan automatisé).

> Le détail des tests dynamiques (preuves de concept) est dans [`docs/pentest-vampi.md`](docs/pentest-vampi.md) (instance `vulnerable=1`) et son re-test après durcissement, [`docs/pentest-vampi-post-durcissement.md`](docs/pentest-vampi-post-durcissement.md) (instance `vulnerable=0`, telle que lancée en section 7).

### Failles applicatives (mode `vulnerable=1`)

Classement selon l'OWASP API Security Top 10 (édition 2023).

| Faille | Localisation | Catégorie OWASP API Top 10 |
|---|---|---|
| Injection SQL (requête construite par f-string) | `models/user_model.py` → `get_user()` | API8:2023 – Security Misconfiguration (Injection : API8:2019) |
| Exposition des mots de passe en clair | `GET /users/v1/_debug` | API3 – Broken Object Property Level Authorization |
| Inscription en tant qu'administrateur (*mass assignment*) | `POST /users/v1/register` | API3 – Broken Object Property Level Authorization |
| Énumération des utilisateurs et des mots de passe | `POST /users/v1/login` | API2 – Broken Authentication |
| Modification du mot de passe d'un autre utilisateur | `PUT /users/v1/{username}/password` | API1 – Broken Object Level Authorization |
| Accès au livre d'un autre utilisateur (BOLA) | `GET /books/v1/{book_title}` | API1 – Broken Object Level Authorization |
| Déni de service par expression régulière (ReDoS) | `PUT /users/v1/{username}/email` | API4 – Unrestricted Resource Consumption |
| Absence de limitation du nombre de requêtes | Toutes les routes, notamment `/login` | API4 – Unrestricted Resource Consumption |
| Réinitialisation de la BDD sans authentification | `GET /createdb` | API5 – Broken Function Level Authorization |

### Problèmes de configuration et de code

- **Clé secrète JWT en dur et faible** : `SECRET_KEY = 'random'` dans `config.py`, ce qui permet de forger des tokens. **Corrigé** : la clé est désormais lue depuis la variable d'environnement `SECRET_KEY` (SCRUM-47).
- **Mots de passe stockés en clair** dans la base (aucun hachage).
- **Identifiants par défaut codés en dur** (`admin` / `pass1`, etc.) dans `models/user_model.py`.
- **Mode debug Flask activé** (`debug=True`) et écoute sur toutes les interfaces (`0.0.0.0`).

### Problèmes liés à Docker

- Conteneur exécuté en **root** (aucun `USER` défini) — confirmé par Trivy (`DS-0002`, HIGH).
- Outils inutiles installés dans l'image de build (`bash`, `nano`, `g++`), sans `--no-cache` — confirmé par Trivy (`DS-0025`, HIGH).
- Absence d'instruction `HEALTHCHECK` — relevé par Trivy (`DS-0026`, LOW).
- `COPY . /vampi` : copie de tout le contexte de build.
- Mode vulnérable activé par défaut (`ENV vulnerable=1`). **Corrigé (SCRUM-23)** : l'image démarre désormais en `vulnerable=0` par défaut.

### Dépendances

Les dépendances sont figées à des versions anciennes. Le scan Trivy initial relève **15 vulnérabilités** dans `requirements.txt` :

| Bibliothèque | Version installée | CRITICAL | HIGH | MEDIUM | LOW | Version corrigeant tout |
|---|---|:---:|:---:|:---:|:---:|---|
| PyJWT | 2.6.0 | 1 | 5 | 6 | 1 | 2.15.0 |
| Flask | 2.2.2 | 0 | 1 | 0 | 1 | 3.1.3 |
| **Total** | | **1** | **6** | **6** | **2** | |

PyJWT concentre l'essentiel du risque (13 vulnérabilités sur 15), dont plusieurs **contournements d'authentification** (ex. : CVE-2026-102268, CRITICAL). C'est d'autant plus sensible que toute l'authentification de VAmPI repose sur les JWT.

> Attention : La mise à jour de Flask vers la branche 3.x peut casser la compatibilité avec Connexion 2.x : à vérifier lors de la remédiation.

### Secrets

- Trivy détecte un **token JWT** dans `openapi_specs/openapi3.yml` (ligne 193, MEDIUM). Il s'agit d'un exemple de réponse dans la documentation de l'API, mais il doit être analysé (vrai ou faux positif) et traité.
- Lors de l'import du code dans le dépôt (phase 2), ce JWT d'exemple a été remplacé par `<access_token>` (voir [SECURITY.md](SECURITY.md#exceptions-et-faux-positifs), section « Exceptions et faux positifs »).
- En revanche, Trivy **ne détecte pas** la clé secrète `SECRET_KEY = 'random'` de `config.py`, ni les mots de passe par défaut de `models/user_model.py` : ces valeurs sont trop courtes ou trop génériques pour ses règles. Cela montre les limites d'un scan automatisé seul et justifie l'inspection manuelle et l'ajout d'autres outils de détection.

---

## 7. Lancer l'application

L'application se lance avec Docker Compose. Les commandes partent de la racine du dépôt.

### Prérequis

- Docker Desktop (ou Docker Engine) avec Docker Compose v2 : `docker compose version` doit répondre.
- Python 3, uniquement pour générer la clé secrète.

### Configuration de `SECRET_KEY`

Sans `SECRET_KEY`, Docker Compose refuse de démarrer. Les commandes ci-dessous génèrent une clé aléatoire avec la commande Python indiquée dans [`.env.example`](.env.example), puis copient ce modèle vers `vampi/.env` en y écrivant la clé, sans l'afficher.

PowerShell (Windows) :

```powershell
$key = python -c "import secrets; print(secrets.token_hex(32))"
(Get-Content .env.example) -replace '^SECRET_KEY=.*', "SECRET_KEY=$key" | Set-Content vampi/.env
```

Linux / macOS :

```sh
key=$(python3 -c "import secrets; print(secrets.token_hex(32))")
sed "s/^SECRET_KEY=.*/SECRET_KEY=$key/" .env.example > vampi/.env
```

`vampi/.env` n'est jamais commité (exclu par `.gitignore`) et n'entre pas dans l'image Docker (exclu par `vampi/.dockerignore`). Docker Compose le lit automatiquement quand il est lancé depuis `vampi/`.

### Lancement

```sh
cd vampi
docker compose up -d --build
docker compose ps
```

Seul le service `vampi` démarre. Attendre que `docker compose ps` affiche l'état `healthy` (jusqu'à 30 secondes). L'API n'est publiée que sur la machine locale :

- interface Swagger : http://127.0.0.1:5001/ui/
- initialisation de la base, à faire au premier lancement : http://127.0.0.1:5001/createdb

### Instance vulnérable de démonstration

> Attention : cette instance lance VAmPI en mode vulnérable (`vulnerable=1`). À n'utiliser que pour les démonstrations, en local, jamais sur une machine accessible depuis un réseau.

```sh
docker compose --profile lab up -d
```

Elle est disponible sur http://127.0.0.1:5002 (base à initialiser avec http://127.0.0.1:5002/createdb), sur un réseau Docker séparé. Les limites de cette isolation sont décrites dans [SECURITY.md](SECURITY.md) (mécanisme 12).

### Arrêt

```sh
docker compose --profile lab down
```

Cette commande arrête et supprime les deux conteneurs et leurs réseaux, que l'instance de démonstration ait été lancée ou non.

### Variables d'environnement

| Variable | Valeur dans `docker-compose.yml` | Rôle |
|---|---|---|
| `SECRET_KEY` | Lue dans `vampi/.env`, obligatoire | Clé de signature des JWT |
| `vulnerable` | `0` pour `vampi`, `1` pour `vampi-vulnerable` | Active ou non les failles de VAmPI |
| `tokentimetolive` | `3600` | Durée de validité d'un token JWT, en secondes |

Lancée sans Compose (`docker run`), l'image garde les valeurs du Dockerfile : `vulnerable=0` et `tokentimetolive=60`.

---

## 8. Workflows CI/CD

Deux workflows GitHub Actions automatisent les contrôles de sécurité :
- `.github/workflows/sec_ci.yml` : à chaque Pull Request vers `develop` ou `main`, détection de secrets, analyse statique, analyse des dépendances, construction et scan de l'image ;
- `.github/workflows/sec_cd.yml` : à chaque push sur `main`, rejoue `sec_ci`, puis publie l'image scannée, produit son SBOM, la signe, attache sa provenance et vérifie la signature.

```mermaid
flowchart LR
    subgraph CI["sec_ci.yml : PR vers develop ou main, appel par sec_cd, lancement manuel"]
        secrets["secrets<br/>SCRUM-25"]
        sast["sast<br/>SCRUM-26"]
        sca["sca<br/>SCRUM-27"]
        build["build-image<br/>SCRUM-18"] --> scan["image-scan<br/>SCRUM-30"]
        secrets & sast & sca & scan --> cireports["reports<br/>SCRUM-28<br/>toujours exécuté"]
    end
    subgraph CD["sec_cd.yml : push sur main, lancement manuel"]
        publish["publish<br/>SCRUM-18<br/>push main, dépôt de travail"]
        publish --> sbom["sbom<br/>SCRUM-31"]
        sbom --> sign["sign<br/>SCRUM-32"]
        sign --> verify["verify<br/>SCRUM-32"]
        verify --> cdreports["reports<br/>SCRUM-28<br/>toujours exécuté"]
    end
    CI -->|"job ci (appel de sec_ci)"| publish
```

État actuel : architecture en place (SCRUM-17), chaque job est encore une étape provisoire ; les outils sont ajoutés ticket par ticket. Rôle de chaque job, choix de sécurité et objectif de durée (moins de 10 minutes) : [docs/ci-cd-architecture.md](docs/ci-cd-architecture.md).

---

## 9. Rapports de sécurité

Les rapports de scan sont conservés et horodatés dans le dossier [`reports/`](reports/) afin de suivre l'évolution de la sécurité du projet.

| Étape | Rapport | Vulnérabilités | Secrets | Misconfigurations |
|---|---|:---:|:---:|:---:|
| Inspection (scan initial) | [`reports/trivy-2026-11-30_1619.txt`](reports/trivy-2026-11-30_1619.txt) | 15 (1 C, 6 H, 6 M, 2 L) | 1 | 3 |
| Contribution (après l'import de VAmPI) | [`reports/trivy-2026-12-02_17-03-34.txt`](reports/trivy-2026-12-02_17-03-34.txt) | 15 (1 C, 6 H, 6 M, 2 L) | 0 | 3 |
| Contribution (scan de contrôle) | [`reports/trivy-2026-12-03_1213.txt`](reports/trivy-2026-12-03_1213.txt) | 15 (1 C, 6 H, 6 M, 2 L) | 0 | 3 |
| Collaboration (scan de contrôle) | [`reports/trivy-2026-12-07_1621.txt`](reports/trivy-2026-12-07_1621.txt) | 15 (1 C, 6 H, 6 M, 2 L) | 0 | 0 |
| Collaboration (image `vampi:phase3`) | [`reports/trivy-image-2026-12-07_1621.txt`](reports/trivy-image-2026-12-07_1621.txt) | 82 (1 C, 32 H, 35 M, 14 L) | 0 | non scanné |
| Collaboration (image après durcissement, SCRUM-53) | [`reports/trivy-image-2026-12-07_1702.txt`](reports/trivy-image-2026-12-07_1702.txt) | 23 (1 C, 7 H, 13 M, 2 L) | 0 | non scanné |

*C = CRITICAL, H = HIGH, M = MEDIUM, L = LOW*

La phase 2 comporte deux rapports : le premier a été produit juste après l'import du code (scan limité au dossier `vampi/`), le second est le scan de contrôle de fin d'étape Contribution, lancé sur l'ensemble du dépôt.

Le secret détecté passe de 1 à 0 : le JWT d'exemple de `openapi3.yml` a été remplacé lors de l'import.
Les 15 vulnérabilités des dépendances et les 3 mauvaises configurations du Dockerfile sont inchangées : elles seront traitées en phase 3 (Dockerfile durci) et en phase 4 (analyse des dépendances, SCA).

En phase 3, le Dockerfile durci (SCRUM-15) corrige les 3 mauvaises configurations : utilisateur non-root (DS-0002), plus d'installation `apk` sans `--no-cache` (DS-0025), ajout d'un `HEALTHCHECK` (DS-0026).
Les 15 vulnérabilités des dépendances sont inchangées : elles seront traitées en phase 4 par l'analyse des dépendances (SCA).
Le scan de l'image, nouveau en phase 3, compte 82 vulnérabilités : 49 dans les paquets système Alpine (OpenSSL, Kerberos, BusyBox, zlib) et 33 dans les paquets Python. Ces 33 incluent une dépendance indirecte que le scan du dépôt ne voit pas (Werkzeug) et les outils de l'image de base (pip, setuptools, wheel).
Après durcissement de l'image (SCRUM-53 : image de base fixée par digest, `apk upgrade`, suppression de pip, setuptools et wheel), le scan de l'image passe de 82 à 23 vulnérabilités : 0 dans les paquets Alpine, et les 23 restantes concernent Flask, PyJWT et Werkzeug, traitées en phase 4 par la SCA.
Scans du 07/12 à 16:21 réalisés avec Trivy 0.76.2 (image Docker `aquasec/trivy`, fixée par digest).

Un re-test d'intrusion de l'instance durcie (`vulnerable=0`, port 5001) a été effectué le 09/12 ([`docs/pentest-vampi-post-durcissement.md`](docs/pentest-vampi-post-durcissement.md)) : 6 des 7 vulnérabilités du rapport initial sont corrigées (V1, `/_debug`, reste présente), mais la combinaison du mode debug Flask (`debug=True`, non désactivé par `vulnerable=0`) et de la route `/createdb` non authentifiée permet de faire fuiter la trace d'exécution complète de l'application, et un déni de service par expression régulière reste exploitable dans la configuration « sécurisée ». Un scan Trivy de l'image construite avec le cache Docker du 07/12 relève 33 vulnérabilités (1 C, 10 H, 19 M, 3 L) : les 10 de plus viennent de `sqlite-libs`, dont la couche `apk upgrade` est restée figée par le cache ; un build sans cache retrouve les 23 vulnérabilités du 07/12 (1 C, 7 H, 13 M, 2 L).

---

Voir [CONTRIBUTING.md](CONTRIBUTING.md) pour les règles de contribution.

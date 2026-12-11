# Architecture des workflows CI/CD

Ce document décrit l'architecture des deux workflows de sécurité imposés par le sujet : `.github/workflows/sec_ci.yml` (intégration continue) et `.github/workflows/sec_cd.yml` (livraison continue). À ce stade, `build-image` et `publish` (SCRUM-18), la détection de secrets (`secrets`, Gitleaks, SCRUM-25), `sast` (SCRUM-26), `sca` (SCRUM-27), `image-scan` (SCRUM-30) et `sbom` (SCRUM-31) sont implémentés ; les autres jobs restent des squelettes (SCRUM-17) dont une étape provisoire affiche le ticket qui l'implémentera et réussit. Les seuils de blocage sont définis dans [SECURITY.md](../SECURITY.md) (section « Stratégie de seuils », SCRUM-19) ; les options à appliquer sont dans la section « Seuils à appliquer par job » ci-dessous.

## Vue d'ensemble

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
        publish --> sign["sign<br/>SCRUM-32"]
        sign --> verify["verify<br/>SCRUM-32"]
        sbom & verify --> cdreports["reports<br/>SCRUM-28<br/>toujours exécuté"]
    end
    CI -->|"job ci (appel de sec_ci)"| publish
```

`secrets`, `sast`, `sca` et `build-image` démarrent en parallèle. `image-scan` attend l'image produite par `build-image`. Dans `sec_cd`, le job `ci` rejoue tout `sec_ci` sur `main` avant de publier : la publication n'a jamais lieu sans que tous les contrôles aient réussi dans la même exécution.

## Rôle de chaque job

| Workflow | Job | Rôle | Ticket | Permissions |
|---|---|---|---|---|
| `sec_ci` | `secrets` | Détection de secrets dans le code et l'historique | SCRUM-25 | `contents: read` |
| `sec_ci` | `sast` | Analyse statique du code Python | SCRUM-26 | `contents: read` |
| `sec_ci` | `sca` | Analyse des dépendances (`vampi/requirements.txt`) | SCRUM-27 | `contents: read` |
| `sec_ci` | `build-image` | Construction de l'image Docker, transmise en artefact | SCRUM-18 | `contents: read` |
| `sec_ci` | `image-scan` | Scan de l'image construite (paquets système et dépendances transitives) | SCRUM-30 | `contents: read` |
| `sec_ci` | `reports` | Collecte des résultats ; métriques (CVE par criticité) dans le résumé du job GitHub | SCRUM-28 | aucune |
| `sec_cd` | `ci` | Appel de `sec_ci` (tous les contrôles ci-dessus) | - | `contents: read` au maximum |
| `sec_cd` | `publish` | Publication de l'image scannée dans le registre | SCRUM-18 | `contents: read`, `packages: write` |
| `sec_cd` | `sbom` | Inventaire des composants de l'image (SBOM), attesté sur l'image | SCRUM-31 | `packages: write`, `id-token: write` |
| `sec_cd` | `sign` | Signature de l'image et attestation de provenance | SCRUM-32 | `id-token: write`, `packages: write` |
| `sec_cd` | `verify` | Vérification de la signature avant de considérer l'image comme livrée | SCRUM-32 | `packages: read` |
| `sec_cd` | `reports` | Collecte des résultats de la livraison, résumé du job GitHub | SCRUM-28 | aucune |

Les permissions indiquées sont celles du squelette ; chaque ticket ajoutera uniquement ce dont son outil a besoin.

## Où tournent les workflows

Le dépôt de travail est `RidwanTECH3/safeops`, public ; le workflow `mirror.yml` recopie ses branches vers le dépôt Epitech (voir [SECURITY.md](../SECURITY.md), mécanisme 13). Les deux workflows tournent donc sur les deux dépôts :
- sur le dépôt de travail : tous les jobs ;
- sur le dépôt Epitech : les contrôles et les rapports, pour que les exécutions soient visibles sur le dépôt de rendu. `publish` est limité à `RidwanTECH3/safeops`, donc `sbom`, `sign` et `verify`, qui en dépendent, sont sautés.

## Choix de sécurité

- **Actions épinglées par SHA complet** (`uses: actions/checkout@<sha> # v7.0.1`) : un tag peut être déplacé par le mainteneur ou par un attaquant, un SHA de commit ne peut pas changer. Le réglage « Require actions to be pinned to a full-length commit SHA » du dépôt de travail fait refuser par GitHub tout workflow qui ne respecte pas cette règle.
- **Permissions minimales** : `permissions: {}` au niveau du workflow retire tout droit au jeton `GITHUB_TOKEN`, puis chaque job déclare seulement ce qu'il utilise. Seuls `publish` (l'image) et `sbom` (l'attestation du SBOM) peuvent écrire dans le registre, et seuls `sbom` et `sign` obtiennent un jeton OIDC. Dans `sec_cd`, le job `ci` plafonne à `contents: read` tout ce que `sec_ci` peut demander.
- **Jeton non conservé** : `actions/checkout` est utilisé avec `persist-credentials: false`, pour que le jeton ne reste pas dans la configuration Git du runner, à portée des outils lancés ensuite.
- **Runners hébergés par GitHub et éphémères** (`ubuntu-24.04`, version fixée plutôt que `ubuntu-latest`) : chaque job démarre sur une machine neuve, détruite à la fin ; rien ne persiste d'une exécution à l'autre, et un job compromis ne peut pas piéger le suivant.
- **Publication seulement sur `main`, après les contrôles** : `publish` dépend de `ci`, ne s'exécute que sur un push vers `main` du dépôt de travail, et publie l'image déjà scannée (transmise en artefact), jamais une image reconstruite entre-temps.
- **Concurrence** : une seule exécution par workflow et par branche. Une exécution de PR devenue obsolète est annulée ; une exécution sur `main` n'est jamais annulée, car elle peut être en train de publier. Les noms de groupes sont écrits en dur (`sec_ci-...`, `sec_cd-...`) : dans un workflow appelé, `github.workflow` vaudrait le nom de l'appelant, et les deux workflows se bloqueraient mutuellement.
- **Durée bornée** : chaque job a un `timeout-minutes`, pour qu'un outil bloqué ne consomme pas de minutes indéfiniment.

## Cache

| Job | Cache | État |
|---|---|---|
| `sast` | cache pip de l'outil d'analyse, clé sur sa version épinglée | prévu |
| `sca` | cache pip, clé sur `vampi/requirements.txt`, et base de vulnérabilités du scanner | prévu |
| `build-image` | cache des couches Docker (BuildKit, backend `type=gha`, mode `max`) | en place (SCRUM-18) |
| `image-scan` | base de vulnérabilités de Trivy (`~/.cache/trivy/db`, une entrée par jour) | en place (SCRUM-30) |

## Construction de l'image (`build-image`, SCRUM-18)

`build-image` construit `vampi/Dockerfile` avec `docker/build-push-action` (`push: false`) et exporte l'image en archive tar (`outputs: type=docker,dest=...`), envoyée avec `actions/upload-artifact` sous le nom `vampi-image` (conservée 3 jours). L'image est taguée `vampi:<sha du commit>` : `image-scan` (SCRUM-30) et `publish` rechargent cette archive avec `docker load` et ne reconstruisent jamais l'image. Les attestations de provenance et de SBOM de BuildKit sont désactivées (`provenance: false`, `sbom: false`) : elles sont produites par SCRUM-31 et SCRUM-32, et l'export `docker` ne peut pas les transporter. Deux labels OCI (`org.opencontainers.image.source` et `org.opencontainers.image.revision`) sont posés au build, car `publish` ne reconstruit pas l'image : le premier rattache le paquet GHCR au dépôt.

Le cache `max` figerait la couche `apk upgrade` à la date du premier build (voir SECURITY.md, mécanisme 9) : les paquets Alpine seraient périmés au moment du scan. L'étape finale du Dockerfile est donc nommée `runtime` et exclue du cache (`no-cache-filters: runtime`), alors que l'étape `builder` (`pip install`) reste en cache.

## Publication de l'image (`publish`, SCRUM-18)

`publish` ne tourne que sur un push vers `main` du dépôt de travail, après le job `ci`. Il télécharge l'artefact `vampi-image`, charge l'image (`docker load`), se connecte à `ghcr.io` avec le `GITHUB_TOKEN` (`packages: write`, aucun autre secret) puis pousse deux tags : `ghcr.io/<propriétaire>/<dépôt>:<sha du commit>` et `:latest`. Le nom est mis en minuscules, comme l'exige le registre.

Le digest (`sha256:...`) est lu après le push et exposé en sortie du job (`image` et `digest`). `sbom` et `sign` (SCRUM-31, SCRUM-32) désignent l'image par `image@digest`, jamais par un tag : un tag peut être déplacé, un digest identifie un contenu précis. `latest` est donc une commodité, pas une référence de confiance.

## SBOM (`sbom`, SCRUM-31)

`sbom` tourne après `publish` et décrit l'image **telle qu'elle est dans le registre**, désignée par `image@digest` (sorties de `publish`), et non une copie locale.

- **Outils** : Syft 1.57.2 et cosign 3.1.6, installés en binaires dont le SHA-256 est écrit dans le workflow (même méthode que Trivy et Gitleaks) ; aucune action tierce supplémentaire.
- **Format** : CycloneDX JSON (`reports/sbom-<12 premiers caractères du commit>.cdx.json`), environ 65 composants hors fichiers (paquets Alpine, bibliothèques Python, application), publié dans l'artefact `sbom`. L'artefact est envoyé avant l'attestation : le SBOM est conservé même si la signature échoue.
- **Attestation** : `cosign attest --yes --type cyclonedx` attache le SBOM à l'image dans GHCR, comme référent OCI lié au digest, signé sans clé avec le jeton OIDC du workflow (d'où `id-token: write`). Le SBOM est ainsi retrouvable et vérifiable avec `cosign verify-attestation`, sans fichier à part.
- **Permissions** : `packages: write` (pousser l'attestation) et `id-token: write` (signature sans clé). Pas de `contents`, le job ne lit pas le dépôt.
- **Résumé du job** : image, digest, nombre de composants.

## Analyse statique (`sast`, SCRUM-26)

`sast` analyse `vampi/` avec Semgrep 1.189.0 (version épinglée) et les jeux de règles `p/python` et `p/security-audit`.

- **Une seule passe** : Semgrep écrit un rapport SARIF avec toutes les gravités, puis le job compte les constats dans ce rapport et échoue s'il y a au moins un `ERROR`. Le résumé du job affiche les mêmes compteurs que le gate.
- **Où lire la gravité** : Semgrep ne remplit pas `results[].level`. La gravité est dans la règle (`rules[].defaultConfiguration.level`) : `error`, `warning` ou `note` (`INFO`). Le job relie donc chaque constat à sa règle. Un constat dont la règle est introuvable compte comme `ERROR`, pour ne jamais passer inaperçu.
- **Erreur de l'outil** : sans `--error`, Semgrep sort en 0 même s'il trouve des failles. Tout autre code de sortie, ou l'absence de rapport, fait échouer le job.
- **Exceptions** : un constat marqué `# nosemgrep: <règle>` dans le code n'est pas compté ; un fichier listé dans `.semgrepignore` n'est pas analysé.
- **Limites** : voir [SECURITY.md](../SECURITY.md), mécanisme 14 (injection SQL de VAmPI non détectée, règles non épinglées).

## Scan de l'image (`image-scan`, SCRUM-30)

`image-scan` ne reconstruit pas l'image : il télécharge l'artefact `vampi-image`, qui est exactement l'image que `publish` poussera. Il n'extrait que `.trivyignore` du dépôt (`contents: read`).

- **Outil** : Trivy 0.77.0, binaire téléchargé depuis la release officielle et vérifié par son SHA-256 (même méthode que Gitleaks dans `secrets`). Aucune action tierce n'est utilisée pour lancer le scan.
- **Deux passages sur la même image** : un rapport complet, puis le blocage. Le rapport (`trivy image --input --scanners vuln --ignorefile .trivyignore`, format JSON) contient toutes les gravités, y compris les failles sans correctif, comme l'exige SCRUM-19 ; il ne fait jamais échouer le job. Le rapport en table (`trivy convert`) et les métriques (SCRUM-28) en sont tirés. Le blocage est un second `trivy image` avec `--severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 --skip-db-update` : même image, même base de vulnérabilités (pas de nouveau téléchargement). `trivy convert` ne sait pas filtrer sur `--ignore-unfixed`, d'où ce second passage.
- **Rapports horodatés** : `reports/trivy-image-<date UTC>.txt` (table) et `.json`, publiés dans l'artefact `image-scan-report` même quand le blocage échoue ; le résumé du job affiche le nombre de CVE par gravité.
- **Seuil de blocage** : `--severity CRITICAL,HIGH --exit-code 1`, avec `--ignore-unfixed` : seules les failles **qui ont un correctif** bloquent. Une faille sans correctif ne peut pas être corrigée par l'équipe ; elle reste visible dans le rapport. Ce seuil est celui défini dans SCRUM-19 (SECURITY.md, « Stratégie de seuils »).
- **`.trivyignore`** : chaque entrée indique l'identifiant exact, la raison, l'auteur, la date et une date d'expiration (`exp:`), comme l'exige SCRUM-19. Une entrée expirée est de nouveau signalée. Le fichier contient 5 CVE Werkzeug `MEDIUM` qui ne concernent que Windows (SCRUM-19) et la CVE-2024-34069 (`HIGH`, Werkzeug), acceptée jusqu'au 2027-01-10 car le débogueur est désactivé et que Connexion 2.14.2 interdit de monter Werkzeug (SCRUM-29, dette D4). Le fichier doit exister : `--ignorefile` fait échouer Trivy s'il est absent.
- **Cache** : la base de vulnérabilités (environ 200 Mo compressée) est restaurée puis enregistrée avec `actions/cache/restore` et `actions/cache/save`, et non avec `actions/cache`, car l'enregistrement d'un cache classique est sauté quand le job échoue. Or ce job échoue volontairement sur une faille. Trivy retélécharge de lui-même une base de plus de 24 h.

## Seuils à appliquer par job (SCRUM-19)

La stratégie et sa justification sont dans [SECURITY.md](../SECURITY.md), section « Stratégie de seuils ». Ce tableau donne les options à appliquer dans chaque job. Les jobs eux-mêmes sont modifiés par les tickets indiqués ; le seuil d'`image-scan` est actif depuis SCRUM-30, SCRUM-29 ayant corrigé les dépendances ; ceux de `sast` et `sca` le sont avec SCRUM-26 et SCRUM-27.

| Workflow | Job | Outil | Rapport complet (toutes sévérités, ne fait jamais échouer) | Gate (fait échouer le job) | Ticket |
|---|---|---|---|---|---|
| `sec_ci` | `secrets` | Gitleaks | `gitleaks git . --config gitleaks.toml --redact --report-format sarif --report-path reports/gitleaks-<horodatage>.sarif` | même commande : échec si au moins un secret (code de sortie non nul, `--exit-code`) | SCRUM-25 (en place) |
| `sec_ci` | `sast` | Semgrep | `semgrep scan --config p/python --config p/security-audit --metrics off --sarif --output reports/semgrep-<horodatage>.sarif vampi/` | même rapport : échec si au moins un constat dont la règle est `error`, ou si Semgrep échoue | SCRUM-26 (en place) |
| `sec_ci` | `sca` | Trivy | `trivy fs --scanners vuln --ignorefile .trivyignore --format json --output reports/trivy-sca-<horodatage>.json vampi` | `trivy fs --scanners vuln --ignorefile .trivyignore --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 --skip-db-update vampi` | SCRUM-27 |
| `sec_ci` | `image-scan` | Trivy | `trivy image --input <archive de l'image> --scanners vuln --ignorefile .trivyignore --format json --output reports/trivy-image-<horodatage>.json` | `trivy image --input <archive de l'image> --scanners vuln --ignorefile .trivyignore --severity CRITICAL,HIGH --ignore-unfixed --exit-code 1 --skip-db-update` | SCRUM-30 |
| `sec_cd` | `sign` | Cosign | - | `cosign sign --yes <image>@<digest>` : échec si la signature échoue | SCRUM-32 |
| `sec_cd` | `verify` | Cosign | - | `cosign verify <image>@<digest> --certificate-identity https://github.com/RidwanTECH3/safeops/.github/workflows/sec_cd.yml@refs/heads/main --certificate-oidc-issuer https://token.actions.githubusercontent.com` | SCRUM-32 |

Règles communes :
- **Deux passes** pour Trivy : `--severity` filtre aussi le rapport. Une seule passe avec le seuil ferait disparaître `MEDIUM` et `LOW` des rapports, alors qu'ils doivent rester visibles. La passe « rapport » tourne d'abord, sans seuil ; la passe « gate » réutilise la base de vulnérabilités déjà téléchargée (`--skip-db-update`).
- **Le rapport est conservé même si le gate échoue** : étape d'envoi du rapport avec `if: always()`.
- **Interdit sur une étape de gate** : `continue-on-error: true`, `|| true`, ou un code de sortie forcé à 0.
- **Exceptions** : uniquement dans les fichiers prévus (`gitleaks.toml`, `.semgrepignore`, `.trivyignore`), jamais par une option qui élargit un filtre. `.trivyignore` est à la racine : `--ignorefile .trivyignore` le désigne explicitement, quel que soit le dossier de travail. `gitleaks.toml` n'est lu que s'il est passé avec `--config` (ou la variable `GITLEAKS_CONFIG`) : sans cela, Gitleaks ne charge automatiquement qu'un fichier nommé `.gitleaks.toml`.
- **Semgrep `--metrics=off`** : évite d'envoyer des métriques d'utilisation au service Semgrep ; ne pas utiliser `--config auto`, qui en a besoin.
- **Scan d'image en CD** : `sec_cd` ne refait pas de scan ; il publie l'archive déjà scannée par `image-scan` dans la même exécution (job `ci`).

## Objectif de durée : moins de 10 minutes

L'objectif porte sur une exécution complète de `sec_cd` sur `main`, la plus longue, car elle inclut `sec_ci`. Le chemin le plus long est `build-image` → `image-scan` → `publish` → `sign` → `verify` → `reports` ; les jobs `secrets`, `sast` et `sca` tournent en parallèle de `build-image` et ne l'allongent pas.

Mesure, une fois les jobs implémentés :
- durée totale d'une exécution (affichée aussi dans l'onglet Actions) :
  ```sh
  gh run list --workflow sec_cd.yml --limit 5 --json databaseId,createdAt,updatedAt,conclusion
  ```
- durée de chaque job, pour trouver celui qui ralentit le chemin le plus long :
  ```sh
  gh run view <id> --json jobs --jq '.jobs[] | "\(.name) \(.startedAt) \(.completedAt)"'
  ```
- mesurer plusieurs exécutions, avec et sans cache, et retenir la plus lente : c'est elle qui doit rester sous 10 minutes.

Les `timeout-minutes` sont des plafonds de sécurité par job, pas la cible de durée.

## Points ouverts

- **Blocage d'`image-scan`** : depuis SCRUM-29 (PyJWT 2.15.1, Flask 2.2.5), l'image n'a plus de faille `CRITICAL` ni `HIGH` bloquante. Si le job échoue, c'est qu'une nouvelle faille corrigeable est apparue (base de vulnérabilités mise à jour) ou qu'une exception de `.trivyignore` a expiré.
- **SBOM en asset de release** : `sbom` publie le SBOM dans un artefact et l'attache à l'image, mais pas à une release GitHub : `sec_cd` tourne sur un push vers `main`, où aucune release n'existe encore. Pour `v1.0-automation`, le fichier de l'artefact `sbom` sera joint à la release au moment de sa création (`gh release upload`, étape de la checklist de livraison de SCRUM-33).
- **Premier test réel de `publish`** : le job ne se déclenche que sur un push vers `main` du dépôt de travail. La logique du push et de l'extraction du digest a été testée contre un registre local, mais la connexion à GHCR ne sera exercée qu'au premier merge dans `main`.
- **Rapports** : `sec_ci` et `sec_cd` ont chacun leur job `reports`, car `sec_ci` tourne seul sur les PR. Sur `main`, `sec_cd` exécute donc les deux ; SCRUM-28 devra éviter les doublons.
- **Attestation de provenance (SCRUM-32)** : deux options. Les attestations d'artefacts GitHub (`attestations: write`) étaient écartées tant que le dépôt était privé (GitHub Enterprise Cloud requis) ; il est public depuis le 11/12/2026, donc leur disponibilité est à revérifier dans SCRUM-32. L'alternative est une attestation Sigstore poussée dans le registre à côté de l'image, sans `attestations: write`.
- **Signature sans clé** : elle enregistre le certificat de signature (nom du dépôt et du workflow) dans le journal de transparence public de Sigstore. Le dépôt étant public, ces informations sont déjà visibles.
- **Minutes Actions** : chaque push sur `main` fait tourner les workflows sur les deux dépôts. Les runners standards de GitHub sont gratuits pour un dépôt public, donc pour le dépôt de travail ; la consommation du dépôt Epitech dépend de l'offre de l'organisation.

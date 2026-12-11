# Guide de contribution - SafeOps

Ce document définit comment l'équipe travaille sur ce dépôt. Toute contribution doit respecter ces règles : elles garantissent que seul du code relu et vérifié atteint `main`.

## Équipe

- Ridwan Abdoulkader Houmed
- Adrien Sudja
- Louka Moisson

Suivi des tâches : tableau Jira **SAFEOPS** (clé `SCRUM`).

## Dépôts

| Dépôt | Rôle | Accès de l'équipe |
|---|---|---|
| [`RidwanTECH3/safeops`](https://github.com/RidwanTECH3/safeops) (public) | Dépôt de travail : branches, Pull Requests, revues | Lecture et écriture |
| `EpitechBachelorPromo2027/B-DEV-500-REN-5-1-safeops-2` | Dépôt de rendu, recopié automatiquement depuis le dépôt de travail par le workflow `mirror.yml` (voir [SECURITY.md](SECURITY.md), mécanisme 13) | **Lecture seule** : ne jamais y pousser ni y merger |

Nouveau clone :

```sh
git clone https://github.com/RidwanTECH3/safeops.git
```

Clone existant du dépôt Epitech : renommer l'ancien remote et faire pointer `origin` vers le dépôt de travail, pour que les commandes de ce guide (`git fetch origin`, `git push origin ...`) visent le bon dépôt :

```sh
git remote rename origin epitech
git remote add origin https://github.com/RidwanTECH3/safeops.git
git fetch origin
git branch --set-upstream-to=origin/develop develop
```

## Prérequis

- Git, configuré avec l'adresse email liée à votre compte GitHub (`git config --global user.email`), pour que les commits soient attribués au bon compte
- Python 3.11+ et `pre-commit`
- Docker Desktop (avec Docker Compose v2)

Après chaque clone du dépôt, activez les hooks :

```sh
pre-commit install
```

Si la commande n'est pas reconnue, utilisez selon votre système :
- Windows : `python -m pre_commit install`
- Linux / macOS : `python3 -m pre_commit install`

## Branches

| Branche | Rôle | Qui écrit dedans |
|---|---|---|
| `main` | Version stable et livrée. Reflète l'état du projet à la fin de chaque phase. | Personne directement : uniquement par PR depuis `develop` |
| `develop` | Branche d'intégration de l'équipe | Personne directement : uniquement par PR depuis une branche de tâche |
| `<type>/SCRUM-<n>-<description>` | Une branche par tâche Jira | Le membre assigné à la tâche |

**Nommage des branches de tâche** : `<type>/SCRUM-<numéro>-<description-courte>`

Exemples : `docs/SCRUM-14-security-md`, `feat/SCRUM-20-pre-commit`, `fix/SCRUM-47-secret-key-env`, `ci/SCRUM-17-sec-ci`

Types autorisés : `feat`, `fix`, `docs`, `ci`, `chore`, `refactor`, `test`, `security`.

## Cycle de travail

1. Prendre un ticket Jira et le passer en **En cours**.
2. Créer sa branche depuis `develop` à jour :
   ```sh
   git switch develop
   git pull
   git switch -c feat/SCRUM-20-pre-commit
   ```
3. Faire des commits petits et réguliers (voir la convention ci-dessous).
4. Avant d'ouvrir la PR, se remettre à jour avec `develop` :
   ```sh
   git fetch origin
   git merge origin/develop
   ```
5. Pousser la branche sur le dépôt de travail et y ouvrir une **Pull Request vers `develop`**. Passer le ticket en **En cours de revue**.
6. Après approbation et merge, passer le ticket en **Terminé**. Les branches ne sont jamais supprimées, pour conserver la traçabilité.

## Convention de commits

Format [Conventional Commits](https://www.conventionalcommits.org/), messages en anglais :

```
<type>: <description courte à l'impératif>
```

Exemples :

```
docs: add branch naming rules
feat: add gitleaks pre-commit hook
fix: move JWT secret to environment variable
ci: add trivy dependency scan
```

Règles :
- un commit = un changement logique ;
- pas de message vague (`fix`, `update`, `test2`) ;
- pas de commit de fichiers générés, de secrets ou de fichiers personnels.

## Pull Requests

Chaque PR doit :
- cibler `develop` (sauf les PR de fin de phase : `develop` → `main`) ;
- avoir un titre au format des commits et référencer le ticket (`SCRUM-<n>`) ;
- décrire **ce qui change** et **pourquoi** ;
- être **relue et approuvée par au moins un autre membre** avant le merge ;
- passer tous les contrôles automatiques (hooks et pipelines de sécurité).

Le relecteur vérifie : le respect du périmètre du ticket, l'absence de secret, la lisibilité, et la mise à jour de la documentation si nécessaire.

### Ce que la protection de branche impose

`main` et `develop` sont protégées par un ruleset GitHub, sans exception, même pour l'administrateur (voir [SECURITY.md](SECURITY.md), mécanisme 8) :
- **Pull Request obligatoire** : un push direct est refusé ;
- **1 approbation** d'un autre membre ; un nouveau commit l'annule, il faut alors redemander une relecture ;
- **5 checks verts** : `Secret detection (SCRUM-25)`, `Static analysis (SCRUM-26)`, `Dependency analysis (SCRUM-27)`, `Build image (SCRUM-18)`, `Image scan (SCRUM-30)` ;
- **merge commit uniquement** : bouton « Create a merge commit » ;
- **ni force push, ni suppression** de ces deux branches.

Ne pas renommer un job de `sec_ci.yml` sans faire modifier le ruleset en même temps : les checks sont requis par leur nom exact, et toutes les PR seraient bloquées.

**Fin de phase** : une PR `develop` → `main`, relue par toute l'équipe, puis un tag de version (`v0.1-inspection`, `v0.2-contribution`, `v0.3-collaboration`, `v1.0-automation`).

## Règles de sécurité

- Aucun secret (mot de passe, token, clé) dans le code, la configuration ou l'historique. Utiliser des variables d'environnement et un fichier `.env` non versionné.
- Interdit : `git commit --no-verify`, `git push --force` sur toute branche (GitHub le refuse sur `main` et `develop` ; ailleurs, il fait échouer le miroir), commit direct sur `main` ou `develop`, push ou merge sur le dépôt Epitech (il casse le miroir).
- Un contrôle de sécurité qui échoue ne se contourne pas : on corrige, ou on documente l'exception dans `SECURITY.md` (CVE, risque, justification).
- Un secret commité par erreur est considéré comme compromis : prévenir l'équipe et le révoquer, même s'il a été supprimé ensuite. Le dépôt est public : tout ce qui est poussé est visible immédiatement.
- Si GitHub refuse un push parce qu'il contient un secret (*push protection*), retirer le secret du commit ; ne pas passer outre.

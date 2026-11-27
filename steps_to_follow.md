# steps_to_follow.md — TP DevOps (projet `tp-devops`)

Ce fichier rassemble **toutes les commandes à exécuter** pour les 4 étapes demandées,
au format **Windows `cmd.exe`** (prompt `C:\>`). Les commandes `git` / `gh` / `python`
sont identiques sous Windows, seuls les chemins et les commandes de fichiers diffèrent.

> Symboles : `C:\>` = prompt cmd. Remplace `OWNER`, `REPO`, `mon-app`, `C:\chemin\...`
> par tes valeurs. Les lignes `rem ...` sont des commentaires (ne sont pas exécutées).

---

## 0. Prérequis (une seule fois, sur ton poste Windows)

```cmd
rem Vérifier que les outils sont installés :
git --version
python --version
gh --version
```

Si `gh` (GitHub CLI) n'est pas installé :

```cmd
winget install --id GitHub.cli -e
rem puis fermer / rouvrir cmd
gh auth login
rem Choisir : GitHub.com -> HTTPS -> s'authentifier via navigateur (ou token)
```

Si `python` n'est pas reconnu, installer Python depuis https://python.org
(cocher « Add python.exe to PATH ») puis rouvrir cmd.

---

## 1. Préparer le dépôt GitHub et pousser le code

### 1.a Créer l'environnement local + vérifier que tout passe (recommandé avant de pousser)

```cmd
cd C:\chemin\vers\3eme\Devops\tp-devops

rem Environnement virtuel Python (recommandé) :
python -m venv .venv
.venv\Scripts\activate

rem Installer les dépendances (versions figées) :
python -m pip install --upgrade pip
python -m pip install -r requirements.txt

rem Vérifier localement AVANT de pousser :
python -m flake8 app tests --count --select=E9,F63,F7,F82 --show-source --statistics
python -m pytest -v

rem (optionnel) lancer l'API en local :
python -m uvicorn app.main:app --reload
rem puis ouvrir http://127.0.0.1:8000/docs
```

### 1.b Initialiser git et faire le premier commit

```cmd
cd C:\chemin\vers\3eme\Devops\tp-devops

rem Si pas encore un dépôt git :
git init -b main

rem Identité git (une seule fois ; --global pour tous les dépôts) :
git config user.name "Ton Nom"
git config user.email "ton.email@example.com"

rem Vérifier qu'on n'ajoute pas de fichiers inutiles (.venv, __pycache__, *.db...) :
type .gitignore

git add .
git status
git commit -m "Etat initial + workflow CI"
```

### 1.c Créer le dépôt GitHub et pousser

**Option A — avec GitHub CLI (le plus simple) :**

```cmd
rem Crée le dépôt sur GitHub, ajoute 'origin' et pousse :
gh repo create tp-devops --public --source=. --remote=origin --push
rem (utilise --private pour un dépôt privé)
```

**Option B — créer le dépôt à la main puis pousser :**

```cmd
rem 1. Sur github.com : New repository -> nom tp-devops -> NE PAS ajouter README/license
rem 2. Puis :
git remote add origin https://github.com/OWNER/tp-devops.git
git branch -M main
git push -u origin main
```

### 1.d Commandes utiles ensuite

```cmd
git remote -v
git push                 rem pousser les nouveaux commits
git pull                 rem récupérer les changements distants
git status
git log --oneline
```

> **Ce qui a déjà été fait dans ce TP :** le dépôt local git a été initialisé sur la branche
> `main`, le code corrigé (voir §1.f), `.gitignore` et le workflow CI ajoutés, et des commits
> créés. Il ne reste qu'à pousser vers GitHub avec 1.c (le push n'a pas pu être exécuté ici
> car il faut TON compte GitHub / TES identifiants ; aucun secret n'est stocké dans le dépôt).

### 1.e Points techniques vérifiés

- Chemin du workflow : **`.github\workflows\ci.yml`** (PAS `.github\workflow\`).
- `requirements.txt` : dépendances à versions figées ; `flake8` + `pytest` + `pytest-cov` + `httpx`.
- Base de données : SQLite par défaut (`sqlite:///./local.db`), PostgreSQL si `DATABASE_URL`
  est fournie. `DATABASE_URL` n'est jamais codé en dur ; en CI SQLite est utilisé.
  Sous cmd : `set DATABASE_URL=sqlite:///./test.db`

### 1.f Corrections appliquées au code avant de pousser (le projet ne démarrait pas !)

`app\main.py` était cassé (import impossible + routes mal indentées). Réparé :

- `app\database.py` : `get_session()` remonté au **niveau du module** (c'était imbriqué DANS
  la classe `Produit`) -> `from app.database import get_session` fonctionne.
- `app\main.py` : `en_dict()` sorti de la classe `ProduitIn` (était une méthode) et remis au
  niveau module ; toutes les routes `@app.get/@app.post` sorties du corps de `ProduitIn` et
  dé-indentées ; `ProduitIn` ne contient plus que `nom`, `prix_ht`, `stock`.
- `requirements.txt` : `&#39;` (HTML échappé) -> `'` dans les commentaires.

Résultat local : `8 passed`, flake8 bloquant `0`, couverture ~96 %.

---

## 2. Créer le workflow CI et observer son exécution

### 2.a Le fichier déjà créé

`.github\workflows\ci.yml` contient :

- `on:` `push` sur `main`, `pull_request` sur `main`, et `workflow_dispatch` (bouton manuel).
- job **`test`** : `actions/checkout@v4` -> `actions/setup-python@v5` (Python 3.11, cache pip)
  -> `pip install -r requirements.txt` -> **flake8** (bloquant sur `E9,F63,F7,F82`, rapport
  style non bloquant `--exit-zero`) -> **pytest** `-v --cov=app --cov-report=term-missing
  --cov-report=xml` -> `actions/upload-artifact@v4` (rapport de couverture).
- job **`deploy`** (voir §4).

### 2.b Pousser le workflow et observer

```cmd
cd C:\chemin\vers\3eme\Devops\tp-devops
git add .github\workflows\ci.yml
git commit -m "CI: workflow GitHub Actions (lint + pytest + couverture)"
git push
```

Sur **github.com** : onglet **Actions** -> workflow **CI** -> cliquer sur le run -> voir les
étapes/journaux de chaque job. La pastille verte/rouge apparaît aussi sur l'onglet **Code**,
les **commits** et les **pull requests**.

### 2.c Même chose en ligne de commande (GitHub CLI, Windows cmd)

```cmd
gh run list                         rem lister les runs
gh workflow run CI                  rem déclencher manuellement (workflow_dispatch)
gh run watch                        rem suivre le run en cours en direct
gh run view                         rem résumé du dernier run
gh run view --log                   rem journal complet du dernier run
gh run view --web                   rem ouvrir dans le navigateur
```

---

## 3. Casser volontairement un test, lire le journal, corriger

> **Ordre recommandé :** faire ce test AVANT de protéger `main` (§4), ou le pousser sur une
> **branche** — une fois `main` protégé, impossible de pousser du rouge directement sur `main`.

### 3.a (déjà fait dans ce TP en local + historique git)

Une façon simple de casser un test : modifier la règle métier `TAUX_TVA`.
Dans `app\calculs.py`, remplacer `TAUX_TVA = 0.19` par `TAUX_TVA = 0.20`, puis lancer :

```cmd
python -m pytest -v
```

Résultat observé : **3 failed, 5 passed** —
`tests\test_calculs.py::test_tva_sur_100_dinars` (`assert 20.0 == 19.0`),
`tests\test_calculs.py::test_prix_ttc` (`assert 240.0 == 238.0`),
`tests\test_api.py::test_creer_puis_lire_un_produit` (`assert 60.0 == 59.5`).
Corriger en remettant `TAUX_TVA = 0.19`, relancer `python -m pytest -q` -> **8 passed**.

Dans ce dépôt, l'historique contient déjà la démonstration (voir `git log --oneline`) :

```text
e47d7c2 Correction : retour TAUX_TVA a 0.19 (8 tests OK, CI verte)
9f960e8 TEST CASSE VOLONTAIREMENT : TAUX_TVA 0.19 -> 0.20 (CI doit echouer)
0cf6b92 Etat initial + corrections app + workflow CI
```

### 3.b La même chose SUR GitHub (CI rouge -> lecture du journal -> CI verte)

```cmd
cd C:\chemin\vers\3eme\Devops\tp-devops

rem Travailler sur une branche dédiée (recommandé une fois main protégé) :
git checkout -b test/casser-volontairement

rem Éditer le test OU le code. Exemple « casser un test » sans toucher au code :
notepad tests\test_calculs.py
rem   -> changer  assert calculer_tva(100) == 19.0   en   assert calculer_tva(100) == 20.0
rem   (ou casser le code : dans app\calculs.py, TAUX_TVA = 0.19 -> 0.20)

git add -A
git commit -m "TEST CASSE VOLONTAIREMENT"
git push -u origin test/casser-volontairement
```

Observer le run rouge (Actions tab, ou) :

```cmd
gh run list
gh run view --log-failed          rem <-- afficher UNIQUEMENT les journaux des étapes en échec
gh run view --log                 rem journal complet
```

Le journal CI (même contenu qu'en local) montre la section `FAILURES`, le `assert ... == ...`
et la ligne `tests\...:NN: AssertionError`, + le résumé `X failed, Y passed`. **Lire le
journal d'abord** pour comprendre POURQUOI ça échoue, puis corriger.

### 3.c Corriger et rendre la CI verte

```cmd
notepad tests\test_calculs.py    rem (ou app\calculs.py) -> remettre la bonne valeur
rem relancer en local d'abord :
python -m pytest -q
git add -A
git commit -m "Correction : test/code retabli -> CI verte"
git push
gh run watch                      rem vérifier que le run redevient vert
```

Sur une branche, ouvrir ensuite une **pull request** vers `main` (`gh pr create` ou bouton
sur GitHub) : la CI se relance sur la PR, et elle doit être verte pour pouvoir merger
(surtout une fois la protection §4 active).

```cmd
gh pr create --fill --base main --head test/casser-volontairement
gh pr checks
```

---

## 4. Ajouter un déploiement conditionnel + protéger la branche `main`

### 4.a Déploiement conditionnel (déjà dans `.github\workflows\ci.yml`, job `deploy`)

```yaml
deploy:
  name: Déploiement conditionnel (production)
  needs: test                                              # 1) seulement si 'test' a réussi
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'   # 2) seulement sur main, push
  runs-on: ubuntu-latest
  environment:
    name: production                                       # 3) protections de l'environnement
    # url: https://mon-app.example.com
  steps:
    - uses: actions/checkout@v4
    - name: Déployer
      env:
        APP_VERSION: ${{ github.sha }}
        # DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}        # secrets JAMAIS dans le dépôt
      run: |
        echo "Déploiement de la version $APP_VERSION sur production..."
        echo "TODO : remplacer par la commande de déploiement réelle"
```

**Pourquoi c'est conditionnel :**
- `needs: test` -> le job ne démarre que si les tests/lint sont verts.
- `if: github.event_name == 'push' && github.ref == 'refs/heads/main'` -> pas de déploiement
  sur les branches, ni sur les `pull_request`, ni depuis une PR venant d'un fork.
- `environment: production` -> les protections de l'environnement s'appliquent (voir 4.c).

**À adapter :** remplacer l'étape `Déployer` par ta commande réelle (`docker push` + `ssh`,
`kubectl apply`, `rsync`, `scp`, `gh release create`, publication PyPI, déploiement Vercel/
Netlify/Azure...). Mettre les identifiants dans **Settings > Secrets and variables > Actions**
ou dans l'environnement `production`, et les lire via `${{ secrets.XXX }}`.

Pousser le workflow :

```cmd
git add .github\workflows\ci.yml
git commit -m "CI: deploiement conditionnel (needs + if main + environment production)"
git push
```

### 4.b Protéger la branche `main` (GUI, sur github.com)

Settings (dépôt) -> **Branches** -> **Add branch ruleset** (ou *Add rule*) pour `main` :

- ☑ **Require a pull request before merging** ; *Require approvals* = 1 ;
  *Dismiss stale pull request approvals when new commits are pushed*.
- ☑ **Require status checks to pass before merging** ; *Require branches to be up to date* ;
  ajouter le check **`Lint + tests (pytest)`** (nom du job CI).
- ☑ **Require conversation resolution before merging**.
- ☑ **Do not allow bypassing the above settings** (`enforce_admins`).
- ☑ **Block force pushes** ; ☑ **Restrict deletions**.
- (option) *Require linear history*.

Il faut qu'au moins un run de la CI ait déjà tourné une fois pour que le check
`Lint + tests (pytest)` apparaisse dans la liste à cocher.

### 4.c Même chose en ligne de commande (GitHub CLI + fichier JSON, Windows cmd)

Un fichier `.github\branch-protection.main.json` est fourni dans le dépôt. Sous `cmd.exe`,
utiliser `--input` (évite les problèmes de guillemets) :

```cmd
rem Remplacer OWNER et REPO :
gh api repos/OWNER/REPO/branches/main/protection -X PUT -H "Accept: application/vnd.github+json" --input .github\branch-protection.main.json

rem Vérifier :
gh api repos/OWNER/REPO/branches/main/protection
```

Contenu appliqué : `required_status_checks` (strict + check `Lint + tests (pytest)`),
`enforce_admins=true`, `required_pull_request_reviews` (1 approbation + dismiss stale +
conversation résolue), `allow_force_pushes=false`, `allow_deletions=false`, `restrictions=null`.
(Le contexte du check réel est `Lint + tests (pytest)`, pas `CI / Lint + tests (pytest)`.)

### 4.d Protéger l'environnement `production` (pour le déploiement conditionnel)

Settings -> **Environments** -> `production` (le créer si besoin) :

- **Required reviewers** : ajouter 1+ personne -> le déploiement **attend une approbation
  manuelle** avant de s'exécuter.
- **Deployment branches and tags** -> *Selected branches* -> `main` only.
- **Environment secrets** : `DEPLOY_TOKEN`, etc. (non accessibles hors de cet environnement).

```cmd
rem (option avancée via API : protection règles d'environnement)
gh api repos/OWNER/REPO/environments/production -X PUT --input environnement-production.json
```

Résultat final : on ne peut merger sur `main` que via PR verte + 1 review ; le déploiement
ne se déclenche **que** sur push `main` après tests OK, et nécessite une **approbation** sur
l'environnement `production`.

---

## 5. Récapitulatif des commandes cmd (Windows) essentielles

```cmd
rem --- git ---
git init -b main
git add .
git commit -m "message"
git push -u origin main
git push
git pull
git checkout -b nom-branche
git checkout main
git merge nom-branche
git log --oneline
git status

rem --- GitHub CLI ---
gh auth login
gh repo create tp-devops --public --source=. --remote=origin --push
gh run list
gh run watch
gh run view --log-failed
gh run view --log
gh workflow run CI
gh pr create --fill
gh pr checks
gh api repos/OWNER/REPO/branches/main/protection -X PUT -H "Accept: application/vnd.github+json" --input .github\branch-protection.main.json

rem --- Python / tests (dans .venv activé) ---
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
python -m pytest -v
python -m pytest -q --cov=app --cov-report=term-missing
python -m flake8 app tests --count --select=E9,F63,F7,F82
python -m uvicorn app.main:app --reload
```

## 6. Correspondance Windows cmd <-> (ce qui a été exécuté ici)

Les commandes ci-dessus ont été validées dans ce TP (git, pytest, flake8, pytest-cov,
génération du workflow, git commit). La création du dépôt distant + `git push` + les runs
GitHub Actions + la protection de branche API nécessitent **TON compte GitHub et TES
identifiants** sur ton poste Windows : elles sont données prêtes à copier-coller ci-dessus
(§1.c, §2.b, §4). Aucun token/secret n'est écrit dans le dépôt.

# Évaluation de demandes de prêt : architecture hexagonale avec Django

![CI](https://github.com/ZakariabenMohamed/django-hexagonal-loan-service/actions/workflows/ci.yml/badge.svg)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.2%20LTS-092E20?logo=django&logoColor=white)
![Architecture](https://img.shields.io/badge/architecture-hexagonale%20%2F%20Clean-1E3A8A)
![import-linter](https://img.shields.io/badge/import--linter-3%20contrats-059669)
![Docker](https://img.shields.io/badge/Docker-pr%C3%AAt-2496ED?logo=docker&logoColor=white)

Prototype d'un service d'évaluation de demandes de prêt dont les **règles métier vivent dans un cœur Python pur**,
indépendant de Django. Django, la base de données et le service de scoring sont des **adaptateurs** qui se branchent
sur des **ports** définis par le cœur.

> Projet 13 du module *AI Engineering & Software Architecture* : *Hexagonal (Ports & Adapters) & Clean Architecture
> in Enterprise Django Systems*. Groupe G8, BIS2, ISG Tunis.

## Sommaire

1. [Ce que démontre le projet](#ce-que-démontre-le-projet)
2. [Architecture](#architecture)
3. [Règles métier](#règles-métier)
4. [Démarrage rapide](#démarrage-rapide)
5. [Vérifications et tests](#vérifications-et-tests)
6. [Démonstrations](#démonstrations)
7. [API JSON](#api-json)
8. [Configuration](#configuration)
9. [Résultats mesurés](#résultats-mesurés)
10. [Limites connues et perspectives](#limites-connues-et-perspectives)
11. [Références](#références)

## Ce que démontre le projet

| Objectif | Preuve dans le dépôt |
|---|---|
| Le métier ne dépend d'aucun framework | `lint-imports` : le contrat *Core must not depend on Django* est respecté |
| Les dépendances pointent vers l'intérieur | contrat *Layered architecture* : `loans` → `loan_adapters` → `application` → `domain` |
| Des tests rapides, sans base de données ni Django | `tests/core/` : 83 tests ; `scripts/check_core_speed.py` exige au moins 50 tests en moins de 0,2 s et vérifie que `django` n'est jamais importé |
| Des adaptateurs interchangeables | `tests/adapters/` et `tests/scenarios/` : les mêmes tests passent contre un dépôt en mémoire **et** contre Django ORM |
| Plusieurs portes d'entrée, une seule logique | interface web, API JSON et commande CLI appellent le même cas d'usage |
| Un assistant encadré par des règles déterministes | `validate_memo` écarte un brouillon contradictoire (assistant **simulé**) |
| Une panne externe maîtrisée | scoring indisponible → décision « À examiner », jamais d'acceptation automatique |

## Architecture

```mermaid
flowchart LR
  subgraph IN["Adaptateurs primaires (ils pilotent le cœur)"]
    W["Interface web<br/>loans/views.py"]
    A["API JSON<br/>loans/api.py"]
    C["Commande CLI<br/>evaluate_loan"]
  end
  subgraph CORE["Cœur Python pur : loan_core"]
    UC["Cas d'usage<br/>SubmitLoanApplication"]
    D["Domaine<br/>règles, modèles, validation du mémo"]
    P{{"Ports<br/>dépôt, scoring, mémo, horloge"}}
  end
  subgraph OUT["Adaptateurs secondaires (pilotés par le cœur)"]
    R1["DjangoLoanRepository"]
    R2["InMemoryLoanRepository"]
    S["SimulatedCreditBureau"]
    M["RuleBasedMemoWriter"]
    K["SystemClock"]
  end
  W --> UC
  A --> UC
  C --> UC
  UC --> D
  UC --> P
  R1 -. implémente .-> P
  R2 -. implémente .-> P
  S -. implémente .-> P
  M -. implémente .-> P
  K -. implémente .-> P
```

Les quatre ports du cœur sont `LoanRepositoryPort`, `ScoringEnginePort`, `CreditMemoPort` et `ClockPort`
(des `typing.Protocol`). Le fichier `loans/composition.py` est la *composition root* : c'est le seul endroit
qui choisit quels adaptateurs brancher.

### Structure du dépôt

```
loan_core/                  CŒUR : Python pur, aucun import django
  domain/                   entités, objets-valeurs, règles, validation du mémo
  application/              ports, cas d'usage, erreurs applicatives
loan_adapters/              adaptateurs purs : mémoire, scoring simulé, mémo simulé, horloge
loans/                      app Django : modèle ORM, dépôt Django, vues, API, commande CLI, composition root
config/                     réglages et URLs Django
tests/                      core/ · adapters/ · scenarios/ · web/ · architecture/
scripts/                    benchmark.py · demo_violation.py · check_core_speed.py
docs/                       ARCHITECTURE.md · RESULTATS.md · screenshots/
.importlinter               contrats d'architecture
```

Schémas détaillés : [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Règles métier

La mensualité est calculée à annuités constantes, avec un taux annuel fixe de 9 % (paramétrable dans `LoanPolicy`).

| Condition | Décision |
|---|---|
| Mensualité > 40 % du revenu, **ou** score < 500 | **Refusé** |
| Score de 500 à 649, **ou** endettement de 33 % à 40 %, **ou** score indisponible | **À examiner** |
| Tous les autres cas | **Accepté** |

Bornes de validation : montant ≤ 500 000 TND, durée de 6 à 84 mois, revenu mensuel > 0.

> **Le score de crédit est simulé** (`SimulatedCreditBureau` : calcul déterministe à partir de la référence client).
> Aucune vraie centrale de crédit n'est appelée. Les noms et références de démonstration sont fictifs.

## Démarrage rapide

### Avec Docker (recommandé)

Prérequis : Docker Desktop démarré.

```bat
docker-check.bat                                          :: toutes les vérifications dans Docker
docker compose up --build                                 :: lance le site sur http://localhost:8000/
docker compose run --rm web python manage.py seed_demo    :: 6 demandes d'exemple (une seule fois)
docker compose down                                       :: arrêt (la base est conservée dans un volume)
```

### Sans Docker (Windows, invite de commandes)

Prérequis : Python 3.12 ou 3.13. Aucune base de données à installer : SQLite est intégrée.

```bat
cd <dossier-du-projet>
py -3.13 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_demo
python manage.py runserver
```

Ouvrir ensuite <http://127.0.0.1:8000/>. En PowerShell, activer l'environnement avec `.venv\Scripts\Activate.ps1`.

## Vérifications et tests

```bat
lint-imports                          :: 3 contrats d'architecture attendus : KEPT
pytest                                :: 152 tests
python scripts\check_core_speed.py    :: cœur : 50+ tests, moins de 0,2 s, sans Django
check.bat                             :: tout ce qui précède, plus python manage.py check
```

La limite de vitesse du cœur est de 0,2 s par défaut. Sur un ordinateur plus lent, elle s'assouplit avec une variable
d'environnement, sans modifier le code :

```bat
set CORE_MAX_SECONDS=0.5
docker-check.bat
```

Sous PowerShell : `$env:CORE_MAX_SECONDS="0.5"`. L'intégration continue (GitHub Actions) lance `manage.py check`,
`lint-imports`, `pytest` et la garde de vitesse, avec une limite à 0,5 s sur les serveurs partagés.

## Démonstrations

```bat
python scripts\demo_violation.py     :: ajoute « import django » au domaine : import-linter échoue, puis le script nettoie
python scripts\benchmark.py 500      :: même cœur, dépôt en mémoire contre Django ORM
pytest tests\core -p no:django       :: tests du métier, sans base de données et sans charger Django
python manage.py evaluate_loan --name Test --reference CLI-5 --amount 20000 --months 60 --income 2000
```

Simuler une panne du scoring ou un assistant fautif (Docker) :

```bat
docker compose run --rm --service-ports -e LOANS_CREDIT_SCORE_PROVIDER=unavailable web
docker compose run --rm --service-ports -e LOANS_MEMO_PROVIDER=faulty web
```

## API JSON

| Méthode | URL | Rôle | Codes |
|---|---|---|---|
| POST | `/api/applications/` | Évaluer et enregistrer une demande | 201, 400 |
| GET | `/api/applications/` | Lister les demandes récentes | 200 |
| GET | `/api/applications/<id>/` | Détail d'une demande | 200, 404 |

```bat
curl -X POST http://127.0.0.1:8000/api/applications/ -H "Content-Type: application/json" ^
  -d "{\"applicant_name\":\"Test API\",\"applicant_reference\":\"CLI-9\",\"amount\":15000,\"duration_months\":36,\"monthly_income\":2500}"
```

L'endpoint POST est exempté de CSRF car c'est une API de démonstration sans authentification. Une API réelle
utiliserait un jeton, par exemple JWT.

## Configuration

| Variable d'environnement | Rôle | Défaut |
|---|---|---|
| `LOANS_CREDIT_SCORE_PROVIDER` | `simulated`, `unavailable` (panne simulée) ou `fixed:700` | `simulated` |
| `LOANS_MEMO_PROVIDER` | `rule_based`, `faulty` (hallucination simulée, écartée par la validation) ou `unavailable` | `rule_based` |
| `DJANGO_SECRET_KEY` | clé secrète, à définir hors développement | clé de développement non sécurisée |
| `DJANGO_DEBUG` | `1` ou `0` | `1` |
| `DJANGO_ALLOWED_HOSTS` | hôtes autorisés, séparés par des virgules | `localhost,127.0.0.1,testserver` |
| `DJANGO_DB_NAME` | chemin du fichier SQLite | `db.sqlite3` |
| `CORE_MAX_SECONDS` | limite de la garde de vitesse du cœur | `0.2` |

## Résultats mesurés

Mesures réalisées dans Docker sur la machine de référence. Elles **dépendent de la machine** : relancez-les et citez
vos propres valeurs. Les conditions détaillées figurent dans [`docs/RESULTATS.md`](docs/RESULTATS.md).

| Mesure | Résultat |
|---|---|
| Tests du cœur | 83 tests en 0,1 s (limite 0,2 s), Django non importé |
| Suite complète | 152 tests réussis |
| Contrats import-linter | 3 respectés, 0 violé |
| 500 demandes évaluées | 6,7 ms avec le dépôt en mémoire, 297,6 ms avec Django ORM (rapport ×44,2) |
| 13 scénarios | 0,15 s avec un faux dépôt, 0,26 s avec ORM et SQLite (rapport ×1,7) |

Sur un second ordinateur plus lent, le cœur met 0,25 s : la limite se règle alors avec `CORE_MAX_SECONDS`.

Les captures d'écran de la démonstration (interface, tests, contrôle d'architecture, panne du scoring, benchmark,
CI) sont dans [`docs/screenshots/`](docs/screenshots/).

## Limites connues et perspectives

**Limites**

- Scoring **simulé** et assistant de mémo **simulé** : aucun vrai service externe ni vrai modèle de langage.
- Le patron *Unit of Work* est présenté en théorie uniquement, il n'est pas implémenté.
- Pas d'authentification ni de rôles.
- Taux d'intérêt fixe unique, sans barème par profil.
- L'architecture hexagonale ajoute des fichiers et de l'abstraction : elle est surdimensionnée pour un simple CRUD
  et utile quand le métier est riche et durable.

**Perspectives**

- Brancher un vrai bureau de crédit derrière le même port de scoring.
- Implémenter *Unit of Work* pour regrouper plusieurs écritures dans une transaction.
- Ajouter une authentification par jeton à l'API.

## Références

- Alistair Cockburn, *Hexagonal architecture* (2005) : <https://alistair.cockburn.us/hexagonal-architecture/>
- Robert C. Martin, *The Clean Architecture* (2012) : <https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html>
- Harry Percival et Bob Gregory, *Architecture Patterns with Python* (2020) : <https://www.cosmicpython.com/>
- Martin Fowler, *Patterns of Enterprise Application Architecture* (2002)
- Documentation Django : <https://docs.djangoproject.com/en/5.2/>
- Documentation import-linter : <https://import-linter.readthedocs.io/>
- Documentation pytest-django : <https://pytest-django.readthedocs.io/>
- Python, `typing.Protocol` : <https://docs.python.org/3/library/typing.html#typing.Protocol>

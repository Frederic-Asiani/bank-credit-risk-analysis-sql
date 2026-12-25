![Credit risk analytics — Freddy Asiani](docs/banner.svg)

# Risque de crédit & portefeuille

**Comment quantifier les encours à risque et tester la sensibilité des pertes attendues à une hypothèse de défaut ?**

[Portfolio Studio 2027](https://frederic-asiani.github.io/index.html) · [Laboratoire SQL interactif](https://frederic-asiani.github.io/projets/02-risque-credit/) · [Code SQL](analyses.sql) · [Résultats](resultats_valides.json) · [Profil GitHub](https://github.com/Frederic-Asiani) · [Travaux sélectionnés](https://frederic-asiani.github.io/index.html#selection)

> Étude de démonstration : toutes les données et tous les résultats ci-dessous sont synthétiques, sans affiliation à une institution réelle.

| 290 | 12,93 % | 5,29 M$ |
| :---: | :---: | :---: |
| prêts fictifs | ratio NPL pédagogique | encours simulés |

## Résultat et décision

Un retard d'au moins 90 jours définit ici le proxy NPL : 684 331,10 USD sur 5 292 002,44 USD d'encours. La hausse hypothétique de 30 % de la PD augmente la perte attendue simplifiée de 54 925,42 USD ; ce n'est pas un modèle IFRS 9 validé.

## Approche analytique

CASE WHEN, CTE, agrégations conditionnelles, cohortes, simulation PD/LGD.

- [Schéma relationnel](schema.sql) : grain et intégrité des tables.
- [Requêtes SQL](analyses.sql) : 6 analyses métier exécutées.
- [Résultats calculés](resultats_valides.json) : éléments contrôlables et reproductibles.
- [Données CSV](data/) et [base SQLite](banque_demo.sqlite) : réutilisation pédagogique.

## Reproduire

```bash
git clone https://github.com/Frederic-Asiani/bank-credit-risk-analysis-sql.git
cd bank-credit-risk-analysis-sql
sqlite3 banque_demo.sqlite < analyses.sql
```

## English summary

Loan portfolio quality, arrears, vintage analysis and simplified stress testing. This is a reproducible educational case built with synthetic data. Results are not claims about actual client performance. 6 queries, schema, CSV exports and computed results are included.

<details><summary>Documentation technique d'origine / Original technical notes</summary>

# Risque de crédit et qualité du portefeuille

**Cas pratique SQL réalisé, exécuté et validé sur SQLite 3 (données entièrement synthétiques).**

Analyse NPL, retards, cohortes, exposition par produit et simulation simplifiée des pertes attendues. PD/LGD sont des hypothèses pédagogiques non validées.

## Fichiers
- `banque_demo.sqlite` : base SQLite préchargée, directement interrogeable.
- `schema.sql` : modèle relationnel avec clés primaires / étrangères / contraintes.
- `analyses.sql` : 6 requêtes d'analyse exécutées.
- `data/` : fichiers CSV reproductibles pour audit et visualisation.
- `resultats_valides.json` : résultats calculés par exécution réelle des requêtes.

## Volumétrie des données
- **emprunteurs** : 180 lignes
- **prets** : 290 lignes
- **remboursements** : 1,462 lignes

## Démarrer
```bash
sqlite3 banque_demo.sqlite < analyses.sql
```
Ou ouvrir `banque_demo.sqlite` dans DB Browser for SQLite, DBeaver ou Python sqlite3.

## Précautions méthodologiques
- Les montants monétaires sont exprimés en **USD fictifs** pour éviter les conversions et risques de change.
- Les noms, clients, transactions, institutions et observations sont fictifs.
- Toute alerte, probabilité, performance, ou métrique s'applique exclusivement aux données simulées.
- Aucune donnée bancaire réelle ni partenariat avec une banque n'est revendiqué.
- Moteur SQL testé : **SQLite 3.46**, requêtes adaptables à MySQL 8 (notamment dates et fonctions).


</details>

---
**Freddy Asiani** · Finance & politiques publiques · [LinkedIn](https://www.linkedin.com/in/freddy-asiani/) · [Portfolio](https://frederic-asiani.github.io/index.html)

## Contrôle qualité & périmètre / Quality review

Les soldes ne sont pas rapprochables en supposant les remboursements disponibles exhaustifs et uniquement de principal ; documenter la date d’arrêté et le périmètre des paiements. Cette simulation n’est pas un modèle validé de risque de crédit.

[Contrôles réalisés, limites et améliorations](https://frederic-asiani.github.io/projets/02-risque-credit/#qualite).

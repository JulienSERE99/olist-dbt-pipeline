# Pipeline ELT e-commerce avec dbt et Snowflake

Pipeline analytique complet construit sur le dataset public Olist (e-commerce brésilien, ~100 000 commandes). Les données brutes partent de fichiers CSV, transitent par Amazon S3, sont chargées dans Snowflake, puis transformées avec dbt en un modèle en étoile prêt pour l'analyse et la BI.

L'objectif de ce projet est de montrer une chaîne de transformation de bout en bout telle qu'on la rencontre en entreprise : une donnée brute qu'on ne touche jamais, des couches de transformation successives, des tests de qualité, de la documentation générée automatiquement et un historique des changements.

## Stack technique

- Stockage : Amazon S3 (zone de dépôt des fichiers bruts)
- Data warehouse : Snowflake
- Transformation : dbt (data build tool)
- Restitution : Power BI / Looker (couche marts)

## Architecture

Le projet suit une approche ELT : on extrait, on charge la donnée brute, puis on transforme directement dans le warehouse.

```
Fichiers CSV (Olist)
        |
        v
   Amazon S3                         (zone de dépôt)
        |
        v  COPY INTO
   Snowflake — schéma RAW            (copie fidèle de la source, jamais modifiée)
        |
        v  dbt
   ┌─────────────────────────────────────────────┐
   │  staging       vues, nettoyage et typage     │
   │  intermediate  logique métier, jointures     │
   │  marts         modèle en étoile (dim / fct)   │
   └─────────────────────────────────────────────┘
        |
        v
   Power BI / Looker
```

### Les couches du projet

RAW : les tables chargées depuis S3, en types larges, sans aucune transformation. C'est la copie de référence de la source. Si quelque chose casse en aval, la donnée d'origine reste intacte.

Staging : une vue par table source. On y nettoie, on caste les types, on renomme les colonnes pour avoir une base propre et homogène. Aucune jointure à ce niveau, règle stricte d'un modèle pour une source.

Intermediate : la logique métier. C'est ici qu'on assemble les tables, qu'on agrège les paiements au niveau de la commande, qu'on calcule les délais de livraison. Ces modèles sont matérialisés en éphémère : ils ne créent pas d'objet dans Snowflake, leur SQL est injecté directement dans les modèles qui les utilisent.

Marts : le produit fini, consommé par la BI. On y trouve les dimensions (dim_customers, dim_products, dim_sellers) et les tables de faits (fct_orders, fct_order_items). C'est un modèle en étoile classique.

## Matérialisations couvertes

Le projet illustre volontairement les principales stratégies de matérialisation de dbt :

| Couche / objet            | Matérialisation | Pourquoi                                                |
|---------------------------|-----------------|---------------------------------------------------------|
| staging                   | view            | léger, toujours à jour                                  |
| intermediate              | ephemeral       | logique réutilisable, sans objet créé dans le warehouse |
| dimensions, fct_orders    | table           | performant à requêter pour la BI                        |
| fct_order_items           | incremental     | n'insère que les nouvelles lignes, scalable             |
| orders_snapshot           | snapshot        | historise les changements de statut (SCD type 2)        |
| traduction des catégories | seed            | table de correspondance versionnée dans le repo         |

## Structure du dépôt

```
models/
  staging/        modèles de nettoyage, un par source
  intermediate/   jointures et logique métier (éphémère)
  marts/          modèle en étoile (dimensions et faits)
seeds/            CSV versionnés (traduction des catégories produit)
snapshots/        suivi historique du statut des commandes
macros/           fonctions SQL réutilisables
tests/            tests singuliers écrits en SQL
analyses/         requêtes ad hoc, compilées sans être matérialisées
```

## Le dataset

Olist Brazilian E-Commerce, disponible sur Kaggle : neuf tables reliées entre elles couvrant les commandes, les clients, les produits, les vendeurs, les paiements, les avis et la géolocalisation. C'est un jeu de données réaliste qui permet de vraies jointures et un vrai modèle dimensionnel.

Lien : https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## Mise en route

Prérequis : un compte Snowflake, un bucket S3 contenant les CSV, Python et dbt installé.

```bash
# 1. Installer dbt et l'adaptateur Snowflake
pip install dbt-snowflake

# 2. Installer les dépendances du projet (dbt_utils)
dbt deps

# 3. Vérifier la connexion au warehouse
dbt debug

# 4. Charger les seeds
dbt seed

# 5. Construire tous les modèles
dbt run

# 6. Lancer les tests de qualité
dbt test

# 7. Construire le snapshot
dbt snapshot

# 8. Générer et consulter la documentation
dbt docs generate
dbt docs serve
```

La configuration de connexion (compte, utilisateur, warehouse) se fait dans le fichier profiles.yml, situé dans ~/.dbt/ et volontairement exclu du dépôt pour des raisons de sécurité.

## Quelques commandes utiles

```bash
dbt run --select staging          # construire uniquement la couche staging
dbt run --select fct_orders+      # un modèle et tout ce qui en dépend
dbt build                         # seed + run + test + snapshot en une commande
dbt compile                       # générer le SQL sans l'exécuter
```

## Tests et qualité

Le projet combine deux types de tests. Les tests génériques (unicité, valeurs non nulles, valeurs autorisées, intégrité référentielle) sont déclarés dans les fichiers YAML à côté des modèles. Les tests singuliers, écrits en SQL dans le dossier tests/, vérifient des règles métier précises, par exemple qu'aucun article n'a un prix négatif ou qu'une commande n'est jamais livrée avant d'avoir été passée.

## Documentation

dbt docs generate produit un site interactif qui rassemble la description de chaque modèle et de chaque colonne, ainsi que le graphe de dépendances (lineage) qui montre visuellement comment la donnée circule de la couche RAW jusqu'aux marts.

## Auteur

Projet réalisé par Julien Séré, Data Analyst et créateur de contenu. Je vulgarise la data et ses outils au quotidien (SQL, Power BI, Python, Excel) auprès d'une communauté de plus de 150 000 personnes, des étudiants aux Data Leads, avec une vidéo par jour sur TikTok, Instagram et YouTube.


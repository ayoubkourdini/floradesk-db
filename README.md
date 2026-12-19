# FloraDesk — Base de données

## 1. Présentation du projet

FloraDesk est une base de données relationnelle destinée à la gestion d'une pépinière.

Elle permet de gérer les catégories, les plantes, les fournisseurs, les clients et les commandes.

## 2. Modèle des tables

La base de données contient 7 tables :

| Table | Clé primaire (PK) | Clé étrangère (FK) |
|---|---|---|
| `categorie` | `id` | — |
| `plante` | `id` | `categorie` |
| `fournisseur` | `id` | — |
| `client` | `id` | — |
| `commande` | `id` | `client_id` |
| `fournir` | `plante_id`, `fournisseur_id` | `plante_id`, `fournisseur_id` |
| `ligne_commande` | `plante_id`, `commande_id` | `plante_id`, `commande_id` |

### Relations entre les tables

- Une catégorie peut contenir plusieurs plantes.
- Une plante appartient à une seule catégorie.
- Une plante peut être associée à plusieurs fournisseurs.
- Un fournisseur peut fournir plusieurs plantes.
- Un client peut passer plusieurs commandes.
- Une commande appartient à un seul client.
- Une commande peut contenir plusieurs plantes.
- Une plante peut apparaître dans plusieurs commandes.

Les tables `fournir` et `ligne_commande` représentent les relations entre les plantes et les fournisseurs, et entre les plantes et les commandes.

## 3. Diagramme ERD

Le diagramme ERD représente les tables, leurs attributs et leurs relations.

- Image : `docs/erd.png`
- Fichier source : `docs/erd.dbml`

## 4. Structure des fichiers SQL

Le dossier `sql/` contient trois fichiers :

- `01-schema.sql` : création des tables et des relations.
- `02-data.sql` : insertion des données de test.
- `03-requetes.sql` : requêtes SQL commentées.

## 5. Données de test

La base de données contient :

- 5 catégories.
- 20 plantes.
- 4 fournisseurs.
- 8 clients.
- 10 commandes.
- 20 associations entre plantes et fournisseurs.
- 19 lignes de commande.

## 6. Ordre d'exécution

Exécuter les fichiers SQL dans cet ordre :

1. `sql/01-schema.sql`
2. `sql/02-data.sql`
3. `sql/03-requetes.sql`

## 7. Requêtes SQL

Le fichier `03-requetes.sql` contient les requêtes SQL commentées demandées dans le brief.
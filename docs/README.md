# FloraDesk – Base de données

Projet de base de données pour la gestion d'une pépinière.

Cette base de données permet de gérer les plantes, les catégories, les fournisseurs, les clients et les commandes.

## Modèle des tables
![Diagramme ERD](docs/erd.png)

### 1. categorie
- Clé primaire : `id`

### 2. fournisseur
- Clé primaire : `id`

### 3. client
- Clé primaire : `id`

### 4. plante
- Clé primaire : `id`
- Clé étrangère : `categorie` → `categorie(id)`

### 5. commande
- Clé primaire : `id`
- Clé étrangère : `client_id` → `client(id)`

### 6. fournir
- Clé primaire composée : `plante_id`, `fournisseur_id`
- Clés étrangères :
  - `plante_id` → `plante(id)`
  - `fournisseur_id` → `fournisseur(id)`

### 7. ligne_commande
- Clé primaire composée : `plante_id`, `commande_id`
- Clés étrangères :
  - `plante_id` → `plante(id)`
  - `commande_id` → `commande(id)`
# DOCUMENTATION TECHNIQUE REMINDR

## Structure du Projet

1. **Racine** - Fichier principal du projet où sont définies les configurations du serveur Express, la gestion des sessions et la liaison avec les différents routeurs.
   - `index.js`

2. **Pages** - Répertoire contenant les fichiers HTML pour les différentes pages de l'application :
   - `dashboard.html`
   - `group.html`
   - `index.html`
   - `inscription.html`
   - `login.html`

3. **Prisma** - Répertoire contenant le schéma de la base de données défini dans `schema.prisma` pour les entités User et Group, utilisées pour la persistance des données.

4. **Routers** - Contient les routeurs Express pour la gestion des requêtes spécifiques :
   - `groupRouter.js`
   - `taskRouter.js`
   - `userRouter.js`
   Chaque routeur gère des fonctionnalités spécifiques comme la création de groupes, la gestion des utilisateurs, etc.

## Choix Technologiques

- **Express.js** - Choisi pour sa légèreté, sa robustesse et sa facilité de mise en place pour la création des routes et des points d'entrée de l'application.

- **Prisma.js** - Sélectionné pour sa simplicité dans l'interaction avec la base de données et son ORM offrant une approche déclarative pour manipuler les données.

- **Sessions pour l'Authentification** - La gestion de sessions est utilisée pour maintenir l'état de l'authentification des utilisateurs, permettant ainsi de restreindre l'accès aux fonctionnalités spécifiques en fonction de l'état de connexion.

## Implémentation Principale

1. **Authentification et Comptes Utilisateurs** - Gérés par les routes définies dans `userRouter.js`, permettant aux utilisateurs de s'inscrire (`/users/inscription`) et de se connecter (`/login`).

2. **Gestion des Groupes** - Prise en charge par `groupRouter.js`, permettant la création de groupes (`/group/create-group`) et la récupération des groupes d'un utilisateur connecté (`/group/user-groups`).

## Configuration de la Base de Données

L'application utilise une base de données MySQL hébergée sur AlwaysData, avec le schéma défini dans `schema.prisma` qui établit les relations entre les entités User et Group pour la gestion des utilisateurs et des groupes.

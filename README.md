# P-Sys-159_SSO

Un dépôt permettant de gérer des instances Forgejo et Grafana avec Keycloak pour l'authentification unique (SSO).

Ce projet fournit une configuration pour l'hébergement de code auto-hébergé avec Forgejo et un outil de création de tableaux de bord avec Grafana. Il intègre ces deux services à Keycloak, une solution populaire de gestion des identités et des accès, afin de permettre une authentification unique (SSO) pour les utilisateurs. Cela permet de centraliser l'authentification et la gestion des utilisateurs sur les deux plateformes.

## Technologies utilisées

- Forgejo
- Grafana
- Keycloak
- PostgreSQL
- Docker

## Démarrage rapide

Pour configurer le projet, vous aurez besoin de Docker et Docker Compose.

1. **Cloner le dépôt :**

```bash
git clone https://github.com/Nox-Kev/P-Sys-159_SSO.git
cd P-Sys-159_SSO
```

2. **Configurer les variables d'environnement :** Créez un fichier `.env` à la racine du dépôt et définissez les variables d'environnement nécessaires à Keycloak, telles que `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `KC_BOOTSTRAP_ADMIN_USERNAME` et `KC_BOOTSTRAP_ADMIN_PASSWORD`.

3. **Démarrer les services :**

```bash
docker-compose up -d
```

Consultez le fichier `docker-compose_keycloak.yml` pour obtenir des informations détaillées sur la configuration des services.

## Structure du projet

```text
.
├── app.ini
├── docker-compose_keycloak.yml
├── grafana.ini
└── ... (autres fichiers du projet)
```

## Concepts clés

- **Configuration de Forgejo (`app.ini`) :** Ce fichier contient la configuration de l'instance Forgejo, notamment les paramètres de la base de données, le domaine du serveur, les ports et les paramètres de sécurité. Il définit également les paramètres liés aux dépôts et aux services.
- **Configuration de Grafana (`grafana.ini`) :** Ce fichier contient la configuration de l'instance Grafana, notamment les détails du serveur, les paramètres de sécurité et, surtout, la configuration de l'intégration OAuth générique avec Keycloak.
- **Docker Compose Keycloak (`docker-compose_keycloak.yml`) :** Ce fichier définit les services Docker pour Keycloak et sa base de données PostgreSQL. Il décrit les versions des images, les variables d'environnement, les configurations réseau et les montages de volumes nécessaires au fonctionnement de Keycloak.

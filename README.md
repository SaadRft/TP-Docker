# TP Docker : WordPress + MySQL

Tahloul Saad, EPSI B3. Environnement : WSL 2 (Ubuntu) avec Docker Engine, sans Docker Desktop.

## Contenu du dépôt
| Fichier | Rôle |
|---|---|
| `Dockerfile` | Image WordPress avec health check |
| `docker-compose.yml` | Toute la stack : MySQL, WordPress, phpMyAdmin |
| `.env.example` | Modèle des variables, sans les mots de passe |
| `captures/` | Captures d'écran |

## Lancer le projet
```bash
cp .env.example .env    # puis remplir les valeurs
docker compose up -d --build
```
- WordPress : http://localhost:3000
- phpMyAdmin : http://localhost:8081
- Arrêt : `docker compose down` (ajouter `-v` supprimerait aussi les données)

## Niveau 1 : en ligne de commande
Les mots de passe visibles sur ces captures sont des valeurs de test, pour un usage local uniquement.

**Préparation** : test de Docker, réseau `app` (pour que les conteneurs se joignent par leur nom) et volumes `db_data` et `wp_data` (pour garder les données).

![Préparation](captures/01-preparation-reseau-volumes.png)

**MySQL** : lancé sur le réseau avec son volume et ses variables.

![MySQL](captures/02-run-mysql.png)

**WordPress** : même réseau, son propre volume, port 3000. Il trouve la base avec `db:3306`.

![WordPress](captures/03-run-wordpress.png)

**Article**

![Article publié](captures/04-article-publie.png)

**Persistance** : je supprime les conteneurs, les volumes restent.

![Suppression](captures/05-suppression-conteneurs.png)

Je relance les mêmes commandes et l'article est toujours là.

![Relance](captures/06-relance.png)
![Article conservé](captures/07-article-persistant.png)

## Niveau 2 : image, résilience, sécurité
**Variables** dans `.env`, exclu de Git par `.gitignore`.

![Fichier env](captures/08-env-gitignore.png)

**Dockerfile** basé sur `wordpress:php8.3-apache`, avec un health check sur la page de connexion.

![Dockerfile](captures/09-dockerfile.png)
![Build](captures/10-build.png)

**Lancement** avec `--restart unless-stopped` et `--memory=512m` pour WordPress.

![Run](captures/11-run-niveau2.png)
![Health check, restart policy et mémoire](captures/12-healthcheck-limites.png)

**Inspection du réseau** : `web` et `db` ont chacun leur IP sur `app`.

![Network inspect](captures/13-network-inspect.png)

**Test du redémarrage** : j'arrête le processus principal, Docker relance le conteneur.

![Redémarrage](captures/14-restart-et-erreur.png)

## Niveau 3 : Docker Compose
MySQL n'a aucun port publié. WordPress et phpMyAdmin attendent qu'il soit `healthy`.

![Fichier compose](captures/15-compose-fichier.png)
![Compose up](captures/16-compose-up.png)
![Compose ps](captures/17-compose-ps.png)
![Down puis up](captures/18-compose-down-up.png)

**phpMyAdmin** sur le port 8081 : l'article est bien dans la table `wp_posts`.

![phpMyAdmin](captures/19-phpmyadmin.png)

## Erreurs rencontrées

### 1. `chmod: cannot access '/etc/apt/keyrings/docker.asc'` (installation)
- **Cause** : ma commande `curl` était incomplète, la clé n'avait pas été enregistrée sous le bon nom.
- **Correction** : relancer `curl` avec le chemin complet, puis `chmod`.

![Erreur chmod après un curl incomplet](captures/erreur-curl.png)

### 2. `function "RestartCount" not defined`
- **Cause** : il manquait le point dans `{{RestartCount}}`. Sans lui, Docker cherche une fonction et non un champ.
- **Correction** : `docker inspect web --format '{{.RestartCount}}'` (visible sur la capture du redémarrage).

### Avertissement : `volume already exists but was not created by Docker Compose`
- **Cause** : les volumes avaient été créés à la main au niveau 1.
- **Effet** : aucun, Compose les réutilise. On peut le supprimer avec `external: true`, mais les volumes devraient alors exister avant le lancement.

## Résultat final
![WordPress fonctionnel](captures/final.png)

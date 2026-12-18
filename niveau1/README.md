# TP Docker – Déploiement de WordPress et MySQL

**Formation :** EPSI – B3 ASRBD  
**Environnement :** Ubuntu 24.04 sous WSL2  
**Technologies :** Docker, MySQL 8.4, WordPress

## 1. Objectif du TP

L'objectif de ce TP est de déployer une application WordPress associée à une base de données MySQL à l'aide de conteneurs Docker, uniquement en ligne de commande.

Le TP permet de mettre en pratique :

- La création d'un réseau Docker dédié.
- Le déploiement de conteneurs.
- La gestion des volumes persistants.
- La communication entre conteneurs.
- La publication d'un port.
- La vérification de la persistance des données après suppression des conteneurs.

## 2. Architecture déployée

L'infrastructure repose sur deux conteneurs Docker :

| Conteneur | Image | Fonction |
|---|---|---|
| mysql | mysql:8.4 | Serveur de base de données |
| wordpress | wordpress:latest | Application web |

Les deux conteneurs utilisent le réseau Docker `reseau-wordpress`.

Deux volumes nommés permettent de conserver les données :

- `volume-mysql` : données de la base MySQL.
- `volume-wordpress` : fichiers de WordPress.

WordPress est accessible depuis le navigateur à l'adresse :

http://localhost:3000

## 3. Création du réseau Docker

Création d'un réseau dédié permettant aux deux conteneurs de communiquer :

```bash
sudo docker network create reseau-wordpress
```

Vérification :

```bash
sudo docker network inspect reseau-wordpress
```

Le réseau utilise le pilote bridge.

![Création du réseau Docker](captures/01-reseau-docker.png)

## 4. Déploiement de MySQL

Création du volume persistant :

```bash
sudo docker volume create volume-mysql
```

Lancement du conteneur MySQL :

```bash
sudo docker run -d \
  --name mysql \
  --network reseau-wordpress \
  -v volume-mysql:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD='MOT_DE_PASSE_ROOT' \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wpuser \
  -e MYSQL_PASSWORD='MOT_DE_PASSE_UTILISATEUR' \
  mysql:8.4
```

Le conteneur est connecté au réseau `reseau-wordpress`.

Le volume `volume-mysql` conserve les données de la base de données indépendamment du cycle de vie du conteneur.

![Démarrage du conteneur MySQL](captures/02-mysql-demarrage.png)

## 5. Déploiement de WordPress

Création du volume destiné aux fichiers WordPress :

```bash
sudo docker volume create volume-wordpress
```

Lancement du conteneur WordPress :

```bash
sudo docker run -d \
  --name wordpress \
  --network reseau-wordpress \
  -p 3000:80 \
  -v volume-wordpress:/var/www/html \
  -e WORDPRESS_DB_HOST=mysql:3306 \
  -e WORDPRESS_DB_USER=wpuser \
  -e WORDPRESS_DB_PASSWORD='MOT_DE_PASSE_UTILISATEUR' \
  -e WORDPRESS_DB_NAME=wordpress \
  wordpress:latest
```

### Explication de la configuration

- `--network reseau-wordpress` : connecte WordPress au même réseau que MySQL.
- `-p 3000:80` : publie le port 80 du conteneur sur le port 3000 de la machine hôte.
- `-v volume-wordpress:/var/www/html` : conserve les fichiers WordPress.
- `WORDPRESS_DB_HOST=mysql:3306` : indique à WordPress le nom du conteneur MySQL et son port.
- `WORDPRESS_DB_USER` et `WORDPRESS_DB_PASSWORD` : permettent l'authentification auprès de MySQL.
- `WORDPRESS_DB_NAME` : indique la base de données à utiliser.

Docker permet aux conteneurs d'un même réseau de communiquer grâce à leur nom. WordPress peut donc joindre MySQL en utilisant `mysql` comme nom d'hôte.

## 6. Vérification des conteneurs

Commande utilisée :

```bash
sudo docker ps
```

Les deux conteneurs doivent apparaître avec le statut Up.

![Vérification des conteneurs actifs](captures/03-conteneurs-actifs.png)

WordPress est accessible à l'adresse :

http://localhost:3000

L'installation initiale a ensuite été réalisée depuis l'interface web de WordPress.

Un compte administrateur a été créé pour accéder à l'interface d'administration :

http://localhost:3000/wp-admin

![Installation de WordPress](captures/05-installation-wordpress.png)

## 7. Création d'un article WordPress

Un article intitulé **Mon premier article Docker** a été créé depuis l'administration WordPress.

Son contenu permet notamment de vérifier que les données de l'application sont conservées après suppression des conteneurs.

![Article WordPress publié](captures/04-article-publie.png)

![Vérification de la publication de l'article](captures/06-article-publie.png)

## 8. Suppression des conteneurs

Pour tester la persistance, les deux conteneurs ont été arrêtés et supprimés :

```bash
sudo docker rm -f wordpress mysql
```

Vérification :

```bash
sudo docker ps -a
```

Les conteneurs WordPress et MySQL ne sont plus présents.

Important : les volumes n'ont pas été supprimés. Les données restent donc conservées.

![Suppression des conteneurs](captures/07-conteneurs-supprimes.png)

## 9. Recréation des conteneurs

Les deux conteneurs ont été recréés en utilisant exactement les mêmes noms, réseau et volumes.

**MySQL :**

```bash
sudo docker run -d \
  --name mysql \
  --network reseau-wordpress \
  -v volume-mysql:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD='MOT_DE_PASSE_ROOT' \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wpuser \
  -e MYSQL_PASSWORD='MOT_DE_PASSE_UTILISATEUR' \
  mysql:8.4
```

**WordPress :**

```bash
sudo docker run -d \
  --name wordpress \
  --network reseau-wordpress \
  -p 3000:80 \
  -v volume-wordpress:/var/www/html \
  -e WORDPRESS_DB_HOST=mysql:3306 \
  -e WORDPRESS_DB_USER=wpuser \
  -e WORDPRESS_DB_PASSWORD='MOT_DE_PASSE_UTILISATEUR' \
  -e WORDPRESS_DB_NAME=wordpress \
  wordpress:latest
```

Vérification :

```bash
sudo docker ps
```

Les deux conteneurs sont de nouveau actifs.

![Recréation des conteneurs](captures/08-conteneurs-recrees.png)

## 10. Vérification de la persistance

Après la recréation des conteneurs, l'application WordPress a été ouverte à nouveau sur :

http://localhost:3000

L'article **Mon premier article Docker** était toujours présent dans WordPress.

Ce résultat confirme que les données ont été conservées grâce aux volumes Docker, malgré la suppression et la recréation des conteneurs.

![Vérification de la persistance de l'article](captures/09-persistance-article.png)

## 11. Problèmes rencontrés et corrections

### Problème 1 – Perte du mot de passe administrateur WordPress

**Problème :** impossibilité de se connecter à l'interface d'administration WordPress après avoir perdu le mot de passe du compte administrateur.

**Diagnostic :** le compte administrateur était toujours présent dans la table `wp_users` de la base de données.

**Correction :** connexion à MySQL depuis le conteneur :

```bash
sudo docker exec -it mysql mysql -u wpuser -p wordpress
```

Vérification du compte :

```sql
SELECT ID, user_login, user_email FROM wp_users;
```

Réinitialisation du mot de passe :

```sql
UPDATE wp_users
SET user_pass = MD5('NOUVEAU_MOT_DE_PASSE_TEMPORAIRE')
WHERE user_login = 'admin';
```

Après cette opération, la connexion à WordPress a de nouveau été possible. Le mot de passe a ensuite été modifié depuis le profil administrateur.

### Problème 2 – Conservation des données après suppression des conteneurs

**Problème :** risque de perte des données lors de la suppression des conteneurs.

**Correction :** utilisation de volumes Docker nommés, montés respectivement sur `/var/lib/mysql` et `/var/www/html`.

Lors du test, les conteneurs ont été supprimés sans supprimer les volumes. Leur recréation avec les mêmes volumes a permis de retrouver l'article WordPress.

## 12. Conclusion

Ce TP a permis de déployer une application WordPress associée à une base de données MySQL à l'aide de Docker en ligne de commande.

Les objectifs du niveau 1 ont été atteints :

- Création d'un réseau Docker dédié.
- Déploiement de MySQL avec un volume persistant et un mot de passe.
- Déploiement de WordPress avec son propre volume.
- Communication entre les deux conteneurs.
- Installation et utilisation de WordPress.
- Création d'un article.
- Suppression et recréation des conteneurs.
- Vérification de la persistance de l'article.

Le test final confirme l'intérêt des volumes Docker : les données persistent indépendamment de la suppression des conteneurs.

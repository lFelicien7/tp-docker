# TP Docker – Niveau 2 : Optimisation de WordPress

## 1. Objectif du TP

L'objectif de ce niveau est d'améliorer l'environnement Docker réalisé au niveau 1 en ajoutant plusieurs mécanismes :

- Création d'une image WordPress personnalisée avec un Dockerfile.
- Mise en place d'un Health Check pour surveiller l'état du conteneur.
- Configuration d'une politique de redémarrage automatique.
- Limitation de la mémoire du conteneur WordPress à 512 Mio.
- Inspection du réseau Docker.
- Externalisation des mots de passe dans un fichier `.env`.

## 2. Préparation de l'environnement

Création du dossier de travail :

```bash
mkdir ~/TP-Docker-Niveau2
cd ~/TP-Docker-Niveau2
```

Les éléments suivants sont utilisés :

- Docker installé et fonctionnel.
- Réseau Docker : `reseau-wordpress`.
- Volume MySQL : `volume-mysql`.
- Volume WordPress : `volume-wordpress`.

Ces éléments ont été créés au niveau 1 et sont réutilisés pour conserver les données.

Vérification :

```bash
sudo docker network ls
sudo docker volume ls
```

Si le réseau ou les volumes n'existent pas, ils doivent être recréés :

```bash
sudo docker network create reseau-wordpress
sudo docker volume create volume-mysql
sudo docker volume create volume-wordpress
```

## 3. Création du Dockerfile personnalisé

Création du fichier :

```bash
nano Dockerfile
```

Contenu :

```dockerfile
FROM wordpress:latest

HEALTHCHECK --interval=30s --timeout=5s --start-period=60s --retries=3 \
  CMD curl -f http://localhost/ || exit 1
```

Explications :

- `FROM wordpress:latest` : utilise l'image officielle WordPress comme base.
- `HEALTHCHECK` : vérifie automatiquement que WordPress répond.
- `--interval=30s` : effectue une vérification toutes les 30 secondes.
- `--timeout=5s` : attend au maximum 5 secondes.
- `--start-period=60s` : laisse 60 secondes au démarrage.
- `--retries=3` : considère le conteneur comme non sain après trois échecs consécutifs.

## 4. Construction de l'image personnalisée

Construction de l'image :

```bash
sudo docker build -t wordpress-perso .
```

Vérification :

```bash
sudo docker images
```

L'image `wordpress-perso` doit apparaître dans la liste.

## 5. Configuration des variables d'environnement

Création du fichier `.env` :

```bash
nano .env
```

Contenu à adapter avec les identifiants utilisés :

```env
MYSQL_ROOT_PASSWORD=VOTRE_MOT_DE_PASSE_ROOT
MYSQL_DATABASE=wordpress
MYSQL_USER=wpuser
MYSQL_PASSWORD=VOTRE_MOT_DE_PASSE_UTILISATEUR

WORDPRESS_DB_HOST=mysql:3306
WORDPRESS_DB_NAME=wordpress
WORDPRESS_DB_USER=wpuser
WORDPRESS_DB_PASSWORD=VOTRE_MOT_DE_PASSE_UTILISATEUR
```

Ce fichier contient les informations nécessaires à la connexion entre WordPress et MySQL.

### Protection du fichier .env

Création du fichier `.gitignore` :

```bash
nano .gitignore
```

Contenu :

```gitignore
.env
```

Le fichier `.env` est ainsi exclu du suivi Git afin de ne pas publier les mots de passe.

Création d'un modèle partageable :

```bash
nano .env.example
```

Contenu :

```env
MYSQL_ROOT_PASSWORD=CHANGE_ME_ROOT
MYSQL_DATABASE=wordpress
MYSQL_USER=wpuser
MYSQL_PASSWORD=CHANGE_ME_USER

WORDPRESS_DB_HOST=mysql:3306
WORDPRESS_DB_NAME=wordpress
WORDPRESS_DB_USER=wpuser
WORDPRESS_DB_PASSWORD=CHANGE_ME_USER
```

Le fichier `.env.example` permet de connaître les variables nécessaires sans exposer les véritables mots de passe.

## 6. Recréation des conteneurs

Les anciens conteneurs sont supprimés sans supprimer les volumes :

```bash
sudo docker rm -f wordpress mysql
```

Cette opération permet de recréer les conteneurs en conservant les données déjà stockées dans les volumes Docker.

### 6.1 Démarrage de MySQL

```bash
sudo docker run -d \
  --name mysql \
  --network reseau-wordpress \
  --restart unless-stopped \
  --env-file .env \
  -v volume-mysql:/var/lib/mysql \
  mysql:8.4
```

Explications :

- `--name mysql` : nom du conteneur.
- `--network reseau-wordpress` : connexion au réseau Docker.
- `--restart unless-stopped` : redémarrage automatique sauf arrêt manuel.
- `--env-file .env` : chargement des variables d'environnement.
- `-v volume-mysql:/var/lib/mysql` : persistance des données MySQL.

### 6.2 Démarrage de WordPress

```bash
sudo docker run -d \
  --name wordpress \
  --network reseau-wordpress \
  --restart unless-stopped \
  --memory=512m \
  --env-file .env \
  -p 3000:80 \
  -v volume-wordpress:/var/www/html \
  wordpress-perso
```

Explications :

- `--name wordpress` : nom du conteneur.
- `--network reseau-wordpress` : connexion au même réseau que MySQL.
- `--restart unless-stopped` : redémarrage automatique.
- `--memory=512m` : limite mémoire de 512 Mio.
- `--env-file .env` : chargement des paramètres de connexion.
- `-p 3000:80` : accès à WordPress sur le port 3000.
- `-v volume-wordpress:/var/www/html` : persistance des fichiers WordPress.
- `wordpress-perso` : utilisation de l'image personnalisée.

WordPress est accessible depuis le navigateur :

http://localhost:3000

## 7. Vérifications

### 7.1 Vérification des conteneurs

```bash
sudo docker ps -a
```

Les conteneurs `mysql` et `wordpress` doivent être présents et démarrés.

### 7.2 Vérification du Health Check

```bash
sudo docker inspect wordpress --format '{{.State.Health.Status}}'
```

Résultat attendu :

```text
healthy
```

Le statut `healthy` indique que WordPress répond correctement aux contrôles de santé.

### 7.3 Vérification de la politique de redémarrage

```bash
sudo docker inspect wordpress --format '{{.HostConfig.RestartPolicy.Name}}'
sudo docker inspect mysql --format '{{.HostConfig.RestartPolicy.Name}}'
```

Résultat attendu :

```text
unless-stopped
```

### 7.4 Vérification de la limite mémoire

```bash
sudo docker inspect wordpress --format '{{.HostConfig.Memory}}'
```

Résultat attendu :

```text
536870912
```

Cette valeur correspond à 512 Mio en octets.

### 7.5 Inspection du réseau Docker

```bash
sudo docker network inspect reseau-wordpress
```

Cette commande permet de vérifier :

- Le type de réseau (`bridge`).
- Le sous-réseau et la passerelle.
- La présence des conteneurs WordPress et MySQL.
- Les adresses IP attribuées aux conteneurs.

Les deux conteneurs doivent apparaître dans la section `Containers`.

## 8. Vérification de la persistance des données

Après la recréation des conteneurs, ouverture de WordPress :

http://localhost:3000

Vérification de la présence de l'article créé au niveau 1 :

**Mon premier article Docker**

Cette vérification confirme que les données ont été conservées grâce aux volumes Docker, malgré la suppression et la recréation des conteneurs.

## 9. Captures d'écran

Les captures d'écran permettent de justifier les différentes étapes du TP.

| Capture | Élément à montrer |
|---|---|
| 01-dockerfile.png | Contenu du Dockerfile |
| 02-build-image.png | Construction de l'image et liste des images |
| 03-env-configuration.png | Variables du fichier .env, sans afficher les mots de passe |
| 04-configuration-gitignore.png | Contenu du .gitignore |
| 05-healthcheck.png | Statut `healthy` |
| 06-politique-redemarrage.png | Politique `unless-stopped` |
| 07-limite-memoire.png | Limite mémoire de 512 Mio |
| 08-inspection-reseau.png | Inspection du réseau Docker |
| 09-persistance-article.png | Article toujours présent dans WordPress |

## 10. Conclusion

Le niveau 2 a permis d'améliorer le déploiement WordPress réalisé au niveau 1.

Les améliorations demandées ont été mises en place et vérifiées :

- Image WordPress personnalisée.
- Health Check fonctionnel.
- Politique de redémarrage automatique.
- Limitation de la mémoire à 512 Mio.
- Inspection du réseau Docker.
- Externalisation et protection des mots de passe avec `.env` et `.gitignore`.

La persistance des données a également été vérifiée après la suppression et la recréation des conteneurs.

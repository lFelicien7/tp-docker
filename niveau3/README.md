# TP Docker – Niveau 3 : Architect

## 1. Objectif du TP

L'objectif de ce niveau est de centraliser la gestion de l'infrastructure WordPress avec Docker Compose.

Les améliorations demandées sont :

- Décrire toute la stack dans un fichier `docker-compose.yml`.
- Démarrer et arrêter les services avec Docker Compose.
- Ajouter phpMyAdmin sur le port 8081.
- Ne pas publier le port MySQL sur l'hôte.

## 2. Architecture de la stack

L'infrastructure comprend trois services :

| Service | Image | Accès |
|---|---|---|
| MySQL | mysql:8.4 | Réseau Docker uniquement |
| WordPress | wordpress-perso | http://localhost:3000 |
| phpMyAdmin | phpmyadmin:latest | http://localhost:8081 |

Les trois services communiquent sur un réseau Docker interne créé automatiquement par Docker Compose.

## 3. Fichiers de configuration

Le dossier contient :

- `docker-compose.yml` : configuration des trois services.
- `.env` : variables d'environnement et mots de passe.
- `.env.example` : modèle de configuration sans identifiants réels.

Le fichier `.env` est exclu du dépôt Git grâce au `.gitignore`.

## 4. Configuration Docker Compose

Le fichier `docker-compose.yml` définit les trois services.

### MySQL

- Image : `mysql:8.4`
- Volume : `volume-mysql`
- Politique de redémarrage : `unless-stopped`
- Aucun port publié sur l'hôte.

### WordPress

- Image personnalisée : `wordpress-perso`
- Port : `3000`
- Volume : `volume-wordpress`
- Limite mémoire : 512 Mio
- Politique de redémarrage : `unless-stopped`

### phpMyAdmin

- Image : `phpmyadmin:latest`
- Port : `8081`
- Connexion à MySQL via le nom de service `mysql`.

## 5. Démarrage de la stack

Depuis le dossier `niveau3`, lancer les trois services :

```bash
sudo docker compose up -d
```

Vérifier leur état :

```bash
sudo docker compose ps
```

## 6. Accès aux interfaces

WordPress :

http://localhost:3000

phpMyAdmin :

http://localhost:8081

Paramètres de connexion phpMyAdmin :

- Serveur : `mysql`
- Utilisateur : `wpuser`
- Mot de passe : variable `MYSQL_PASSWORD` du fichier `.env`.

## 7. Arrêt et redémarrage

Arrêter les services et supprimer les conteneurs :

```bash
sudo docker compose down
```

Redémarrer toute la stack :

```bash
sudo docker compose up -d
```

Les volumes ne sont pas supprimés. Les données WordPress et MySQL sont donc conservées.

Ne pas utiliser `docker compose down -v`, car cette option supprimerait également les volumes gérés par Compose.

## 8. Vérifications réalisées

| Vérification | Résultat |
|---|---|
| Stack Docker Compose | Fonctionnelle |
| Démarrage avec `docker compose up -d` | Réussi |
| Arrêt avec `docker compose down` | Réussi |
| WordPress sur le port 3000 | Accessible |
| phpMyAdmin sur le port 8081 | Accessible |
| MySQL sans publication de port sur l'hôte | Vérifié |
| Health Check WordPress | `healthy` |
| Limite mémoire WordPress | 512 Mio |
| Persistance de l'article après redémarrage | Vérifiée |

## 9. Conclusion

Le niveau 3 a permis de centraliser la gestion de l'infrastructure dans un fichier Docker Compose.

Les trois services WordPress, MySQL et phpMyAdmin fonctionnent sur un même réseau Docker.

WordPress et phpMyAdmin sont accessibles depuis le navigateur, tandis que MySQL reste accessible uniquement depuis le réseau Docker et n'est pas publié sur l'hôte.

Les commandes `docker compose up` et `docker compose down` permettent désormais de gérer facilement l'ensemble de la stack.

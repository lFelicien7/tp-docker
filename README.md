# TP Docker – WordPress

Projet réalisé dans le cadre du TP Virtualisation & Docker.

Ce dépôt regroupe les trois niveaux de réalisation du projet.

## Niveau 1 – Déploiement WordPress

Mise en place manuelle d'une infrastructure WordPress avec MySQL, réseau Docker et volumes persistants.

[Consulter le niveau 1](niveau1/README.md)

## Niveau 2 – Optimisation WordPress

Création d'une image personnalisée, Health Check, politique de redémarrage, limitation mémoire et sécurisation des variables d'environnement.

[Consulter le niveau 2](niveau2/README.md)

## Niveau 3 – Architecture avec Docker Compose

Centralisation de la stack WordPress, MySQL et phpMyAdmin avec Docker Compose. MySQL n'est pas publié sur l'hôte.

[Consulter le niveau 3](niveau3/README.md)

## Organisation du dépôt

- `niveau1/` : déploiement initial et captures.
- `niveau2/` : optimisation et captures.
- `niveau3/` : orchestration avec Docker Compose.

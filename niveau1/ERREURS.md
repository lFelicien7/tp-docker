# Journal des erreurs et corrections

## 1. Perte du mot de passe administrateur WordPress

### Problème rencontré

Lors de la réalisation du TP, j'ai perdu le mot de passe du compte administrateur WordPress créé pendant la configuration initiale.

Il m'était donc impossible de me connecter à l'interface d'administration (`/wp-admin`) pour gérer le site et publier mon article.

### Diagnostic

WordPress utilise la base de données MySQL pour stocker les informations des utilisateurs, notamment les identifiants et les mots de passe sous forme de hash.

J'ai donc décidé de réinitialiser le mot de passe directement depuis la base de données.

### Solution appliquée

**1. Connexion au conteneur MySQL**

```bash
sudo docker exec -it mysql mysql -u wpuser -p wordpress
```

Cette commande permet d'ouvrir une session MySQL directement dans le conteneur `mysql`, sur la base de données `wordpress`.

**2. Vérification du compte administrateur**

```sql
SELECT ID, user_login, user_email FROM wp_users;
```

Cette requête m'a permis de retrouver le compte administrateur WordPress.

**3. Réinitialisation du mot de passe**

```sql
UPDATE wp_users
SET user_pass = MD5('NOUVEAU_MOT_DE_PASSE')
WHERE user_login = 'admin';
```

Cette requête a permis de définir un nouveau mot de passe pour le compte `admin`.

**4. Vérification**

Après cette modification, j'ai pu me reconnecter à l'interface d'administration WordPress avec le nouveau mot de passe.

WordPress a ensuite pu reprendre la gestion normale du mot de passe lors de la connexion.

### Bilan

Le problème a été résolu sans supprimer ni recréer la base de données. Les données WordPress ont été conservées.

Cette manipulation m'a permis de mieux comprendre le lien entre WordPress et sa base de données MySQL, ainsi que la possibilité d'intervenir directement sur les données utilisateurs en cas de perte d'accès à l'administration.

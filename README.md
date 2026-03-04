# .github

## Table des matières

1. [Générer une clé SSH et l'ajouter à GitHub](#1-générer-une-clé-ssh-et-lajouter-à-github)
2. [Outils et logiciels à installer](#2-outils-et-logiciels-à-installer)
3. [Revenir en arrière dans un projet avec Git](#3-revenir-en-arrière-dans-un-projet-avec-git)
4. [Créer et utiliser des tags pour le versionnement](#4-créer-et-utiliser-des-tags-pour-le-versionnement)

---

## 1. Générer une clé SSH et l'ajouter à GitHub

### Prérequis

- **Windows** : Git for Windows (inclut Git Bash) — https://git-scm.com/download/win
- **macOS** : OpenSSH est inclus nativement (vérifier avec `ssh -V`)
- **Linux** : OpenSSH est inclus nativement (sinon : `sudo apt install openssh-client`)

### Étape 1 — Vérifier si une clé SSH existe déjà

```bash
ls -al ~/.ssh
```

Si des fichiers comme `id_ed25519.pub` ou `id_rsa.pub` existent, vous disposez déjà d'une paire de clés.

### Étape 2 — Générer une nouvelle clé SSH

```bash
ssh-keygen -t ed25519 -C "votre.email@exemple.com"
```

> **Note** : Si votre système ne supporte pas Ed25519, utilisez RSA :
> ```bash
> ssh-keygen -t rsa -b 4096 -C "votre.email@exemple.com"
> ```

Suivez les invites :
- **Enter a file in which to save the key** : appuyez sur `Entrée` pour accepter l'emplacement par défaut (`~/.ssh/id_ed25519`).
- **Enter passphrase** : saisissez une passphrase sécurisée (recommandé) ou laissez vide.

### Étape 3 — Ajouter la clé SSH à l'agent SSH

```bash
# Démarrer l'agent SSH en arrière-plan
eval "$(ssh-agent -s)"

# Ajouter la clé privée à l'agent
ssh-add ~/.ssh/id_ed25519
```

> **Windows (Git Bash)** : l'agent peut nécessiter d'être activé manuellement. Ajoutez ces lignes dans `~/.bashrc` ou `~/.profile` :
> ```bash
> eval "$(ssh-agent -s)"
> ssh-add ~/.ssh/id_ed25519
> ```

### Étape 4 — Copier la clé publique

```bash
# macOS
pbcopy < ~/.ssh/id_ed25519.pub

# Linux
cat ~/.ssh/id_ed25519.pub
# Puis copiez manuellement la sortie

# Windows (Git Bash)
clip < ~/.ssh/id_ed25519.pub
```

### Étape 5 — Ajouter la clé publique à GitHub

1. Connectez-vous sur [github.com](https://github.com).
2. Cliquez sur votre avatar en haut à droite → **Settings**.
3. Dans le menu gauche, sélectionnez **SSH and GPG keys**.
4. Cliquez sur **New SSH key**.
5. Donnez un titre descriptif (ex. : `MacBook Pro - Travail`).
6. Collez votre clé publique dans le champ **Key**.
7. Cliquez sur **Add SSH key**.

### Étape 6 — Tester la connexion SSH

```bash
ssh -T git@github.com
```

Réponse attendue :

```
Hi <votre-pseudo>! You've successfully authenticated, but GitHub does not provide shell access.
```

### Étape 7 — Configurer Git pour utiliser SSH

```bash
git config --global user.name "Votre Nom"
git config --global user.email "votre.email@exemple.com"
```

Pour cloner un dépôt via SSH (au lieu de HTTPS) :

```bash
git clone git@github.com:<utilisateur>/<depot>.git
```

Pour basculer un dépôt existant de HTTPS vers SSH :

```bash
git remote set-url origin git@github.com:<utilisateur>/<depot>.git
```

---

## 2. Outils et logiciels à installer

### Git

- **Windows** : https://git-scm.com/download/win (inclut Git Bash)
- **macOS** : `brew install git` (avec Homebrew)
- **Linux** : `sudo apt install git`

Vérification :

```bash
git --version
```

### Node.js (Next.js & NestJS)

Il est recommandé d'utiliser un gestionnaire de versions Node.js :

**nvm (Node Version Manager)** — Linux/macOS :

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
# Recharger le shell
source ~/.bashrc  # ou ~/.zshrc

# Installer la dernière version LTS de Node.js
nvm install --lts
nvm use --lts
```

**nvm-windows** — Windows : https://github.com/coreybutler/nvm-windows/releases

Vérification :

```bash
node --version
npm --version
```

#### Next.js

```bash
# Créer un nouveau projet Next.js
npx create-next-app@latest mon-projet

# Démarrer le serveur de développement
cd mon-projet
npm run dev
```

#### NestJS

```bash
# Installer le CLI NestJS globalement
npm install -g @nestjs/cli

# Créer un nouveau projet NestJS
nest new mon-api

# Démarrer le serveur de développement
cd mon-api
npm run start:dev
```

### PHP

**Windows** :
- Télécharger PHP sur https://windows.php.net/download/
- Ou utiliser [XAMPP](https://www.apachefriends.org/) qui inclut PHP, Apache et MySQL.

**macOS** :

```bash
brew install php
```

**Linux (Debian/Ubuntu)** :

```bash
sudo apt update
sudo apt install php php-cli php-fpm
```

Vérification :

```bash
php --version
```

#### Composer (gestionnaire de dépendances PHP)

```bash
# Linux/macOS
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer

# Vérification
composer --version
```

> **Windows** : Télécharger l'installateur sur https://getcomposer.org/download/

### Éditeur de code recommandé

- **Visual Studio Code** : https://code.visualstudio.com/

Extensions recommandées :
- ESLint
- Prettier
- PHP Intelephense
- GitLens

---

## 3. Revenir en arrière dans un projet avec Git

Git offre plusieurs commandes pour revenir à un état précédent selon le contexte.

### Voir l'historique des commits

```bash
git log --oneline
```

Exemple de sortie :

```
a1b2c3d Ajout de la fonctionnalité X
e4f5g6h Correction du bug Y
i7j8k9l Initialisation du projet
```

### Annuler des modifications non commitées

```bash
# Restaurer un fichier modifié (non stagé)
git restore <fichier>

# Déstaguer un fichier (retirer du staging area)
git restore --staged <fichier>

# Restaurer tous les fichiers modifiés
git restore .
```

### Revenir à un commit précédent (sans modifier l'historique)

`git revert` crée un **nouveau commit** qui annule les changements d'un commit existant. C'est la méthode recommandée pour les branches partagées.

```bash
# Annuler le dernier commit
git revert HEAD

# Annuler un commit spécifique
git revert a1b2c3d
```

### Réinitialiser la branche à un commit précédent

> ⚠️ **Attention** : `git reset` modifie l'historique. À utiliser uniquement sur des branches locales non partagées.

```bash
# Garder les modifications dans le répertoire de travail (soft)
git reset --soft HEAD~1

# Garder les modifications non stagées (mixed — comportement par défaut)
git reset HEAD~1

# Supprimer toutes les modifications (hard) — IRRÉVERSIBLE
git reset --hard HEAD~1

# Revenir à un commit précis
git reset --hard a1b2c3d
```

### Consulter ou restaurer un ancien état sans modifier la branche

```bash
# Inspecter l'état du projet à un commit donné
git checkout a1b2c3d

# Revenir sur la branche principale
git checkout main
```

### Résumé des commandes

| Situation | Commande recommandée |
|---|---|
| Annuler des modifications locales non commitées | `git restore <fichier>` |
| Annuler le dernier commit (branche partagée) | `git revert HEAD` |
| Supprimer le dernier commit (branche locale) | `git reset --hard HEAD~1` |
| Inspecter un ancien commit | `git checkout <hash>` |

---

## 4. Créer et utiliser des tags pour le versionnement

Les tags Git permettent de marquer des points précis dans l'historique, généralement pour les versions de release. La convention [Semantic Versioning](https://semver.org/lang/fr/) (SemVer) est recommandée : `MAJOR.MINOR.PATCH` (ex. : `v1.2.3`).

### Types de tags

| Type | Description |
|---|---|
| **Léger** | Simple pointeur vers un commit (pas de métadonnées) |
| **Annoté** | Objet Git complet avec auteur, date et message |

### Créer un tag annoté (recommandé)

```bash
# Tagger le commit courant
git tag -a v1.0.0 -m "Version 1.0.0 — première release stable"

# Tagger un commit spécifique
git tag -a v1.0.0 a1b2c3d -m "Version 1.0.0"
```

### Créer un tag léger

```bash
git tag v1.0.0
```

### Lister les tags

```bash
git tag

# Avec filtre
git tag -l "v1.*"

# Avec détails
git show v1.0.0
```

### Pousser les tags vers GitHub

```bash
# Pousser un tag spécifique
git push origin v1.0.0

# Pousser tous les tags
git push origin --tags
```

### Supprimer un tag

```bash
# Supprimer en local
git tag -d v1.0.0

# Supprimer sur le dépôt distant
git push origin --delete v1.0.0
```

### Utiliser un tag pour revenir à une version précédente

```bash
# Créer une branche à partir d'un tag pour corriger un bug
git checkout -b hotfix/v1.0.1 v1.0.0

# Ou simplement inspecter le code à ce tag (mode détaché)
git checkout v1.0.0
```

### Exemple de workflow de versionnement

```bash
# 1. Développement terminé sur la branche main
git checkout main
git pull origin main

# 2. Créer le tag de release
git tag -a v1.1.0 -m "Version 1.1.0 — ajout de la fonctionnalité X"

# 3. Pousser le tag
git push origin v1.1.0

# 4. En cas de bug critique, créer une branche hotfix depuis le tag
git checkout -b hotfix/v1.1.1 v1.1.0
# ... corriger le bug ...
git commit -am "Correction du bug critique Z"
git tag -a v1.1.1 -m "Version 1.1.1 — correction du bug Z"
git push origin hotfix/v1.1.1
git push origin v1.1.1
```

### Convention de nommage recommandée (SemVer)

- **MAJOR** (`v2.0.0`) : changements incompatibles avec les versions précédentes.
- **MINOR** (`v1.1.0`) : nouvelles fonctionnalités rétrocompatibles.
- **PATCH** (`v1.0.1`) : corrections de bugs rétrocompatibles.
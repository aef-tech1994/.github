# .github

## Table des matières

1. [Générer une clé SSH et l'ajouter à GitHub](#1-générer-une-clé-ssh-et-lajouter-à-github)
2. [Outils et logiciels à installer](#2-outils-et-logiciels-à-installer)
   - [Outils communs](#outils-communs)
   - [Node.js / Next.js / NestJS](#nodejs--nextjs--nestjs)
   - [PHP](#php)
3. [Revenir en arrière dans un projet (Git)](#3-revenir-en-arrière-dans-un-projet-git)
4. [Créer et utiliser des tags pour le versionnement](#4-créer-et-utiliser-des-tags-pour-le-versionnement)

---

## 1. Générer une clé SSH et l'ajouter à GitHub

### Étape 1 — Vérifier si une clé SSH existe déjà

```bash
ls -al ~/.ssh
```

Si des fichiers `id_ed25519` / `id_ed25519.pub` (ou `id_rsa` / `id_rsa.pub`) sont présents, vous disposez déjà d'une paire de clés.

### Étape 2 — Générer une nouvelle clé SSH

```bash
ssh-keygen -t ed25519 -C "votre@email.com"
```

> **Remarque :** Si votre système ne supporte pas Ed25519, utilisez : `ssh-keygen -t rsa -b 4096 -C "votre@email.com"`

Appuyez sur **Entrée** pour accepter l'emplacement par défaut, puis saisissez (optionnellement) une passphrase.

### Étape 3 — Démarrer l'agent SSH et ajouter la clé

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

**Sur Windows (Git Bash) :**

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

**Sur macOS**, vous pouvez également ajouter la clé au trousseau :

```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519
```

### Étape 4 — Copier la clé publique

```bash
# Linux
cat ~/.ssh/id_ed25519.pub

# macOS
pbcopy < ~/.ssh/id_ed25519.pub

# Windows (PowerShell)
Get-Content ~/.ssh/id_ed25519.pub | clip
```

### Étape 5 — Ajouter la clé à GitHub

1. Connectez-vous à [github.com](https://github.com).
2. Cliquez sur votre avatar → **Settings**.
3. Dans le menu de gauche, sélectionnez **SSH and GPG keys**.
4. Cliquez sur **New SSH key**.
5. Donnez un titre descriptif (ex. : `Mon PC pro`) et collez la clé publique dans le champ **Key**.
6. Cliquez sur **Add SSH key**.

### Étape 6 — Tester la connexion

```bash
ssh -T git@github.com
```

Vous devriez voir :

```
Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## 2. Outils et logiciels à installer

### Outils communs

| Outil | Description | Lien |
|-------|-------------|------|
| **Git** | Gestionnaire de versions | https://git-scm.com |
| **VS Code** | Éditeur de code recommandé | https://code.visualstudio.com |
| **GitHub CLI** (`gh`) | Interface CLI pour GitHub | https://cli.github.com |
| **Docker** (optionnel) | Conteneurisation | https://www.docker.com |

### Node.js / Next.js / NestJS

#### 1. Installer Node.js

Il est recommandé d'utiliser un gestionnaire de versions comme **nvm** pour gérer plusieurs versions de Node.js.

**Installation de nvm (Linux / macOS) :**

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
# Redémarrez votre terminal, puis :
nvm install --lts
nvm use --lts
```

**Windows :** Installez [nvm-windows](https://github.com/coreybutler/nvm-windows/releases) puis :

```powershell
nvm install lts
nvm use lts
```

Vérification :

```bash
node -v   # ex. v<version_lts>
npm -v    # ex. v<version>
```

#### 2. Installer pnpm ou yarn (optionnel mais recommandé)

```bash
npm install -g pnpm
# ou
npm install -g yarn
```

#### 3. Créer un projet Next.js

```bash
npx create-next-app@latest mon-projet-next
cd mon-projet-next
npm run dev
```

#### 4. Créer un projet NestJS

```bash
npm install -g @nestjs/cli
nest new mon-projet-nest
cd mon-projet-nest
npm run start:dev
```

### PHP

#### 1. Installer PHP

**Ubuntu / Debian :**

```bash
sudo apt update
sudo apt install php php-cli php-fpm php-mbstring php-xml php-curl php-zip unzip -y
php -v
```

**macOS (via Homebrew) :**

```bash
brew install php
php -v
```

**Windows :** Téléchargez PHP depuis [windows.php.net](https://windows.php.net/download/) et ajoutez-le à votre variable d'environnement `PATH`.

#### 2. Installer Composer (gestionnaire de dépendances PHP)

```bash
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php
php -r "unlink('composer-setup.php');"
sudo mv composer.phar /usr/local/bin/composer
composer --version
```

#### 3. Installer Laravel (framework PHP populaire — optionnel)

```bash
composer global require laravel/installer
laravel new mon-projet-laravel
cd mon-projet-laravel
php artisan serve
```

---

## 3. Revenir en arrière dans un projet (Git)

### Voir l'historique des commits

```bash
git log --oneline
```

Exemple de sortie :

```
a1b2c3d (HEAD -> main) feat: ajout de la page d'accueil
9f8e7d6 fix: correction du bug de connexion
3c4d5e6 Initial commit
```

### Annuler le dernier commit (sans perdre les modifications)

```bash
git reset --soft HEAD~1
```

> Les fichiers modifiés restent dans la zone de staging.

### Annuler le dernier commit (et vider le staging)

```bash
git reset --mixed HEAD~1
```

> Les fichiers modifiés restent dans le répertoire de travail mais ne sont plus en staging.

### Annuler le dernier commit (et supprimer les modifications)

```bash
git reset --hard HEAD~1
```

> ⚠️ **Attention :** Cette commande supprime définitivement les modifications non committées.

### Revenir à un commit spécifique

```bash
git checkout <hash-du-commit>
```

Pour créer une branche à partir de ce commit :

```bash
git checkout -b ma-branche-correctif <hash-du-commit>
```

### Annuler un commit déjà poussé (méthode sûre)

```bash
git revert <hash-du-commit>
git push
```

> `git revert` crée un nouveau commit qui annule les changements, sans réécrire l'historique. C'est la méthode recommandée pour les branches partagées.

### Restaurer un fichier spécifique

```bash
# Restaurer un fichier depuis le dernier commit
git checkout HEAD -- chemin/vers/le/fichier.txt

# Restaurer un fichier depuis un commit précis
git checkout <hash-du-commit> -- chemin/vers/le/fichier.txt
```

---

## 4. Créer et utiliser des tags pour le versionnement

Les tags Git permettent de marquer des points précis dans l'historique, généralement pour les releases. La convention recommandée est le [versionnement sémantique](https://semver.org/lang/fr/) : `vMAJEUR.MINEUR.CORRECTIF`.

### Créer un tag léger (lightweight)

```bash
git tag v1.0.0
```

### Créer un tag annoté (recommandé)

```bash
git tag -a v1.0.0 -m "Release version 1.0.0"
```

> Les tags annotés contiennent des métadonnées (auteur, date, message) et sont la méthode recommandée pour les releases.

### Lister les tags existants

```bash
git tag
# ou avec un filtre
git tag -l "v1.*"
```

### Pousser un tag vers GitHub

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

### Créer une release GitHub à partir d'un tag

1. Allez sur votre dépôt GitHub.
2. Cliquez sur **Releases** → **Draft a new release**.
3. Sélectionnez ou créez un tag (ex. `v1.0.0`).
4. Renseignez le titre et les notes de release.
5. Cliquez sur **Publish release**.

Vous pouvez également utiliser la CLI GitHub :

```bash
gh release create v1.0.0 --title "Version 1.0.0" --notes "Description de la release"
```

### Exemple de flux de versionnement complet

```bash
# 1. Finalisez vos modifications et committez
git add .
git commit -m "chore: prepare release v1.2.0"

# 2. Créez le tag annoté
git tag -a v1.2.0 -m "Release v1.2.0"

# 3. Poussez le commit et le tag
git push origin main
git push origin v1.2.0
```

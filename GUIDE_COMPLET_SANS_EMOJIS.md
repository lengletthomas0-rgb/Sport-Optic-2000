# GUIDE COMPLET: DE ZÉRO À EN LIGNE - Optic 2000

**Pour les DÉBUTANTS - Pas besoin d'expérience!**

---

# TABLE DES MATIÈRES

1. [PRÉREQUIS - Ce que vous devez avoir](#prérequis)
2. [PARTIE 1: Créer le projet local (5 min)](#partie-1-créer-le-projet)
3. [PARTIE 2: Copier les fichiers (5 min)](#partie-2-copier-les-fichiers)
4. [PARTIE 3: Tester en local (3 min)](#partie-3-tester-en-local)
5. [PARTIE 4: Créer repo GitHub (3 min)](#partie-4-github)
6. [PARTIE 5: Déployer sur Netlify (5 min)](#partie-5-netlify)

**Durée TOTALE: ~30 minutes**

---

# PRÉREQUIS {#prérequis}

**Assurez-vous d'avoir AVANT de commencer:**

1. **Node.js installé** 
   - Téléchargez depuis: https://nodejs.org (prenez la version "LTS")
   - Installez-le
   - Vérifiez dans le terminal/cmd:
   ```bash
   node --version
   npm --version
   ```
   Ça doit afficher un numéro (ex: v18.0.0)

2. **Un éditeur de code** (gratuit)
   - Visual Studio Code: https://code.visualstudio.com
   - Installez-le

3. **Un compte GitHub** (gratuit)
   - Allez à: https://github.com
   - Cliquez "Sign up"
   - Remplissez le formulaire
   - **Mémorisez votre username et password**

4. **Un compte Netlify** (gratuit)
   - Allez à: https://app.netlify.com
   - Cliquez "Sign up"
   - Choisissez "GitHub"
   - Autorisez Netlify

**Tous les comptes sont GRATUITS et sans carte de crédit!**

---

# PARTIE 1: CRÉER LE PROJET {#partie-1-créer-le-projet}

## Étape 1.1: Ouvrir le Terminal

**Sur Windows:**
- Appuyez sur `Windows + R`
- Tapez `cmd`
- Appuyez sur Entrée

**Sur Mac:**
- Appuyez sur `Cmd + Espace`
- Tapez `terminal`
- Appuyez sur Entrée

**Sur Linux:**
- Appuyez sur `Ctrl + Alt + T`

Vous devriez voir une fenêtre noire avec du texte et un curseur.

---

## Étape 1.2: Créer le projet Vite

**Copiez-collez cette commande entière dans le terminal:**

```bash
npm create vite@latest optic2000 -- --template react
```

Appuyez sur **Entrée**.

Attendez 10-20 secondes. Ça va télécharger des fichiers.

Répondez `y` si ça demande (puis Entrée).

---

## Étape 1.3: Entrer dans le dossier

**Copiez-collez:**

```bash
cd optic2000
```

Appuyez sur **Entrée**.

(Vous êtes maintenant DANS le dossier du projet)

---

## Étape 1.4: Installer les icônes

**Copiez-collez:**

```bash
npm install lucide-react
```

Appuyez sur **Entrée**.

Attendez 30-60 secondes. Ça installe les icônes.

---

## FIN PARTIE 1

Vous avez un **projet Vite vierge avec les dépendances**.

---

# PARTIE 2: COPIER LES FICHIERS {#partie-2-copier-les-fichiers}

**Vous avez reçu plusieurs fichiers. C'est maintenant qu'on les utilise!**

---

## Étape 2.1: Ouvrir le dossier dans VS Code

**Copiez-collez dans le terminal (toujours ouvert):**

```bash
code .
```

Appuyez sur **Entrée**.

VS Code va s'ouvrir avec votre projet.

---

## Étape 2.2: Vérifier la structure

À gauche, vous devriez voir:

```
optic2000/
├── src/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   ├── main.jsx
│   └── ...
├── index.html
├── package.json
└── ...
```

**Parfait!** On va maintenant modifier/remplacer les fichiers.

---

## Étape 2.3: Remplacer App.jsx (LE FICHIER PRINCIPAL)

**C'est le plus IMPORTANT!**

### 2.3.1 Ouvrir App.jsx

À gauche, cliquez sur `src/App.jsx`

Le fichier s'ouvre au centre avec du code.

### 2.3.2 Sélectionner tout et supprimer

Appuyez sur `Ctrl+A` (ou `Cmd+A` sur Mac)

Appuyez sur `Delete` ou `Backspace`

Tout le contenu disparaît. **C'est normal!**

### 2.3.3 Copier le nouveau contenu

Vous avez reçu un fichier appelé `App.jsx`.

Ouvrez-le (double-cliquez dessus ou copie-collez le contenu).

**Copiez tout le contenu** (Ctrl+A puis Ctrl+C)

Revenez à VS Code, dans App.jsx vide.

**Collez** (Ctrl+V)

Appuyez sur `Ctrl+S` pour **SAUVEGARDER**

```
App.jsx remplacé!
```

---

## Étape 2.4: Remplacer index.css

### 2.4.1 Ouvrir index.css

À gauche, cliquez sur `src/index.css`

### 2.4.2 Supprimer et remplacer

Appuyez sur `Ctrl+A` -> `Delete`

Vous avez reçu un fichier `index.css`.

Copiez tout le contenu -> Collez-le dans VS Code

Appuyez sur `Ctrl+S`

```
index.css remplacé!
```

---

## Étape 2.5: Remplacer index.html

### 2.5.1 Ouvrir index.html

À la racine du projet (même niveau que src/), cliquez sur `index.html`

### 2.5.2 Supprimer et remplacer

Appuyez sur `Ctrl+A` -> `Delete`

Vous avez reçu un fichier `index.html`.

Copiez le contenu -> Collez-le

Appuyez sur `Ctrl+S`

```
index.html remplacé!
```

---

## Étape 2.6: Copier vite.config.js

### 2.6.1 Vérifier s'il existe

À la racine, regardez s'il y a `vite.config.js`

**S'il existe:**
- Double-cliquez dessus
- Ctrl+A, Delete
- Copiez le contenu du fichier que vous avez reçu
- Collez-le
- Ctrl+S

**S'il n'existe pas:**
- Clic droit dans l'explorer (à gauche)
- "New File"
- Nommez-le: `vite.config.js`
- Collez le contenu
- Ctrl+S

```
vite.config.js prêt!
```

---

## Étape 2.7: Copier netlify.toml

**À la racine du projet:**

- Clic droit dans l'explorer
- "New File"
- Nommez-le: `netlify.toml` (attention à l'orthographe!)
- Collez le contenu du fichier `netlify.toml` que vous avez reçu
- Ctrl+S

```
netlify.toml créé!
```

---

## Étape 2.8: Copier .gitignore

**À la racine du projet:**

- Clic droit dans l'explorer
- "New File"
- Nommez-le: `.gitignore` (IMPORTANT: il commence par un point!)
- Collez le contenu du fichier `.gitignore` que vous avez reçu
- Ctrl+S

```
.gitignore créé!
```

---

## Étape 2.9: Remplacer package.json

**ATTENTION: Fichier crucial!**

À la racine, ouvrez `package.json`

Appuyez sur `Ctrl+A` -> `Delete`

Copiez le contenu du fichier `package.json` que vous avez reçu

Collez-le dans VS Code

Appuyez sur `Ctrl+S`

```
package.json remplacé!
```

---

## Étape 2.10: Réinstaller les dépendances

**IMPORTANT après avoir modifié package.json!**

Retournez au **TERMINAL** (où vous aviez écrit les commandes npm)

**Copiez-collez:**

```bash
npm install
```

Appuyez sur **Entrée**.

Attendez 1-2 minutes. Ça va réinstaller tout.

Vous verrez:
```
added XXX packages
```

```
Dépendances réinstallées!
```

---

## FIN PARTIE 2

Vous avez copié tous les fichiers essentiels!

---

# PARTIE 3: TESTER EN LOCAL {#partie-3-tester-en-local}

**On teste d'abord en local avant de mettre en ligne!**

---

## Étape 3.1: Lancer le serveur local

Dans le terminal:

```bash
npm run dev
```

Appuyez sur **Entrée**.

Vous devriez voir:

```
  VITE v4.x.x  ready in xxx ms

  ➜  Local:   http://localhost:5173/
  ➜  press h to show help
```

**C'est BON!**

---

## Étape 3.2: Ouvrir dans le navigateur

Copiez l'URL:
```
http://localhost:5173
```

Collez-la dans votre navigateur (Chrome, Firefox, Safari, Edge).

Appuyez sur **Entrée**.

---

## Étape 3.3: Vous devriez voir

```
OPTIC 2000

Une nouvelle vision de la vie

[Se connecter] [S'inscrire]
```

Avec des couleurs bleu et jaune.

**SI C'EST BON:** Continuez!

**SI C'EST BLANC ou erreur:** 
- Attendez 5 secondes et rechargez (Ctrl+R)
- Ou relisez les étapes 2.3 à 2.10

---

## Étape 3.4: Tester rapidement l'app

### Test 1: Inscription

1. Cliquez **"S'inscrire"**
2. Remplissez:
   - Prénom: `Test`
   - Nom: `User`
   - Email: `test@email.com`
   - Mot de passe: `Test123!`
   - Club: `AS Olympique` (dropdown)
3. Cliquez **"S'inscrire"**
4. Message vert: "Inscription réussie!"

### Test 2: Connexion

1. Email: `test@email.com`
2. Password: `Test123!`
3. Cliquez **"Se connecter"**
4. Vous voyez le **Dashboard Membre**

### Test 3: Admin (bonus)

1. Retournez à l'accueil (cliquez le logo)
2. Cliquez **"Accès admin"** (bas)
3. Email: `admin@optic2000.fr`
4. Password: `Admin123!`
5. Vous voyez le **Dashboard Admin**

---

## Étape 3.5: Arrêter le serveur

Dans le terminal:

Appuyez sur `Ctrl+C`

Vous revenez à la ligne de commande.

```
App testée en local!
```

---

## FIN PARTIE 3

Votre app fonctionne localement! Prêt pour le monde!

---

# PARTIE 4: CRÉER GITHUB REPO {#partie-4-github}

**On va sauvegarder votre code sur GitHub pour que Netlify puisse le déployer.**

---

## Étape 4.1: Initialiser Git

Dans le terminal (toujours dans optic2000/):

```bash
git init
```

Appuyez sur **Entrée**.

Message: `Initialized empty Git repository`

---

## Étape 4.2: Ajouter tous les fichiers

```bash
git add .
```

Appuyez sur **Entrée**.

(Le point signifie "tous les fichiers")

---

## Étape 4.3: Créer le premier commit

```bash
git commit -m "Initial commit - Optic 2000 MVP"
```

Appuyez sur **Entrée**.

Vous verrez:
```
create mode 100644 ...
```

---

## Étape 4.4: Créer le repo sur GitHub

1. Allez sur https://github.com
2. **Connectez-vous** avec votre compte
3. En haut à droite, cliquez le **+**
4. Sélectionnez **"New repository"**

---

## Étape 4.5: Remplir les infos

**Repository name:**
```
optic2000
```

**Description (optionnel):**
```
Plateforme de réductions Optic 2000
```

**Visibilité:** Sélectionnez **"Public"** (important pour Netlify gratuit)

**Ne cochez RIEN** (pas de README, gitignore, license)

Cliquez **"Create repository"** en bas

---

## Étape 4.6: Connecter local à GitHub

GitHub vous montre une page avec des commandes.

Cherchez la section **"push an existing repository from the command line"**

Vous verrez quelque chose comme:

```bash
git remote add origin https://github.com/VOTRE_USERNAME/optic2000.git
git branch -M main
git push -u origin main
```

**Copiez ces 3 lignes** et collez-les dans votre terminal.

Appuyez sur **Entrée** après chaque ligne (elles s'exécutent dans le terminal).

---

## Étape 4.7: Authentification GitHub

Le terminal va demander votre **username** et **password** GitHub.

**Tapez votre username** (celui que vous avez créé)

Appuyez sur **Entrée**.

**Tapez votre password** (celui que vous avez créé)

Appuyez sur **Entrée**.

(Le password ne s'affiche pas, c'est normal!)

---

## Étape 4.8: C'est uploadé!

Vous verrez:
```
Enumerating objects: XX, done.
...
To https://github.com/...
 * [new branch]      main -> main
```

**PARFAIT!** Votre code est sur GitHub!

---

## FIN PARTIE 4

GitHub a votre code. Netlify va le trouver.

---

# PARTIE 5: DÉPLOYER SUR NETLIFY {#partie-5-netlify}

**C'est maintenant qu'on met l'app EN LIGNE!**

---

## Étape 5.1: Aller sur Netlify

Ouvrez un navigateur:

```
https://app.netlify.com
```

Vous devriez être **déjà connecté** (compte créé au début).

Si pas connecté, cliquez "Log in" -> GitHub -> Autorisez.

---

## Étape 5.2: Créer un nouveau site

À gauche ou en haut, cherchez:
- **"Add new site"** ou
- **"New site from Git"** ou
- Un bouton **"+"**

Cliquez dessus.

---

## Étape 5.3: Importer depuis GitHub

Vous verrez:
```
Deploy manually
Import an existing project
```

**Cliquez sur "Import an existing project"**

---

## Étape 5.4: Choisir GitHub

Liste des fournisseurs:
```
GitHub  <- CLIQUEZ ICI
GitLab
Bitbucket
```

Netlify va demander l'autorisation. Cliquez **"Authorize Netlify"** si ça demande.

---

## Étape 5.5: Sélectionner le repo

Vous verrez une liste de vos repos GitHub:
```
optic2000  <- CLIQUEZ ICI
autres-projets
...
```

**Cliquez sur optic2000**

---

## Étape 5.6: CONFIGURATION CRUCIALE

**C'EST L'ÉTAPE LA PLUS IMPORTANTE!**

Netlify montre une page:
```
Review site configuration
```

Vous verrez 4 champs. **VÉRIFIEZ BIEN:**

### Champ 1: Owner
```
Owner: Votre Nom
```
**Laissez comme c'est**

### Champ 2: Base directory
```
Base directory: .
```
**Laissez vide ou avec juste un point (.)**

### Champ 3: Build command
**C'EST CRUCIAL!**

Vous verrez peut-être:
```
npm run build
```

**SI C'EST VIDE, TAPEZ EXACTEMENT:**
```
npm run build
```

(Copiez-collez si possible)

### Champ 4: Publish directory
**C'EST AUSSI CRUCIAL!**

Vous verrez peut-être:
```
dist
```

**SI C'EST VIDE, TAPEZ EXACTEMENT:**
```
dist
```

ATTENTION: C'est `dist` pas `build` ou autre!

---

## Étape 5.7: Vérification finale

Avant de cliquer, vérifiez:

```
Owner:                  Votre nom
Base directory:         . (ou vide)
Build command:          npm run build
Publish directory:      dist
Branch:                 main
```

**TOUT BON?**

---

## Étape 5.8: DÉPLOYER!

**Cliquez le gros bouton vert:**
```
[Deploy site]
```

---

## Étape 5.9: ATTENDRE (3-5 MINUTES)

Vous verrez un écran:

```
Building...
████████░░░░░░░░░░ 45%
```

**NE FERMEZ PAS L'ONGLET!**

C'est normal si ça prend 3-5 minutes.

Netlify fait:
1. Clone votre code GitHub
2. Installe les dépendances (`npm install`)
3. Compile l'app (`npm run build`)
4. Upload sur les serveurs

---

## Étape 5.10: VOUS ÊTES LIVE!

Après quelques minutes, vous verrez:

```
Site is live!
```

ou

```
Deploy complete
```

Avec un lien:
```
https://optic2000-abc123.netlify.app
```

---

## Étape 5.11: OUVRIR VOTRE APP!

**Cliquez sur ce lien!**

Vous devriez voir:

```
OPTIC 2000

Une nouvelle vision de la vie

[Se connecter] [S'inscrire]
```

**VOTRE APP EST EN LIGNE!**

---

## Étape 5.12: TESTER EN PRODUCTION

Testez rapidement:

1. Cliquez **"S'inscrire"**
2. Créez un compte
3. Connectez-vous
4. Voyez le dashboard

**TOUT FONCTIONNE?**

---

## FIN PARTIE 5

**FÉLICITATIONS!**

Votre application Optic 2000 est **EN LIGNE** et **GRATUITE!**

---

# RÉSUMÉ FINAL

## Vous avez accompli:

1. Créé un projet React avec Vite
2. Copié tous les fichiers essentiels
3. Testé en local
4. Créé un repo GitHub
5. Déployé sur Netlify
6. Votre app est EN LIGNE

## Votre app est accessible via:

```
https://optic2000-abc123.netlify.app
```

**Vous pouvez la partager!** Amis, famille, clients, réseaux sociaux!

---

# COMMENT FAIRE DES MISES À JOUR?

C'est **super facile!**

### Quand vous changez du code localement:

```bash
# 1. Dans le terminal, faites:
git add .
git commit -m "Description du changement"
git push
```

**C'EST TOUT!**

Netlify détecte automatiquement et redéploie en 2-3 minutes.

**Aucun clic sur Netlify!**

---

# BONUS: Changer le nom du site

Par défaut:
```
https://optic2000-abc123.netlify.app
```

Vous pouvez le changer en:
```
https://optic2000-gratuit.netlify.app
```

### Comment:

1. Sur Netlify, allez dans **Site settings**
2. Cliquez **"Change site name"**
3. Tapez le nouveau nom (sans espaces)
4. Cliquez **"Save"**

**Nouveau lien généré!**

---

# C'EST VRAIMENT GRATUIT?

**OUI! 100% GRATUIT!**

- Domaine gratuit (.netlify.app)
- SSL/HTTPS gratuit (sécurisé)
- Déploiements illimités
- Bande passante généreuse
- 0 euros tant que vous utilisez les features de base

Netlify offre généreusement pour les petits projets!

---

# DÉPANNAGE RAPIDE

### "Build failed"

1. Sur Netlify, cliquez **"Deploys"**
2. Cliquez sur la build **rouge**
3. Scroll down et lisez les **logs**

Les erreurs les plus courantes:

**"Build command not found"**
-> Vérifiez que `npm run build` est dans le champ Build command

**"dist not found"**
-> Vérifiez que `dist` est exactement dans Publish directory (pas `build`!)

**"Module not found"**
-> Vous avez oublié de copier un fichier. Vérifiez que App.jsx, package.json, etc. existent en local

### "Site is loading forever"

Attendez 5 minutes de plus. Netlify peut être lent.

Si toujours blanc après 10 min:
1. Sur Netlify -> "Deploys"
2. Cliquez **"Trigger deploy"** -> "Deploy site"
3. Attendez 3 min

### "Page blanche"

1. Ouvrez la console (F12 -> Console)
2. Regardez les erreurs rouges
3. Videz le cache (Ctrl+Shift+Delete)
4. Rechargez (Ctrl+R)

### "Données disparaissent"

C'est normal! Les données se sauvegardent dans votre navigateur (localStorage).

Quand vous videz le cache -> Données effacées.

(En phase 2 avec Firebase, ce ne sera plus le cas)

---

# QUESTIONS FRÉQUENTES

**Q: C'est vraiment gratuit?**
A: Oui! Netlify offre généreusement. 0 euros pour les petits projets.

**Q: Combien de temps avant c'est live?**
A: 3-5 minutes après cliquer "Deploy site".

**Q: Je peux changer le code après?**
A: Oui! Changez localement -> `git push` -> Netlify redéploie (2-3 min).

**Q: Mes données sont où?**
A: Dans votre navigateur (localStorage). Videz cache = données perdues.

**Q: Où est stockée mon app?**
A: Sur les serveurs Netlify (mondialement distribué).

**Q: Je peux ajouter un domaine perso?**
A: Oui! Achetez un domaine -> Netlify Settings -> Domain management (24-48h).

**Q: C'est sécurisé?**
A: Oui! HTTPS/SSL inclus gratuitement.

**Q: Et la phase 2 (Firebase)?**
A: Même domaine, juste remplacer localStorage par Firebase.

---

# VOUS AVEZ RÉUSSI!

Vous avez créé une **application React complète** et l'avez **déployée en ligne**, **gratuitement**, en **30 minutes!**

C'est ce que font les vrais développeurs!

---

# BESOIN D'AIDE?

- Relisez cette page
- Vérifiez les CHECKLIST ci-dessous
- Regardez les logs Netlify (Deploys tab)
- Les erreurs Netlify disent presque toujours ce qui ne va pas

---

# CHECKLIST FINALE

Avant de commencer:
- [ ] Node.js installé
- [ ] VS Code installé
- [ ] Compte GitHub créé
- [ ] Compte Netlify créé

PARTIE 1 (Créer projet):
- [ ] `npm create vite...` exécuté
- [ ] `cd optic2000` exécuté
- [ ] `npm install lucide-react` exécuté

PARTIE 2 (Copier fichiers):
- [ ] App.jsx copié dans src/
- [ ] index.css copié dans src/
- [ ] index.html copié à la racine
- [ ] vite.config.js copié à la racine
- [ ] package.json remplacé à la racine
- [ ] netlify.toml créé à la racine
- [ ] .gitignore créé à la racine
- [ ] `npm install` exécuté

PARTIE 3 (Tester local):
- [ ] `npm run dev` fonctionne
- [ ] Vous voyez l'app à localhost:5173
- [ ] Inscription fonctionne
- [ ] Connexion fonctionne

PARTIE 4 (GitHub):
- [ ] `git init` exécuté
- [ ] `git add .` exécuté
- [ ] `git commit` exécuté
- [ ] Repo créé sur GitHub
- [ ] Code poussé (`git push`)

PARTIE 5 (Netlify):
- [ ] Site créé sur Netlify
- [ ] Build command: `npm run build`
- [ ] Publish directory: `dist`
- [ ] "Deploy site" cliqué
- [ ] Attendu 3-5 minutes
- [ ] App live à https://optic2000-xxxx.netlify.app
- [ ] Testé inscription/connexion en ligne

---

# RÉSUMÉ POUR LES IMPATIENTS

```
1. npm create vite@latest optic2000 -- --template react
2. cd optic2000
3. npm install lucide-react
4. Copier App.jsx dans src/
5. Copier index.css dans src/
6. Copier index.html à la racine
7. Copier vite.config.js à la racine
8. Remplacer package.json à la racine
9. npm install
10. npm run dev -> Tester en local
11. git init
12. git add .
13. git commit -m "Initial commit"
14. Créer repo GitHub
15. git remote add origin https://github.com/USERNAME/optic2000.git
16. git branch -M main
17. git push -u origin main
18. Aller sur https://app.netlify.com
19. "Import an existing project" -> GitHub
20. Sélectionner optic2000
21. Vérifier: Build = "npm run build", Publish = "dist"
22. "Deploy site"
23. Attendre 3-5 min
24. Cliquer le lien
25. LIVE!
```

---

**BONNE CHANCE!**

Votre app est officiellement en ligne!

Vous êtes un développeur!

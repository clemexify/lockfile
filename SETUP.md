# Mise en ligne sur GitHub

Guide pas-à-pas pour pusher Lockfile sur ton compte GitHub.

---

## ⚠️ Important : GitHub Pages et repos privés

**GitHub Pages ne fonctionne pas gratuitement sur les repos privés.** Trois options :

| Option | Coût | Avantage | Inconvénient |
|---|---|---|---|
| **A.** Repo public | Gratuit | URL live `username.github.io/lockfile` | Code visible (cohérent avec l'argument open-source) |
| **B.** Repo privé + GitHub Pro | 4 €/mois | Privé + Pages | Coût mensuel |
| **C.** Repo privé + Netlify/Vercel | Gratuit | Privé + URL live | Plateforme externe |

Tu peux aussi commencer en privé pour iterer tranquillement, puis passer en public quand tu seras prêt à montrer le code.

---

## 🚀 Étape 1 — Créer le repo sur GitHub

1. Va sur [github.com/new](https://github.com/new)
2. **Repository name** : `lockfile`
3. **Description** (optionnel) : `Le convertisseur qui ne lit jamais vos fichiers. Conversion 100% locale dans le navigateur.`
4. **Visibility** : Privé (pour l'instant)
5. ⚠️ **Ne coche PAS** "Add a README", "Add .gitignore", ni "Choose a license" — on les a déjà
6. Clique "Create repository"

GitHub te montrera ensuite des commandes — ignore-les et utilise celles ci-dessous (plus complètes).

---

## 🚀 Étape 2 — Pusher le code (depuis ton terminal)

Ouvre un terminal dans le dossier où tu auras décompressé `lockfile.zip` (ou directement dans le dossier `lockfile/`).

### Si c'est ton premier dépôt sur cet ordinateur

```bash
# Configurer ton identité Git (à faire une seule fois)
git config --global user.name "Ton Nom"
git config --global user.email "ton.email@example.com"
```

### Initialiser et pusher

```bash
# Aller dans le dossier
cd lockfile

# Initialiser git
git init

# Ajouter tous les fichiers
git add .

# Premier commit
git commit -m "Initial commit — Lockfile MVP avec conversions locales"

# Renommer la branche en main (convention moderne)
git branch -M main

# Lier au repo distant (REMPLACE <ton-username> par ton nom GitHub)
git remote add origin https://github.com/<ton-username>/lockfile.git

# Pusher
git push -u origin main
```

Si on te demande tes identifiants, **n'utilise PAS ton mot de passe GitHub** — depuis 2021, GitHub n'accepte plus que les *Personal Access Tokens* :
- Va sur [github.com/settings/tokens](https://github.com/settings/tokens)
- "Generate new token (classic)" → coche `repo` → génère
- Copie le token et utilise-le comme mot de passe au prompt

Plus simple : installe **[GitHub CLI](https://cli.github.com/)** (`brew install gh` sur Mac), puis `gh auth login` → tout devient automatique.

---

## 🌐 Étape 3 — Activer GitHub Pages (si tu passes en public)

> Si ton repo est privé sans GitHub Pro, saute à l'étape 4.

1. Sur la page du repo, va dans **Settings** → **Pages** (menu de gauche)
2. **Source** : sélectionne **"GitHub Actions"**
3. Le workflow `.github/workflows/pages.yml` se déclenchera automatiquement
4. Attends ~1 minute, puis ton site sera live à :
   ```
   https://<ton-username>.github.io/lockfile/
   ```

Pour voir le statut du déploiement : onglet **Actions** du repo.

---

## 🌐 Étape 4 — Alternative : déployer sur Netlify (repo privé OK et gratuit)

Si tu veux garder le repo privé sans payer :

1. Va sur [netlify.com](https://netlify.com), inscris-toi avec ton compte GitHub
2. "Add new site" → "Import an existing project" → choisis GitHub
3. Sélectionne `lockfile`
4. Build settings : laisse tout vide (rien à compiler)
   - **Build command** : (vide)
   - **Publish directory** : `.` (point)
5. "Deploy site"

Tu obtiens une URL du genre `https://random-name-12345.netlify.app` que tu peux personnaliser.

Vercel fonctionne pareil ([vercel.com/new](https://vercel.com/new)).

---

## 📝 Étape 5 — Workflow quotidien

Une fois en place, à chaque modification :

```bash
# Voir ce qui a changé
git status

# Ajouter les modifs
git add .

# Committer
git commit -m "Description claire de ce qui a changé"

# Pusher
git push
```

Si GitHub Pages est activé, le déploiement se fait automatiquement en ~1 minute après chaque push.

---

## 🔧 Personnalisations recommandées avant de rendre public

Avant de passer le repo en public, pense à :

- [ ] Ouvrir `README.md` et remplacer `<votre-username>` par ton vrai username GitHub dans la section "Lancer localement"
- [ ] Vérifier que `LICENSE` est bien à ton nom (ou laisse "Lockfile contributors" si tu préfères collectif)
- [ ] Ajouter une description courte et des topics dans Settings → General du repo
  - Topics suggérés : `file-conversion`, `pdf`, `webassembly`, `privacy`, `client-side`, `no-upload`
- [ ] Ajouter une URL de site dans le panneau de droite du repo (une fois Pages activé)

---

## 🆘 Problèmes fréquents

**"Repository not found" au push**
→ Vérifie que tu as bien créé le repo sur GitHub avant de pusher, et que l'URL dans `git remote add origin ...` est correcte.

**"Permission denied (publickey)"**
→ Tu utilises l'URL SSH au lieu de HTTPS. Soit configure une clé SSH (`ssh-keygen` + ajout sur GitHub), soit change l'URL en HTTPS :
```bash
git remote set-url origin https://github.com/<ton-username>/lockfile.git
```

**Le workflow Pages échoue avec "Pages site not yet created"**
→ Va dans Settings → Pages et sélectionne "GitHub Actions" comme source, puis relance le workflow depuis l'onglet Actions.

**Le site se charge mais les conversions ne marchent pas**
→ Ouvre la console du navigateur (F12). Si tu vois des erreurs CORS sur les CDN, c'est que tu ouvres `index.html` directement sans serveur. Lance `python3 -m http.server 8000` dans le dossier et accède via `http://localhost:8000`.

---

Bonne mise en ligne 🚀

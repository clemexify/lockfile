# Lockfile

> **Le convertisseur qui ne lit jamais vos fichiers.**
> Conversion 100% locale dans le navigateur. Pas d'upload. Pas de pub. Pas de limites cachées. Pas de compte.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Status](https://img.shields.io/badge/status-beta-orange.svg)](#)
[![Made in Europe](https://img.shields.io/badge/made%20in-Europe-blue.svg)](#)

---

## Pourquoi ce projet existe

En mars 2025, le **FBI Denver Field Office** a émis une alerte officielle : de nombreux convertisseurs de fichiers en ligne gratuits installent des malwares (ransomware, vol de credentials, crypto-stealers).

Pendant ce temps, le marché concentre **300+ millions de visites mensuelles** sur quelques acteurs (iLovePDF ~217M/mois, Smallpdf ~34M, CloudConvert ~20M…) qui **uploadent tous vos fichiers sur leurs serveurs**, même pour des conversions triviales qui pourraient se faire en local.

Lockfile inverse l'approche : **les fichiers ne quittent jamais votre appareil**. Tout tourne dans votre navigateur grâce à WebAssembly et des bibliothèques compilées côté client.

C'est techniquement vérifiable : ouvrez l'inspecteur de votre navigateur (F12), onglet Réseau, lancez une conversion. Aucune requête sortante.

---

## Proposition de valeur

| Pilier | Concrétisation |
|---|---|
| 🔒 **Privacy-first** | WebAssembly → traitement local pour la majorité des conversions |
| ⚡ **Vitesse réelle** | Pas d'upload réseau = instantané. Pas de file d'attente. |
| 🧹 **Zéro pub, zéro friction** | Pas de bannières, pas de pop-up upgrade, pas de compte requis |
| 🎨 **UX premium** | 1 zone unique drag-and-drop, format détecté automatiquement, batch par défaut |

---

## Conversions disponibles

### ◆ 100% local (dans le navigateur)

- **Images** : JPG ⇌ PNG ⇌ WEBP, GIF/BMP en entrée → Canvas API
- **HEIC/HEIF → JPG/PNG** (photos iPhone) → heic2any
- **Image → PDF** (JPG, PNG, WEBP, GIF, BMP) → jsPDF
- **PDF → JPG/PNG** (première page) → PDF.js
- **Fusion de PDF** (multi-fichiers, ordre personnalisable par drag) → pdf-lib
- **Division de PDF** (par plages ou page-par-page) → pdf-lib
- **CSV ⇌ XLSX** (+ XLS, TSV en entrée) → SheetJS

### ◌ À venir

- Compression PDF (3 niveaux) — Q2 2026
- Rotation / suppression de pages PDF — Q2 2026
- OCR basique multi-langue — Q2 2026 (tesseract.js)
- Audio MP3 ⇌ WAV ⇌ OGG ⇌ M4A — Q2 2026 (ffmpeg.wasm)
- MP4 → MP3 (extraction audio) — Q3 2026

### ◇ Nécessitent du serveur (à venir, marqués honnêtement)

- PDF ⇌ Word (.docx) — Q3 2026 (LibreOffice headless)
- PowerPoint ⇌ PDF — Q3 2026
- Conversion vidéo (MP4/MOV/AVI/MKV) — Q4 2026
- Compression vidéo — Q4 2026
- OCR avancé multi-langue + structure de tableaux — Q3 2026

---

## Stack technique

Aucun build step. Un seul fichier HTML autonome qui charge des bibliothèques depuis un CDN :

| Bibliothèque | Usage | Poids |
|---|---|---|
| [pdf-lib](https://github.com/Hopding/pdf-lib) | Manipulation PDF (fusion, split) | ~300 Ko |
| [PDF.js](https://mozilla.github.io/pdf.js/) | Lecture/rendu PDF | ~250 Ko |
| [jsPDF](https://github.com/parallax/jsPDF) | Génération PDF depuis images | ~360 Ko |
| [SheetJS](https://sheetjs.com/) | CSV ⇌ XLSX | ~860 Ko |
| [heic2any](https://github.com/alexcorvi/heic2any) | HEIC → JPG/PNG | ~600 Ko |

**Total :** ~2,4 Mo de libs, chargées en parallèle. Toutes open-source (MIT/Apache). Aucune télémétrie.

Le design utilise les fonts Google [Fraunces](https://fonts.google.com/specimen/Fraunces) (display) et [IBM Plex](https://fonts.google.com/specimen/IBM+Plex+Sans) (texte/mono).

---

## Lancer localement

```bash
git clone https://github.com/<votre-username>/lockfile.git
cd lockfile

# Option 1 : ouvrir directement (certaines fonctions de drag/paste peuvent être limitées sur file://)
open index.html

# Option 2 : avec un serveur local (recommandé)
python3 -m http.server 8000
# puis http://localhost:8000

# Option 3 : avec Node
npx serve .
```

---

## Structure du projet

```
lockfile/
├── index.html              # L'application complète (HTML + CSS + JS)
├── README.md               # Ce fichier
├── LICENSE                 # MIT
├── .gitignore
└── .github/
    └── workflows/
        └── pages.yml       # Déploiement auto sur GitHub Pages
```

> **Note** : pour l'instant tout est dans un seul `index.html` pour faciliter l'audit et le déploiement. Une refacto en modules ES (sans build step lourd) est prévue quand le scope dépassera les 3000 lignes.

---

## Audit & vérification

C'est l'argument central du projet — vous ne devez **pas** nous croire sur parole, vous devez vérifier.

### Vérifier qu'aucun fichier n'est uploadé

1. Ouvrez `index.html` dans Chrome/Firefox
2. Ouvrez l'inspecteur (F12) → onglet **Network**
3. Cochez "Preserve log" et videz le journal
4. Déposez un fichier et lancez une conversion
5. Filtrez par `XHR/Fetch` — vous ne verrez **aucune** requête sortante vers un serveur de conversion

Les seules requêtes réseau initiales chargent les bibliothèques de conversion depuis les CDN. Une fois en cache, le site fonctionne hors-ligne.

### Vérifier le code source

Tout le code de conversion est dans `index.html`, dans les fonctions `convertFile`, `mergePDFs`, `splitPdf`, etc. Aucune obfuscation, aucun appel API caché. Les seules variables externes sont les bibliothèques cataloguées ci-dessus.

---

## Roadmap

- [x] Conversion d'images (JPG/PNG/WEBP)
- [x] HEIC → JPG/PNG
- [x] Image → PDF
- [x] PDF → JPG/PNG (1ère page)
- [x] Fusion de PDF (drag-and-drop pour réordonner)
- [x] Division de PDF (par plages / page-par-page)
- [x] CSV ⇌ XLSX
- [ ] Compression PDF (3 niveaux)
- [ ] PDF multi-pages → ZIP d'images
- [ ] Audio MP3/WAV/OGG (ffmpeg.wasm)
- [ ] OCR basique (tesseract.js)
- [ ] Pages SEO individuelles (`/heic-to-jpg`, `/jpg-to-pdf`, etc.)
- [ ] Service Worker pour fonctionnement vraiment hors-ligne
- [ ] App desktop (Tauri ou Electron)
- [ ] Extension Chrome/Firefox

---

## Licence

[MIT](LICENSE) — fais-en ce que tu veux, mais ne supprime pas la notice de copyright.

---

## Contact

- Issues : utilise l'onglet [Issues](../../issues) de ce dépôt
- Sécurité : pour signaler une vulnérabilité, ouvre une issue privée plutôt que publique

---

*Lockfile est un projet indépendant, sans investisseurs, sans publicité, sans télémétrie.*

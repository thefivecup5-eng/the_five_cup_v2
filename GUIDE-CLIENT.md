# 🏆 The 5 Cup — Guide d'administration v2

---

## 🗂️ Structure du projet

```
the-5-cup/
├── public/
│   └── assets/
│       └── logos-sans-fond/
│           └── Lgo-T5C-blanc.png       ← VOTRE LOGO ICI
├── src/
│   ├── layouts/
│   │   └── Layout.astro                ← Structure HTML globale + polices
│   ├── components/
│   │   ├── Header.astro                ← Menu navigation + burger mobile
│   │   ├── HeroSection.astro           ← Bannière principale
│   │   ├── MarqueeBanner.astro         ← Bandeaux de texte animés
│   │   ├── CountdownTimer.astro        ← Compte à rebours
│   │   ├── PoulesSection.astro         ← Les 3 poules + statistiques
│   │   ├── CTASection.astro            ← Section inscription
│   │   └── Footer.astro                ← Pied de page
│   └── pages/
│       ├── index.astro                 ← Page d'accueil
│       ├── competition.astro           ← Page compétition
│       └── social.astro                ← Page Instagram
├── tailwind.config.mjs                 ← Couleurs & polices
└── package.json
```

---

## 🚀 Démarrage rapide

```bash
npm install
npm run dev
# → http://localhost:4321
```

Pour publier :
```bash
npm run build
```

---

## ✏️ Modifications courantes

### Changer le lien billetterie

Dans **TOUS les fichiers** suivants, remplacez la valeur de `TICKET_LINK` :

- `src/components/Header.astro` (ligne 2)
- `src/components/HeroSection.astro` (ligne 2)
- `src/components/CTASection.astro` (ligne 2)
- `src/pages/competition.astro` (ligne 5)

```js
const TICKET_LINK = "https://votre-nouveau-lien.com";
```

### Changer la date

Fichier : `src/components/CountdownTimer.astro`

```js
const targetDate = new Date('2026-04-25T09:00:00');
//                           ANNÉE-MOIS-JOUR à HEURE
```

### Modifier le texte des bandeaux animés

Dans chaque `<MarqueeBanner />` de `src/pages/index.astro`, modifiez la prop `items` :

```astro
<MarqueeBanner
  items={['MOT 1', 'MOT 2', 'MOT 3']}
  bgColor="#043927"
  textColor="#C9A84C"
  reverse={false}
/>
```

Paramètres disponibles :
- `items` : liste des mots/phrases à afficher
- `bgColor` : couleur de fond (HEX)
- `textColor` : couleur du texte (HEX)
- `reverse` : `true` pour inverser la direction

### Modifier les poules et équipes

Fichier : `src/pages/competition.astro`

```js
const teamsByPoule = {
  terre: ['Nom Équipe 1', 'Nom Équipe 2', 'Nom Équipe 3', ...],
  air:   ['Nom Équipe 6', ...],
  eau:   ['Nom Équipe 11', ...],
};
```

---

## 🖼️ Changer le logo

1. Prépare ton logo en **PNG fond transparent** (max 100 Ko)
2. Remplace le fichier : `public/assets/logos-sans-fond/Lgo-T5C-blanc.png`
3. Garde **exactement le même nom** de fichier

Si tu veux un nom différent, modifie ces deux lignes :
- `src/components/Header.astro` : `src="/assets/logos-sans-fond/TON-LOGO.png"`
- `src/components/Footer.astro` : `src="/assets/logos-sans-fond/TON-LOGO.png"`

---

## 🎨 Identité visuelle

### Couleurs (fichier `tailwind.config.mjs` + CSS global dans `Layout.astro`)

| Couleur | HEX | Usage |
|---|---|---|
| Vert bouteille | `#043927` | Boutons, header, footer, sections |
| Or | `#C9A84C` | Accents, textes importants |
| Crème | `#F5F0E8` | Texte principal |
| Noir | `#0a0a0a` | Fond principal |

### Polices

| Police | Usage | Source |
|---|---|---|
| **Syne 800** | Titres, boutons | Google Fonts |
| Archivo | Corps de texte | Google Fonts |

### Boutons

Tous les boutons sont **parfaitement rectangulaires** (`border-radius: 0`).

Classes disponibles :
- `.btn.btn-primary` → Vert bouteille `#043927`
- `.btn.btn-gold` → Or `#C9A84C`
- `.btn.btn-outline` → Transparent avec bordure

---

## 📱 Menu mobile (burger)

Le menu burger s'ouvre automatiquement sur mobile (< 768px).
- Clic sur ☰ → ouverture du menu plein écran
- Clic sur un lien → fermeture automatique
- Touche `Échap` → fermeture

---

## 📞 Contact & infos à mettre à jour

Fichier : `src/components/Footer.astro`

- Email : `thefivecup5@gmail.com`
- Téléphone : `06 34 82 92 83`
- Adresse : `UrbanSoccer Toulouse Sept Deniers, 2 Rue de l'Égalité, 31200 Toulouse`
- Instagram : `https://instagram.com/the5cup`

---

## ⚠️ Réseaux sociaux

**Instagram uniquement.** Facebook, Twitter/X, LinkedIn et TikTok ont été supprimés de tout le site (Header, Footer, page Réseaux).

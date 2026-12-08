# Textures Rares 4000×400 & Mini — Site statique hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « Texture_Rare_4000X400_Et_Mini_B »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/Texture_Rare_4000X400_Et_Mini_B/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · code : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 21 · code : 1 · sous-dossiers (non versionnés) : 20 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Galerie web **100 % hors-ligne**, en HTML/CSS/JS pur (aucun framework), navigable
directement depuis le système de fichiers (`file://`) par double-clic. Thème *disco*
(argent, violet, rose, bleu). Langue : français. Encodage : UTF-8 sans BOM.

---

## 1. Ouverture locale

**Double-cliquez sur [`index.html`](index.html)** à la racine du dossier.
Aucune connexion Internet n'est requise : toutes les pages, le CSS et le JavaScript
sont autonomes. Les ressources externes (cf. §5) ne sont qu'un *bonus* et échouent
silencieusement sans casser l'affichage.

Navigateurs testés / cibles : Chrome, Firefox, Edge récents (≤ 2 ans).

---

## 2. Structure du site

```
.
├── index.html                      ← accueil racine (21 tuiles : hub + 20 galeries + musique)
├── image/
│   ├── index.html                  ← hub des 20 collections de textures
│   ├── 10_Rust/index.html          ← une galerie par collection
│   │   ├── 000/                     (images pleine résolution — source)
│   │   └── 1/                       (vignettes « mini » — source)
│   ├── 10_Sketch/index.html
│   ├── …                            (18 autres collections)
│   └── 16_Dust_Dirt_Overlay/index.html
├── musique/
│   ├── index.html                  ← lecteur audio (7 pistes, fenêtre dédiée)
│   └── Musique (1..7).mp3
├── README.md                       ← ce fichier
└── _menu_targets.json              ← mémo de mapping du menu (HORS livrable, préfixe _)
```

23 pages HTML générées : **1** accueil + **1** hub + **20** galeries + **1** musique.

### Collections (273 images au total)

| Images | Collection | Images | Collection |
|-------:|------------|-------:|------------|
| 10 | 10_Rust | 12 | 12_Silver_Grey_Stone |
| 10 | 10_Sketch | 14 | 14_Foiler_Gold_Set |
| 10 | 10_Tree_Trunk_Stump | 14 | 14_Hallowen_Brush_Clipart |
| 10 | 10_Wallpaper | 14 | 14_Hallowen_Vampire_Brush_Clipart |
| 10 | 10_Watercolor | 14 | 14_Sand |
| 11 | 11_Earthy | 14 | 14_Spooky |
| 21 | 11_Peinturer | 15 | 15_Hallow |
| 12 | 12_Bokeh_Overlay | 15 | 15_Tissue_pack_P86 |
| 12 | 12_Frosted_Glass_Space | 15 | 15_Wood_Planks |
| 24 | 12_Green_Foil_Backgrounds | 16 | 16_Dust_Dirt_Overlay |

> **Vignettes.** Quand le dossier `1/` correspond bijectivement (1 mini ↔ 1 image
> pleine, par numéro), la grille affiche les minis (chargement léger) et la loupe
> ouvre l'image pleine. Sinon (doublons ou décompte différent : `12_Green_Foil`,
> `14_Spooky`, `15_Tissue_pack`, `16_Dust`), l'image pleine sert aussi de vignette.

---

## 3. Fonctionnalités

### Trois menus (centrés, ordre fixe sur **chaque** page)
1. **Menu principal** (`nav.main-menu`) — 11 entrées vers le site Pascal Delfosse
   (ouverture `target="_blank"`). Voir la table §6.
2. **Menu social** (`nav.social-menu`) — Pinterest, Flickr, Tumblr, X, YouTube.
3. **Barre d'outils** (`header.toolbar`) — 4 boutons :
   - **Musique** : ouvre `musique/index.html` dans une fenêtre dédiée
     (`window.open`, 480×380, nom fixe `lecteurMusique` → réutilisée, l'audio
     persiste pendant la navigation).
   - **Police** : cycle de **5 polices** (Special Elite → Courier → Georgia →
     Trebuchet → Verdana), mémorisé dans `localStorage["font-idx"]`. Le bouton
     affiche la police courante.
   - **Accueil** : lien relatif vers l'accueil racine.
   - **Mode clair / sombre** : bascule `data-theme` sur `<html>`, mémorisée dans
     `localStorage["theme"]`.

> *Centrage — triple verrouillage (§8.4 du cahier des charges)* : règle CSS
> `!important` (sélecteurs `body>nav.X`), attribut `style=""` en ligne sur chaque
> menu, et application JS unique au chargement via
> `element.style.setProperty(prop,val,'important')`. Aucun `MutationObserver`,
> aucun `cssText +=`, aucun `setInterval`.

### Galeries
- Grille adaptative `repeat(auto-fill, minmax(180px,1fr))`.
- Sous chaque image : **nom de fichier**, **taille** (Ko/Mo) et **dimensions**
  (lues dans l'en-tête PNG/JPEG quand disponibles, sinon omises).
- **Loupe (lightbox)** plein écran : clic sur une vignette pour agrandir,
  flèches ‹ › (ou ←/→ clavier) pour naviguer, ✕ ou **Échap** pour fermer,
  clic sur le fond pour fermer. Les images pleines (souvent 10–20 Mo) ne sont
  chargées qu'à l'ouverture de la loupe.

### Lecteur musique
7 pistes `.mp3`, balise `<audio preload="none">` (économie de bande passante),
liste cliquable, enchaînement automatique, piste en cours surlignée.

### Variation visuelle
Chaque page tire une variante déterministe (forme des tuiles via `clip-path` —
cercle, hexagone, losange, trapèze, rectangle, carré ; dégradé d'en-tête ; motif
de fond). Animations légères ≤ 300 ms ; seule animation infinie : le dégradé du
bouton **Musique** (accent décoratif unique autorisé).

### JavaScript (règles dures)
Un **seul** écouteur `click` délégué sur `document` (inspecte `data-action` en
remontant `parentNode`) + un écouteur `keydown` pour la loupe. Robuste face aux
réécritures du DOM par un script externe. `localStorage` toujours dans `try/catch`
(certains navigateurs le bloquent en `file://`).

---

## 4. Curseurs (`.cur` / `.ani`)

Aucun dossier de curseurs n'a été détecté dans cette arborescence — section sans
objet ici. (Le générateur sait produire une page de téléchargement + instructions
d'installation Windows le cas échéant.)

---

## 5. Ressources externes — échec silencieux

Injectées dans le `<head>` de chaque page, toutes non bloquantes :

| Ressource | Rôle | Verdict pré-flight (§4) |
|-----------|------|--------------------------|
| `Site_Web/style.css`, `basedusite.css` | styles bonus | **gardés** (`onerror="this.remove()"`) — aucune règle ne casse la mise en page ; le triple verrouillage de centrage prime de toute façon |
| `Site_Web/script.js` | icônes SVG + ripple sur le menu social, titre auto, canonical | **gardé** — ne touche que `.social-menu a` ; son `MutationObserver` est auto-borné par un drapeau `dataset` (pas de boucle) ; ne touche pas la barre d'outils |
| `Site_Web/menu.js` | injection d'un menu | **EXCLU** — exécute `header.innerHTML = … + header.innerHTML`, ce qui recrée les nœuds de la barre d'outils et y injecte un menu en double. Le menu principal est donc reproduit en HTML inline. |
| `favicondepascal.png` / `.ico`, `<link rel=canonical>` | favicon, canonical | gardés |

Hors-ligne (ou si `filedn.eu` est bloqué) ces ressources échouent sans erreur :
vérifié en supprimant les 6 nœuds externes — les 3 menus restent centrés et toutes
les fonctions (thème, police, loupe, musique) continuent de marcher (tout est
inline). Aucune erreur console.

---

## 6. Menu principal — table de mapping (traçabilité §4 bis)

Vérifiée le **2026-06-01** : `index_links.js` (catalogue réel du site) lu intégralement,
chaque URL testée → **HTTP 200**. Source de vérité persistée dans `_menu_targets.json`.

| # | Label | URL (`https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/…`) | HTTP | Source |
|--:|-------|------------------------------------------------------|:----:|--------|
| 1 | Accueil | `index.html` | 200 | racine |
| 2 | Menu Rapide | `index.html` | 200 | **repli racine** (aucun équivalent réel) |
| 3 | Aleatoire | `sitealeatoire/index.html` | 200 | index_links.js |
| 4 | Mes Bannieres | `Les_Bannieres_De_Pascal/index.html` | 200 | index_links.js |
| 5 | Musique Pascal | `La_Musique_Libre/index.html` | 200 | index_links.js |
| 6 | Menu Sociaux | `menusociaux/index.html` | 200 | index_links.js |
| 7 | Mon Arts | `Les_Toiles_De_Pascal/index.html` | 200 | index_links.js |
| 8 | Video en ligne | `Video_En_Ligne/index.html` | 200 | index_links.js |
| 9 | Clips Video | `clipenligne/index.html` | 200 | index_links.js |
| 10 | Folie De Pascal | `Index_De_Folie_De_Pascal/index.html` | 200 | index_links.js |
| 11 | Illution Optique | `300_illusions_Optiques/index.html` | 200 | index_links.js |

**11/11 raccordés (HTTP 200).** Les URL ne sont jamais construites par concaténation
du label ; elles proviennent exclusivement de cette table vérifiée.

---

## 7. Récapitulatif chiffré

- **Collections** : 20 (+ 1 hub textures + 1 musique)
- **Pages HTML** : 23
- **Images indexées** : 273
- **Pistes audio** : 7
- **Médias au total** : 280
- **Pagination** : aucune (aucun dossier > 50 médias ; la logique de scission par
  pages de 50 existe mais n'est pas déclenchée ici)
- **Build idempotent** : régénération → fichiers strictement identiques (octet par octet)

# mini — site perso de Charles

Site statique minimaliste, sans build ni dépendance : on ouvre `index.html` directement.
Inspiré de https://bryth.dev (une seule page de quelques lignes, police mono, liens nus).
**La concision est la règle n°1** : ne pas ajouter de sections, bio, projets ou effets sans demande explicite.

## Fichiers

- `index.html` — page d'accueil (FR). Nom, une ligne « Élève ingénieur à l'ENAC », contact, puis une rangée de liens :
  - `Code +` → volet Codeberg / GitHub (compte **charlesvcs** sur les deux)
  - `ENAC +` → volet `Anglais` → `enac/anglais.html`, et `MCTA +` → `Pratique +` → `ADI +` → `Reviser_Phase` (`enac/mcta/pratique/adi/reviser-phase.html`, copie de `ADI Maryse Bastié.html`) et `ADI Simu +` → `Livrets` (`https://adilivrets.vercel.app/`)
  - `Email` → adresse assemblée en JS (anti-robots), jamais en clair dans le HTML
  - `Matrix` + étiquette `soon` : pas encore d'adresse, non cliquable. Quand Charles la donne, en faire un lien et retirer `soon`.
  - Un seul volet ouvert à la fois, Échap ferme.
- `enac/anglais.html` — e-portfolio d'anglais (EN), cours ENAC « MCTA 25C English ». Onglets **S6** / **S7** (synchronisés avec `#s6` / `#s7`).
  - Chaque semestre : sections `Aero English`, `General English`, `Tutorials` (+ `Self-Study` en S7).
  - Une ligne = `<li>` avec `.k` (leçon, ex. `L1`), `.t` (titre), `.d` (détail facultatif) et éventuellement un `<details>` pour le contenu (notes, vocabulaire, texte rendu).
  - S7 est en cours : remplacer les lignes « Nothing yet. » au fur et à mesure.
- `style.css` — tokens de couleur (sombre par défaut, clair via `prefers-color-scheme`), police Geist Mono, styles communs (`.toggle` +/−, `.soon`, `.reveal`).
- `assets/cal.gif` — GIF à côté du prénom (équivalent du chat de bryth), servi en local.

## Direction graphique

Sobre et élégant : la qualité vient de la typo, de l'espacement et de la précision, **pas** d'un thème déguisé (pas de cockpit, tableau noir, terminal…). Une seule police (Geist Mono), une couleur d'accent (ambre) pour le prénom, les titres de section et l'état ouvert, liens en bleu. Toute nouvelle page reprend `style.css` et ce vocabulaire (`+`/`−`, lignes séparées par des filets fins).

## Contenu : règles

- Ne jamais inventer de réflexions, bilans, notes ou résultats à la place de Charles dans le portfolio d'anglais : seulement ce qu'il fournit ou ce qui vient de ses fichiers.
- Ses textes rendus sont repris tels quels (seules fautes de frappe évidentes corrigées). Le vocabulaire qu'il dicte en vrac est reformulé en anglais correct sans changer le sens.
- Source du S6 : la capture `../English_Eportfolio/e-campus.enac.fr.har` (plan du cours Moodle) + ses fichiers dans `~/Documents/Etudes/MCTA/S6/Anglais`.
  ⚠️ Le HAR contient probablement des cookies de session ENAC : ne jamais le publier ni le copier dans ce dossier.
- Question ouverte : `~/Documents/Backup/2026/smartphone/NavigatingEnglishOfNavigation.pptx` est peut-être une présentation à lui. À n'ajouter que s'il confirme (et où).

# Portfolio de Lucas

Site portfolio de **Lucas** (GitHub : [lucas76-max](https://github.com/lucas76-max), Discord : `.lucas76.`).

Site statique sans dépendance ni build : un seul fichier `index.html` (CSS et JavaScript inclus), polices et captures hébergées en local dans `assets/`. Prêt à déployer sur Vercel.

## Le parti pris visuel

Monochrome : noir profond, blanc cassé `#f2f1ec`, gris. Space Grotesk pour les titres et JetBrains Mono pour les étiquettes. Grain discret, curseur personnalisé, scramble au survol des projets, barre de progression de lecture et apparitions au scroll.

| Section | Contenu |
| --- | --- |
| Hero | nom « LUCAS » géant calé d'un bord à l'autre (taille calculée en JS), titre qui monte au chargement |
| Projets (01) | 5 projets en lignes : numéro, titre (scramble au survol), tags, statut, flèche. Survol souris : carte flottante avec la description et les tags. Clic : la ligne se déplie et montre la fiche du projet (capture si disponible, description, tags, bouton vers le lien s'il existe). Une seule fiche est ouverte à la fois : cliquer sur un autre projet referme la précédente. Mobile : description sous le titre. OpenHarness y figure comme contribution (statut « Contributeur ») |
| Deblock Studios (02) | même liste, pour les 6 projets de l'organisation Deblock Studios, avec un court texte qui présente le collectif |
| À propos (03) | savoir-faire numérotés (sans texte personnel, sans liste de langages) |
| Contact (04) | « On fait un truc ensemble ? », lien GitHub, Discord `.lucas76.` avec bouton « Copier » |

Animations coupées et contenus visibles si `prefers-reduced-motion`.

## Structure

```
.
├── index.html            # Tout le site : contenu, styles, script
├── 404.html              # Page 404 (servie automatiquement par Vercel)
├── assets/
│   ├── favicon.svg       # Carré blanc avec un L noir
│   ├── og.jpg            # Image de partage 1200 × 630 (Open Graph / X)
│   ├── fonts/            # Space Grotesk + JetBrains Mono (woff2, latin)
│   └── shots/            # Captures des sites (nexrouter.jpg, deblockweb.jpg, deblock-site.jpg, multicraft-info.jpg, multidb.jpg, deblock-casino.jpg, deblockstatus.jpg)
├── vercel.json           # En-têtes de sécurité et URLs propres
└── README.md
```

## Lancer en local

```bash
python3 -m http.server 3000
```

Puis ouvre <http://localhost:3000>.

## Déployer sur Vercel

1. Pousse ce dépôt sur GitHub.
2. Sur [vercel.com](https://vercel.com), **Add New → Project**, importe le dépôt.
3. Framework preset : **Other**. Build command : vide. Output directory : vide (la racine).
4. **Deploy**.

## Modifier le contenu

### Un projet

Chaque projet est un `<li class="project reveal">` dans `#work` :

- attributs lus par la carte au survol et par la fiche au clic :
  - `data-num`, `data-title`, `data-status`, `data-desc`, `data-tags` (séparés par des virgules) ;
  - `data-link` (facultatif) : URL du bouton principal « Ouvrir le projet » ;
  - `data-repo` (facultatif) : URL du dépôt GitHub. Avec `data-link`, la fiche ajoute un bouton secondaire « Code source ». Sans `data-link`, le bouton principal s'appelle « Code source » ;
  - `data-img` (facultatif) : chemin d'une capture, par exemple `assets/shots/mon-projet.jpg`. Sans capture, la fiche n'affiche pas d'image ;
- `.num`, `.title` (scramble), `.cat`, `.status`, `.arrow` : colonnes visibles sur ordinateur ;
- `.m-desc` et `.m-meta` : texte affiché sous le titre sur mobile ;
- chaque ligne est un `<button class="row">` ; le script crée un `.panel` sous la ligne et le déplie au clic (une seule fiche ouverte à la fois).

Statuts limités à des faits vérifiables : **En ligne** (URL qui répond), **Open source** (dépôt public), **Projet** (pas de lien public), **Contributeur** (contribution à un projet externe). Aucun chiffre inventé : le seul nombre affiché est « 6 projets ».

### Couleurs

Tout passe par les variables `--ink`, `--muted`, `--line`, `--accent` dans `<style>`. L'accent est blanc cassé pour rester monochrome.

### Image de partage et 404

- `assets/og.jpg` (1200 × 630) est l'image affichée quand le lien est partagé sur Discord, X et les autres réseaux. Dans `<head>` de `index.html`, les balises `og:image` et `twitter:image` pointent vers `assets/og.jpg` en chemin relatif : une fois le domaine final connu, remplace-les par l'URL absolue (`https://ton-domaine/og.jpg`).
- `404.html` est une page autonome dans le même style (polices locales, monochrome). Vercel la sert automatiquement pour toutes les URL inconnues.

## Infos à fournir par Lucas

- Un e-mail ou un autre contact à ajouter dans `#contact`.
- Facultatif : captures pour S3ARCH, LuaCraft, Dell Fan et OpenHarness ; confirmation des statuts.

## Crédits

Polices : Space Grotesk et JetBrains Mono (licence SIL Open Font License).

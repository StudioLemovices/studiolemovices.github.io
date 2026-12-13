# Studio Lemovices : consignes pour Claude

Site vitrine de Studio Lemovices (Benjamin, ébéniste entre Bruxelles et Lyon), en ligne sur https://studiolemovices.be (GitHub Pages, branche `main`, fichier `CNAME`).

## Parler avec Benjamin

- Toujours en français, simple, sans jargon technique. Résumés courts.
- Benjamin n'est pas développeur : expliquer ce qui change sur le site, pas dans le code.

## Règle de publication (la plus importante)

1. Travailler sur une branche, jamais directement sur `main`.
2. Vérifier avec Playwright (ordinateur ~1440 px et téléphone 390 px, modes clair et sombre au besoin), puis montrer des captures à Benjamin quand le changement se voit.
3. Ouvrir une pull request et donner le lien.
4. Ne fusionner qu'après son accord explicite (« vas-y », « merge »). Un accord ne vaut que pour la pull request en cours.

GitHub : l'outil MCP GitHub n'est plus disponible, utiliser `gh api` en REST (ex. `gh api repos/StudioLemovices/studiolemovices.github.io/pulls -X POST ...`, fusion avec `.../pulls/N/merge -X PUT -f merge_method=merge`). Le dépôt n'a pas de tests automatiques.

## Comment le site est fait

- Tout le contenu (textes FR/EN/ES, familles, pièces, photos, légendes) est dans `contenu.json`. C'est le seul fichier à modifier pour le contenu.
- `scripts/generer.py` fabrique à partir de `contenu.json` et `modele.html` : `index.html`, une page par pièce (`<slug>/index.html`), `404.html`, `sitemap.xml`, `robots.txt`. Le lancer après chaque modification (`python3 scripts/generer.py`) et livrer les fichiers générés avec la modification. Une GitHub Action le relance aussi à chaque push sur `main`.
- `app.js` affiche le site (langue FR/EN/ES choisie d'après le navigateur, boutons pour changer), `style.css` la mise en page.
- Quand `style.css` ou `app.js` change, augmenter `VERSION` en haut de `scripts/generer.py` (et le numéro cité dans le README), puis régénérer, pour que les navigateurs ne gardent pas l'ancienne version.
- L'adresse du site n'est écrite qu'à un endroit : `site_url` dans `contenu.json`.
- Ordre des familles (catégories) sur l'accueil : Salon, Intérieurs, Salle à manger, Bureau, Échecs (ordre de `familles` dans `contenu.json`, numéros 01 à 05). Les pièces sont rangées dans `pieces` dans le même ordre de familles ; cet ordre sert aussi aux boutons « pièce précédente / suivante ».

## Ajouter ou modifier une pièce

- Champs d'une pièce : `slug`, `famille`, `nom`, `sous_titre`, `matieres`, `texte` (chacun `{fr, en, es}`), `photos`, `vignette` (facultatif), `making_of`, `legendes` (clés `00`, `01`…, une par photo d'atelier).
- Noms traduits comme les autres pièces : seul le type de meuble change (« Banc / Bench / Banco Juglans Gemina »), le nom latin reste.
- Espagnol : traduire (vouvoiement, ton sobre) et ajouter chaque texte à `textes-es-a-relire.txt` au format existant.
- Pas de légende sur les photos de la fiche ; légendes seulement sur les photos d'atelier.
- Ne jamais citer de nom de client, ni d'adresse.

## Photos

- Source : Dropbox `/Woodworking : Bois : Menuiserie/_Communication/_Portfolio/0X Famille/<Pièce>/` (sous-dossiers `4x5`, `5x4`, `Making-of` / `Making Of`). Le texte des posts Instagram est dans `_Communication/Post Insta/<Pièce>/`.
- Dropbox : lecture seule. Ne jamais modifier, déplacer ni écrire quoi que ce soit, surtout dans `Originaux/`.
- Copies web dans le dépôt seulement : `pieces/<slug>/01-ensemble.jpg`, `02-detail.jpg`… et `making-of/<slug>/01.jpg`, `02.jpg`…
- Format 4:5, 1600 × 2000 (2000 px côté long), JPEG qualité ~82, converties en sRGB (les photos iPhone sont en Display P3), sans aucune métadonnée (certaines contiennent la position GPS de l'atelier) : Pillow avec `ImageOps.exif_transpose` puis enregistrer sans `exif=`.
- Photos HEIC : ImageMagick ne les lit pas ici ; chercher d'abord un JPEG du même nom dans Dropbox.
- Rendus SketchUp : `making-of/<slug>/00.jpg`, fond crème #F6F3EE (jamais de blanc pur).
- Couleur des fonds clairs : crème #F6F3EE, jamais de blanc pur.

## À ne pas casser

- Aucun e-mail ni téléphone visible sur le site ou dans le code. Seuls services externes : Web3Forms (formulaire) et GoatCounter (statistiques, sans cookies).
- Données structurées (JSON-LD) de l'accueil : sans adresse postale ni téléphone.
- Visionneuse photo : la photo est dans un cadre fixe (`.lb-frame`, `object-fit: contain`). Ne pas revenir à une taille calculée d'après l'image : Safari affichait alors des photos au hasard en tout petit.

## Vérifier en local

Servir le dossier avec un petit serveur Python qui renvoie `404.html` pour les adresses inconnues (comme GitHub Pages), puis tester avec Playwright (Chromium est préinstallé, ne pas lancer `playwright install`). Le script de statistiques (gc.zgo.at) est bloqué par le réseau de test : c'est normal.

# Nos fondues (app-fondue)

App privée pour noter les fondues qu'on teste à deux : une fiche par produit, avec photos, prix, poids,
prix aux 100 g, où la trouver, et l'avis de chacun (goût, onctuosité, facilité de préparation, tenue,
« on la rachète ? », commentaire).

- **Android / iPhone (web)** : https://simonlionelsamuel-gif.github.io/app-fondue/
  - Android : ouvrir dans Chrome, menu ⋮ → « Installer l'application ».
  - iPhone : Safari → Partager → « Sur l'écran d'accueil ».
  - Cette version se met à jour toute seule.
- **Android (APK, optionnel)** : publié dans les *Releases* de ce dépôt, installable et mis à jour via Obtainium.
  Le build ne tourne que si les secrets `KS_B64` et `KS_PASS` sont définis.

Ce dépôt ne contient **que le code** (il est public pour que GitHub Pages reste gratuit). Les données sont dans
le dépôt privé `app-fondue-data`, lu et écrit par l'app avec un jeton d'accès limité à ce seul dépôt.

## Synchronisation
- Fichier `data/fondues.json` dans le dépôt privé, photos dans `photos/`.
- Chaque téléphone vérifie les changements toutes les 10 s quand l'app est ouverte, et dès qu'on la rouvre.
- Fusion fiche par fiche, avis par avis (chacun a le sien) et photo par photo : le plus récent gagne.
- Hors ligne : tout est gardé sur le téléphone (fiches et photos) et envoyé au retour du réseau.

## Publier une nouvelle version
Changer `APP_VERSION` dans `index.html` et `CACHE` dans `sw.js`, puis pousser sur `main`.

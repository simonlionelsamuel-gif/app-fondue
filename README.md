# Nos fondues (app-fondue)

App privée pour noter les fondues qu'on teste à deux : une fiche par produit, avec photos, prix, poids,
prix aux 100 g, où la trouver, et des dégustations datées. Chaque personne a sa propre fiche de dégustation
(date, liquides et aliments ajoutés, goût, onctuosité, facilité de préparation, tenue, « on la rachète ? », commentaire).

- **Profil d'ingrédients** : les liquides et aliments ajoutés, sans les quantités ni l'ordre
  (« Vin blanc 3 dl, Kirsch » = « kirsch et vin blanc (2 dl) »). Les moyennes et les graphiques
  peuvent se filtrer par personne et par profil.

- Historique des prix (date, magasin) et des dégustations, écran 📈 Graphiques (classement, prix,
  rapport qualité/prix, notes dans le temps, évolution d'une fondue).
- Chaque photo ajoutée est analysée automatiquement : emballage ou ticket → infos de la fiche (code-barres via Open Food Facts, puis
  Gemini), bouteille ou verre → liquide ajouté à sa fiche de dégustation (ex. « vin blanc (Fendant du Valais 2024) »). Clé Gemini gratuite dans ⚙ Réglages, partagée par le dépôt privé.
- **📅 Prochaines fondues** : programmer une fondue (lieu, fondue prévue, une ou plusieurs dates avec l’heure), choisir les invités,
  chacun répond ✅ / 🤔 / ❌ par date (mini sondage), puis on retient la date et on l’ajoute à Google Agenda ou à un autre agenda (.ics).
  Les invités sans l’app reçoivent par WhatsApp un lien personnel (`#rdv=…`) : ils répondent sans compte, et leur réponse revient
  par WhatsApp avec un lien (`#rep=…`) que l’organisateur touche pour l’inscrire. Données dans `data/agenda.json`.
- Dupliquer une dégustation (liquides et ajouts repris) ou une fiche entière ; tout reste modifiable.

- **Android / iPhone (web)** : https://simonlionelsamuel-gif.github.io/app-fondue/
  - Android : ouvrir dans Chrome, menu ⋮ → « Installer l'application ».
  - iPhone : Safari → Partager → « Sur l'écran d'accueil ».
  - Cette version se met à jour toute seule.
- **Android (APK, optionnel)** : publié dans les *Releases* de ce dépôt, installable et mis à jour via Obtainium.
  Le build ne tourne que si les secrets `KS_B64` et `KS_PASS` sont définis.

Ce dépôt ne contient **que le code** (il est public pour que GitHub Pages reste gratuit). Les données sont dans
le dépôt privé `app-fondue-data`, lu et écrit par l'app avec un jeton d'accès limité à ce seul dépôt.

## Synchronisation
- Fichiers `data/fondues.json` et `data/agenda.json` dans le dépôt privé, photos dans `photos/`.
- L’agenda est vérifié toutes les 9 s (toutes les 3 s quand il est ouvert) ; les réponses « rien de neuf » (304) ne comptent pas dans la limite GitHub.
- Chaque téléphone vérifie les changements toutes les 3 s (2 téléphones ≈ 2 400 requêtes/h au plus, sous la limite GitHub de 5 000/h) quand l'app est ouverte, et dès qu'on la rouvre.
- Fusion fiche par fiche, dégustation par dégustation, avis par avis, prix par prix et photo par photo : le plus récent gagne.
- Les dégustations partagées de la version 1.2 sont découpées en une fiche par personne.
- Les fiches de la version 1.0.0 (un avis et un prix par fiche) sont reprises automatiquement.
- Hors ligne : tout est gardé sur le téléphone (fiches et photos) et envoyé au retour du réseau.

## Publier une nouvelle version
Changer `APP_VERSION` dans `index.html` et `CACHE` dans `sw.js`, puis pousser sur `main`.

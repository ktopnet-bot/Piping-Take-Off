# Métré Charpente

Application web monofichier (HTML/JS, hors ligne, installable) pour calculer le **poids** et la **surface de peinture** de la charpente métallique et des supports de tuyauterie, regroupés **par repère**.

Version 2.6 · Kamel Nasralli

## Fonctions

- Profilés laminés : IPE, HEA, HEB, HEM, IPN, UPN, cornières égales et inégales, tubes carrés/rectangulaires/ronds, plats, ronds, tôles, caillebotis, profil libre.
- Supports de tuyauterie : étriers, colliers, patins (modèles indicatifs).
- Supports : nomenclature modifiable (modifier, supprimer, ajouter).
- Supports : 4 modèles paramétriques avec dessin coté, repères et nomenclature.
- Croquis d ensemble des pièces cochées (face, côté, dessus).
- Liste : impression PDF et export Excel (.xlsx).
- Scanner : PDF ou photo d une liste de matériel (OCR) ou texte collé, vérification avant import.
- Croquis coté de la pièce en cours (section ou vue), en direct.
- Onglets Créer / Liste / Rapport / Peinture / Information ; rapport par repère.
- Système de peinture (ESF, solides, pertes) et galvanisation (zinc).
- Import/export JSON et CSV, FR/EN, thème clair/sombre, sauvegarde locale.

## Utilisation

Ouvrir `index.html` dans un navigateur, ou publier le dossier avec **GitHub Pages** (Settings → Pages → branche `main`, dossier `/root`) ; l'application s'installe ensuite sur l'écran d'accueil et fonctionne hors connexion.

## Remarque

Les valeurs (masses linéiques, surfaces) sont **indicatives** : profils calculés géométriquement ou issus de catalogues ; UPN/IPN et les modèles de supports sont « à vérifier » avant usage contractuel.

## Licence

MIT — voir `LICENSE`.

# Journal des modifications

## 2.6
- Boîtes de dialogue de confirmation style Windows (barre de titre, icône, boutons Oui / Non / Annuler, Entrée = bouton par défaut, Échap = annuler) : « Ajouter à la Liste », suppression d'une ligne, suppression d'un repère, « Tout effacer ». Après l'ajout : « Ouvrir la Liste maintenant ? ».

## 2.5
- Liste : cartouche « Titre du projet » (projet, client, site, n° document, révision, établi par, date), enregistré avec les données et l'export JSON. Repris dans l'en-tête du PDF, en tête des deux feuilles Excel (formules décalées automatiquement) et dans le Rapport.

## 2.4
- « Ajouter à la Liste » demande d'abord confirmation (fenêtre centrée : repère, lignes, poids, peinture, détail) avec « Annuler » / « Ajouter » ; rien n'est ajouté avant la validation. Après l'ajout, la fenêtre de résultat propose « Continuer » / « Voir la Liste ».

## 2.3
- « Ajouter à la Liste » : fenêtre de confirmation centrée et agrandie (lignes ajoutées, poids, surface de peinture, détail des pièces) avec boutons « Continuer » / « Voir la Liste ». Valable pour Créer, Supports et Charpentes.
- PDF : lignes regroupées par repère avec sous-total par repère. Excel : feuille « Liste » classée par repère (la feuille « Par repère » garde les sous-totaux).

## 2.2
- Liste : regroupement par repère avec sous-totaux (kg, m²), case pour cocher tout un repère, suppression d'un repère entier, repère modifiable directement dans chaque ligne, total avec nombre de lignes et de repères.
- Supports / Charpentes : nomenclature plus compacte (boutons ✎ ✕ sous la désignation) : plus de défilement horizontal sur téléphone.

## 2.1
- Charpentes : hauteur de ferme par défaut 1000 mm (≈ portée/12 pour 12 m ; 600 mm était trop faible), indication portée/12 à /15 dans le libellé. Valeur à vérifier par calcul.

## 2.0
- Nouvel onglet « Charpentes » : 8 configurations de toiture de hangar (appentis, monopente, double pente asymétrique, bipente symétrique, cintrée, avec lanterneau, papillon, en shed). Coupe transversale, vue de côté et plan cotés avec repères ; nomenclature (poteaux, membrures, montants, diagonales, pannes, contreventements, lisses, platines, tiges) modifiable comme dans Supports ; ajout à la Liste et export SVG. Modèles schématiques, quantités de ferme estimées : à vérifier.

## 1.9
- Supports : nomenclature modifiable. ✎ change une pièce (famille, taille, longueur, quantité : ex. cornière → UPN, le dessin suit), ✕ la supprime (restauration possible), « + Ajouter une pièce » en ajoute une. Les modifications partent dans la Liste.

## 1.8
- Onglet Supports : 4 modèles paramétriques (portique 1 ligne, traverse multi-lignes, console avec contrefiche, poteau chemin de câbles). Dessin coté (vue Est, dessus, schéma de principe, vue A) avec bulles de repères, nomenclature (N°, désignation, Lg, qté, kg), ajout direct à la Liste et export SVG.

## 1.7
- Croquis d'ensemble : le nombre de montants suit la quantité (ex. 2 montants), répartis aux extrémités de la traverse avec cote d'entraxe ; une plaque sous chaque montant ; vue de dessus à échelle agrandie ; alerte si la quantité de plaques diffère.

## 1.6
- Onglet Liste : cases à cocher et croquis de l'ensemble (face, côté, dessus) composé des pièces cochées (plaque de base, montant, traverse, plaque haute), rôles modifiables, poids et surface de la sélection, export SVG.

## 1.5
- Onglet Liste : « Imprimer en PDF » (A4, pagination, totaux et majoration) et « Exporter Excel (.xlsx) » (feuilles Liste et Par repère, totaux en formules). Aucune bibliothèque externe, hors ligne.

## 1.4
- Onglet Scanner (même méthode que Spool) : PDF avec texte lu directement, PDF/photo lus par OCR (pdf.js + Tesseract chargés à la demande), ou texte collé. Les lignes reconnues (IPE/HEA/HEB/HEM/IPN/UPN, cornières, tubes SHS/RHS/CHS, plats, tôles, ronds) sont proposées à la vérification avant ajout à la liste.

## 1.3
- Croquis coté de la section (ou de la vue) sous le résultat, mis à jour en direct : profilés I/H/U, cornières, tubes, plats, tôles, caillebotis, étriers, colliers, patins.

## 1.2
- Icône de l'application, manifest, service worker (installable, hors ligne), paquet GitHub.

## 1.1
- Ajout : cornières inégales, IPN, HEM, caillebotis.

## 1.0
- Première version : profilés, supports de tuyauterie, rapport par repère, peinture, galvanisation.

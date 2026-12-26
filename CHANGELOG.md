# Journal des modifications

## 13.26
- Carnet des soudures : le **stamp du soudeur** se saisit librement (liste de suggestions tirée de l'onglet Soudeurs WPQ, mais non obligatoire).
- Carnet : **épaisseur, schedule et nuance** repris automatiquement de la liste de matériel de l'ISO (même diamètre, de préférence le tube et le même spool). Valeurs affichées en italique grisé ; modifiables à la main.
- Excel : **protection des feuilles par mot de passe supprimée** (cellules modifiables librement).

## 13.25
- Carnet des soudures, revue « ingénieur soudage / qualité » : **fiche détaillée** par soudure (✎) : type de joint, schedule, épaisseur, position, ajustage (fit-up), nuances côtés 1 et 2, P-No, coulées, WPS, procédé, soudeur, métal d'apport (classe, lot), préchauffage, température entre passes, PWHT, VT (date, inspecteur QC), END (type, %, date, rapport), cause de rejet, n° de réparation (R1/R2/R3), rapport de réexamen.
- **Contrôle du dossier** (colonne Dossier) : WPS, soudeur, date et VT conforme obligatoires pour accepter (confirmation sinon) ; alertes : WPQ expirée à la date de soudage, WPS absente de la liste, épaisseur hors domaine de la WPS, rapport END manquant, cause de rejet manquante. « Valider filtrés » ne valide que les dossiers complets.
- **Contrôle END requis par ISO** : catégorie de fluide et % modifiable (valeurs indicatives ASME B31.3, à vérifier avec le plan qualité), comparaison avec les RT/UT réalisés, alerte en cas de rejet (2 soudures supplémentaires).
- PDF / Excel / CSV complétés (37 colonnes + feuille « END par ISO »).

## 13.24
- Carnet des soudures refait en **tableau** (Soudure → « Carnet »), sur le modèle du Weld Log : une ligne par soudure (joint, ISO, spool, S/F, Ø, épaisseur, nuance, WPS, soudeur, date, coulée 1 et 2, VT, CND, % CND, n° rapport, résultat, remarques). Résumé (total, acceptées, en attente, réparation/rejet, taux de validation), recherche, filtres ISO/page/résultat, « Valider filtrés » avec boîte de dialogue, export PDF, Excel et CSV.

## 13.22
- Scanner : le gros bouton « Ajouter … au projet » est supprimé. À la fermeture du scanner (✕), une boîte de dialogue Windows (Oui / Non / Annuler) demande s'il faut ajouter (ou mettre à jour) les éléments lus avant de fermer. Oui = ajoute puis ferme ; Non = ferme sans ajouter ; Annuler = reste dans le scanner. S'il n'y a rien à ajouter, le scanner se ferme directement.

## 13.21
- Scanner : retour à la lecture en ligne (moteur chargé depuis Internet à la première utilisation, comme en v13.17). Le moteur embarqué (v13.18 à 13.20) est retiré ; les fichiers `tesseract*.js`, `worker.min.js`, `pdf*.mjs`, `eng.traineddata.txt` et `MOTEUR-LECTURE-LISEZ-MOI.txt` ne sont plus utilisés et peuvent être supprimés du dépôt.

## 13.20
- Scanner : retour aux données de langue « best_int » (celles utilisées avant l'embarquement du moteur) à la place de « fast », pour retrouver la précision de lecture d'origine. Seul `eng.traineddata.txt` change (7 Mo).

## 13.19
- Fichiers du moteur de lecture placés à la racine (plus de dossier `vendor/`) pour pouvoir les ajouter un par un depuis un téléphone. Fichiers à ajouter au dépôt : tesseract.min.js, worker.min.js, tesseract-core-lstm.wasm.js, tesseract-core-simd-lstm.wasm.js, eng.traineddata.txt, pdf.min.mjs, pdf.worker.min.mjs, MOTEUR-LECTURE-LISEZ-MOI.txt.

## 13.18
- Scanner : le moteur de lecture (Tesseract.js + données anglaises) et la lecture des PDF (PDF.js) sont maintenant livrés avec l'application dans le dossier `vendor/` : plus besoin d'Internet pour scanner. Si un fichier manque, retour automatique au téléchargement depuis Internet.
- Les données de langue sont la version « fast » (plus légère) : lecture un peu moins précise que l'ancienne version « best » sur les scans de mauvaise qualité.

## 13.17
- Scanner : le bouton « Ajouter … ligne(s) + … soudure(s) au projet » demande d'abord confirmation par une boîte de dialogue Windows (Oui / Non), avec le décompte affiché sur le bouton.

## 13.16
Boîtes de dialogue de confirmation de style Windows (barre de titre, icône, boutons Oui / Non, Entrée et Échap) à la place des anciennes fenêtres.
- Nouvelles confirmations avant : ajouter une pièce à la liste, mettre à jour une ligne, importer (ajouter ou remplacer la liste).
- Suppressions (ligne, liste entière, soudure, soudeur, qualification, page d'archive, corbeille) : même boîte, bouton « Non » par défaut.

## 13.15
Contrôle des brides avec les tableaux ASME B16.5-2025 fournis (tableaux 7, 8, 11, 15, 16, 17, 18 et leurs versions US) : classes 150, 300, 600 et 900.
- Conformes : Ø extérieur, cercle de boulons, nombre de goujons, épaisseur de bride et diamètre de moyeu X pour les 4 classes ; longueur Y de la classe 150 (+ 2 mm de ressaut) et de la classe 300 (+ 1,5 mm).
- Corrigé, classe 900 : diamètre des goujons de 12", 14", 16" et 18" (1 3/8, 1 1/2, 1 5/8, 1 7/8 po au lieu de 1 1/2, 1 5/8, 1 7/8, 2) ; longueurs de goujon de 3" à 24" (l'ancienne valeur était 20 à 25 % trop longue, donc le poids de boulonnerie était surestimé) ; longueur Y de 3", 4", 5", 16", 18" et 20".
- Corrigé, classe 600 : longueur Y de 1/2" à 3" et de 12" ; longueur de goujon 20" (285 mm).
- Longueurs de goujon des classes 150 et 600 prises directement dans les tableaux (écarts de 10 mm sur 3/4", 1", 1 1/4", 2", 2 1/2" et 8" pour la classe 150). Classe 300 : formule inchangée (tableau 9 non fourni).
- Restent à vérifier : bride 1500 5" (cercle de boulons) et classe 2500 (tableaux 13 et 14 non fournis).

## 13.14
Contrôle complet du dernier fichier Trouvay & Cauvin (« Complet B16.11 ») et ajout de ce qui manquait.
- Ajouté : classe 2500 pour les brides (collerette, pleine) et la boulonnerie, de 1/2" à 12" (ASME B16.5 : Ø extérieur, cercle de boulons, épaisseur, goujons, masses). Au-delà de 12", la norme n'existe pas : valeurs de la classe 1500 reprises avec avertissement. Longueur de bride et moyeu de la classe 2500 : estimés, à vérifier.
- Contrôlé, conforme : brides 900 et 1500 (Ø, cercle de boulons, nombre et diamètre de goujons) sauf 1500 5" (cercle de boulons 292,1 mm dans le fichier, 279,4 mm dans l'application : à vérifier dans B16.5).
- Hors normes ou non retenus dans le fichier : coude 45° « B » (incohérent avec R·tan 22,5°) ; raccords forgés B16.11 : classes 6000 et 9000 jusqu'à 4" (la norme s'arrête à 2") et cote du coude 45° supérieure à celle du 90° ; masses de coudes, tés et fonds BW de plus de 10" nettement trop lourdes (coude 24" : 455 kg contre 202 kg) ; brides 300/600 de 38" à 48" (séries B16.47 A et B mélangées).
- Non intégré : tailles 3 1/2" et 22" (insérer une taille décalerait les indices des projets enregistrés), vannes classe 2500.

## 13.13
Poids de vannes : le dernier fichier Trouvay & Cauvin donne les poids des vannes à brides RF (opercule, soupape, clapet, boisseau sphérique) de 1/2" à 48", classes 150 à 1500.
- Boisseau sphérique : toujours les valeurs du fichier (ex. 1/2" cl.150 : 1,4 kg ; 6" : 56 kg ; 12" : 255 kg). Elles remplacent les valeurs précédentes de Pipedata (6" cl.150 : 227 kg, nettement plus lourd) : à confirmer avec la fiche du fabricant.
- Opercule, soupape, clapet : le fichier remplace les estimations ; les points déjà vérifiés (Pipedata) sont conservés.
- L'avertissement « poids de vanne estimé » disparaît quand la valeur vient du fichier. Classe 800 et papillon : inchangés.

## 13.12
Piquages (olets) sur lignes > 24" : la liste « Grand diamètre (ligne) » ne propose plus que les lignes dont le diamètre est au moins le double du piquage (ex. piquage 24" : lignes 24" ou 48"). Une combinaison existante hors règle (ex. 24" sur ligne 38") reste affichée avec un avertissement « non standard, à vérifier ». Règle estimée.

## 13.11
Réductions et tés réduits au-delà de 24" : l'application proposait toutes les combinaisons (ex. 48" × 2"). Seules les combinaisons plausibles sont maintenant proposées : réduction de 2 à 10" sous le grand diamètre (min. 16"), té réduit jusqu'à la moitié du diamètre. Règle estimée, « à vérifier » dans B16.9 / MSS SP-48 ; les tailles hors liste restent signalées comme non prévues par la norme.

## 13.10
Diamètres supérieurs à 24" : l'application couvre maintenant 1/2" à 48" (12 nouvelles tailles : 26, 28, 30, 32, 34, 36, 38, 40, 42, 44, 46, 48"). Les projets enregistrés restent valides (les nouvelles tailles sont ajoutées à la fin de la liste).
- Tubes : épaisseurs ASME B36.10M (STD 9,53 mm, XS 12,7 mm, SCH 10/20/30/40 selon la taille). Contrôle : tube 36" STD = 212,65 kg/m.
- Brides classes 150, 300 et 600 : Ø extérieur, cercle de boulons, épaisseur, nombre et diamètre de goujons, masses WN et pleines (fichier Trouvay & Cauvin, B16.47).
- Tés (cote C) et fonds (cote E) du fichier ; coudes, tés et fonds calculés par la géométrie.
- Estimé et signalé « à vérifier » : longueur de réduction H, ressaut, moyeu et longueur de bride, face à face des vannes (extrapolation), poids des vannes.
- Avertissements affichés : classes 900/1500 au-delà de 24" (pas de données, valeurs de la classe 600 reprises) ; brides 300/600 de 38" à 48" (séries B16.47 A et B mélangées dans la source).
- Non disponibles au-delà de 24" : piquages forgés (olets), raccords forgés.

## 13.9
Recoupement avec le fichier « Piping Slide Chart Trouvay & Cauvin » (épaisseurs, brides, goujons, raccords) :
- 240 épaisseurs de tube comparées : aucune différence. Ajout du SCH 140 pour 4" (13,49 mm) et 6" (15,88 mm).
- Brides : écarts de ±1 mm seulement (arrondis des valeurs en .5), aucune correction.
- Correction : goujons classe 600, bride 12" : diamètre 1 1/4" (et non 1 3/8"), conforme à ASME B16.5.
- Correction : coude 90° grand rayon 3/4" : A = 29 mm (R = 1,5 × 19,05) au lieu de 38 mm ; seul le 1/2" garde R = 38 mm (la note de la v11.7 était inexacte pour le 3/4").
- Non repris : colonne « 45° B » du fichier (incohérente avec la géométrie R·tan 22,5°) ; tailles 26"–48" (hors plage de l'application) ; valeurs 300/600# des 38"–48" douteuses (mélange B16.47 séries A/B).

## 13.8
Corrections issues d'une relecture externe (vérifiées une par une dans le code) :
- Lecture des nombres dans toute l'application (fonction num) : « 1 500 », « 1.500,50 » et espaces insécables sont maintenant lus correctement partout (jusqu'ici seuls les champs de la main d'œuvre et des consommables le faisaient).
- Pied de page : le texte du fichier indiquait encore « Version 8.2 » (remplacé à l'affichage seulement) ; il indique maintenant 13.8 dans le fichier.
- Calcul des réductions swage nipple : le schedule de la pièce est toujours restauré, même en cas d'erreur pendant le calcul (try/finally).
- Mentions de Pipedata : conservées pour les vannes, les réductions et les raccords hors catalogue ROKE (sources réelles de ces valeurs).


## 13.7
Onglet Information et notes de sources, mis à jour (FR et EN) :
- Ajout du « Poids total (métal + contenu + isolation) » dans le résultat d'une pièce (il n'apparaissait que séparément).
- Pied de page des sources : brides (catalogue Atlas Steels, classes 150 à 1500 ; longueurs B16.5-2025 en classe 150), raccords forgés et piquages (catalogue ROKE), épaisseurs recoupées avec B16.25-2022, rayon des coudes grand rayon, et renvoi à l'aide (§ 8 bis) pour la main d'œuvre, les consommables et l'argon (hypothèses modifiables).
- Notes des raccords forgés et des brides corrigées : elles citaient encore Pipedata (exemple 0,15 kg) alors que les poids viennent du catalogue ROKE lorsque la taille et la classe y figurent.


## 13.6
- Aide (FR et EN) : nouvelle section « 8 bis. Main d'œuvre et coût » qui décrit la méthode de calcul (quantités issues de la liste de matériel × productivités, binômes, hommes-heures, coût, durée par nombre d'équipes, limites).
- Onglet Main d'œuvre › Productivités : les réglages de soudage (dépôt et facteur de marche TIG et électrode, préparation par joint et par pouce) sont maintenant modifiables au même endroit que la coupe, le montage, la pose et la radiographie. Bouton « Valeurs par défaut » pour revenir à la méthode de départ (les taux horaires ne sont pas touchés).
- La méthode actuelle reste la méthode par défaut.


## 13.5
Corrections issues d'une double relecture (ingénieur tuyauterie et ingénieur développeur) :
- Saisies : les espaces et séparateurs de milliers sont acceptés (« 1 500 » ou « 1.500,50 » donnent 1500 et 1500,5 au lieu de 1) ; les valeurs négatives sont refusées (retour à la valeur par défaut) ; radiographie plafonnée à 100 % ; heures par jour entre 0,5 et 24 ; équipes entre 1 et 50 ; nombres de personnes arrondis à l'entier.
- Chef d'équipe, superviseur et QC prennent maintenant le taux de base quand leur taux est vide.
- Pièces libres : plus de temps de préparation sans soudure.
- Alerte quand le binôme soudeur est inactif plus de la moitié du temps (soudage très inférieur à la préparation/montage/pose).
- Accessibilité : résultats annoncés (aria-live) ; l'écoute en double du choix des équipes est supprimée.
- Numéro de version de l'en-tête et des exports : 13.5.
- Non modifié (décision à prendre) : facteur de marche TIG (70 %), facteurs de position/chantier, épaisseur et matériau hors soudage, pose par classe de diamètre, radiographie par équipe dédiée, réparations, durée par phases.


## 13.4
- Correction : le numéro de version affiché dans l'en-tête de l'application était resté à « v12.2 » depuis la 12.2 ; il est maintenant à jour (v13.4). Pensez à le mettre à jour à chaque version.
- Le numéro de version des exports (JSON, Excel, PDF), resté à « 1.2 », est aussi aligné (13.4).


## 13.3
- Main d'œuvre : tous les taux horaires par défaut remis à 0 (chef d'équipe, tuyauteur, aide tuyauteur, soudeur, aide soudeur, superviseur, QC, autres) ; seules les heures s'affichent tant que les taux ne sont pas saisis. Les projets existants gardent leurs valeurs saisies.


## 13.2
- Main d'œuvre : quatre coûts d'encadrement ajoutés : chef d'équipe (1 pour 3 équipes par défaut, modifiable), superviseur, QC et autres (forfait). Chaque poste = personnes × taux horaire × durée du projet (heures de travail par jour × jours estimés). Nouveau tableau « Encadrement et autres coûts » et total général (équipes + encadrement + autres). Taux par défaut : chef 15 ; superviseur et QC à saisir (0).


## 13.1
- Main d'œuvre : chef d'équipe et peintre supprimés du récapitulatif (le chef supervise plusieurs équipes, le peintre est indépendant ; la peinture reste chiffrée dans l'onglet Peinture).
- Nombre d'équipes au choix (1 à 10, 3 par défaut ; équipe = tuyauteur + aide + soudeur + aide), heures de travail par jour (8) et délai souhaité (jours). Le tableau affiche équipes, personnes sur le chantier, durée estimée (heures du binôme le plus chargé ÷ équipes ÷ heures/jour) et, si un délai est saisi, le nombre d'équipes nécessaires. Le coût ne dépend pas du nombre d'équipes.


## 13.0
- Taux horaires par défaut pour les nouveaux projets (en dinars par heure et par personne) : chef d'équipe 15, tuyauteur 12, soudeur 20, aides (tuyauteur et soudeur) 5, peintre 8. Les projets existants gardent leurs valeurs ; chaque taux se modifie selon la compétence.


## 12.9
- Main d'œuvre par équipe : 1 chef d'équipe, 1 tuyauteur + 1 aide (préparation des joints, coupe, montage, pose, contrôle), 1 soudeur + 1 aide (temps d'arc). Taux horaire par rôle (chef, tuyauteur, aide tuyauteur, soudeur, aide soudeur, peintre) ; un rôle vide prend le taux de base. Le tableau donne heures, hommes-heures (aides comprises), taux d'équipe et coût par poste. Le chef est compté sur la durée de l'équipe (le plus long des deux binômes, travail simultané). Peinture : taux de l'onglet Peinture s'il existe, sinon taux peintre.
- Le soudage est maintenant séparé en temps d'arc (soudeur + aide) et préparation des joints (tuyauteur + aide).


## 12.8
- Nouvel onglet Matériaux › Main d'œuvre : récapitulatif des heures et du coût par poste : soudage (onglet Consommables), coupe et chanfreinage (0,08 h/po soudé bout à bout), montage des spools en atelier (6 h/t), pose chantier (10 h/t), contrôle radiographique (10 % des joints × 0,5 h/po), peinture (onglet Peinture). Total en heures, h/po, h/t et coût (taux général ; les taux propres du soudage et de la peinture, s'ils sont saisis, priment pour ces deux postes).
- Toutes les productivités sont des hypothèses à remplacer par les ratios réels. Non inclus : échafaudage, grutage, essais hydrauliques, traitement thermique, réparations, encadrement.
- Les paramètres sont enregistrés avec le projet.


## 12.7
- Main d'œuvre de peinture (onglet Peinture) : heures = surface × (préparation 0,2 h/m² + application 0,1 h/m² par couche) ; coût = heures × taux horaire (0 = non chiffré, monnaie modifiable). Hypothèses à ajuster.


## 12.6
- Main d'œuvre de soudage (onglet Matériaux, consommables) : heures = temps d'arc TIG (dépôt ÷ vitesse ÷ facteur de marche) + temps d'arc électrode (dépôt ÷ 1 kg/h ÷ 40 %) + préparation (0,5 h par joint + 0,1 h par pouce : ajustage, meulage, nettoyage). Affichées en carte (h, h/po, détail), par matériau et par ISO ; coût = heures × taux horaire (champ « Taux horaire », 0 = non chiffré ; monnaie modifiable, DT par défaut).
- Toutes les valeurs de productivité sont des hypothèses à ajuster ; hors pose, échafaudage, contrôles et réparations.
- Correction : les nouveaux paramètres absents d'anciennes données enregistrées reprennent leur valeur par défaut au lieu d'afficher « undefined ».


## 12.5
- Positions en soudure d'angle (ASME IX, QW-461.5 / 461.6) ajoutées aux PQR et à la qualification des soudeurs : 1F → F ; 2F et 2FR → F, H ; 3F → F, H, V ; 4F → F, H, OH ; 5F → toutes. Reconnues dans le champ « Position » (aperçu, WPQ, PDF). Les positions de couverture viennent de QW-461.9, dont la page n'a pas été fournie : à vérifier.


## 12.4
- Argon (TIG) : valeurs par défaut revues, le calcul était trop gonflé. Dépôt TIG 0,4 → 0,6 kg/h d'arc, débit 12 → 10 L/min, facteur de marche 60 → 70 %. Exemple : 1 joint de 24 po acier carbone, torche 0,66 → environ 0,28 m³ (recoupé avec une vitesse d'avance de ~100 mm/min). Les valeurs restent modifiables dans les paramètres ; elles sont des hypothèses à ajuster selon votre chantier.
- Épaisseurs vérifiées contre ASME B16.25-2022, tableau 3.3-1 (127 valeurs de 1/2 à 24 po) : 116 identiques, 11 manquantes ajoutées : SCH 30 pour 2½, 3 et 4 po (4,78 mm) et SCH 140 pour 8 à 24 po.


## 12.3
- A-No : ER80S-Ni1 = 10 (mention « à confirmer » retirée) ; super duplex ER2594 = 8 « à confirmer » (teneur Mo à vérifier).
- P22 : texte PWHT complété (obligatoire quelle que soit l'épaisseur ; 675–760 °C, 1 h / 25 mm, min. 2 h, refroidissement ≤ 55 °C/h au-dessus de 650 °C), marqué « à confirmer » (source non identifiée).
- PQR : coupon > 150 mm → plage maxi 1,33 T (au lieu de 200 mm) ; 38–150 mm avec ≥ 3 passes → 200 mm inchangé.
- Non fait : chanfrein composé B16.25 (37,5° puis 10°) dans les consommables, faute de source vérifiable.


## 12.2
- Brides SO / SW classe 900 : poids du catalogue Atlas Steels pour toutes les tailles (la colonne était tronquée sur la première capture) ; au-delà de 3", la bride SW reste « hors B16.5 » (alerte de la liste). Relecture confirmée des poids WN et pleines des classes 900 et 1500.

## 12.1
Poids des brides : catalogue Atlas Steels « Carbon & stainless steel flanges » (ASME B16.5, classes 150 à 1500, poids approximatifs du catalogue) :
- Brides à collerette (WN), à emboîtement glissant et à souder (SO / SW, même colonne du catalogue) et pleines (BL) : valeurs du catalogue pour chaque taille de 1/2" à 24". Les autres types (filetée, collet battu) gardent leur facteur sur la WN.
- Écart notable avec les anciennes valeurs indicatives : la WN des classes 900 et 1500 baisse d'environ 20 à 30 % en 10" et plus (ex. 10" cl. 900 : 150 kg devenu 119 kg, contrôlé par un calcul de volume ≈ 100 à 120 kg) ; la WN en classe 150 baisse de 5 à 10 % de 4" à 10".
- Les facteurs de taille appliqués à la bride pleine (v11.8) sont remplacés par les poids du catalogue ; l'info « poids de bride pleine estimé » disparaît.
- SW au-delà de 3" (2 1/2" en 1500) : pas de poids au catalogue, l'ancien facteur sur la WN est conservé avec l'alerte « hors B16.5 ».
- Les valeurs du catalogue sont lues sur une capture d'écran de téléphone : contrôler quelques lignes avec le catalogue d'origine. Classe 2500 non reprise.

## 12.0
Corrections d'après ASME B16.5-2025, tableau 8 (classe 150, SI) :
- Bride SW : alerte au-delà de 3" (« Socket Welding NPS 1/2 to 3 only »). Vérifié pour la classe 150 ; les autres classes ne sont pas vérifiées.
- Longueur des brides WN classe 150 (contenu d'eau, surface, isolation) : valeurs du tableau (longueur Y + ressaut de 2 mm). Écart de 1 à 13 mm, surtout du 16" au 24" où l'ancienne valeur était trop grande (par ex. 24" : 168 mm devenu 153 mm).
- Non modifié : les épaisseurs de bride de l'application (longueur des goujons) sont celles d'éditions plus anciennes ; l'édition 2025 donne des épaisseurs minimales plus faibles (1/2" : 9,7 mm contre 11,2 mm). À aligner si votre projet applique l'édition 2025.

## 11.9
- Contrôle de l'apport de chaleur duplex : en plus de l'énergie d'arc (limites comparées comme avant), la fiche affiche l'apport avec rendement de procédé (TIG 0,6 ; électrode enrobée 0,8, source TWI). Exemple : 2,4 – 3,6 kJ/mm d'énergie d'arc = 1,44 – 2,16 kJ/mm avec rendement. La convention à retenir (avec ou sans rendement) dépend de la spécification du projet.

## 11.8
- Bride pleine (BL) : le poids n'est plus fixé à 0,9 × bride à collerette. Facteur selon la taille : 0,9 jusqu'à 3", 1,05 en 4", 1,08 en 6", 1,15 en 8", 1,27 en 10", 1,35 à partir de 12" (une bride pleine plus grande est plus lourde qu'une WN, sans alésage). Facteurs tirés des tableaux publiés par Wermac (classes 150 et 300), valeurs approchées ; au-delà de 12", valeur estimée.
- Contrôle de la liste : info « poids de bride pleine estimé au-delà de 3" » ; bride SW au-delà de 3" (info) et de 4" (alerte) : les sources divergent sur la taille maximale, à vérifier avec le fabricant. Aucun blocage.

## 11.7
- Coudes grand rayon 1/2" et 3/4" : le rayon est celui du 1" (38 mm, ASME B16.9) au lieu de 19 et 28,6 mm. Longueur développée, surface, contenu d'eau et isolation doublés en 1/2" (+33 % en 3/4"). Le poids ne change pas (valeur de catalogue). Valeur 38 mm vérifiée sur les tableaux publiés par Wermac.
- Vérification (sans changement) : longueurs de réductions (H) et cotes C des tés égaux et réduits conformes aux tableaux B16.9 publiés.

## 11.6
Poids des raccords forgés alignés sur le catalogue ROKE « Forged fittings 2024 » (ASME B16.11) :
- Coudes SW 90° et 45° (3000, 6000, 9000), tés SW, coudes filetés 90° et 45° (2000, 3000, 6000) : poids du catalogue pour chaque taille listée ; le modèle de calcul reste utilisé pour les tailles ou classes absentes du catalogue.
- Weldolets (STD, XS, SCH 160 / XXS, jusqu'à 24"), sockolets et threadolets 3000# et 6000# : poids du catalogue.
- Les valeurs du catalogue qui paraissent erronées ou illisibles ne sont pas utilisées : té SW 1/2" 3000# (0,18 kg, plus léger que le coude), té SW 2" 6000# (3,76 kg, identique au coude), coudes filetés 45° 3000# en 1 1/2" et 2".
- Attention : pour le coude SW 1/2" le catalogue ROKE (0,23 kg en 3000#, 0,43 kg en 6000#) est plus lourd que Pipedata (0,15 et 0,22 kg, appliqués en v11.5). C'est maintenant le catalogue ROKE qui est utilisé, pour garder une seule source cohérente sur toutes les tailles.

## 11.5
- Coudes forgés SW 1/2" (ASME B16.11-2016) : poids alignés sur Pipedata (90° : 0,15 kg en 3000#, 0,22 kg en 6000# ; 45° : 0,13 kg en 3000#, 0,20 kg en 6000#). Avant : 0,201 / 0,114 / 0,148 kg pour 90° 6000#, 45° 3000#, 45° 6000#. Les autres tailles restent calculées par le modèle (écart possible, à calibrer avec d'autres relevés).

## 11.4
Contrôle de la liste : nouvelles alertes.
- Quantité négative (erreur) distinguée de quantité nulle ou vide.
- Quantité non entière pour une pièce autre qu'un tube (les joints sont comptés par pièce entière).
- Schedule inexistant dans la taille (le calcul utilise STD).
- Réduction dont le second diamètre est absent ou identique au premier.

## 11.3
- Tube dont le schedule n'existe pas dans la taille : le poids est maintenant calculé avec le schedule STD et un avertissement l'indique (comme pour les raccords). Avant, le tube était compté à 0 kg.
- Contenu d'eau (épreuve hydraulique) : brides (sauf pleines) et vannes (à brides et BW) comptent maintenant le volume de leur passage, sur leur longueur. Forgés SW et oléts restent négligés.
- Consommables : argon à la torche = temps d'arc ÷ facteur de marche (60 %) + pré/post-gaz (20 s par joint) ; débit titane distinct (20 L/min). Nouveaux paramètres modifiables. Demi-angle de chanfrein de 30° (au lieu de 37,5°) pour duplex, super duplex, titane et aluminium, comme dans leurs WPS.

## 11.2
- Soudeurs (WPQ) : impression PDF d'une fiche de qualification par soudeur (bouton sur chaque fiche, ou « PDF : tous les soudeurs »). Fiche d'une page : en-tête, identité et coupon d'essai, domaine qualifié (diamètre, épaisseur déposée, positions), date de validité, résultats d'essais, tableau de continuité des 6 mois (QW-322) et cases de signature.

## 11.1
- WPS / PQR : nouveau champ « Essai de résilience (Charpy) », affiché sur la fiche et dans le PDF (bloc gaz et PWHT).
- Acier carbone basse température (A333 Gr. 6) : la génération automatique remplit l'essai Charpy à −46 °C (critères B31.3 Tableau 323.3.5, à confirmer avec la spécification du projet) et propose la baguette TIG ER80S-Ni1 (SFA 5.28) au lieu de ER70S-2, limitée en température. Le numéro A-No de ce métal d'apport est marqué « à confirmer ». Les consommables suivent la même baguette.

## 11.0
- Nouvelle sous-vue Soudure › Soudeurs (WPQ) : registre des qualifications de soudeurs (nom, poinçon, procédé, WPS, coupon d'essai : diamètre, épaisseur déposée, couches, position, P-No, F-No, classe d'apport, support envers, résultats).
- Domaine qualifié calculé (ASME IX, indicatif) : diamètre (< 25 mm : du diamètre soudé à illimité ; 25 à < 73 mm : ≥ 25 mm ; ≥ 73 mm : ≥ 73 mm), épaisseur déposée maximale (2 T, illimitée à partir de 19 mm avec 3 couches ou plus, à vérifier QW-452.1), positions (1G, 2G, 5G, 6G).
- Validité : 6 mois après le dernier soudage avec le procédé (QW-322), alerte « expirée » ou « expire dans N jours ».
- Sauvegardé avec le projet, exporté en JSON et dans la feuille Excel « Soudeurs-WPQ ». Aide mise à jour.

## 10.9
- WPS liée à plusieurs PQR : avertissement ⚠ quand la réunion des plages d'épaisseur comporte un trou (ex. PQR 2 mm et PQR 20 mm : 4 – 4,76 mm non qualifié). Avant, la WPS affichait seulement « 1,6 – 40 mm ».

## 10.8
- Té égal 2" STD : 1,88 kg ramené à 1,30 kg (valeur précédente incohérente avec les tés voisins et la géométrie du tube ; à confirmer avec le catalogue du fabricant).
- Coudes 45° grand rayon : poids = moitié du coude 90° (8", 10", 16" étaient environ 10 % trop lourds).

## 10.7
Consommables de soudage (revue de l'ingénieur soudure) :
- Purge argon paramétrable : longueur purgée par joint (1 m) et nombre de renouvellements (5) dans « Paramètres ».
- La purge n'est plus comptée sur les soudures d'angle (forgés SW, brides) et l'est maintenant pour P11 et P22 (argon de protection envers prévu dans les WPS).
- Oléts calculés en pénétration complète (chanfrein) au lieu d'une soudure d'angle.
- Bride SO : deux cordons d'angle (extérieur et intérieur).

## 10.6
- WPS / PQR automatiques : nombre de passes réaliste pour les fortes épaisseurs, calculé à partir de la section du chanfrein (25 mm : environ 20 passes en cordons étroits, 9 en cordons larges, au lieu de 9 et 5). Les passes identiques sont regroupées sur une ligne avec une colonne « Qté » (ex. passes 3–17), ce qui garde la fiche sur une page. Le croquis dessine le nombre total de cordons.
- Apport de chaleur : contrôle automatique des limites duplex (0,5–2,5 kJ/mm) et super duplex (0,5–1,5 kJ/mm) avec les valeurs minimales et maximales de V et A ; avertissement ⚠ si hors limite (sans rendement d'arc, à confirmer avec la spécification du projet).
- Consommables : les pièces « Sans ISO » sont maintenant séparées par matériau (Sans ISO · Acier carbone, Sans ISO · Inox 316…).

## 10.5
Corrections issues de la revue croisée (programmation, tuyauterie, soudure) :
- Poids des coudes et des tés : la masse volumique du matériau était ignorée (un coude 5" STD en aluminium pesait comme en acier : 0,65 kg au lieu de 0,22 kg). Corrigé ; inox +1 à 2 %.
- Consommables : le métal déposé tient compte de la masse volumique du matériau (titane, aluminium, nickel, cuivre).
- WPS / PQR : le diamètre n'est pas une variable essentielle d'une procédure (il l'est pour les soudeurs). Un PQR qualifie maintenant tous les diamètres, comme sur votre WPS (« Pipe Dia Range : All ») ; la règle « Ø ≥ 25 mm » est supprimée.
- Saisie des plages de courant, tension et vitesse : « 90-120 », « 90, 120 » et « 10 - 13 » sont reconnus (avant, « 90-120 » donnait 90 et un apport de chaleur trop faible).
- WPS / PQR automatiques : le traitement thermique après soudage est décidé sur l'épaisseur maximale de la WPS, pour que le PQR et la WPS soient cohérents.
- Croquis : cordons larges dessinés à 11 mm au lieu de 13 mm.
- Fichier REVUE-v10.5.md : constats et améliorations proposées non appliquées.

## 10.4
- Croquis du joint soudé (PDF WPS / PQR) : les passes sont dessinées par couches, comme sur les WPS d'origine. Passe de fond, passe chaude, remplissage, puis finition faite de plusieurs cordons côte à côte pour les fortes épaisseurs (cordons étroits) ou d'un ou deux cordons balayés larges, avec numérotation des cordons.
- Largeur maximale du balayage ramenée à 2 × diamètre d'âme de l'électrode (comme sur la WPS 04/AR299).
- WPS automatiques : ajout de la mention « Number of beads : n selon l'épaisseur (variation max. ±25 % des passes enregistrées au PQR) ».

## 10.3
- WPS / PQR automatiques : choix des passes de remplissage et de finition pour les épaisseurs > 10 mm, étroites (cordon filiforme) ou larges (cordon balayé).
- Passes larges : moins de passes, vitesses réduites sur le remplissage et la finition, technique renseignée (passe de fond et passe chaude filiformes, remplissage et finition balayés, largeur max. 3 × Ø d'âme), apport de chaleur recalculé.
- Le choix est sauvegardé avec le projet ; les fiches automatiques non modifiées sont régénérées dès qu'on change le choix.

## 10.2
- Consommables : l'inox (304L, 316L, 321, 347) et le duplex (2205, 2507) comptent maintenant le poids d'électrodes enrobées (E308L-16, E316L-16, E347-16, E2209-17, E2594-16) pour le remplissage, la passe de fond restant en TIG, comme dans les WPS générées. Nickel, cuivre, titane et aluminium restent tout en TIG.
- Aide et note de calcul mises à jour (FR/EN).

## 10.1
- WPS / PQR : le bouton « Ajouter notre modèle (acier carbone) » est supprimé, la génération automatique depuis la liste de matériel le remplace.
- PDF : chaque WPS et chaque PQR tient sur une seule page (la mise en page se resserre automatiquement en 4 niveaux si la fiche est longue).
- Chiffres clés et légendes du croquis ajustés pour rester lisibles en mode compact.

## 10.0
- WPS / PQR : génération automatique depuis la liste de matériel. Le bloc « Besoins du projet » détecte les matériaux (16 familles : acier carbone, A333, P11, P22, inox 304L/316L/321/347, duplex, super duplex, Inconel 625, Monel, cupronickel, cuivre, titane, aluminium), les plages d'épaisseur et de diamètre, les soudures bout à bout et SW.
- Le bouton « Générer les WPS / PQR depuis la liste » crée par matériau la WPS et les PQR couvrant toute la plage d'épaisseur (ASME IX, second PQR sur coupon mince si nécessaire), avec métal d'apport, préchauffage, traitement thermique selon l'épaisseur, passes GTAW / SMAW et apport de chaleur.
- Fiches automatiques remplacées à la régénération tant qu'elles ne sont pas modifiées ; celles modifiées à la main sont conservées. Valeurs indicatives, à remplacer par les résultats réels des essais.

## 9.9
- WPS / PQR : le bouton « Ajouter l'exemple 03/RB 004 (duplex) » est supprimé ; seul le modèle acier carbone reste proposé. Les fiches déjà créées sont conservées.

## 9.8
- PDF WPS / PQR : nouveau modèle moderne qui remplace l'ancienne mise en page de formulaire.
- Bandeau d'en-tête coloré avec logo, type de document et numéro ; cartes d'identification ; chiffres clés (épaisseur, diamètre, positions, apport de chaleur).
- Croquis du joint sur panneau (préparation et joint soudé), blocs à lignes alternées, tableau des passes avec apport de chaleur en évidence, technique, méthode, signatures, pied de page avec pagination.

## 9.7
- WPS / PQR : bouton « Ajouter notre modèle (acier carbone) » qui crée WPS-001 et PQR-001 : ASTM A106 Gr. B (P-No 1), GTAW (ER70S-2, passe de fond) + SMAW (E7018), 6G montant, chanfrein 37,5°, écartement 2,5 mm, talon 1,5 mm, 4 passes avec apport de chaleur calculé.
- Valeurs indicatives, marquées « MODEL » dans les remarques : à remplacer par les résultats réels de la qualification.
- En-tête WPS : le nom du projet est repris si le champ projet est vide.

## 9.6
- PDF WPS / PQR remis en page comme les documents d'origine : en-tête avec logo et société, titre, bloc d'identification, croquis (Diameter, Thickness, Weld pass number), métal de base / position, métal d'apport / gaz, tableau des passes à en-têtes groupés (Filler metal, Current), technique, préchauffage / traitement thermique, méthode, signatures. Libellés en anglais comme les formulaires.
- En-tête spécifique de la WPS (projet, DOC N°, Rév., date, feuille).
- Nouveaux champs : projet, fabricant du métal d'apport, source de chauffage, maintien du préchauffage ; WPS associée dans le PQR.
- Exemple 03/RB 004 complété avec les textes d'origine ; le bouton met à jour les fiches d'exemple déjà créées.

## 9.5
- WPS / PQR : impression PDF (par fiche, ou tout le registre) au format formulaire, générée sans bibliothèque, hors ligne.
- Croquis du joint : chanfrein préparé et joint soudé avec passes numérotées, cotes d'angle, d'écartement, de talon et d'épaisseur. Joints en V, en X, bord droit et soudure d'angle (T).
- Nouveaux champs : société, intitulé, spéc. client, conception du joint, angle, écartement, talon, épaisseur de métal déposé, traitement thermique (durée), gaz de traînard, technique (cordon, oscillation, multi-passes, électrodes, gougeage, mode).
- PDF : en-tête, identification, métal de base et d'apport, position, préchauffage, tableau électrique avec énergie, technique, remarques, domaine qualifié, cases de signature. Fiches de plusieurs pages gérées.
- L'exemple 03/RB 004 reprend les données du croquis. Aide FR/EN mise à jour.

## 9.4
- Soudure : nouvelle sous-vue « WPS / PQR » (registre des descriptifs et qualifications de soudage).
- Saisie : procédé, métal de base (P-No, nuance), métal d'apport, position, préchauffage, passes (courant, tension, vitesse).
- Calcul de l'apport de chaleur par passe et du domaine qualifié du PQR (ASME IX, indicatif : épaisseur, diamètre, positions).
- Lien WPS vers PQR et bloc « Couverture du projet » (combinaisons diamètre / schedule couvertes).
- Bouton « Ajouter l'exemple » (WPS 03/RB 004 et PQR 03/RB 004, duplex A790).
- Sauvegarde avec le projet, export JSON et feuille « WPS-PQR » dans le fichier Excel. Aide FR/EN mise à jour.

## 9.3
- Onglet « Matériaux » : Peinture et Consommables regroupés (deux sous-vues). 7 onglets au lieu de 8.
- Colonne « Source du poids » (Catalogue, Estimé, Calcul, Saisi, Imposé) en dernière colonne du CSV et du détail Excel.
- Bloc « Contrôle de la liste » sous les totaux : erreurs (doublon, quantité, longueur ou poids nul), alertes (vanne forgée 800 > 2", papillon en classe 800), infos (poids estimé, ligne sans ISO).
- Aide FR/EN mise à jour.

## 9.1
- Regroupement des onglets de soudure : un seul onglet « Soudure » avec trois sous-vues (Totaux, Atelier SW, Chantier FW). 8 onglets au lieu de 10. Aide mise à jour.

## 9.0
- Nettoyage : suppression du code mort des marqueurs de scan (déplacement, ajout, renumérotation, zoom) qui n'était plus relié à aucun bouton. Aucun changement visible ; sélecteur d'ordre des ISO et annulation vérifiés.

## 8.9
- Clapet wafer Pipedata classe 900 : 10" réel (204 kg, L 241, Ø 435) au lieu de l'estimation. Données classe 2500 (2", 3", 10") enregistrées, la classe 2500 n'est pas encore proposée dans la liste des classes de vannes.

## 8.8
- Papillon en classe 800 : avertissement dans la fiche (n'existe pas en forgé API 602 ni dans Pipedata).

## 8.7
- Vanne à boisseau sphérique forgée classe 800 (SW/NPT) : poids du catalogue Allied Industrial Products, 1/2 à 2" (0,7 ; 1,0 ; 1,9 ; 2,5 ; 3,3 ; 4,7 kg). Au-delà de 2" : avertissement et extrapolation.

## 8.6
- Clapet forgé SW (Pipedata, horizontal) : poids et cotes réels en classe 800 (½, ¾, 1, 1½, 2") et classe 1500 (½ à 2"), pour clapet à battant et à piston. 1¼" interpolé (estimé).

## 8.5
- Robinet à soupape forgé SW (Pipedata) : poids et cotes réels en classe 800 (½, ¾, 1, 1½, 2") et en classe 1500 (½ à 2", dont 1¼"). 1¼" en classe 800 interpolé (estimé). Classe 1500 SW reconnue aussi pour le robinet à soupape.

## 8.4
- Swage nipple : ajout de la colonne XXS / SCH 160 du catalogue J.B. Smith / Anvil p.137 (1¼ à 8") ; SCH 40 = STD et SCH 80 = XS reconnus. Longueurs et poids STD/XS vérifiés, inchangés.

## 8.3
- Vannes forgées classe 800 : le 2½" et le 3" n'existent pas (limite 2", API 602) ; suppression de leurs poids estimés et avertissement dans la fiche si une taille > 2" est choisie.

## 8.2
- Robinet-vanne forgé cl.800 SW : poids réel Pipedata du 1¼" (5,9 kg au lieu de 4,8 estimé) et cotes réelles du schéma. Les autres tailles (½ à 2") étaient déjà conformes.

## 8.1
- Clapet wafer Pipedata : classe 1500 réelle de 2 à 14" et classe 900 réelle à 3, 4, 6, 8 et 12" (poids, face à face, Ø corps). Autres tailles interpolées (estimé).

## 8.0
- Clapet wafer Pipedata classe 600 : poids, face à face et Ø corps réels de Pipedata (1,5 à 14"). Au-delà de 14" : estimation Crane recalée (estimé).

## 7.9
- Clapet wafer Pipedata classe 300 : poids, face à face et Ø corps réels de Pipedata (1,5 à 12"), en remplacement de l'estimation Crane. Au-delà de 12" : estimation Crane recalée sur Pipedata (estimé). Classes 900 et 1500 en 4" confirmées.

## 7.8
- Papillon wafer (double excentration) : poids et face à face du catalogue DHV, classes 150 (2 à 48"), 300 (2 à 24") et 600 (3 à 12"). Tailles intermédiaires interpolées (estimé) ; classes 900 et plus : estimation inchangée.
- Nouveau type « Clapet wafer lug à double battant (catalogue ARS) » : face à face, DØ et poids pour les classes 150, 300, 600, 900 et 1500 (2 à 16", 14" max en 900/1500). Le scanner le reconnaît (mot LUG + CHECK/CLAPET).
- Aide : sources DHV et ARS.

## 7.7
- Sélecteur global « Ordre des ISO » sous le projet : Ordre du scan (ordre d'entrée des isométriques) ou Cahier (ISO puis page), appliqué à tous les onglets : Créer spools, Liste, Rapport, Soudure SW/FW, Peinture, Consommables. Choix mémorisé.
- Peinture/Consommables : le réglage local « Ordre du détail » est remplacé par ce réglage global.

## 7.6
- Peinture et Consommables : filtre à sélection multiple (cases à cocher) : un ou plusieurs cahiers d'ISO, ou certaines pages seulement ; case de l'ISO = toutes ses pages ; boutons Tout / Aucun ; résumé « n / N ISO sélectionnés ». Filtre commun aux deux onglets.
- Consommables : le filtre est placé en haut de l'onglet.

## 7.5
- Peinture et Consommables : filtre par cahier d'isométriques (ISO puis page P1, P2…), à la place du filtre ISO simple.
- Détail par ISO affiché par défaut dans l'ordre du scan (ordre d'entrée des isométriques) ; option « Cahier » pour trier par ISO puis page.

## 7.4
- Onglets Peinture et Consommables : filtre par ISO (surface, litres, bidons, baguettes, électrodes et argon d'un seul isométrique ou de tous).

## 7.3
- En-tête : sous-titre remplacé par une description professionnelle (« Préfabrication et métré de tuyauterie industrielle », traduit en anglais) ; plus de chevauchement avec les boutons Importer/Excel/CSV/JSON.

## 7.2
- Scanner (archives) : liste des isométriques triée par défaut dans l'ordre du cahier (ISO en tri naturel L-1, L-2, L-10, puis page), avec en-tête par ISO et nombre de pages.
- Numéro d'ordre de scan sur chaque page archivée ; choix de l'ordre d'affichage : cahier, ordre du scan, dernières modifiées.

## 7.1
- En-tête : correction du chevauchement entre le titre et les boutons Importer/Excel/CSV/JSON sur iPhone et petits écrans (mise en page en grille, titre plus petit sous 430 px, boutons sous le titre sous 350 px).

## 7.0
- Titre et sous-titre traduits en anglais (« Piping Take-Off », « Spool creation · Joints · inches · weight ») ; le titre de l'onglet du navigateur suit la langue.
- Traductions manquantes ajoutées : « Peinture » (cartes par ISO), « + Pièce », « Poids à poser », message des lignes d'exemple.

## 6.9
- Boutons Importer, Excel, Ouvrir Excel, CSV et JSON dans l'en-tête, visibles sur tous les onglets (sur très petit écran : sous le titre).

## 6.8
- Nouveau titre de l'application : « Métré Tuyauterie » (en-tête, onglet du navigateur, installation PWA).

## 6.7
- Bouton « Annuler » dans la barre du projet, disponible sur tous les onglets (avant : uniquement Soudure SW/FW).
- L'annulation couvre maintenant toutes les modifications du projet (lignes de la liste, spools, peinture, consommables, paramètres, soudures). 30 niveaux ; les saisies rapides successives comptent pour une seule action.
- Aide : mention du bouton Annuler.

## 6.6
- Aide corrigée : l'onglet « Assemblage » n'existe pas (c'est « Liste ») ; retrait des passages sur les repères de soudure placés sur le dessin et le mode déplacement, absents de l'écran de scan (seuls le cartouche et le tableau de matériel sont lus). Ajout de la mention de l'onglet Scanner (archives).

## 6.5
- Aide (FR/EN) mise à jour : nouvelles sections « Peinture » et « Consommables de soudage », section « Valeurs de référence et limites », numérotation revue.
- Revue du code : paramètres vides ou négatifs des onglets Peinture et Consommables remplacés par les valeurs par défaut (plus de résultats nuls), perte de peinture bornée à 0–90 %.

## 6.4
- Onglet Consommables : tableau de contenance des bouteilles d'argon (B50 = 10 m³, B40 = 8 m³, B20 = 4 m³, B50 300 bar = 15 m³) avec bouton « Utiliser » pour choisir la bouteille du calcul.

## 6.3
- Nouvel onglet « Consommables » : métal d'apport (baguettes TIG et électrodes enrobées) et argon (torche + purge), par matériau et par ISO.
- Calcul du métal déposé par joint (chanfrein en V ou soudure d'angle pour forgés SW, oléts, brides SO), rendements, nuance de fil selon le matériau (ER70S-2/E7018, ER308L, ER316L…), nombre de bouteilles.
- Paramètres modifiables et enregistrés par projet.

## 6.2
- Nouvel onglet « Peinture » : couches réglables (1ère, 2e, 3e… : désignation, DFT en µm, extrait sec en volume), perte %, taille de bidon.
- Litres par couche (théoriques et avec perte), total du projet, nombre de bidons et détail par ISO ou par spool, à partir des surfaces déjà calculées (règles « sans peinture » respectées).
- Réglages enregistrés par projet.

## 6.1
- Clapet wafer cl.300 et 600 : face à face et poids du catalogue Crane (2" à 24"), au lieu d'un mélange 150/900 (valeurs marquées « estimé » ; Ø corps estimé).

## 6.0
- Clapet wafer à double battant : données Pipedata classe 150 de 1"1/2 à 14" (poids 2 / 3 / 7 / 8 / 18 / 32 / 53 / 98 / 100 kg, face à face, Ø corps).
- Classes 300 et 600 estimées par interpolation entre les classes 150 et 900 (marquées « estimé »).
- Schéma redessiné dans le style « sketch » Pipedata (vue amont avec charnière et battants, coupe avec corps encoché et siège conique).

## 5.9
- Nouveau type de vanne : clapet wafer à double battant (API 594), avec poids, face à face et Ø de corps Pipedata à 4", 8" et 12" en cl.900 et 1500 (6 points), autres tailles interpolées, autres classes estimées.
- Schéma : vue vers l'amont + coupe, cotes L, Ø intérieur et Ø extérieur. Reconnu aussi par le scanner (WAFER / DUAL PLATE + CHECK).

## 5.8
- Robinet à soupape (globe) bridé cl.900 (4", 8", 10") et cl.1500 (4", 8", 12") : poids Pipedata ; autres tailles interpolées (estimées). Remplace l'estimation web.
- Vanne à boisseau bridée cl.900 (6", 12") et cl.1500 (6", 12") : poids Pipedata ; autres tailles recalées sur ces points.
- Correction : les poids spécifiques à l'opercule (cl.900, 1500, 600 > 12") ne s'appliquaient plus par erreur au boisseau, au papillon ni au bouchon.
- Face à face RTJ globe/boisseau cl.900 et 1500 vérifiés conformes aux captures.

## 5.7
- Robinet-vanne forgé SW de 1/2" à 2" (cl.800 et cl.1500) : poids et cotes Pipedata (L, H, Ø volant) intégrés (10 points). La cl.1500 de 2" et moins utilise ces valeurs ; le schéma forgé s'affiche pour la cl.1500 avec extrémités SW.
- Poids des autres vannes forgées 800# recalés sur ces points.

## 5.6
- Vanne à opercule cl.600 de 14" à 24" : poids estimés d'après tables web (piping-world.com, ×0,89), interpolés entre 14", 16" et 24".
- Recherche web sans résultat exploitable pour : clapets cl.900+, globe cl.1500/2500, boisseau cl.900+ (valeurs actuelles conservées).

## 5.5
- Poids estimés complétés à partir de tables web (piping-world.com) : vanne à opercule cl.1500 (2" à 12") et robinet à soupape (globe) cl.900 (2" à 12"). Valeurs recalées sur l'écart constaté avec Pipedata (×0,88 / ×0,90) et toujours signalées « estimées ». À l'ancienne estimation, la cl.1500 était surévaluée d'environ 50 %.

## 5.4
- Vanne à opercule à brides cl.900 : poids Pipedata (SLB) à 1", 2", 4", 6" et 12" (38 / 95 / 192 / 378 / 1550 kg) ; autres tailles interpolées entre ces points (signalées « estimées »). Face à face RTJ vérifiés conformes.

## 5.3
- Papillon à oreilles 12" cl.600 à volant : cotes et poids Pipedata (264 kg, L 140, H 357, Ø 552).

## 5.2
- Papillon à oreilles : 16 points Pipedata intégrés (cl.150 de 2" à 12", cl.300 de 3" à 12", cl.600 à 3", 4" et 6") : poids, face à face (L), levier, H et Ø réels aux tailles relevées.
- Poids aux tailles non relevées : interpolation logarithmique entre les points connus de la même classe, signalée « estimée ».
- Commande par volant (2" cl.150, 6" cl.600) : dessin avec réducteur et volant vu de face, cotes Pipedata.

## 5.1
- Onglet Information : sous « Ajouter à la liste », détail des tubes et accessoires de la liste (désignation, ISO · spool, longueur ou quantité, poids), totaux tubes / accessoires, bouton ✕ par ligne et bouton « Vider » (avec confirmation).

## 5.0
- Vannes papillon (wafer et à oreilles) : disposition Pipedata (vue de face avec corps à oreilles et trous de boulons, levier, vue de côté).
- Cotes réelles relevées dans Pipedata pour le papillon à oreilles cl.300 à 3", 6" et 12" (levier, H, Ø) ; face à face API 609 (BF_FF) ; poids Pipedata à 3", 6" et 12" (11,36 / 28,18 / 130,90 kg).

## 4.9
- Coudes : biseaux de soudure à 37,5° (avec talon) aux deux extrémités, comme dans Pipedata.
- Vannes papillon (wafer et à oreilles) : nouveau schéma, élévation en demi-coupe (corps, disque, tige, bague, levier ou réducteur) + vue de bout (cercle de boulons pour les oreilles). Seule la cote L est réelle.
- Tés et coudes forgés : déjà en coupe ASME B16.11, inchangés.

## 4.8
- L'onglet « Assemblage » s'appelle maintenant « Liste » (c'est la liste de calcul où arrivent les pièces ajoutées).
- Onglet Information : sous le bouton « Ajouter à la liste », un résumé en direct (nombre de pièces, kg, m²) et un bouton « Voir la liste ».

## 4.7
- Vannes à boisseau sphérique (BW et à brides) : schéma comme Pipedata, vue de bout + vue de côté extérieure, levier (petites tailles) ou réducteur + volant (à partir de 3"), non à l'échelle ; cotes L et H réelles (H en lettre quand la hauteur n'est pas connue).

## 4.5
- Vannes forgées 800# (opercule, soupape, clapet) : schéma de principe en demi-vue extérieure + demi-coupe hachurée (non à l'échelle). Les cotes L, H et Ø du volant ne sont affichées en chiffres qu'aux tailles relevées dans Pipedata (opercule 1/2" fileté, 1" SW, 2" fileté ; soupape 1" SW ; clapet 1" SW) ; sinon seules les lettres L, H, Ø sont indiquées.

## 4.4
- Vannes à brides (opercule, soupape, clapet à battant) : nouveaux schémas de principe en demi-vue extérieure + demi-coupe hachurée (corps, chapeau, étrier, tige, volant, coin, clapet), dessin non à l'échelle comme dans Pipedata ; les cotes affichées restent les vraies valeurs.

## 4.3
- Vannes à opercule et à soupape : retour au dessin précédent (le dessin en demi-coupe de la 4.2 était mal proportionné).

## 4.1
- Schémas Pipedata plus fidèles : réductions (concentriques et excentriques) et tés redessinés en demi-vue extérieure + demi-coupe hachurée, avec biseaux de soudure à 37,5°, traits de biseau et congé du té.

## 4.0
- Onglet Information : schémas redessinés dans le style « croquis Pipedata » (fond blanc, traits noirs fins, coupes hachurées, cotes à flèches, texte léger) pour les vannes, brides, coudes, tés, réductions, fonds et raccords forgés. Les dimensions restent inchangées.

## 3.9
- Nouveau : Swage nipple concentrique / excentrique (catégorie Réduction) : grand et petit diamètre, schedule par extrémité (ex. SCH STD × SCH 80), longueur A du tableau fabricant (estimée au-delà de 2\"), poids, peinture, 2 joints (0 si extrémités filetées).
- Scanner : lecture de « SWAGE (CONC), SCH STD X SCH 80, BEXPE ».
- Scanner : les lignes « Désignation non reconnue » peuvent être ajoutées à la main (« Ajouter comme… » : catégorie au choix) et un bouton Masquer / Afficher les lignes non reconnues est ajouté.

## 3.8
- Piquages (sockolet, weldolet, threadolet) : le grand diamètre (ligne) et le petit diamètre (piquage) sont affichés et modifiables (scanner, fiche, édition) ; poids, soudures et pouces sont calculés sur le petit diamètre.
- Scanner : lecture du diamètre dans la désignation quand la colonne ND est illisible (« … | 2x3/4\" », « … | 2 », « … 3/4 ») ; le diamètre de la ligne n'est plus appliqué par erreur.
- La désignation et l'export CSV indiquent « grand × petit » (ex. Sockolet 2\" × 3/4\" 3000#).

## 3.7
- Scanner : la boulonnerie (tiges filetées + écrous, vannes bridées) est masquée ; bouton « Afficher la boulonnerie » pour la voir et la modifier en cas de besoin. Elle reste comptée automatiquement avec les brides.
- Nouveau raccord forgé « Fond fileté (NPT) » : le bouchon CAP 3000# NPT n'est plus approché par un fond soudé ; 0 joint à souder.
- Vannes forgées classe 800 (robinet API 602, A105, SW ou NPT) : classe 800 disponible pour les vannes, poids indicatif estimé, 2 joints si SW. Le scanner lit « 800# » ou « API 602 » (même si l'OCR lit « 8002 »).

## 3.6
- Supprimé : les deux limites réglables (poids max d'un spool, tube max). Le contrôle de tube > 12 m reste fixe.
- Scanner : les lignes « tige filetée + écrous » sont toujours masquées (la boulonnerie reste comptée automatiquement avec les brides).
- Scanner : plus de confirmation « lignes sans spool » à l'ajout (les spools se créent à la main ensuite).
- Correction : un robinet-vanne dont la description cite « joint spirale » ou « chapeau boulonné » n'était plus ignoré ; sa matière n'est plus lue « inox 316 » à cause du joint (corps A216 WCB = acier carbone).

## 3.5
- Nettoyage : 47 fonctions inutilisées retirées (anciens restes du scanner : tampons, spools, soudures et cotes du dessin ; fonctions mortes) — fichier allégé de 56 Ko, démarrage et scan plus rapides.
- Créer spools : limites de transport réglables (poids max d'un spool, tube max, 5000 kg et 12 m par défaut) et contrôle automatique par spool : tube trop long, spool trop lourd, pièces sans joint à souder.
- Chaque spool affiche aussi sa longueur de tube et sa surface de peinture.

## 3.4
- Scanner : si le moteur de lecture ne peut pas se charger (page ouverte dans l'application Claude), un seul message clair remplace la liste de pages vides ; délai de chargement réduit à 60 s.

## 3.3
- Scanner : le moteur de lecture (Tesseract) charge maintenant sa langue depuis jsDelivr (au lieu de tessdata.projectnaptha.com, parfois bloqué), avec repli sur l'ancienne adresse, affichage de l'étape de chargement, et arrêt avec message clair après 150 s au lieu de rester bloqué sur « Lecture de la page 1 ».

## 3.2
- Création automatique des spools par Claude supprimée (lecture d'isométrique, demande à copier, réponse à coller, import PDF, prompt IA) : les spools se créent à la main dans « Créer spools ».
- Scanner plus rapide : seuls le cartouche et le tableau de liste de matériel sont lus (plus de lecture des tampons, spools, soudures et cotes du dessin). Les joints sont calculés par les règles : coude 2, réduction 2, té 3, bride 1, fond 1…
- L'import JSON / CSV est conservé.

## 3.1
- Import tolérant : alias de champs (anglais/français), longueurs en mm, formats « 6 in », matériaux (A106, 316L…), listes à la racine ou imbriquées par page/spool.
- Rapport de contrôle détaillé avant import (corrections, lignes ignorées, valeurs permises).
- Contrôles automatiques : spool sans soudure atelier, tube > 12 m, comparaison avec le total tube de la nomenclature (champ « bom »).
- Bouton « Copier le prompt IA » : prompt complet + format JSON à donner à Claude avec le PDF.

## 3.0
- Import : un tube de plus de 12 m dans un spool est coupé automatiquement en parties de 12 m maximum (spools SP04, SP04-B…), avec un joint FW chantier ajouté.

## 2.9
- « Créer spools » : option « Coller du JSON ou du CSV » : on colle le texte reçu de Claude (même avec du texte autour), résumé puis import.

## 2.8
- Le bouton d'import de « Créer spools » accepte maintenant aussi les PDF (« Importer des spools (PDF ou JSON) ») : un PDF est lu par Claude pour l'ISO choisi (aperçu à valider) ; si Claude est indisponible, un message explique comment obtenir un JSON à importer.

## 2.7
- « Lire l'isométrique avec Claude » (version publiée sur claude.ai) : accepte directement un PDF (choix de la page, dessin rendu en entier et recadré, repères SP lus dans le texte du PDF) ou une image ; Claude repère les X, les repères SP et les cotes ; aperçu avec l'image à valider avant création des spools. Si Claude n'est pas accessible, un message donne la raison et un mode copier/coller est proposé.

## 2.6
- « Créer spools » : bouton « Importer des spools (fichier) » : charge un fichier JSON ou CSV déjà réparti par spool ; résumé (lignes, spools, ISO) puis Importer / Ajouter / Remplacer les ISO existants ; les spools apparaissent créés avec poids, peinture et soudures.

## 2.5
- Tubes : choix du nombre de joints (auto, 0, 1, 2, 3, 4) dans la fenêtre de « Créer spools » et dans les lignes de spool.

## 2.4
- Vannes : nouveau choix « Raccordement » (formulaire Information) : bridée RF/RTJ = 0 joint (par défaut), BW ou SW = toujours 2 joints × diamètre. Le scanner reconnaît BW / SW dans la description.

## 2.3
- Vannes à brides (RF / RTJ) : 0 joint, aucun pouce à souder (montage boulonné), y compris les petites vannes ≤ 2". Seule une vanne BW compte 2 joints.

## 2.2
- « Déplacer vers une autre page » disponible pour toutes les pièces : brides, vannes, coudes, tés, accessoires et pièces libres (la pièce libre ouvre maintenant la fenêtre, sans choix de joints).

## 2.1
- « Créer spools » : dans la fenêtre d'une pièce, « Déplacer vers une autre page » coupe un tube (ou déplace des pièces) vers une autre page du même ISO (ex. de P3 vers P4) pour continuer un spool.

## 2.0
- Onglet « Rapport par spool » renommé « Rapport par page/Spool » (Report per page/Spool).

## 1.9
- Aide : le bouton « ? » en haut (près de l'icône de scan) contient maintenant le principe du programme, le mode d'emploi et les anciennes définitions, en français et en anglais ; l'onglet « Aide » est supprimé.
- Traduction anglaise de l'onglet Soudure et de l'onglet « Créer spools ».

## 1.8
- Nouvel onglet « Aide » : principe du programme et mode d'emploi (scanner, créer les spools, soudures SW/FW, conseils).

## 1.7
- Fenêtre de joints : choix adaptés à la pièce (coude 0-2, té 0-3, vanne 0-2…).
- Quantité ou longueur supérieure à la liste de matériel : la fenêtre vibre et demande de vérifier les quantités.

## 1.6
- « Créer spools » : boulonnerie jamais affichée ; chaque spool a une couleur de fond différente.
- Pouces à souder affichés avec 2 décimales (ex. 2,75).
- Soudure chantier (FW) : repère des spools reliés par chaque soudure (ex. SP3/SP4), modifiable.

## 1.5
- SW + FW = total de l'onglet « Soudure » : le chantier (FW) reprend aussi les joints prévus par la règle automatique mais non retenus dans les spools créés.

## 1.4
- Onglet « Soudure » : total des pouces et joints calculé d'après la liste de matériel avec les règles automatiques (coude 2 joints, té 3 joints…), avec écart signalé si les spools retiennent moins de joints.
- Onglet « Soudure atelier (SW) » : pouces et joints d'après les pièces affectées dans « Créer spools » (joints choisis).
- Onglet « Soudure chantier (FW) » : reste des pièces non affectées à un spool.

## 1.3
- Données qui disparaissaient : synchronisation entre onglets/fenêtres (une fenêtre ancienne n'écrase plus les données récentes), copie de secours dans IndexedDB, stockage persistant demandé au navigateur, ISO et marquages X mémorisés par projet.
- « Créer spools » : la liste de matériel se marque par un X ; toucher un coude, té, vanne, etc. ouvre une fenêtre qui demande le nombre de joints (tube : longueur et extrémités).

## 1.1
- Nouvelle identité : icône violette (tuyau à bride, points de soudure), entête violet avec motif de spool, pour se distinguer des autres applications.

## 1.0
- Première version de l'application Spool, issue de « Poids tuyauterie + scan » v9.9 : ouverture sur « Créer spools », stockage séparé.

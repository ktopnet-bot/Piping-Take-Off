# Revue croisée v10.5

Trois relectures : programmation (tests, erreurs console sur tous les onglets, syntaxe), ingénieur tuyauterie, ingénieur soudure. Les constats des deux ingénieurs viennent d'une lecture du code et de calculs à la main ; ceux marqués « à confirmer » demandent une vérification dans la norme ou le catalogue.

## Corrigé dans la v10.5 (vérifié par un test)
1. Coudes et tés : masse volumique ignorée (aluminium ×2,9 trop lourd).
2. Consommables : densité du métal déposé fixée à 7,85 pour tous les matériaux.
3. WPS/PQR : « diamètre ≥ 25 mm » supprimé (le diamètre n'est pas une variable essentielle d'une procédure ; source TWI, ASME IX QW-403.16 / QW-452.3 pour les soudeurs).
4. Saisie « 90-120 » ou « 90, 120 » mal lue.
5. PWHT du PQR et de la WPS décidé sur la même épaisseur.
6. Largeur des cordons larges du croquis.

## Tuyauterie : à décider
- TEE_KG 2" = 1,88 kg, valeur probablement trop haute (≈ 1,2 kg attendu), à vérifier au catalogue.
- ELB_KG 45° GR : 8", 10", 16" supérieurs d'environ 10 % à la moitié du 90°.
- Coude 1/2" : rayon calculé 19 mm au lieu de 38 mm (cote A B16.9) : surface, contenu et isolant sous-estimés de moitié.
- Schedule absent d'une taille : tube compté à 0 avec simple avertissement, alors que les raccords se replient sur STD.
- Encombrement des extrémités d'une réduction ou d'un té réduit : dépend du côté raccordé.
- Contenu d'eau : brides, vannes, forgés et piquages non comptés (épreuve hydraulique sous-estimée).
- Bride pleine : facteur 0,9 du WN à revoir ; bride SW proposée sur des tailles non fabriquées.
- Quantités fractionnaires ou négatives, tube de longueur nulle sans message.

## Soudure : à décider
- Purge argon : volume figé (1 m de tube × 5 renouvellements), comptée aussi sur les soudures d'angle, absente pour P11 et P22 alors que la WPS prévoit de l'argon.
- Argon torche : seulement le temps d'arc ; ajouter facteur de marche, pré/post-gaz, débit par matériau (titane 15–25 L/min).
- Chanfrein des consommables : un seul demi-angle (37,5°), sans talon ; option chanfrein étroit pour t > 19 mm.
- Oléts comptés en angle (pénétration complète en réalité) ; bride SO : un seul cordon d'angle compté au lieu de deux.
- PQR : épaisseur déposée par procédé (GTAW + SMAW) non utilisée ; règle T ≥ 38 mm compte les passes au lieu des couches (à confirmer).
- Union de plusieurs PQR : ne détecte pas les trous entre plages (ex. 3–4,76 mm).
- Apport de chaleur : limites duplex (0,5–2,5) et super duplex (0,5–1,5) non contrôlées ; ajouter min/max séparés et la convention (avec ou sans rendement d'arc).
- Nombre de passes généré trop faible pour les fortes épaisseurs (25 mm : 9 passes, réaliste 22–27) ; nécessite un tableau de passes groupé.
- LTCS : bloc résilience (température, énergie) manquant ; ER70S-2 limité en température, ER80S-Ni1 à proposer.
- P22 : PWHT systématique même en faible épaisseur (exemptions B31.3 à confirmer) ; vitesses de chauffe/refroidissement absentes.
- A-No incohérent entre duplex (8) et super duplex (N.A.) ; à harmoniser après vérification QW-442.
- Qualification des soudeurs (WPQ) : le diamètre y est essentiel (25 mm / 73 mm) ; module à créer.

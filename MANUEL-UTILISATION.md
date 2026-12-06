# ProfileKerf — Manuel d’utilisation

**Version de référence : 1.0.0.1**  
**Application Windows — guide en français**

Ce manuel décrit les commandes et les comportements présents dans le projet ProfileKerf. Il s’adresse à la personne qui prépare les listes de coupe, à l’opérateur qui les exécute et à la personne qui prépare les achats. Les exemples sont indicatifs : les dimensions, angles, tolérances, capacités des machines et longueurs réellement disponibles doivent toujours être confirmés avec les plans et les spécifications de l’atelier.

> **Important — validation avant fabrication.** Le résultat est une proposition de placement calculée à partir des informations saisies ou extraites du dessin. Vérifiez les unités, la désignation, les angles, la largeur réelle du profilé, les chutes, les contraintes de machine et les pièces non placées avant de commander ou de couper. Un dessin STEP importé doit notamment être contrôlé dans la fenêtre de révision.

## Sommaire

1. [À quoi sert ProfileKerf](#1-à-quoi-sert-profilekerf)
2. [Démarrer et comprendre la fenêtre principale](#2-démarrer-et-comprendre-la-fenêtre-principale)
3. [Préparer une liste de coupe de profilés](#3-préparer-une-liste-de-coupe-de-profilés)
4. [Paramètres des profilés](#4-paramètres-des-profilés)
5. [Saisir les longueurs et les unités](#5-saisir-les-longueurs-et-les-unités)
6. [Angles, orientation et coupes partagées](#6-angles-orientation-et-coupes-partagées)
7. [Longueurs de stock spécifiques](#7-longueurs-de-stock-spécifiques)
8. [Calculer et lire le résultat des profilés](#8-calculer-et-lire-le-résultat-des-profilés)
9. [Importer et exporter des données de profilés](#9-importer-et-exporter-des-données-de-profilés)
10. [Importer un dessin STEP](#10-importer-un-dessin-step)
11. [Prévisualiser, imprimer et exporter en PDF](#11-prévisualiser-imprimer-et-exporter-en-pdf)
12. [Étiquettes de pièces](#12-étiquettes-de-pièces)
13. [Coupe de plaques](#13-coupe-de-plaques)
14. [Rapport final : poids, coûts et statistiques](#14-rapport-final--poids-coûts-et-statistiques)
15. [Gestion du stock de chutes](#15-gestion-du-stock-de-chutes)
16. [Projet, préférences et fichiers de données](#16-projet-préférences-et-fichiers-de-données)
17. [Langue, couleurs et affichage](#17-langue-couleurs-et-affichage)
18. [Raccourcis clavier](#18-raccourcis-clavier)
19. [Résolution des problèmes](#19-résolution-des-problèmes)
20. [Liste de contrôle avant l’atelier](#20-liste-de-contrôle-avant-latelier)

## 1. À quoi sert ProfileKerf

ProfileKerf est une application de bureau Windows qui prépare des plans de coupe pour :

- des barres et profilés linéaires (par exemple angles, poutrelles, canaux, tubes, barres pleines et bois d’œuvre) ;
- des plaques rectangulaires, avec une disposition par matériau et par épaisseur.

L’application regroupe les besoins identiques, tient compte des longueurs de stock déclarées, du trait de coupe, du parage et de certaines orientations de pièces, puis fournit une liste à imprimer ou à exporter. Les résultats peuvent aussi signaler les pièces qui n’ont pas pu être placées.

Le calcul optimise un placement selon les règles et les options du programme ; ne l’interprétez pas comme une garantie mathématique que le nombre de barres ou de feuilles est absolument minimal. Toute erreur affichée ou donnée estimée doit être examinée.

## 2. Démarrer et comprendre la fenêtre principale

Au lancement, l’application s’ouvre en français et en unités métriques, sauf préférence de langue enregistrée. La fenêtre principale contient, de haut en bas :

1. **Menu** : commandes de fichier (dont **Fichiers récents**), édition, unités, affichage, calcul et aide. Le menu de langue apparaît à droite.
2. **Paramètres** : numéro/nom de projet, unités, longueur de barre par défaut, trait de scie, parage, options de plan, dessin, commentaires, étiquettes et rapport final.
3. **Boutons d’action** : Calculer, Aperçu avant impression et Imprimer.
4. **Pièces à couper** : une ligne par définition de pièce.
5. **Longueurs de barre par profilé** : lignes facultatives pour les stocks particuliers.
6. **Liste de coupes** : résultat texte après calcul.

Les séparateurs entre les zones se déplacent à la souris. Si la fenêtre est trop petite, faites défiler le contenu ou agrandissez-la. Le bouton **+ Ajouter une coupe** reprend le matériau, le type et la désignation de la dernière ligne lorsque c’est possible. Le nouveau besoin reçoit par défaut une quantité de 1. Les boutons **Dupliquer** et **Supprimer la sélection** agissent sur les lignes sélectionnées ; sélectionnez une ligne entière par son en-tête à gauche, ou sélectionnez une cellule.

Vous pouvez aussi coller des cellules copiées depuis un tableur avec **Ctrl+V**. Vérifiez les colonnes après le collage : une disposition de colonnes inattendue ou des formats numériques ambigus peuvent produire des valeurs incorrectes.

## 3. Préparer une liste de coupe de profilés

### Procédure recommandée

1. Saisissez un **Projet** ou numéro de bon de travail. Il est requis pour enregistrer, imprimer et exporter.
2. Choisissez les **Unités** avant de saisir ou d’importer des dimensions. Les valeurs déjà comprises par l’application sont converties lorsque l’unité change.
3. Vérifiez la **longueur de barre par défaut**, le **trait de scie** et le **parage par bout**.
4. Dans **Pièces à couper**, créez une ligne par combinaison de matériau, type, désignation, longueur, angles et repère. Indiquez la quantité totale demandée.
5. Si un profilé se trouve en stock dans une longueur ou une quantité différente des paramètres généraux, ajoutez-le au tableau des longueurs spécifiques.
6. Cliquez sur **Calculer** ou appuyez sur **F5**.
7. Lisez les avertissements et les pièces non placées. Confirmez visuellement les dimensions et le plan de traçage, surtout pour les coupes en biais et les pièces retournées.
8. Utilisez **Aperçu avant impression** pour contrôler les pages, puis imprimez ou exportez le résultat.
9. Enregistrez le projet avec **Fichier → Enregistrer…** (`Ctrl+S`) afin de pouvoir reprendre le travail.

### Colonnes de « Pièces à couper »

| Colonne | Utilisation |
|---|---|
| **Matériau** | Acier (valeur par défaut), Aluminium, Stainless ou Bois. Des matériaux différents ne partagent pas la même barre. |
| **Type** | Choisissez le type géométrique approprié : barre carré, barre hexagonnale, barre plate, barre ronde, fer angle, H beam, I beam, profilé en C, profilé en U, tube, tube carré, tube rectangulaire, bois d’œuvre ou autre. |
| **Désignation** | Désignation reconnaissable par l’atelier et cohérente entre les lignes du même profilé, par exemple `L50x50x5`, `W150x24`, `IPE200` ou `HSS100x50x4`. Le matériau, le type et la désignation servent à distinguer les groupes de stock. |
| **Long. pointe à pointe** | Longueur finie maximale de la pièce, mesurée entre les pointes les plus éloignées, pas nécessairement entre les faces courtes. |
| **Qté** | Nombre de pièces identiques à produire. Saisissez une quantité positive. |
| **Angle gauche / Angle droit** | Angle de coupe à chaque extrémité. Une cellule vide équivaut à 90° (coupe droite). Les angles doivent être compris entre 1° et 179°. |
| **Larg. profilé** | Dimension traversée par le biais. Essentielle au calcul de la perte en biais et des coupes partagées. Si elle reste vide, ProfileKerf tente de la déduire ; une valeur automatique apparaît en gris et peut être remplacée. |
| **Repère** | Identifiant utile à l’atelier, par exemple `A1` ou `Poteau 3`. Il accompagne les coupes et les dessins. |

Une ligne utilisée doit avoir un type, une désignation, une longueur supérieure à zéro et une quantité positive. Une ligne complètement vide est ignorée.

### Validation stricte des valeurs

ProfileKerf refuse une valeur douteuse au lieu de la corriger en silence : un résultat qui semble valide mais repose sur une donnée mal lue serait dangereux à l'atelier. Le message indique la ligne, la colonne, la valeur lue et ce qui est permis, et la première cellule fautive est sélectionnée.

| Champ | Règle |
|---|---|
| **Qté** | Nombre entier de 1 à 100 000. Une quantité décimale (par exemple `2,5`) est refusée ; elle n'est pas arrondie. |
| **Angles** | De 1° à 179°. Vide ou `90` = coupe droite. Un texte illisible est refusé ; il n'est pas interprété comme 90°. |
| **Longueur** | Nombre supérieur à 0, dans l'unité choisie. |
| **Larg. profilé** | 0 ou plus ; vide = largeur déduite du profilé. |
| **Type, désignation** | Obligatoires. |

Les mêmes contrôles s'appliquent à la fenêtre de révision d'un import STEP ou CSV (voir sections 9 et 10).

### Ajouter, dupliquer, supprimer

- **+ Ajouter une coupe** crée une nouvelle ligne et place le curseur dans la cellule de longueur.
- **Dupliquer** copie les lignes sélectionnées, y compris les informations de matériau et de profilé. Ajustez ensuite longueur, angles, repère et quantité selon le besoin.
- **Supprimer la sélection** retire les lignes sélectionnées. Plusieurs lignes peuvent être sélectionnées avec `Ctrl` ou `Maj`.
- Le menu **Édition** offre également l’ajout, la duplication (`Ctrl+D`) et la suppression.

## 4. Paramètres des profilés

Les réglages généraux s’appliquent au calcul des profilés.

### Projet

Le nom saisi est imprimé dans la liste et sert à identifier le travail. Il est exigé pour enregistrer, imprimer ou exporter. Il n’est pas nécessaire pour effectuer un calcul à l’écran.

### Longueur de barre par défaut

C’est la longueur utilisée pour les profilés sans ligne de stock spécifique. La valeur initiale est **6000 mm**. En impérial, saisissez par exemple `20'`. La longueur doit être positive.

La longueur réellement exploitable est diminuée du parage à chaque extrémité :

`longueur utile = longueur de barre − 2 × parage par bout`

Une pièce qui ne rentre pas dans la longueur utile ne peut pas être placée sur cette barre.

### Trait de scie

Valeur initiale : **3 mm**. C’est la matière enlevée par la lame à chaque coupe. Si le procédé n’enlève pas de matière, indiquez `0`. Le calcul tient compte d’une perte accrue lorsque la géométrie de coupe en biais l’exige et de l’économie liée aux coupes partagées détectées.

Le trait de scie doit être nul ou positif. Utilisez une valeur correspondant à la lame et au procédé réellement employés.

### Parage par bout

Valeur initiale : **0**. Cette longueur est retirée à chaque extrémité de chaque barre pour éliminer les bouts abîmés, irréguliers ou inutilisables. Elle réduit donc deux fois la longueur disponible. N’indiquez pas ici la perte de la lame : celle-ci appartient au champ « Trait de scie ».

### Options d’impression et de plan

- **Retournement permis aussi pour fers angle / channels** : autorise des orientations supplémentaires pour des profilés non symétriques (fers angles, profilés en C/U et type « Autre »). Ne cochez cette option que si le retournement est acceptable pour la pièce, le matériau, le fini et la méthode de travail. Les profilés symétriques peuvent être retournés sans cette option.
- **Plan détaillé (positions de traçage)** : ajoute les positions « de … à … » depuis l’extrémité gauche de la barre, ainsi que les indicateurs de coupe partagée, de retournement ou d’inversion des bouts.
- **Dessin de chaque barre à l’impression** : inclut un schéma de barre dans l’aperçu et les impressions. La longueur est représentée à l’échelle ; la section du profilé est exagérée visuellement. Les angles écrits font foi, pas l’inclinaison apparente du dessin.
- **Lignes de commentaire par coupe** : réserve de 0 à 3 lignes dans lesquelles l’opérateur peut annoter l’avancement. La valeur 0 supprime ces cadres.
- **Imprimer les étiquettes** : active l’aperçu et l’impression séparée d’étiquettes pour les pièces, selon le format sélectionné. Voir [Étiquettes de pièces](#12-étiquettes-de-pièces).
- **Rapport final (poids, coûts, statistiques)** : ajoute un rapport administratif à la fin de la liste imprimée. Les prix et poids se configurent avec **Prix et poids…**. Voir [Rapport final](#14-rapport-final--poids-coûts-et-statistiques).

## 5. Saisir les longueurs et les unités

Les longueurs sont conservées en interne en millimètres ; changer d’unité modifie l’affichage et la saisie attendue, sans conversions successives arrondies des valeurs connues.

### Métrique

Saisissez des millimètres, par exemple `840`, `840,5` ou `840 mm`. La virgule décimale est acceptée. Le suffixe `mm` est facultatif.

### Impérial

Sans symbole, un nombre est interprété en pouces. Exemples acceptés :

- `42 1/2` ;
- `42-1/2` ;
- `42.5` ;
- `1/2` ;
- `3' 6 1/2"` ;
- `3'-6 1/2"` ;
- `6'`.

L’affichage des longueurs impériales est arrondi au seizième de pouce. Pour les plaques, l’affichage impérial des dimensions est également au seizième. Une valeur saisie autrement peut donc s’afficher sous forme fractionnaire équivalente.

Utilisez le menu **Unités** ou la liste **Unités** des paramètres. Les cellules qui ne peuvent pas être comprises comme des longueurs restent inchangées lors du changement : corrigez-les avant le calcul. Les quantités, angles et désignations ne sont pas des dimensions à convertir.

## 6. Angles, orientation et coupes partagées

### Convention des angles

Les angles sont mesurés sur la face de référence du profilé, entre l’axe de la barre et la ligne de coupe. Une valeur de **90°** représente une coupe droite. La longueur demeure une mesure **pointe à pointe**.

- `90° / 90°` : deux coupes droites.
- `45° / 45°` : extrémités en biais de sens opposés, donnant une pièce en trapèze.
- `45° / 135°` : extrémités de même sens, donnant un parallélogramme.

Les champs d’angle peuvent rester vides pour une coupe droite. Vérifiez toujours la convention utilisée sur les plans de l’atelier ; les angles affichés ne sont pas une consigne de réglage universelle pour toutes les machines.

### Coupes partagées

Lorsque les angles de deux pièces voisines sont complémentaires selon la convention de l’application (leur somme vaut 180°, par exemple `45°` et `135°`), une seule ligne de coupe peut séparer les deux pièces. Le plan détaillé identifie cette situation par `*`. Le bénéfice dépend notamment de la largeur réelle traversée par le biais et du trait de scie.

### Pièce retournée ou bouts inversés

Le plan détaillé peut marquer :

- **R** : pièce placée en orientation retournée ; si une barre contient des pièces normales et retournées, la liste sépare leur exécution en deux étapes. L’opérateur doit retourner la barre ou adapter le sens de coupe comme indiqué.
- **I** : bouts inversés par rapport à la saisie initiale.

Les pièces retournées peuvent apparaître en rouge pâle dans le dessin. Confirmez que cette orientation ne change pas la face visible, le sens du fini, le grain, les perçages ou toute exigence du plan.

### Largeur de profilé et catalogue

La largeur influence le calcul des biais et des coupes partagées. La valeur est obtenue dans cet ordre :

1. valeur explicitement saisie dans la grille ;
2. entrée correspondante dans `profils.csv` ;
3. estimation à partir de la désignation, lorsque le type et la forme du nom le permettent.

Une estimation issue d’une désignation de poutrelle peut être nominale. Vérifiez la fiche du fournisseur et remplacez la valeur grisée par la dimension pertinente si nécessaire. Pour éditer `profils.csv`, utilisez une ligne par désignation selon le format `Désignation;Largeur en mm`. Les lignes commençant par `#` sont des commentaires. Le fichier doit rester à côté de l’exécutable ; redémarrez l’application après modification.

## 7. Longueurs de stock spécifiques

Le tableau **Longueurs de barre par profilé** est facultatif. Il sert à indiquer, par matériau, type et désignation, une ou plusieurs longueurs de barre particulières.

| Colonne | Fonction |
|---|---|
| Matériau, Type, Désignation | Identifient exactement le groupe de profilés concerné. Reprenez les mêmes valeurs que dans les pièces. |
| Longueur barre | Longueur de chaque variante réellement disponible ou commandable. |
| Qté disponible | Nombre de barres disponibles. Une cellule vide signifie **illimité** (par exemple une longueur commandable) ; `0` signifie qu’aucune barre de cette variante n’est disponible. |

Ajoutez une ligne par longueur. Les barres de stock finies sont utilisées avant les barres illimitées à commander. Les profilés qui n’ont aucune entrée dans ce tableau utilisent la longueur par défaut. Si toutes les longueurs sont limitées et insuffisantes, une partie des pièces peut rester non placée : le résultat doit être traité comme incomplet.

N’inscrivez pas la quantité d’un besoin à couper dans ce tableau : ce tableau décrit l’offre de barres, pas la demande de pièces.

## 8. Calculer et lire le résultat des profilés

Cliquez sur **Calculer** ou appuyez sur **F5**. Les modifications de la grille sont validées avant le calcul. Le résultat apparaît dans **Liste de coupes** ; les boutons Aperçu et Imprimer relancent aussi le calcul avant de produire le document.

### Organisation de la liste

- Les profilés sont regroupés par matériau, type, désignation et longueur de barre.
- Chaque en-tête indique le nombre de barres de cette famille et leur longueur. Une mention identifie les barres provenant du stock lorsqu’elle s’applique.
- Chaque barre a un numéro, une estimation de chute et une case à cocher **[ ] coupée** pour le suivi papier.
- Les pièces semblables sont regroupées en lignes de coupe avec quantité, longueur, deux angles et repères associés.
- Le résumé final sépare les besoins à commander des barres à prendre dans le stock, lorsqu’il y a lieu.
- Le total de chute comprend les effets calculés du trait de scie et du parage ; il ne remplace pas une mesure réelle de la chute après fabrication.

### Messages et résultat incomplet

Les messages commençant par `!!` et affichés en rouge indiquent une erreur ou une pièce qui n’a pas été placée. Les causes fréquentes sont une pièce trop longue pour la barre utile, une quantité de stock insuffisante ou des données impossibles à interpréter. Corrigez la source, puis recalculez.

Une liste contenant des erreurs n’est pas une liste complète : n’en déduisez pas le nombre total de barres à commander sans résoudre les erreurs. Les notes concernant le stock de chutes peuvent préciser quelles chutes récupérer.

### Comparer des longueurs de barres à commander

**Calcul → Comparer des longueurs de barres…** aide à choisir le format à commander chez le fournisseur. Le calcul est refait pour plusieurs longueurs de barre, en supposant des barres neuves en quantité illimitée. Le stock saisi dans « Longueurs de barre par profilé » et le stock de chutes ne sont **pas** utilisés ici ; le trait de scie, le parage et le retournement permis restent ceux des paramètres.

1. Entrez les longueurs à comparer dans la zone du haut, séparées par `;` (12 au maximum ; au-delà, la saisie est refusée plutôt que tronquée). La liste de départ contient la longueur par défaut puis des formats courants : 3000, 6000, 7500, 9000 et 12000 mm, ou 10', 12', 16', 20', 24' et 40' en impérial.
2. Cliquez sur **Comparer**. Le calcul se fait en arrière-plan avec sa progression ; les anciens résultats sont effacés pendant ce temps. Fermer la fenêtre arrête le calcul.
3. Lisez le **tableau du haut** : une ligne par longueur, avec le nombre de barres à commander, la matière commandée, la chute prévue (en longueur et en pourcentage) et la plus grande chute. La ligne **verte** commande le moins de matière (à égalité, le moins de barres). Une ligne **rouge** est impossible : au moins un profilé ne tient pas dans cette barre ; elle est exclue du verdict.
4. Le **verdict** donne la meilleure longueur unique et indique si choisir une longueur différente par profilé ferait économiser de la matière.
5. Le **tableau du bas** détaille chaque profilé : « N barre(s) · X % de chute » pour chaque longueur, la meilleure en vert.
6. **Copier les tableaux** place les deux tableaux dans le presse-papiers (collage dans Excel). **Utiliser cette longueur par défaut** reporte la longueur de la ligne choisie dans les paramètres et relance le calcul.

La comparaison porte sur la matière commandée et les chutes, pas sur les prix : un fournisseur qui facture à la barre ou avec une prime sur certaines longueurs peut changer le meilleur choix. Les longueurs qui n'existent pas chez votre fournisseur ne doivent pas être retenues.

### Plan détaillé et dessin

Le plan détaillé donne un ordre et des positions de traçage par rapport au début de la barre. `*` signale une coupe partagée, `R` une pièce retournée et `I` des bouts inversés. Le dessin aide à repérer les pièces et les chutes ; il ne constitue pas un plan coté de fabrication indépendant.

## 9. Importer et exporter des données de profilés

### Import CSV de pièces

Dans **Fichier → Importer un fichier CSV…**, choisissez un fichier `.csv` ou `.txt`. Une **fenêtre de révision** s'ouvre avant que quoi que ce soit soit ajouté (voir plus bas). Les pièces acceptées sont **ajoutées à la suite** des lignes existantes, elles ne les remplacent pas.

Format sans en-tête, une pièce par ligne, séparée par des points-virgules (des tabulations sont également acceptées) :

```text
Type;Désignation;Longueur;Quantité;Angle G;Angle D;Largeur;Repère;Matériau
Fer angle;L50x50x5;1250;6;45;45;;A1;Acier
H beam;W150x24;3400;4;;;;P1;Acier
```

- Longueur et largeur sont dans l’unité actuellement choisie dans ProfileKerf.
- Les quatre premières colonnes sont requises : type, désignation, longueur et quantité.
- Les angles absents valent 90° ; les angles fournis doivent être de 1° à 179°.
- Une largeur absente est déduite si possible ; une valeur fournie doit être nulle ou positive.
- Repère et matériau sont facultatifs ; un matériau absent est interprété comme Acier.
- Une ligne d’en-tête est ignorée si elle ne peut pas être interprétée comme une pièce valide. Les lignes vides et celles commençant par `#` sont ignorées.
- Un fichier enregistré par Excel en français (accents Windows) est lu correctement ; une remarque le signale.

**Fenêtre de révision du CSV.** Chaque ligne du fichier y est montrée avec son numéro d'origine, ses valeurs et une remarque. Les valeurs refusées par la validation stricte (section 3) sont en rouge. Vous pouvez les corriger directement, décocher **Ajouter** pour exclure une ligne, puis cliquer sur **Ajouter à la liste**. Le compteur en bas indique le nombre de lignes à ajouter et celles qui restent à corriger. **Annuler** n'ajoute rien. Aucune ligne n'est perdue en silence.

### Export CSV du résultat

Dans **Fichier → Exporter en CSV…**, l’application recalcule la liste, puis enregistre les détails des placements. Les dimensions exportées sont des valeurs numériques en millimètres, quelle que soit l’unité d’affichage. Le fichier comprend notamment matériau, profilé, numéro de barre, ordre, longueur, angles, positions de début/fin, repère, retournement, inversion et chute.

L’export représente le résultat calculé à cet instant ; si vous modifiez les entrées, exportez de nouveau. Des champs texte comme les repères contenant le séparateur CSV méritent une vérification dans le tableur utilisé.

### Charger l’exemple

**Aide → Charger l’exemple** remplace les lignes actuelles après confirmation de la perte des modifications non enregistrées. C’est un moyen de découvrir angles, repères, différentes longueurs et stock spécifique. Enregistrez d’abord votre vrai travail si vous devez le conserver.

## 10. Importer un dessin STEP

La commande **Fichier → Importer un dessin STEP…** lit un fichier `.step` ou `.stp`, extrait les profilés reconnus et ouvre une fenêtre de révision avant de modifier la liste.

### Étapes

1. Choisissez le fichier STEP.
2. Attendez la fin de l’analyse ; un gros assemblage peut prendre quelques secondes.
3. Dans la fenêtre de révision, contrôlez **Ajouter**, matériau, type, désignation, longueur, quantité, angles, largeur et remarque.
4. Décochez les pièces à exclure et corrigez les noms ou valeurs qui ne correspondent pas au besoin.
5. Cliquez sur **Ajouter à la liste**. Les lignes validées sont ajoutées à la suite des coupes déjà présentes ; elles ne remplacent pas la liste actuelle.
6. Recalculez, puis validez le rapport et les plans avant fabrication.

### Ce que l’importateur déduit

Le programme analyse les solides du fichier, utilise leur direction la plus longue comme axe de profilé, examine les faces d’extrémité pour estimer les angles et utilise les occurrences de l’assemblage pour les quantités. Le type et la désignation peuvent être suggérés à partir du nom des pièces. Le matériau de départ est Acier dans la fenêtre de révision ; corrigez-le si nécessaire.

L’import nécessite des solides STEP reconnus. Un fichier contenant uniquement des surfaces ou des maillages peut ne fournir aucun profilé. Les noms génériques peuvent ne pas identifier la section. Des notes signalent les formes ignorées ou incertaines. L’importation géométrique est une aide à la saisie, pas une certification du plan : vérifiez les angles, dimensions, quantités et orientation dans la révision et auprès du dessin d’origine.

## 11. Prévisualiser, imprimer et exporter en PDF

### Aperçu et impression papier

- **Aperçu avant impression** ouvre l’aperçu de la liste. Contrôlez l’ordre, la lisibilité, les pages, les dessins et les cadres de commentaire.
- **Imprimer** (`Ctrl+P`) ouvre le dialogue d’impression Windows. Sélectionnez l’imprimante et ses réglages, puis confirmez.
- Dans la fenêtre principale, l’impression peut ensuite proposer séparément l’impression des étiquettes si cette option est activée.

Les commandes se trouvent aussi dans **Fichier**. Elles nécessitent un numéro de projet et relancent le calcul : les messages et données affichés doivent être revus avant de lancer une impression officielle.

### Export PDF des profilés

Utilisez **Fichier → Exporter en PDF…**. Après le calcul et le choix d’un nom de fichier, le PDF est créé et un message confirme l’emplacement ou signale l’erreur.

Le PDF est **vectoriel** et reprend la même mise en page que l'aperçu et l'impression : lignes de coupe, dessin de chaque barre (si l'option est cochée), cadres de commentaire, couleurs et rapport final. Le texte reste du texte : on peut le sélectionner, le copier et le chercher, et le fichier reste léger même pour un gros projet. Les polices sont les polices standard des PDF (Courier et Helvetica) ; un caractère hors du jeu Latin-1 est remplacé par `?`. Le nom du projet est inscrit dans les propriétés du document. Le PDF ne doit pas être confondu avec un fichier CAO ou un plan d’usinage.

### Coupe de plaques

La fenêtre de plaques a ses propres commandes **Aperçu**, **Imprimer** et **Exporter en PDF…**. L’export PDF de plaques est lui aussi vectoriel (texte sélectionnable, dessins nets, pas d'images de page) et reprend le rapport et les dispositions des plaques. Il n’existe pas de commande d’export CSV du résultat des plaques dans cette fenêtre ; l’import CSV des pièces de plaques est disponible.

Les couleurs de l’écran peuvent être reproduites différemment par imprimante ou PDF. Une impression noir et blanc transforme les couleurs en niveaux de gris. Vérifiez la lisibilité des textes et des annotations sur l’aperçu.

## 12. Étiquettes de pièces

La case **Imprimer les étiquettes (repère de chaque pièce)** se trouve parmi les paramètres, et dans la fenêtre des plaques. Cochez-la pour faire apparaître la liste des formats et le bouton **Format et contenu…**. Après l'impression de la liste, le programme propose l'aperçu et l'impression d'une étiquette par pièce, dans l'ordre de coupe du résultat.

### Choisir le papier

La liste propose notamment :

- des feuilles de type Avery : 5160 (30 par page), 5161, 5162, 5163 (10 par page), 5164, 5167 (80 par page, 1/2 × 1 3/4 po) et 5195 ;
- des feuilles A4 de type Avery L7160, L7163 et L7165 ;
- des imprimantes à rouleau : 4 × 2 po, 4 × 6 po (expédition), 3 × 2 po et 2 1/4 × 1 1/4 po.

Chaque format affiche son détail (nombre par page, papier Lettre ou A4, dimensions en pouces et en millimètres). Le choix de format et l'état de la case sont enregistrés dans les préférences utilisateur, pas dans le fichier de projet.

### Format et contenu…

Cette fenêtre montre un **aperçu qui suit chaque changement**. Elle a deux onglets.

**Format du papier**

- La liste des formats, avec le détail du format sélectionné.
- **Nouveau format…** crée un format personnel : nombre de colonnes et de rangées, dimensions de l'étiquette, marges et pas entre étiquettes, en pouces ou en millimètres. **Copier / modifier…** part d'un format existant ; **Supprimer** retire un format personnel. Les formats d'origine ne sont jamais modifiés. Un format incohérent (étiquettes qui dépassent la page, par exemple) est refusé avec une explication.
- Astuce : imprimez d'abord un essai sur du papier ordinaire et superposez-le à la feuille d'étiquettes devant une fenêtre.
- Les formats personnels sont enregistrés dans `etiquettes-formats.txt`. Si l'enregistrement échoue, un message le signale : le format reste utilisable pendant la session, mais il sera perdu à la fermeture.

**Contenu et taille du texte**

- Lignes écrites sur l'étiquette : nom du projet, repère de la pièce, longueur et angles (profilés) ou dimensions (plaques), matériau et profilé (ou épaisseur), origine (barre ou feuille), rang parmi les pièces identiques (« 2 de 6 »). Une étiquette doit garder au moins une ligne.
- Taille du texte (50 à 200 %) et taille du repère (50 à 300 %).
- Présentation : texte aligné à gauche ou centré, cadre autour de l'étiquette.
- **Valeurs d'origine** remet tout par défaut.
- Pour les étiquettes de chutes : le choix du code (Aucun, Code QR, Code-barres), voir la section 15.

Le contenu choisi est enregistré dans `etiquettes-contenu.txt` ; il s'applique aux étiquettes de pièces et de chutes. Le texte qui dépasse est réduit pour tenir dans l'étiquette.

### Impression

L’aperçu ou l’impression des étiquettes se fait séparément du document de coupe. Avant de lancer l’impression, confirmez le format sélectionné, le modèle réel de l’étiquette, le sens d’alimentation et l’imprimante.

## 13. Coupe de plaques

Ouvrez **Calcul → Coupe de plaques…** ou appuyez sur **Ctrl+L**. Cette fenêtre prépare les dispositions de pièces rectangulaires dans des feuilles. Les calculs sont distincts des profilés, mais les informations de plaques sont conservées dans le même projet `.coupes`.

### Paramètres des plaques

- **Projet** : repris de la fenêtre principale ; les changements de numéro sont synchronisés.
- **Cisaille, largeur de coupe max** : choisissez une capacité proposée (4, 5, 6, 8, 10 ou 12 pi) ou saisissez une valeur. Une valeur numérique sans unité jusqu’à 24 est interprétée en pieds ; une valeur plus grande suit l’unité indiquée ou son format explicite.
- **Format de feuille par défaut (largeur × longueur)** : formats courants proposés, ou saisie personnalisée. Deux nombres sans unité jusqu’à 20, par exemple `4 x 8`, sont lus en pieds. Des dimensions comme `48 x 96` en impérial ou `1220 x 2440` en métrique suivent l’unité choisie. Les pieds explicites (`4 pi`, `4'`) sont acceptés.
- **Trait de coupe, métal** : perte de matériau associée à la coupe métal ; valeur initiale nulle pour la cisaille. Entrez une valeur non négative dans l’unité courante si le procédé exige une perte.
- **Trait de scie, bois** : valeur initiale de 3,2 mm ; utilisé pour les pièces en bois.
- **Limites de la cisaille (métal)** : active les champs de profondeur maximale de butée et de plus petite pièce cisaillable. Laissez une limite à zéro ou vide si aucune limite de cette nature n’est à appliquer. Ces limites ne s’appliquent pas au bois.
- **Rotation permise** dans la grille des pièces : décochez pour respecter le sens du grain, du fini ou une orientation imposée.

Les formats présélectionnés comprennent plusieurs tailles de métal et de bois, dont 4 × 8 pi. Les formats métriques affichés pour le bois peuvent être arrondis par rapport aux dimensions nominales en pieds. Vérifiez les dimensions de vos feuilles avant de calculer.

### Grille des pièces à couper

Une ligne décrit une pièce rectangulaire :

| Colonne | Utilisation |
|---|---|
| Matériau | Acier, Aluminium, Stainless ou Bois. |
| Épaisseur | Texte libre, par exemple `3 mm`, `1/8`, `16 ga` ou `19 mm`. Les pièces de matériaux ou d’épaisseurs différents sont séparées. Gardez une écriture cohérente avec les feuilles disponibles. |
| Largeur / Longueur | Dimensions positives de la pièce, dans l’unité choisie. |
| Qté | Entier strictement positif. |
| Rotation permise | Indique si l’orientation largeur/longueur peut être échangée. Désactivez-la si le sens doit être conservé. |
| Repère | Identifiant repris dans la disposition, les rapports et les étiquettes. |

**+ Ajouter une pièce** reprend le matériau et l’épaisseur de la pièce courante si possible. **Dupliquer** copie les lignes sélectionnées. Les pièces importées depuis un CSV s’ajoutent à la liste existante.

### Feuilles disponibles

Le tableau **Feuilles par matériau et épaisseur** permet de saisir les formats réellement en stock ou à commander. Chaque ligne doit préciser matériau, épaisseur, largeur et longueur. Une quantité vide signifie illimitée (à commander) ; une quantité numérique est le stock disponible. Saisissez plusieurs lignes pour proposer différents formats.

Le sélecteur de formats en bas du tableau permet de **Ajouter ce format** courant. Le matériau et l’épaisseur sont repris de la pièce sélectionnée ; un format bois sélectionne le matériau Bois. Les feuilles d’un autre matériau ou d’une autre épaisseur ne sont pas mutualisées.

### Import CSV des pièces de plaques

Dans **Fichier → Importer un fichier CSV…** de la fenêtre des plaques, sélectionnez un fichier `.csv` ou `.txt`. Les séparateurs point-virgule, tabulation ou virgule sont reconnus. Avec une ligne d’en-tête, l’ordre des colonnes peut varier ; les titres Largeur et Longueur doivent être identifiables.

Format sans en-tête :

```text
Largeur;Longueur;Quantité;Épaisseur;Matériau;Repère;Rotation
300;600;6;3 mm;Acier;A1;oui
400;1200;3;19 mm;Bois;C2;non
```

Largeur et longueur sont requises et positives. La quantité vide vaut 1. Le matériau vide vaut Acier. Rotation vide/`oui` autorise la rotation ; utilisez `non` pour l’interdire. Les titres reconnus comprennent notamment `Width`, `Length`, `Qty`, `Thickness`, `Material`, `Mark` et `Rotation`, ainsi que leurs équivalents français. Les erreurs sont rapportées après importation.

### Lire le calcul des plaques

Cliquez sur **Calculer** ou appuyez sur **F5**. Le résultat est organisé en listes par groupes de pièces compatibles. Le sélecteur de liste change de matériau/épaisseur ; les flèches **◀ / ▶** parcourent le résumé, puis les dispositions individuelles. En l’absence d’erreur ou de note, l’application peut afficher directement la première disposition.

- Le résumé donne le nombre de dispositions/feuilles et les messages utiles.
- Le dessin représente la disposition calculée ; les numéros rouges correspondent à l’ordre des pièces qui se détachent.
- **BUTÉE** indique une distance de réglage à interpréter avec la cisaille et l’orientation du schéma.
- Le calcul signale les contraintes incompatibles ou les pièces qui ne rentrent pas ; vérifiez le résumé de chaque liste.
- Le placement est une proposition de coupe, pas une garantie du meilleur placement théorique possible.

Le bouton **Aperçu** montre les pages à imprimer. **Imprimer** ouvre le dialogue Windows. **Exporter en PDF…** crée un PDF. Les réglages, pièces et feuilles des plaques sont conservés avec le projet principal ; utilisez **Fichier → Enregistrer le projet…** dans la fenêtre des plaques ou enregistrez le projet depuis la fenêtre principale.

## 14. Rapport final : poids, coûts et statistiques

Dans la fenêtre principale ou celle des plaques, cochez **Rapport final (poids, coûts, statistiques) sur la dernière page**, puis cliquez sur **Prix et poids…**. L’option est commune aux profilés et aux plaques. Les données de prix et densités sont des préférences générales de l’application, partagées entre projets ; elles ne font pas partie du fichier `.coupes`.

### Paramètres « Par matériau »

- **Densité** : densité du matériau, en kg/m³ en métrique ou lb/pi³ en impérial.
- **Prix** : coût par kg ou par lb selon l’unité affichée. Laissez vide si aucun prix au poids ne doit être appliqué.

Des densités usuelles sont proposées pour Acier, Aluminium, Stainless et Bois ; celle du bois est approximative et varie selon l’essence et l’humidité. Les estimations doivent être remplacées ou confirmées par les valeurs du fournisseur lorsque l’exactitude est nécessaire.

### Paramètres par article calculé

Après un calcul, la partie **Articles de la liste calculée** affiche les profilés ou formats de plaques utilisés :

- **Poids** : poids par longueur de barre ou par surface de plaque (en impérial, poids par pied ou pied carré). Une valeur saisie pour un profilé ou une épaisseur est réutilisée pour les variantes de longueur/format associées.
- **Origine du poids** : « saisi », « estimé » ou « à entrer ». Effacer une valeur saisie fait revenir à l’estimation disponible.
- **Prix** : prix propre à l’article. Vide signifie qu’aucun prix propre n’est saisi ; l’application essaie alors le prix partagé du profilé, puis le prix au poids du matériau.
- **Prix par** : au poids, à la longueur/surface, ou à la barre/feuille. Un prix à la pièce prévaut sur les tarifs partagés.

Les valeurs illisibles ou les poids non positifs sont refusés. Cliquez sur **Enregistrer** pour conserver, ou **Annuler** pour abandonner les changements de cette fenêtre. Les montants sont avant taxes.

Le rapport imprimé distingue le **Résumé à commander** et, s’il y a lieu, les éléments **À prendre dans le stock**. Il indique poids, coûts lorsqu’ils sont déterminables et statistiques d’utilisation/chute. « Incomplet » ou « poids à entrer » signifie qu’une donnée manque ; ne traitez pas un total partiel comme une estimation complète. Le rapport de coûts ne modifie pas le placement de coupe.

## 15. Gestion du stock de chutes

Le stock de chutes est partagé entre projets, et conservé séparément des fichiers `.coupes`. Les commandes sont dans **Calcul** :

- **Stock de chutes…** consulte ou corrige la liste et les seuils de conservation.
- **Mettre à jour le stock de chutes…** calcule les chutes associées au résultat et propose de les inscrire après le travail en atelier, puis d'imprimer leurs étiquettes.

### Utiliser les chutes dans un calcul

La case **Utiliser les chutes en stock dans les calculs** est activée par défaut. Les chutes disponibles de matériau et de profilé compatibles (ou, pour les plaques, de matériau/épaisseur et dimensions compatibles) sont proposées en priorité. Une chute appartenant à un projet donné ne peut pas être reprise par ce même projet comme nouveau stock.

Les rapports indiquent les chutes à prendre lorsque le calcul en utilise. Une chute n’est pas une barre/feuille standard : confirmez son état, sa longueur ou ses dimensions réelles et le parage nécessaire avant de l’utiliser.

### Mettre à jour après le travail

Après avoir réellement exécuté la liste :

1. rouvrez le projet et recalculez si nécessaire ;
2. choisissez **Calcul → Mettre à jour le stock de chutes…** ;
3. vérifiez les chutes consommées (elles seront marquées comme utilisées) ;
4. dans les nouvelles chutes proposées, décochez celles qui sont à jeter ;
5. confirmez **Mettre à jour**.

La fenêtre prévient si la liste est incomplète. Ne mettez pas à jour le stock à partir d’un calcul incomplet ou non exécuté : l’inventaire décrit l’atelier réel. Si une mise à jour est répétée pour le même projet, la fenêtre signale que la mise à jour précédente sera remplacée.

### Codes et étiquettes de chutes (QR ou code-barres)

Chaque chute reçoit, à l'enregistrement du stock, un **code court** : `CH-0001`, `CH-0002`… Il est affiché dans la colonne **Code** (lecture seule) de la fenêtre du stock. Les numéros ne sont jamais réutilisés, même après la suppression d'une chute : une vieille étiquette ne désigne donc jamais une autre chute. Les stocks créés avant cette fonction reçoivent leurs codes au premier enregistrement. Si le calcul d'un projet est refait et qu'une chute revient identique, elle **garde son code** : l'étiquette déjà collée reste valable.

**Imprimer les étiquettes**

- Après **Mettre à jour le stock de chutes…**, le programme propose d'imprimer les étiquettes des **nouvelles** chutes (celles qui gardent leur ancien code ne sont pas proposées).
- Dans **Stock de chutes…**, sélectionnez des lignes (clic sur le numéro de ligne) puis **Étiquettes de la sélection…**. Le stock est d'abord enregistré, pour que les nouvelles lignes aient leur code.
- La fenêtre d'impression permet de choisir le **format de papier** (retenu à part de celui des pièces, souvent un rouleau), d'ouvrir **Format et contenu…**, de voir l'**aperçu** et d'imprimer.
- Chaque étiquette porte le code, la longueur ou les dimensions, le profilé (ou l'épaisseur), le matériau, le projet d'origine et la date d'ajout. Le code est imprimé en **code QR** (à droite du texte) ou en **code-barres Code 128** (sous le texte) ; le choix se fait dans **Format et contenu…**, liste **Code des étiquettes de chutes** (Aucun, Code QR, Code-barres).

Le code QR ou le code-barres ne contient que le code court : tout le reste est dans le stock. Essayez toujours la lecture d'une étiquette imprimée avec votre lecteur avant d'en imprimer beaucoup, surtout sur un très petit format.

**Retrouver une chute et la remettre en stock**

Dans la fenêtre **Stock de chutes…**, le champ **Scanner ou taper un code** accepte une douchette (qui tape le code suivi d'Entrée) ou la frappe au clavier : `CH-0012`, `ch-0012` ou simplement `12`. La chute est sélectionnée dans la grille et son état est affiché sous le champ. Si elle est marquée **Utilisée par** un projet, le programme propose de la **remettre en stock** : en acceptant, la mention est effacée ; cliquez sur **Enregistrer** pour confirmer. Un code inconnu est signalé.

### Modifier l’inventaire

La fenêtre du stock permet d’ajouter, modifier ou supprimer les lignes. Une ligne décrit soit une barre (matériau, profilé, désignation, longueur), soit une plaque/chute (matériau, épaisseur, largeur, longueur). Le code de chaque ligne est attribué par le programme et ne se modifie pas. **Projet d’origine** documente la provenance ; **Utilisée par** indique qu’elle est réservée/consommée. Effacer « Utilisée par » rend une chute à nouveau disponible. Les boutons permettent de supprimer les lignes sélectionnées ou les chutes utilisées.

Les seuils déterminent les dimensions minimales à garder : par défaut, une barre doit mesurer au moins 609,6 mm et une plaque au moins 304,8 × 304,8 mm. Ajustez ces valeurs à votre politique d’atelier. L’inventaire est écrit dans le profil utilisateur Windows ; ProfileKerf signale une erreur de lecture ou d’enregistrement au lieu de considérer une modification ratée comme réussie.

## 16. Projet, préférences et fichiers de données

### Fichier de projet `.coupes`

**Fichier → Enregistrer…** (`Ctrl+S`) enregistre une copie de travail. **Fichier → Ouvrir…** (`Ctrl+O`) recharge un projet. Les informations sauvegardées incluent les paramètres de coupe, les pièces, les longueurs spécifiques, les unités et le contenu de la fenêtre Plaques.

L’unité choisie est restaurée à l’ouverture. Les dimensions sont conservées précisément malgré les changements d’affichage. Le projet peut également être ouvert sous forme de fichier JSON `.json` via le filtre de la boîte de dialogue.

**Fichier → Nouveau** (`Ctrl+N`) remplace les données de coupe et réinitialise les paramètres généraux. Si des modifications ne sont pas enregistrées, ProfileKerf demande si vous voulez les enregistrer, les abandonner ou annuler l’action. La même vérification est faite à la fermeture de l’application. Répondez **Annuler** pour rester dans le projet sans le remplacer ni le fermer.

### Fichiers récents

**Fichier → Fichiers récents** liste les 10 derniers projets ouverts ou enregistrés ; un clic ouvre le projet, et le chemin complet s'affiche au survol. **Effacer la liste** la vide. Si un fichier de la liste a été déplacé ou supprimé, le programme le signale et le retire de la liste.

### Copie de secours (sauvegarde automatique)

Toutes les minutes, si le travail a changé depuis la dernière copie, ProfileKerf écrit une **copie de secours** dans `recuperation.coupes` (dossier utilisateur). Elle ne remplace jamais votre fichier de projet : c'est une copie à part. Elle est supprimée dès que vous enregistrez ou que vous quittez normalement.

Si le programme s'est fermé sans prévenir (panne, coupure de courant), il le détecte au démarrage suivant et propose de **restaurer** le travail en indiquant le projet et l'heure de la copie. Répondre **Oui** recharge le travail comme **non enregistré** : enregistrez-le avec **Ctrl+S**. Répondre **Non** supprime la copie. L'écriture se fait dans un fichier temporaire puis est mise en place, pour qu'une coupure ne laisse pas un fichier tronqué.

### Données qui ne sont pas dans le projet

Les éléments suivants sont des préférences ou des fichiers indépendants :

- choix de langue, paramètres de couleurs et format/activation des étiquettes : préférences utilisateur (`etiquettes.txt` pour les pièces, `etiquettes-chutes.txt` pour les chutes, `etiquettes-contenu.txt` pour le contenu, `etiquettes-formats.txt` pour les formats personnels) ;
- liste des fichiers récents (`recents.json`) et copie de secours (`recuperation.coupes`) ;
- poids, densités et prix du rapport final : `couts.json` dans le dossier utilisateur de ProfileKerf ;
- inventaire des chutes : `chutes.json` dans le dossier utilisateur de ProfileKerf ;
- catalogue de largeur de profilés : `profils.csv`, placé à côté de l’exécutable.

Sous Windows, les données utilisateur de coûts et de chutes sont normalement placées sous `%APPDATA%\ProfileKerf`. Elles ne sont pas automatiquement incluses dans un fichier projet transmis à un autre poste. Protégez ces fichiers si vos coûts ou l’inventaire ont une valeur opérationnelle. Ne les modifiez pas pendant que l’application est en train de les écrire.

### Travail non enregistré et exemples

L’import CSV et STEP ajoute des lignes au tableau courant ; l’exemple de profilés, lui, remplace le contenu après confirmation. Les changements apportés à la fenêtre Plaques sont conservés avec le projet principal lorsqu’il est enregistré. Enregistrez régulièrement, notamment avant de charger un exemple, de créer un nouveau projet ou de quitter.

## 17. Langue, couleurs et affichage

### Langue

Le menu à droite permet de choisir **Français** ou **English**. Le choix est mémorisé pour les prochaines sessions. Les valeurs de données et désignations saisies ne sont pas traduites. Si l’enregistrement de la préférence échoue, l’application avertit que le choix ne sera valable que pour la session.

### Couleurs

**Affichage → Couleurs…** permet de sélectionner un thème (Clair, Sombre ou Contraste élevé) comme base, puis de personnaliser les catégories Application, Menu, Tableaux, Boutons et Liste/impression. **Appliquer** montre les changements sans fermer ; **OK** les conserve ; **Annuler** abandonne les changements de la fenêtre. Les options **Défaut** et **Tout remettre par défaut** rétablissent les couleurs d’origine. Des avertissements de contraste faible aident à repérer les combinaisons difficiles à lire.

Les couleurs d’écran, d’imprimante et de PDF peuvent différer. Recontrôlez toujours le document avec l’aperçu, en particulier après avoir personnalisé un thème.

## 18. Raccourcis clavier

| Raccourci | Action |
|---|---|
| `Ctrl+N` | Nouveau projet de profilés |
| `Ctrl+O` | Ouvrir un projet |
| `Ctrl+S` | Enregistrer un projet |
| `Ctrl+P` | Imprimer la liste courante |
| `F5` | Calculer la liste de profilés ou la disposition de plaques (selon la fenêtre active) |
| `Ctrl+L` | Ouvrir la fenêtre Coupe de plaques |
| `Ctrl+D` | Dupliquer les lignes sélectionnées (profilés ou pièces de plaques) |
| `F1` | Ouvrir le manuel intégré ; depuis la fenêtre des plaques, ouvrir directement le chapitre sur les plaques |
| `Alt+F4` | Fermer la fenêtre ou quitter l’application |
| `Alt` + lettre soulignée | Ouvrir un menu ou sélectionner une commande lorsque la lettre est soulignée |
| `Ctrl+V` | Coller des cellules copiées dans une grille compatible |
| `Tab` | Passer à la cellule suivante lors de la saisie dans une grille |

Les commandes disponibles dépendent de la fenêtre active : la fenêtre Plaques possède ses propres menus d’importation, d’impression et de PDF.

## 19. Résolution des problèmes

### « Entre le numéro de projet… »

Saisissez un nom ou numéro dans le champ Projet avant d’enregistrer, d’imprimer ou d’exporter.

### « Ajoute au moins une pièce à couper »

La grille ne contient aucune pièce valide. Ajoutez une pièce avec type, désignation, longueur positive et quantité positive, puis recalculez.

### Données invalides ou ligne incomplète

Vérifiez les cellules indiquées : type, désignation, unité/format de longueur, quantité et angles. Pour une quantité de stock, laissez la cellule vide si elle est illimitée ; saisissez sinon un entier zéro ou positif. Les angles vides des profilés équivalent à 90°.

### Une pièce dépasse la longueur utile

Vérifiez la longueur de pièce, la longueur de barre et l’unité. Tenez compte de deux parages si un parage est nécessaire aux deux extrémités. Ajoutez une longueur de stock adaptée ou corrigez les données si elles sont erronées.

### Des pièces restent non placées

Vérifiez qu’une ligne de stock disponible ou illimitée existe pour le même matériau, type et désignation. Une quantité nulle signifie aucun stock. Vérifiez aussi que les pièces entrent dans la longueur utile et que le nombre de barres limité est suffisant.

### La perte ou les coupes en biais semblent erronées

Contrôlez le trait de scie, le parage, les angles et la largeur du profilé. Une largeur grisée a été déduite ; vérifiez-la, notamment pour une poutrelle ou une désignation inhabituelle, puis saisissez la largeur correcte si nécessaire.

### Le nombre de barres paraît élevé

Confirmez les paramètres, les identifiants de profilés répétés et les longueurs de stock spécifiques. Vérifiez si des chutes utilisables existent et sont activées. Autorisez le retournement des profils asymétriques seulement si l’atelier peut effectivement l’exécuter. Les pièces partageant une coupe doivent avoir des angles compatibles et une largeur correcte.

### Un import CSV n’ajoute aucune ligne

Vérifiez le séparateur, l’ordre des colonnes, l’unité active, le type/désignation et les valeurs numériques. Pour un CSV de profilés, respectez au minimum les champs Type, Désignation, Longueur et Quantité. Dans la fenêtre de révision, les valeurs refusées sont en rouge avec une remarque : corrigez-les ou décochez la ligne. Pour des plaques, Largeur et Longueur sont indispensables. Le message d’importation présente les erreurs de lignes et le format attendu.

### « Quantité : n'est pas un nombre entier » ou « Angle refusé »

La validation stricte refuse les quantités décimales et les angles illisibles ou hors de 1° à 179° (section 3). Corrigez la cellule indiquée, qui est sélectionnée automatiquement.

### Le programme s'est fermé sans prévenir

Au démarrage suivant, acceptez la restauration proposée, puis enregistrez le travail (section 16, Copie de secours).

### L'étiquette de chute ne se scanne pas

Vérifiez que **Code des étiquettes de chutes** n'est pas sur « Aucun » et que le format de papier est assez grand : un code QR sur une très petite étiquette demande une bonne imprimante. Essayez le code-barres sur un format large et bas, ou agrandissez l'étiquette. Au besoin, tapez le code (`CH-0012`) dans le champ de recherche du stock.

### Comparer des longueurs : « Impossible » ou « Trop de longueurs »

Une longueur rouge est trop courte pour au moins un profilé (pièce plus longue que la barre). Retirez-la ou choisissez une barre plus longue. La comparaison accepte 12 longueurs au maximum.

### Le dessin STEP ne trouve aucun profilé

Vérifiez que le fichier contient des solides STEP (et non seulement des surfaces ou maillages). Des noms de pièces génériques peuvent également empêcher d’inférer la section. Contrôlez les notes, la fenêtre de révision et le logiciel d’origine.

### Une disposition de plaques ne respecte pas le sens matière

Désactivez **Rotation permise** pour les pièces concernées, vérifiez la dimension largeur/longueur et recalculez. Confirmez aussi que cisaille, butée, petites pièces et trait de coupe correspondent aux capacités réelles.

### Poids ou coûts inconnus/incomplets

Dans **Prix et poids…**, vérifiez les densités, les poids unitaires estimés/saisis et les tarifs. Une désignation non reconnue ou une épaisseur non interprétable peut empêcher l’estimation. Remplacez les estimations par les données fournisseur lorsqu’un rapport d’achat doit être précis.

### Couleurs illisibles

Chargez le thème Clair ou Contraste élevé, utilisez **Tout remettre par défaut**, ou corrigez séparément les couleurs de fond et de texte. Vérifiez l’aperçu avant impression.

### Impossible de lire ou enregistrer le stock de chutes

L’application signale le chemin et l’erreur lorsqu’elle ne peut pas ouvrir l’inventaire. Vérifiez les droits d’accès du dossier utilisateur et l’espace disque. Ne remplacez pas manuellement l’inventaire par un fichier vide si vous devez préserver le stock ; gardez une copie avant toute réparation.

## 20. Liste de contrôle avant l’atelier

Avant de publier une liste de coupe, vérifiez au minimum :

- [ ] numéro/nom de projet correct ;
- [ ] unités choisies et valeurs importées interprétées correctement ;
- [ ] matériau, type et désignation conformes aux plans et à l’inventaire ;
- [ ] longueur pointe à pointe et quantité vérifiées ;
- [ ] angles, face de référence, orientation et largeur du profilé vérifiés ;
- [ ] longueur de barre, longueurs spécifiques, trait de scie et parage réalistes ;
- [ ] pièces retournées ou inversées acceptables et méthode d’exécution comprise ;
- [ ] toutes les erreurs rouges résolues et aucune pièce manquante non expliquée ;
- [ ] chutes à récupérer identifiées, étiquetées (code lisible) et inventaire mis à jour seulement après la coupe réelle ;
- [ ] longueur de barre à commander choisie (comparaison des longueurs si plusieurs formats sont possibles) ;
- [ ] disposition des plaques, rotation, limites de cisaille et butées vérifiées ;
- [ ] aperçu et documents imprimés lisibles ;
- [ ] projet enregistré dans un emplacement connu.

---

**Fin du manuel.** Pour une question d’atelier spécifique, confrontez toujours le résultat aux plans approuvés, à la fiche technique du matériau et aux règles de sécurité de l’équipement utilisé.

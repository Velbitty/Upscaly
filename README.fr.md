<p align="right"><a href="README.md">한국어</a> · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">中文</a> · <b>Français</b> · <a href="README.es.md">Español</a></p>

# 🔍 Upscaly : agrandisseur d'images visant l'absence de perte (무손실 지향 확대기) `v1.4.3`

Upscaly est un outil d'agrandissement d'images qui vise l'absence de perte. Il tient dans un seul fichier (`upscaler.html`) et effectue tous les calculs dans le navigateur.
Rien à installer, rien à téléverser. Les poids utilisés par la restauration apprise se trouvent eux aussi dans ce fichier. Vos images ne quittent jamais votre appareil.

Version actuelle **v1.4.3** · les changements sont décrits dans [12. Historique des versions](#12-historique-des-versions). Les sources de développement, les tests et les données de recherche se trouvent dans le dépôt [Upscaly-dev](https://github.com/Velvitty/Upscaly-dev).

**Sommaire**

1. [Présentation simple](#1-présentation-simple)
2. [Principes](#2-principes)
3. [Fonctionnement](#3-fonctionnement)
4. [Algorithmes et formules](#4-algorithmes-et-formules)
5. [Le monde physique](#5-le-monde-physique)
6. [Architecture](#6-architecture)
7. [Problèmes et solutions](#7-problèmes-et-solutions)
8. [Optimisation](#8-optimisation)
9. [Validation](#9-validation)
10. [Points forts](#10-points-forts)
11. [Limites](#11-limites)
12. [Historique des versions](#12-historique-des-versions)
13. [Références](#13-références)

---

## 1. Présentation simple

### Qu'est-ce que cet outil ?

Quand on agrandit une petite image, elle devient en général floue, crénelée, ou un liseré blanc apparaît autour des contours. Upscaly agrandit chaque type d'image — photo, illustration, bande dessinée, document, logo, pixel art — avec la méthode qui lui convient, afin de réduire ces défauts tout en préservant au maximum l'information que contenait l'image d'origine.

« Viser l'absence de perte » signifie que la restauration est ajustée de sorte que l'image agrandie, une fois réduite à sa taille d'origine, redevienne identique à l'original. L'agrandissement n'invente pas d'image qui n'existait pas dans l'original ; il se concentre sur le déploiement le plus plausible de l'information que possède l'original. Les corrections ajoutées par-dessus, comme le renforcement des contours ou la suppression du crénelage, sont des étapes qui affinent cette restauration pour l'œil ; si vous les activez, le résultat s'écarte légèrement de l'information d'origine ([2.1](#21-agrandir-ne-crée-pas-dinformation)).

### Ses avantages

- **Rien à installer.** Il suffit d'ouvrir un fichier dans le navigateur. Aucune connexion Internet n'est nécessaire.
- **Vos images ne sortent pas.** Ni serveur ni bibliothèque externe. Les poids appris par la restauration apprise et le noyau WebAssembly se trouvent eux aussi dans le fichier, et rien n'est contacté pendant l'exécution. Seule exception : la police d'affichage ; si elle ne peut pas être téléchargée, la police du système est utilisée.
- **Il s'adapte tout seul.** Le bouton 「Auto」(자동) identifie le type d'image parmi 9 catégories et choisit les réglages en mesurant directement l'image. Pour les types et facteurs confirmés par la mesure (2·3·4·6·8×), il choisit la restauration apprise.
- **Il tient bon même en très grand.** L'image est calculée par tuiles, puis compressée et assemblée ligne de tuiles par ligne de tuiles ; même si le résultat compte des centaines de millions de pixels, le résultat complet non compressé n'est jamais chargé en mémoire. En revanche, le fichier PNG compressé s'accumule en mémoire jusqu'à la fin de l'enregistrement.
- **Des dégradés sans bandes.** À l'enregistrement en 8 bits, un tramage fin est ajouté pour que les ciels et dégradés fortement agrandis ne présentent pas de bandes en escalier. L'enregistrement en PNG 16 bits est aussi possible.
- **Les couleurs des photos de téléphone préservées.** Les photos Display P3 (iPhone, etc.) sont lues en P3 et enregistrées en P3, afin que les rouges et verts vifs ne deviennent pas ternes.
- **Restauration de texture (optionnelle).** Sur une peau ou un tissu devenu lisse comme de la cire après un fort agrandissement, un grain fin peut être ajouté de nouveau. Elle est désactivée par défaut.
- **Les images transparentes restent propres.** Les couleurs ne bavent pas sur les bords semi-transparents.
- **Il agrandit à partir de ce qu'il a appris (restauration apprise, 학습 복원).** Un petit réseau convolutif, entraîné sur des paires formées d'une image réduite et de son original, détermine les nouveaux pixels. Il est particulièrement proche de l'original sur les images aux formes nettes : texte, traits, logos, bande dessinée. Pour les fichiers JPEG, des poids distincts, qui ont aussi appris les traces de compression, sont utilisés. Sur les 62 fragments de validation, le gain par rapport au 「Auto」 de la version précédente (v1.3.1) était de +5,75 dB à 2× sur entrée propre et de +2,53 dB à 4× sur entrée JPEG ([9.11](#911-restauration-apprise--banc-dessai-sur-images-réelles)). Il n'invente ni visages ni lettres absents. Là où l'on ne peut pas savoir, il comble avec la moyenne la plus plausible.
- **Il restaure aussi les images déjà agrandies (restauration des sources floues, 무른 원본 되살리기).** Une image déjà agrandie une fois, ou écrasée, reste floue si on l'agrandit telle quelle. Si on la réduit d'abord à la taille qu'elle contient réellement, puis qu'on l'agrandit de nouveau par restauration apprise, elle redevient nette. À 2×, 「Auto」 mesure l'image et l'active de lui-même.
- **Deux objectifs : précision et perception.** Par défaut, 「Précision」(정확도) agrandit au plus près de l'original. 「Perception」(체감) rend les contours plus raides et fait ressortir les contrastes enfouis, pour une image plus nette à l'œil. Aucun liseré blanc (halo) n'apparaît.

### Mode d'emploi

1. Ouvrez `upscaler.html` dans un navigateur récent.
2. Cliquez sur **Ouvrir une image** (이미지 열기), glissez-déposez une image sur l'écran ou collez-la. Vous pouvez ouvrir jusqu'à 20 images à la fois, en JPEG, PNG, WebP ou AVIF.
3. Choisissez le **facteur** (배율). Il peut être défini sur la largeur et la hauteur (1 à 12×) ou sur le nombre de pixels (surface) ; si vous choisissez 「Auto」, le plus grand facteur (3 à 8×) que cet appareil peut traiter jusqu'au bout est sélectionné.
4. Cliquez sur **「Auto : (conseillé, recommandé)」(자동: (권장, 추천))**. Le type et l'état de l'image sont mesurés, tous les réglages ci-dessous sont remplis, et une courte note indique sur quoi reposent ces choix. Pour les types et facteurs confirmés par la mesure, la restauration apprise est retenue, et la note se termine par 「Choix final : restauration apprise (…)」(최종 선택은 학습 복원(…)). Si paraître net compte plus que rester fidèle à l'original, choisissez 「Perception」 dans **Objectif** (목표). Quand la restauration apprise est choisie en 「Perception」, l'intensité de perception peut être réglée à 0 % ou à 50 %. C'est l'intensité la plus souvent choisie par le jury ([9.15](#915-jury-de-perception)) ; si elle ne vous convient pas, il suffit de l'augmenter vous-même.
5. Cliquez sur **Lancer l'agrandissement** (확대 실행). Si **Comparer à l'original** (원본 비교) est activé, la moitié gauche de l'écran montre l'original agrandi par l'application avec une B-spline cubique, la moitié droite le résultat. Faites glisser pour vous déplacer, utilisez la molette pour zoomer, ainsi que les boutons **Ajuster** (맞춤, touche F), **1:1** et **Comparer à l'original** (touche C).
6. **Enregistrer en PNG** (PNG 저장) enregistre l'image actuelle, **Tout enregistrer** (모두 저장) enregistre d'un coup toutes les images traitées.

### Choisir les réglages soi-même

Les panneaux à gauche de l'écran (en dessous sur les écrans étroits) sont disposés dans l'ordre du traitement.

| Panneau | Rôle |
|---|---|
| Facteur (배율) | De combien agrandir. 1× ne fait qu'un nettoyage, sans agrandissement |
| Préréglage · Auto (프리셋 · 자동) | 34 préréglages ou 「Auto」 |
| Objectif (목표) | 「Précision」 (au plus près de l'original, par défaut) ou 「Perception」 (augmente la pente des contours et le contraste local pour paraître plus net, intensité 0 à 150 %, 0 % n'ajoutant rien). Les préréglages et 「Auto」 ne modifient pas l'objectif. 「Auto」 ne règle l'intensité d'après le résultat du jury que lorsqu'il a choisi la restauration apprise en 「Perception」 |
| Restauration des sources floues (무른 원본 되살리기) | Réduit d'abord une image déjà agrandie ou écrasée à la taille qu'elle contient réellement (⅔·½·⅓·¼), puis la restaure par restauration apprise. Fixée image par image, désactivée par défaut. À 2×, 「Auto」 mesure l'image et l'active |
| Noyau de reconstruction (재구성 커널) | Comment remplir les nouveaux pixels (DCCI, restauration apprise, pixel art, Lanczos, Catmull-Rom, Mitchell, plus proche voisin), agrandissement par étapes, blocage du ringing, cohérence avec l'original. Si vous choisissez 「Restauration apprise · petit réseau de neurones (base 2·3·4×)」(학습 복원 · 작은 신경망 (2·3·4배 기준)), 「Modèle de restauration apprise」(학습 복원 모델 ; cette version n'embarque que 「Général (toutes les images)」(일반 (모든 그림))) et 「Moyenne des orientations」(방향 평균 ; 1, 4 ou 8 orientations, 8 par défaut) apparaissent en dessous, et l'agrandissement par étapes n'est pas utilisé en même temps |
| Nettoyage du bruit et des artefacts (노이즈·잡티 정리) | Retire le bruit et les traces JPEG avant l'agrandissement |
| Restauration de la netteté (선명도 복원) | Annule avant l'agrandissement le flou introduit à la prise de vue ou à la numérisation |
| Suppression du crénelage (계단 제거) | Supprime les marches en moyennant uniquement le long des contours, retracé des contours, atténuation des blocs JPEG |
| Renforcement des contours (윤곽 강조) | Masque flou (unsharp mask) avec suppression des halos |
| Restauration de texture (질감 되살리기) | Ajoute un grain fin absent de l'original. Désactivée par défaut, 20 à 30 % conseillés pour les photos et peintures |
| Traitement des couleurs (색 처리) | Balance des blancs (fonction séparée, que les préréglages et 「Auto」 ne touchent pas), calcul en lumière linéaire, tramage 8 bits, enregistrement 16 bits |

Les cases à cocher et curseurs font exactement ce que vous choisissez. Par exemple, 「Agrandir par étapes」(단계로 나눠 확대), une fois activé, découpe l'agrandissement même si c'est moins bon selon la mesure. En contrepartie, le voyant à côté indique le résultat mesuré sur l'image actuelle. Juste après l'ouverture d'une image, la valeur initiale de cette case est déterminée en mesurant l'image ; si vous modifiez la case ou cliquez sur 「Auto」 avant la fin de cette mesure, la mesure terminée en retard ne touche pas à votre choix.

### Bon à savoir

- Une image déjà réduite et réenregistrée plusieurs fois a perdu ses détails d'origine, qui ne peuvent pas être récupérés. Upscaly ne fait que déployer de la manière la plus plausible l'information restante ; il n'invente ni visages ni lettres absents.
- Pour une image floue dès l'origine (une image déjà agrandie une fois, une image prise sur un écran), essayez 「Restauration des sources floues」(무른 원본 되살리기). Sur une image nette, la réduction fait perdre des détails ; comparez donc le résultat à l'original.
- Pour un logo ou un plan dont il existe un original vectoriel (SVG, AI), il vaut toujours mieux utiliser cet original.
- À 8×, le résultat atteint plusieurs centaines de mégapixels et le traitement prend longtemps. L'indicateur de progression affiche le temps restant.
- La 「Moyenne des orientations」 de la restauration apprise est la plus précise à 8 orientations, mais prend 8 fois plus de temps. Si c'est trop long, descendez à 1 orientation. Les préréglages et 「Auto」 ne modifient pas cette valeur ; c'est à vous de la choisir.
- Dans les navigateurs où WebAssembly SIMD n'est pas disponible, la restauration apprise est calculée par un chemin plus lent. C'est seulement plus lent ; le résultat est identique.
- Le petit bouton **?** à l'extrême droite de la barre supérieure (ou la touche <kbd>?</kbd>) ouvre l'aide dans un nouvel onglet. Les onglets en haut passent de l'**Aide** (도움말, en termes simples) au **Manuel** (설명서, toutes les fonctions) et à l'**Article pour développeurs** (개발자 논고, l'original coréen de ce document). Gardez les trois fichiers (`help.html`, `instruction.html`, `paper.html`) dans le même dossier que `upscaler.html`. Les documents sont en coréen.

---

## 2. Principes

### 2.1 Agrandir ne crée pas d'information

Une image numérique est un échantillonnage, à intervalles réguliers, d'une scène continue. Les motifs plus fins que le pas d'échantillonnage n'ont jamais été enregistrés. L'essence de l'agrandissement est donc « comment combler l'espace entre les échantillons », et selon la manière de le faire apparaissent des défauts comme le flou, le crénelage ou le ringing.

Pour choisir la manière de combler, Upscaly suit trois principes. Les deux premiers sont des contraintes de l'étape de restauration (interpolation → contrainte de plage par cellule → cohérence) et ne valent que si les cases correspondantes (「Bloquer le ringing et les halos」(링잉·후광 차단), 「Correction de cohérence avec l'original」(원본 정합 보정)) sont activées.

1. **Ne pas créer de nouveaux extrema.** Un pixel restauré se situe entre la valeur la plus sombre et la plus claire de la cellule 2×2 de l'original à laquelle il appartient (contrainte de plage par cellule). Le ringing et les halos sont des extrema absents de l'original ; ils n'apparaissent donc pas à cette étape.
2. **Réduit de nouveau, on retrouve l'original.** L'image restaurée est ajustée de sorte que sa réduction par moyenne de surface de la lumière redonne l'original (correction de cohérence avec l'original). Autrement dit, elle ne contredit pas l'information de l'original.
3. **Les contours sont comblés en suivant leur direction.** Mélanger en travers d'un contour le rend flou, mélanger le long des axes crée des marches. La direction dans laquelle s'étend le contour est lue, et le comblement se fait uniquement dans cette direction (DCCI).

Les deux contraintes (1 et 2) sont difficiles à satisfaire simultanément : en satisfaire une fait légèrement dévier l'autre. On utilise donc des projections alternées, qui les satisfont tour à tour ([4.6](#46-projections-alternées)).

Le masque flou, le lissage directionnel, le retracé des contours et la restauration de texture qui suivent la restauration sont des étapes d'affinage pour l'œil et ne respectent plus ces deux contraintes. Le résultat final avec ces étapes activées peut donc légèrement dépasser la plage des cellules de l'original, ou différer un peu de l'original une fois réduit. L'« erreur de cohérence de l'agrandissement » affichée à l'écran est mesurée sur les valeurs avant ces corrections. Les préréglages comme 「Intervention minimale · Lanczos pur」(최소 개입 · 순수 Lanczos) désactivent les deux contraintes.

Si la restauration apprise est choisie comme noyau, le résultat du réseau prend la place de l'interpolation. Le préréglage 「Restauration apprise · petit réseau de neurones」(학습 복원 · 작은 신경망) désactive la plage par cellule, la cohérence, l'accentuation et le lissage : appliqués après le réseau, ils éloignaient davantage le résultat de la vérité terrain ([9.12](#912-restauration-apprise--choix-de-conception)). Le résultat ne s'écarte pourtant presque pas de l'information de l'original. Sur les fragments de validation en entrée propre, l'écart à l'entrée du résultat réduit de nouveau était de 1,3 niveau à 4× et de 0,5 niveau à 2×, alors que le résultat du 「Auto」 de la version précédente (v1.3.1 ; ci-après « l'Auto précédent ») était à 5,0 et 4,1 niveaux. Autrement dit, même sans contrainte imposée à part, l'estimation apprise va dans un sens qui ne contredit pas l'original. Le principe de cette estimation est décrit en [2.10](#210-une-moyenne-apprise-nest-pas-un-détail-inventé).

### 2.2 La lumière se mélange en lumière linéaire

Les valeurs stockées pour l'écran (sRGB) sont courbées pour correspondre à l'œil humain. Mélanger la lumière de deux pixels doit se faire non pas sur ces valeurs courbées, mais sur la quantité réelle de lumière (lumière linéaire). Interpoler directement les valeurs courbées assombrit et empâte la frontière entre zones claires et sombres. Par défaut, Upscaly calcule en lumière linéaire et ne revient en sRGB qu'à l'enregistrement. Si vous décochez 「Calculer en lumière linéaire」(선형광에서 계산), le calcul se fait directement dans l'espace gamma (déconseillé).

Les images transparentes sont calculées sur des valeurs où la couleur est multipliée par l'alpha (prémultiplication). Et lors de la préparation de l'original, des étapes intermédiaires de l'agrandissement par étapes comme du calcul final des tuiles, **l'alpha subit exactement les mêmes opérations que la couleur.** Si la couleur et l'alpha étaient filtrés différemment, la couleur des bords semi-transparents serait faussée au moment de diviser la couleur par l'alpha.

### 2.3 Le flou et le bruit se traitent avant l'agrandissement, à la résolution d'origine

Les objectifs d'appareil photo et les scanners captent la scène légèrement floue, et les capteurs et la compression ajoutent du bruit. Ces défauts sont nés à la résolution d'origine ; c'est donc à la résolution d'origine qu'il faut les corriger. Après l'agrandissement, les défauts ont grandi eux aussi, ce qui rend le traitement plus difficile et plus lent.

- **Le flou** est estimé en sens inverse par déconvolution de Richardson–Lucy. C'est de là que vient, pour l'essentiel, le fait que l'image agrandie paraisse plus nette que l'original.
- **Le bruit** est supprimé en se référant au spectre de bruit mesuré directement sur l'image. Les composantes plus grandes que le bruit (contours, texture) sont conservées ; seules celles qu'on ne peut distinguer du bruit sont réduites.
- **Les traces JPEG** sont supprimées en lisant la table de quantification du fichier. Les coefficients DCT de la luminance sont alors ramenés dans les intervalles de quantification du fichier d'origine, ce qui évite d'effacer les détails enregistrés dans le fichier. Cette garantie ne concerne que la luminance de cette étape de projection. Les composantes de couleur, ainsi que l'atténuation des blocs, le nettoyage du bruit, la déconvolution, l'agrandissement et l'accentuation qui suivent, peuvent déplacer les coefficients hors des intervalles.

### 2.4 Les traits sont redessinés

Dans les graphismes où deux couleurs se séparent nettement (logos, dessins au trait, texte), les marches de l'original risquent d'être conservées comme si elles étaient la « bonne réponse ». Upscaly repère ces frontières et les redessine à la résolution agrandie sous forme de contours d'un pixel de large. L'isoligne à 50 % des valeurs interpolées lisses est prise comme position du contour, et le profil est redressé selon cette distance (méthode de la distance signée). Le lissage directionnel redresse la forme du contour et le retracé redresse le profil ; utilisés ensemble, ils donnent des traits lisses, sans marches et sans bavure.

### 2.5 Une texture inventée n'est pas une texture, mais du grain

L'agrandissement ne peut pas créer de motifs plus fins que le pas des pixels de l'original. C'est pourquoi, sur une photo fortement agrandie, le grain de la peau, les fils d'un tissu ou les nervures des feuilles disparaissent et l'image paraît lisse comme de la cire. La **quantité** de texture perdue peut être estimée : dans les images naturelles, l'énergie contenue est à peu près la même à chaque doublement de la fréquence spatiale (spectre de puissance d'environ $`1/f^2`$). À partir de l'intensité de la texture mesurée dans la bande fine de l'original, on peut estimer combien de texture contenaient les octaves manquantes.

Mais **l'emplacement et la forme** de la texture ne figurent pas dans l'original. Ce qu'Upscaly ajoute est un bruit dosé selon cette quantité, c'est-à-dire un grain fin comparable au grain d'une pellicule. Comme il ne coïncide pas en position avec la vérité, plus on remplit l'énergie jusqu'au niveau réel, plus l'écart à l'original (PSNR) grandit, et plus l'œil y voit du bruit plutôt qu'une texture. La restauration de texture est donc une fonction optionnelle que 「Auto」 ne touche pas, et il est conseillé de l'utiliser à faible intensité sur les surfaces lisses comme les portraits, la peau ou les tissus. Dessiner de manière plausible jusqu'à la forme de la texture nécessite un modèle génératif. Le réseau de la restauration apprise n'est pas un modèle génératif et ne dessine donc pas ce genre de texture ([2.10](#210-une-moyenne-apprise-nest-pas-un-détail-inventé), [11. Limites](#11-limites)).

### 2.6 Les marches du 8 bits se masquent par un bruit fin

Le traitement se fait en virgule flottante, mais le PNG 8 bits qu'on enregistre habituellement n'écrit la luminosité qu'en 256 niveaux. En agrandissant 8 fois un ciel lisse, une luminosité qui changeait d'un niveau tous les quelques pixels dans l'original devient des bandes de plusieurs dizaines de pixels de large. Si l'on ajoute juste avant l'arrondi un bruit inférieur à un demi-niveau (tramage), les limites des bandes se dispersent en un grain fin invisible à l'œil. Ce bruit est un motif déterminé uniquement par les coordonnées de l'image ; il est donc identique d'une tuile à l'autre, et appliqué de la même façon aux trois canaux, le gris reste gris. Les valeurs déjà exactes, comme celles d'un aplat, ne changent pas.

### 2.7 Les couleurs des photos de téléphone dépassent le sRGB

Les photos de téléphone récentes sont souvent prises dans le gamut Display P3, plus large que le sRGB. Lues sur un canevas ordinaire (sRGB), les rouges et verts vifs hors du sRGB sont écrasés par le navigateur dans le sRGB, et le résultat agrandi devient plus terne que l'original. Upscaly lit le profil colorimétrique du fichier d'origine ; si le gamut est large, il lit l'image sur un canevas P3 et enregistre aussi le résultat avec un profil P3. Display P3 utilise la même courbe de transfert que le sRGB : le calcul en lumière linéaire reste inchangé, seules les primaires diffèrent.

### 2.8 Chaque image a sa propre réponse

Les réglages adaptés aux photos abîment les dessins au trait, et ceux adaptés aux dessins au trait abîment les photos. La cohérence avec l'original est bénéfique pour les photos, mais pour un dessin au trait où deux couleurs se séparent nettement, elle restitue les marches de l'original comme bonne réponse. 「Auto」 commence donc par identifier le type d'image (classifieur à 9 classes), part du préréglage adapté à ce type, puis ajuste les détails à partir de valeurs mesurées sur l'image. Pour les forts agrandissements, il utilise des valeurs trouvées en explorant un espace de 1 520 milliards de réglages ([9.4](#94-recherche-de-restauration-poussée)).

Avec l'arrivée de la restauration apprise, le déroulement de 「Auto」 compte une couche de plus. Après avoir fixé, à partir de la classification à 9 classes, le préréglage, les mesures et les valeurs de recherche, il passe à la restauration apprise si la case type · facteur · entrée fait partie des cases retenues ([3.6](#36-auto), [4.27](#427-adoption-de-la-restauration-apprise-par-auto-et-configuration-de-perception)). Les poids et la configuration de perception ne sont pas choisis selon le type, mais selon quatre familles de poids (images naturelles · graphiques vectoriels · texte et écrans · bande dessinée). En effet, les erreurs du classifieur fin à 12 classes et par familles tombent presque toutes à l'intérieur d'une même famille (en validation croisée sur des données réelles, 67,6 % en 9 classes, 94,9 % par famille). La décision à 9 classes est restée celle de l'ancien classifieur. Les préréglages et les valeurs de recherche sont calés sur cette décision, et la remplacer seule par celle du nouveau classifieur dégradait les résultats ([9.14](#914-classifieur-fin-et-par-familles)).

### 2.9 Précision et perception sont deux objectifs différents

Le résultat le plus proche de l'original (celui dont le PSNR est le plus élevé) n'est pas celui qui paraît le plus net. L'agrandissement émousse même les contours que la résolution d'origine peut contenir (pente des contours 0,81× la vérité terrain) et affaiblit le contraste à l'échelle de quelques pixels d'origine (0,94×). L'œil perçoit les deux comme de la netteté. Il y a donc deux objectifs. 「Précision」 est la restauration habituelle ; 「Perception」 ramène, par-dessus, ces deux grandeurs au niveau de la vérité terrain. Elle ne crée aucun nouvel extremum, donc aucun liseré blanc, et ne dessine pas de texture absente de l'original. En contrepartie, les mesures par rapport à l'original baissent légèrement ([4.21](#421-netteté-perçue), [9.10](#910-netteté-perçue)).

Lequel des deux est le meilleur à l'œil ne peut pas se décider par les seuls chiffres. Cela a donc été vérifié par un jury de perception. Des juges (des modèles de langage qui regardent des images) sont intervenus : 9 ont écarté les candidats présentant des défauts nets, 31 ont choisi le meilleur et 11 ont désigné le premier de chaque fragment ([9.15](#915-jury-de-perception)). À 4× sur entrée propre, sur la base de la restauration apprise, 「Précision」 telle quelle et Perception 50 % ont été choisies plus souvent que Perception 100 % · 150 % (en nombre de votes des 42 juges des 2e et 3e tours : 31 % · 27 % contre 21 % · 21 %). À 2×, les candidats basés sur la restauration apprise n'ont pas pu être départagés. C'est pourquoi, quand 「Auto」 choisit la restauration apprise en 「Perception」, il règle l'intensité de perception à 0 % pour les images naturelles · graphiques vectoriels · texte et écrans, et à 50 % pour la bande dessinée. 0 % signifie que le traitement de perception n'est pas ajouté.

Regardé en grand, le résultat de la restauration apprise garde une légère mosaïque (grille de cellules) à l'échelle de la cellule (la case qu'occupe un pixel de l'original). C'est une propriété de l'estimation qui minimise l'erreur ([2.10](#210-une-moyenne-apprise-nest-pas-un-détail-inventé)) : numériquement, c'est la bonne réponse, mais l'œil y voit une grille. Elle n'est donc effacée que lorsque l'objectif est 「Perception」 et que l'intensité de perception est supérieure à 0 % ([4.25](#425-effacement-de-la-grille-de-cellules)). Sur les images où 「Auto」 a réglé l'intensité à 0 %, l'effacement de la grille ne s'applique pas non plus et le résultat de la restauration apprise reste tel quel.

### 2.10 Une moyenne apprise n'est pas un détail inventé

La restauration apprise utilise, à la place de règles fixées par l'homme (interpolation directionnelle, plage par cellule, accentuation), des réponses apprises sur des exemples. On prend des paires formées de l'original réduit (l'entrée) et de cet original (la vérité terrain), et l'on entraîne un petit réseau convolutif à retrouver, en regardant le voisinage de 15×15 pixels de l'entrée (champ récepteur $`R = 7`$), les $`s \times s`$ pixels de l'original situés à cet endroit. Ce que le réseau apprend, c'est « l'original d'un tel motif était, en moyenne, comme ceci ».

Plusieurs originaux $`x`$ se réduisent à la même entrée $`y`$. Parmi eux, la réponse qui minimise la moyenne du carré de l'erreur (qui maximise le PSNR) est la moyenne de ces originaux, c'est-à-dire la moyenne conditionnelle $`\hat{x} = \mathrm{E}[x \mid y]`$. Le réseau apprend en direction de cette réponse (la perte commence par celle de Charbonnier et passe à l'erreur quadratique pour les derniers 15 %). Ainsi, là où l'entrée détermine la réponse (traits droits, contours nets), il donne cette réponse, et là où l'on ne peut pas savoir, il donne une moyenne plausible. C'est ce qui le distingue d'un modèle génératif, qui choisit un original plausible et le dessine. La moyenne peut être moins nette, mais elle n'invente ni texture ni lettres absentes de l'original.

L'apprentissage devait se faire à la résolution d'origine. On a d'abord essayé de poser des filtres appris par-dessus le résultat du moteur (filtres appris à la résolution du résultat, à la manière de RAISR), sans aucun gain : un plan déjà passé par la cohérence et la plage par cellule contenait peu d'information supplémentaire à extraire ([9.12](#912-restauration-apprise--choix-de-conception)). Un petit réseau qui regarde directement le voisinage des pixels de l'original a augmenté le PSNR moyen par rapport à l'Auto précédent à tous les facteurs du banc d'essai sur images réelles ([9.11](#911-restauration-apprise--banc-dessai-sur-images-réelles)).

Le réseau apprend aussi, en même temps, à retirer le flou et les traces JPEG. Les poids pour JPEG sont appris sur des entrées réduites par moyenne de surface puis passées par un flou et une compression JPEG, et ils reçoivent en entrée la qualité lue dans la table de quantification du fichier. L'entrée du réseau étant à la résolution d'origine, ce travail se fait au même endroit que le « avant l'agrandissement, à la résolution d'origine » de [2.3](#23-le-flou-et-le-bruit-se-traitent-avant-lagrandissement-à-la-résolution-dorigine). C'est pourquoi le préréglage 「Restauration apprise · petit réseau de neurones」 désactive aussi le nettoyage du bruit et la déconvolution.

Trois choses découlent du même principe. Premièrement, la part d'erreur du réseau qui diffère légèrement d'une orientation à l'autre n'est pas une réponse, mais une fluctuation de l'estimation. En moyennant plusieurs réponses obtenues en retournant l'image ou en échangeant largeur et hauteur, ces parts s'annulent entre elles (moyenne des orientations (auto-ensemble), [4.23](#423-moyenne-des-orientations)). Deuxièmement, une entrée grise ne donne aucune raison de choisir une couleur, donc le résultat doit lui aussi être gris (alignement des gris, [4.24](#424-alignement-des-gris)). Troisièmement, la moyenne de la cellule est fixée par l'entrée, mais les variations à l'intérieur de la cellule sont incertaines. Une estimation qui moyenne aplatit l'intérieur de la cellule, et c'est pourquoi une légère grille de cellules subsiste ([4.25](#425-effacement-de-la-grille-de-cellules)). Ce troisième point ne vient pas d'un apprentissage insuffisant, mais d'une propriété de l'estimation à erreur minimale. Avec un agrandisseur ajusté par moindres carrés linéaires, l'indice de grille était encore plus élevé qu'avec le réseau ([9.13](#913-alignement-des-gris-et-effacement-de-la-grille-de-cellules)).

### 2.11 Le point de départ n'est pas le nombre de pixels, mais ce que l'image contient

Le facteur multiplie le nombre de pixels de l'original. Mais certaines images ne contiennent pas autant d'information que de pixels : une image déjà agrandie une fois, une image prise sur un écran agrandi, une image dont la mise au point a manqué ou qui est écrasée. Dans ces **sources floues**, l'espace entre les pixels est déjà comblé par interpolation, et la bande la plus fine (l'octave supérieure) est vide. Si on les agrandit telles quelles, on interpole une fois de plus cette bande vide, et le résultat grandit en restant flou.

Dans la restauration apprise, le problème est encore plus net. Le réseau a appris sur des images réduites par moyenne de surface, c'est-à-dire sur des entrées nettes pixel par pixel ([2.10](#210-une-moyenne-apprise-nest-pas-un-détail-inventé)). Les pentes douces d'une entrée floue ne figurent pas dans les motifs appris. Le réseau prend cette douceur pour la forme de l'original et l'agrandit telle quelle ; le résultat devient donc presque identique à une interpolation sans correction.

La solution consiste à **réduire d'abord l'image à la taille qu'elle contient réellement**. Une image agrandie 2× puis réduite de ½ se rapproche de la petite image nette d'origine et revient aux conditions apprises par le réseau. En l'agrandissant de là en une fois avec un réseau 4×, on obtient le 2× de l'original. Réduire revient à jeter de l'information, mais si l'on ne jette que la bande vide, on ne perd rien.

La quantité contenue se mesure en réduisant puis en agrandissant de nouveau. On mesure l'écart $`E_r`$ entre l'original et l'image réduite à $`1/r`$ puis agrandie de nouveau, et on le compare à ce qui est perdu à l'octave inférieure.

```math
\kappa_r = \frac{E_r}{E_{2r} - E_r}
```

Une image nette pixel par pixel a de l'énergie même dans l'octave supérieure, donc $`\kappa_2`$ est grand. Une image agrandie 2× ne perd presque rien lorsqu'on la réduit de ½, donc $`\kappa_2`$ est petit (en simulation, 0,38 ou plus pour une image nette, 0,16 ou moins pour une image agrandie, [4.28](#428-détection-des-sources-floues-et-restauration)).

Ce principe a un prix. Si l'on réduit une image nette, les détails jetés ne reviennent pas. Sur les 61 fragments d'exploration, réduire un original net de ½ puis le restaurer donne −6,78 dB en moyenne, et les 61 se sont dégradés ([9.16](#916-restauration-des-sources-floues)). C'est pourquoi 「Auto」 ne l'active qu'après avoir mesuré l'image et seulement quand le résultat est sûr, et n'y touche pas dès qu'un seul fragment net est présent. La valeur par défaut est désactivée.

---

## 3. Fonctionnement

### 3.1 Vue d'ensemble

```
Fichier ─▶ Décodage (orientation EXIF) ─▶ Profil colorimétrique (canevas P3 si gamut large) ─▶ En-tête JPEG (table de quantification, échantillonnage) ─▶ Cadre du sujet
                                              │
              「Auto」 : image d'analyse ─▶ Classification 9 classes ─▶ 12 classes fines · familles ─▶ Préréglage + ajustements mesurés ─▶ Valeurs de la recherche de restauration poussée / mesure du lissage directionnel et de l'agrandissement par étapes
                         ─▶ Adoption de la restauration apprise (table d'adoption + mesure sur l'image) ─▶ Configuration de perception
                                              │
Préparation de l'original (résolution d'origine) : plans en lumière linéaire (prémultipliés) ─▶ Traitement des couleurs ─▶ Restauration DCT fine ─▶ Atténuation des blocs ─▶ Nettoyage du bruit ─▶ Déconvolution RL ─▶ Étapes intermédiaires de l'agrandissement par étapes
                                              │
Calcul des tuiles (pool de workers) : Interpolation (ou restauration apprise : moyenne des orientations ─▶ alignement des gris ─▶ effacement de la grille de cellules en 「Perception」) ─▶ Plage par cellule ─▶ Projections alternées cohérence↔plage par cellule ─▶ Statistiques
                         ─▶ Masque flou ─▶ Lissage directionnel ─▶ Retracé des contours ─▶ (Perception) ─▶ (Texture) ─▶ Annulation de la prémultiplication ─▶ Encodage (tramage 8 bits)
                                              │
                         Cache de tuiles (LRU) ─▶ Écran / enregistrement PNG par lignes de tuiles (8·16 bits, sRGB ou P3)
```

### 3.2 Chargement

Le fichier est d'abord décodé avec `createImageBitmap` (orientation EXIF appliquée) ; en cas d'échec, on se replie sur une Blob URL dans un `<img>`, puis sur une Data URL. Les fichiers à gamut large ([2.7](#27-les-couleurs-des-photos-de-téléphone-dépassent-le-srgb)) sont détectés avant le décodage et passent d'abord par le chemin `<img>` (Blob URL, puis Data URL en cas de blocage), le repli sur `createImageBitmap` n'intervenant que si les deux échouent. En effet, la conversion de couleurs par défaut de `createImageBitmap` diffère selon les navigateurs et peut tronquer en sRGB. Comme les navigateurs passent parfois réellement plusieurs dizaines de secondes sur les gros fichiers, le délai d'attente est proportionnel à la taille du fichier (45 s + 9 s par Mo, 5 min au maximum). Aucun chemin ne reste bloqué indéfiniment en attente.

Pour un JPEG, seul l'en-tête est lu afin d'obtenir la table de quantification, le sous-échantillonnage (4:2:0, etc.), une estimation de la qualité et l'orientation EXIF. Les données entropiques ne sont pas décodées. On vérifie à partir de la largeur et de la hauteur du résultat décodé si le décodeur a appliqué l'orientation EXIF, et la grille JPEG 8×8 est réalignée sur l'orientation d'affichage.

Le profil colorimétrique est aussi recherché dans le fichier (en suivant les en-têtes de segments, de chunks et de boîtes et en ne lisant que les parties nécessaires, il est trouvé même s'il est précédé de grosses métadonnées ou de boîtes de données d'image). Pour le JPEG, ce sont les segments APP2 `ICC_PROFILE` ; pour le PNG, les chunks cICP, iCCP et sRGB (dans cet ordre de priorité, quel que soit leur ordre dans le fichier) ; pour le WebP, le chunk ICCP ; pour l'AVIF et le HEIF, la boîte colr rattachée à l'image principale. Si le gamut est plus large que le sRGB, le canevas de l'original est créé en `display-p3`, l'image y est dessinée, et « Display P3 » est indiqué sur la ligne d'informations. Si le navigateur ne prend pas en charge le canevas P3, l'image est lue en sRGB comme auparavant.

Pour chaque image, l'original est réduit à environ 360 px et les amas de saillance (distance à la couleur moyenne) sont recherchés pour construire le cadre du sujet. Il peut être affiché avec le bouton 「Sujet」(피사체).

### 3.3 Préparation de l'original (`prepareSource`)

Toutes les corrections qui se terminent à la résolution d'origine se font ici. Si 「Restauration des sources floues」 est activée, l'image est réduite après l'étape 4 (atténuation des blocs JPEG) et avant le nettoyage du bruit, puis, selon le chemin, restaurée ici jusqu'à sa taille d'origine ([3.11](#311-restauration-des-sources-floues)). Les résultats sont mis en cache, avec la clé des réglages, pour les deux plus récents ; ainsi, même si le résultat agrandi est évincé du cache, il est réutilisé tant que les réglages sont identiques.

1. **Plans en lumière linéaire.** Le sRGB 8 bits est converti en lumière linéaire par une table de 256 entrées, et si l'image a un alpha, la couleur est multipliée par l'alpha.
2. **Traitement des couleurs.** Uniquement si l'intensité de la balance des blancs n'est pas nulle (0 par défaut).
3. **Restauration DCT fine.** L'original est nettoyé à l'aide du spectre de bruit et de la table de quantification JPEG. Le travail est découpé en bandes confiées aux workers, et la grille DCT est fixée en coordonnées globales, si bien qu'il n'y a pas de jointure aux limites des bandes.
4. **Atténuation des blocs JPEG.** Les sauts aux positions multiples de 8 ne sont aplanis que s'ils sont plus faibles que les variations environnantes.
5. **Nettoyage du bruit.** Seuls les voisins de luminosité proche sont moyennés (filtre bilatéral). L'alpha est moyenné avec les mêmes poids.
6. **Déconvolution RL.** L'alpha la subit aussi, avec le même nombre d'itérations.
7. **Étapes intermédiaires de l'agrandissement par étapes.** Si un grand facteur est découpé en deux étapes ou plus, l'image est agrandie ici jusqu'à la dernière étape. Avec DCCI, les étapes intermédiaires utilisent aussi l'interpolation directionnelle ; pour le pixel art, les contours sont restaurés à chaque étape. L'alpha subit les mêmes poids directionnels, la même plage par cellule et la même accentuation entre les étapes que la couleur. La référence de la plage par cellule et de la cohérence de la dernière étape n'est pas l'image intermédiaire mais **l'original**.

### 3.4 Calcul des tuiles (`renderTile`)

Le résultat est calculé par tuiles (512 à 1024 px selon le facteur ; pour un facteur entier, un multiple de ce facteur). Chaque tuile reçoit le fragment d'original dont elle a besoin (support d'interpolation + marge de cohérence + marge du champ de directions et du modèle de contours) et est calculée indépendamment ; le résultat est donc le même quel que soit l'ordre de calcul des tuiles.

1. **Interpolation.** Avec DCCI, tous les canaux sont agrandis en une seule fois (`dcciStageMulti`). Les poids directionnels sont calculés une seule fois sur un plan guide (luminance gamma + terme de contour alpha) et partagés entre les canaux. Catmull-Rom ajuste ensuite au facteur exact. Si le noyau est la restauration apprise, le résultat du réseau prend la place de l'interpolation (`cnnRegion`, [3.10](#310-restauration-apprise)). Les étapes suivantes (plage par cellule, cohérence, masque flou, lissage directionnel, retracé des contours, perception, texture) s'y appliquent selon les réglages, mais le préréglage 「Restauration apprise · petit réseau de neurones」 les désactive toutes : appliquées après le réseau, elles dégradaient le résultat ([9.12](#912-restauration-apprise--choix-de-conception)).
2. **Contrainte de plage par cellule.** Les valeurs sont écrêtées au minimum et au maximum par canal de la cellule 2×2 de l'original.
3. **Projections alternées entre correction de cohérence et plage par cellule.** Deux projections alternées sont effectuées (une seule correction de cohérence si la plage par cellule est désactivée). Chaque passe est résolue sur une zone 7 pixels plus large que la zone de résultat, de sorte qu'aucune passe ne lise hors de la grille des coefficients.
4. **Statistiques.** Pour afficher à l'écran l'écart à l'original du résultat réduit (erreur de cohérence de l'agrandissement), la mesure est faite sur les valeurs avant correction.
5. **Masque flou.** Les halos sont supprimés par un limiteur à coude proportionnel à l'amplitude locale.
6. **Lissage directionnel.** Moyenne uniquement dans la direction tangente trouvée par le tenseur de structure de l'original.
7. **Retracé des contours.** Les contours d'un pixel de large sont redessinés par distance signée.
8. **Netteté perçue.** Uniquement quand l'objectif est 「Perception」 et que l'intensité de perception est supérieure à 0 %, augmente la pente des contours et le contraste local dans la luminance, sans jamais dépasser la plage de luminosité du voisinage ([4.21](#421-netteté-perçue)). Une intensité de 0 % signifie que rien n'est ajouté (`cfg.pop` = 0), et le résultat est le même qu'en 「Précision」. Si le noyau est la restauration apprise, l'effacement de la grille de cellules s'applique aussi sous la même condition (「Perception」, intensité supérieure à 0 %). Il ne s'applique pas ici, mais sur la sortie du réseau, à l'étape 1 ([4.25](#425-effacement-de-la-grille-de-cellules)).
9. **Restauration de texture.** Uniquement si elle est activée : la texture fine manquant au résultat est ajoutée selon l'intensité de texture mesurée sur l'original. Avec l'agrandissement par étapes, la mesure se fait sur l'original et non sur l'image intermédiaire. Elle n'est pas utilisée avec le plus proche voisin, qui reproduit l'original tel quel, ni avec le noyau pixel art, qui préserve la palette ; le curseur est alors désactivé.
10. **Annulation de la prémultiplication et encodage.** Conversion en 8 bits pour l'écran et en 8 ou 16 bits pour l'enregistrement. En 8 bits, si le tramage est activé (par défaut), un bruit fin déterminé par les coordonnées est ajouté juste avant l'arrondi. L'écran et l'enregistrement 8 bits utilisent les mêmes tuiles : ce que vous voyez est ce qui est enregistré.

Le pool de workers lance nombre de cœurs − 1 workers (8 au maximum) ; s'ils ne répondent pas dans les 5 secondes, le calcul se fait sur le thread principal avec le même moteur. Le moteur (`ENGINE_FACTORY`) est un ensemble de fonctions de calcul pures ; le même code est donc chargé aussi dans un worker via une Blob URL. Les poids de la restauration apprise sont enregistrés dans le moteur du thread principal à la première utilisation, puis envoyés une fois à chaque worker par message (`cnnSetModel`). Les workers, le thread principal et l'enregistrement calculent avec les mêmes poids dans le même ordre, donc les valeurs sont identiques ([9.1](#91-invariants)).

### 3.5 Agrandissement par étapes

Cette méthode agrandit un grand facteur en plusieurs fois. On choisit parmi : 2× d'abord, grand facteur d'abord, équilibré (petit ou grand d'abord), égal (√×√) et trois étapes. Une accentuation peut être appliquée entre les étapes. Le voyant réduit le centre de l'image actuelle du facteur cible par moyenne de surface de la lumière, puis compare à l'original (PSNR) l'agrandissement en une fois et l'agrandissement par étapes selon la méthode actuelle, et indique si l'état actuel de la case est le meilleur. Le résultat est mémorisé par image et par réglages. La restauration apprise ne s'utilise pas avec l'agrandissement par étapes, car le réseau voit en une seule fois l'entrée à la résolution d'origine. Si le noyau est la restauration apprise, la case 「Agrandir par étapes」 est verrouillée, et même si elle était restée cochée, le traitement se fait en une fois. À la place du voyant s'affiche 「La restauration apprise ne se découpe pas」(학습 복원은 나누지 않습니다).

### 3.6 Auto

1. **Analyse.** Si le grand côté dépasse 1024, l'image est réduite de moitié par moyennes 2×2, puis par moyenne de boîte d'un facteur entier jusqu'à 512 ou moins ; 27 caractéristiques sont mesurées sur cette image d'analyse : tenseur de structure (proportion de texture, contours alignés sur les axes), contours forts et lignes de contour, période des lignes de texte, longues lignes droites, composition des couleurs et de la luminosité, résidu de planéité des blocs 8×8 sur un fragment à la résolution d'origine, grille d'agrandissement au plus proche voisin, nombre de couleurs de l'original, trames, etc.
2. **Classification.** Une régression logistique multinomiale choisit l'une des classes : photo, illustration, peinture, bande dessinée, dessin au trait, document, UI, logo, pixel art. Le pixel art n'est pas décidé par une probabilité mais par la structure (grille au plus proche voisin d'un facteur entier, ou petite palette à 1×). Les éléments qui ont fait pencher la décision (contribution de chaque caractéristique à l'écart de logit entre la 1re et la 2e classe) sont indiqués à l'écran.
3. **Classes fines et familles.** Un classifieur fin à 12 classes est appliqué une fois de plus aux mêmes 27 caractéristiques (`autoFine`, `AUTO_FINE`, [4.26](#426-classifieur-fin-à-12-classes-et-par-familles)). Les probabilités fines sont additionnées pour donner l'une des quatre familles de poids (images naturelles · graphiques vectoriels · texte et écrans · bande dessinée). La décision à 9 classes reste celle du classifieur de l'étape 2 ([9.14](#914-classifieur-fin-et-par-familles)). La famille ne sert qu'au choix des poids de la restauration apprise (étape 7) et à la configuration de perception (étape 8) ; si la confiance de la famille est inférieure à 0,7 (`AUTO_ROUTE_MIN`), les poids généraux et la configuration d'ensemble (all) sont utilisés. La note l'indique par 「Classe fine : …」(세부: …) et 「Famille : … %」(묶음: … %).
4. **Préréglage et ajustements mesurés.** En partant du préréglage adapté au type, le nombre d'itérations et le σ de la déconvolution, la restauration JPEG, l'atténuation des blocs, etc., sont ajustés selon le bruit (médiane du laplacien sur les zones plates), la largeur des contours, le contraste de la grille de 8 px et la qualité JPEG.
5. **Valeurs de la recherche de restauration poussée.** Si le type et le facteur satisfont les conditions de validation, les réglages trouvés par la recherche sont utilisés tels quels (`AUTO_BIG`). Pour les photos, dessins au trait, UI et peintures, à partir de 2× ; pour les documents, à partir de 4×. Pour les logos et bandes dessinées, à partir de 2× et uniquement s'il s'agit d'un fichier JPEG, car ils n'ont pas passé la validation sur des entrées propres ([9.4](#94-recherche-de-restauration-poussée)). Les illustrations ne les utilisent pas.
6. **Mesures par image.** Quand les valeurs de recherche ne sont pas utilisées, pour les images dessinées (hors photos et pixel art), l'intensité du lissage directionnel est choisie en la mesurant sur l'image (`autoAA`), puis toutes les méthodes d'agrandissement par étapes sont mesurées et la meilleure est retenue (`autoStage`).
7. **Adoption de la restauration apprise.** Elle n'est examinée que si les facteurs horizontal et vertical valent l'un de 2·3·4·6·8× et si le fichier est un JPEG ou un format sans perte (PNG, BMP, GIF). La case type + facteur + entrée (image propre c, fichier JPEG q) doit figurer dans la table d'adoption (`AUTO_CNN`). La table contient les 69 cases qui, sur les fragments de validation du banc d'essai sur images réelles, ont passé la règle d'adoption face à l'Auto précédent ([4.27](#427-adoption-de-la-restauration-apprise-par-auto-et-configuration-de-perception)). Pour un fichier JPEG, le passage à la restauration apprise se fait directement, d'après la table. Cette décision est prise avant l'étape 6, et si le passage a lieu, les mesures de l'étape 6 sont sautées. Pour une image propre, une comparaison de plus est faite, sur l'image, avec les réglages fixés jusqu'à l'étape 6 : le centre est réduit du facteur puis restauré, et le passage n'a lieu que si le PSNR est plus élevé. Elle n'est pas utilisée pour les WebP, AVIF et HEIC compressés avec perte. Les poids sont prévus pour être choisis selon la famille de l'étape 3, mais la v1.4.0 n'embarque que quatre jeux de poids généraux ; ce sont donc toujours les poids généraux. En cas de passage, 「Choix final : restauration apprise (…)」 s'ajoute à la fin de la note, et si, après mesure, elle n'est pas retenue, la raison est indiquée (「Restauration apprise non utilisée : mesurée sur cette image, elle n'est pas meilleure (… dB)」(학습 복원은 이 그림에서 재 보니 더 낫지 않아 쓰지 않음(… dB))).
8. **Configuration de perception.** Uniquement quand l'objectif est 「Perception」 et que la restauration apprise a été retenue à l'étape 7, l'intensité de perception est réglée sur la valeur choisie par le jury de perception (`AUTO_POP`, `applyAutoPop`). C'est 0 % (rien n'est ajouté) pour les images naturelles · graphiques vectoriels · texte et écrans, et 50 % pour la bande dessinée. Si la confiance de la famille est inférieure à 0,7, c'est le 0 % de l'ensemble (all) ([9.15](#915-jury-de-perception)). 「Perception : configuration choisie par le jury (…)」(체감: 심사에서 뽑힌 셋업(…)) s'ajoute à la fin de la note. Si le passage à la restauration apprise n'a pas eu lieu, l'intensité reste telle quelle.

Avant l'analyse, il y a une étape 0. Si le facteur est fixé et supérieur à 1×, on mesure d'abord si l'image est une source floue (`autoSoft`, [3.11](#311-restauration-des-sources-floues)). Si elle est jugée floue à 2× horizontal et vertical, la restauration par réduction à ⅔ ou ½ est activée, le préréglage est fixé sur 「Restauration apprise · petit réseau de neurones」, et les étapes 5 à 7 sont sautées (seule a été validée la configuration qui va de l'image réduite à la cible en un seul passage du réseau). L'analyse des étapes 1 à 3 se fait sur l'image réduite, et si l'image réduite est classée en pixel art, la restauration n'est pas activée. La configuration de perception de l'étape 8 s'applique comme d'habitude. 「Auto」 fixe toujours cette case à nouveau : même une valeur activée à la main est remplacée, quand on appuie sur 「Auto」, par la valeur mesurée sur cette image.

Les requêtes automatiques sont numérotées, de sorte qu'une mesure antérieure terminée en retard ne s'applique pas à une image nouvellement ouverte. Si vous changez le facteur après 「Auto」, un message vous invite à cliquer de nouveau. Ce que 「Auto」 ne modifie pas : l'objectif (「Précision」 · 「Perception」), la restauration de texture, le traitement des couleurs, 「Calculer en lumière linéaire」 et la moyenne des orientations de la restauration apprise. Il ne modifie pas non plus l'intensité de perception, sauf dans le cas de l'étape 8.

### 3.7 Facteur automatique

Le plus grand facteur entre 3 et 8× dont le rendu est **garanti** est choisi. Appuyer sur 「Auto」 dans la ligne du facteur déplace aussitôt le facteur vers le plus grand garanti avec les réglages actuels. Garanti signifie que la mémoire maximale sur l'ensemble du traitement reste sous 80 % du budget mémoire, que la marge restante dépasse le cache minimal et que le résultat respecte la limite d'enregistrement. Sont aussi comptés le PNG compressé qui s'accumule en mémoire pendant l'enregistrement (taux de compression maximal mesuré sur 47 images du jeu de données, plus une marge de 10 %) et les originaux préparés des images précédentes restés dans le cache. Comme les réglages choisis par 「Auto」 (préréglage, valeurs de la recherche de restauration poussée, agrandissement par étapes) diffèrent selon le facteur, le budget diffère aussi ; 「Auto」 applique donc réellement, en partant des grands facteurs, les réglages de chaque facteur et choisit le premier facteur garanti. Lorsque l'agrandissement par étapes est déterminé par mesure sur la photo, seules les méthodes qui restent dans la garantie sont retenues. Une fois le choix fait, la limite du cache de tuiles est effectivement abaissée à cette valeur. Si même 3× n'est pas garanti, on se replie sur le plus grand facteur garanti inférieur. Pour un fichier JPEG, la restauration apprise est utilisée sans mesure si la case est retenue ([3.6](#36-auto)) ; aussi, même si les réglages du moteur à ce facteur ne sont pas garantis, on recalcule avec le budget des réglages de la restauration apprise, et si le rendu est alors garanti, ce facteur est choisi (`cnnCellFor`·`cnnSetFor`). Pour une image propre, le facteur est choisi avec le budget des réglages du moteur, puis la restauration apprise est mesurée et adoptée le cas échéant (limite connue, [11. Limites](#11-limites)). Dans les deux cas, si la restauration apprise n'est pas garantie à ce facteur, elle n'est pas utilisée et la note indique 「Restauration apprise non utilisée : rendu non garanti à ce facteur」(학습 복원은 이 배율에서 렌더링이 보장되지 않아 쓰지 않음). Les termes de budget de la restauration apprise (par worker, 400 octets par pixel du fragment d'original fourni au réseau, 610 octets avec la moyenne des orientations) figurent en [4.16](#416-budget-de-rendu).

### 3.8 Enregistrement

Si le navigateur prend en charge `CompressionStream('deflate')`, chaque ligne de tuiles (bande de 128 lignes en 16 bits) est compressée et les fragments PNG sont assemblés à la suite. En 8 bits, les tuiles en cache sont réutilisées ; en 16 bits, chaque bande est recalculée. Aucun grand canevas contenant tout le résultat n'est créé, mais les fragments compressés sont accumulés en mémoire jusqu'à la fin de l'enregistrement, puis exportés en un seul fichier. Le fichier contient un chunk d'espace colorimétrique et un chunk iTXt `Software` (UTF-8) indiquant le noyau et le facteur. Le chunk d'espace colorimétrique est normalement sRGB ; pour les images lues en P3, c'est un cICP (primaires 12 = Display P3, transfert 13 = courbe sRGB) accompagné d'un profil ICC Display P3 de même signification (iCCP). Les programmes qui lisent cICP l'utilisent, les autres utilisent l'ICC. Les navigateurs sans compression en flux ne peuvent enregistrer qu'en 8 bits : le résultat est rassemblé sur un seul canevas et enregistré avec l'encodeur du navigateur, et si la limite du canevas est dépassée, la limite réelle de l'appareil est mémorisée. Sur ces navigateurs, choisir l'enregistrement 16 bits fait échouer l'enregistrement.

### 3.9 Traitement des couleurs

Le traitement des couleurs est une fonction séparée de l'agrandissement, avec une valeur par défaut de 0. 「Couleurs auto」(색 자동) estime la couleur de l'éclairage par trois méthodes (moyenne, contours, zones claires) et fixe l'intensité de la balance des blancs à hauteur de ce que les trois admettent. Une véritable dominante d'éclairage teinte jusqu'aux zones claires, et les trois estimations grandissent ensemble, alors qu'une couleur propre au sujet, comme un chat roux ou un coucher de soleil, n'attire que la moyenne. Les couleurs des illustrations, peintures, UI, logos et pixel art sont considérées comme voulues et ne sont pas corrigées. La luminosité globale est conservée et les gains par canal sont limités à 0,55–1,8.

### 3.10 Restauration apprise

Si le noyau 「Restauration apprise · petit réseau de neurones (base 2·3·4×)」 est choisi ou si 「Auto」 l'adopte ([3.6](#36-auto)), le résultat d'un petit réseau convolutif prend la place de l'interpolation. La structure du réseau, les formules et les raisons de la conception se trouvent en [4.22](#422-restauration-apprise-petit-réseau-convolutif)–[4.25](#425-effacement-de-la-grille-de-cellules) ; ici, le chemin d'exécution est décrit dans l'ordre. À 1×, il n'y a pas d'agrandissement, donc le réseau n'est pas utilisé.

1. **Chargement des poids.** Les poids se trouvent en base64 dans le bloc CNN-MODELS à la fin de `upscaler.html` (`CNN_MODELS`). La v1.4.0 embarque quatre jeux de poids généraux. `g2c`·`g2q` sont des réseaux 2×, `g4c`·`g4q` des réseaux 4× ; c désigne les poids pour images propres, q ceux pour JPEG. Ils sont décodés une fois à la première utilisation, enregistrés dans le moteur du thread principal et envoyés à chaque worker par message (`cnnSetModel`). Rien n'est contacté pendant l'exécution.
2. **Noyau de convolution.** Les convolutions sont calculées par un noyau WebAssembly SIMD (`CNN_WASM`, lui aussi en base64 dans le fichier). Dans les navigateurs où WebAssembly SIMD n'est pas disponible, on se replie sur la version JS, qui suit le même ordre de calcul. C'est seulement plus lent, le résultat est identique au bit près ([8. Optimisation](#8-optimisation)), et la note sous le noyau le signale.
3. **Choix du modèle** (`cnnKeyFor`). Il se fait dans l'ordre : l'entrée (q pour un fichier JPEG, c sinon), le facteur (le plus petit réseau au moins égal aux facteurs horizontal et vertical ; au-delà de 4, le réseau 4×), la famille de poids (les poids généraux si les poids spécialisés de cette famille ne sont pas embarqués). La liste de choix (「Modèle de restauration apprise」) ne montre que ce qui est embarqué ; en v1.4.0, il n'y a donc que 「Général (toutes les images)」.
4. **Entrée.** Le fragment d'original reçu par la tuile est converti en valeurs sRGB et fourni au réseau. Pour les poids JPEG, la qualité estimée d'après l'en-tête du fichier ([3.2](#32-chargement)) est fournie en plus comme quatrième canal (plan de qualité). Si, faute de poids pour images propres embarqués, une image non JPEG devait recevoir les poids JPEG, la qualité la plus élevée (98) serait fournie. Avec les quatre jeux embarqués en v1.4.0, ce cas ne se produit pas.
5. **Tuiles.** Aux bords de l'image, les pixels du bord sont prolongés, et un pourtour égal au champ récepteur est ajouté pour effectuer des convolutions sans remplissage. Un pixel du résultat n'est déterminé que par le voisinage de 15×15 pixels de l'original en coordonnées absolues ; quel que soit le découpage en tuiles, un même pixel a donc la même valeur et la jointure entre tuiles vaut 0 ([9.1](#91-invariants)).
6. **Alpha.** En présence d'alpha, la couleur prémultipliée est ramenée à la couleur droite (non prémultipliée), et les trois canaux de couleur et l'alpha sont fournis séparément au réseau (`straightPlanes`). La couleur sortie du réseau est de nouveau multipliée par l'alpha avant d'être transmise aux étapes suivantes.
7. **Trois opérations après le réseau.** Dans l'ordre : moyenne des orientations, alignement des gris, effacement de la grille de cellules. La moyenne des orientations remet en place puis moyenne les sorties de 4 ou 8 orientations de l'entrée, obtenues par retournement et transposition ([4.23](#423-moyenne-des-orientations)). La valeur par défaut est 8 orientations, et le temps est proportionnel au nombre d'orientations. L'alignement des gris ramène à une seule valeur les trois canaux des cellules dont le champ récepteur est entièrement gris (R = G = B) ([4.24](#424-alignement-des-gris)). L'effacement de la grille de cellules ne s'applique que lorsque l'objectif est 「Perception」 et que l'intensité de perception est supérieure à 0 % ([4.25](#425-effacement-de-la-grille-de-cellules)). Le résultat est ensuite écrêté à [0, 1] et ramené aux valeurs de l'espace de travail (lumière linéaire).
8. **Autres facteurs.** Si le facteur du réseau est égal à la cible, le résultat est utilisé tel quel. Si la cible est plus petite (3×, 1,25×·1,5×, facteurs de surface), le résultat est produit avec le réseau plus grand puis réduit par moyenne de surface dans l'espace de travail (lumière linéaire). 3× est le résultat du réseau 4× réduit. Si la cible dépasse 4 (6·8·12×), le résultat 4× est agrandi pour le reste avec Catmull-Rom.
9. **Étapes suivantes.** Les étapes 2 et suivantes du calcul des tuiles s'appliquent au résultat du réseau selon les réglages ([3.4](#34-calcul-des-tuiles-rendertile)). Les corrections de la préparation de l'original (nettoyage du bruit, déconvolution, restauration DCT fine), si elles sont activées, s'appliquent avant l'entrée dans le réseau. Le réseau ayant appris sur des entrées non retouchées, le préréglage 「Restauration apprise · petit réseau de neurones」 désactive toutes les corrections, avant comme après. Elle ne s'utilise pas avec l'agrandissement par étapes ([3.5](#35-agrandissement-par-étapes)).

### 3.11 Restauration des sources floues

Il y a deux réglages : 「Taille de réduction préalable」(먼저 줄일 크기 ; `soft` : désactivé · 「Sans réduction」(줄이지 않음) · ⅔ · ½ · ⅓ · ¼) et 「Poids à la restauration」(되살릴 때 가중치 ; `softW` : 「Pour image propre」(깨끗한 그림용) · 「Pour flou·JPEG」(흐림·JPEG용)). Le degré de flou étant une propriété de l'image, il est fixé **image par image**. Quand on passe à une autre image, ses valeurs reviennent ; les préréglages ne les modifient pas ; elles ne sont pas enregistrées dans le navigateur (à la prochaine ouverture, c'est désactivé). Elles ne servent pas avec les noyaux plus proche voisin et pixel art. Le principe est en [2.11](#211-le-point-de-départ-nest-pas-le-nombre-de-pixels-mais-ce-que-limage-contient), les formules et la règle de détection en [4.28](#428-détection-des-sources-floues-et-restauration).

1. **Réduction** (`softShrink`). Elle a lieu dans la préparation de l'original, après le traitement des couleurs, la restauration DCT fine et l'atténuation des blocs JPEG (ces trois étapes ont besoin de la grille de pixels d'origine), et avant le nettoyage du bruit et la déconvolution. Dans l'espace de travail, l'image est réduite à $`1/r`$ par moyenne de surface ($`r`$ = 1,5 · 2 · 3 · 4). Le pixel réduit $`x`$ correspond à l'intervalle $`[xr, (x+1)r)`$ de l'original. Si la taille de l'original n'est pas divisible par $`r`$, le dernier pixel est prolongé pour compléter. En présence d'alpha, la couleur est réduite en restant prémultipliée. Si le petit côté de l'image réduite devient inférieur à 16 pixels, la réduction est sautée.
2. **En une fois** (`softOne`). Si le noyau est la restauration apprise et que le facteur horizontal et vertical × $`r`$ vaut au plus 4, l'image réduite joue directement le rôle d'original. Le réseau va de l'image réduite à la taille cible en une fois (réduite de ½ pour un 2×, un seul passage du réseau 4×). Il n'y a pas d'agrandissement par étapes, et le calcul des tuiles prend l'image réduite pour original, comme d'habitude.
3. **Restaurer puis agrandir** (`softRestore`). Dans les autres cas, l'image réduite est restaurée par restauration apprise jusqu'à la taille d'origine pour former un « original net ». Elle est découpée en tuiles de 240 pixels confiées aux workers, et seul le réseau intervient alors (ni cohérence, ni plage par cellule, ni accentuation, ni perception, ni texture). La suite est habituelle : l'image restaurée est agrandie avec les réglages actuels (noyau, agrandissement par étapes, corrections).
4. **Poids.** 「Pour image propre」 convient aux images qui redeviennent nettes une fois réduites. 「Pour flou·JPEG」 convient aux images qui restent floues même réduites (il retire le flou restant). L'entrée de qualité de 「Pour flou·JPEG」 est la qualité du fichier si c'est un JPEG, sinon la qualité la plus élevée (98).
5. **Sans réduction.** On ne réduit pas, et la restauration apprise emploie les poids pour flou·JPEG avec une qualité de 98. C'est prévu pour les images qui contiennent autant d'information que de pixels mais qui sont simplement devenues floues. Cette valeur n'est prise en compte que si le noyau est la restauration apprise et le facteur supérieur à 1×. Un fichier JPEG emploie déjà ces poids par nature, donc c'est équivalent à désactivé.
6. **Cache et mémoire.** `soft` et `softW` entrent dans la clé de l'original préparé. Les mesures (voyant de l'agrandissement par étapes, mesures par image de 「Auto」) se font sur l'image réduite ; celle-ci est conservée sur un canevas 8 bits, jusqu'à 3 récentes (`SOFT_ITEMS`), et jetée avec l'image quand on la ferme. Ces canevas entrent dans l'affichage de la mémoire et dans le budget du facteur automatique ([4.16](#416-budget-de-rendu)).
7. **1×.** Le résultat est l'image réduite puis restaurée à sa taille d'origine (chemin « restaurer puis agrandir »). Comme les pixels de l'original sont conservés tels quels, la vue 「Part retirée」(제거분) et les statistiques de variation fonctionnent comme d'habitude. 「Sans réduction」 ne fait rien à 1×.
8. **「Auto」.** `autoSoft` mesure l'image (`softMeasure`) et décide avec la table de règles (`softDecide`). Il n'active que ⅔ et ½, et seulement à 2× horizontal et vertical. Aux autres facteurs, il n'active rien et écrit seulement 「Source apparemment floue」(무른 원본으로 보임) dans le message. Si l'on choisit un préréglage ou passe à une autre image pendant la mesure, elle s'arrête, et les valeurs fixées à la main restent telles quelles. Si l'on change le facteur pendant la mesure, la décision se prend avec le nouveau facteur.

Pour la restauration après réduction, même si le noyau n'est pas la restauration apprise, les champs 「Modèle de restauration apprise」 et 「Moyenne des orientations」 sont affichés et leurs valeurs servent à la restauration.

---

## 4. Algorithmes et formules

Dans ce qui suit, $`I`$ désigne l'original (lumière linéaire, prémultiplié), $`U`$ le résultat, et $`s_x, s_y`$ les facteurs horizontal et vertical.

### 4.1 Espace colorimétrique

```math
\mathrm{lin}(u) =
\begin{cases}
u / 12.92 & u \le 0.04045 \\[2pt]
\left(\dfrac{u + 0.055}{1.055}\right)^{2.4} & \text{sinon}
\end{cases}
\qquad
\mathrm{srgb}(v) =
\begin{cases}
12.92\,v & v \le 0.0031308 \\[2pt]
1.055\,v^{1/2.4} - 0.055 & \text{sinon}
\end{cases}
```

La conversion 8 bits → lumière linéaire utilise une table de 256 entrées, et la conversion lumière linéaire → 8 bits une table de 8 192 entrées (erreur de quantification inférieure à un niveau). L'encodeur 16 bits construit sa table sur l'axe $`\sqrt{v}`$, ce qui le maintient à moins d'un niveau même dans la zone abrupte proche du noir. Les 256 niveaux 8 bits convertis en lumière linéaire puis reconvertis restent tous identiques ([9.1](#91-invariants)).

En présence d'alpha, le calcul se fait sur les valeurs prémultipliées $`(\alpha R, \alpha G, \alpha B, \alpha)`$, et juste avant l'encodage on divise par $`\alpha`$ si $`\alpha > 10^{-7}`$.

### 4.2 Noyaux de reconstruction

Ils sont appliqués de façon séparable (horizontal → vertical), en alignant les centres des pixels ($`u = (X + 0.5)/s - 0.5`$). En réduction, le noyau est étiré du facteur pour éviter le repliement.

```math
L_a(x) = \mathrm{sinc}(x)\,\mathrm{sinc}(x/a)\ \ (|x| < a),\qquad
k_{B,C}(x) = \tfrac16
\begin{cases}
(12 - 9B - 6C)|x|^3 + (-18 + 12B + 6C)|x|^2 + (6 - 2B) & |x| < 1 \\
(-B - 6C)|x|^3 + (6B + 30C)|x|^2 + (-12B - 48C)|x| + (8B + 24C) & 1 \le |x| < 2
\end{cases}
```

Lanczos-3 et 4 correspondent à $`a = 3, 4`$, Catmull-Rom à $`(B, C) = (0, 0.5)`$ et Mitchell–Netravali à $`(1/3, 1/3)`$. Le plus proche voisin reproduit l'original tel quel pour les facteurs entiers ; réduit de nouveau, il redonne l'original au bit près. Parmi les choix de noyau, DCCI ([4.3](#43-dcci-adaptative-aux-contours)), la restauration des contours du pixel art ([4.13](#413-restauration-des-contours-du-pixel-art)) et la restauration apprise ([4.22](#422-restauration-apprise-petit-réseau-convolutif)) ne sont pas des noyaux séparables et sont donc décrits à part.

### 4.3 DCCI adaptative aux contours

Sur la base de l'interpolation par convolution cubique directionnelle de Zhou et al. (2012), l'image est agrandie de 2× par étape (alignement des coins : sortie $`(2i, 2j)`$ = entrée $`(i, j)`$).

**Étape 1 : centre des cellules 2×2.** On mesure la variation selon les deux directions diagonales dans un voisinage 4×4. $`G`$ est le plan guide (luminance gamma 0–255) et $`n_{\mathrm{off}}`$ le plancher de bruit.

```math
d_1 = \sum_{(p,q) \in \nearrow} |G_p - G_q| + n_{\mathrm{off}},\qquad
d_2 = \sum_{(p,q) \in \searrow} |G_p - G_q| + n_{\mathrm{off}}
```

Chaque somme porte sur les 9 paires voisines dans la direction diagonale correspondante. Les poids sont les suivants ($`T = 1.15`$).

```math
(w_a, w_b) =
\begin{cases}
(0, 1) & 1 + d_1 > T(1 + d_2) \\
(1, 0) & 1 + d_2 > T(1 + d_1) \\
\left(\dfrac{a}{a+b}, \dfrac{b}{a+b}\right),\ a = \dfrac{1}{1 + d_1^{5}},\ b = \dfrac{1}{1 + d_2^{5}} & \text{sinon}
\end{cases}
```

Si la variation selon $`\nearrow`$ est forte, le contour s'étend dans la direction $`\searrow`$, et l'interpolation se fait donc dans cette direction. La valeur dans chaque direction est donnée par les coefficients de convolution cubique $`(-1, 9, 9, -1)/16`$.

```math
p_a = \tfrac{1}{16}\big(9(f_{12} + f_{21}) - (f_{03} + f_{30})\big),\quad
p_b = \tfrac{1}{16}\big(9(f_{11} + f_{22}) - (f_{00} + f_{33})\big),\quad
v = \mathrm{clip}\big(w_a p_a + w_b p_b,\ \min_4 f,\ \max_4 f\big)
```

Le `clip` final est un ajout absent de l'article original. Il empêche la nouvelle valeur de sortir de la plage des 4 voisins les plus proches, si bien que ni ringing ni halo n'apparaissent dès cette étape.

**Étape 2 : pixels entre les lignes et les colonnes.** La même procédure est appliquée dans les directions horizontale et verticale sur la grille tournée de 45°. Les bords sont repliés par réflexion miroir pour préserver la parité.

**Nombre d'étapes.** Une table mesurée et figée pour chaque facteur (`EDI_PLAN`) est utilisée. Jusqu'à 2×, une étape sur une grille 2× ; au-delà, l'image est agrandie jusqu'à une grille 4× (deux étapes), puis Catmull-Rom ajuste au facteur exact ([8. Optimisation](#8-optimisation)).

### 4.4 Contrainte de plage par cellule

L'échantillon de sortie $`U(X, Y)`$ est écrêté à la plage, par canal, de la cellule de l'original $`(i..i{+}1,\ j..j{+}1)`$ à laquelle il appartient.

```math
U(X, Y) \leftarrow \mathrm{clip}\Big(U(X, Y),\ \min_{(p,q) \in \mathrm{cell}} I_{p,q},\ \max_{(p,q) \in \mathrm{cell}} I_{p,q}\Big)
```

L'agrandissement au plus proche voisin reste toujours dans cette plage ; une solution existe donc. Les minima et maxima par cellule ne sont construits qu'une fois par plan de canal (cache `cellRange`).

### 4.5 Correction de cohérence avec l'original

Si $`D`$ désigne l'opération qui réduit le résultat par moyenne de surface, l'objectif est $`D(U) = I`$. À l'estimation initiale $`U_0`$, on ajoute des coefficients $`c`$ à la résolution d'origine, déployés par l'interpolation bilinéaire $`P`$.

```math
U = U_0 + P(c),\qquad D(U_0 + P c) = I \;\Longrightarrow\; K c = I - D(U_0),\quad K = D P
```

Comme $`D`$ et $`P`$ sont tous deux séparables par axe, $`K = K_x \otimes K_y`$, et le $`K`$ de chaque axe est une matrice tridiagonale. $`c`$ est donc résolu exactement à la résolution d'origine par l'algorithme de Thomas. Les coefficients de chaque axe sont construits à partir de l'empreinte des pixels de sortie dans l'original (recouvrements fractionnaires compris). L'atténuation de l'inverse étant d'environ 0,17 par pixel, l'influence au-delà de 7 pixels est inférieure à $`0.17^7 \approx 4 \times 10^{-6}`$. Résoudre chaque tuile avec une marge de 7 pixels revient donc à tout résoudre d'un coup.

### 4.6 Projections alternées

La condition de cohérence $`\{U : D U = I\}`$ est un ensemble affine, et la plage par cellule $`\{U : m \le U \le M\}`$ un ensemble boîte. Tous deux étant convexes, des projections alternées se rapprochent de leur intersection.

```math
U^{(k+1)} = \Pi_{\mathrm{box}}\Big(\Pi_{\mathrm{affine}}\big(U^{(k)}\big)\Big),\qquad k = 0, 1
```

Upscaly projette deux fois (une seule correction de cohérence si la plage par cellule est désactivée). La projection de cohérence n'est pas une projection orthogonale stricte mais une correction selon la direction de $`P`$, et comme la dernière projection est celle de la plage par cellule, la promesse « aucun nouvel extremum » est toujours tenue.

### 4.7 Déconvolution de Richardson–Lucy

Le flou est modélisé par une gaussienne $`h`$ d'écart type $`\sigma`$, et l'estimation $`e`$ est mise à jour de façon multiplicative à partir de l'observation $`o`$.

```math
e^{(t+1)} = e^{(t)} \cdot \left( h \ast \mathrm{clip}\!\left(\frac{o}{h \ast e^{(t)}}\right) \right)
```

Le rapport est écrêté pour éviter la divergence. Comme la mise à jour multiplicative préserve les multiples constants, appliquer le même nombre d'itérations à la couleur prémultipliée et à l'alpha conserve le rapport couleur/alpha dans une même zone de couleur.

### 4.8 Nettoyage du bruit (filtre bilatéral)

Il est appliqué séparément en horizontal et en vertical, et les poids d'écart de luminosité sont tabulés sur 1 025 entrées pour éviter les appels à la fonction exponentielle.

```math
\hat I_p = \frac{\sum_q w_s(\|p - q\|)\, w_r(|G_p - G_q|)\, I_q}{\sum_q w_s(\|p - q\|)\, w_r(|G_p - G_q|)}
```

$`G`$ est une luminosité approchée en gamma. Le plan alpha est moyenné avec les mêmes poids.

### 4.9 Restauration DCT fine

**Modèle de bruit.** Pour chaque canal (Y, Cb, Cr), le bruit est représenté par une variance $`S_c[k]`$ par fréquence DCT 8×8 et un gain $`g_c(I)`$ par plage de luminosité.

1. Des blocs à faible énergie haute fréquence ($`u + v \ge 6`$) sont sélectionnés de manière itérative, et la moyenne par fréquence donne la forme du spectre. L'énergie de la texture se concentre dans les basses fréquences ; seules les hautes fréquences servent donc à la sélection et au gain.
2. La luminance est plafonnée par un plancher de bruit PCA : la moyenne des 3 plus petites valeurs propres de la covariance à 63 dimensions des blocs faiblement texturés. La texture ne s'étale que dans quelques directions alors que le bruit s'étale dans les 63, ce qui évite de prendre la texture pour du bruit et de l'effacer. La finitude du nombre d'échantillons est corrigée par la borne inférieure de Marchenko–Pastur $`\gamma = \sqrt{n / n_{\mathrm{sel}}}`$.
3. En cas d'incertitude, l'estimation est biaisée vers le bas (côté qui préserve les détails). Une image propre où ne reste que le bruit de quantification 8 bits ($`1/12`$) est considérée comme pratiquement nulle.

**Débruitage.** C'est une structure en deux étapes sur une DCT 8×8 glissante, soit BM3D sans l'appariement de blocs. À partir de la luminosité moyenne du bloc $`\bar I`$, la variance du bruit par coefficient est posée à $`\sigma_k^2 = S[k]\, g(\bar I)\, \lambda^2`$ ($`\lambda`$ étant l'intensité). $`F_k`$ est le coefficient du bloc d'entrée, $`B_k`$ le coefficient du même bloc dans l'image résultat de l'étape 1.

```math
\text{Étape 1 : } \hat F_k = F_k \cdot \mathbf{1}\big[\,F_k^2 \ge \tau^2 \sigma_k^2\,\big],\qquad
\text{Étape 2 : } \tilde F_k = F_k \cdot W_k,\quad W_k = \frac{B_k^2}{B_k^2 + \sigma_k^2}
```

Les blocs qui se recouvrent sont combinés avec une fenêtre de Kaiser ($`\beta = 2`$) et, comme dans BM3D, avec un poids par bloc de $`1/(1 + n_{\mathrm{nz}})`$ à l'étape 1 et de $`1/\sum_k W_k^2 \sigma_k^2`$ à l'étape 2 ($`n_{\mathrm{nz}}`$ étant le nombre de coefficients restants). La grille des blocs est fixée en coordonnées globales, d'où l'absence de jointures entre tuiles.

**Projection sur les intervalles de quantification JPEG (QCS).** Pour un JPEG, la variance du bruit de quantification est ajoutée au modèle de bruit à l'aide de la table de quantification $`q_k`$ du fichier, et les coefficients DCT de la luminance sont ramenés dans l'intervalle autour de la valeur quantifiée observée. Les données entropiques n'étant pas décodées, les coefficients observés sont obtenus en arrondissant, selon la table de quantification, les valeurs $`G_k`$ de la DCT de l'image décodée alignée sur la grille 8×8 du fichier.

```math
c_k = q_k \cdot \mathrm{round}\!\left(\frac{G_k - \ell_k}{q_k}\right) + \ell_k,\qquad
F_k \leftarrow \mathrm{clip}\big(F_k,\ c_k - \Delta_k,\ c_k + \Delta_k\big),\qquad
\Delta_k = \tfrac12 \rho_k q_k + \delta_k
```

$`\ell_k`$ est le décalage de niveau de 128, présent seulement sur le DC. Pour les coefficients AC enregistrés avec une valeur non nulle, hors fréquences les plus basses ($`u + v \ge 2`$, la vraie texture laissée par l'encodeur), l'intervalle est resserré avec $`\rho_k = \rho`$ (0,5 par défaut) pour préserver l'intensité de la texture ; pour les coefficients nuls, le DC et les fréquences les plus basses (à l'origine des blocs et du ringing), on utilise tout l'intervalle avec $`\rho_k = 1`$ pour effacer les artefacts. $`\delta_k = 2.5\sigma_k`$ (AC seulement) laisse la marge d'effacer le bruit lorsqu'une image bruitée a été compressée. (Débruitage → projection) est répété deux fois, la seconde avec une variance de bruit de quantification réduite de moitié.

**Couleur.** Les plans de couleur sont nettoyés de la même manière, puis les frontières de couleur étalées par un sous-échantillonnage chromatique comme le 4:2:0 sont alignées, par un filtre guidé, sur les contours de la luminance restaurée (localement, couleur $`= a \cdot`$ luminance $`+ b`$).

**Récupération des détails.** Hors JPEG, lorsque l'énergie locale $`v`$ de ce qui a été retiré dépasse la quantité $`\tau \sigma^2`$ expliquée par le modèle de bruit, la fraction excédentaire est restituée.

```math
\hat I \leftarrow \hat I + \mu \left(1 - \frac{\tau \sigma^2}{v}\right)(I - \hat I)\qquad (v > \tau \sigma^2)
```

### 4.10 Masque flou (suppression des halos)

Après avoir calculé le détail $`d = I - G_\sigma \ast I`$ et l'amplitude locale $`A = G_{2\sigma} \ast |d|`$, on procède dans l'ordre suivant.

```math
d \leftarrow d \cdot \frac{d^2}{d^2 + t^2}\ \ (\text{protection des aplats}),\qquad
d \leftarrow a\, d,\qquad
d \leftarrow \frac{d}{1 + |d| / (o A + 10^{-4})}\ \ (\text{tolérance de halo})
```

$`a`$ est l'intensité, $`t`$ la protection des aplats et $`o`$ la tolérance de halo. La dernière formule est un limiteur à coude doux : sur les grands contours, le dépassement ne peut excéder $`o`$ fois l'amplitude locale. Un rayon de 0 est fixé automatiquement selon le facteur.

### 4.11 Lissage directionnel (suppression du crénelage)

Le tenseur de structure $`J = G \ast (\nabla Y \nabla Y^{\top})`$ est calculé sur l'original ; le vecteur propre de la petite valeur propre donne la direction tangente $`\mathbf t`$, et la grande valeur propre $`\lambda_1`$ fixe l'intensité $`w = \min(1, \lambda_1 / 0.0016)`$. Sur l'image agrandie, la moyenne se fait uniquement dans la direction tangente.

```math
\bar U = 0.34\,U(\mathbf x) + 0.22\,\big(U(\mathbf x + \ell \mathbf t) + U(\mathbf x - \ell \mathbf t)\big) + 0.11\,\big(U(\mathbf x + 2\ell \mathbf t) + U(\mathbf x - 2\ell \mathbf t)\big),\qquad
U \leftarrow U + w\,\kappa\,(\bar U - U)
```

La période des marches étant égale au facteur, le pas $`\ell`$ est fixé à 0,8 fois le facteur (1 à 8). Une seule passe ne suffit pas ; elle est répétée 1 à 4 fois en proportion de l'intensité. À chaque répétition, l'ondulation diminue de façon multiplicative alors que la largeur de transition reste la même. Le champ de directions est calculé en coordonnées globales ; il donne donc les mêmes valeurs aux limites des tuiles.

### 4.12 Retracé des contours (distance signée)

Lorsque les pixels se trouvent sur le segment reliant la couleur sombre et la couleur claire $`(\mathrm{lo}, \mathrm{hi})`$ d'une fenêtre 5×5 de l'original et que la transition se fait sur 1 à 2 pixels, on considère qu'il s'agit d'un contour. L'image agrandie est convertie en position $`t \in [0, 1]`$ sur ce segment, et une rampe d'un pixel de large est redessinée selon la distance signée à l'isoligne 0,5.

```math
t' = \mathrm{clip}\!\left(0.5 + \frac{t - 0.5}{|\nabla t|},\ 0,\ 1\right),\qquad
U \leftarrow U + \gamma\,w_{\mathrm{fit}}\big(\mathrm{lo} + t'(\mathrm{hi} - \mathrm{lo}) - U\big)
```

$`|\nabla t|`$ est la pente par pixel de sortie. Dans le calcul réel, la cible est $`U + (t' - t)(\mathrm{hi} - \mathrm{lo})`$ écrêtée à $`[\mathrm{lo}, \mathrm{hi}]`$, et le poids de mélange $`\gamma\,w_{\mathrm{fit}}`$ est obtenu en déployant de manière bilinéaire un poids construit à la résolution d'origine à partir de l'intensité du retracé et de la qualité d'ajustement (à quel point le 3×3 central s'écarte du segment). Le retracé à l'isoligne de 50 % ne conserve la surface (densité) que pour les traits de plus d'un pixel de large ; les traits fins dont la largeur, mesurée par la densité intégrée en travers du trait, est d'environ un pixel ne sont donc pas touchés, ce qui évite qu'ils ondulent.

### 4.13 Restauration des contours du pixel art

La forme est déterminée par le champ DCCI (les marches à 45° et 2:1 deviennent des lignes droites), et la couleur de chaque sous-échantillon est fixée à celle, parmi les 4 couleurs d'origine de la cellule 2×2 de l'original à laquelle il appartient, qui est la plus proche de la valeur du champ. Pour chaque pixel de sortie, 4×4 sous-échantillons sont moyennés afin de n'anticréneler que les contours ; les nouvelles couleurs n'apparaissent donc qu'aux limites des contours. Si les 4 couleurs de la cellule sont identiques, un chemin rapide la saute.

### 4.14 Consensus de balance des blancs

「Couleurs auto」 exclut de l'image d'analyse (lumière linéaire) les pixels saturés (0,95 ou plus) et presque noirs (0,004 ou moins), et obtient la couleur de l'illuminant par trois estimateurs.

```math
e^{\mathrm{sog}}_c = \Big(\tfrac1n \sum f_c^{6}\Big)^{1/6},\qquad
e^{\mathrm{ge}}_c = \Big(\tfrac1n \sum |\nabla (G \ast f_c)|^{6}\Big)^{1/6},\qquad
e^{\mathrm{wp}}_c = Q_{0.99}(f_c)
```

Ce sont Shades of Gray (moyenne), Gray Edge (contours) et White Patch (zones claires, 99e centile). $`G`$ est un lissage $`[1,4,6,4,1]/16`$. L'intensité $`a`$ est déterminée à partir de l'angle $`\theta`$ que forme chaque estimation avec le neutre $`(1,1,1)`$.

```math
a =
\begin{cases}
0 & \theta_{\min} < 3^\circ \ \text{ou}\ \theta_{\min} > 28^\circ \ \text{ou}\ \theta_{\max} - \theta_{\min} > 10^\circ \\[2pt]
\min\!\big(1,\ \theta_{\min} / \theta_{\mathrm{sog}}\big) \cdot h,\quad h = \begin{cases} \tfrac12 & \theta_{\mathrm{wp}} < 0.8\,\theta_{\mathrm{sog}} \\ 1 & \text{sinon} \end{cases} & \text{sinon}
\end{cases}
```

Les trois conditions correspondent, dans l'ordre, à l'absence de dominante, à une couleur propre à la scène difficilement attribuable à l'éclairage, et à un éclairage mixte. Si les zones claires sont moins teintées que la moyenne, on considère que la couleur du sujet a tiré la moyenne, et seule la moitié est corrigée. L'intensité est arrondie au pas de 0,05. Lors du traitement, les gains par canal sont calculés sur au plus 150 000 pixels, en excluant les pixels semi-transparents (alpha inférieur à 0,5), saturés et presque noirs ; ils sont normalisés pour conserver la luminance globale ($`0.2126R + 0.7152G + 0.0722B`$), mélangés par $`1 + (g - 1)a`$, puis écrêtés à 0,55–1,8.

### 4.15 Classifieur à 9 classes

Une régression logistique multinomiale est appliquée à $`\mathbf z`$, le vecteur de 27 caractéristiques $`\mathbf x`$ standardisé avec la moyenne et l'écart type d'apprentissage.

```math
P(k \mid \mathbf x) = \frac{\exp(\mathbf w_k^{\top} \mathbf z + b_k)}{\sum_j \exp(\mathbf w_j^{\top} \mathbf z + b_j)}
```

Comme le nombre d'exemples diffère selon les classes, des poids d'équilibrage des classes sont utilisés, et l'entropie croisée régularisée L2 a été minimisée par L-BFGS-B. Les caractéristiques influencées par la qualité JPEG (blocs d'une seule couleur, blocs sans bruit, plancher de bruit, blocs lisses) sont multipliées par une confiance de qualité $`r = \mathrm{clip}((q - 50)/40,\ 0.05,\ 1)`$. Les éléments de décision sont les contributions par caractéristique $`z_j (w_{k_1 j} - w_{k_2 j})`$ à l'écart de logit entre la 1re classe $`k_1`$ et la 2e $`k_2`$, par ordre décroissant.

En v1.4.0 aussi, la décision à 9 classes reste celle de ce classifieur. Un classifieur distinct, sur les mêmes 27 caractéristiques, donne les 12 classes fines et la famille de poids, et son résultat ne sert pas à la décision à 9 classes ([4.26](#426-classifieur-fin-à-12-classes-et-par-familles)).

### 4.16 Budget de rendu

Pour un facteur $`L`$, un nombre de pixels de l'original $`n_0`$ et un nombre de pixels du résultat $`N`$, la mémoire maximale de chaque étape est estimée ainsi (en octets).

```math
\begin{aligned}
M_{\mathrm{prep}} &= \max\big(32\,n_0,\ \ 4 c\, n_0 + 32\, n_0 s_k^2\big) && \text{préparation de l'original, étapes intermédiaires} \\
M_{\mathrm{cnn}} &= n_w \left(\frac{T}{\min(L, 4)} + 48\right)^2 \big(400 + 210\,[n_d > 1]\big)\big(1 + 0.25\,[c = 4]\big) && \text{plans de travail de la restauration apprise (0 avec un autre noyau)} \\
M_{\mathrm{fixed}} &= M_{\mathrm{other}} + M_{\mathrm{src}}^{1} + M_{\mathrm{keep}} + n_w (T + 64 + 2t + 2p)^2 \big(48 + 24[t > 0] + [p > 0]\,(32 + 16[c = 4] + 32[\text{restauration apprise}])\big) + M_{\mathrm{cnn}} + 1.5\,W \max(4T, 1024) + 1.1\,\rho\, c\, b\, N && \text{autres originaux et originaux préparés, plans conservés, tuiles des workers, restauration apprise, bandes d'enregistrement, PNG compressé} \\
\text{garanti} &\iff M_{\mathrm{other}} + M_{\mathrm{src}}^{2} + M_{\mathrm{prep}} \le 0.8B \ \wedge\ 0.8B - M_{\mathrm{fixed}} \ge 4 \min\big(N, \max(4 \times 10^6, 2WT)\big)
\end{aligned}
```

$`c`$ est le nombre de canaux, $`s_k`$ le facteur intermédiaire de l'agrandissement par étapes, $`n_w`$ le nombre de workers, $`T`$ la taille des tuiles, $`t`$ la marge de résultat de la restauration de texture (0 si désactivée), $`W`$ la largeur du résultat et $`B`$ le budget mémoire. $`M_{\mathrm{src}}^{2}`$ représente tous les autres originaux préparés restés dans le cache (pendant une nouvelle préparation, les deux restent), et $`M_{\mathrm{src}}^{1}`$ le plus récent d'entre eux (une fois le nouveau ajouté, un seul reste).

Si le noyau est la restauration apprise, les plans de travail du réseau $`M_{\mathrm{cnn}}`$ sont comptés en plus pour chaque worker ([4.22](#422-restauration-apprise-petit-réseau-convolutif)). Le côté du fragment d'original que le réseau voit pour une tuile est pris égal à $`T / \min(L, 4) + 48`$ pixels (48 = 24 pixels de pourtour de chaque côté). Les 400 octets par pixel de l'original correspondent à deux jeux de plans de caractéristiques à 48 canaux (48 × 4 octets × 2) et à la part de l'entrée et du résultat. Avec la moyenne des orientations (nombre d'orientations $`n_d > 1`$, [4.23](#423-moyenne-des-orientations)), l'entrée retournée et le plan d'accumulation s'ajoutent, et l'on compte 610 octets. En présence d'alpha ($`c = 4`$), on compte 1,25 fois plus. Quand la restauration apprise est utilisée en 「Perception」, 32 octets sont ajoutés aux octets par pixel des tuiles des workers, pour les plans en double précision de l'effacement de la grille de cellules ([4.25](#425-effacement-de-la-grille-de-cellules)) (terme $`32[\text{restauration apprise}]`$ de la formule ci-dessus).

$`b`$ est le nombre d'octets par canal (1 en 8 bits, 2 en 16 bits) et $`\rho`$ le taux de compression maximal du PNG enregistré. Il a été mesuré avec l'encodeur de l'application en agrandissant les 47 images de `data/big` à 1,1, 1,25, 1,5, 2, 3 et 4×. À partir de 2×, on mesure à la fois le cas avec préréglage seul et le cas avec en plus les valeurs de la recherche de restauration poussée de 「Auto」 (`AUTO_BIG`), et on retient le plus grand ; en dessous de 2×, les valeurs de recherche n'étant pas utilisées, on mesure le préréglage seul. Le résultat de la restauration apprise n'est pas mesuré à part et la même valeur est utilisée (`research/budget/png_ratio.js`, `research/results/png_ratio.json`). On utilise la plus grande des valeurs des deux facteurs mesurés qui encadrent le facteur du résultat (la valeur de 4× au-delà de 4×). Un facteur de surface de 1,25× correspond à 1,12× en largeur et en hauteur et reste donc dans la plage mesurée ; en dessous de 1,1×, la taille non compressée est comptée. $`p`$ est la marge de résultat de 「Perception」 (les deux flous et le minimum/maximum du voisinage) ; elle vaut 0 en 「Précision」 ou si l'intensité de perception est de 0 %. Quand le traitement 「Perception」 est ajouté, 32 octets de plus sont comptés par pixel des tuiles des workers, et 16 octets de plus en présence d'alpha ($`c = 4`$). Le taux de compression a aussi été mesuré en 「Perception」 (intensité jusqu'à 150 %, texture désactivée et activée), et la plus grande valeur des deux objectifs est utilisée (`research/results/png_ratio_pop.json`).

| Facteur | 8 bits, texture désactivée | 8 bits, texture activée | 16 bits, texture désactivée | 16 bits, texture activée |
|---|---|---|---|---|
| 1.1× | 0.721 | 0.767 | 0.928 | 0.933 |
| 1.25× | 0.686 | 0.766 | 0.913 | 0.928 |
| 1.5× | 0.650 | 0.760 | 0.898 | 0.926 |
| 2× | 0.688 | 0.790 | 0.876 | 0.933 |
| 3× | 0.615 | 0.751 | 0.842 | 0.931 |
| 4× et plus | 0.562 | 0.731 | 0.817 | 0.934 |

Les valeurs 8 bits sont mesurées avec le tramage activé, et « texture activée » correspond au plus grand des cas 25 % et 100 %. Le dernier terme est le cache de deux lignes de tuiles (au moins 4 mégapixels) nécessaire à l'enregistrement. Le budget mémoire $`B`$ vaut 15 % de `navigator.deviceMemory` (400 à 1500 Mo), à défaut 50 % de la limite du tas JS (1500 Mo au maximum), et à défaut 600 Mo. Sur mobile, c'est 12 % (400 Mo au maximum, 180 Mo à défaut).

### 4.17 Tramage 8 bits

À la valeur sRGB continue juste avant l'arrondi $`s = 255\,\mathrm{srgb}(v)`$, on ajoute un bruit à gradient entrelacé (IGN, Jimenez 2014) déterminé uniquement par les coordonnées du résultat $`(X, Y)`$.

```math
\nu(X, Y) = \mathrm{frac}\!\big(52.9829189 \cdot \mathrm{frac}(0.06711056\,X + 0.00583715\,Y)\big) - \tfrac12,\qquad
b = \big\lfloor s + \tfrac12 + 0.98\,\nu \big\rfloor
```

L'amplitude étant de ±0,49 niveau, une valeur telle que $`|s - k| < 0.01`$ (code exact $`k`$) devient bien $`k`$. La valeur sRGB continue est obtenue en interpolant la table sur l'axe $`\sqrt v`$ de l'encodeur 16 bits, avec une erreur d'interpolation d'au plus 0,002 niveau. Le même $`\nu`$ est utilisé pour les trois canaux, et l'alpha n'est pas tramé.

### 4.18 Restauration de texture

Sur la luminosité approchée en gamma de l'original (lumière linéaire, prémultiplié) $`Y = \sqrt{\ell}`$, $`\ell = 0.2126R + 0.7152G + 0.0722B`$, on mesure l'intensité locale de la deuxième bande la plus fine et le masquage par les contours.

```math
a = \mathrm{erode}_{5\times5}\!\left(\sqrt{G_{1.5} \ast (G_1 \ast Y - G_2 \ast Y)^2}\right),\qquad
m = \big(1 - c^2\big)^2,\quad c = \frac{\sqrt{(J_{xx} - J_{yy})^2 + 4J_{xy}^2}}{J_{xx} + J_{yy}}
```

$`G_\sigma`$ est une gaussienne, $`J = G_{1.5} \ast (\nabla Y \nabla Y^{\top})`$ le tenseur de structure et $`c`$ la cohérence directionnelle. Le minimum 5×5 (érosion) efface l'intensité des structures fortes et étroites comme les contours, les traits fins et les coins, et ne laisse que la texture largement répartie. $`m`$ tend vers 0 sur les contours qui s'étendent dans une seule direction.

À la résolution du résultat (facteur $`L`$), on crée un bruit de variance unitaire qui ne garde que la bande au-dessus de la fréquence de Nyquist de l'original. $`h(X,Y,s)`$ est un hachage entier ramené à [0, 1).

```math
n = \sqrt3\Big(\textstyle\sum_{s=1}^{4} h(X, Y, s) - 2\Big),\qquad
\eta = \frac{n - G_{0.375L} \ast n}{\sqrt{1 - 2k_0^2 + (\sum_i k_i^2)^2}}
```

$`k_i`$ est le noyau gaussien unidimensionnel, et le dénominateur ramène exactement à 1 la variance de cette différence. $`\sigma = 0.375L`$ est la valeur pour laquelle la réponse vaut la moitié à la fréquence de Nyquist de l'original. À partir de la variance cible et de la variance déjà présente dans la même bande du résultat, seule la part manquante est ajoutée.

```math
T = \big(\alpha\, C\, \sqrt{\log_2 L}\; a\, m\big)^2,\qquad
E = G_{0.5L} \ast \big(Y_U - G_{0.375L} \ast Y_U\big)^2,\qquad
\Delta = \mathrm{clip}\!\big(\sqrt{\max(0, T - E)}\;\eta,\ \pm 0.4\,Y_U\big)
```

$`\alpha`$ est le curseur d'intensité, $`C = 6.256`$ une constante ajustée par la mesure ([9.8](#98-restauration-de-texture)), et $`Y_U`$ la luminosité approchée en gamma du résultat. Enfin, les trois canaux (prémultipliés) sont multipliés par le même rapport $`f = \big((Y_U + \Delta)/Y_U\big)^2`$, ce qui laisse la teinte et l'alpha inchangés. Lors d'un éclaircissement ($`f > 1`$), le rapport est réduit à $`f \le \max\!\big(1,\ \min(1, A) / \max(R, G, B)\big)`$ pour que le plus grand canal ne dépasse pas la limite (l'alpha, ou 1 si opaque). Sans cela, sur les couleurs claires et saturées, un seul canal serait écrêté et la teinte changerait (par exemple 250·127·73 devenant 255·130·76, corrigé en v1.1.1). Le bruit, les statistiques de l'original et la fenêtre d'énergie du résultat sont tous déterminés en coordonnées globales, et une marge correspondante est calculée en plus ; le résultat est donc le même quelles que soient les tuiles.

### 4.19 Détection du gamut et profil Display P3

La matrice des primaires $`(\mathbf r, \mathbf g, \mathbf b)`$ du profil ICC (XYZ en D50) est comparée aux valeurs du sRGB ; si une seule composante diffère de plus de 0,02, le gamut est considéré comme large. Pour les profils LUT sans matrice, on examine la chaîne de description (P3, Adobe, 2020, ProPhoto). Pour le cICP du PNG et le nclx de l'AVIF, le gamut est considéré comme large si le numéro des primaires n'est ni 1 (BT.709 = sRGB) ni 2 (non spécifié). Pour l'AVIF et le HEIF, on lit dans la boîte `meta` le `pitm` (élément principal) et, dans `iprp`, `ipma` (élément ↔ numéros de propriétés) et `ipco` (propriétés), afin de ne considérer que la `colr` rattachée à l'image principale. Même si la `colr` d'une vignette ou d'une image auxiliaire vient en premier, c'est l'image principale qui compte. Si cette structure ne peut pas être lue, la première `colr` rencontrée est utilisée.

Le profil Display P3 joint à l'enregistrement est construit par l'application elle-même (ICC v4.3, 532 octets). Les primaires sont obtenues en calculant la matrice RGB→XYZ à partir des coordonnées chromatiques P3 (0.680, 0.320), (0.265, 0.690), (0.150, 0.060) et du blanc D65, puis en l'adaptant à D50 par la transformation de Bradford.

```math
\mathbf r = (0.515119,\ 0.241189,\ -0.001050),\quad
\mathbf g = (0.291978,\ 0.692244,\ 0.041879),\quad
\mathbf b = (0.157103,\ 0.066567,\ 0.784071)
```

La courbe est la même courbe paramétrique que le sRGB (type 3 : $`\gamma = 2.4`$, $`a = 1/1.055`$, $`b = 0.055/1.055`$, $`c = 1/12.92`$, $`d = 0.04045`$). Ces valeurs coïncident à $`10^{-5}`$ près avec les primaires du profil Display P3 d'Apple.

### 4.20 Mesures

```math
\mathrm{PSNR} = 10 \log_{10} \frac{255^2}{\frac{1}{3n}\sum (U - I_{\mathrm{gt}})^2},\qquad
E_{\mathrm{dir}} = \frac{\sum_p m_p\, \arccos\!\big(|\hat{\mathbf g}^{U}_p \cdot \hat{\mathbf g}^{\mathrm{gt}}_p|\big)}{\sum_p m_p}\quad (m_p \ge 80)
```

$`E_{\mathrm{dir}}`$ est l'erreur de direction des contours. Sur les contours forts de l'original (magnitude de Sobel de 80 ou plus, soit un saut d'environ 20 niveaux), l'angle d'écart entre les directions de gradient du résultat et de l'original est moyenné, pondéré par l'intensité du contour. Quand des marches apparaissent, la direction du gradient penche vers les axes et l'erreur augmente. Le SSIM suit la définition de Wang et al. (2004).

### 4.21 Netteté perçue

En mode 「Perception」, deux bandes sont ajoutées à la luminance du résultat $`Y`$ ($`\sqrt{\ell}`$ en lumière linéaire, $`\ell`$ pour des valeurs gamma ; $`\ell`$ est la luminance des canaux écrêtés entre 0 et le plafond). $`L`$ est le facteur, $`G_\sigma`$ une gaussienne (approximation par trois boîtes) et $`a`$ l'intensité de perception.

```math
d_1 = Y - G_{0.5L}Y,\qquad d_2 = G_{0.5L}Y - G_{2L}Y,\qquad
\tilde d = d\,\frac{d^2}{d^2+\tau^2}\quad(\tau = 0.004)
```

```math
\Delta = a\Big(k_1\,\tilde d_1 + k_2\,\frac{\tilde d_2}{1+|\tilde d_2|/c_2}\Big),\qquad
Y' = Y + \Delta\,\frac{h}{h+|\Delta|},\qquad
h = \begin{cases}\max_{\mathcal N}Y - Y & \Delta>0\\ Y-\min_{\mathcal N}Y & \Delta\le 0\end{cases}
```

$`d_1`$ est la pente des contours près de la fréquence de Nyquist de l'original, $`d_2`$ le contraste local à l'échelle de 1 à 4 pixels d'origine. $`\tilde d`$ est un seuil de même forme que le masque flou : les petites amplitudes comme le bruit et les traces JPEG ne sont presque pas augmentées. Le contraste local est d'autant moins augmenté que son amplitude est grande ($`c_2 = 0.05`$) : un contraste déjà marqué reste tel quel, un contraste enfoui ressort. $`\mathcal N`$ est un voisinage carré de rayon $`\mathrm{round}(0.75L)`$ (à l'intérieur de l'image seulement) et $`h`$ la marge restante jusqu'au minimum ou au maximum du voisinage. $`\Delta\,h/(h+|\Delta|)`$ ne fait que s'approcher doucement de cette marge sans la franchir : aucun nouvel extremum (halo) n'apparaît, et comme les valeurs ne se collent pas à la borne, les surfaces ne s'agglutinent pas (pas de postérisation). Une première version écrêtait exactement à la plage du voisinage ; les surfaces s'agglutinaient et l'image ressemblait à une peinture à l'huile, d'où ce changement. La nouvelle luminance est appliquée comme un rapport $`s = Y'/Y`$ ($`s^2`$ en lumière linéaire) multiplié à l'identique dans les trois canaux de couleur prémultipliés, ce qui conserve teinte, gris et alpha ; quand on éclaircit, le rapport est réduit pour que le plus grand canal reste sous le plafond (même traitement que la restauration de texture). Avec un canal alpha, la luminance est mesurée sur la couleur non prémultipliée, les flous sont des moyennes pondérées par l'opacité, et les pixels presque transparents (alpha inférieur à 2 %) sont exclus du minimum/maximum du voisinage : une frontière où seule l'opacité change, à couleur égale, ne reçoit donc aucun liseré.

$`k_1 = 0.5`$ et $`k_2 = 1.5`$ ont été choisis sur les images d'exploration. Les 16 combinaisons $`k_1 \in \{0.5, 1, 2, 3\}`$ × $`k_2 \in \{0, 0.5, 1, 1.5\}`$ ont été mesurées sur 22 images × 3 conditions (4× propre, 4× dégradé, 8× dégradé ; 66 cas), en comparant la médiane de l'erreur logarithmique $`|\ln A| + |\ln C|`$ de la pente des contours $`A`$ et du contraste local $`C`$ par rapport à la vérité terrain. $`A`$ est le rapport des pentes mesurées sur les contours de la vérité terrain (10 % de pente la plus forte) après avoir flouté les deux avec $`\sigma = 0.5L`$ ; $`C`$ est le rapport des RMS de la bande $`G_{0.5L}-G_{2L}`$. Les 16 combinaisons ont toutes une erreur inférieure à 「Précision」 (0,418), de 0,343 à 0,410 ; parmi elles, celle qui ajoute le moins de halo et de bruit sur les aplats a été retenue (erreur 0,357, halo +0,20 niveau, bruit sur les aplats ×1,14, SSIM +0,004). Les résultats sont dans `research/results/pop_grid.json`.

L'intensité de perception $`a`$ va de 0 à 1,5 (0 à 150 % à l'écran). Si $`a = 0`$, ce traitement n'est pas ajouté et le résultat est le même qu'en 「Précision」. Les préréglages ne modifient pas $`a`$. 「Auto」 ne règle $`a`$ sur la valeur fixée par le jury de perception (`AUTO_POP`) que lorsque l'objectif est 「Perception」 et qu'il a choisi la restauration apprise ([4.27](#427-adoption-de-la-restauration-apprise-par-auto-et-configuration-de-perception)).

### 4.22 Restauration apprise (petit réseau convolutif)

Si le noyau est la restauration apprise, le résultat d'un petit réseau convolutif est placé à l'endroit de l'interpolation. Le réseau travaille à la résolution d'origine et n'agrandit qu'à la dernière couche (Dong et al. 2016, Shi et al. 2016). L'entrée $`x`$ est formée des 3 canaux de valeurs sRGB de l'original, et les poids pour JPEG reçoivent en plus, comme quatrième canal, le plan de qualité $`(q - 50)/50`$ ($`q`$ est l'estimation de la qualité JPEG du fichier, écrêtée à la plage apprise, 55 à 98). Six passages par une convolution 3×3 et une PReLU (He et al. 2015) produisent des caractéristiques à 48 canaux, et la dernière convolution 3×3 donne $`3s^2`$ canaux. $`s`$ est le facteur du réseau (2 ou 4).

```math
h^{(0)} = x,\qquad
h^{(l+1)} = \mathrm{PReLU}\big(W^{(l)} \ast h^{(l)} + b^{(l)}\big)\ \ (l = 0, \ldots, 5),\qquad
y = W^{(6)} \ast h^{(6)} + b^{(6)},\qquad
\mathrm{PReLU}(v_k) =
\begin{cases}
v_k & v_k > 0 \\
a_k v_k & \text{sinon}
\end{cases}
```

$`W^{(l)}`$ désigne les poids de la convolution 3×3, $`b^{(l)}`$ le biais et $`a_k`$ la pente du côté négatif, apprise pour chaque canal. Les canaux de la dernière couche sont déployés sur les $`s \times s`$ positions de la cellule (la case qu'occupe un pixel de l'original) (réarrangement de pixels, « pixel shuffle », Shi et al. 2016), et l'entrée agrandie au plus proche voisin est ajoutée.

```math
U_c(sX + i,\ sY + j) = x_c(X, Y) + y_{c s^2 + j s + i}(X, Y),\qquad 0 \le i, j < s,\quad c \in \{0, 1, 2\}
```

$`i`$ est la position horizontale dans la cellule, $`j`$ la position verticale. Le réseau n'apprend que la différence à ajouter à l'image qui recopie l'entrée telle quelle. Les valeurs sont traitées dans le domaine sRGB. Les valeurs de l'espace de travail (linéaires en lumière linéaire) sont converties en sRGB avant d'être fournies, et le résultat est écrêté à [0, 1] puis ramené aux valeurs de l'espace de travail. Avec sept couches de convolution, le champ récepteur est $`R = 7`$. Un pixel du résultat n'est déterminé que par les $`15 \times 15`$ pixels de l'original autour de sa cellule. Le modèle 4× pour images propres compte 126 336 poids (505 Ko en float32), et le modèle 2×, dont la dernière couche est plus petite, 110 748. Les modèles pour JPEG en comptent 432 de plus, pour le plan de qualité (`research/results/cnn`).

**Ordre de calcul.** La valeur d'un canal de sortie part du biais et parcourt les coefficients du noyau dans l'ordre vertical → horizontal → canal d'entrée, avec, pour chaque coefficient, une multiplication float32 et une addition float32. La multiplication-addition fusionnée n'est pas utilisée. La version WebAssembly SIMD (`research/wasm/conv.c`) ne fait que regrouper quatre canaux de sortie dans un vecteur, et l'ordre des additions de chaque canal est le même. Elle est donc identique au bit près à la version JS, et les résultats des workers, du thread principal et de l'enregistrement sont les mêmes. Dans un environnement sans WebAssembly, le résultat est identique, seulement plus lent ([9.1](#91-invariants)).

**Bords.** Aux bords de l'image, les pixels du bord sont prolongés de $`R`$ pixels, et les convolutions se font sans remplissage. Chaque couche rogne 1 pixel de chaque côté, et il reste exactement la taille nécessaire. Quelle que soit la tuile où il est calculé, un même pixel voit la même entrée ; la jointure entre tuiles vaut donc 0.

**Apprentissage.** L'apprentissage se fait dans le domaine sRGB avec la perte de Charbonnier (Charbonnier et al. 1994, moyenne de $`\sqrt{d^2 + 10^{-6}}`$, $`d`$ étant l'écart à la vérité terrain), remplacée par la perte L2 pour les derniers 15 %. Les entrées sont fabriquées de deux façons. Celles pour images propres (c) sont la vérité terrain réduite par moyenne de surface en lumière linéaire. Celles pour JPEG (q) passent, après la moyenne de surface, par un flou ($`\sigma`$ de 0 à 0,9) et une compression JPEG (qualité 55 à 98), et cette qualité est fournie avec elles comme plan de qualité. Seules des données CC0 ou du domaine public ont été utilisées, et 12 % des originaux ont été mis de côté pour la validation ([9.11](#911-restauration-apprise--banc-dessai-sur-images-réelles)).

**Choix du modèle.** La clé d'un jeu de poids (modèle) est : famille de poids (g général · text · vector · manga) + facteur du réseau (2 · 4) + entrée (c · q). La v1.4.0 embarque quatre jeux de poids généraux (g2c · g2q · g4c · g4q). Le choix se fait en trois temps (`cnnKeyFor`). D'abord, les poids adaptés à l'entrée sont choisis (q pour un fichier JPEG, c sinon). En effet, utilisés sur une entrée JPEG, les poids pour images propres prennent les traces de compression pour des détails et les renforcent ([9.12](#912-restauration-apprise--choix-de-conception)). Ensuite, le plus petit réseau au moins égal au facteur cible est choisi (au-delà de 4×, le réseau 4×). Enfin, si les poids de la famille choisie n'existent pas, les poids généraux sont utilisés.

**Autres facteurs.** Si le facteur du réseau est supérieur à la cible, le résultat du réseau est réduit par moyenne de surface dans l'espace de travail (lumière linéaire). 3× est le résultat du réseau 4×, et 1,5× celui du réseau 2×, réduits aux 3/4. Si la cible dépasse 4×, le résultat 4× est agrandi pour le reste avec Catmull-Rom (6× · 8× · 12×). Il n'y a pas de réseau dédié au 3×. Les mesures du 3× obtenu en réduisant le résultat du réseau 4× se trouvent en [9.12](#912-restauration-apprise--choix-de-conception).

**Alpha.** Les autres étapes traitent la couleur prémultipliée, mais le réseau reçoit séparément la couleur droite et l'alpha. La couleur droite est la couleur prémultipliée divisée par l'alpha. Les zones transparentes (alpha inférieur à 24/255) sont remplies en étalant la couleur du pourtour jusqu'à $`R + 3 = 10`$ pixels. Les zones pâles sans couleur plus dense à cette distance (halos et ombres doux) n'ont rien à emprunter : elles gardent leur propre couleur, qui est ensuite étalée de $`R = 7`$ pixels vers le côté transparent. Le but est d'éviter que la couleur sans signification du côté transparent (en général du noir) n'entre dans le champ récepteur et ne crée une frontière. Le plan alpha est fourni au réseau comme une image grise, et la moyenne des trois canaux du résultat est utilisée. La couleur produite par le réseau est multipliée par l'alpha produit par le réseau avant de passer aux étapes suivantes. Le réseau étant non linéaire, si la couleur prémultipliée lui est fournie telle quelle, les bords de la couleur et de l'alpha se redressent différemment et la couleur des frontières semi-transparentes est faussée. À la frontière semi-transparente d'une forme d'une seule couleur, l'entrée prémultipliée s'écartait de 44 niveaux, et l'entrée en couleur droite de 0 niveau.

**Étapes après le réseau.** Le préréglage 「Restauration apprise · petit réseau de neurones」 désactive la cohérence, la plage par cellule, l'accentuation et le lissage : appliqués après le réseau, ils dégradaient le résultat ([9.12](#912-restauration-apprise--choix-de-conception)). Elle ne s'utilise pas avec l'agrandissement par étapes, car le réseau voit en une seule fois l'entrée à la résolution d'origine.

### 4.23 Moyenne des orientations

La moyenne des orientations consiste à fournir plusieurs fois l'entrée au réseau, retournée ou transposée, puis à remettre les résultats en place et à les moyenner (Timofte et al. 2016). $`f`$ est le réseau de [4.22](#422-restauration-apprise-petit-réseau-convolutif), et $`g_k`$ les huit combinaisons de retournement et de transposition. Dans $`k`$, le bit 1 est le retournement gauche-droite, le bit 2 le retournement haut-bas et le bit 4 la transposition.

```math
\bar y = \frac1N \sum_{k=0}^{N-1} g_k^{-1}\Big(f\big(g_k\,x\big)\Big),\qquad N \in \{1, 4, 8\}
```

$`N = 4`$ correspond aux quatre retournements, $`N = 8`$ aux huit combinaisons qui incluent la transposition. La valeur par défaut est 8 orientations. Les valeurs additionnées sont les sorties du réseau avant écrêtage à [0, 1], et une addition float32 est faite pour chacune dans l'ordre $`k = 0, 1, \ldots, N - 1`$. Le diviseur étant une puissance de 2, la moyenne est exacte. L'ordre étant fixe, les résultats de la version WebAssembly et de la version JS, des workers et du thread principal sont identiques. Pour chaque orientation, un pixel du résultat reste déterminé par les seuls 15×15 pixels de l'original qui l'entourent ; la jointure entre tuiles vaut donc 0 là aussi.

Le réseau n'est pas construit pour être symétrique par retournement et transposition. Une même image donne donc des erreurs légèrement différentes selon l'orientation. Si $`e_k`$ est l'écart à la vérité terrain du résultat de l'orientation $`k`$ et $`\bar e`$ la moyenne de ces écarts, l'erreur quadratique du résultat moyenné s'écrit comme suit.

```math
\|\bar e\|^2 = \frac1N \sum_{k} \|e_k\|^2 - \frac1N \sum_{k} \|e_k - \bar e\|^2
```

Le premier terme est la moyenne des erreurs quadratiques par orientation, le second mesure à quel point les erreurs par orientation s'écartent les unes des autres. La part d'erreur qui diffère selon l'orientation s'annule, et seule reste l'erreur commune à toutes les orientations.

En comparant à 1 orientation le modèle 4× pour JPEG embarqué (g4q) sur les 62 fragments de validation en entrée JPEG 4×, 4 orientations donnent en moyenne +0,206 dB (62/62) et 8 orientations +0,252 dB (62/62) (`research/results/bench2/score_f_g4q_t1.jsonl` · `score_f_g4q_t4.jsonl` · `score_f_g4q_c48l5.jsonl`). À 8 orientations, le SSIM varie de +0,006 et l'erreur de direction des contours de −1,06° (20,43° → 19,36°). Le temps de calcul est proportionnel au nombre d'orientations. Le nombre d'orientations est un réglage que l'utilisateur fixe ; les préréglages et 「Auto」 ne le modifient pas.

### 4.24 Alignement des gris

Le réseau a appris sur des images en couleur et produit donc, même pour une entrée grise (pixels dont les trois canaux ont la même valeur), des valeurs légèrement différentes selon le canal. L'alignement des gris ramène au gris le résultat des cellules dont le champ récepteur est entièrement gris.

La condition est que le champ récepteur de la cellule, c'est-à-dire les $`(2R + 1)^2 = 15 \times 15`$ pixels de l'original qui l'entourent, soit entièrement gris. Dans une telle cellule, pour chaque pixel du résultat, les trois canaux sont écrêtés à [0, 1] puis remplacés par leur moyenne. $`y_c`$ est le canal $`c`$ de la sortie du réseau après la moyenne des orientations, et $`x`$ la valeur d'entrée de cette cellule.

```math
v_c = \mathrm{clip}\big(y_c + x,\ 0,\ 1\big),\qquad
u = \tfrac13 \sum_c v_c
```

Le résultat des trois canaux est fixé à $`u`$.

Si le champ récepteur ne contient aucun indice de couleur, la vérité terrain est elle aussi considérée comme grise. Quand la vérité terrain est un gris $`g`$, la valeur $`u`$, projection des valeurs écrêtées sur l'axe des gris, n'augmente pas l'erreur par rapport à la vérité terrain.

```math
\sum_c (v_c - g)^2 = \sum_c (v_c - u)^2 + 3\,(u - g)^2 \ \ge\ 3\,(u - g)^2
```

La décision ne regarde que l'entrée en coordonnées absolues ; elle est donc la même quel que soit le découpage en tuiles. Les cellules dont le champ récepteur touche ne serait-ce qu'un pixel coloré sont laissées telles quelles. L'opération se place après la moyenne des orientations et avant l'effacement de la grille de cellules ([4.25](#425-effacement-de-la-grille-de-cellules)). Le but n'est pas le PSNR, mais la suppression des bavures de couleur. Le résultat d'une image grise a un écart entre canaux de 0, et l'invariant « conservation du noir et blanc » est ainsi respecté par la restauration apprise aussi ([9.1](#91-invariants)). Les mesures de l'écart entre canaux et du PSNR se trouvent en [9.13](#913-alignement-des-gris-et-effacement-de-la-grille-de-cellules).

### 4.25 Effacement de la grille de cellules

En agrandissant fortement à l'écran le résultat de la restauration apprise, on peut voir une légère mosaïque à l'échelle de la cellule. Elle est mesurée par l'indice de grille $`G`$.

```math
g(V) = \frac{D_{\mathrm{b}}(V)}{D_{\mathrm{in}}(V)},\qquad
G = \frac{g(U)}{g(I_{\mathrm{gt}})}
```

$`D_{\mathrm{b}}`$ est la moyenne des écarts (en valeur absolue) des paires de pixels voisins, horizontalement ou verticalement, qui franchissent une limite de cellule, et $`D_{\mathrm{in}}`$ la moyenne pour les paires situées à l'intérieur d'une cellule. On divise par le même rapport calculé sur la vérité terrain $`I_{\mathrm{gt}}`$ parce que certaines images, comme les documents ou les écrans, ont dans la vérité terrain aussi des lignes alignées sur les limites de cellules. L'indice est calculé par fragment et l'on regarde la médiane. $`G = 1`$ signifie identique à la vérité terrain ; une valeur supérieure à 1 signifie qu'il y a une mosaïque à l'échelle de la cellule.

Cela ne vient pas d'un apprentissage insuffisant, mais d'une propriété de l'estimation qui minimise l'erreur ([2.10](#210-une-moyenne-apprise-nest-pas-un-détail-inventé)). L'indice de grille est mesuré avec `research/learn/grid_check.py`, et les valeurs comparées aux agrandisseurs bicubique et par moindres carrés linéaires se trouvent en [9.13](#913-alignement-des-gris-et-effacement-de-la-grille-de-cellules).

**Filtre.** Un filtre symétrique $`K_s`$, dont les zéros sont placés sur les composantes dont la période est le facteur du réseau, $`s`$ pixels ($`1/s,\ 2/s,\ \ldots`$ cycles par pixel), est appliqué horizontalement et verticalement.

```math
K_s = \mathrm{box}_s \ast \tfrac12[1,\ 1] \ast [-a,\ 1 + 2a,\ {-a}]\ \ (s = 2, 4),\qquad
K_3 = \mathrm{box}_3 \ast \tfrac14[1,\ 2,\ 1] \ast [-a,\ 1 + 2a,\ {-a}]
```

$`\mathrm{box}_s`$ est une moyenne en boîte de longueur $`s`$, qui crée des zéros en $`k/s`$. La correction à 3 coefficients $`[-a,\ 1 + 2a,\ {-a}]`$ a une somme égale à 1 et compense l'affaissement de la bande passante jusqu'à la fréquence de Nyquist de l'original. Les coefficients réels sont les valeurs de `CNN_DG` (données ici avec six décimales). Les coefficients pour le facteur 3 sont destinés à un réseau 3× et ne servent pas avec les réseaux embarqués en v1.4.0 (2·4×).

| Facteur du réseau | $`a`$ | Coefficients |
|---|---|---|
| 2 | 0.386 | −0.096608 · 0.25 · 0.693216 · 0.25 · −0.096608 |
| 3 | 0.820 | −0.068367 · 0.014966 · 0.318367 · 0.470068 · 0.318367 · 0.014966 · −0.068367 |
| 4 | 0.967 | −0.120824 · 0.125 · 0.370824 · 0.25 · 0.370824 · 0.125 · −0.120824 |

**Coring.** La valeur filtrée $`d`$ n'est pas utilisée telle quelle : la composante retirée $`r`$ n'est abandonnée que lorsqu'elle est petite. $`o`$ est le résultat du réseau après la moyenne des orientations et l'alignement des gris (valeurs sRGB).

```math
d = K_s \ast o,\qquad r = o - d,\qquad m = \max_c r_c^2,\qquad
u = d + r \left(\frac{m}{m + T^2}\right)^2,\qquad T = \frac{5}{255}
```

Un petit $`r`$ est considéré comme de la grille et abandonné ; un grand $`r`$ est considéré comme un vrai contour ou un vrai trait et restitué. $`m`$ étant le maximum sur les trois canaux, le même rapport multiplie les trois canaux. $`u`$ est écrêté à [0, 1] puis ramené aux valeurs de l'espace de travail. Le seuil $`T`$ a été choisi à 5 niveaux sur les 62 fragments d'exploration. Sur les 62 fragments de validation en entrée JPEG 4× (résultat à 8 orientations), $`G`$ descend de 1,42 à 1,15, en dessous du bicubique (1,18), pour un PSNR de −0,02 dB (valeurs mesurées avec les poids 4× pour JPEG de l'époque où l'effacement de la grille de cellules a été conçu). Le cas sans coring, où $`d`$ est utilisé tel quel, et les valeurs par seuil se trouvent en [9.13](#913-alignement-des-gris-et-effacement-de-la-grille-de-cellules).

**Quand il s'applique.** Uniquement quand l'objectif est 「Perception」 et que l'intensité de perception est supérieure à 0 (`cfg.cnn.dg`). En 「Précision」, le résultat du réseau reste tel quel. Le calcul se fait en une passe, en double précision, dans le domaine sRGB où travaille le réseau. Un pourtour égal à la demi-largeur du filtre est calculé en plus, et comme un pixel du résultat n'est déterminé que par la sortie du réseau en coordonnées absolues, il ne dépend pas des tuiles. La moyenne de surface et Catmull-Rom, qui adaptent à un autre facteur, viennent après.

### 4.26 Classifieur fin à 12 classes et par familles

Sur les mêmes 27 caractéristiques que le classifieur à 9 classes, une régression logistique multinomiale de même forme que celle de [4.15](#415-classifieur-à-9-classes) est ajoutée (`AUTO_FINE`). La standardisation se fait à part, avec la moyenne et l'écart-type d'apprentissage de ce classifieur. Les classes sont les 12 classes fines.

| 12 classes fines | En 9 classes | Famille de poids |
|---|---|---|
| Photo récente | Photo | Images naturelles |
| Photo ancienne | Photo | Images naturelles |
| Peinture | Peinture | Images naturelles |
| Gravure sur bois · image imprimée | Illustration | Images naturelles |
| Dessin · estampe | Dessin au trait | Images naturelles |
| Illustration vectorielle | Illustration | Graphiques vectoriels |
| Dessin au trait vectoriel | Dessin au trait | Graphiques vectoriels |
| Logo | Logo | Graphiques vectoriels |
| Pixel | Pixel art | Graphiques vectoriels |
| Document | Document | Texte et écrans |
| UI | UI | Texte et écrans |
| Bande dessinée | Bande dessinée | Bande dessinée |

La probabilité d'une famille de poids $`r`$ est la somme des probabilités des classes fines qu'elle contient. La famille de probabilité maximale est la famille de l'image, et cette probabilité est la confiance.

```math
P(r) = \sum_{k \in r} P(k \mid \mathbf x),\qquad
\text{confiance} = \max_r P(r)
```

Si les classes fines ne sont pas utilisées telles quelles mais additionnées par famille, c'est que les erreurs de ce classifieur tombent presque toutes à l'intérieur d'une même famille (illustration vectorielle ↔ dessin au trait vectoriel ↔ logo, peinture ↔ gravure sur bois ↔ dessin). La famille ne sert qu'à choisir les poids spécialisés de la restauration apprise et la configuration de perception ([4.27](#427-adoption-de-la-restauration-apprise-par-auto-et-configuration-de-perception)). Si la confiance est inférieure à 0,7 (`AUTO_ROUTE_MIN`), les poids généraux et la configuration d'ensemble (all) sont utilisés. Une image que le classifieur à 9 classes a déclarée pixel art d'après sa structure est placée dans la famille des graphiques vectoriels, avec une confiance de 1.

Ce classifieur n'est pas utilisé pour la décision à 9 classes (`AUTO_FLAGS.fine9` désactivé). Les préréglages et les valeurs de recherche sont calés sur la décision de l'ancien classifieur, et changer seulement la décision dégradait le chemin du moteur. Dans la note de 「Auto」 à l'écran, il apparaît de deux façons. 「Classe fine : …」 n'est indiqué que si la première classe fine appartient au même type que la décision à 9 classes (classes fines de photo · illustration · dessin au trait). 「Famille : … %」 donne la famille et la confiance, et n'est pas indiqué pour une image déclarée pixel art. Les chiffres de validation croisée et les mesures obtenues en changeant la décision à 9 classes se trouvent en [9.14](#914-classifieur-fin-et-par-familles).

### 4.27 Adoption de la restauration apprise par 「Auto」 et configuration de perception

Après avoir fixé le préréglage et les ajustements mesurés, 「Auto」 passe à la restauration apprise si la case de l'image figure dans la table d'adoption `AUTO_CNN`. La clé d'une case est : type attribué par le classifieur à 9 classes + facteur horizontal et vertical (2·3·4·6·8) + entrée (c image propre · q fichier JPEG). La table ne contient que les cases qui, sur les fragments de validation du banc d'essai sur images réelles, ont passé la règle d'adoption face à l'Auto précédent.

```math
\text{adoption} \iff \bar\Delta_{\mathrm{PSNR}} > 0 \ \wedge\ n_{+} \ge \tfrac23\,n \ \wedge\ \bar\Delta_{\mathrm{SSIM}} \ge -0.003 \ \wedge\ \bar E_{\mathrm{dir}} \le 1.1\,\bar E_{\mathrm{dir}}^{\text{avant}}
```

$`\bar\Delta_{\mathrm{PSNR}}`$ est la moyenne des écarts de PSNR par fragment, $`n_{+}`$ le nombre de fragments améliorés et $`n`$ le nombre de fragments de la case. $`\bar\Delta_{\mathrm{SSIM}}`$ est l'écart de SSIM moyen et $`\bar E_{\mathrm{dir}}`$ l'erreur moyenne de direction des contours ([4.20](#420-mesures)). Les fragments d'une case sont les fragments de validation que le classifieur de l'application a classés dans ce type. S'il y en a moins de 3, la décision se fait sur les fragments de validation dont la source est de ce type (`research/learn/make_auto_table.py`).

La table embarquée compte 69 cases. Pour huit types (photo · illustration · peinture · bande dessinée · dessin au trait · document · UI · logo), à 2·3·4×, les 48 cases d'entrée propre et d'entrée JPEG ont toutes passé. À 6·8×, ce sont 20 cases pour photo · illustration · peinture · dessin au trait · logo et 1 case pour document à 6× en entrée JPEG. Les cases 6·8× de bande dessinée · UI et les autres cases 6·8× de document ne sont pas embarquées, faute de fragments de validation. 12× n'a pas été validé et n'est donc pas utilisé (`research/results/bench2/final_report.md`, [9.11](#911-restauration-apprise--banc-dessai-sur-images-réelles)).

**Une fois de plus sur l'image.** Même pour une case de la table, une image propre est mesurée de nouveau, sur elle-même. Le centre de l'image est réduit du facteur par moyenne de surface, restauré avec les deux réglages et comparé à l'original, et le passage n'a lieu que si $`\mathrm{PSNR}_{\text{restauration apprise}} > \mathrm{PSNR}_{\text{réglages actuels}}`$. Les réglages actuels sont ceux obtenus une fois le côté moteur entièrement fixé (valeurs de la recherche de restauration poussée, ou lissage directionnel et agrandissement par étapes mesurés sur l'image). Si l'image est trop petite pour être mesurée, la table est suivie. Pour un fichier JPEG, cette mesure ne permet pas d'évaluer les poids pour JPEG, car l'image réduite ne contient pas de traces JPEG. Les fichiers JPEG suivent donc la table, et en cas de passage à la restauration apprise, les mesures du lissage directionnel et de l'agrandissement par étapes sont sautées.

**Cas où elle n'est pas utilisée.** Les poids pour images propres ne servent que pour les formats sans perte (PNG · BMP · GIF). Les WebP · AVIF · HEIC compressés avec perte portent des traces de compression, et il n'existe pas de poids ayant appris ces traces. Les poids pour images propres prennent ces traces pour des détails et les renforcent. Pour ces fichiers, 「Auto」 suit donc l'ancien chemin. Choisir soi-même la restauration apprise comme noyau n'est pas empêché. Avec le facteur automatique, le passage n'a pas lieu non plus quand le rendu n'est pas garanti avec les réglages de la restauration apprise ([4.16](#416-budget-de-rendu)).

**Poids spécialisés.** La clé de la table `AUTO_CNN_SPEC` est : famille de poids + facteur + entrée. Une case n'y est inscrite que si, sur les fragments de validation attribués à cette famille (confiance d'au moins 0,7), les poids spécialisés font mieux que les poids généraux selon la même règle d'adoption ([4.26](#426-classifieur-fin-à-12-classes-et-par-familles)). La v1.4.0 n'embarque pas de poids spécialisés et cette table est vide. 「Auto」 choisit donc toujours les poids généraux.

**Configuration de perception.** Uniquement quand l'objectif est 「Perception」 et que la restauration apprise a été retenue, 「Auto」 règle l'intensité de perception $`a`$ sur la valeur de `AUTO_POP` ([4.21](#421-netteté-perçue)). Les valeurs par famille de poids sont : images naturelles 0 · graphiques vectoriels 0 · texte et écrans 0 · bande dessinée 0,5 ; si la confiance est inférieure à 0,7, c'est le 0 de l'ensemble (all). Une intensité de 0 signifie que ni le traitement de perception ni l'effacement de la grille de cellules ne sont ajoutés et que le résultat de la restauration apprise est utilisé tel quel. Sur les images où la restauration apprise n'est finalement pas utilisée, l'intensité fixée par l'utilisateur est laissée telle quelle. La valeur est l'intensité du candidat dont le taux de votes corrigé, en réunissant les votes des 42 juges des 2e et 3e tours du jury de perception à 4× sur entrée propre, est le plus élevé dans chaque famille (`research/results/pop_panel4/pooled23.json`, [9.15](#915-jury-de-perception)).

### 4.28 Détection des sources floues et restauration

**Réduction.** Le pixel $`o`$ d'un axe de longueur $`n`$ réduit à $`1/r`$ est la moyenne de surface de l'intervalle $`[or, (o+1)r)`$ de l'original. Quand l'extrémité de l'intervalle passe au milieu d'un pixel, on donne un poids égal à la longueur de recouvrement.

```math
d[o] = \frac{1}{r} \sum_{i} w_{o,i}\, s\big[\min(i, n-1)\big], \qquad w_{o,i} = \max\big(0,\ \min(i+1,\ (o+1)r) - \max(i,\ or)\big)
```

$`w_{o,i}`$ est la longueur sur laquelle le pixel $`i`$ de l'original recouvre cet intervalle. La longueur réduite $`m`$ vaut $`2\lceil n/3 \rceil`$ pour $`r = 1.5`$ et $`\lceil n/r \rceil`$ dans les autres cas. Comme $`m \cdot r \ge n`$ et que $`m`$ est entier, la restauration donne exactement $`r`$ fois la taille, sans interpolation de réajustement. La réduction s'applique séparément à la largeur et à la hauteur (`softWeights1D`, `softShrinkPlane`). Le calcul se fait dans l'espace de travail (en lumière linéaire si 「Calculer en lumière linéaire」 est activé).

**Chemin.** En notant $`L`$ le facteur horizontal et vertical,

```math
\text{en une fois} \iff \text{noyau} = \text{restauration apprise} \ \wedge\ L > 1 \ \wedge\ L \cdot r \le 4
```

Sur le chemin en une fois, on applique à l'image réduite la restauration apprise au facteur $`L \cdot r`$ (comme pour les autres facteurs de [4.22](#422-restauration-apprise-petit-réseau-convolutif) : réseau 2× si $`L r \le 2`$, sinon réseau 4×, la différence restante étant absorbée par moyenne de surface). Dans les autres cas, on applique à l'image réduite seulement la restauration apprise au facteur $`r`$ pour la ramener à la taille d'origine, puis le calcul habituel part de ce résultat pris pour original.

**Ce que mesure la détection.** 「Auto」 choisit dans l'image des fragments de 240×240 et mesure trois choses. Toutes les erreurs se mesurent sur la luminosité $`Y = 0.299R + 0.587G + 0.114B`$ (valeurs sRGB). C'est que le JPEG 4:2:0 stocke la couleur à demi-résolution, et qu'avec trois canaux une image JPEG nette (un logo à grands aplats de couleur) se lisait comme floue.

1. **Rapport d'octaves.** C'est l'écart de luminosité entre un fragment $`P`$ réduit à $`1/r`$ ($`D_r`$) puis agrandi $`r`$ fois par Catmull-Rom ($`U_r`$) et le fragment d'origine. Il est mesuré pour $`r`$ = 1,5 · 2 · 3 · 4 · 6 · 8, et l'on en tire le rapport avec l'octave voisine.

```math
E_r = \frac{255^2}{N} \sum_{p} \Big( Y\big[U_r D_r P\big](p) - Y[P](p) \Big)^2, \qquad \kappa_r = \frac{E_r}{E_{2r} - E_r} \quad (r = 1.5,\ 2,\ 3,\ 4)
```

2. **Test de restauration.** Le fragment $`D_r P`$ réduit à $`1/r`$ est de nouveau réduit de moitié puis agrandi 2 fois. Une fois par Catmull-Rom, une fois par restauration apprise (réseau 2× pour images propres, 1 orientation). En notant $`e^{\mathrm{p}}_r`$ et $`e^{\mathrm{c}}_r`$ l'écart de chacun des deux résultats à $`D_r P`$,

```math
c_r = 10 \log_{10} \frac{\sum e^{\mathrm{p}}_r}{\sum e^{\mathrm{c}}_r} \ \text{dB} \quad (r = 1,\ 1.5,\ 2,\ 3,\ 4), \qquad d_{a,b} = c_a - c_b, \qquad c_{\max} = \max(c_{1.5}, c_2, c_3, c_4)
```

$`c_r`$ indique de combien le réseau restaure mieux que l'interpolation sur l'image réduite à cette taille ($`r = 1`$ est l'original tel quel). Dans une image floue, le réseau n'a rien à faire sur l'original tel quel ($`c_1`$ est petit ou négatif), et il fait sa part une fois l'image réduite à la taille qu'elle contient. Les textures que le réseau ne sait pas restaurer, comme les coups de pinceau ou le grain de la pellicule, donnent un $`c_r`$ petit à toutes les tailles.

3. **Rapport d'octaves du fragment réduit.** On mesure le même rapport une fois de plus sur le fragment réduit. Si l'image reste floue même réduite (flou doux), les poids pour flou·JPEG conviennent.

Les sommes ($`\sum`$) se font sur les fragments choisis. On ne calcule pas un rapport par fragment pour en faire la moyenne : on additionne les erreurs puis on prend le rapport, si bien que les fragments riches en détails pèsent lourd (`softFeatures`).

**Choix des fragments.** On divise l'image en au plus 12 cases en largeur et en hauteur, et l'on mesure d'abord seulement $`E_2`$ et $`E_4`$ à chaque position (sans réseau, quelques ms par fragment). Parmi les fragments dont l'énergie de la deuxième octave $`E_4 - E_2`$ vaut au moins 0,5 fois la moyenne des fragments parcourus, on en choisit jusqu'à neuf, par $`\kappa_2`$ décroissant. Il s'agit de mesurer l'endroit le plus net de l'image. Dans une photo dont seul l'arrière-plan est flou, mesurer seulement les zones floues ferait perdre les détails de la zone nette.

La position des fragments est un multiple de 48. La moyenne de surface mesurée dans un fragment commence au premier pixel du fragment, alors que la réduction réelle commence au premier pixel de l'image. À une position qui n'est pas un multiple commun des périodes mesurées (2 · 3 · 4 · 6 · 8 et la moitié et le ¼ après réduction), les deux grilles sont décalées. Une image agrandie 2× donne $`\kappa_2`$ voisin de 0,1 quand les grilles coïncident, mais se lit à 0,5–0,9 avec un décalage d'un pixel ([9.16](#916-restauration-des-sources-floues)).

**Règle.** Elle s'examine dans l'ordre (`softDecide`).

1. **Porte.** Si $`\kappa_2 \ge 0.6`$ pour le fragment le plus net, l'image est nette. On termine sans faire tourner le réseau.
2. **Arbre.** On parcourt un petit arbre de décision avec les caractéristiques recueillies (`SOFT_RULE`). $`\ell_r = \log_{10} \kappa_r`$.

| Condition | Traitement |
|---|---|
| $`d_{1.5,1} \ge 5.77`$, $`\ell_3 < -0.411`$ | ½, pour images propres |
| $`d_{1.5,1} \ge 5.77`$, $`\ell_3 \ge -0.411`$ | ½, pour flou·JPEG |
| $`d_{1.5,1} < 5.77`$, $`\ell_{1.5} < -0.938`$, $`\ell_2 < -0.896`$ | ½, pour flou·JPEG |
| $`d_{1.5,1} < 5.77`$, $`\ell_{1.5} < -0.938`$, $`\ell_2 \ge -0.896`$ | ⅔, pour flou·JPEG |
| $`d_{1.5,1} < -4.263`$, $`\ell_{1.5} \ge -0.938`$, $`d_{2,1} < 1.544`$ | ⅔, pour flou·JPEG |
| $`d_{1.5,1} < -4.263`$, $`\ell_{1.5} \ge -0.938`$, $`d_{2,1} \ge 1.544`$ | ½, pour flou·JPEG |
| $`-4.263 \le d_{1.5,1} < 5.77`$, $`\ell_{1.5} \ge -0.938`$, $`\ell_2 < -1.37`$ | ½, pour flou·JPEG |
| $`-4.263 \le d_{1.5,1} < 5.77`$, $`\ell_{1.5} \ge -0.938`$, $`\ell_2 \ge -1.37`$ | désactivé |

3. **Contrôle de la mise au point.** Même si l'arbre dit de réduire, on désactive dès qu'un seul des fragments choisis est net (`softFocused`). Un fragment net est un fragment dont l'énergie de la deuxième octave vaut au moins 0,5 fois la moyenne, dont $`\kappa_2 \ge 0.3`$, et dont $`c_{\max} - c_1 < 1`$ dB. Les caractéristiques recueillies peuvent pencher du côté flou quand les fragments flous sont nombreux ; on regarde donc une fois de plus chaque fragment séparément.

La règle s'apprend sur une simulation dont la vérité terrain est connue ([9.16](#916-restauration-des-sources-floues)). La porte, l'arbre et le contrôle de la mise au point étant fixés ensemble sur les mêmes données, la table est écrite par l'outil (`research/soft/soft_tree.py --write`).

**Étendue de ce que 「Auto」 active.** Les conditions pour mesurer sont : le facteur est fixé (pas de facteur automatique), il est supérieur à 1×, le petit côté de l'image fait au moins 240 pixels, et il n'y a pas de transparence. La condition pour activer est que le facteur horizontal et vertical soit 2 et que la règle choisisse ⅔ ou ½. Un facteur de surface 4× est un 2× horizontal et vertical, donc il est activé. Aux autres facteurs, on fait la même détection mais on n'active pas, on l'écrit seulement dans le message. La règle à 4× n'a pas dépassé la règle d'adoption à la validation.

---

## 5. Le monde physique

| Phénomène physique | Modèle dans Upscaly |
|---|---|
| Un pixel de capteur additionne toute la lumière tombée sur sa surface | Modèle de réduction = moyenne de surface en lumière linéaire $`D`$. L'objectif de la correction de cohérence $`DU = I`$, la mesure de l'agrandissement par étapes et la réduction des données de recherche reposent tous sur ce modèle |
| Étalement optique des objectifs et scanners | Fonction d'étalement du point gaussienne (σ 0,45 à 0,95). Estimée en sens inverse par déconvolution RL |
| L'intensité du bruit de capteur varie avec la luminosité | Spectre de bruit avec un gain $`g(I)`$ par plage de luminosité |
| Le JPEG arrondit les coefficients DCT à des entiers | Un intervalle de quantification de largeur $`q_k`$ par coefficient. Le vrai original se trouve quelque part dans cet intervalle |
| Le sous-échantillonnage chromatique (4:2:0) enregistre la couleur à demi-résolution | Filtre guidé qui aligne les frontières de couleur sur les contours de luminance |
| La couleur de l'éclairage teinte jusqu'aux zones claires | Règle de consensus de trois estimateurs |
| Un bord semi-transparent mélange la lumière du premier plan et de l'arrière-plan selon leur proportion de surface | Alpha prémultiplié. Mêmes opérations pour la couleur et l'alpha |
| L'œil perçoit la luminosité de façon presque logarithmique | Enregistrement en sRGB, décisions de direction et de contour sur un plan guide en luminance gamma |
| Le spectre de puissance des images naturelles est d'environ $`1/f^2`$ (énergie à peu près égale par octave) | Estimation des octaves manquantes de la restauration de texture : intensité de bande de l'original × $`\sqrt{\log_2 L}`$ |
| Le grain de pellicule est fait de fines particules placées au hasard | La restauration de texture est un grain qui n'ajuste que la quantité de texture. L'emplacement et la forme de la texture ne figurent pas dans l'original |
| L'œil est sensible aux marches (bandes) sur de grandes surfaces, et peu sensible à un bruit très fin | Tramage 8 bits : déplace l'erreur de quantification basse fréquence vers un bruit haute fréquence |
| La plage de couleurs reproductibles (gamut) diffère selon les écrans et les appareils photo | Le profil colorimétrique de l'original est lu ; traitement et enregistrement avec un canevas P3 et un profil P3 |
| L'estimation qui minimise l'erreur est la moyenne des vérités possibles | Restauration apprise : le réseau donne la moyenne des originaux qui produisent la même entrée. Les détails qu'on ne peut pas connaître restent à la moyenne et ne sont pas inventés |
| Les statistiques des images restent les mêmes quand on les retourne ou qu'on échange largeur et hauteur | Moyenne des orientations : l'entrée est fournie au réseau sous 8 retournements et transpositions, puis les sorties sont remises en place et moyennées. Les erreurs qui diffèrent selon l'orientation s'annulent |
| Une scène grise ne donne aucun indice de couleur | Alignement des gris : si le champ récepteur (15×15 pixels de l'original autour) est entièrement gris, le résultat est gris aussi |
| La moyenne d'une cellule est fixée par l'observation, les variations à l'intérieur de la cellule sont incertaines | L'estimation à erreur minimale aplatit l'intérieur des cellules, et une grille de cellules subsiste (il en va de même pour un agrandisseur par moindres carrés linéaires). Effacement de la grille de cellules en 「Perception」 seulement |

---

## 6. Architecture

### Fichiers et environnement d'exécution

L'outil entier tient dans un seul fichier, `upscaler.html` (environ 7 200 lignes, environ 3 Mo avec les poids), contenant le HTML, le CSS et le JavaScript. Il n'y a ni bibliothèque externe ni serveur. Les quatre jeux de poids de la restauration apprise et le noyau WebAssembly des convolutions sont eux aussi embarqués dans le fichier en base64, et rien n'est contacté pendant l'exécution. Seule la police de l'interface (IBM Plex Sans KR) est téléchargée depuis Google Fonts ; à défaut, la police système est utilisée. `CompressionStream` sert à l'enregistrement PNG en flux, les Web Workers au calcul parallèle et WebAssembly SIMD aux convolutions de la restauration apprise ; en l'absence de l'un d'eux, on se replie sur le chemin plus lent correspondant. La version JS utilisée en l'absence de WebAssembly SIMD est seulement plus lente, et son résultat est identique au bit près. Si l'appareil est en mode sombre, un thème sombre est utilisé. L'aide, le manuel et l'article pour développeurs sont trois fichiers distincts, `help.html`, `instruction.html` et `paper.html` (générés par `docs/build_docs.py` dans le dépôt de développement à partir de `docs/help.md`, `docs/instruction.md` et de l'original coréen de ce README, avec les formules en MathML). Placés dans le même dossier que `upscaler.html`, ils s'ouvrent avec le petit bouton 「?」 à l'extrême droite de la barre supérieure.

### Composition

| Couche | Fonctions principales | Rôle |
|---|---|---|
| Espace colorimétrique | `S2L`, `L2S`, `enc16Linear` | Tables sRGB ↔ lumière linéaire, encodeur 16 bits |
| Moteur | `ENGINE_FACTORY`, `PORT` | Calcul pur commun au thread principal et aux workers |
| Interpolation | `dcciStageMulti`, `ediUpsample`, `resample2D`, `interpRegion` | DCCI, rééchantillonnage par noyau |
| Restauration apprise | `cnnSetModel`, `cnnForward`, `cnnRect0`, `cnnDegrid`, `cnnRegion`, `straightPlanes`, `cnnKeyFor`, `CNN_WASM`, `CNN_MODELS` | Enregistrement des poids, réseau convolutif (WebAssembly SIMD · JS), moyenne des orientations et alignement des gris, effacement de la grille de cellules, adaptation du facteur, couleur droite, choix du modèle |
| Source floue | `softShrink`, `softRestore`, `softItem`, `softMeasure`, `softFeatures`, `softDecide`, `autoSoft`, `SOFT_RULE` | Réduction à la taille contenue, restauration par le réseau, détection de 「Auto」 |
| Contraintes | `cellRange`, `clampRegion`, `consistencyCorrectPlanar` | Plage par cellule, cohérence (Thomas) |
| Restauration | `estimateNoise`, `sdctDenoise`, `qcsLuma`, `guidedFilter`, `restoreTile`, `richardsonLucy`, `denoise`, `deblock` | Bruit, JPEG, flou |
| Contours | `edgeField`, `antialiasRegion`, `crispFields`, `steepenRegion`, `pixelTile` | Lissage directionnel, retracé, pixel art |
| Tuiles | `renderTile`, `tileJob`, `cropRectFor`, `outMarginFor` | Calcul d'une tuile, planification des marges |
| Préparation de l'original | `prepareSource`, `dctRestorePool` | Corrections à la résolution d'origine, étapes intermédiaires de l'agrandissement par étapes |
| Parallélisme | `initPool`, `poolRun`, `runLimited` | Pool de workers, file d'attente, limite du nombre de fragments simultanés |
| Cache | `tcGet`, `tcPut`, `tcMax`, `srcGet` | LRU des tuiles de résultat, 2 originaux préparés |
| Auto | `analyzeImage`, `autoClassify`, `autoFine`, `AUTO_FINE`, `autoPick`, `AUTO_BIG`, `autoAA`, `autoStage`, `AUTO_CNN`, `autoCnn`, `AUTO_POP`, `applyAutoPop`, `pickAutoScale`, `renderBudget` | Analyse, classification (9 classes, classes fines et familles), réglages, adoption de la restauration apprise, configuration de perception, facteur |
| Traitement des couleurs | `estimateWB`, `colorAuto` | Balance des blancs |
| Tramage 8 bits | `ditherTile`, `srgbF` | Tramage IGN déterminé par les coordonnées |
| Perception | `addPop`, `popMargin` | Augmentation de la pente des contours et du contraste local, marge de résultat |
| Texture | `texFields`, `texNoise`, `addTexture`, `texMargin` | Intensité de texture de l'original, bruit de bande, ajout de la seule part manquante |
| Gamut | `P3_OK`, `sniffWideGamut`, `iccIsWide`, `displayP3Icc`, `p3IccpChunk` | Détection du gamut large, canevas P3, profil P3 |
| Enregistrement | `createPngEncoder`, `exportPng`, `exportViaCanvas`, `saveAll` | PNG par lignes de tuiles, enregistrement groupé |
| Écran | `render`, `drawTiles`, `detectSubjects` | Vue de comparaison, cadre du sujet |

### Flux de données et cache

Chaque image conserve séparément son canevas d'origine, sa grille et sa qualité JPEG, son modèle de bruit (calculé une fois, au premier besoin), son cadre du sujet et ses réglages. Chaque résultat contient un instantané des réglages au moment de sa création ; même si les réglages changent ensuite, l'enregistrement et le recalcul donnent les mêmes valeurs que ce résultat.

Les tuiles de résultat sont conservées dans un cache LRU. La limite du cache est de 60 % du budget mémoire ; si la création d'un canevas échoue réellement, 80 % de la taille du cache à ce moment est mémorisé comme limite de l'appareil. Pour le facteur choisi par le facteur automatique, la limite est encore abaissée selon les conditions de garantie. Pour un résultat qui ne tient pas entièrement dans le cache, seule la moitié du cache est calculée d'abord, en partant du centre, et le reste est calculé quand il apparaît à l'écran ou à l'enregistrement. Une tuile visible pas encore calculée est remplacée provisoirement par l'original agrandi, et son calcul est confié en arrière-plan.

### Déterminisme : écran = résultat enregistré

L'écran, l'enregistrement et le recalcul utilisent tous le même `renderTile`. Les traitements qui regardent les voisins (interpolation, cohérence, masque flou, lissage directionnel, retracé) calculent une marge supplémentaire du rayon nécessaire puis la rognent, et la grille des blocs DCT et le champ de directions sont fixés en coordonnées globales. Le résultat est donc le même quels que soient la taille et l'ordre des tuiles et le nombre de workers. Même en découpant finement en tuiles de 64 px, les jointures restent à au plus 1 niveau, et deux calculs avec les mêmes réglages diffèrent de 0 ([9.1](#91-invariants)).

Il en va de même pour la restauration apprise. Un pixel du résultat n'est déterminé que par les 15×15 pixels de l'original qui l'entourent, en coordonnées absolues ; la jointure entre tuiles vaut donc 0. L'ordre de calcul est lui aussi fixé d'une seule façon, si bien que la version WebAssembly et la version JS sont identiques au bit près et que les valeurs des workers, du thread principal et de l'enregistrement sont toutes les mêmes ([4.22](#422-restauration-apprise-petit-réseau-convolutif)). L'ordre d'addition de la moyenne des orientations est fixe lui aussi ([4.23](#423-moyenne-des-orientations)), et la décision de l'alignement des gris comme l'effacement de la grille de cellules ne regardent que des valeurs en coordonnées absolues ([9.1](#91-invariants)).

---

## 7. Problèmes et solutions

### Qualité d'image

| Problème | Cause | Solution |
|---|---|---|
| Liseré blanc autour des contours (ringing, halo) | Les lobes négatifs du noyau créent des extrema absents de l'original | Écrêtage aux 4 voisins de DCCI, contrainte de plage par cellule, limiteur à coude du masque flou |
| Le résultat réduit diffère de l'original | Même si l'interpolation passe par les échantillons de l'original, la moyenne de surface ne correspond pas | Résolution exacte de la correction de cohérence à la résolution d'origine (Thomas) |
| La cohérence et la plage par cellule se cassent mutuellement | En satisfaire une fait dévier l'autre | Deux projections alternées |
| Bavure de couleur sur les bords semi-transparents (erreur de composition jusqu'à 29 niveaux) | L'alpha et la couleur subissaient des opérations différentes | L'alpha subit les mêmes opérations que la couleur (0,1 à 4 niveaux) |
| L'agrandissement par étapes dégrade au contraire (−0,4 à −0,8 dB) | La référence de la plage par cellule et de la cohérence était l'image intermédiaire | Référence ramenée à l'original (+0,03 à 0,06 dB) |
| Les marches de l'original réapparaissent sur les dessins au trait | La cohérence traite les marches de l'original comme la bonne réponse | Retracé et lissage directionnel pour les dessins au trait et logos ; la recherche décide par type si la cohérence est utilisée |
| Les traits fins ondulent | Le retracé à l'isoligne de 50 % ne conserve pas la densité des traits plus fins qu'un pixel | Mesure de la largeur des traits par densité intégrée, traits fins laissés tels quels |
| Erreurs de direction de DCCI dans le bruit | Le bruit perturbe les variations directionnelles | Ajout d'un plancher de bruit $`n_{\mathrm{off}}`$ aux variations (σ d'Immerkær) |
| Texture prise pour du bruit et effacée | Les blocs texturés gonflent le spectre de bruit | Plafond par plancher de bruit PCA, sélection sur les seules hautes fréquences |
| La restauration JPEG efface jusqu'aux détails du fichier | Le débruitage seul ne connaît pas les coefficients d'origine | Projection sur les intervalles de quantification (QCS) |

### Couleur

| Problème | Cause | Solution |
|---|---|---|
| Les préréglages modifiaient aussi les couleurs | Autrefois, la balance des blancs faisait partie des préréglages | Traitement des couleurs séparé en fonction distincte, 0 par défaut, uniquement via le bouton 「Couleurs auto」 |
| Chat roux et coucher de soleil pris pour une dominante | Un seul estimateur (la moyenne) était utilisé | Consensus de trois estimateurs (sur 54 paires, forte dérive de couleur 13,9° → 4,0°) |
| Les frontières sombres s'empâtent | Interpolation dans l'espace gamma | Calcul en lumière linéaire |
| Les photos de téléphone deviennent ternes après agrandissement | Le canevas sRGB écrasait les couleurs Display P3 dans le sRGB (rouge P3 : 234,51,35 en valeurs P3) | Lecture du profil de l'original, traitement sur canevas P3 et enregistrement avec un profil P3 (cICP·iCCP) (v1.1.0) |
| Bandes en escalier dans les ciels fortement agrandis | Les bandes de l'arrondi 8 bits s'élargissent du facteur | Tramage déterminé par les coordonnées (v1.1.0) |
| Points blancs dans les coins et zones sombres quand la texture est ajoutée | L'intensité de bande des structures fortes et étroites est élevée, et dans les zones sombres une même variation est relativement plus grande | Érosion 5×5 de l'intensité de texture, variation par pixel limitée à ±40 % de la luminosité (√) |
| Avec 「Calculer en lumière linéaire」 désactivé, la texture déborde d'un facteur 1,8 | Les valeurs gamma étaient prises pour de la lumière linéaire, et √ puis le carré étaient appliqués une fois de trop | En mode gamma, l'axe de luminosité reste en valeurs gamma et le rapport n'est pas élevé au carré. R sur 12 photos : 2,24 avant correction, 1,32 après (mode lumière linéaire 1,22, v1.1.1) |
| La texture modifie la teinte des couleurs claires et saturées | Même avec le même rapport sur les trois canaux, seul le plus grand canal est écrêté à la limite | Rapport d'éclaircissement limité par la marge du plus grand canal (alpha·1). Rouge clair à 4× : variation maximale du rapport de couleur linéaire 14,0 % → 2,9 % (niveau de la quantification 8 bits, v1.1.1) |
| L'intensité de texture déborde sur les entrées propres et manque sur les entrées dégradées | La bande la plus fine est la première rognée par le flou et le JPEG | Mesure sur la bande une octave plus bas, soustraction des hautes fréquences déjà présentes dans le résultat et ajout de la seule part manquante |

### Stabilité et entrées/sorties

| Problème | Cause | Solution |
|---|---|---|
| L'application se fige dès le démarrage | `updateSizeNote`, appelée au démarrage, lisait un global `let` déclaré plus tard : erreur TDZ | Ces globaux sont déclarés avec `var` ou placés en tête |
| Une mesure terminée en retard s'applique à une nouvelle image | Concurrence entre mesures asynchrones | Numéro de requête automatique `AUTO_SEQ` et vérification `alive()` |
| Un grand canevas reste vide sans exception | Limite de surface cachée du navigateur | Si le canevas de l'original est entièrement transparent, l'original est lu directement par fragments de 1024² pour vérifier s'il contient des pixels visibles ; à l'assemblage pour l'enregistrement, un pixel visible du résultat est recherché et la même position du canevas est vérifiée, puis la limite est mémorisée. Détecte aussi une image où un seul point est visible (v1.1.1 ; auparavant seul le pixel en bas à droite était examiné, et s'il était transparent à l'origine, rien n'était détecté) |
| Le gamut large d'un AVIF était détecté comme sRGB | La première boîte colr du fichier était utilisée, or elle pouvait appartenir à une vignette | Seule la colr rattachée à l'image principale via `pitm`·`ipma`·`ipco` est considérée (v1.1.1) |
| Le gamut large d'un PNG était détecté comme sRGB | La lecture s'arrêtait si un chunk sRGB ou iCCP précédait le cICP | Tous les chunks de couleur avant IDAT sont examinés, puis cICP > iCCP > sRGB. Si les primaires cICP sont non spécifiées (2) ou un numéro réservé, iCCP est utilisé (v1.1.1) |
| 「Agrandir par étapes」 modifié juste après l'ouverture d'une image revenait en arrière | La mesure qui fixe la valeur initiale de la case se terminait en retard et l'écrasait | Un numéro (`STAGE_SEQ`) est incrémenté chaque fois que l'utilisateur ou 「Auto」 décide, et la mesure n'est pas appliquée s'il diffère de celui du début de la mesure ou si les conditions ont changé (v1.1.1) |
| Bavure de couleur sur les bords et jointures entre tuiles pour les images transparentes agrandies par étapes | Aux étapes intermédiaires, seul l'alpha passait par un rééchantillonnage ordinaire | L'alpha subit les mêmes opérations que la couleur (couleur des bords DCCI 4× : maximum 19 à 38 → 1 à 4 niveaux, jointure du logo 206 → 1, v1.1.1) |
| Le décodage des gros fichiers ne se termine pas | Cas où ni `onload` ni `onerror` n'arrive | Les trois chemins sont essayés tour à tour avec un délai proportionnel à la taille |
| Environnement où les workers sont bloqués | Politique de sécurité | Vérification de réponse de 5 secondes, puis thread principal |
| Dépassement de mémoire à cause d'un grand résultat | Canevas du résultat complet | Cache de tuiles et PNG en flux |
| Changer le facteur après 「Auto」 désaccorde les réglages | 「Auto」 décide en fonction de ce facteur | Avertissement via `AUTO_LAST` et invitation à cliquer de nouveau |
| La validation sur entrées propres était traitée comme une entrée JPEG | Le script de validation transmettait la qualité JPEG 85 même pour les entrées propres | Nouvelle validation sans information JPEG, valeurs de recherche des logos et bandes dessinées réservées aux entrées JPEG (v1.1.0) |

### Restauration apprise et Auto

| Problème | Cause | Solution |
|---|---|---|
| De la couleur déteint sur le résultat d'une photo grise (écart R·G·B jusqu'à 8 niveaux avec le réseau 2× · jusqu'à 18 niveaux avec le réseau 4×) | Le réseau a appris sur des images en couleur et produit, même pour une entrée grise, des valeurs différentes selon le canal | Alignement des gris : dans les cellules dont le champ récepteur (15×15 pixels de l'original autour) est entièrement gris, les trois canaux sont remplacés par leur moyenne (écart entre canaux 0). Les cellules touchées par de la couleur restent telles quelles ([4.24](#424-alignement-des-gris)) |
| Regardé en grand, le résultat montre une légère mosaïque à l'échelle du pixel de l'original (entrée JPEG 4×, indice de grille G 1,42, bicubique 1,18) | L'estimation qui minimise l'erreur réduit les variations à l'intérieur de la cellule, que l'observation ne fixe pas. Ce n'est pas un apprentissage insuffisant (agrandisseur par moindres carrés linéaires : 1,85) | Effacement de la grille de cellules uniquement quand l'objectif est 「Perception」 et que l'intensité de perception est supérieure à 0 % (seuil 5 niveaux, G 1,42 → 1,15, PSNR −0,02 dB). Tout effacer sans seuil fait fortement baisser le PSNR ; seules les petites composantes sont donc effacées. En 「Précision」, le résultat du réseau reste tel quel ([4.25](#425-effacement-de-la-grille-de-cellules), [9.13](#913-alignement-des-gris-et-effacement-de-la-grille-de-cellules)) |
| À la frontière semi-transparente d'une forme d'une seule couleur, la couleur s'écarte de 44 niveaux | La couleur prémultipliée était fournie au réseau. Le réseau étant non linéaire, les bords de la couleur et de l'alpha se redressent différemment | La couleur droite et l'alpha sont fournis séparément au réseau (0 niveau). La couleur des zones transparentes est remplie en étalant la couleur du pourtour sur R+3 pixels ([4.22](#422-restauration-apprise-petit-réseau-convolutif)) |
| Appliquer la cohérence et la plage par cellule après le réseau dégrade (entrée propre 4×, cohérence −0,362 dB · plage par cellule −1,142 dB · les deux −1,423 dB) | Ces deux contraintes servent à attacher le résultat de l'interpolation à l'original. Le résultat du réseau, même sans elles, est presque identique à l'entrée une fois réduit de nouveau ([2.1](#21-agrandir-ne-crée-pas-dinformation)) | Le préréglage 「Restauration apprise · petit réseau de neurones」 désactive la cohérence, la plage par cellule, l'accentuation et le lissage ([9.12](#912-restauration-apprise--choix-de-conception)) |
| Les poids pour JPEG appris sur la seule condition du banc d'essai (flou σ 0,6 · JPEG 85) s'effondrent dans les autres conditions (4×, JPEG 95 · sans flou −0,45 dB, JPEG 75 · flou σ 0,9 +0,31 dB) | Ils étaient ajustés à une seule dégradation | Apprentissage en mélangeant le flou (σ 0 à 0,9) et la qualité (55 à 98), avec la qualité fournie en entrée (+2,74 dB · +1,59 dB). Dans la condition du banc d'essai, 0,34 dB sont cédés (+2,87 → +2,53 dB) ([9.12](#912-restauration-apprise--choix-de-conception)) |
| Utilisés sur une entrée JPEG, les poids pour images propres font moins bien que l'Auto précédent (4× −0,076 dB, 18/62, erreur de direction des contours 22,48° → 24,10°) | Un réseau qui n'a vu que des images propres prend les traces de compression pour des détails de l'image et les renforce | Des poids distincts pour images propres et pour JPEG sont embarqués, et les poids pour JPEG sont utilisés pour les fichiers JPEG |
| La classification vacille quand 「Auto」 est lancé sur un fragment (sur des fragments de 96 px, peintures 15/15 · dessins 11/16 classés en photo) | Un fragment ne contient pas les indices de l'image entière | La référence du banc d'essai traite les fragments avec les réglages fixés en lançant 「Auto」 sur l'image entière ([9.11](#911-restauration-apprise--banc-dessai-sur-images-réelles)) |
| Remplacer la décision à 9 classes par celle du classifieur réappris sur les nouvelles données dégrade le chemin du moteur (−0,403 dB en moyenne sur les 248 cas de validation du banc d'essai sur images réelles, 90 dégradés parmi les 124 cas dont le type a changé) | Les préréglages et les valeurs de recherche sont calés sur l'ancienne décision | Le classifieur à 9 classes est laissé tel quel. Le classifieur fin à 12 classes et par familles réappris ne sert qu'à choisir la famille de poids et la configuration de perception ([9.14](#914-classifieur-fin-et-par-familles)) |
| Les votes du jury de perception suivent la position et non le candidat (sur les planches à quatre cases, à 2× A 36 % · C 39 % · B 14 % · D 11 %, à 4× C 68 %) | Quand ils ne peuvent pas départager, les juges choisissent la case à côté (A) ou en dessous (C) de la référence | Les candidats sont répartis également entre les positions (équilibrage des positions) et le poids des votes est corrigé par le taux de victoire de chaque position (correction de position). Avec la correction, le premier du 2e tour à 2× change pour 13 fragments sur 24 ([9.15](#915-jury-de-perception)) |
| Une image déjà agrandie reste floue même agrandie davantage par la restauration apprise (image agrandie 2× en bicubique : 0,06 dB d'écart avec Catmull-Rom sans correction) | Le réseau a appris sur des entrées nettes pixel par pixel. Il prend les pentes douces d'une entrée floue pour la forme de l'original | Restauration des sources floues : on réduit d'abord à la taille réellement contenue, puis on restaure par le réseau. Sur les mêmes images, réduites de ½ puis restaurées : +1,64 dB (52 images sur 61 d'exploration) |
| La détection des sources floues varie avec la taille de l'image (une image 1920×1080 agrandie 2× est toujours jugée « nette ») | La position des fragments de détection était arrondie après une division régulière, donc la grille de réduction dans le fragment était décalée d'un pixel par rapport à celle de l'image (κ₂ 0,1 → 0,5–0,9). Les images de la simulation n'ayant qu'un fragment, le défaut ne se voyait pas | La position des fragments est un multiple de 48 (grille de mesure = grille de réduction) |
| Même en arrêtant 「Auto」 en cours de route, la valeur de 「Restauration des sources floues」 fixée à la main était effacée, et le bouton restait verrouillé jusqu'à la fin de la mesure | La valeur était effacée avant d'être mesurée, et la mesure interrompue allait jusqu'au bout | La valeur n'est changée qu'après la mesure complète, et la mesure vérifie l'annulation à chaque fragment |
| Quand l'original préparé est réutilisé à un autre facteur, le rayon automatique de l'accentuation est celui du facteur précédent (jusqu'à v1.3.1 ; la même image passée à 2× puis à 4× : rayon 0,84, valeur juste 1,68) | La clé du cache ne contient pas le facteur, mais le rayon était fixé d'après la valeur de « l'étape » contenue dans le cache | Le rayon est recalculé au facteur actuel. Le premier résultat calculé est inchangé, seul le cas réutilisé varie, de 1 niveau au plus |
| La ligne d'intensité de perception était visible même en 「Précision」 (jusqu'à v1.3.1) | `label.row{display:block}` écrasait l'attribut `hidden` | `label.row[hidden]{display:none}` |

---

## 8. Optimisation

Les optimisations de vitesse n'ont été introduites que lorsque la sortie reste identique à l'octet près. Les sorties 16 bits et les statistiques de 134 combinaisons de réglages sont comparées à la version de référence (`tests/engine_regression.js`). Exception : la table de grille interne DCCI, première ligne du tableau ci-dessous. C'est un compromis retenu après mesure, qui modifie légèrement la sortie (±0,007 dB) en échange de vitesse ; la version de référence actuelle est postérieure à l'introduction de cette table.

| Optimisation | Contenu | Effet |
|---|---|---|
| Table de grille interne DCCI | À 6, 8 et 12×, grille 4× au lieu de 8×. Moins de ±0,007 dB sur 25 préréglages × 1 800 paires | 25 à 30 % plus rapide |
| Partage des poids directionnels DCCI | Calculés une fois sur le plan guide et utilisés pour tous les canaux | |
| Cache de plage par cellule | Minima et maxima par cellule calculés une seule fois par plan de canal | |
| Regroupement des canaux pour la cohérence | Empreintes, coefficients et poids d'interpolation partagés sans copier les plans de canal dans un tableau entrelacé | |
| Total | 1024×768 → 4×, 「Standard」(표준) | 13,9 s → 12,0 s, 134 combinaisons identiques à l'octet |
| WebAssembly SIMD pour les convolutions de la restauration apprise | Quatre canaux de sortie regroupés dans un vecteur. L'ordre des additions de chaque canal étant inchangé, identique au bit près à la version JS (float32) | Sur un cœur, 0,2 à 0,5 → 3 à 16 GMAC/s |

Par ailleurs, la gaussienne est approchée par trois flous en boîte (méthode de Kutskir), les poids de luminosité du filtre bilatéral sont tabulés, et les bandes 16 bits sont recalculées par 128 lignes pour économiser la mémoire. La grille 4× a aussi été essayée jusqu'à 2×, mais bien que la moyenne ait gagné +0,013 dB, les cas dégradés (24 %) étaient plus nombreux que les cas améliorés (21 %) et le temps doublait ; elle n'a donc pas été retenue.

Le principe de n'introduire une optimisation que si la sortie est identique à l'octet près vaut tel quel pour la restauration apprise. GMAC/s désigne un milliard de multiplications-additions par seconde. Le noyau WebAssembly (`research/wasm/conv.c`) calcule dans le même ordre que la version JS ([4.22](#422-restauration-apprise-petit-réseau-convolutif)) et n'utilise pas la multiplication-addition fusionnée. En effet, la fusion supprime un arrondi et les valeurs changent. L'identité des deux versions est vérifiée sur une couche de convolution (`research/wasm/bench_conv.js`, 0 valeur dont les bits diffèrent), puis sur le chemin de traitement de l'application, à l'octet près sur la sortie 16 bits (`tests/cnn_engine.js` ②).

Les goulots d'étranglement restants sont l'interpolation DCCI (par canal), la correction de cohérence et le rééchantillonnage. Il est difficile de les réduire nettement sans modifier la sortie. La restauration apprise, elle, représente en soi une grande quantité de calcul. Le réseau 4× effectue environ 126 000 multiplications-additions par pixel de l'original, et avec la moyenne des orientations ce nombre est multiplié par le nombre d'orientations, soit 8 fois à 8 orientations. Pour aller plus vite, abaissez la moyenne des orientations à 「1 orientation (rapide)」(1방향 (빠름)).

---

## 9. Validation

### 9.1 Invariants

`tests/verify_suite.js` charge le script de l'application tel quel dans un faux DOM et exécute jusqu'au bout le vrai chemin de traitement.

| Élément | Attendu | v1.1.1 |
|---|---|---|
| Jointures entre tuiles (29 préréglages, tuiles de 64 px) | 1 au maximum | Toutes à 1 au maximum |
| Jointures entre tuiles de l'agrandissement par étapes (lanczos3 4×·edi 2×·pixelart 4×) | 0 | 0 · 0 · 0 |
| Déterminisme (5 préréglages calculés deux fois) | 0 | 0 |
| Identité à 1× sans traitement | 0 | 0 |
| Exactitude au bit du plus proche voisin 3× | 0 valeur divergente | 0 |
| Conservation du noir et blanc (écart maximal R·G·B sur 29 préréglages) | 0 | 0 |
| Couleur des bords alpha (alpha d'au moins 5 %) | 4 au maximum | 4 |
| Couleur des bords alpha et jointures entre tuiles de l'agrandissement par étapes 4× (photo·logo × lanczos3·edi) | 4 au maximum · 1 au maximum | 4 · 0, 0, 1, 1 (v1.1.0 : couleur 22 à 38, jointure du logo 206) |
| Aller-retour de la table de lumière linéaire (256 niveaux) | 0 divergence | 0 |

Les invariants sont mesurés avec le tramage 8 bits activé (par défaut). Hormis l'élément alpha de l'agrandissement par étapes, ils sont identiques à ceux de la v1.0.0. Le 29 du tableau est le nombre de préréglages d'agrandissement (hors les quatre préréglages de correction seule · 1×) et vaut jusqu'à la v1.3.1. En v1.4.0, le préréglage 「Restauration apprise · petit réseau de neurones」 s'y ajoute, ce qui fait 30 préréglages d'agrandissement, et le test parcourt les 30 (le texte affiché par le test indique toujours 29). Depuis l'ajout de l'alignement des gris, la conservation du noir et blanc vaut 0 avec ce préréglage aussi ([4.24](#424-alignement-des-gris)). Les invariants de la restauration apprise (concordance avec l'implémentation de référence, jointures entre tuiles, déterminisme, alpha, alignement des gris) sont vérifiés à part par `cnn_engine.js`. Voici les autres tests.

| Test | Contenu | v1.4.3 |
|---|---|---|
| `e2e_presets.js` | Traitement de 8 préréglages + enregistrement 8 et 16 bits | ✓ 8, 45,711 · 239,731 bytes (en 8 bits, +5 % par rapport aux 43,446 de la v1.0.0 à cause du tramage) |
| `engine_regression.js` | Comparaison des sorties 16 bits et statistiques de 134 combinaisons avec la version de référence | 134/134 identiques à l'octet |
| `worker_test.js` | Tuile du worker = calcul principal | Identiques à l'octet |
| `alpha_probe.js` | Erreur de couleur des bords semi-transparents par préréglage | |
| `e2e_autoscale.js` | Facteur automatique : avec un budget de 600 Mo, 512²·800×600 → 8×, 4000×3000 → 2×. Avec le plus proche voisin et DCCI en trois étapes (texture activée), la garantie tient même après 「Auto」, et le facteur supérieur n'est pas garanti avec les réglages 「Auto」 de ce facteur (6 cas). 4000×3000 avec classification fixée dans l'interface, 「Auto」 depuis 1.25× → 2× | 4000×3000 donnait 4× en v1.1.0. À 4×, le résultat fait 192 MP et le seul PNG compressé accumule jusqu'à environ 300 Mo : ce n'est pas garanti. Dans le cas de l'interface, les versions antérieures à v1.1.1 restaient à 1.25× avec 「Aucune garantie」(보장 없음) |
| `e2e_auto_stale.js` | Avertissement en cas de changement de facteur après Auto ; lancement verrouillé pendant Auto (déverrouillé à 100 %) ; avis quand un préréglage est choisi après Auto, et la mesure en cours s'arrête | ✓ 2 (v1.2.1 : les deux ✗) |
| `e2e_stage_force.js` | Activation forcée de l'agrandissement par étapes et voyant, conservation des changements de l'utilisateur pendant la première mesure | ✓ 2 (v1.1.0 écrasait les deux) |
| `blank_canvas.js` | Détection des canevas vides : 6 cas de lecture de l'original, 4 cas d'enregistrement par canevas | ✓ 10 (v1.1.0 manquait 4 cas : coin inférieur droit transparent, un seul point visible) |
| `gamut_sniff.js` | Détection du gamut large : 5 cas de colr de l'image principale AVIF, 4 cas d'ordre des chunks de couleur PNG, 5 cas de métadonnées ou boîtes de plus de 2 Mo avant l'information de couleur (XMP étendu JPEG, chunks texte PNG, mdat AVIF avant meta), 4 cas de numéros de primaires cICP (non spécifié·réservé·sRGB) | ✓ 18 (v1.1.0 en ratait 10) |
| `dither_probe.js` | Indicateur de bandes du tramage 8 bits | [9.7](#97-tramage-8-bits) |
| `texture_seam.js` | Texture activée : jointures, déterminisme, noir et blanc, teinte des couleurs claires | Jointure maximale 1 (comme avec la texture désactivée), 0 entre deux calculs, 0 en noir et blanc, variation du rapport de couleur du rouge clair 2.9 % (v1.1.0 : 14.0 %) |
| `pop_seam.js` | 「Perception」 : jointures de tuiles · déterminisme · niveaux de gris · absence de halo (dans la plage du voisinage du résultat Précision) · mode gamma · teinte des couleurs vives · frontières où seule l'opacité change | Jointure au plus 1 (comme Précision), 0 entre deux calculs, niveaux de gris 0, au plus 0,9 niveau au-delà de la plage du voisinage (arrondi 8 bits), variation du rapport de couleur du rouge vif 2,8 %, écart de couleur aux frontières d'opacité au plus 1 (24 avant la correction, 18 sur un dégradé blanc) |
| `p3_browser.js` | Préservation des couleurs P3 dans un vrai Chromium (primaires et couleurs mélangées, y compris la simulation d'environnements où les images blob: sont bloquées et où `createImageBitmap` convertit en sRGB) | [9.9](#99-display-p3) |
| `build_docs.py --check` | `help.html`, `instruction.html` et `paper.html` correspondent-ils à leurs sources (`docs/*.md`, README) ; liens internes et formules | à jour ✓ |
| `docs_browser.js` | Dans un vrai Chromium : bouton 「?」 de l'application et touche <kbd>?</kbd> → aide dans un nouvel onglet, onglets en haut des trois documents, 376 liens internes, 386 formules en MathML, aucun débordement à 390 px, ressort du repère d'onglet | ✓ 13 |
| `view_pixels.js` | L'original agrandi à l'écran (original seul, côté gauche de la comparaison, remplissage avant les tuiles) est-il la B-spline cubique de l'application (damier noir et blanc, comparé à des valeurs calculées à part), sans marche de pixel ; canevas 1:1 à un rapport de pixels de 3 | ✓ 8, écart max ≤ 1 (v1.3.0 : plus de 110 avec l'interpolation du navigateur) |
| `cnn_engine.js` | Noyau de restauration apprise : ① au plus 1 niveau d'écart en 8 bits avec l'implémentation de référence de recherche (même calcul que le programme d'apprentissage) ② version WebAssembly = version JS (octets de la sortie 16 bits identiques) ③ jointure 0 quel que soit le découpage en tuiles ④ déterminisme (0 entre deux calculs) ⑤ bords alpha (opaque là où c'est opaque, transparent là où c'est transparent, pas de bavure de couleur, les zones à alpha très faible gardent leur couleur) ⑥ aux facteurs différents de celui du réseau (1,5× · 6× · 8×), la moyenne en lumière linéaire est égale au résultat au facteur du réseau ⑦ moyenne des orientations à 4·8 orientations = moyenne de l'implémentation de référence retournée et transposée (à 1 niveau près), jointure 0 ⑧ effacement de la grille de cellules (à 1 niveau près de valeurs calculées à part, l'indice de grille diminue, en 「Perception」 seulement) ⑨ alignement des gris (image grise → résultat gris : 1·8 orientations, 2·3·6×, 「Perception」, alpha. Pour une image mêlant gris et couleur, côté gris seulement, jointure 0) | ✓ 50 |
| `cnn_browser.js` | Restauration apprise dans un vrai Chromium : choix du noyau et de la moyenne des orientations et notes associées, exécution à 4× avec le préréglage 「Restauration apprise · petit réseau de neurones」, tuiles des workers = calcul principal, version WebAssembly du thread principal = version JS, résultat du navigateur = résultat de Node | Réussi (les trois comparaisons identiques à l'octet) |
| `e2e_auto_cnn.js` | 「Auto」 et restauration apprise : ① une case absente de la table d'adoption n'est pas choisie ② fichier JPEG + case retenue : choisie, autres corrections et agrandissement par étapes désactivés ③ image propre : seulement si la mesure sur l'image est meilleure ④ 6·8× choisis s'ils sont dans la table ; 12× et les autres formats compressés avec perte (WebP, AVIF, etc.) ne sont pas choisis ⑤ le calcul des tuiles va jusqu'au bout avec les réglages choisis ⑥ famille de poids (poids spécialisés seulement si la confiance est d'au moins 0,7, que les poids spécialisés de la case sont embarqués et qu'ils ont été retenus) ⑦ configuration de perception (en 「Perception」 seulement, avec la restauration apprise seulement, `cfg.pop` = 0 si l'intensité est de 0 %) ⑧ les réglages modifiés par l'utilisateur pendant la mesure sont conservés | Réussi |
| `soft_engine.js` | Moteur de restauration des sources floues : moyenne de surface de la réduction (facteurs fractionnaires compris) et taille, taille du résultat et jointures entre tuiles des deux chemins (en une fois, restaurer puis agrandir), déterminisme, alpha, clé, part retirée et statistiques à 1×, résultat d'un original mis en cache réutilisé à un autre facteur = résultat calculé de nouveau | ✓ 21 |
| `e2e_auto_soft.js` | Détection des sources floues de 「Auto」 : les images nettes et celles dont seule une zone est au point ne sont pas touchées, une image écrasée passe à ½, ce qui est fixé = résultat de la table de règles appliquée séparément, activée seulement à 2× (autres facteurs : message seulement), mémorisation image par image, annulation pendant la mesure · changement de facteur · fermeture, position des fragments multiple de 48 | ✓ 15 |
| `research/wasm/bench_conv.js` | Noyau de convolution seul : comparaison bit à bit des sorties de la version WebAssembly SIMD et de la version JS (float32) sur six formes de couche, vitesse | 0 valeur dont les bits diffèrent, sur un cœur 0,2 à 0,5 → 3 à 16 GMAC/s |

### 9.2 Données

`data/ds` contient 567 originaux répartis en 9 classes. Il contient aussi des variantes créées à partir des mêmes originaux par qualité JPEG, réduction, flou, bruit, simulation de numérisation, etc.

| Type | Photo | Illustration | Peinture | Bande dessinée | Dessin au trait | Document | UI | Logo | Pixel | Total |
|---|---|---|---|---|---|---|---|---|---|---|
| Nombre | 135 | 152 | 36 | 45 | 40 | 55 | 38 | 43 | 23 | 567 |

`data/big` sert à la recherche de restauration poussée (`research/search/prep_big.py`). Pour chaque type, 3 images de recherche et 3 images de validation sont mises à part ; dans chaque original, le fragment de 256 px le plus riche en détails sert de vérité terrain, à partir de laquelle quatre entrées sont créées.

| Condition | Entrée | Vérité terrain |
|---|---|---|
| Dégradation réaliste 2·4·8× | Réduction par surface en lumière linéaire → flou σ0.6 → JPEG 85 (4:2:0) | Fragment de 256 px |
| Entrée propre 4× | Réduction par surface en lumière linéaire seule | Fragment de 256 px |
| Grande image 4× (validation seulement) | Dégradation réaliste des 384 à 512 px centraux | Ce fragment |

La restauration apprise est entraînée et mesurée sur un jeu de données nouvellement rassemblé, `data/learn` (environ 25 Go, conservé hors git et reconstitué en suivant les étapes de `research/learn/README.md`). Les données téléchargées sont uniquement CC0 ou du domaine public. Quelques originaux de `data/ds` y entrent aussi, mais les images d'origine des fragments d'évaluation de `data/big` ont été exclues de l'apprentissage. Les données et le banc d'essai sur images réelles sont décrits en [9.11](#911-restauration-apprise--banc-dessai-sur-images-réelles).

### 9.3 Préréglages graphiques et Auto pour les images dessinées

Les 11 préréglages celluloïd, couleur numérique, affiche, bande dessinée, dessin au trait, document, écriture manuscrite, plan, UI, texte d'écran et logo activent la cohérence ; le lissage directionnel est abaissé à 50 % pour le celluloïd et à 75 % pour la couleur numérique et l'affiche. Ce sont des réglages qui, sur 29 images d'ajustement et 30 images de validation dégradées par flou + JPEG, font gagner 0,2 à 0,6 dB en PSNR·SSIM, tout en maintenant les marches des contours à 45° et autres (erreur de direction) à moins de 10 % de l'état initial. Lorsque 「Auto」 pour les images dessinées a mesuré le lissage directionnel image par image pour le choisir, on a obtenu en moyenne +0,44 dB et une erreur de direction des contours de −8,4 % sur 59 images graphiques.

### 9.4 Recherche de restauration poussée

**Espace.** Noyau 4 × cohérence 2 × plage par cellule 2 × quantité d'accentuation 19 × (rayon, seuil, dépassement, lissage directionnel, retracé, multiplicateur de déconvolution, multiplicateur de bruit, multiplicateur de restauration JPEG, agrandissement par étapes) 10 chacun × multiplicateur du σ de déconvolution 5 = **1,520,000,000,000 combinaisons**.

**Contraintes.** Baisse du SSIM d'au plus 0,003 et erreur de direction des contours d'au plus +10 % par rapport à l'Auto actuel.

**Procédure.** 1 500 tirages aléatoires → réévaluation des 150 meilleurs → descente par coordonnées depuis 4 points de départ (toutes les étapes, jusqu'à convergence) → pour les valeurs collées au bout d'un curseur, élargissement de la plage et nouvelle passe. Environ 55 000 évaluations au total. Le journal (`data/big/search.jsonl`) s'accumule, ce qui permet de reprendre là où on s'est arrêté.

**Validation.** Écart de PSNR (dB) par rapport à l'Auto d'avant l'introduction des valeurs de recherche (préréglage + ajustements mesurés), sur les 3 images de validation mises à part. Seuls les types et facteurs dont la moyenne augmente et où au moins 2 images sur 3 s'améliorent sont retenus. L'ensemble du tableau a été remesuré en v1.1.0 (`research/results/val_v3.json`). L'ancienne validation différait de l'usage réel sur deux points. Premièrement, la qualité JPEG 85 était transmise même pour les entrées propres, si bien que la restauration JPEG s'appliquait à cet Auto servant de référence. Deuxièmement, seul le nombre de qualité était transmis pour les entrées JPEG, sans la table de quantification ni la grille, si bien que la restauration par intervalles de quantification utilisée sur les vrais fichiers JPEG manquait. Après correction de ces deux points, le périmètre retenu n'a changé que pour la condition JPEG des logos et bandes dessinées.

| Type | 2× | 4× | 8× | 4× entrée propre | 4× grande image | Retenu |
|---|---|---|---|---|---|---|
| Photo | +1.73 | +0.36 | +0.19 | +0.94 | +0.89 | 2× et plus |
| Dessin au trait | +1.22 | +1.08 | +0.32 | +0.42 | +1.67 | 2× et plus |
| UI | +0.84 | +0.36 | +0.15 | +0.37 | +0.22 | 2× et plus |
| Bande dessinée | +2.27 | +0.62 | +0.07 | −0.15 | +0.44 | 2× et plus, entrées JPEG seulement |
| Peinture | +2.37 | +1.46 | +0.25 | +1.50 | +1.51 | 2× et plus |
| Document | −0.48 | +0.55 | +0.22 | +0.58 | +0.55 | 4× et plus seulement |
| Illustration | +0.28 | +0.26 | +0.04 | −0.12 | +0.16 | Non utilisé |
| Logo | +2.09 | +3.04 | +1.57 | +0.18 (1/3 images) | +1.36 | 2× et plus, entrées JPEG seulement |

Pour les logos, la nouvelle mesure sur entrées propres n'améliore qu'une image sur 3, et l'erreur de direction des contours atteint +14,8 %, au-delà de la contrainte (+10 %). Sur les entrées passées par JPEG (dégradation réaliste 2·4·8×, grande image 4×), tout passe ; les valeurs ne sont donc utilisées que pour les fichiers JPEG. Pour les bandes dessinées, la moyenne sur les entrées propres remesurées descend à −0,15 dB, d'où la même condition. Les chiffres des photos et peintures sur entrées propres ont baissé mais passent toujours.

### 9.5 Classifieur

L'apprentissage a porté sur 567 images avec les 27 caractéristiques de `research/classifier` (`features2.py`). Les variantes issues d'un même original sont regroupées et la validation croisée se fait par groupe, afin que différentes versions d'une même image ne se retrouvent pas à la fois dans l'apprentissage et dans le test. La précision en validation croisée par groupe est de **92.9%**. Les poids figurent en JSON intégré dans `AUTO_MODEL` de `upscaler.html`, et les décisions en JS concordent avec Python sur 567/567.

Le classifieur à 9 classes reste inchangé en v1.4.0. Le classifieur fin à 12 classes et par familles, réappris sur de nouvelles données avec les mêmes 27 caractéristiques, et la raison pour laquelle il ne remplace pas la décision à 9 classes sont décrits en [9.14](#914-classifieur-fin-et-par-familles).

### 9.6 Traitement des couleurs

Avec la règle de consensus de trois estimateurs, la forte dérive de couleur (angle par rapport au neutre) est passée de 13,9° à 4,0° sur 54 paires de test.

### 9.7 Tramage 8 bits

L'erreur de la sortie 8 bits est mesurée par rapport à la sortie 16 bits du même traitement (`tests/dither_probe.js`). L'indicateur de bandes est la RMS de l'erreur après un flou gaussien σ2 (en pixels du résultat). Les bandes sont une erreur basse fréquence étalée sur de grandes surfaces et survivent au flou, alors que le grain fin du tramage disparaît quand on floute. 20 cas : un dégradé de ciel synthétique et 9 fragments de photos, peintures et illustrations de validation de la restauration poussée, agrandis 4 et 8 fois.

| Indicateur (moyenne de 20 cas, en niveaux) | Arrondi | Tramage | Variation |
|---|---|---|---|
| Indicateur de bandes σ2 | 0.059 | 0.033 | −44% (environ −50 % à 8×) |
| Indicateur de bandes σ4 | 0.040 | 0.017 | −58% |
| RMS globale | 0.245 | 0.340 | +39% |

La RMS globale augmente à hauteur du bruit fin ajouté par le tramage. Même avec le tramage activé, la sortie au plus proche voisin 3× ne présente aucune valeur divergente, et l'écart maximal R·G·B d'une entrée en noir et blanc est de 0.

### 9.8 Restauration de texture

Sur les données de restauration poussée (vérité de 256 px → réduction 4 ou 8 fois → nouvel agrandissement), la mesure porte sur l'énergie de la bande au-dessus de la fréquence de Nyquist de l'original (différence gaussienne σ = 0,375·facteur) (`research/texture/tex_probe.js`, résultats `research/results/texture*.json`).

- **Rapport d'énergie haute fréquence R** = résultat / vérité. L'agrandissement ne peut pas créer cette bande ; R est donc bien inférieur à 1.
- **Erreur de carte de texture** = RMS du rapport logarithmique de l'énergie haute fréquence par blocs 16×16. Elle indique si la texture se trouve là où elle doit être.
- **PSNR·SSIM.** Une texture inventée ne coïncide pas en position avec la vérité ; il est donc normal qu'ils baissent.

**Ajustement de la constante.** Sur 9 cas, 3 photos de recherche × (entrée propre 4×, dégradation réaliste 4× et 8×), la constante donnant R = 1 a été recherchée par la méthode de la sécante, et la médiane des 8 cas où R a pu être atteint, $`C = 6.256`$, a été fixée à 100 % (5,915 en v1.1.0 ; elle a un peu augmenté depuis que l'éclaircissement est limité par la marge des canaux). Les réglages sont les préréglages et valeurs de recherche choisis, comme 「Auto」, en classant l'entrée réduite. Les valeurs sont très dispersées d'une image à l'autre (2,4 à 12), car la quantité de texture varie selon les photos et une seule bande de l'original ne permet pas d'estimer exactement l'énergie manquante. Vérifié sur les images de vérité, le produit « deuxième bande de l'original × nombre d'octaves » était le plus exact sur les photos parmi les quatre formules de prédiction testées (énergie ×÷1,45).

**Validation (3 photos de validation × 4 conditions = 12 cas).**

| Intensité | R | Erreur de carte de texture | Cas améliorés sur les deux | PSNR | SSIM |
|---|---|---|---|---|---|
| Désactivée | 0.11 | 1.04 | | | |
| 25% | 0.27 | 0.70 | 12/12 | −0.39 dB | −0.05 |
| 100% | 1.22 | 0.57 | 12/12 | −2.24 dB | −0.18 |

**Autres types.** Valeurs mesurées avec la même constante (`research/results/texture.log`, `texture_25.log`). Les réglages sont les mêmes que pour 「Auto」 : l'entrée réduite est classée pour choisir le préréglage, et les valeurs de la recherche de restauration poussée sont lues directement dans `AUTO_BIG` de l'application et utilisées uniquement dans les conditions de type, de facteur et de JPEG correspondantes (la mesure de la v1.1.0 choisissait le préréglage à partir de l'image de vérité et de la classe des données, et utilisait les valeurs de recherche même pour les illustrations en entrée JPEG, ce qui différait de l'application réelle).

| Type (cas) | Intensité | R | Erreur de carte de texture | Cas améliorés sur les deux | PSNR |
|---|---|---|---|---|---|
| Peinture (12) | 25% | 0.18 → 0.78 | 0.88 → 0.41 | 12/12 | −0.63 dB |
| Peinture (12) | 100% | 0.18 → 8.51 | 0.88 → 0.94 | 7/12 | −4.50 dB |
| Illustration (12) | 25% | 0.07 → 0.11 | 1.12 → 1.01 | 10/12 | −0.12 dB |
| Illustration (12) | 100% | 0.07 → 0.41 | 1.12 → 0.99 | 6/12 | −1.02 dB |
| Graphisme en aplats (24) | 25% | 0.27 → 0.28 | 0.67 → 0.65 | 14/24 | −0.04 dB |
| Graphisme en aplats (24) | 100% | 0.27 → 0.63 | 0.67 → 0.56 | 12/24 | −0.94 dB |

Pour les peintures, tout s'améliore à 25 %, mais à 100 % R déborde fortement (8,5 fois) et l'erreur de carte de texture se dégrade au contraire. Les peintures au pinceau ont une forte énergie dans la bande intermédiaire, et la constante ajustée sur les photos devient excessive. Pour les illustrations, 10/12 s'améliorent à 25 %, mais R ne passe que de 0,07 à 0,11 : l'effet est faible. Pour les graphismes en aplats (logos, UI, dessins au trait, documents), à peine plus de la moitié s'améliore. Ces deux catégories ne sont pas recommandées.

**Résultat à l'œil.** Les chiffres sont plus proches de la vérité à 100 %, mais sur les images de comparaison (`research/results/texture_samples/`, de gauche à droite : vérité, texture désactivée, texture activée), 100 % ressemble le plus souvent à du bruit. Dans les scènes à texture dense (moteur de moto, pylône), des points fins sont visibles même à 25 %. Sur les surfaces lisses comme les visages et la peau, 20 à 30 % ajoutent une texture discrète. C'est pourquoi le texte d'aide recommande 20 à 30 % pour les photos et peintures.

### 9.9 Display P3

La mesure se fait dans un vrai Chromium (Playwright) (`tests/p3_browser.js`). Des patchs de primaires P3 sont dessinés sur un canevas display-p3 de Chromium et convertis en JPEG et PNG (l'encodeur du navigateur joint un profil P3) ; ils sont chargés dans l'application, agrandis 2× → enregistrés en PNG → le fichier enregistré est relu sur un canevas P3 et on examine la couleur au centre des patchs.

| Patch (valeurs P3) | Résultat enregistré v1.0.0 | Résultat enregistré v1.1.0 |
|---|---|---|
| Rouge 255, 0, 0 | 234, 51, 35 | 255, 0, 0 (entrée JPEG 254, 0, 0) |
| Vert 0, 255, 0 | 117, 251, 76 | 0, 255, 0 (entrée JPEG 0, 255, 1) |
| Gris 128, 128, 128 | 127, 127, 127 | 127, 127, 127 |

Le gris 127 est la valeur de l'image de test elle-même. Le profil ICC Display P3 généré par l'application a aussi été vérifié avec LittleCMS (Pillow ImageCms) : la conversion en sRGB de P3 (200, 100, 50) et (60, 180, 220) donne les mêmes valeurs que le calcul par la matrice des primaires. Les JPEG et PNG avec profil sRGB et les fichiers du jeu de données sans profil ont été détectés comme sRGB, et les images de test P3 ainsi que les fichiers enregistrés par la v1.1.0 comme gamut large.

### 9.10 Netteté perçue

Les 23 images de validation (pixel art exclu) × 3 conditions (4× propre, 4× dégradé, 8× dégradé) = 70 cas sont agrandies avec les mêmes réglages que 「Auto」, en comparant 「Précision」 et 「Perception」 (`research/pop/pop_probe.js`, `research/results/pop_val.json`). L'erreur est le $`|\ln A| + |\ln C|`$ de [4.21](#421-netteté-perçue), qui compte à égalité le fait d'être plus émoussé que la vérité terrain et celui de la dépasser. Le halo est la quantité moyenne dont le résultat dépasse la plage du voisinage de la vérité terrain (rayon = facteur) autour de ses contours (à moins de 2× le facteur) ; le bruit sur les aplats est le RMS haute fréquence du résultat là où la vérité terrain est plate (30 % de pente la plus faible).

| Perception 100 % | Erreur (Précision → Perception) | Améliorés | Pente des contours A | Contraste local C | Halo | Bruit sur les aplats | PSNR | SSIM |
|---|---|---|---|---|---|---|---|---|
| Photos, 9 cas | 0,303 → 0,226 | 6/9 | 0,849 → 0,949 | 0,967 → 1,088 | +0,16 niveau | ×1,09 | −0,22 dB | −0,0003 |
| Peintures · illustrations · manga, 26 cas | 0,676 → 0,529 | 20/26 | 0,731 → 0,825 | 0,865 → 0,983 | +0,12 niveau | ×1,16 | −0,16 dB | +0,006 |
| Dessin au trait · documents · UI · logos, 35 cas | 0,621 → 0,559 | 20/35 | 0,865 → 0,949 | 0,982 → 1,078 | +0,52 niveau | ×0,95 | −0,06 dB | +0,012 |
| Ensemble, 70 cas | 0,600 → 0,505 | 46/70 | 0,813 → 0,903 | 0,937 → 1,044 | +0,33 niveau | ×1,05 | −0,12 dB | +0,008 |

| Intensité (ensemble, 70 cas) | Erreur | Améliorés | Halo | Bruit sur les aplats | PSNR | SSIM |
|---|---|---|---|---|---|---|
| 50 % | 0,526 | 49/70 | +0,22 niveau | ×1,00 | −0,06 dB | +0,006 |
| 100 % | 0,505 | 46/70 | +0,33 niveau | ×1,05 | −0,12 dB | +0,008 |
| 150 % | 0,497 | 46/70 | +0,40 niveau | ×1,09 | −0,17 dB | +0,008 |

La pente des contours et le contraste local montent vers la vérité terrain, tandis que le halo et le bruit sur les aplats n'augmentent presque pas. Photos et images s'améliorent dans au moins deux tiers des cas, mais le dessin au trait, les documents, l'UI et les logos dans 20/35, à peine plus de la moitié : leurs contours sont déjà raides et le contraste local dépasse facilement la vérité terrain. Les images de comparaison sont dans `research/results/pop_samples/` (de gauche à droite : vérité terrain · Précision · Perception 50 % · 100 % · 150 % ; 4× dégradé, et une vérité terrain de 500 px réduite de moitié puis agrandie 2×).

Au départ, 「Perception」 ajoutait aussi un grain fin (restauration de texture, 25 % à l'intensité 100 %). La mesure de texture s'améliorait (rapport d'énergie haute fréquence R 0,13 → 0,30), mais le bruit sur les aplats était multiplié par 4,0 et le SSIM baissait de 0,044 (`pop_val_grain.json`), avec des points visibles sur les surfaces lisses. 「Perception」 n'augmente donc que les contours et le contraste local ; le grain fin se règle séparément avec le curseur 「Restauration de texture」.

Tous les chiffres de cette section ont été mesurés sur la base du moteur (mêmes réglages que 「Auto」). L'intensité ajoutée par-dessus la base de la restauration apprise n'a pas été fixée avec cette mesure d'erreur. Considérée comme une question de choix à l'œil, elle a été fixée par le jury de perception ([9.15](#915-jury-de-perception)). La plage de l'intensité de perception a été élargie en v1.4.0, de 25 à 150 % à 0 à 150 %. 0 % signifie que le traitement de perception n'est pas ajouté, et le résultat est le même qu'en 「Précision」.

### 9.11 Restauration apprise : banc d'essai sur images réelles

**Données.** Les données de la restauration apprise, `data/learn`, ont été rassemblées à neuf, à part des deux jeux de [9.2](#92-données) (`research/learn/README.md`). En effet, dans `data/ds`, les types autres que la photo étaient des images de synthèse produites par procédure (pour la bande dessinée, des variantes d'un seul visage ; pour les documents, des suites de mots). Les nouvelles données sont uniquement CC0 ou du domaine public. Les photos viennent de la bibliothèque d'images de la NASA et de photos anciennes ; les peintures, estampes, dessins et gravures sur bois, du Cleveland Museum of Art ; les illustrations vectorielles, dessins au trait et logos, d'openclipart. Les documents et les écrans ont été composés et capturés dans un navigateur, et la bande dessinée est semi-synthétique, combinant une couche d'encre et une couche de trames. 12 % des originaux, répartis par le hachage de leur nom, sont mis du côté validation, et l'apprentissage n'utilise pas les originaux du côté validation.

**Banc d'essai.** `data/learn/bench2` est formé de 124 fragments de 384×384 tirés des originaux du côté validation (`research/learn/make_bench.py`). Un fragment est tiré par original, et chaque type est partagé en 8 fragments d'exploration et 8 de validation (7 de chaque pour UI et bande dessinée, aucun pour le pixel art). Les fragments d'exploration servent à choisir les modèles et les réglages, ceux de validation uniquement à la décision d'adoption. L'emplacement du fragment est, parmi les candidats d'une grille de 48 px, le plus proche du centre de l'image une fois écartés les endroits trop plats (quantité de détail inférieure à la moitié de la médiane des candidats). Le but est de ne choisir ni seulement les endroits les plus difficiles, ni des endroits vides.

| Condition | Entrée | Fragments |
|---|---|---|
| Entrée propre 2·3·4× | Réduction par surface en lumière linéaire | 124 (62 de validation) |
| Entrée JPEG 2·3·4× | Réduction par surface → flou σ 0,6 → JPEG 85 (4:2:0), avec aussi le vrai fichier JPEG | 124 (62 de validation) |
| 6·8× | Les deux entrées ci-dessus. Seulement les cinq types où une même vérité terrain sert à plusieurs facteurs (photo · illustration · peinture · dessin au trait · logo) | 80 (40 de validation) |
| Test de robustesse 2·4× | JPEG 60 · flou σ 0,6 / JPEG 75 · flou σ 0,9 / JPEG 95 · sans flou | 62 de validation |

Les documents, l'UI et la bande dessinée ont été exclus à 6·8×, car pour eux la vérité terrain d'un facteur est une image capturée à part à l'échelle d'affichage correspondante.

**Référence et mesures.** La référence est le 「Auto」 de l'application v1.3.1 (l'Auto précédent). Les fragments sont traités avec les réglages obtenus en le lançant non pas sur le fragment, mais sur l'image entière (`research/results/bench2/engine_auto.jsonl`). En effet, lancé sur des fragments de 96 px, il classait en photo 15 peintures sur 15 et 11 dessins sur 16, et la référence aurait reposé sur des réglages différents de l'usage réel. Pour les entrées JPEG, la table de quantification et la grille sont transmises comme pour un vrai fichier. Les mesures sont le PSNR, le SSIM et l'erreur de direction des contours ([4.20](#420-mesures)). La règle d'adoption suit le même principe qu'en [9.4](#94-recherche-de-restauration-poussée). Elle n'est évaluée que sur les fragments de validation : le PSNR moyen doit augmenter, au moins 2/3 des fragments doivent s'améliorer, la baisse du SSIM moyen doit rester dans la limite de 0,003 et l'erreur moyenne de direction des contours dans la limite de +10 % (la formule est en [4.27](#427-adoption-de-la-restauration-apprise-par-auto-et-configuration-de-perception)).

**Résultats.** Ce sont les valeurs obtenues en traitant toutes les cases avec les quatre jeux de poids généraux embarqués (g2c · g2q · g4c · g4q) (`research/learn/final_eval.sh`). À 2× et à 4×, le réseau de ce facteur tourne à 8 orientations. À 3×, le résultat du réseau 4×, calculé sans moyenne des orientations (1 orientation), est réduit par moyenne de surface en lumière linéaire. C'est la valeur par défaut de l'outil d'évaluation, et le cas défavorable pour la décision. À 6·8×, comme dans l'application, le résultat du réseau 4× (8 orientations) est agrandi avec Catmull-Rom. Les tableaux ci-dessous sont produits par `research/learn/readme_tables.py` à partir des fichiers de notation, et toutes les valeurs sont comparées à l'Auto précédent sur les fragments de validation.

| Facteur | Entrée | Fragments | Écart de PSNR | Fragments améliorés | SSIM (avant → appris) | Erreur de direction des contours (avant → appris) |
|---|---|---|---|---|---|---|
| 2× | entrée propre | 62 | +5.75 dB | 62/62 | 0.8938 → 0.9408 | 10.53° → 6.88° |
| 2× | entrée JPEG | 62 | +3.13 dB | 60/62 | 0.8353 → 0.8891 | 14.35° → 11.35° |
| 3× | entrée propre | 62 | +3.18 dB | 62/62 | 0.8356 → 0.8876 | 15.82° → 13.45° |
| 3× | entrée JPEG | 62 | +2.08 dB | 57/62 | 0.7618 → 0.8258 | 19.66° → 17.32° |
| 4× | entrée propre | 62 | +3.65 dB | 62/62 | 0.7746 → 0.8551 | 18.57° → 15.75° |
| 4× | entrée JPEG | 62 | +2.53 dB | 59/62 | 0.6969 → 0.7852 | 22.48° → 19.36° |
| 6× | entrée propre | 40 | +1.58 dB | 39/40 | 0.6503 → 0.7045 | 28.15° → 24.69° |
| 6× | entrée JPEG | 40 | +1.17 dB | 38/40 | 0.5802 → 0.6352 | 28.77° → 27.30° |
| 8× | entrée propre | 40 | +1.33 dB | 39/40 | 0.5896 → 0.6432 | 32.09° → 27.58° |
| 8× | entrée JPEG | 40 | +0.89 dB | 37/40 | 0.5359 → 0.5890 | 32.88° → 30.01° |

Écarts de PSNR (dB) et nombre de fragments améliorés par type. Les fragments sont regroupés selon le type de leur source.

| Type | 2× entrée propre | 2× entrée JPEG | 4× entrée propre | 4× entrée JPEG |
|---|---|---|---|---|
| Photo | +2.95 (8/8) | +0.41 (8/8) | +1.19 (8/8) | +0.30 (8/8) |
| Peinture | +3.41 (8/8) | +1.04 (7/8) | +1.98 (8/8) | +0.52 (7/8) |
| Illustration | +5.99 (8/8) | +3.35 (8/8) | +3.21 (8/8) | +2.03 (8/8) |
| Dessin au trait | +4.39 (8/8) | +2.06 (8/8) | +1.81 (8/8) | +0.80 (7/8) |
| Logo | +10.87 (8/8) | +4.83 (7/8) | +5.45 (8/8) | +3.93 (7/8) |
| Bande dessinée | +5.84 (7/7) | +6.14 (7/7) | +6.65 (7/7) | +7.21 (7/7) |
| Document | +6.49 (8/8) | +4.02 (8/8) | +5.18 (8/8) | +3.50 (8/8) |
| UI | +6.09 (7/7) | +3.64 (7/7) | +4.16 (7/7) | +2.52 (7/7) |
| Ensemble | +5.75 (62/62) | +3.13 (60/62) | +3.65 (62/62) | +2.53 (59/62) |

Le test de robustesse mesure les poids pour JPEG (8 orientations) sur des entrées JPEG différentes de la condition du banc d'essai.

| Entrée | 2× | 4× |
|---|---|---|
| JPEG 60 · flou σ 0.6 | +2.50 dB (60/62) | +2.10 dB (60/62) |
| JPEG 75 · flou σ 0.9 | +2.21 dB (54/62) | +1.59 dB (62/62) |
| JPEG 95 · sans flou | +4.23 dB (61/62) | +2.74 dB (59/62) |

Dans les dix cases, le PSNR et le SSIM moyens augmentent et l'erreur de direction des contours diminue. Le gain est le plus grand à 2× et faible à 6·8× ; à facteur égal, il est plus grand en entrée propre qu'en entrée JPEG. Le 3×, obtenu en réduisant le résultat du réseau 4×, est un peu en dessous du 4× (entrée propre +3,18 dB contre +3,65 dB ; le 3× est mesuré à 1 orientation, le 4× à 8 orientations). Par type, le gain est grand pour les logos, la bande dessinée et les documents, et faible pour les photos et les peintures. En entrée JPEG 4×, la bande dessinée gagne +7,21 dB et la photo +0,30 dB. Dans le test de robustesse, la moyenne augmente dans les trois conditions, et la case la plus faible est 4× JPEG 75 · flou σ 0,9, avec +1,59 dB (62/62).

La table d'adoption de 「Auto」 (`AUTO_CNN`) regroupe les fragments non pas selon le type de leur source, mais selon le type attribué par le classifieur de l'application, et applique la règle d'adoption case par case ([4.27](#427-adoption-de-la-restauration-apprise-par-auto-et-configuration-de-perception)). Le nombre de fragments diffère donc de celui du tableau par type ci-dessus. Par exemple, en entrée propre 4×, 24 fragments sont classés en photo par le classifieur. Les 69 cases disposant de fragments à juger ont toutes passé, et à 6·8× les huit cases de bande dessinée · UI et les trois cases de document sont restées vides faute de fragments (`research/results/bench2/final_report.md`).

### 9.12 Restauration apprise : choix de conception

Voici les mesures qui ont fixé la forme de la restauration apprise. Sauf mention contraire, une ligne donne l'écart de PSNR mesuré sur les 62 fragments de validation du banc d'essai sur images réelles ([9.11](#911-restauration-apprise--banc-dessai-sur-images-réelles)), avec entre parenthèses le nombre de fragments améliorés.

| Choix | Mesure | Conclusion |
|---|---|---|
| Poser après le moteur des filtres appris à la résolution du résultat (à la manière de RAISR, Romano et al. 2017) | 180 échantillons de documents (126 d'apprentissage · 54 de validation), filtres 9×9 sur des plans passés par la cohérence et la plage par cellule. Plans en lumière linéaire −3,106 dB (0/54), plans gamma −0,065 dB (40/54, 2× −0,144 · 4× +0,014) | Non retenu |
| Chercher les réglages du moteur image par image | 47 fragments, dégradation réaliste 4×. +0,27 dB en moyenne par rapport aux valeurs de recherche communes au type (médiane +0,10 dB). Logos +1,15 dB, illustrations +0,46 dB (valeur tirée vers le haut par les +2,33 dB d'une seule image), les six autres types +0,03 à 0,20 dB | Peu à gagner à subdiviser davantage les réglages. Passage à un réseau à la résolution d'origine |
| Les poids pour JPEG apprennent en mélangeant le flou (σ 0 à 0,9) et la qualité (55 à 98), avec la qualité en entrée | 4×, par rapport à l'Auto précédent. Dans l'ordre : condition du banc d'essai / JPEG 60 · σ 0,6 · JPEG 75 · σ 0,9 · JPEG 95 · sans flou. Modèle appris sur la seule condition du banc d'essai +2,87 / +1,82 · +0,31 · −0,45 dB, modèle appris en mélange +2,53 / +2,10 · +1,59 · +2,74 dB | Le modèle appris en mélange est embarqué |
| Des poids distincts pour images propres et pour JPEG | Les poids pour images propres utilisés sur une entrée JPEG 4× donnent −0,076 dB (18/62) par rapport à l'Auto précédent, erreur de direction des contours 22,48° → 24,10° | Des poids distincts selon l'entrée |
| Ni cohérence ni plage par cellule après le réseau | Entrée propre 4×, par rapport au résultat du réseau tel quel : cohérence −0,362 dB (10/62), plage par cellule −1,142 dB (9/62), les deux −1,423 dB (7/62). Même sans elles, l'écart après nouvelle réduction est de 1,3 niveau à 4× · 0,5 niveau à 2× (Auto précédent 5,0 · 4,1 niveaux) | Le préréglage de restauration apprise désactive les deux |
| La moyenne des orientations est à 8 orientations par défaut | Poids 4× pour JPEG embarqués, par rapport à 1 orientation : 4 orientations +0,206 dB (62/62), 8 orientations +0,252 dB (62/62). Erreur de direction des contours 20,43° → 19,53° · 19,36°. Temps proportionnel au nombre d'orientations | 8 orientations par défaut, 1 et 4 orientations au choix aussi |
| Des poids dédiés sont embarqués pour le 2× | Entrée JPEG 2×, par rapport à l'Auto précédent. Résultat du réseau 4× réduit (1 orientation) +2,60 dB (56/62), poids dédiés 2× à 1 orientation +2,84 dB (59/62) · à 8 orientations +3,13 dB (60/62) | g2c · g2q sont embarqués |
| Pas de réseau dédié au 3× | 3× obtenu en réduisant par moyenne de surface le résultat du réseau 4× (1 orientation) : par rapport à l'Auto précédent, entrée propre +3,18 dB (62/62), entrée JPEG +2,08 dB (57/62) | Le 3× passe par le réseau 4× |
| L'alpha est fourni au réseau séparément de la couleur droite | À la frontière semi-transparente d'une forme d'une seule couleur : 44 niveaux avec la couleur prémultipliée, 0 niveau avec la couleur droite | Couleur droite et alpha séparés |

Les filtres appris à la résolution du résultat ont buté sur deux obstacles. Sur les plans en lumière linéaire, si l'on prend pour poids le carré de la pente sRGB, le poids vaut environ 167 pour une vérité terrain noire et environ 0,19 pour une vérité terrain blanche, soit un rapport de 860. Pour les grandes erreurs entre noir et blanc, l'approximation au premier ordre ne tient pas, et l'objectif s'écartait du PSNR sRGB. En apprenant sur les plans gamma, l'objectif est le bon, mais il n'y a pas de gain moyen. À 4×, une fenêtre de 9×9 pixels du résultat ne couvre qu'environ 2 pixels de l'original en largeur, et un plan déjà passé par la cohérence et la plage par cellule contient peu d'information supplémentaire à extraire (`research/learn/README.md`, `research/results/lf/`). La borne supérieure des réglages optimaux par image étant elle aussi faible, logos mis à part (`research/gap/README.md`), on est passé à un réseau qui apprend à la résolution d'origine.

Pour les poids pour JPEG, n'apprendre que la condition du banc d'essai donne 0,34 dB de plus dans cette condition, mais fait moins bien que l'Auto précédent sur les entrées de haute qualité et sans flou (−0,45 dB). L'explication retenue est qu'un réseau entraîné à retirer les traces d'un flou σ 0,6 et d'un JPEG 85 accentue à l'excès une image qui n'est pas floue. Le modèle appris en mélange progresse dans les trois conditions. Les valeurs du test de robustesse du modèle appris sur la seule condition du banc d'essai sont mesurées sans moyenne des orientations (1 orientation), et sa valeur dans la condition du banc d'essai est de +2,61 dB à 1 orientation et de +2,87 dB à 8 orientations. Les valeurs du modèle appris en mélange sont toutes à 8 orientations.

La plage par cellule ([4.4](#44-contrainte-de-plage-par-cellule)) et la cohérence ([4.5](#45-correction-de-cohérence-avec-loriginal)) sont des étapes qui attachent la restauration du moteur à l'original, mais après le réseau elles étaient une perte. Même sans elles, l'écart à l'entrée du résultat du réseau réduit de nouveau est plus faible que celui de l'Auto précédent (`research/learn/cons_probe.py`). Les notations des résultats avec cohérence et plage par cellule se trouvent dans `research/results/bench2/score_app_c.jsonl` et `score_app_c_cons.jsonl` · `score_app_c_clamp.jsonl` · `score_app_c_cons_clamp.jsonl`.

### 9.13 Alignement des gris et effacement de la grille de cellules

**Alignement des gris.** Sur une entrée grise (R = G = B), l'écart entre canaux du résultat allait jusqu'à 8 niveaux avec le réseau 2× et jusqu'à 18 niveaux avec le réseau 4×, et il est de 0 depuis l'ajout de l'alignement des gris ([4.24](#424-alignement-des-gris)). `tests/cnn_engine.js` ⑨ vérifie, à 1·8 orientations, à 2·3·6×, en 「Perception」 et sur une image avec alpha, que le résultat d'une image grise est gris, que sur une image mêlant gris et couleur seul le côté gris change, et que la jointure entre tuiles vaut 0.

Ce traitement ne cherche pas à augmenter le PSNR, mais on a mesuré s'il ne le fait pas baisser. Dans les fragments de validation du banc d'essai sur images réelles, ceux qui contiennent des cellules grises sont 24 à 27 par case, et la variation de PSNR de ces fragments est, en moyenne par case, de −0,004 à +0,003 dB. Le pire fragment est à −0,125 dB. C'est un logo dont la vérité terrain est grise ; l'écart vient de l'arrondi 8 bits et restait le même en changeant l'ordre de l'écrêtage.

**Grille de cellules.** En agrandissant fortement à l'écran le résultat du réseau, on voit une légère mosaïque à l'échelle du pixel de l'original (la cellule). L'indice de grille $`G`$ est mesuré selon la définition de [4.25](#425-effacement-de-la-grille-de-cellules) (`research/learn/grid_check.py`, médiane des fragments). 1 signifie autant que la vérité terrain, et plus il est grand, plus la grille ressort. Les indices de grille de cette section sont mesurés avec les poids 4× pour JPEG de l'époque où l'effacement de la grille de cellules a été conçu (appris pendant 45 000 itérations sur la condition du banc d'essai).

| Entrée JPEG 4×, 62 fragments de validation | Bilinéaire | Bicubique | Auto précédent | Réseau, 1 orientation | Réseau, 8 orientations | Moindres carrés linéaires 7×7 |
|---|---|---|---|---|---|---|
| Indice de grille G | 1,09 | 1,18 | 1,15 | 1,43 | 1,42 | 1,85 |

La grille ne vient pas d'un apprentissage insuffisant. Elle subsiste en prolongeant l'apprentissage (30 000 itérations 1,55 → 45 000 itérations 1,43) comme avec la moyenne des orientations (1,43 → 1,42). L'agrandisseur linéaire optimal ajusté sur les fragments d'exploration est même plus haut, à 1,85 (`research/learn/wiener_probe.py`). C'est une propriété de l'estimation qui minimise l'erreur ([2.10](#210-une-moyenne-apprise-nest-pas-un-détail-inventé)). Ajouter au résultat une fonction linéaire du voisinage 3×3 de l'entrée ne l'a pas réduite non plus (−0,03 dB, 1,55 → 1,58). Par type, elle est forte pour les photos et les peintures (1,8 à 1,9) et faible pour le texte, les écrans et la bande dessinée (1,1 à 1,3).

**Seuil.** L'effacement de la grille de cellules part du résultat d'un filtre qui efface les composantes périodiques et n'y remet la composante retirée que lorsqu'elle est grande (coring, [4.25](#425-effacement-de-la-grille-de-cellules)). Plus le seuil $`T`$ est grand, plus on efface. Les valeurs ci-dessous sont mesurées sur les 62 fragments de validation avec la version dont la correction de bande passante a 5 coefficients (`research/learn/degrid_probe.py`). L'écart de PSNR est pris par rapport au résultat du réseau avant effacement.

| Seuil T (niveaux 8 bits) | Résultat à 1 orientation : écart de PSNR · G | Résultat à 8 orientations : écart de PSNR · G |
|---|---|---|
| Désactivé | 0 · 1,43 | 0 · 1,42 |
| 2 | +0,013 dB · 1,23 | +0,004 dB · 1,24 |
| 4 | +0,015 dB · 1,16 | −0,010 dB · 1,17 |
| 6 | +0,008 dB · 1,13 | −0,032 dB · 1,15 |
| 10 | −0,024 dB · 1,10 | −0,092 dB · 1,11 |
| Application complète (sans coring) | −0,842 dB · 1,04 | −0,990 dB · 1,04 |

Tout effacer sans coring fait descendre la grille jusqu'à 1,04, mais le PSNR perd 0,8 à 1,0 dB. Pour $`T`$ de 4 à 6, la grille est au niveau du bicubique (1,13 à 1,17) et l'écart de PSNR va de −0,032 à +0,015 dB. Pour les photos et les peintures, le PSNR augmente quel que soit $`T`$ (+0,01 à +0,04 dB) ; pour le texte, les écrans et la bande dessinée, il baisse quand $`T`$ est grand.

Ce qui a été mis dans l'application est la version à correction à 3 coefficients, avec $`T = 5`$. Sur les fragments d'exploration, la correction à 3 coefficients donne le même résultat que celle à 5 coefficients (G 1,158 contre 1,166) et fait mieux que la version sans correction (1,215). La base avec un zéro de plus à 1/2 de la période efface moins bien la grille (1,195) et n'a pas été retenue. Le seuil a été choisi sur le résultat à 8 orientations des 62 fragments d'exploration (G 1,52 → 1,16, −0,020 dB) et confirmé sur les 62 fragments de validation.

| Conception de l'application (3 coefficients, T = 5), 62 fragments de validation | G | Écart de PSNR |
|---|---|---|
| Résultat à 8 orientations | 1,42 → 1,155 | −0,019 dB |
| Résultat à 1 orientation | 1,43 → 1,136 | +0,013 dB |

À 8 orientations, la valeur par défaut, le PSNR baisse légèrement. C'est pourquoi l'effacement de la grille de cellules ne s'applique que lorsque l'objectif est 「Perception」 et que l'intensité de perception est supérieure à 0 %. En 「Précision」, le résultat du réseau reste tel quel. `tests/cnn_engine.js` ⑧ vérifie qu'il est à 1 niveau près de valeurs calculées à part, que l'indice de grille diminue et qu'il ne s'exécute pas en 「Précision」.

### 9.14 Classifieur fin et par familles

**Données et méthode.** 1 958 originaux et 13 138 échantillons des nouvelles données de [9.11](#911-restauration-apprise--banc-dessai-sur-images-réelles) ont été utilisés. Les caractéristiques sont les mêmes 27 que celles du classifieur à 9 classes, et une régression logistique multinomiale départage d'un coup les 12 classes fines (`research/classifier/train_fine.py` → `AUTO_FINE`). La correspondance entre les 12 classes fines et les quatre familles de poids figure dans le tableau de [4.26](#426-classifieur-fin-à-12-classes-et-par-familles). En additionnant les probabilités fines par type, on obtient les 9 classes ; en les additionnant par famille de poids, on obtient la famille. La validation est une validation croisée à 6 plis par groupe d'originaux, les échantillons issus d'un même original formant un groupe.

| Décision | Précision |
|---|---|
| 12 classes fines | 66,1 % |
| 9 classes (somme des probabilités fines) | 67,6 % |
| 9 classes (ancien classifieur à 9 classes appliqué aux mêmes données, sans validation croisée) | 46,5 % |
| Quatre familles de poids | 94,9 % |
| Familles de poids, échantillons de confiance d'au moins 0,7 seulement (91 % restent) | 97,8 % |

La précision par famille est de 98,3 % pour les images naturelles, 93,1 % pour les graphiques vectoriels, 93,9 % pour le texte et les écrans et 91,7 % pour la bande dessinée (`research/results/classifier/train_fine_report.json`). Les erreurs de la décision fine tombent presque toutes à l'intérieur d'une même famille. Illustration vectorielle, dessin au trait vectoriel et logo se confondent entre eux, de même que peinture, gravure sur bois et dessin. Les poids sont donc choisis par famille et non par classe fine, et si la confiance est inférieure à 0,7 (`AUTO_ROUTE_MIN`), les poids généraux et la configuration d'ensemble (all) sont utilisés.

Le 46,5 % donné ici ne porte pas sur les mêmes données que le 92,9 % de [9.5](#95-classifieur). Le 92,9 % est la validation croisée sur les 567 images de `data/ds`, et le 46,5 % est la valeur du même classifieur appliqué aux nouvelles données réelles. L'ancien classifieur prend la plupart des peintures, dessins et estampes réels pour des photos. Même en lui montrant l'image entière du banc d'essai, il a classé en photo 14 peintures sur 16 et 11 dessins · estampes sur 16.

**La décision à 9 classes n'a pas été changée.** En remplaçant la décision à 9 classes par la somme du nouveau classifieur et en laissant tourner tel quel le chemin du moteur (préréglages et valeurs de recherche), les résultats se dégradaient. Sur les 248 cas de validation du banc d'essai sur images réelles (2·4× × entrée propre · entrée JPEG), la moyenne est de −0,403 dB, et 90 des 124 cas dont le type a changé se dégradent (`research/results/bench2/engine_auto_fine9.jsonl`). En effet, les préréglages et les valeurs de recherche sont ajustés sur la décision de l'ancien classifieur. Aux images dessinées sur papier (dessins, estampes, gravures sur bois, peintures), les réglages 「Photo」 conviennent mieux que les réglages 「Dessin au trait」 · 「Illustration」.

Le classifieur à 9 classes est donc laissé tel quel, et le classifieur réappris ne sert qu'à déterminer la famille de poids. La famille sert au choix des poids de la restauration apprise ([4.27](#427-adoption-de-la-restauration-apprise-par-auto-et-configuration-de-perception)) et à la configuration de perception ([9.15](#915-jury-de-perception)). Comme la v1.4.0 n'embarque que quatre jeux de poids généraux (`AUTO_CNN_SPEC` est vide), ce qui dépend actuellement de la famille est la configuration de perception. Pour changer la décision à 9 classes, il faudrait réajuster en même temps les préréglages et les valeurs de recherche ([11. Limites](#11-limites)).

### 9.15 Jury de perception

Ce qu'il faut ajouter par-dessus la restauration apprise en 「Perception」, et dans quelle mesure, ne peut pas se décider par l'erreur à la vérité terrain. Il s'agit en effet de choisir ce qui paraît le mieux à l'œil. Cela a donc été fixé par un jury, où plusieurs juges regardent les candidats côte à côte et choisissent (`research/panel`, résultats dans `research/results/pop_panel` · `pop_panel4`).

**Procédure.** Les juges sont des modèles de langage qui regardent des images, et deux modèles sont affectés en alternance. Une planche de comparaison place la référence (le fragment de vérité terrain) et jusqu'à cinq candidats dans des cases de 384×384 pixels, à 1:1 (1184×832 pixels). Les fragments sont au nombre de 24, soit 3 par type, pris parmi les fragments d'exploration du banc d'essai sur images réelles, et l'entrée est l'entrée propre. Le jury se déroule en trois tours.

1. **1er tour (9 juges).** Pour chaque candidat, l'intensité de neuf défauts (halo · contours en lame · crénelage · manque de netteté · bruit et grain · bandes · motifs inventés · bavure de couleur · forme altérée) est notée aucun · faible · net. Un candidat est accepté si au moins 7 juges n'y voient aucun défaut 「net」. Des planches d'étalonnage contenant la vérité terrain telle quelle · une image suraccentuée · une image floue · le plus proche voisin sont montrées en même temps, et les lots de réponses (juge × lot d'images) qui n'y reconnaissent pas ces défauts ne sont pas comptés.
2. **2e tour (31 juges).** Pour chaque fragment, le meilleur des candidats acceptés est choisi. Les 5 premiers en taux de votes restent.
3. **3e tour (11 juges).** Un nouveau choix parmi les candidats restants désigne le premier de chaque fragment.

**2× (10 candidats).** Deux sur la base du moteur (Auto précédent) et huit sur la base de la restauration apprise. Voici les résultats du 1er tour (195/240 acceptés). Le lot d'images naturelles (8 fragments) d'un juge ayant été écarté par les planches d'étalonnage, le dénominateur des votes favorables est 208 (`g1_votes.json`).

| Candidat | Fragments acceptés | Votes favorables | Défauts le plus souvent jugés nets (votes) |
|---|---|---|---|
| Appris · Perception 50 % + texture 25 % | 24/24 | 207/208 | forme altérée 1 |
| Appris · Perception 50 % + lissage directionnel 30 % | 24/24 | 206/208 | forme altérée 2, contours en lame 1, motifs inventés 1 |
| Appris · Perception 50 % | 24/24 | 205/208 | forme altérée 3, halo 1, contours en lame 1 |
| Appris · Perception 150 % | 24/24 | 205/208 | forme altérée 3, halo 1, contours en lame 1 |
| Appris · Perception 25 % | 24/24 | 204/208 | forme altérée 2, halo 1, crénelage 1 |
| Appris · Perception 100 % | 23/24 | 204/208 | forme altérée 3, contours en lame 2, motifs inventés 2 |
| Appris · Précision | 22/24 | 204/208 | forme altérée 2, halo 1, contours en lame 1 |
| Appris · Perception 50 % + retracé des contours 50 % | 22/24 | 190/208 | halo 13, forme altérée 6, contours en lame 2 |
| Moteur · Perception 100 % | 5/24 | 54/208 | halo 112, motifs inventés 69, forme altérée 66 |
| Moteur · Précision | 3/24 | 58/208 | halo 105, motifs inventés 66, forme altérée 62 |

Le 1er tour a tranché nettement. Les candidats sur la base de la restauration apprise ont 91 à 100 % de votes favorables (22 à 24 fragments sur 24), ceux sur la base du moteur 26 à 28 % (3 et 5 fragments sur 24). La cause de l'échec de la base du moteur est le halo (105 à 112 votes 「net」). Voici les taux de votes du 2e tour par famille (avant correction de position).

| Candidat | Images naturelles (8) | Graphiques vectoriels (7) | Texte et écrans (6) | Bande dessinée (3) | Ensemble (24) |
|---|---|---|---|---|---|
| Appris · Perception 150 % | 29 % | 28 % | 23 % | **35 %** | **28 %** |
| Appris · Perception 50 % + lissage directionnel 30 % | **29 %** | 28 % | 23 % | 24 % | 26 % |
| Appris · Précision | 21 % | 28 % | **30 %** | 30 % | 26 % |
| Appris · Perception 25 % | 27 % | **29 %** | 24 % | 26 % | 26 % |
| Appris · Perception 50 % + texture 25 % | 26 % | 28 % | 23 % | 22 % | 25 % |
| Appris · Perception 50 % | 25 % | 24 % | 27 % | 24 % | 25 % |
| Appris · Perception 100 % | 18 % | 28 % | 27 % | 32 % | 25 % |
| Appris · Perception 50 % + retracé des contours 50 % | 19 % | 6 % | 25 % | 6 % | 15 % |
| Moteur · Précision | 4 % | 0 % | 0 % | 0 % | 2 % |
| Moteur · Perception 100 % | 2 % | 0 % | 0 % | 1 % | 1 % |

Les 2e et 3e tours n'ont pas pu départager les candidats sur la base de la restauration apprise. Les taux de votes se sont regroupés près du hasard (25 % pour quatre candidats), et la confiance des juges était faible à 68 % · moyenne à 32 % au 2e tour, et faible à 93 % au 3e. De ce jury, seules deux choses ont servi à l'application : la restauration apprise sert de base à 2× aussi, et le retracé des contours n'est pas ajouté (13 votes de halo au 1er tour, taux de votes de 15 % au 2e).

**Biais de position.** Quand ils ne pouvaient pas départager, les juges choisissaient la case juste à côté (A) ou en dessous (C) de la référence. Sur les planches à quatre cases du 2e tour à 2×, on a A 36 % · C 39 % · B 14 % · D 11 %, et 2 des 11 juges du 3e tour à 2× ont choisi C sur les 24 planches. En corrigeant le poids des votes par le taux de victoire de chaque position, le premier du 2e tour à 2× change pour 13 fragments sur 24 (dans 3 d'entre eux, un candidat premier ex æquo avant correction devient seul premier). Depuis, deux mesures sont appliquées. L'ordre des candidats est décalé du numéro du juge, de sorte que chaque candidat occupe chaque position à peu près le même nombre de fois (équilibrage des positions, `balance` de `make_grid.py`), et les taux de votes sont corrigés par le taux de victoire de chaque position (correction de position, `tally_grid.py`). Le tableau du 2e tour à 2× ci-dessus donne les valeurs avant correction, et le décompte refait avec correction se trouve dans `research/results/pop_panel/adj/`.

**4× (5 candidats, positions équilibrées).** Le jury a été refait à 4×, où les différences se voient, en ne gardant que l'intensité. Les candidats sont Moteur · Perception 100 %, Appris · Précision et Appris · Perception 50 % · 100 % · 150 %. Voici les résultats du 1er tour (65/120 acceptés, 16 fragments).

| Candidat | Fragments acceptés | Votes favorables | Défauts le plus souvent jugés nets (votes) |
|---|---|---|---|
| Appris · Perception 100 % | 16/24 | 166/216 | forme altérée 40, manque de netteté 28, crénelage 2 |
| Appris · Perception 150 % | 16/24 | 166/216 | forme altérée 41, manque de netteté 26, motifs inventés 5 |
| Appris · Perception 50 % | 16/24 | 163/216 | forme altérée 37, manque de netteté 31, crénelage 4 |
| Appris · Précision | 16/24 | 162/216 | forme altérée 39, manque de netteté 30, crénelage 6 |
| Moteur · Perception 100 % | 1/24 | 17/216 | forme altérée 113, halo 105, motifs inventés 103 |

Les quatre candidats sur la base de la restauration apprise ont été acceptés pour les mêmes 16 fragments, et Moteur · Perception 100 % pour un seul. Pour 2 fragments de photo · 2 de peinture · 2 de dessin · estampe · 2 de document, aucun candidat n'a été accepté. En effet, à 4×, les votes jugeant nets le manque de netteté et la forme altérée étaient nombreux. Les 2e et 3e tours ayant vu les mêmes candidats, les votes des 42 juges ont été réunis. Les cases donnent le taux de votes corrigé, avec entre parenthèses le nombre de votes avant correction.

| Candidat | Images naturelles (2) | Graphiques vectoriels (7) | Texte et écrans (4) | Bande dessinée (3) | Ensemble (16) |
|---|---|---|---|---|---|
| Appris · Précision | **31 % (26/84)** | **42 % (97/294)** | **34 % (51/168)** | 23 % (32/126) | **36 % (206/672)** |
| Appris · Perception 50 % | 24 % (17/84) | 32 % (88/294) | 23 % (42/168) | **31 % (32/126)** | 28 % (179/672) |
| Appris · Perception 100 % | 19 % (15/84) | 16 % (56/294) | 18 % (38/168) | 21 % (31/126) | 17 % (140/672) |
| Appris · Perception 150 % | 20 % (20/84) | 11 % (53/294) | 25 % (37/168) | 24 % (31/126) | 17 % (141/672) |

Dans l'ensemble, Précision et Perception 50 % ont été choisies plus souvent que Perception 100 % · 150 %. En nombre de votes, 31 % · 27 % contre 21 % · 21 %. L'écart entre Précision et Perception 100 % · 150 % est de 0,10, pour une erreur type de 0,024. L'écart entre Perception 50 % et Perception 100 % est de 0,06. Parmi les familles, seule la bande dessinée place Perception 50 % en tête. Toutefois, les nombres de votes de la bande dessinée, 32 · 32 · 31 · 31, ne se départagent pas, et Perception 50 % ne passe devant qu'après la correction de position. Moteur · Perception 100 % n'est allé aux 2e et 3e tours que pour le seul fragment accepté au 1er tour, y a reçu 6 votes sur 42, et a été retiré du tableau (`pooled23.json`).

**Conclusion.** Pour chaque famille, le candidat au taux de votes corrigé le plus élevé a été pris comme configuration de 「Perception」 (`AUTO_POP`). Pour les images naturelles · graphiques vectoriels · texte et écrans, c'est une intensité de perception de 0 % (rien n'est ajouté) ; pour la bande dessinée, 50 %. Si la confiance de la famille est inférieure à 0,7, c'est le premier de l'ensemble (all), 0 %, qui est utilisé. Cette configuration ne s'applique que lorsque l'objectif est 「Perception」 et que 「Auto」 a choisi la restauration apprise, et les mêmes valeurs sont reprises pour les autres facteurs et entrées.

Cette conclusion s'accompagne de réserves. À l'intérieur d'une famille, l'écart entre le premier et le deuxième est de l'ordre d'une erreur type. La confiance des juges était faible à 65 % · moyenne à 35 % · élevée à 1 %, et le biais de position restait fort à 4× (C 68 % sur les planches à quatre cases). Les juges ne sont pas des personnes mais des modèles de langage, et le jury n'a porté que sur l'entrée propre à 2·4× et sur 24 fragments d'exploration (les 16 acceptés à 4×) ([11. Limites](#11-limites)). Les trois tours ont consommé environ 6 millions de jetons de sous-agents à 4× et environ 12 millions à 2×.

### 9.16 Restauration des sources floues

**Données simulées.** Pour pouvoir trancher par la règle d'adoption, il faut une vérité terrain ; les sources floues ont donc été fabriquées à l'envers à partir d'originaux nets (`research/soft/make_soft.py`). Dans les 118 originaux non traités de `data/ds`, on découpe le centre de 480×480 pour en faire la vérité terrain. Les originaux sont répartis en alternance dans chaque type entre 61 images d'exploration et 57 images de validation, et un même original n'est que d'un seul côté. Il y a 25 sources floues pour 2× (240×240) par original. Celles pour 4× (120×120) sont fabriquées de la même manière, pour 5 900 cas au total.

| Groupe | Méthode de fabrication |
|---|---|
| 6 originaux nets (images à ne pas toucher) | Moyenne de surface en lumière linéaire, réduction Lanczos, moyenne de surface en JPEG de qualité 60 · 75 · 90 · 95 |
| 7 images déjà agrandies | La vérité terrain est réduite, puis agrandie de nouveau en valeurs gamma : bicubique ×1,5 · 2 · 3 · 4, bilinéaire ×2 · 3, Lanczos ×2 |
| 5 images floues | Moyenne de surface plus flou gaussien σ 0,5 · 0,7 · 1,0 · 1,5 · 2,5 |
| 7 JPEG flous | Bicubique ×2 (qualité 90 · 75), bilinéaire ×2, bicubique ×3 · 4, gaussien σ 1,0 · 1,5 (qualité 90) |

**Comparaison des méthodes.** À 2× sur les 61 images d'exploration, on compare à l'agrandissement direct de la source floue par restauration apprise (`soft_run.js`, `soft_report.py`).

| Source floue | Traitement | Écart de PSNR | Images améliorées |
|---|---|---|---|
| Nette (moyenne de surface) | Réduite de ½ puis restaurée | −6,78 dB | 0/61 |
| Nette (moyenne de surface) | Sans réduction, poids pour flou·JPEG | −2,32 dB | 1/61 |
| Bicubique ×2 | Catmull-Rom sans réseau | −0,06 dB | |
| Bicubique ×2 | ½, pour images propres | +1,64 dB | 52/61 |
| Bicubique ×2 | ½, pour flou·JPEG | +1,19 dB | |
| Bilinéaire ×2 | ½, pour images propres | +0,82 dB | |
| Bilinéaire ×2 | ½, pour flou·JPEG | +1,60 dB | 50/61 |
| Lanczos ×2 | ½, pour images propres | +1,71 dB | 51/61 |
| Bicubique ×2 JPEG 90 | ½, pour images propres | +0,96 dB | 49/61 |
| Bicubique ×1,5 | ½, pour images propres | +0,04 dB | |
| Bicubique ×1,5 | Sans réduction, poids pour flou·JPEG | +1,06 dB | |
| Bicubique ×3 | ⅓, pour images propres | +0,72 dB | 50/61 |
| Bicubique ×4 | ¼, pour images propres | +0,39 dB | 47/61 |
| Gaussien σ 1,0 | Sans réduction, poids pour flou·JPEG | +2,78 dB | 55/61 |
| Gaussien σ 1,5 | ½, pour flou·JPEG | +1,09 dB | 51/61 |
| Gaussien σ 2,5 | ½, pour flou·JPEG | +0,43 dB | |

On en voit trois choses. Premièrement, sur une image déjà agrandie, la restauration apprise est presque identique à une interpolation sans correction (−0,06 dB). Cela concorde avec l'explication de [2.11](#211-le-point-de-départ-nest-pas-le-nombre-de-pixels-mais-ce-que-limage-contient) : le réseau ne trouve rien à faire sur une entrée floue. Deuxièmement, réduire à la taille contenue puis restaurer fait monter fortement. Le meilleur poids dépend de la manière dont l'image a été agrandie (bicubique : pour images propres ; bilinéaire et flou gaussien : pour flou·JPEG). Troisièmement, le même traitement fait beaucoup de mal à un original net. Il faut donc une détection qui trie image par image. Les valeurs de ⅓ et ¼ correspondent à un passage direct de l'image réduite à la cible, fait par l'outil. À 2×, l'application traite ces deux cas en deux étapes, donc ils ont été retirés des candidats de 「Auto」.

**Apprentissage de la règle.** Sur l'exploration, avec les caractéristiques mesurées par le code de l'application ([4.28](#428-détection-des-sources-floues-et-restauration), `soft_app.js --featonly`) et le gain de chaque traitement, on fait pousser un arbre de décision de façon gloutonne (`soft_tree.py`). La récompense est le gain moins 25 fois la perte. On compte lourdement le côté qui se dégrade afin d'obtenir une règle prudente. La profondeur est 4, une feuille compte au moins 32 images, et la porte est $`\kappa_2 \ge 0.6`$. Sur les 1 525 images d'exploration, cette règle touche 411 images, en améliore 401 et en dégrade 7 (moyenne générale +0,390 dB, pire cas −0,12 dB). Si l'on connaissait d'avance le meilleur traitement de chaque image, le plafond serait de +1,135 dB.

**La première règle a été rejetée.** Au début, tous les traitements (sans réduction avec poids pour flou·JPEG, ⅔ · ½ · ⅓ · ¼) étaient des feuilles. À la validation, à 2×, sur 584 images touchées, 512 (88 %) s'amélioraient, pour une moyenne de +0,454 dB, mais deux originaux nets étaient touchés, avec −7,07 dB et −6,42 dB. À 4×, seules 396 des 629 images touchées (63 %) s'amélioraient, la moyenne était de +0,003 dB, et huit originaux nets étaient touchés. Les dix images touchées à tort relevaient toutes de « sans réduction avec poids pour flou·JPEG ». Les traitements ont donc été restreints à ⅔ et ½, 2× seulement, et la règle a été réapprise.

**Validation de la règle embarquée.** On applique la détection et le chemin de traitement de l'application tels quels aux 1 425 images de validation (57 originaux × 25 variantes, 2×) (`soft_app.js --split val`, 1 orientation). La référence est la restauration apprise aux mêmes réglages avec seulement la restauration des sources floues désactivée.

| Source floue | Images | Touchées | Améliorées | Dégradées | Gain moyen (touchées) | Pire cas |
|---|---|---|---|---|---|---|
| Gaussien σ 0,7 | 57 | 3 | 0 | 3 | −0,39 dB | −0,60 dB |
| Gaussien σ 1,0 | 57 | 7 | 5 | 2 | +1,28 dB | −2,11 dB |
| Gaussien σ 1,0 JPEG 90 | 57 | 2 | 0 | 2 | −1,80 dB | −2,84 dB |
| Gaussien σ 1,5 | 57 | 44 | 44 | 0 | +1,23 dB | +0,24 dB |
| Gaussien σ 1,5 JPEG 90 | 57 | 19 | 19 | 0 | +1,00 dB | +0,23 dB |
| Gaussien σ 2,5 | 57 | 25 | 25 | 0 | +0,45 dB | +0,08 dB |
| Bicubique ×1,5 | 57 | 1 | 0 | 1 | −2,13 dB | −2,13 dB |
| Bicubique ×2 | 57 | 30 | 29 | 1 | +2,56 dB | −2,02 dB |
| Bicubique ×2 JPEG 90 | 57 | 29 | 28 | 1 | +1,91 dB | −1,56 dB |
| Bicubique ×2 JPEG 75 | 57 | 25 | 25 | 0 | +2,17 dB | +0,04 dB |
| Bilinéaire ×2 | 57 | 28 | 27 | 1 | +2,44 dB | −1,62 dB |
| Bilinéaire ×2 JPEG 90 | 57 | 20 | 17 | 2 | +1,98 dB | −1,58 dB |
| Lanczos ×2 | 57 | 23 | 22 | 1 | +2,78 dB | −0,05 dB |
| Bicubique ×3 | 57 | 19 | 17 | 2 | +0,50 dB | −0,49 dB |
| Bicubique ×3 JPEG 90 | 57 | 17 | 12 | 4 | +0,24 dB | −0,68 dB |
| Bilinéaire ×3 | 57 | 27 | 27 | 0 | +0,69 dB | +0,13 dB |
| Bicubique ×4 | 57 | 36 | 35 | 1 | +0,35 dB | −0,05 dB |
| Bicubique ×4 JPEG 90 | 57 | 10 | 8 | 2 | +0,13 dB | −0,09 dB |
| Les six originaux nets et gaussien σ 0,5 | 399 | 0 | 0 | 0 | | |
| Total | 1425 | 365 | 340 | 23 | +1,345 dB | −2,84 dB |

Sur les 365 images touchées, 340 (93 %) se sont améliorées, et la moyenne sur l'ensemble de la validation est de +0,344 dB. Sur les images touchées, le SSIM a augmenté de 0,106 en moyenne et l'erreur de direction des contours a baissé de 14,6 %. Les 342 originaux nets et les 57 images gaussien σ 0,5 n'ont pas été touchés une seule fois. Le temps de détection est, dans Node à un seul thread, de 414 ms en médiane et de 691 ms au maximum. Les quatre conditions de la règle d'adoption (moyenne en hausse, au moins 2/3 améliorées, SSIM à −0,003 près, erreur de direction à +10 % près) sont toutes satisfaites.

La règle est prudente. Même parmi les images agrandies 2×, elle n'en active qu'environ la moitié (30 sur 57 images en bicubique ×2). Une image non activée est identique à la référence, donc rien n'est perdu.

**Sur tout le déroulement de 「Auto」.** Une valeur mesurée sur la règle seule peut différer du comportement du produit. On a donc mesuré de nouveau en appuyant réellement sur le bouton 「Auto」 (`soft_app.js --auto`). Sur les 365 images touchées par la règle et 120 images tirées au hasard parmi celles qui ne le sont pas, on compare 「Auto」 avec la détection et 「Auto」 sans elle. Sans elle, c'est l'ancien déroulement tel quel, jusqu'à la classification, le préréglage, les valeurs de recherche de restauration poussée et l'adoption de la restauration apprise.

| Étendue | Images touchées | Améliorées | Dégradées | Gain moyen | Pire cas | SSIM | Erreur de direction des contours |
|---|---|---|---|---|---|---|---|
| Total | 351 | 326 (93 %) | 23 | +1,317 dB | −2,84 dB | +0,1055 | −14,2 % |
| Document | 64 | 56 | 7 | +0,388 dB | −0,84 dB | +0,0817 | −4,2 % |
| Illustration | 89 | 89 | 0 | +1,361 dB | +0,06 dB | +0,0385 | −18,9 % |
| Dessin au trait | 64 | 61 | 3 | +1,497 dB | −0,68 dB | +0,1701 | −23,1 % |
| Logo | 11 | 7 | 4 | +0,074 dB | −2,84 dB | +0,0018 | +124,4 % |
| Bande dessinée | 65 | 62 | 2 | +2,800 dB | −0,17 dB | +0,2430 | −25,3 % |
| Peinture | 1 | 0 | 1 | −1,618 dB | −1,62 dB | −0,0383 | +28,5 % |
| Photo | 23 | 21 | 2 | +0,898 dB | −2,13 dB | +0,0414 | +2,3 % |
| UI | 34 | 30 | 4 | +0,553 dB | −2,02 dB | +0,0227 | −0,4 % |

Sur les 365 images, 14 ont été annulées par 「Auto」 parce que l'image réduite était classée en pixel art (illustration 12, document 1, dessin au trait 1). Pour les 120 images non touchées, les réglages des deux 「Auto」 étaient identiques. Par traitement : ½ pour flou, 252 images +1,550 dB ; ½ pour images propres, 42 images +1,211 dB ; ⅔ pour flou, 57 images +0,367 dB. Sur les 18 images où le 「Auto」 sans détection avait choisi DCCI et non la restauration apprise, le gain est de +3,168 dB. Sur l'ensemble des 1 425 images de validation, la moyenne est de +0,324 dB.

**Grandes images (plusieurs fragments).** Les images de la simulation font 240×240, donc la détection n'a qu'un fragment, qui commence toujours au premier pixel de l'image. Une image réelle a plusieurs fragments, dont la position dépend de la taille de l'image. Pour comparer ce chemin à la vérité terrain, on a refabriqué des images de validation proches de leur taille d'origine (`make_soft_big.py`, 24 originaux, petit côté de la source floue de 300 à 528 pixels et grand côté de 444 à 960 pixels, 2 à 8 fragments, 8 variantes, 368 cas). Chaque original a été découpé à deux tailles. L'une est une taille où les positions de fragments de l'ancienne méthode (division régulière arrondie) sont toutes paires, l'autre une taille où il s'en mêle des impaires.

| Images déjà agrandies 2× (bicubique · bilinéaire · Lanczos · bicubique JPEG) | Images | Activées aux anciennes positions | Activées aux positions multiples de 48 |
|---|---|---|---|
| Taille où les anciennes positions sont toutes paires | 96 | 48 | 48 |
| Taille où les anciennes positions comptent des impaires | 88 | 15 | 41 |

Les anciennes positions manquaient les images agrandies aux tailles où il se mêle des impaires. La grille de réduction mesurée dans le fragment était décalée d'un pixel de celle de l'image, et ce que l'on perd en réduisant puis en agrandissant se lisait comme grand (dans une image d'essai, $`\kappa_2`$ de 0,11 passait à 0,33). Avec des positions multiples de 48, la détection des deux tailles devient comparable ([4.28](#428-détection-des-sources-floues-et-restauration)). Une image de 240×240 n'a qu'un fragment, à la position 0, donc les résultats de validation précédents ne changent pas.

| 368 cas, positions multiples de 48 | Images touchées | Améliorées | Dégradées | Gain moyen (touchées) | Pire cas | SSIM | Erreur de direction des contours |
|---|---|---|---|---|---|---|---|
| Total | 92 | 91 (99 %) | 1 | +2,991 dB | −0,12 dB | +0,2274 | −35,3 % |
| Document | 22 | 22 | 0 | +0,915 dB | | | |
| Illustration | 8 | 8 | 0 | +2,412 dB | | | |
| Dessin au trait | 13 | 13 | 0 | +1,647 dB | | | |
| Bande dessinée | 39 | 39 | 0 | +5,256 dB | | | |
| UI | 10 | 9 | 1 | +0,936 dB | | | |

Les 92 originaux nets (moyenne de surface et son JPEG) n'ont pas été touchés, et la moyenne des 368 cas est de +0,748 dB. Les 31 cas nouvellement activés grâce à la correction des positions ont eu +3,17 dB en moyenne, et 30 se sont améliorés. À l'inverse, 8 cas, activés aux anciennes positions, sont désactivés aux nouvelles. Avec l'ancienne décision, ces 8 cas auraient gagné +1,22 dB en moyenne (6 améliorés et 2 dégradés, dont un à +8,19 dB). La décision a changé parce que les fragments choisis diffèrent, et comme une image désactivée est identique à la référence, seul ce gain est perdu. Les 16 cas de peinture n'ont été activés à aucune position.

**À préciser.**

- La validation a été consultée **deux fois**. La première règle ayant été rejetée, les traitements ont été restreints et la règle réapprise. La seconde règle n'a pas été corrigée après avoir vu les résultats de validation. La validation des grandes images a été faite une fois, après la correction des positions de fragments.
- Pour les **logos**, il n'y a que 2 originaux par groupe, et sur les 11 images touchées, seules 7 (64 %) s'améliorent, ce qui n'atteint pas 2/3 pour ce seul type. Le pire cas est aussi un logo (JPEG d'un logo légèrement flou, −2,84 dB).
- Pour les **peintures**, une seule image est touchée, et elle se dégrade. Les coups de pinceau sont une texture que le réseau ne sait pas restaurer, et la règle n'y touche presque pas.
- Les 23 images dégradées sont à la frontière entre net et flou (gaussien σ 0,7 · 1,0, bicubique ×1,5). Même prudente, la règle n'a pas séparé complètement cette frontière.
- Les sources floues de la simulation sont des images agrandies proprement, du flou gaussien et du JPEG. Le flou de mise au point et le bougé des photos réelles, et les images réduites puis réenregistrées plusieurs fois, sont hors du champ. Sur une photo réelle, 「Auto」 ne l'a pas activée.
- À 4× et aux autres facteurs, 「Auto」 n'active rien. La règle à 4× n'a pas dépassé la règle d'adoption à la validation, et les autres facteurs n'ont pas été mesurés.

---

## 10. Points forts

**Une restauration honnête envers l'information.** À l'étape de restauration, aucun nouvel extremum n'est créé (plage par cellule), et l'image est ajustée pour redonner l'original une fois réduite (cohérence). Les corrections par-dessus ne sont ajoutées que dans la mesure où l'utilisateur les active.

**Une restauration qui a appris mais n'invente pas.** La restauration apprise détermine les nouveaux pixels avec un petit réseau convolutif (environ 126 000 poids) entraîné sur des paires formées d'une image réduite et de son original. Sur les 62 fragments de validation du banc d'essai sur images réelles, le gain par rapport à l'Auto précédent était de +5,75 dB à 2× sur entrée propre (62/62), de +3,65 dB à 4× sur entrée propre (62/62) et de +2,53 dB à 4× sur entrée JPEG (59/62) ([9.11](#911-restauration-apprise--banc-dessai-sur-images-réelles)). Elle ne fait que donner la moyenne qui minimise l'erreur, et ne dessine donc ni texture ni lettres absentes de l'original ([2.10](#210-une-moyenne-apprise-nest-pas-un-détail-inventé)).

**Un Auto qui connaît le type d'image.** Les décisions reposent sur une classification en 9 classes (92,9 %), une recherche dans 1 520 milliards de réglages et des mesures faites sur chaque image. Le classifieur fin à 12 classes et par familles répartit une fois de plus les images en quatre familles de poids (94,9 % par famille en validation croisée sur des données réelles, [9.14](#914-classifieur-fin-et-par-familles)). Les raisons de chaque choix sont indiquées à l'écran.

**Restauration sélective des sources floues.** Une image déjà agrandie ou écrasée est d'abord réduite à la taille qu'elle contient réellement, puis restaurée par restauration apprise. À 2×, 「Auto」 mesure l'image et l'active ; sur les 1 425 images de validation, 93 % des images touchées se sont améliorées et aucun original net n'a été touché ([9.16](#916-restauration-des-sources-floues)).

**Adoption par la mesure seulement.** 「Auto」 ne passe à la restauration apprise que pour les cases qui ont passé la règle d'adoption (PSNR moyen en hausse · au moins 2/3 des fragments améliorés · baisse du SSIM de 0,003 au plus · erreur de direction des contours de +10 % au plus) sur les fragments de validation du banc d'essai sur images réelles. Une image propre est mesurée une fois de plus sur elle-même, et la restauration apprise n'est utilisée que si elle est plus proche de l'original que les réglages déjà fixés. Les valeurs qui ne peuvent pas être fixées par les chiffres (l'intensité de perception) l'ont été par le jury de perception ([9.15](#915-jury-de-perception)).

**Une restauration achevée à la résolution d'origine.** La restauration DCT qui supprime le bruit en mesurant son spectre, la restauration JPEG qui respecte la table de quantification du fichier et la déconvolution RL sont effectuées avant l'agrandissement.

**Des graphismes aux traits vivants.** Le lissage directionnel et le retracé par distance signée produisent des traits nets sans marches. Pour le pixel art, chaque sous-échantillon ne prend que des couleurs de la palette d'origine, et les nouvelles couleurs n'apparaissent que dans l'anticrénelage des contours.

**Des réglages utilisateur honnêtes.** Les cases et curseurs font exactement ce que vous choisissez (pour la valeur initiale de 「Agrandir par étapes」, fixée par mesure juste après l'ouverture d'une image, voir [Choisir les réglages soi-même](#choisir-les-réglages-soi-même) au chapitre 1 ; pour le verrouillage de cette case avec le noyau de restauration apprise, voir [3.5](#35-agrandissement-par-étapes)). L'automatisme est réservé au bouton 「Auto」, et le voyant se contente d'indiquer le résultat de la mesure.

**Pas limité par la taille.** Grâce au cache de tuiles et à la compression PNG par lignes de tuiles, des résultats de plusieurs centaines de millions de pixels sont enregistrés sans charger en mémoire le résultat complet non compressé. Le facteur automatique ne choisit que des facteurs qui peuvent être traités jusqu'au bout selon le budget mémoire.

**Écran = enregistrement.** Avec les mêmes noyaux, marges et grilles globales, ce que vous voyez à l'écran est enregistré tel quel. La restauration apprise a elle aussi une jointure entre tuiles de 0, et ses versions WebAssembly et JS sont identiques au bit près, si bien que les résultats des workers, du thread principal et de l'enregistrement sont les mêmes.

**Du 8 bits sans bandes.** Le tramage déterminé par les coordonnées réduit l'indicateur de bandes de près de moitié, tout en laissant intacts les couleurs exactes, les gris et les jointures entre tuiles.

**Les couleurs du téléphone préservées.** Le profil de l'original est lu, les photos Display P3 sont traitées en P3, et l'enregistrement porte un profil P3 construit par l'application ainsi qu'un cICP.

**Confidentialité et portabilité.** Ni serveur ni installation, et vos images ne quittent pas votre appareil. Tout tient dans un seul fichier (environ 3 Mo), jusqu'aux poids de la restauration apprise et au noyau WebAssembly, ce qui le rend facile à conserver et à transporter.

---

## 11. Limites

**Rien n'est inventé.** Les détails non enregistrés dans l'original (un cheveu, de petits caractères) ne peuvent pas être récupérés. Comme rien n'est dessiné pour paraître plausible, contrairement aux modèles génératifs, un original très flou reste flou même fortement agrandi. Il en va de même pour la restauration apprise, qui ne fait que donner une moyenne là où l'on ne peut pas savoir ([2.10](#210-une-moyenne-apprise-nest-pas-un-détail-inventé)).

**Étendue de la restauration des sources floues.** 「Auto」 n'active que ⅔ et ½, et seulement à 2× horizontal et vertical. La règle à 4× n'a pas passé la validation et les autres facteurs n'ont pas été mesurés. La règle étant prudente, elle laisse telle quelle environ la moitié des images agrandies 2×. Une image dont le bord a été rogné après l'agrandissement, si bien que la grille de pixels est décalée par rapport au premier pixel de l'image, se lit comme nette et n'est pas activée. Certaines images se sont dégradées à la validation (23 sur 351 images touchées, le pire cas étant −2,84 dB). Le gain n'a pas été mesuré sur des flous absents de la simulation, comme le flou de mise au point ou le bougé d'une photo réelle. Activée directement sur une image nette, elle fait perdre des détails ([9.16](#916-restauration-des-sources-floues)).

**La restauration de texture est du grain.** Elle ajuste la quantité de texture, mais son emplacement et sa forme sont un bruit inventé ; à forte intensité, elle ressemble à du bruit. À 100 %, elle déborde fortement sur les peintures. L'effet est faible sur les illustrations, et les graphismes en aplats ne s'améliorent qu'à moitié environ, quelle que soit l'intensité. Elle n'est conseillée qu'à faible intensité sur les photos et peintures ([9.8](#98-restauration-de-texture)).

**「Perception」 n'ajoute aucune information.** Elle redessine de façon plus visible les contours et les contrastes que l'original contient, sans créer de détail qu'il n'avait pas. Sur des images aux contours déjà raides comme le dessin au trait, les documents, l'UI et les logos, à peine plus de la moitié des cas s'améliorent (20/35). Un résultat flou, par exemple un tout petit original fortement agrandi, reste flou avec 「Perception」 ([9.10](#910-netteté-perçue)). Sur les documents à 4×, elle éclaircit de 2 à 4 niveaux le fond autour des caractères. La variation reste dans la plage du voisinage, mais sur un fond uniforme elle se voit comme une bande. Réduire le terme de contraste local sur les fonds plats n'a pas été essayé.

**La restauration apprise est la plus juste dans les conditions apprises.** Les poids pour images propres ont appris sur des images réduites par moyenne de surface en lumière linéaire, et les poids pour JPEG sur des images auxquelles s'ajoutent un flou (σ jusqu'à 0,9) et une compression JPEG (qualité 55 à 98). Hors de ces conditions, le gain peut diminuer ou s'inverser. Une image à l'origine en JPEG puis réenregistrée en PNG reçoit les poids pour images propres. On a tenté de les repérer par le contraste de la grille de 8 pixels, mais les distributions se chevauchent, avec une médiane de 1,004 pour les images propres et de 1,089 pour le JPEG 85. Pour les WebP, AVIF et HEIC compressés avec perte, il n'existe pas de poids ayant appris leurs traces, et 「Auto」 n'utilise donc pas la restauration apprise. L'intensité du flou n'est pas fournie en entrée, ce qui coûte 0,34 dB dans la condition du banc d'essai (flou σ 0,6 · JPEG 85) par rapport au modèle appris sur cette seule condition (+2,87 dB contre +2,53 dB, [9.12](#912-restauration-apprise--choix-de-conception)). Fournir comme condition l'estimation du flou de l'application n'a pas été essayé. La moyenne des orientations à 8 orientations prend huit fois plus de temps.

**Facteur automatique et images propres.** Avec le facteur automatique, 「Auto」 examine d'abord, pour chaque facteur, le budget des réglages du moteur. S'il s'agit d'un fichier JPEG et que ce facteur correspond à une case retenue, quand les réglages du moteur ne sont pas garantis, le budget des réglages de la restauration apprise est examiné à son tour, et s'il est garanti, ce facteur est choisi. Si le facteur choisi n'est garanti qu'avec les réglages du moteur, la restauration apprise n'est pas utilisée ([3.7](#37-facteur-automatique)). Pour une image propre, le facteur est d'abord choisi avec le budget des réglages du moteur, puis la restauration apprise est mesurée et adoptée le cas échéant. En effet, pour une image propre, l'usage de la restauration apprise ne se décide qu'après mesure sur l'image. Pour une image propre, le budget compté lors du choix du facteur peut donc différer de celui des réglages réellement utilisés.

**Limites du jury de perception.** Les juges ne sont pas des personnes, mais des modèles de langage qui regardent des images. Dans le jury à 4×, la confiance 「faible」 atteignait 65 %, et le biais de position était fort (68 % pour la case C sur les planches à quatre cases). Les candidats ont été répartis également entre les positions et les votes corrigés par position, mais à l'intérieur d'une famille l'écart entre le premier et le deuxième est de l'ordre d'une erreur type. Le jury n'a porté que sur l'entrée propre à 2·4×, et les fragments sont 24 fragments d'exploration (à 4×, les 16 acceptés au 1er tour). La même configuration est reprise pour les autres facteurs et pour les entrées JPEG. Les candidats où seul l'effacement de la grille de cellules est activé n'ont pas été jugés ([9.15](#915-jury-de-perception)).

**Classifieur à 9 classes et images réelles.** Le classifieur à 9 classes prend la plupart des peintures, dessins et estampes réels pour des photos (précision à 9 classes de 46,5 % sur des données réelles). Les préréglages et les valeurs de recherche sont calés sur cette décision, et changer seulement le classifieur dégrade les résultats (−0,403 dB en moyenne sur les 248 cas de validation). Pour le changer, il faudrait réajuster en même temps les préréglages ([9.14](#914-classifieur-fin-et-par-familles)).

**Logos et bandes dessinées : entrées JPEG seulement.** Faute d'avoir passé la règle d'adoption sur les entrées propres remesurées, les valeurs de la recherche de restauration poussée ne sont pas utilisées pour les entrées propres comme le PNG. Une image à l'origine en JPEG puis réenregistrée en PNG est considérée comme une entrée propre, même si elle porte des traces JPEG. Un logo ou une bande dessinée propre peut tout de même utiliser la restauration apprise, après mesure sur l'image, si sa case est retenue pour la restauration apprise ([3.6](#36-auto)).

**Illustrations non retenues.** Les résultats divergent selon les conditions ; les valeurs de la recherche de restauration poussée ne sont donc pas utilisées. Il reste possible de les réexaminer avec d'autres dégradations (bruit fort, autre flou, originaux nets au départ) et des images plus grandes.

**Portée de la recherche.** La recherche repose sur de petits fragments (entrée de 64 px) et 3 images par type. La quantité d'accentuation, le dépassement, etc. avaient tendance à se coller au bout de leur plage, et élargir la plage n'apportait pas plus de +0,1 dB.

**Un facteur automatique qui ne regarde que la mémoire.** Il n'y a pas de limite de temps de traitement. À 8×, le résultat atteint plusieurs centaines de mégapixels. Le budget mémoire est une estimation de la mémoire de l'appareil, et le 「garanti」(보장) s'entend par rapport à ce budget, car le navigateur n'indique pas précisément la mémoire restante.

**Gradation des entrées 8 bits.** L'entrée est lue en 8 bits en passant par un canevas du navigateur. Le tramage et l'enregistrement 16 bits ne font que préserver les valeurs intermédiaires nouvellement créées par l'agrandissement ; ils ne suppriment pas les bandes déjà présentes dans l'original (surtout à 1× ou sur des surfaces très plates). Sans tramage, l'enregistrement 8 bits est un simple arrondi et les bandes s'élargissent du facteur.

**Gestion des couleurs.** Le gamut large n'est préservé que jusqu'au Display P3. Les originaux contenant des couleurs hors P3, comme en Adobe RGB, BT.2020 ou ProPhoto, sont réduits dans le P3, et le PNG enregistré porte un profil P3, car le canevas ne propose que le sRGB et le Display P3 comme espaces de travail. Cela reste moins réducteur qu'une lecture en sRGB (en surface CIE xy, le triangle BT.2020 est couvert à 53 % par le sRGB et à 72 % par le P3). Préserver le profil d'origine tel quel exigerait de lire sans conversion de couleurs, de traiter dans ce codage et de rejoindre le profil ; c'est laissé à une fonction distincte. Les navigateurs qui ne prennent pas en charge le canevas P3 (par exemple Firefox actuellement) lisent en sRGB comme auparavant. Les images collées sont toujours considérées comme sRGB. Si un AVIF ne place l'information de couleur que dans le flux AV1 (en-tête de séquence), sans boîte `colr`, elle n'est pas lue et l'image est considérée comme sRGB (les encodeurs courants comme libavif écrivent `colr`). Les navigateurs sans `DecompressionStream` (Safari 15.2 à 16.3) ne peuvent pas décompresser le profil iCCP compressé du PNG ; un PNG qui signale son gamut large uniquement par iCCP, sans cICP, est alors considéré comme sRGB. L'analyse de 「Auto」 (classification, mesures détaillées, couleurs auto) demande au navigateur les valeurs sRGB même pour les images P3, ce qui la maintient dans la référence sRGB sur laquelle le classifieur a été entraîné. Le chemin d'enregistrement par canevas des navigateurs sans compression en flux ne joint pas directement de profil P3.

**Hypothèse de taux de compression.** Le facteur automatique compte le taux de compression du PNG enregistré comme le maximum mesuré par facteur sur 47 images, plus une marge de 10 % (en 16 bits avec la texture activée, 0,934 × 1,1, soit 102 % de la taille non compressée). Une image bien plus bruitée que ces 47 images se compresse moins que prévu, et la mémoire peut manquer pendant l'enregistrement même avec un facteur 「garanti」. Le taux de compression a été mesuré sur des résultats produits avec les préréglages du moteur et les valeurs de la recherche de restauration poussée, et non sur des résultats de la restauration apprise. Le 「garanti」 des réglages de la restauration apprise reprend le même taux de compression.

**Données manquantes.** Le cache RGBA pour l'apprentissage du classifieur (environ 1,3 Go) et les données d'expérience sur la grille DCCI (environ 1,3 Go) ne sont pas dans le dépôt en raison de leur taille. Tous deux peuvent être régénérés à partir des originaux de `data/ds`. Les données de la restauration apprise (`data/learn`) se trouvent elles aussi hors du dépôt ([9.2](#92-données)).

---

## 12. Historique des versions

### v1.4.3 — Installation et mises à jour

- Le bouton de mise à jour en haut à droite ouvre la page d’installation et de mise à jour dans un nouvel onglet. Lors de la première installation, vous pouvez revenir à l’application une fois tous les fichiers nécessaires téléchargés.

### v1.4.2 — Correction : calcul sans fin à l'affichage des grands résultats

- **Le calcul se termine même si les tuiles visibles dépassent la capacité du cache.** Quand un grand résultat était affiché ajusté à la fenêtre et légèrement déplacé, les tuiles nouvellement calculées chassaient des tuiles visibles, qui étaient recalculées à leur tour, sans fin. Désormais, seules les tuiles qui tiennent ensemble dans le cache sont calculées, puis le calcul s'arrête. Dans un test où 20 tuiles sont visibles, 239 calculs sont passés à 5.
- **L'estimation de la mémoire de la restauration apprise à 6 · 8 · 12× était bien trop élevée ; elle est corrigée.** Avec le facteur automatique, la restauration apprise était parfois écartée au motif que le rendu n'était pas garanti, alors que l'image tenait largement.
- **La durée estimée ne s'appuie que sur une vitesse mesurée dans les mêmes conditions.** Après un traitement avec un noyau rapide puis un passage à la restauration apprise, l'estimation était plusieurs fois trop courte. Elle n'apparaît désormais que si le noyau, le facteur et la moyenne des directions sont identiques.
- Lors de l'enregistrement en PNG, la barre de progression avance à chaque tuile. Une fois que 「Auto」 a choisi la restauration apprise, la mesure de 「Agrandir par étapes」, inutile dans ce cas, n'est plus faite.
- Les résultats de restauration apprise repris par 「Enregistrer puis mettre à jour」 peuvent toujours être affichés et enregistrés dans une version dont les poids ont changé.
- Les résultats d'agrandissement sont identiques à l'octet près à ceux de la v1.4.1.

### v1.4.1 — Corrections : transparence très faible et réglages modifiés pendant 「Auto」

- **La transparence très faible ne devient plus noire.** Lors d'un agrandissement avec la restauration apprise, les zones formées uniquement d'un alpha inférieur à 24/255 (halos et ombres doux) perdaient leur couleur et devenaient noires. Du blanc à alpha 13 donnait du noir. Désormais, s'il n'y a pas de couleur à emprunter autour, la zone garde sa propre couleur.
- **Les réglages modifiés pendant la mesure de 「Auto」 sont conservés.** Si le facteur ou l'objectif changeait pendant la comparaison d'une image propre avec la restauration apprise, les anciennes valeurs revenaient à la fin de la mesure. Désormais, les réglages sans rapport avec la comparaison, comme l'objectif ou le tramage, restent tels quels, et si un réglage comparé, comme le facteur ou le noyau, a changé, cette mesure n'est pas appliquée.
- Les résultats des images opaques sont identiques à l'octet près à ceux de la v1.4.0.

### v1.4.0 — Restauration apprise, moyenne des orientations, jury de perception

- **Restauration apprise (nouveau noyau de reconstruction).** Un petit réseau convolutif (sept couches de convolution 3×3, 48 canaux, environ 126 000 poids), entraîné sur des paires formées d'une image réduite et de son original, détermine les nouveaux pixels. On l'utilise en choisissant le noyau 「Restauration apprise · petit réseau de neurones (base 2·3·4×)」 ou avec le préréglage 「Restauration apprise · petit réseau de neurones」. Quatre jeux de poids (2·4× × images propres · JPEG) et le noyau WebAssembly sont embarqués dans le fichier, qui atteint environ 3 Mo. Le 3× réduit le résultat du réseau 4× par moyenne de surface en lumière linéaire, et les facteurs au-delà de 4× agrandissent le résultat 4× avec Catmull-Rom. Sur les 62 fragments de validation du banc d'essai sur images réelles, le gain par rapport au 「Auto」 de la v1.3.1 est de +5,75 dB à 2× sur entrée propre (62/62), de +3,65 dB à 4× sur entrée propre (62/62) et de +2,53 dB à 4× sur entrée JPEG (59/62) ([4.22](#422-restauration-apprise-petit-réseau-convolutif), [9.11](#911-restauration-apprise--banc-dessai-sur-images-réelles)).
- **Noyau WebAssembly.** Les convolutions sont calculées en WebAssembly SIMD. Le résultat est identique au bit près à celui de la version JS, et la vitesse sur un cœur est passée de 0,2 à 0,5 à 3 à 16 GMAC/s. Les navigateurs sans WebAssembly SIMD donnent le même résultat avec la version JS ([8. Optimisation](#8-optimisation)).
- **Moyenne des orientations.** L'entrée est fournie plusieurs fois au réseau, retournée et transposée, et les résultats sont moyennés. On choisit entre 「1 orientation (rapide)」 · 「4 orientations (retournements · 4× le temps)」(4방향 (뒤집기 · 4배 시간)) · 「8 orientations (le plus précis · 8× le temps)」(8방향 (가장 정확 · 8배 시간)), la valeur par défaut étant 8 orientations. Sur les 62 fragments de validation en entrée JPEG 4×, par rapport à 1 orientation, 4 orientations donnent +0,206 dB (62/62) et 8 orientations +0,252 dB (62/62). Les préréglages et 「Auto」 ne modifient pas cette valeur ([4.23](#423-moyenne-des-orientations)).
- **Alignement des gris.** Les cellules dont le champ récepteur est entièrement gris donnent un résultat gris lui aussi. Sur une entrée grise, l'écart entre canaux, qui allait jusqu'à 8 niveaux avec le réseau 2× · 18 niveaux avec le réseau 4×, est désormais de 0 ([4.24](#424-alignement-des-gris)).
- **Effacement de la grille de cellules.** La légère mosaïque à l'échelle du pixel de l'original qui subsiste dans le résultat de la restauration apprise n'est effacée que lorsque l'objectif est 「Perception」 et que l'intensité de perception est supérieure à 0 %. Sur les 62 fragments de validation en entrée JPEG 4×, l'indice de grille descend de 1,42 à 1,15 (bicubique 1,18), pour un PSNR de −0,02 dB (valeurs mesurées avec les poids 4× pour JPEG de l'époque de la conception, [4.25](#425-effacement-de-la-grille-de-cellules), [9.13](#913-alignement-des-gris-et-effacement-de-la-grille-de-cellules)).
- **Adoption de la restauration apprise par 「Auto」.** 「Auto」 choisit la restauration apprise pour les 69 cases qui ont passé la règle d'adoption sur les fragments de validation (à 2·3·4×, les huit types hors pixel art ; à 6·8×, 21 cases). Les fichiers JPEG suivent la table, et les images en format sans perte (PNG · BMP · GIF) ne l'utilisent que si la mesure sur l'image est meilleure. Elle n'est pas utilisée pour les WebP · AVIF · HEIC compressés avec perte. Avec le facteur automatique, pour un fichier JPEG et une case retenue, un facteur non garanti avec les réglages du moteur est examiné une fois de plus avec la mémoire des réglages de la restauration apprise. Le résultat de 「Auto」 diffère de celui de la v1.3.1 pour les cases où la restauration apprise est retenue ([4.27](#427-adoption-de-la-restauration-apprise-par-auto-et-configuration-de-perception)).
- **Classifieur fin à 12 classes et par familles.** Avec les mêmes 27 caractéristiques que le classifieur à 9 classes, il départage 12 classes fines, puis additionne les probabilités pour déterminer l'une des quatre familles de poids (images naturelles · graphiques vectoriels · texte et écrans · bande dessinée). En validation croisée sur des données réelles, il atteint 94,9 % par famille, et 97,8 % en ne gardant que les échantillons de confiance d'au moins 0,7. La décision à 9 classes reste celle de l'ancien classifieur. En effet, la changer dégradait le chemin du moteur de −0,403 dB en moyenne. Cette version n'embarquant que quatre jeux de poids généraux, la famille sert pour l'instant à choisir la configuration de perception ([4.26](#426-classifieur-fin-à-12-classes-et-par-familles), [9.14](#914-classifieur-fin-et-par-familles)).
- **Jury de perception et configuration de perception.** L'intensité à ajouter par-dessus la restauration apprise en 「Perception」 a été fixée par un jury. Les juges (des modèles de langage qui regardent des images), 9 → 31 → 11, interviennent en trois tours. Au 1er tour à 2×, les candidats sur la base de la restauration apprise avaient 91 à 100 % de votes favorables, ceux sur la base du moteur 26 à 28 %. À 4×, les taux de votes corrigés sont Précision 36 % · Perception 50 % 28 % · Perception 100 % 17 % · Perception 150 % 17 % (en nombre de votes avant correction, 31 % · 27 % · 21 % · 21 %), et parmi les familles seule la bande dessinée plaçait Perception 50 % en tête. C'est pourquoi, quand 「Auto」 choisit la restauration apprise en 「Perception」, il règle l'intensité de perception à 0 % pour les images naturelles · graphiques vectoriels · texte et écrans et à 50 % pour la bande dessinée, et la met à 0 % si la confiance de la famille est inférieure à 0,7 ([9.15](#915-jury-de-perception)).
- **Intensité de perception de 0 à 150 %.** La plage, qui allait de 25 à 150 %, a été élargie. 0 % signifie que le traitement de perception n'est pas ajouté, et le résultat est le même qu'en 「Précision」.
- **Restauration des sources floues.** Une image déjà agrandie une fois, une image prise sur un écran agrandi ou une image écrasée est d'abord réduite à la taille qu'elle contient réellement (⅔ · ½ · ⅓ · ¼), puis restaurée par restauration apprise. L'image réduite est nette pixel par pixel et correspond donc de nouveau aux conditions apprises par le réseau. Elle se fixe image par image et est désactivée par défaut. 「Sans réduction」 n'enlève rien et n'emploie que les poids pour flou·JPEG ([2.11](#211-le-point-de-départ-nest-pas-le-nombre-de-pixels-mais-ce-que-limage-contient), [3.11](#311-restauration-des-sources-floues)).
- **Détection des sources floues par 「Auto」.** À 2×, 「Auto」 mesure l'image (rapport d'octaves, test de restauration) et active ⅔ ou ½. Sur les 1 425 images de validation, 340 des 365 images touchées (93 %) se sont améliorées (gain moyen des images touchées +1,35 dB), et les originaux nets n'ont pas été touchés. Mesurée de nouveau sur tout le déroulement de 「Auto」, cela donne 326 sur 351 images touchées, +1,32 dB en moyenne. Aux autres facteurs, seul le message 「Source apparemment floue」 est affiché ([4.28](#428-détection-des-sources-floues-et-restauration), [9.16](#916-restauration-des-sources-floues)).
- **Corrections (problème qui existait déjà en v1.3.1).** Quand l'original préparé était réutilisé à un autre facteur, le rayon automatique de l'accentuation restait celui du facteur précédent ; c'est corrigé (seul le cas réutilisé varie, de 1 niveau au plus, et le premier résultat calculé est identique au bit près à la version de référence). La ligne d'intensité de perception qui apparaissait même en 「Précision」 est aussi corrigée.
- **Banc d'essai sur images réelles et tests.** Avec 124 fragments de 384×384 tirés d'œuvres CC0 ou du domaine public (8 d'exploration et 8 de validation par type, 7 de chaque pour UI et bande dessinée), on mesure 2·3·4× × entrée propre · entrée JPEG ; 6·8× est mesuré sur 80 fragments de cinq types, et le test de robustesse sur trois conditions JPEG. Quatre tests ont été ajoutés (`cnn_engine.js` ✓ 46, `cnn_browser.js`, `e2e_auto_cnn.js`, `research/wasm/bench_conv.js`, [9.1](#91-invariants)).

### v1.3.1 — B-spline au lieu de l'interpolation du navigateur pour l'original

- Quand l'original est agrandi à l'écran (image tout juste ouverte, côté gauche de Comparer à l'original, remplissage avant le calcul des tuiles), l'application l'agrandit elle-même avec une B-spline cubique (B=1, C=0, la plus lisse des cubiques, sans ringing) au lieu de l'interpolation du navigateur. Aucune marche de pixel n'est visible. Sur un damier noir et blanc, les valeurs à l'écran correspondent à une B-spline calculée à part à un niveau près. Pendant un glissement, l'image calculée est décalée et réutilisée.
- Le résultat montre ses propres pixels tels quels (plus proche voisin) en zoom avant, et n'est lissé qu'en zoom arrière.
- Sur les écrans de rapport de pixels 3×, le canevas est dessiné à 1:1 avec les pixels de l'écran, si bien que le navigateur ne le floute plus en l'étirant.
- Les calculs et les fichiers enregistrés sont identiques à ceux de la v1.3.0.

### v1.3.0 — Aide, manuel et article pour développeurs

- Trois documents distincts : **Aide** (`help.html`, guide en termes simples et questions fréquentes), **Manuel** (`instruction.html`, chaque élément d'écran, réglage, enregistrement, mémoire, raccourci et dépannage) et **Article pour développeurs** (`paper.html`, l'original coréen de ce README, formules en MathML). Les onglets en haut permettent de passer de l'un à l'autre, et le repère d'onglet se déplace comme un ressort.
- Un petit bouton **?** à l'extrême droite de la barre supérieure de l'application (la touche <kbd>?</kbd> fait de même). Il ouvre l'aide dans un nouvel onglet, si bien que les images chargées dans l'application restent. Pour garder la barre sur une ligne avec ce bouton en plus, les boutons n'affichent que leur icône à 640 px ou moins, et les espacements sont réduits à 500 px ou moins.
- La position du panneau de réglages, décrite à tort comme « à droite de l'écran », est corrigée en « à gauche ».

### v1.2.2 — Retouches de 「Auto」 et des boutons

- Appuyer sur 「Auto」 dans la ligne du facteur déplace maintenant aussitôt le facteur vers le plus grand garanti avec les réglages actuels (auparavant, il ne se déplaçait qu'avec le bouton 「Auto」). Le bouton 「Auto」 cherche toujours à nouveau avec les réglages propres à chaque facteur.
- Dans 「Objectif」, le repère derrière 「Précision」 et 「Perception」 glisse désormais vers l'option choisie comme un ressort (il dépasse une fois puis se stabilise en environ 0,5 s ; avec le réglage de mouvement réduit, il se déplace aussitôt). Appuyer sur un autre facteur désactive 「Auto」.
- Appuyer sur 「Auto」 affiche désormais la progression par un orange plus foncé qui remplit le bouton de gauche à droite. Il atteint 100 % 0,7 s après la fin de l'analyse et des mesures, et **Lancer l'agrandissement** reste désactivé jusque-là (pour ne pas être pressé à l'instant où elles finissent). Choisir soi-même un préréglage après 「Auto」 indique désormais que 「Auto」 a été désactivé, et une mesure encore en cours s'arrête pour ne pas écraser ce choix.

### v1.2.1 — Nom et affichage de la version

- Le titre de l'application devient **Upscaly: 무손실 지향 확대기** (Upscaly : agrandisseur d'images visant l'absence de perte), et la version (v1.2.1) s'affiche à côté du nom dans la barre du haut. Sur les écrans étroits (720 px ou moins), seuls « Upscaly » et la version s'affichent.
- Les calculs et les fichiers enregistrés sont identiques à ceux de la v1.2.0.

### v1.2.0 — Deux objectifs : précision et perception

- **「Objectif : Précision · Perception」.** Par défaut, 「Précision」 agrandit au plus près de l'original comme avant (la sortie est identique octet par octet à la v1.1.1). 「Perception」 porte la pente des contours et le contraste local au niveau de la vérité terrain pour une image plus nette à l'œil. Elle ne dépasse jamais la plage de luminosité du voisinage, donc aucun liseré blanc n'apparaît. Sur 70 cas de validation, l'erreur par rapport à la vérité terrain passe de 0,600 à 0,505, avec un bruit sur les aplats ×1,05 et un PSNR de −0,12 dB ([2.9](#29-précision-et-perception-sont-deux-objectifs-différents), [9.10](#910-netteté-perçue)).
- Intensité de perception de 25 à 150 % ; les préréglages et 「Auto」 ne modifient pas ce choix. Le facteur automatique tient compte de la marge, de la mémoire et du taux de compression du PNG enregistré en mode 「Perception」.

### v1.1.1 — Corrections issues de la revue de code

- **Images transparentes agrandies par étapes.** Aux étapes intermédiaires, l'alpha subit aussi les mêmes poids directionnels, la même plage par cellule et la même accentuation entre étapes que la couleur. Avec DCCI 4×, l'erreur de couleur des bords semi-transparents est passée d'un maximum de 19 à 38 niveaux à 1 à 4 niveaux, et les jointures entre tuiles du préréglage logo 4× (jusqu'à 206 niveaux) ont disparu.
- **Valeur initiale de 「Agrandir par étapes」.** Si vous modifiez la case ou cliquez sur 「Auto」 avant la fin de la mesure faite juste après l'ouverture d'une image, la mesure terminée en retard n'écrase plus votre choix.
- **Vérification des canevas vides.** Si le canevas de l'original est entièrement transparent, l'original est lu directement par fragments pour vérifier s'il contient des pixels visibles, et l'enregistrement par canevas recherche un pixel visible du résultat et vérifie cette position. La limite du canevas est détectée même si le coin inférieur droit est transparent à l'origine ou si un seul point est visible.
- **Couleurs claires de la restauration de texture.** Le rapport d'éclaircissement est limité par la marge du plus grand canal, si bien que la teinte des couleurs claires et saturées ne change plus. La constante a été réajustée en conséquence (5,915 → 6,256), et les mesures ont été refaites après avoir été ramenées aux mêmes conditions que 「Auto」. Le débordement d'un facteur 1,8 de la texture en mode gamma, avec 「Calculer en lumière linéaire」 désactivé, a aussi été corrigé.
- **Détection du gamut.** Même si plus de 2 Mo de métadonnées ou de boîtes (XMP étendu JPEG, chunks texte PNG, mdat AVIF avant meta) précèdent l'information de couleur, les en-têtes sont suivis pour la trouver. Pour l'AVIF, c'est l'information de couleur (colr) rattachée à l'image principale qui est examinée, et non celle d'une vignette ou d'une image auxiliaire ; pour le PNG, cICP est examiné en premier quel que soit l'ordre des chunks, mais si les primaires sont non spécifiées (2), la détection se fait par le profil iCCP. Les fichiers à gamut large sont lus via un `<img>` en Data URL même si la Blob URL est bloquée, ce qui préserve leurs couleurs.
- **Budget après 「Auto」.** 「Auto」 applique, en partant des grands facteurs, les réglages 「Auto」 de chaque facteur et choisit le premier facteur garanti. Le cas où, avec le plus proche voisin et la texture activée, 1200×900 était agrandi à 8× et manquait de mémoire pour la préparation de l'original a disparu. Le cas où l'on restait sur un facteur plus petit lorsque les réglages se répartissaient entre options bon marché et coûteuses selon le facteur a aussi disparu (image UI 4000×3000, facteur actuel 1.25×, agrandissement en trois étapes : 「Aucune garantie」 → 2×).
- **Calcul mémoire du facteur automatique.** Le PNG compressé qui s'accumule pendant l'enregistrement (taux de compression maximal par facteur mesuré en agrandissant 47 images du jeu de données de 1,1 à 4×, plus une marge de 10 %) et les autres originaux préparés restés dans le cache sont comptés. Le facteur choisi peut donc baisser pour les grandes photos (avec un budget de 600 Mo, 4000×3000 donne 2× et non 4×). Changer le nombre de bits d'enregistrement ou la texture recalcule aussi le message d'aide.

### v1.1.0 — 8 bits sans bandes, couleurs du téléphone, restauration de texture, nouvelle validation des logos

- **Tramage 8 bits (activé par défaut).** Lors de la conversion en 8 bits, un tramage fin déterminé par les coordonnées est ajouté, ce qui réduit les bandes dans les dégradés fortement agrandis (indicateur de bandes −44 %). Il peut être désactivé avec la case 「Tramage 8 bits」(8비트 디더링). La sortie 16 bits est identique à l'octet près à celle de la v1.0.0.
- **Préservation du Display P3.** Si le profil colorimétrique du fichier d'origine est plus large que le sRGB, l'image est lue sur un canevas P3, l'écran est aussi dessiné en P3, et le PNG enregistré porte un profil Display P3 (cICP·iCCP). Les rouges et verts P3 ne sont plus écrasés comme auparavant.
- **Restauration de texture (désactivée par défaut).** Un nouveau curseur ajoute la texture fine manquante en fonction de l'intensité de texture de l'original. 20 à 30 % sont conseillés pour les photos et peintures.
- **Nouvelle validation des logos et bandes dessinées.** L'erreur de validation sur entrées propres a été corrigée et les mesures refaites. Les logos utilisent désormais les valeurs de la recherche de restauration poussée pour les entrées JPEG, et les bandes dessinées ne les utilisent plus que pour les entrées JPEG.
- Le README a été entièrement réécrit sous forme d'article.

### v1.0.0 — Première version transférée vers Claude Code

- Le projet développé localement avec Claude a été transféré dans le dépôt. L'application (`upscaler.html`), la version de référence, les tests, les scripts et résultats de recherche et les données (567 originaux, fragments de recherche) ont été versés tels quels.
- Les résultats de conversion sont identiques à l'octet près à la version de référence sur 134 combinaisons.

---

## 13. Références

1. D. Zhou, X. Shen, W. Dong. "Image zooming using directional cubic convolution interpolation." *IET Image Processing* 6(6), 2012.
2. R. Keys. "Cubic convolution interpolation for digital image processing." *IEEE Trans. ASSP* 29(6), 1981.
3. D. P. Mitchell, A. N. Netravali. "Reconstruction filters in computer graphics." *SIGGRAPH* 1988.
4. C. E. Duchon. "Lanczos filtering in one and two dimensions." *J. Applied Meteorology* 18(8), 1979.
5. W. H. Richardson. "Bayesian-based iterative method of image restoration." *JOSA* 62(1), 1972.
6. L. B. Lucy. "An iterative technique for the rectification of observed distributions." *Astronomical Journal* 79, 1974.
7. C. Tomasi, R. Manduchi. "Bilateral filtering for gray and color images." *ICCV* 1998.
8. K. Dabov, A. Foi, V. Katkovnik, K. Egiazarian. "Image denoising by sparse 3-D transform-domain collaborative filtering." *IEEE TIP* 16(8), 2007.
9. A. Zakhor. "Iterative procedures for reduction of blocking effects in transform image coding." *IEEE TCSVT* 2(1), 1992.
10. Y. Yang, N. P. Galatsanos, A. K. Katsaggelos. "Regularized reconstruction to reduce blocking artifacts of block discrete cosine transform compressed images." *IEEE TCSVT* 3(6), 1993.
11. K. He, J. Sun, X. Tang. "Guided image filtering." *IEEE TPAMI* 35(6), 2013.
12. J. Immerkær. "Fast noise variance estimation." *CVIU* 64(2), 1996.
13. V. A. Marchenko, L. A. Pastur. "Distribution of eigenvalues for some sets of random matrices." *Mat. Sbornik* 72(4), 1967.
14. J. Bigün, G. H. Granlund. "Optimal orientation detection of linear symmetry." *ICCV* 1987.
15. R. Achanta, S. Hemami, F. Estrada, S. Süsstrunk. "Frequency-tuned salient region detection." *CVPR* 2009.
16. Z. Wang, A. C. Bovik, H. R. Sheikh, E. P. Simoncelli. "Image quality assessment: from error visibility to structural similarity." *IEEE TIP* 13(4), 2004.
17. G. D. Finlayson, E. Trezzi. "Shades of gray and colour constancy." *Color and Imaging Conference* 2004.
18. J. van de Weijer, T. Gevers, A. Gijsenij. "Edge-based color constancy." *IEEE TIP* 16(9), 2007.
19. H. H. Bauschke, J. M. Borwein. "On projection algorithms for solving convex feasibility problems." *SIAM Review* 38(3), 1996.
20. L. H. Thomas. "Elliptic problems in linear difference equations over a network." Watson Sci. Comput. Lab. Report, Columbia University, 1949.
21. I. Kutskir. "Fastest Gaussian blur (in linear time)." 2013. Article de blog.
22. IEC 61966-2-1:1999. Multimedia systems and equipment — Colour measurement and management — Part 2-1: Default RGB colour space — sRGB.
23. J. Jimenez. "Next generation post processing in Call of Duty: Advanced Warfare." Conférence SIGGRAPH 2014 Advances in Real-Time Rendering. (Bruit à gradient entrelacé)
24. D. J. Field. "Relations between the statistics of natural images and the response properties of cortical cells." *JOSA A* 4(12), 1987.
25. A. van der Schaaf, J. H. van Hateren. "Modelling the power spectra of natural images: statistics and information." *Vision Research* 36(17), 1996.
26. International Color Consortium. "ICC.1:2022 Image technology colour management — Architecture, profile format, and data structure." 2022.
27. W3C. "Portable Network Graphics (PNG) Specification (Third Edition)." 2025. (Chunk cICP)
28. SMPTE EG 432-1:2010. Digital Source Processing — Color Processing for D-Cinema. (Primaires P3)
29. R. A. Ulichney. *Digital Halftoning*. MIT Press, 1987.
30. W. Shi, J. Caballero, F. Huszár, J. Totz, A. P. Aitken, R. Bishop, D. Rueckert, Z. Wang. "Real-time single image and video super-resolution using an efficient sub-pixel convolutional neural network." *CVPR* 2016. (Réarrangement de pixels)
31. C. Dong, C. C. Loy, X. Tang. "Accelerating the super-resolution convolutional neural network." *ECCV* 2016.
32. K. He, X. Zhang, S. Ren, J. Sun. "Delving deep into rectifiers: Surpassing human-level performance on ImageNet classification." *ICCV* 2015. (PReLU)
33. P. Charbonnier, L. Blanc-Féraud, G. Aubert, M. Barlaud. "Two deterministic half-quadratic regularization algorithms for computed imaging." *ICIP* 1994. (Perte de Charbonnier)
34. R. Timofte, R. Rothe, L. Van Gool. "Seven ways to improve example-based single image super resolution." *CVPR* 2016. (Moyenne par retournement et transposition)
35. Y. Romano, J. Isidoro, P. Milanfar. "RAISR: Rapid and accurate image super resolution." *IEEE Trans. Computational Imaging* 3(1), 2017.
36. W3C. "WebAssembly Core Specification, Version 2.0." (SIMD à largeur fixe)

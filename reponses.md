Partie B

B2/

ligne2: A=8unités B=4 unités
Ligne3: A=3 unités B=6 unités C=3 unités
Ligne 5: A=7 unités B= 4 unités C=5 unités
B4/

le total de unités de la ligne 2 (8+4) et de la ligne 3 (3+6+3)

B6/

le totale des unités de la ligne 5 est 7+4+5=16 , ce qui dépasser les 12 colonnes disponible sur un ligne bootstrap. Le bloc c (col-5) passe donc automatiquement a la ligne.

B7/

.container center conetnu avec un largeur maximale fixe selon la taille de l'écran , tandis que container-fluid occupe toujours 100% de la largeur disponible. on choisi container pour une lecture confortable et container-fluid pour des bandeaux de bord

B8/

Sans div.row les colonnes s'empilent verticalement les unes sous les autres. le role de .row est d'activer flexbox et de compenser les gouttieres latérales des colonnes grace a ses marges négative
Partie C

C1/

<table border="2">
<tr>
<th>Écran</th>	<th>Abréviation dans la classe</th>	<th>Largeur minimale</th>
</tr>
<tr>
<td>Très petit (téléphone)</td>	<td>Aucun</td>	<td> < 576px </td>
</tr>
<tr>
<td>Petit</td>	<td>sm</td>	<td>≥576px</td>
</tr>
<tr>
<td>Moyen (tablette)</td>	<td>md</td>	<td>≥768px</td>
</tr>
<tr>
<td>Large (ordinateur)</td>	<td>lg</td>	<td>≥992px</td>
</tr>
<tr>
<td>Très large</td>	<td>xl</td>	<td>≥1200px</td>
</tr>
<tr>
<td>Très très large</td>	<td>xxl</td>	<td>≥1400px</td>
</tr>
</table>

C2/

bloc 1: téléphone= A: 12, B: 12, C: 12, tablette= A: 6, B: 6, C: 6, ordinateur= A: 3, B: 3, C: 3,
bloc 2: téléphone= A: 12, B: 6, C: 6, tablette= A: 4, B: 8, C: 12, ordinateur= A: 3, B: 6, C: 3,

C6/

La mise en page change exactement a 768px(md) et a 992 px(lg)

C7/

Si un camarade écrit col-12 col-md-12 col-lg-12, il peut supprimer col-md-12 et col-lg-12. En Bootstrap (« mobile first »), une classe s'applique à partir de son point de rupture et res
Partie D

D2/

Seconde façon pour centrer la ligne 1 sans décalage (offset-4) : utiliser justify-content-center sur la .row (< div class="row justify-content-center">) avec < div class="col-4">.

D3/

Une gouttière (gutter) est l'espacement entre les colonnes d'une grille (géré par le padding horizontal et la marge verticale des colonnes). La lettre x contrôle l'espacement horizontal (gx-_) et la lettre y contrôle l'espacement vertical (gy-_).

D5/

Les anciennes classes pull et push de Bootstrap 3 sont remplacées dans Bootstrap 5 par les classes order-\* (ex. order-md-first, order-md-1, etc.).

D6/

La touche Tab suit l'ordre du code HTML (1. Article -> 2. Photo -> 3. Menu), et non l'ordre visuel à l'écran. Pour une personne naviguant au clavier ou avec un lecteur d'écran, le focus saute de manière illogique sur la page (il parcourt le contenu principal avant d'atteindre le menu situé pourtant en haut à gauche).
Partie E

E3/

On a écrit col-6 (et non col-4), car toute .row imbriquée à l'intérieur d'une colonne est de nouveau divisée en 12 sous-unités. B et C se partagent donc ces 12 unités à parts égales (12 / 2 = 6).

E4/

Non, il ne faut jamais remettre un .container à l'intérieur d'une colonne (cela ajouterait des marges latérales indésirables et limiterait la largeur). On place directement une .row dans la colonne.
Parie F

<table>
<tr>
<th>Zone</th>	<th>Téléphone (< 768px)</th>	<th>Tablette (md ≥ 768px)</th>	<th>Ordinateur (lg ≥ 992px)</th>
</tr>
<tr>
<td>En-tête : nom et slogan</td>	<td>12 et 12 (empilés)</td>	<td>6 et 6 (ou auto / between)</td>	<td>6 et 6 (ou auto / between)</td>
</tr>
<tr>
<td>Article à la une et « Les plus lus »</td>	<td>12 et 12</td>	<td>12 et 12</td>	<td>8 et 4</td>
</tr>
<tr>
<td>Derniers articles (6)</td>	<td>12 (1 par ligne)</td>	<td>6 (2 par ligne)	</td><td>4 (3 par ligne)</td>
</tr>
<tr>
<td>Dossiers (2)</td>	<td>12 (image au-dessus)</td>	<td>6 et 6 (côte à côte, Dossier 2 inversé)</td>	<td>6 et 6 (côte à côte, Dossier 2 inversé)</td>
</tr>
<tr>
<td>Chiffres (4)</td>	<td>6 (2 par ligne)</td>	<td>6 (2 par ligne)</td>	<td>3 (4 par ligne)</td>
</tr>
<tr>
<td>La lettre du mois</td>	<td>12	</td><td>8 (centré)</td>	<td>6 (centré)</td>
</tr>
<tr>
<td>Pied de page</td>	<td>12, puis 6 et 6</td>	<td>12, puis 6 et 6</td>	<td>6 (gauche) et 6 (droite divisée en 6 et 6)</td>
</tr>
</table>
Partie G

G8/

Il faut mettre le container à l'intérieur du <header>. Ainsi, la balise <header> (avec son fond sombre bg-dark) s'étend sur 100 % de la largeur de l'écran, tandis que le .container aligne les textes avec le reste de la page. Si on faisait l'inverse, le fond sombre s'arrêterait aux bords du conteneur.

G9/

Rien du tout ! Comme le découpage est défini sur la ligne avec row-cols-1 row-cols-md-2 row-cols-lg-3, le 7e article se placera automatiquement sur une nouvelle ligne en respectant le même alignement.

G10/

Oui, une balise sémantique <article> (ou <aside>) peut tout à fait porter directement les classes de colonne (col-\*) tant qu'elle est l'enfant direct d'une .row.
Partie H

H1/

Visuellement : « Programme » et « Horaires » touchent les bords de l'écran et une barre de défilement horizontale apparaît en bas ; « Horaires » passe sous « Programme » même sur grand écran ; « Salle 1 » et « Salle 2 » sont empilés ; « Inscription » n'est pas centré ; « Plan » et « Adresse » ne changent pas d'ordre.

H2/

<table>
<tr>
<th>Erreur</th> <th>Effet visible</th>	<th>Règle de la grille non respectée</th>	<th>Correction</th>
</tr>
<tr>
<td>1</td>	<td>Barre de défilement horizontale et blocs collés aux bords</td>	<td>Une .row doit toujours être placée dans un .container</td>	<td>Entourer la 1re .row d'un <div class="container"></td>
</tr>
<tr>
<td>2</td>	<td>« Programme » et « Horaires » ne font pas 12 colonnes sur mobile</td>	<td>La classe col-xs-* n'existe plus en Bootstrap 5	</td><td>Remplacer col-xs-12 par col-12</td>
</tr>
<tr>
<td>3</td>	<td>« Horaires » passe à la ligne sur ordinateur</td>	<td>Le total des colonnes dépasse 12 (8 + 5 = 13)</td>
</tr>
<tr>
<td>4</td>	<td>« Salle 1 » et « Salle 2 » restent empilés</td>	<td>Les colonnes doivent être enfants directs d'une .row</td>	<td>Ajouter <div class="row"> entre .container et les colonnes</td>
</tr>
<tr>
<td>5</td>	<td>« Inscription » reste collé à gauche</td>	<td>La syntaxe col-md-offset-2 (Bootstrap 3) n'existe plus</td>	<td>Utiliser offset-md-2</td>
</tr>
<tr>
<td>6</td>	<td>« Plan » et « Adresse » ne s'inversent pas sur ordinateur</td>	<td>Les classes col-md-push-* et col-md-pull-* n'existent plusv	<td>Utiliser order-md-2 sur Plan et order-md-1 sur Adresse</td>
</tr>
</table>

H4/

Trois conseils pour le stagiaire :
Toujours respecter la hiérarchie stricte : container > row > col-_ > contenu.
Vérifier que la somme des colonnes (et des décalages offset) d'une même ligne ne dépasse jamais 12.
Consulter la documentation officielle de Bootstrap 5.3 (utiliser col-_, offset-_ et order-_ au lieu des anciennes classes Bootstrap 3).

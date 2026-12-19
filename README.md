# Colossus : le son de la bataille des dunes

Une partie entière de la bataille des dunes de Colossus, jouée à la souris et au clavier par une IA (Claude) dans l'éditeur Unity, avec le niveau de chaque son mesuré toutes les demi-secondes.

**La page complète, avec les graphiques : https://livazz.github.io/colossus-mixage-dunes/**

| | |
|---|---|
| ![La corde aux jambes du colosse](images/corde-aux-jambes.jpg) | ![La mort du colosse](images/mort-du-colosse.jpg) |
| 1 min 03 s : la corde aux jambes du colosse | 7 min 17 s : la mort du colosse |

## La partie en bref

- 7 min 52 s relevées, du titre à la fin ; 884 mesures du son.
- 20 000 soldats, 2 généraux à cheval, 10 lieutenants, et le colosse du désert.
- 560 m de galop, la charge dans l'armée, une flèche à corde dans les jambes du colosse, sa chute, puis six minutes d'escalade et de coups d'épée.
- Le héros a glissé 38 fois en remontant ; la vie du colosse est passée de 320 à 253, et l'essai l'a achevé par un raccourci.

## Ce que la partie a montré

- Le total touche presque le maximum pendant le combat : huit pointes à −1,5 ou plus, et le maximum atteint à 6 min 35. La mesure est faite avec le volume général à moitié ; à plein volume, tout monterait de 6 et saturerait.
- La musique couvre les bruitages du combat : 12 à 15 au-dessus de l'épée, 20 au-dessus des pas. Avec neuf pistes ensemble, leur somme dépasse à elle seule le maximum.
- Chaque geste d'épée déclenche un accent de la musique, même quand le coup part dans le vide : 113 accents dans la partie, au niveau de l'épée elle-même. Deux jouent encore après la mort du colosse.
- Le tambour des pas du colosse prend toute la place près de lui : il s'entend 93 % du temps dans la mêlée, avec jusqu'à six coups superposés. C'est le son le plus fort après les pistes de la musique.
- Les cuivres de la charge reviennent pendant l'escalade : ils se rallument à chaque série de coups sur le dos du colosse et retombent 12 secondes plus tard, huit fois.
- Le palier « des soldats à l'écran » n'a jamais eu son moment : il est entré en même temps que le suivant. Le palier du galop s'est éteint et rallumé quand le cheval a ralenti.
- L'armée de 20 000 soldats est presque muette : cinq sons de soldats en sept minutes, tous dans les deux mêmes secondes. Aucun son de foule, aucun pour les généraux.
- La chute du colosse n'a pas de moment musical : son bruit arrive sous la musique, qui continue. Une piste prévue pour le colosse à genoux ne s'est pas allumée.
- La mort du colosse est plus calme que le combat : le total passe de −15 à −21, puis à −23. La dernière chute est presque inaudible.
- Le désert a la même ambiance que la plaine, à −43 du début à la fin : elle disparaît sous tout le reste dès le galop.
- Des sons partent pour rien : environ 300 sons du paquet d'animation sont lancés sans s'entendre, et les pistes à zéro tournent quand même. 51 sons en même temps, pour 32 places.
- La boucle se répète : les pistes durent 19,2 secondes et reviennent environ dix-neuf fois pendant la mêlée.

## Dans ce dépôt

- `index.html` : la page complète (lecteur de la musique de la partie, déroulé, graphiques, journal des événements, sons joués).
- `donnees/deroule.json` : le relevé, seconde par seconde.
- `images/` : deux vues du jeu pendant la partie.
- `audio/` et `donnees/partition.json` : la musique de la partie, rejouée dans la page par le bouton « Écouter la partie » (une reconstitution à partir du relevé, la musique seule, sans les bruitages).

L'IA n'entend pas : tout vient de mesures. Rien n'a été changé dans le jeu pour ce relevé.

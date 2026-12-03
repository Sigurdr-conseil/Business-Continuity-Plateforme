# Les aventures de Nounours

Jeu éducatif hors ligne pour un enfant de 5 ans (Grande Section) : nombres, logique, découverte du monde et géographie, en sessions de 10 à 15 minutes. L'enfant gagne des objets pour habiller son ours, Nounours.

**Aucune consigne audio.** Tout se comprend à l'image, son coupé : il n'y a ni voix ni texte à lire pour l'enfant.

- `prototype/index.html` : prototype jouable, un fichier unique sans aucune dépendance réseau.
- `docs/DECISIONS.md` : décisions sur la plateforme, l'équipe et la méthode de lecture, et leurs conséquences sur la spécification.

## Contenu du prototype

Le prototype a dépassé la phase 1 prévue (un seul monde) : 4 îles sur 5 sont jouables, chacune avec 2 niveaux.

| Île | Niveau 1 | Niveau 2 |
|---|---|---|
| Rivière des Nombres | Dénombrer jusqu'à 5, reconnaître le dé, mettre jusqu'à 5 objets | Compter jusqu'à 10, comparer, compléter à 5, mettre jusqu'à 10 objets |
| Montagne Logique | Suites AB, trouver l'intrus | Suites ABC, intrus de forme |
| Jardin Découverte | Couleurs, formes, sur / sous | Saisons, gauche / droite |
| Île du Tour du Monde (géographie) | Reconnaître les paysages (mer, montagne, campagne, ville, désert, banquise, forêt), où vivent les animaux | Lire une carte vue du dessus (mer, plage, rivière, forêt, montagne, village, route), où vivent les animaux avec 4 choix |
| Forêt des Lettres | Fermée | Fermée |

**Pourquoi la Forêt des Lettres reste fermée.** La méthode retenue apprend le son des lettres (« mmm »). Sans aucun audio, ce son ne peut pas être transmis. Cette île ne rouvrira qu'avec des jeux de lettres purement visuels (voir `docs/DECISIONS.md`).

## Comment l'enfant comprend sans voix

| Repère | Ce qu'il signifie |
|---|---|
| **Carte « modèle »** en haut à gauche (en haut de l'écran en portrait) | Ce qu'il faut faire. Flèche = « va avec ». Case orange en pointillés avec **?** = « trouve-le ». Case verte = exemple déjà réussi, à refaire de la même façon. |
| **La main** | Montre le geste : où toucher (île conseillée, coffre, objet neuf dans la chambre), et comment glisser un objet dans le panier. |
| **Le but sur le panier** | Le nombre d'objets à mettre : un dé au niveau 1, un chiffre au niveau 2. |
| **Bouton ?** | Remontre le modèle et la main, sans compter comme une erreur. |

Modèles par exercice : tas d'objets → dé ou nombre (compter) ; dé → groupe d'objets ; deux paniers en exemple, le plus plein ou le moins plein entouré de vert (comparer) ; pastille de peinture (couleur) ; silhouette grise (forme) ; étoile sur ou sous une planche (position) ; flocon, fleur, soleil ou feuille (saison) ; grande flèche (gauche / droite) ; suite d'exemple déjà complétée ; trois ronds et un triangle entouré (intrus) ; voilier, skis, tracteur, feu tricolore, cactus, igloo ou champignon (paysage) ; animal → paysage (milieu) ; vignette du lieu à trouver sur la carte.

**Autres éléments.**
- **Exercices.** Deux gabarits : « Toucher la bonne réponse » (sur une image, une carte ou une galerie d'images) et « Glisser-déposer » (on peut aussi toucher un objet pour le déplacer).
- **Nounours.** Il est dessiné en SVG, avec 5 expressions et 17 objets superposables (9 communs, 8 rares, soit 2 par île).
- **Île conseillée.** Sur la carte, l'île qui brille est la moins jouée des 7 derniers jours.
- **Sauvegarde.** La progression est enregistrée à la fin de chaque exercice, dans un format qui suit les tables SQLite prévues.

Ce qui est en place, conformément à la spécification :

- **Score de maîtrise.** +8 / +3 / −4. Le niveau suivant se débloque après 3 séries à 80 % ou plus, avec toutes les compétences à 80 ou plus. Retour discret au niveau 1 si la moyenne passe sous 40.
- **Erreurs.** 1re erreur : le modèle clignote (et, pour un mauvais chiffre, des points montrent la quantité qu'il représente ; la main remontre le glisser). 2e : indice visuel (choix grisés, nombres sur les paniers, ou ronds à remplir). 3e : la réponse est montrée, les objets se numérotent un par un et la main pointe la bonne réponse, puis un exercice similaire est proposé.
- **Répétition espacée.** Un item raté revient à J+1, puis J+3, puis J+7.
- **Récompenses.** 3, 2 ou 1 étoile selon la réussite. Un coffre garanti à chaque série de 5, sans doublon. Jauge de 30 étoiles : l'enfant choisit un objet parmi 3. Un objet rare thématique à chaque niveau validé dans une île. Animation spéciale après 3 jours d'affilée.
- **Clics au hasard.** Deux erreurs en moins d'une seconde suppriment les étoiles de l'exercice.
- **Durée.** Limite de 10, 15 ou 20 minutes par jour. Une fois atteinte, la série se termine par son coffre, puis Nounours fait la sieste jusqu'au lendemain.
- **Espace parent.** Accès par une question adulte (« tapez quarante-sept »). Tableau de bord : temps de jeu, réussite du premier coup comparée à la zone 70-85 %, maîtrise par compétence, items difficiles, dernières séries. Réglages : prénom, durée, animations réduites, volume des petits sons, effacement.

### Limites assumées du prototype

- **Sons.** Seuls de petits carillons restent (réussite, objet posé). Ils sont facultatifs : le jeu se joue entièrement son coupé.
- **Sauvegarde.** La progression est stockée dans le navigateur : elle reste sur cet appareil et disparaît si l'on efface les données de Chrome.
- **Fonctions absentes.** Pas de prénom enregistré au micro, pas d'export chiffré, pas de multi-profils ni d'album photo (prévus en V1).
- **Durée par jour, pas par session.** La limite porte sur le temps total de la journée. C'est une interprétation de la spécification : sans cela, l'enfant pourrait relancer une session aussitôt.

## Tester avec l'enfant

1. Ouvrir le lien sur le téléphone Android, dans Chrome. Toucher le bouton plein écran et tourner le téléphone à l'horizontale.
2. Dans l'espace parent (cadenas), saisir le prénom et choisir 10 minutes.
3. Laisser l'enfant jouer **sans aide** et noter :
   - les exercices où il touche le bouton **?** ou ne comprend pas le modèle (noter lesquels) ;
   - les moments où il se tourne vers vous ;
   - s'il clique au hasard pour gagner des coffres ;
   - s'il va de lui-même dans la chambre de Nounours.
4. Après 5 séries, regarder le taux de « réussite du premier coup » dans l'espace parent. La zone visée est de 70 à 85 %.

Le critère de passage en phase 2 est celui de la spécification : l'enfant joue seul pendant 10 minutes.

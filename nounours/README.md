# Les aventures de Nounours

Jeu éducatif hors ligne pour un enfant de 5 ans (Grande Section) : lettres, nombres, logique, découverte du monde et géographie, en sessions de 10 à 15 minutes. L'enfant gagne des objets pour habiller son ours, Nounours.

**Aucune consigne audio.** Tout se comprend à l'image, son coupé : il n'y a ni voix ni texte à lire pour l'enfant.

- `prototype/index.html` : prototype jouable, un fichier unique sans aucune dépendance réseau.
- `docs/DECISIONS.md` : décisions sur la plateforme, l'équipe et la méthode de lecture, et leurs conséquences sur la spécification.

## Contenu du prototype

Les 5 îles sont jouables. Chacune propose **9 jeux** (10 pour la Forêt des Lettres) et **5 niveaux de difficulté**, soit 46 jeux. Chaque île démarre avec 5 à 7 jeux ; les autres apparaissent aux niveaux suivants. Chaque jeu se durcit lui-même à chaque niveau : plus d'objets, plus de choix, des réponses plus proches les unes des autres.

**Forêt des Lettres** (jeux purement visuels : ni nom ni son de lettre)

| Jeu | Dès le niveau | Du niveau 1 au niveau 5 |
|---|---|---|
| Retrouver la même lettre | 1 | capitales simples, 3 choix → minuscules qui se ressemblent (b d p q), 5 choix |
| Majuscule et minuscule | 1 | lettres qui ont la même forme (O o, S s) → tout l'alphabet ; puis dans l'autre sens ; puis minuscules qui se ressemblent |
| Lettre intruse | 1 | 3 lettres → 5 lettres très proches (E F, m n) |
| Chasse à la lettre | 1 | colorier une lettre dans une grille 2×3 → 4×5, avec des lettres pièges |
| Trier lettres et chiffres | 1 | lettres / chiffres → capitales / minuscules → 3 boîtes « Aa Bb Cc » avec des lettres proches |
| Écrire un mot avec un modèle | 2 | mot de 3 à 5 lettres sous une image → 10 lettres, lettres pièges, modèle en minuscules à recopier en capitales |
| Retrouver le même mot | 2 | 3 mots, une lettre changée → 5 mots, lettres inversées, en minuscules |
| Lettre qui manque dans l'alphabet | 3 | A à F → tout l'alphabet, en minuscules |
| Lettre qui manque dans un mot | 3 | dernière lettre → lettre du milieu, choix proches, modèle en minuscules |
| Capitale et écriture attachée | 2 | capitale → lettre attachée (3 choix) → l'inverse, avec des lettres attachées qui se ressemblent (e l, m n u) → un mot en capitales à retrouver en écriture attachée |

**Rivière des Nombres**

| Jeu | Dès le niveau | Du niveau 1 au niveau 5 |
|---|---|---|
| Compter les objets | 1 | 1 à 4 objets, réponse en dé → 10 à 20 objets, 5 nombres proches |
| Reconnaître les dés | 1 | 1 dé jusqu'à 3 → 2 dés (jusqu'à 12), réponse en chiffre |
| Comparer (plus / moins) | 1 | écart de 3 au moins → écart de 1 ; puis les gros objets trompent l'œil ; puis deux nombres jusqu'à 20 |
| Mettre le bon nombre d'objets | 1 | jusqu'à 5 (but en dé) → 10 à 15 (but en chiffre) |
| Associer un chiffre et une quantité | 1 | jusqu'à 3 → 8 à 15, groupes proches |
| Ranger du plus petit au plus grand | 1 | 3 tours → 5 tours, puis 4 nombres jusqu'à 20 |
| Compléter jusqu'à un nombre | 2 | jusqu'à 5 → jusqu'à 10 |
| Nombre qui manque | 2 | suite jusqu'à 6 → jusqu'à 20, trou au milieu, suites qui descendent |
| Ajouter et enlever | 2 | additions jusqu'à 4 en images → additions et soustractions jusqu'à 10 en chiffres |

**Montagne Logique**

| Jeu | Dès le niveau | Du niveau 1 au niveau 5 |
|---|---|---|
| Suites logiques | 1 | motif AB → AABC, ABCC, trou au milieu, formes ou couleurs proches |
| Trouver l'intrus | 1 | objet différent → forme, couleur, puis quantité différente, parmi 5 |
| Trouver l'image identique | 1 | 2 cases → 6 cases, variantes très proches |
| Associer à son ombre | 1 | objets → animaux → compositions de 2 puis 3 formes |
| Reproduire un modèle | 1 | grille 2×2 → 4×4 à deux couleurs |
| Trier et classer | 1 | 4 objets, 2 boîtes par couleur → 9 objets, 3 boîtes, tailles mélangées |
| Mémoire : ce qui a disparu | 1 | 3 images → 6 images, 5 choix |
| Tableau à double entrée | 2 | 2×2 → 3×3, puis tableau vide |
| Symétrie | 3 | grille 3×4 → 4×6 |

**Jardin Découverte**

| Jeu | Dès le niveau | Du niveau 1 au niveau 5 |
|---|---|---|
| Couleurs | 1 | 4 couleurs → 11 couleurs (marron, gris, noir, blanc), 6 choix |
| Formes | 1 | rond, carré, triangle → 9 formes (losange, ovale, cœur, hexagone), tournées, puis en contour |
| Se repérer | 1 | sur / sous / à côté (3 choix) → devant, derrière, 5 choix |
| Saisons | 1 | 3 arbres → suite des saisons avec un trou au début, au milieu ou à la fin |
| Gauche / droite | 1 | 3 objets → 5 objets ; puis « juste à gauche de celui qui brille » |
| Grand, petit, moyen | 1 | 3 tailles → 4 tailles proches, le moyen, puis la longueur des crayons |
| Ranger dans l'ordre du temps | 2 | 3 images (pomme croquée, bonhomme de neige, bougie) → 4 images (plante, journée, verre) |
| Météo et habits | 3 | quel habit pour ce temps → quel temps pour cet habit |
| Mélanger les couleurs | 4 | rouge + jaune = ? (3 puis 4 choix) |

**Île du Tour du Monde (géographie)**

| Jeu | Dès le niveau | Du niveau 1 au niveau 5 |
|---|---|---|
| Reconnaître les paysages | 1 | 3 choix → 7 paysages |
| Où vivent les animaux | 1 | 12 animaux, 3 → 5 choix ; puis « quel animal vit ici ? » |
| Puzzle de paysage | 1 | 2 pièces → 9 pièces, pièces du même paysage |
| Transports | 1 | voiture, bateau, avion → 8 véhicules ; puis « qui se déplace ici ? » |
| Maisons du monde | 1 | igloo, chalet, tente… 3 → 5 choix, puis dans l'autre sens |
| Lire une carte | 2 | toucher le lieu → dire où est l'épingle, 6 choix |
| Vu de côté, vu d'en haut | 2 | 3 → 5 choix, puis dans l'autre sens |
| Suivre un chemin fléché | 3 | 2 flèches sur 3×3 → 4 flèches sur 4×4 |
| Coder un déplacement | 4 | choisir les flèches qui mènent le canard au drapeau (2 puis 3 flèches) |

**Passage de niveau.** Une île monte d'un niveau après 3 séries d'affilée à 80 % ou plus de réussite du premier coup, à condition que chaque jeu du niveau ait été joué au moins une fois. Elle redescend d'un niveau après 2 séries d'affilée sous 40 %. Le niveau de chaque île s'affiche sur la carte (5 points dorés). Chaque niveau validé donne un objet rare de l'île : les 2 objets de base, puis leurs versions en or, puis une version magique.

**Pourquoi aucun jeu de son.** La méthode retenue apprend le son des lettres (« mmm »). Sans audio, ce son ne peut pas être transmis : la Forêt des Lettres travaille donc la forme des lettres et des mots (discrimination visuelle, capitales et minuscules, copie). Les jeux de son attendent une décision sur l'audio (voir `docs/DECISIONS.md`).

## Comment l'enfant comprend sans voix

| Repère | Ce qu'il signifie |
|---|---|
| **Carte « modèle »** en haut à gauche | Ce qu'il faut faire. Flèche = « va avec ». Case orange en pointillés avec **?** = « trouve-le ». Case verte = exemple déjà réussi, à refaire de la même façon. |
| **La main** | Montre le geste : où toucher (île conseillée, coffre, objet neuf dans la chambre), et comment glisser un objet dans le panier. |
| **Le but sur le panier** | Le nombre d'objets à mettre : un dé aux premiers niveaux, puis un chiffre. |
| **Pastilles numérotées** | L'ordre dans lequel toucher (ranger, ordre du temps). |
| **Boîtes avec étiquette** | Une tache de couleur ou une silhouette de forme : ce qui va dans la boîte (trier). |
| **Barre qui se vide** | Le temps pour regarder avant que les images se cachent (mémoire). |
| **Bouton ?** | Remontre le modèle et la main, sans compter comme une erreur. |

Chaque jeu a son modèle. Quelques exemples : tas d'objets → dé ou nombre (compter) ; deux paniers, le plus plein ou le moins plein entouré de vert (comparer) ; petite grille coloriée → même grille entourée de vert (reproduire) ; deux formes qui partent chacune vers sa boîte (trier) ; un œil, puis une rangée avec un trou (mémoire) ; une étoile jaune → la même en noir (ombre) ; tache rouge + tache jaune = tache orange (mélanges) ; vignette du lieu à trouver sur la carte.

**Autres éléments.**
- **Exercices.** Six gabarits : toucher la bonne réponse ; toucher dans l'ordre ; colorier des cases ; glisser-déposer dans un panier ; trier dans plusieurs boîtes (toucher un objet le fait passer à la boîte suivante) ; mémoire (regarder, puis retrouver).
- **Nounours.** Il est dessiné en SVG, avec 5 expressions et 54 objets superposables (29 communs, 25 rares, soit 5 par île). L'armoire montre d'abord les objets gagnés, puis des cases « ? » pour ceux qui restent à découvrir.
- **Écran en paysage.** Le jeu se joue téléphone tourné. Tenu droit, un écran montre un téléphone qui pivote (sauf l'espace parent, lisible dans les deux sens). Si l'écran ne peut pas pivoter (application qui reste en portrait), le bouton vert le ferme et le jeu continue en portrait jusqu'à la fermeture de l'onglet. La mise en page portrait est vérifiée sur un Galaxy S25 dans l'application Claude (360 × 600 à 780 points) : les cartes-réponses se partagent la hauteur disponible, aucune n'est coupée. Le bouton tente aussi le plein écran avec l'orientation verrouillée.
- **Écriture attachée.** Police Playwrite France Traditionnelle (Google, licence SIL Open Font License 1.1), embarquée dans le fichier et réduite aux minuscules a-z : le jeu reste hors ligne.
- **Île conseillée.** Sur la carte, l'île qui brille est la moins jouée des 7 derniers jours.
- **Sauvegarde.** La progression est enregistrée à la fin de chaque exercice, dans un format qui suit les tables SQLite prévues.

Ce qui est en place, conformément à la spécification :

- **Score de maîtrise.** +8 / +3 / −4 par jeu, visible dans l'espace parent. Le passage de niveau suit la règle ci-dessus (écart à la spécification, voir `docs/DECISIONS.md`).
- **Erreurs.** 1re erreur : le modèle clignote (et, pour un mauvais chiffre, des points montrent la quantité qu'il représente ; la main remontre le glisser). 2e : indice visuel (choix grisés, nombres sur les paniers, ronds à remplir, cases ou objets mal placés entourés de rouge, ou la main sur la prochaine image à toucher). 3e : la réponse est montrée, les objets se numérotent un par un et la main pointe la bonne réponse, puis un exercice similaire est proposé.
- **Répétition espacée.** Un item raté revient à J+1, puis J+3, puis J+7.
- **Récompenses.** 3, 2 ou 1 étoile selon la réussite. Un coffre garanti à chaque série de 5, sans doublon. Jauge de 30 étoiles : l'enfant choisit un objet parmi 3. Un objet rare thématique à chaque niveau validé dans une île. Animation spéciale après 3 jours d'affilée.
- **Clics au hasard.** Deux erreurs en moins d'une seconde suppriment les étoiles de l'exercice.
- **Durée.** Limite de 10, 15 ou 20 minutes par jour. Une fois atteinte, la série se termine par son coffre, puis Nounours fait la sieste jusqu'au lendemain.
- **Espace parent.** Accès par une question adulte (« tapez quarante-sept »). Tableau de bord : temps de jeu, réussite du premier coup comparée à la zone 70-85 %, niveau de chaque île, maîtrise par jeu, items difficiles, dernières séries. Réglages : prénom, durée, animations réduites, volume des petits sons, effacement.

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

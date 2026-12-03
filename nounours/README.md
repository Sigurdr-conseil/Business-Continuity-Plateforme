# Les aventures de Nounours

Jeu éducatif hors ligne pour un enfant de 5 ans (Grande Section) : lecture, nombres et logique en sessions de 10 à 15 minutes. L'enfant gagne des objets pour habiller son ours, Nounours.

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

**Pourquoi la Forêt des Lettres reste fermée.** La voix de synthèse prononce les lettres par leur nom (« èm »), alors que la méthode retenue n'utilise que leur son (« mmm »). Cette île attend les enregistrements des sons.

**Autres éléments.**
- **Exercices.** Deux gabarits : « Toucher la bonne réponse » (sur une image, une carte ou une galerie d'images) et « Glisser-déposer » (on peut aussi toucher un objet pour le déplacer).
- **Nounours.** Il est dessiné en SVG, avec 5 expressions et 17 objets superposables (9 communs, 8 rares, soit 2 par île).
- **Île conseillée.** Sur la carte, l'île qui brille est la moins jouée des 7 derniers jours.
- **Sauvegarde.** La progression est enregistrée à la fin de chaque exercice, dans un format qui suit les tables SQLite prévues.

Ce qui est en place, conformément à la spécification :

- **Score de maîtrise.** +8 / +3 / −4. Le niveau suivant se débloque après 3 séries à 80 % ou plus, avec toutes les compétences à 80 ou plus. Retour discret au niveau 1 si la moyenne passe sous 40.
- **Erreurs.** 1re erreur : la consigne est rejouée. 2e : indice visuel (choix grisés, ou ronds à remplir). 3e : la réponse est montrée en comptant à voix haute, puis un exercice similaire est proposé.
- **Répétition espacée.** Un item raté revient à J+1, puis J+3, puis J+7.
- **Récompenses.** 3, 2 ou 1 étoile selon la réussite. Un coffre garanti à chaque série de 5, sans doublon. Jauge de 30 étoiles : l'enfant choisit un objet parmi 3. Un objet rare thématique à chaque niveau validé dans une île. Animation spéciale après 3 jours d'affilée.
- **Clics au hasard.** Deux erreurs en moins d'une seconde suppriment les étoiles de l'exercice.
- **Durée.** Limite de 10, 15 ou 20 minutes par jour. Une fois atteinte, la série se termine par son coffre, puis Nounours fait la sieste jusqu'au lendemain.
- **Espace parent.** Accès par une question adulte (« tapez quarante-sept »). Tableau de bord : temps de jeu, réussite du premier coup comparée à la zone 70-85 %, maîtrise par compétence, items difficiles, dernières séries. Réglages : prénom, durée, animations réduites, volume, effacement.

### Limites assumées du prototype

- **Voix.** C'est la synthèse vocale du téléphone, d'où l'importance d'ouvrir le lien dans **Chrome**. Le texte s'affiche aussi dans une bulle, pour vous.
- **Sauvegarde.** La progression est stockée dans le navigateur : elle reste sur cet appareil et disparaît si l'on efface les données de Chrome.
- **Fonctions absentes.** Pas de prénom enregistré au micro, pas d'export chiffré, pas de multi-profils ni d'album photo (prévus en V1).
- **Durée par jour, pas par session.** La limite porte sur le temps total de la journée. C'est une interprétation de la spécification : sans cela, l'enfant pourrait relancer une session aussitôt.

## Tester avec l'enfant

1. Ouvrir le lien sur le téléphone Android, dans Chrome. Toucher le bouton plein écran et tourner le téléphone à l'horizontale.
2. Dans l'espace parent (cadenas), saisir le prénom et choisir 10 minutes.
3. Laisser l'enfant jouer **sans aide** et noter :
   - les consignes qu'il fait réécouter (bouton haut-parleur) ;
   - les moments où il se tourne vers vous ;
   - s'il clique au hasard pour gagner des coffres ;
   - s'il va de lui-même dans la chambre de Nounours.
4. Après 5 séries, regarder le taux de « réussite du premier coup » dans l'espace parent. La zone visée est de 70 à 85 %.

Le critère de passage en phase 2 est celui de la spécification : l'enfant joue seul pendant 10 minutes.

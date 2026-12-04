# Les aventures de Nounours : décisions du 3 décembre 2026

Ce document complète la spécification du 3 décembre 2026. Il reprend les trois réponses aux questions ouvertes et indique ce qu'elles changent.

## 1. Plateforme : Android uniquement

| Point de la spécification | Ce qui change |
|---|---|
| Flutter recommandé « un code pour iOS et Android » | Flutter reste le bon choix : écosystème mûr, SQLite (`sqflite`), audio hors ligne. Un seul OS réduit le coût des tests. |
| Publication « Kids » Apple et « Familles » Google | Seul le programme Google Play « Conçu pour les familles » s'applique. **Option à trancher :** si l'application ne sert qu'à votre enfant, un APK installé directement sur l'appareil suffit, sans publication sur le store ni conformité de catégorie. |
| Sauvegarde iCloud / Android Backup | Seule la sauvegarde automatique Android s'applique (`android:allowBackup`), en plus de l'export manuel chiffré. |
| Orientation paysage verrouillée | Se verrouille directement dans le manifeste Android. |

## 2. Équipe : vous et Claude, sans personne d'autre

Le risque n° 1 de la spécification est la production des contenus : illustrations, voix et environ 300 items. Sans illustrateur ni comédien, la parade change de nature :

1. **Illustrations codées plutôt que dessinées.** Nounours et ses objets sont en SVG vectoriel, chaque objet étant un calque posé sur des points d'attache (tête, yeux, cou, corps, main). Le prototype le démontre avec 9 objets. Rive et Spine supposent un animateur : on les retire du MVP.
2. **Items générés par gabarits.** Plutôt que 300 items écrits un par un, chaque compétence est un gabarit paramétré en JSON (bornes, objets, nombre de choix). Chaque item reçoit un identifiant stable (`denombrer_5:4:poisson`), ce qui suffit à la répétition espacée. Le prototype couvre 7 compétences de cette façon.
3. ~~Voix du parent.~~ Remplacé le 3 décembre 2026 au soir : plus aucune consigne audio (voir la dernière section).
4. **Prototype web d'abord.** On teste le jeu avec l'enfant avant d'investir dans Flutter. La phase 1 est livrée sous forme de page web autonome (`prototype/index.html`).

## 3. Lecture : méthode syllabique, le son avant le nom

La spécification disait : « lettres prononcées par leur son ET leur nom ». Cette règle est remplacée par la suivante.

- **On n'utilise que le son (phonème).** L'enfant entend « mmm », jamais « èm ». Le nom des lettres n'apparaît pas dans la Forêt des Lettres, ni aux niveaux 1-2 ni au niveau 3.
- **Les sons qui se prolongent d'abord.** Voyelles (a, i, o, u, é), puis consonnes continues (m, l, r, s, f, v, ch, j), puis occlusives (p, t, b, d, k, g), qui ne se prononcent qu'attachées à une voyelle.
- **Les consignes changent.** « Quelle image commence par *mmm* ? » remplace « Quelle image commence par la lettre M ? ». Au niveau 3, on fusionne les sons (« mmm… a… ma »), on ne les épelle pas.
- **Les enregistrements changent.** Chaque phonème est enregistré isolé et tenu (environ 1 s), sans voyelle d'appui (« fff », pas « feu »).
- **L'ordre doit suivre l'école.** Demander à l'enseignant(e) l'ordre d'introduction des sons utilisé en Grande Section, puis le reporter dans le JSON de la Forêt des Lettres.

## Réponses complémentaires (3 décembre 2026)

1. **Installation : directement sur le téléphone de l'enfant**, sans Google Play. On produira donc un APK signé avec notre propre clé, ciblant la dernière version d'Android. Pour l'installer, il suffira d'autoriser une fois l'installation d'applications inconnues pour le gestionnaire de fichiers. À vérifier au moment de l'installation : Google a annoncé que les applications installées hors du store devraient bientôt venir de développeurs vérifiés, avec un compte gratuit prévu pour les particuliers.
2. **Appareil : un téléphone avec la dernière version d'Android.** Le format de référence est donc le téléphone en paysage. L'affichage tablette reste un bonus.
3. **Voix : pas de voix de personnages de films.** *(Question close depuis : le jeu n'a plus aucune voix, voir la dernière section.)* On ne peut pas reproduire la voix d'un personnage sous licence ni celle de son interprète (droit d'auteur et droit de la personnalité sur la voix), même pour un usage familial. Options retenues, par ordre de préférence :
   - **Voix des parents.** C'est la plus rassurante pour l'enfant, et elle ne coûte rien.
   - **Voix de synthèse du téléphone.** L'espace parent permet de choisir une voix pour les consignes et une pour Nounours, et de régler la hauteur de celle de Nounours. Préférer les voix installées sur l'appareil à celles marquées « en ligne ».
   - **Personnage original.** Par exemple une « fée des neiges » propre au jeu, qui accueille l'enfant sur la Montagne Logique, interprétée par un parent.

## Ajouts du 3 décembre 2026 (soir)

- **4 îles jouables au lieu d'une.** C'est votre demande. La Forêt des Lettres reste fermée (voir la section suivante).
- **Nouvelle île de géographie, l'« Île du Tour du Monde ».** Elle n'existait pas dans la spécification. Elle s'appuie sur le domaine « Explorer le monde » du programme de maternelle (se repérer dans l'espace, découvrir des milieux, lire une représentation simple). Contenu : paysages, animaux et leur milieu, lecture d'une carte vue du dessus.
- **Coût.** Chaque île ajoutée réutilise le même gabarit « toucher la bonne image » : il suffit d'ajouter des dessins et des données JSON, sans toucher au moteur.

## Consignes 100 % visuelles (3 décembre 2026, fin de soirée)

Votre demande : « des jeux sans consignes audio, tout doit pouvoir se faire uniquement sur le visuel ».

- **Le principe de la spécification change.** « Consignes vocales » devient « consignes visuelles ». Il n'y a plus de voix (synthèse ou enregistrée) ni de texte pour l'enfant. Le jeu se joue son coupé ; seuls de petits carillons facultatifs restent.
- **Ce qui remplace la voix.** Une carte « modèle » à côté de la scène (pictogramme ou exemple déjà réussi), une main animée qui montre les gestes, un but affiché sur le panier, et un bouton **?** qui remontre le tout.
- **Les erreurs restent en trois temps.** Le modèle clignote, puis les mauvais choix sont grisés, puis la réponse est montrée : objets numérotés un par un, main sur la bonne réponse.
- **Conséquence sur l'équipe.** La séance d'enregistrement des voix disparaît. Le coût se reporte sur le dessin des pictogrammes, qui restent du SVG codé.
- **Conséquence sur la lecture.** La méthode retenue (le son des lettres, jamais leur nom) suppose de l'audio. Sans audio, la Forêt des Lettres ne peut proposer que des jeux visuels : retrouver la même lettre, associer majuscule et minuscule (ou script et cursive), recomposer un mot à partir d'un modèle. Elle reste fermée en attendant votre arbitrage. (Mise à jour : ouverte le 3 décembre 2026 avec ces jeux visuels, voir la dernière section.)
- **Ce qu'il faudra vérifier avec l'enfant.** Certaines notions sont plus abstraites sans mots : plus / moins, sur / sous, gauche / droite, saisons. Pendant le test, noter les exercices où l'enfant hésite devant le modèle.

## Plus de jeux et une difficulté progressive (3 décembre 2026, nuit)

Votre demande : « beaucoup plus de jeux et un niveau de difficulté plus élevé de manière progressive ».

- **9 jeux par île au lieu de 4 à 7 exercices.** 36 jeux en tout, tous 100 % visuels. Le détail est dans le `README.md`.
- **5 niveaux par île au lieu de 2.** Un niveau ne remplace plus une liste d'exercices par une autre : chaque jeu décrit ses réglages pour chaque niveau (en cascade dans le JSON). Le niveau 1 reste à la portée d'un enfant qui découvre le jeu ; le niveau 5 dépasse les attendus de Grande Section (nombres jusqu'à 20, soustractions, codage de déplacements, symétrie) pour laisser de la marge.
- **Nouveaux gestes.** Toucher dans l'ordre, colorier une grille, trier dans plusieurs boîtes, mémoriser. Chacun a son repère visuel (pastilles numérotées, boîtes étiquetées, barre de temps).
- **Écart à la spécification sur le passage de niveau.** La spécification demandait « 3 séries à 80 % et toutes les compétences à 80 ». Avec 9 jeux par niveau, il faudrait des dizaines de séries pour que chaque score atteigne 80. La règle devient : 3 séries d'affilée à 80 % et plus, et chaque jeu du niveau joué au moins une fois. Le retour en arrière se fait d'un seul niveau, après 2 séries d'affilée sous 40 % (au lieu d'un retour au niveau 1).
- **Récompenses.** Avec 5 niveaux, chaque île donne 5 objets rares : ses 2 objets de base, puis leurs versions en or, puis une version magique (mêmes dessins, couleurs transformées).
- **Ce qu'il faudra vérifier avec l'enfant.** Le rythme de montée (si l'enfant reste bloqué au même niveau plus d'une semaine, baisser le seuil à 70 %) et les jeux nouveaux pour lui (symétrie, tableau à double entrée, coder un déplacement), dont le modèle visuel est plus abstrait.

## Ouverture de la Forêt des Lettres (3 décembre 2026)

Votre demande : « fais aussi la forêt des lettres comme ça ».

- **9 jeux visuels, 5 niveaux, même moteur que les autres îles.** Retrouver la même lettre, majuscule et minuscule, lettre intruse, chasse à la lettre, trier lettres et chiffres, écrire un mot avec un modèle, retrouver le même mot, lettre qui manque dans l'alphabet, lettre qui manque dans un mot. Détail dans le `README.md`.
- **Aucun nom ni son de lettre.** L'enfant ne lit jamais « A » à voix haute et n'entend rien : il compare des formes. C'est compatible avec la méthode syllabique (le son est appris ailleurs, à l'école) et cela n'introduit pas le nom des lettres.
- **La difficulté vient des lettres qui se ressemblent.** b d p q, m n u, E F, O Q C, puis les minuscules, puis la copie d'un modèle en minuscules vers des capitales au niveau 5.
- **Les mots sont ceux que l'enfant voit déjà en image** (OURS, VACHE, TRAIN, SAPIN, MOUTON…), toujours accompagnés du dessin.
- **Ce qui reste hors du jeu.** Les jeux de son (« quel mot commence par mmm ? »), les syllabes et la lecture attendent une décision sur l'audio. L'ordre d'introduction des lettres reste à caler sur celui de l'école.
- **Ce qu'il faudra vérifier avec l'enfant.** La police des lettres dépend du téléphone (un « a » à une ou deux boucles) : à vérifier sur l'appareil, et prévoir une police scolaire embarquée dans la version Flutter.

## Objets, écriture attachée, paysage, niveau 1 (4 décembre 2026)

Vos demandes, après la liste des améliorations possibles.

- **29 objets communs au lieu de 9.** 20 nouveaux objets : chapeau de paille, béret, couronne en papier, casque de vélo, chapeau de fête, serre-tête, lunettes cœur et étoiles, masque, collier, foulard, cravate, tee-shirt étoile, salopette, tutu, pull, sucette, glace, cerf-volant, parapluie. Un objet commun par coffre : il faut environ 29 séries pour tout gagner, au lieu de 9.
- **Jeu « capitale et écriture attachée » (10e jeu de la Forêt, dès le niveau 2).** L'écriture attachée utilise la police libre Playwrite France Traditionnelle, conçue pour l'apprentissage de l'écriture en France. Seules les minuscules attachées sont utilisées : les majuscules attachées ne sont pas attendues en Grande Section.
- **Écran verrouillé en paysage.** Toutes les mises en page sont pensées pour le téléphone tourné. Tenu droit, le jeu affiche un téléphone qui pivote, sans texte. L'espace parent reste lisible en portrait. Correctif : dans une application qui ne pivote pas (comme celle de Claude), cet écran bloquait le jeu ; un bouton vert le ferme désormais et le jeu continue en portrait. Dans la version Flutter, l'orientation sera fixée dans le manifeste Android.
- **3 choix au niveau 1 pour se repérer, saisons, gauche / droite et tailles.** Avec 2 choix, la première erreur grisait la mauvaise carte et donnait la réponse. Avec 3, l'indice laisse encore un choix à faire.

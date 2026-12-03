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
3. **Voix du parent.** Pour un enfant de 5 ans, votre voix vaut mieux qu'une voix de studio. Il faut prévoir une séance d'enregistrement d'environ 2 heures par monde, à partir d'un script de phrases fourni. En attendant, le prototype utilise la synthèse vocale d'Android.
4. **Prototype web d'abord.** On teste le jeu avec l'enfant avant d'investir dans Flutter. La phase 1 est livrée sous forme de page web autonome (`prototype/index.html`).

## 3. Lecture : méthode syllabique, le son avant le nom

La spécification disait : « lettres prononcées par leur son ET leur nom ». Cette règle est remplacée par la suivante.

- **On n'utilise que le son (phonème).** L'enfant entend « mmm », jamais « èm ». Le nom des lettres n'apparaît pas dans la Forêt des Lettres, ni aux niveaux 1-2 ni au niveau 3.
- **Les sons qui se prolongent d'abord.** Voyelles (a, i, o, u, é), puis consonnes continues (m, l, r, s, f, v, ch, j), puis occlusives (p, t, b, d, k, g), qui ne se prononcent qu'attachées à une voyelle.
- **Les consignes changent.** « Quelle image commence par *mmm* ? » remplace « Quelle image commence par la lettre M ? ». Au niveau 3, on fusionne les sons (« mmm… a… ma »), on ne les épelle pas.
- **Les enregistrements changent.** Chaque phonème est enregistré isolé et tenu (environ 1 s), sans voyelle d'appui (« fff », pas « feu »).
- **L'ordre doit suivre l'école.** Demander à l'enseignant(e) l'ordre d'introduction des sons utilisé en Grande Section, puis le reporter dans le JSON de la Forêt des Lettres.

## Questions encore ouvertes

1. Installation directe de l'APK sur l'appareil de l'enfant, ou publication sur Google Play ?
2. Sur quel appareil l'enfant jouera-t-il (téléphone ou tablette, version d'Android) ?
3. Qui enregistre les voix : vous, l'autre parent, les deux (une voix de narrateur, une voix pour Nounours) ?

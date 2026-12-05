<img src="logo.png" width="96" alt="Logo Goza">

# Goza Launcher

Le launcher de jeux PC créé par **THE KING 3** · 2026.

Goza Launcher regroupe tous les jeux de ton PC dans une seule bibliothèque, avec leurs jaquettes et leur musique, et les lance en un clic.

## Ce qu'il fait

- **Trouve tes jeux tout seul** : Steam, Epic, GOG, Ubisoft, PC Game Pass, EA app, Battle.net, les dossiers `Games` / `Jeux` de chaque disque, les jeux Switch 2 natifs (PitStop) et les jeux Xbox lancés par darner (comme GTA VI).
- **Analyser mon PC** : cherche sur tous les disques les jeux que tu as mais pas encore installés (repacks avec `setup.exe` + fichiers `.bin`, images `.iso`). Ils apparaissent dans le filtre « À installer » avec un bouton **INSTALLER**.
- **Jaquettes et musique** : chaque jeu a sa jaquette ; les jeux Switch 2 jouent leur propre musique, les autres la musique Goza. Le bouton haut-parleur coupe le son.
- **Personnaliser** : nom, jaquette, programme à lancer, musique, ou cacher un jeu (clic droit sur un jeu ou bouton crayon).
- **Réglages** des jeux Switch 2 et Xbox (résolution, DLSS/FSR, génération d'images, limite de FPS) directement depuis le launcher, toujours en plein écran.
- **Mode 100 FPS** : ajoute FSR 3 Frame Generation (OptiScaler) aux jeux compatibles. Après chaque partie, le launcher vérifie tout seul que la frame gen a vraiment tourné et affiche « ✓ Boost actif », ou la seule chose à régler dans le jeu (en général : choisir DLSS dans ses options graphiques). Les fichiers d'origine sont sauvegardés, le bouton **Restaurer** remet tout comme avant.
- **Jeux avec anti-triche** (Battlefield 6, GTA V…) : jamais modifiés, même en solo. Battlefield 6 a déjà sa propre frame gen FSR, à activer dans ses options.
- **Frame gen Lossless** : le launcher démarre Lossless Scaling avec le jeu et crée son profil (LSFG 3 x2, démarrage tout seul 5 s après l'ouverture du jeu). Activé d'office sur les jeux sans upscaler (Forza Horizon 5, End of Abyss…), en option sur tous les autres (Switch 2, GTA VI, Battlefield 6…). Il faut l'avoir acheté sur Steam (trouvé tout seul) ou indiquer son dossier. Jeu en fenêtré sans bordure ; Ctrl+Alt+S l'arrête ou la relance. Sur les jeux Switch 2 et Xbox, la génération d'images du jeu est coupée toute seule quand Lossless est actif : les deux ensemble déchirent l'image.
- **Profils de qualité** : Performance / Équilibré / Beauté en un clic. Règle Lossless (flux de mouvement 50 / 75 / 100 %) et, pour les jeux Switch 2 et Xbox, le niveau DLSS/FSR de « Réglages ». Les options graphiques des jeux PC se règlent toujours dans le jeu.
- **Temps de jeu** : heures jouées et dernière partie sous chaque jaquette (« 12 h · hier »).
- **Mode manette** : manette Xbox (ou toute manette vue comme une manette Xbox) : croix ou stick pour se déplacer, A pour jouer ou appuyer sur un bouton, B pour revenir ou fermer une fenêtre, LB/RB pour changer de filtre, Start pour lancer le jeu sélectionné. Haut (ou Y) depuis n'importe quelle jaquette monte sur JOUER, Réglages, Lossless… du jeu choisi ; encore Haut (ou le bouton Affichage) monte sur la barre du haut : Analyser mon PC, Ajouter, Mise à jour, Musique, Actualiser. Gauche / Droite parcourent toute la liste. Le bouton choisi est entouré de blanc. Si le launcher est resté derrière le Bureau, Steam ou Lossless, un appui sur la manette le ramène devant.
- **Mode console** : le bouton ↗ en haut passe Goza en plein écran, par-dessus la barre des tâches, et le fait démarrer avec Windows : le PC s'allume directement sur tes jeux, comme une console (fond sombre et logo pendant le chargement). Le bouton ⏻ propose Veille, Redémarrer et Éteindre, à la manette aussi. Le bouton **Bureau** remet une fenêtre normale et retire Goza du démarrage.
- **Mode Jeu** (case à cocher) : pendant la partie, Windows passe en « Haute performance » et le jeu reçoit une priorité haute (jamais les jeux avec anti-triche). Rien n'est fermé, et tout revient comme avant quand le jeu se ferme.
- **Mises à jour automatiques** : quand une nouvelle version sort, un bouton **Mise à jour** apparaît en haut ; un clic et le launcher se met à jour et se rouvre.

## Installer

1. Télécharge le fichier `GozaLauncher-X.Y.Z.zip` de la [dernière version](https://github.com/triskel1990/goza-launcher/releases/latest).
2. Décompresse-le (clic droit → Extraire tout).
3. Double-clique sur **Installer Goza Launcher.cmd**. L'icône Goza Launcher apparaît sur le Bureau.

Rien d'autre à installer : tout est dans le zip. Windows 10 ou 11, 64 bits.

## Mettre à jour

Rien à faire : au démarrage, Goza Launcher regarde s'il existe une nouvelle version. Si oui, clique sur **Mise à jour** en haut à droite. Ta musique, tes jaquettes et tes réglages sont gardés.

## Nouveautés

<!-- NOUVEAUTES: les versions s'ajoutent ici automatiquement (publier-mise-a-jour.ps1), la plus récente en haut. -->

### 1.0.4 — 2026-12-05
- Nouvelle case « Démarrer avec Windows » : Goza s'ouvre tout seul au démarrage du PC, séparée du Mode console
- Le bouton « Mode console » affiche son nom et ne fait plus que le plein écran
- Mise à jour possible depuis un dépôt GitHub privé (clé dans %AppData%\GameLauncher\github-token.txt)

### 1.0.3 — 2026-12-05
- Mode console : Goza en plein écran au démarrage du PC, comme une console (bouton Bureau pour revenir, menu Veille / Redémarrer / Éteindre)
- Mode Jeu : Haute performance et priorité haute pendant la partie, rien n'est fermé
- Fond sombre et logo au lancement, plus de bibliothèque vide
- Titre de la barre du haut qui ne se coupe plus
- Lossless sur un jeu Switch 2 ou Xbox : la génération d'images du jeu est coupée au lancement (les deux ensemble déchiraient l'image et le texte)

### 1.0.2 — 2026-12-04
- Temps de jeu : heures jouées et dernière partie sous chaque jaquette
- Mode manette : naviguer et lancer un jeu à la manette Xbox (A jouer, B fermer, LB/RB filtres, Haut vers JOUER et la barre du haut, bouton choisi entouré de blanc, un appui ramène le launcher devant)
- Profils de qualité Performance / Équilibré / Beauté (Lossless + DLSS/FSR des jeux Switch 2 et Xbox)
- Nouvelles boutiques détectées : PC Game Pass, EA app, Battle.net

### 1.0.1 — 2026-12-04
- Lossless Scaling intégré : frame gen x2 automatique sur les jeux sans upscaler, en option sur tous les autres (Switch 2, GTA VI darner, Battlefield 6...) - à acheter sur Steam
- Jaquettes des jeux non installés cherchées sur internet, sinon créées avec la couleur du jeu
- Mode 100 FPS : le launcher vérifie tout seul après la partie que la frame gen a marché
- Analyse du PC : trouve les jeux installés et ceux à installer

### 1.0.0 — 2026-12-04
- Première version publique : bibliothèque de jeux, jeux Switch 2 et Xbox, réglages, Mode 100 FPS, musique, personnalisation, Analyser mon PC, mises à jour automatiques.

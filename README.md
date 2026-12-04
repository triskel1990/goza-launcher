<img src="logo.png" width="96" alt="Logo Goza">

# Goza Launcher

Le launcher de jeux PC créé par **THE KING 3** · 2026.

Goza Launcher regroupe tous les jeux de ton PC dans une seule bibliothèque, avec leurs jaquettes et leur musique, et les lance en un clic.

## Ce qu'il fait

- **Trouve tes jeux tout seul** : Steam, Epic, GOG, Ubisoft, les dossiers `Games` / `Jeux` de chaque disque, les jeux Switch 2 natifs (PitStop) et les jeux Xbox lancés par darner (comme GTA VI).
- **Analyser mon PC** : cherche sur tous les disques les jeux que tu as mais pas encore installés (repacks avec `setup.exe` + fichiers `.bin`, images `.iso`). Ils apparaissent dans le filtre « À installer » avec un bouton **INSTALLER**.
- **Jaquettes et musique** : chaque jeu a sa jaquette ; les jeux Switch 2 jouent leur propre musique, les autres la musique Goza. Le bouton haut-parleur coupe le son.
- **Personnaliser** : nom, jaquette, programme à lancer, musique, ou cacher un jeu (clic droit sur un jeu ou bouton crayon).
- **Réglages** des jeux Switch 2 et Xbox (résolution, DLSS/FSR, génération d'images, limite de FPS) directement depuis le launcher, toujours en plein écran.
- **Mode 100 FPS** : ajoute FSR 3 Frame Generation (OptiScaler) aux jeux compatibles. Après chaque partie, le launcher vérifie tout seul que la frame gen a vraiment tourné et affiche « ✓ Boost actif », ou la seule chose à régler dans le jeu (en général : choisir DLSS dans ses options graphiques). Les fichiers d'origine sont sauvegardés, le bouton **Restaurer** remet tout comme avant.
- **Jeux avec anti-triche** (Battlefield 6, GTA V…) : jamais modifiés, même en solo. Battlefield 6 a déjà sa propre frame gen FSR, à activer dans ses options.
- **Frame gen Lossless** : pour les jeux sans upscaler (Forza Horizon 5, End of Abyss…), le launcher démarre Lossless Scaling avec le jeu. Il faut l'avoir acheté sur Steam (trouvé tout seul) ou indiquer son dossier. Jeu en fenêtré sans bordure, puis Ctrl+Alt+S en jeu.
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

### 1.0.1 — 2026-12-04
- Lossless Scaling intégré : frame gen x2 automatique sur les jeux sans upscaler, en option sur tous les autres (Switch 2, GTA VI darner, Battlefield 6...) - à acheter sur Steam
- Jaquettes des jeux non installés cherchées sur internet, sinon créées avec la couleur du jeu
- Mode 100 FPS : le launcher vérifie tout seul après la partie que la frame gen a marché
- Analyse du PC : trouve les jeux installés et ceux à installer

### 1.0.0 — 2026-12-04
- Première version publique : bibliothèque de jeux, jeux Switch 2 et Xbox, réglages, Mode 100 FPS, musique, personnalisation, Analyser mon PC, mises à jour automatiques.

<div align="center">

# 🎧 19Music

**Le lecteur de musique pour ceux qui possèdent leur musique.**

Ma collection, mes albums, mes playlists — sur le PC et sur le téléphone, sans abonnement ni publicité.

[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)](https://github.com/hypx9/19music/releases/latest)
[![iPhone](https://img.shields.io/badge/iPhone-Subsonic-000000?logo=apple&logoColor=white)](https://www.subsonic.org/pages/api.jsp)
[![Rust](https://img.shields.io/badge/c%C5%93ur-Rust-B7410E?logo=rust&logoColor=white)](https://www.rust-lang.org/fr)
[![Tauri](https://img.shields.io/badge/Tauri-2-24C8DB?logo=tauri&logoColor=white)](https://tauri.app)
[![React](https://img.shields.io/badge/interface-React-61DAFB?logo=react&logoColor=black)](https://react.dev)
[![Version](https://img.shields.io/github/v/release/hypx9/19music?label=version&color=8b5cf6)](https://github.com/hypx9/19music/releases/latest)

</div>

---

## L'idée

Les plateformes de streaming louent la musique. **19Music part de l'inverse** : j'ai mes fichiers
(MP3, FLAC, M4A…), et je voulais une belle interface pour les écouter, les ranger et les retrouver
partout — sans rien céder à personne.

Le tout dans une appli légère, avec un cœur en Rust, faite sur mesure pour mon usage.

## Ce qu'elle fait

### 🎵 La bibliothèque
- Scan automatique des dossiers, lecture des tags, nouveaux sons détectés en direct.
- Albums, artistes, titres et genres avec pochettes, recherche instantanée (accents ignorés).
- Page artiste : albums, singles, EP et featurings.
- Doublons masqués, pochettes manquantes retrouvées en ligne.

### ▶️ Le lecteur
- Lecture sans coupure ou fondu enchaîné, aléatoire, répétition.
- File d'attente modifiable au glisser-déposer.
- Volume égalisé d'un son à l'autre, égaliseur 7 bandes.
- Visualiseur aux couleurs de la pochette.
- Mini-lecteur, raccourcis clavier, touches média du clavier et du casque, panneau média de Windows.
- Reprise là où la lecture s'était arrêtée.
- Fenêtre fermée, la musique continue depuis la zone de notification.

### 🎤 Les paroles
- Paroles affichées à côté du son en cours, qui défilent en rythme.
- **Mode karaoké** plein écran : la ligne en cours se remplit mot par mot.
- Paroles du fichier `.lrc`, des tags, ou trouvées en ligne puis gardées pour la suite.

### 📚 Playlists et souvenirs
- Playlists, titres likés, historique, « plus écoutés », « Redécouvrir ».
- **Wrapped de l'année** : mes écoutes racontées écran par écran.
- Import des playlists Spotify et des `.m3u` (VLC, foobar2000…) ; les sons manquants sont listés et
  rejoignent la playlist dès qu'ils arrivent.

### 📴 Hors ligne
- Tout marche sans Internet : la bibliothèque, la lecture, les playlists. Le réseau ne sert qu'aux bonus
  (pochettes, paroles).
- Les sons du PC restent lisibles sans serveur ; ceux du serveur reviennent dès qu'il répond.
- Sur le téléphone, les playlists se téléchargent pour écouter en déplacement, sans réseau.

### 👤 Comptes et profils
- Plusieurs profils sur un même PC : chacun ses playlists, ses likes et ses stats.
- Un compte par personne sur le serveur de la maison : les mêmes identifiants sur le PC et le téléphone.
- Chaque PC doit être autorisé avant de s'ouvrir ; un PC retiré ne s'ouvre plus.
- Invitation par code : un proche se connecte de chez lui sans rien installer d'autre.
- Profil exportable sur une clé USB pour le retrouver sur un autre PC.

### 🔄 Synchro PC ↔ téléphone
- Playlists et likes synchronisés **dans les deux sens** entre le PC et l'appli iPhone, toutes les
  2 minutes.
- Toute la bibliothèque du serveur lue en streaming, sans rien copier sur le PC.
- Les sons ajoutés sur le PC rejoignent la bibliothèque du serveur tout seuls.
- Compatible avec les applis mobiles qui parlent **Subsonic** (Arpeggi, Amperfy…).

### ✨ Et aussi
- Statut Discord « Écoute 19Music » : titre, artiste, album et pochette.
- Couleurs de l'appli au choix.
- Visite guidée au premier lancement.
- Sauvegarde automatique chaque semaine, lancement possible avec Windows.

## La musique

Toute la musique écoutée avec 19Music vient de **ma propre collection** : des fichiers que je
possède et dont j'ai les droits. Rien n'est diffusé au public : le serveur de la maison reste privé,
réservé à mes proches, et ce dépôt ne contient aucun son.

## Accès

19Music est un **projet personnel et privé**, fait pour mon usage. L'appli n'est pas ouverte au
public et ne fonctionne qu'avec mon accès.

Mises à jour automatiques et signées.

---

<div align="center">

Projet personnel de **[hypx9](https://github.com/hypx9)** · conçu et développé à la maison.

Ce dépôt ne contient que les versions publiées ; le code source est privé.

</div>

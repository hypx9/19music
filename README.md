<div align="center">

# 🎧 mini HPX

**Le lecteur de musique pour ceux qui possèdent leur musique.**

Ta collection, tes albums, tes playlists — sur ton PC, chez toi, sans abonnement ni publicité.

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?logo=windows&logoColor=white)
![Rust](https://img.shields.io/badge/c%C5%93ur-Rust-B7410E?logo=rust&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-2-24C8DB?logo=tauri&logoColor=white)
![React](https://img.shields.io/badge/interface-React-61DAFB?logo=react&logoColor=black)
![Version](https://img.shields.io/github/v/release/hypx9/mini-hpx-versions?label=version&color=8b5cf6)

[**Télécharger la dernière version**](https://github.com/hypx9/mini-hpx-versions/releases/latest)

</div>

---

## L'idée

Les plateformes de streaming louent la musique. **mini HPX part de l'inverse** : tu as tes fichiers
(MP3, FLAC, M4A…), et tu veux une belle interface pour les écouter, les ranger et les retrouver
partout — sans rien céder à personne.

Le tout dans une appli légère (un cœur en Rust, quelques Mo de mémoire), pensée pour un cercle de
proches qui partagent un serveur de musique à la maison.

## Ce qu'elle fait

### 🎵 Ta bibliothèque
- **Scan automatique** de tes dossiers, lecture des tags, déduction depuis le nom de fichier quand ils
  manquent, nouveaux sons détectés en direct.
- **Albums, artistes, titres** avec pochettes, recherche instantanée (accents ignorés).
- **Page artiste** : albums, singles, EP et featurings.

### ▶️ Le lecteur
- Lecture **sans coupure** ou **fondu enchaîné** réglable, aléatoire, répétition.
- File d'attente modifiable au glisser-déposer, « juste après le son en cours ».
- Reprise là où tu t'étais arrêté, touches média du clavier et du casque Bluetooth, panneau média
  de Windows. Fenêtre fermée, la musique continue depuis la zone de notification.

### 📚 Playlists et souvenirs
- Playlists, titres likés, historique, « plus écoutés ».
- **Import de tes playlists Spotify** (export CSV) et des `.m3u` (VLC, foobar2000…).
- **Profils** pour toute la famille : chacun ses playlists, ses likes et ses stats.
- Sauvegarde automatique chaque semaine.

### 🏠 Le serveur de la maison
- Un serveur de musique privé ([Navidrome](https://www.navidrome.org/)) **partagé entre proches**.
- Toute la musique du serveur **en streaming** dans l'appli, sans rien copier sur ton PC.
- **Playlists et likes synchronisés** dans les deux sens avec le serveur et l'iPhone
  (Arpeggi).
- Les sons que tu ajoutes sur ton PC **partent tout seuls** sur le serveur.

### 🌍 De partout, sans configuration
- **Réseau privé intégré** (Tailscale) : à la maison comme ailleurs, l'appli rejoint le serveur toute
  seule. Rien d'autre à installer.
- Chiffré de bout en bout, et le serveur n'est jamais exposé sur Internet.

## Accès sur invitation

mini HPX est un **projet privé**, réservé à un cercle de proches :

1. On te crée un **compte** sur le serveur de musique.
2. Tu reçois un **code d'invitation** (à usage unique).
3. Tu installes l'appli, tu entres le code, ton identifiant et ton mot de passe.
4. Ton PC est **validé** par l'administrateur, et c'est parti.

Sans compte et sans PC autorisé, l'appli ne s'ouvre pas.

## Installation

1. Télécharge `mini HPX_x.y.z_x64-setup.exe` dans la
   [dernière version](https://github.com/hypx9/mini-hpx-versions/releases/latest).
2. Lance-le (pas besoin des droits administrateur).
3. Au premier lancement : crée ton profil, puis connecte-toi avec ce qu'on t'a donné.
4. Si Windows demande d'autoriser **`mini-hpx-tunnel`** dans le pare-feu, accepte (réseaux privés).

### Mises à jour
L'appli vérifie elle-même s'il y a du nouveau et se met à jour en un clic. Chaque installeur est
**signé** : une mise à jour qui ne vient pas d'ici est refusée.

## Sécurité, en bref
- Ton mot de passe n'est **jamais enregistré** sur ton PC.
- Chaque PC a sa propre clé, protégée par Windows : copier l'appli ailleurs ne donne aucun accès.
- Le serveur ne voit passer que ta musique : tes fichiers restent les tiens.

---

<div align="center">

Projet personnel de **[hypx9](https://github.com/hypx9)** · conçu, développé et hébergé à la maison.

Ce dépôt ne contient que les versions publiées ; le code source est privé.

</div>

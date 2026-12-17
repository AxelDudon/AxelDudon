# Axel Dudon

### IHM · Applications web et mobiles · Réalité virtuelle et augmentée · Accessibilité

Élève ingénieur en 5ᵉ année à Polytech Nice Sophia (majeure IHM). Je conçois et développe des **sites web, des applications mobiles**, des expériences en réalité virtuelle et des jeux, avec la même exigence : que tout le monde puisse les utiliser, y compris sans la vue.

**🔎 Je cherche un stage de fin d'études de 6 mois, à partir de mars 2027.**

> *Final-year computer engineering student (HCI major) looking for a 6-month internship from March 2027, in web and mobile apps, XR, interaction design and accessibility.*

📫 [axel.dudon2@gmail.com](mailto:axel.dudon2@gmail.com)

<a name="sommaire"></a><br><br>

---

## 🧭 Sommaire

**Cliquez sur un projet pour aller directement à sa description.**

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="#user-content-evryone"><img src="assets/vignettes/evryone.jpg" alt="eVRyone can play!"></a><br>
      <a href="#user-content-evryone"><b>eVRyone can play!</b></a><br>
      <sub>♿ Jouer avec ou sans la vue</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="#user-content-khet"><img src="assets/vignettes/khet.jpg" alt="Khet Online"></a><br>
      <a href="#user-content-khet"><b>Khet Online</b></a><br>
      <sub>💻 Jeu en ligne, web et mobile</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="#user-content-cantec"><img src="assets/vignettes/cantec.jpg" alt="Cantec"></a><br>
      <a href="#user-content-cantec"><b>Cantec</b></a><br>
      <sub>🎵 Table tactile musicale à plusieurs</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a href="#user-content-alchemy"><img src="assets/vignettes/alchemy.jpg" alt="Alchemy Lab"></a><br>
      <a href="#user-content-alchemy"><b>Alchemy Lab</b></a><br>
      <sub>🥽 Chimie en réalité virtuelle</sub>
    </td>
    <td align="center" valign="top">
      <a href="#user-content-football"><img src="assets/vignettes/football.jpg" alt="Analyse vidéo de football"></a><br>
      <a href="#user-content-football"><b>Analyse de matchs</b></a><br>
      <sub>👁️ Vision par ordinateur</sub>
    </td>
    <td align="center" valign="top">
      <a href="#user-content-dataviz"><img src="assets/vignettes/gtd.jpg" alt="Visualisation de données"></a><br>
      <a href="#user-content-dataviz"><b>Visualisation de données</b></a><br>
      <sub>📊 Atlas interactif en D3.js</sub>
    </td>
  </tr>
</table>

**Aussi :** [🏔️ Détecteur d'avalanche](#user-content-dva) · [🔬 Recherche et expérience](#user-content-recherche) · [🛠️ Compétences](#user-content-competences) · [🌍 À l'international](#user-content-international) · [🎨 Côté artistique](#user-content-art) · [🎓 Formation](#user-content-formation)

<a name="evryone"></a><br><br>

---

## ♿ eVRyone can play!

`Unity` `C#` `ARCore` `Android` · *2026 · en équipe de 3*

**Un jeu de labyrinthe auquel on joue avec ou sans la vue.** Le joueur voyant voit le labyrinthe sortir de sa table en réalité augmentée. Le joueur non voyant parcourt **le même labyrinthe** sur un écran noir, uniquement au son et au toucher. Les deux peuvent faire la course, chacun sur son téléphone, à la même vitesse.

<p align="center">
  <img src="assets/evryone-menu-easy.png" alt="Menu d'eVRyone can play! en niveau facile : labyrinthe en pierre avec un chemin lumineux" width="30%">
  <img src="assets/evryone-menu-medium.png" alt="Menu en niveau moyen : labyrinthe plus grand, la sortie est visible mais pas le chemin" width="30%">
  <img src="assets/evryone-menu-hard.png" alt="Menu en niveau difficile : grand labyrinthe sans aucune aide" width="30%">
</p>
<p align="center"><em>Les trois niveaux dans le menu (version en cours de développement)</em></p>

```mermaid
flowchart LR
    M["Un même labyrinthe"] --> V["Joueur voyant<br/>réalité augmentée sur la table"]
    M --> A["Joueur non voyant<br/>écran noir, son et vibrations"]
    V --> C["Course à deux<br/>sur le même Wi-Fi"]
    A --> C
```

**Comment on joue sans voir**
- Chaque chemin ouvert a son propre son, un silence signale un mur.
- Un bourdonnement guide vers la sortie : plus fort, plus aigu et plus rapide quand on s'approche.
- « Où suis-je ? » annonce les directions ouvertes et la distance restante.
- Les menus sont parlés et se parcourent par gestes, comme avec un lecteur d'écran.

**Ma part :** la base du jeu (niveaux, brouillard de guerre, commandes interchangeables), les menus parlés et le guidage sonore, la direction artistique « temple » et les interfaces.
**Testé** avec un proche malvoyant.

<p align="right"><a href="#user-content-sommaire">↑ Retour au sommaire</a></p>

<a name="khet"></a><br><br>

---

## 💻 Khet Online

`JavaScript` `Node.js` `Socket.io` `MongoDB` `Docker` `Capacitor` · *2026 · en équipe de 3*

**Un jeu de stratégie au laser jouable en ligne**, revisité en « communisme contre capitalisme ». On déplace ou on tourne une pièce, le laser tire, et la pièce touchée sur une face sans miroir est éliminée.

<img src="assets/khet-partie.jpg" alt="Partie de Khet sur ordinateur : plateau, pièce sélectionnée avec ses déplacements possibles" width="100%">

<p align="center">
  <img src="assets/khet-mobile-accueil.jpg" alt="Version mobile : écran d'accueil du mode à deux, profil du joueur et barre de navigation" width="30%">
  <img src="assets/khet-mobile-cadence.jpg" alt="Version mobile : choix de la cadence dans un panneau en bas de l'écran" width="30%">
  <img src="assets/khet-mobile.jpg" alt="Version mobile : partie à deux, le bandeau de l'adversaire est retourné vers lui" width="30%">
</p>
<p align="center"><em>La version mobile : à deux sur un seul téléphone, le bandeau de l'adversaire est retourné pour qu'il le lise face à soi.</em></p>

**Ce que ça fait**
- Trois façons de jouer : à deux sur le même appareil, contre l'ordinateur (trois niveaux), en ligne avec recherche d'adversaire.
- Parties chronométrées (1, 3 ou 10 minutes) ou sans limite.
- Comptes, classement ELO, quêtes et niveaux, amis et messagerie.
- Cinq services séparés : passerelle, authentification, jeu, social et fichiers.

**Ma part :** l'interface mobile (navigation, écrans de jeu, profil, tutoriel, notifications), l'application Android avec Capacitor, l'animation du laser, les quêtes et les niveaux du profil, le chat intégré aux parties.

<p align="right"><a href="#user-content-sommaire">↑ Retour au sommaire</a></p>

<a name="cantec"></a><br><br>

---

## 🎵 Cantec

`TypeScript` `Node.js` `WebSocket` · *2026 · en équipe de 4*

**Faire de la musique à plusieurs autour d'une table tactile, sans savoir jouer d'un instrument.** Une seule gamme et un tempo commun : tout sonne juste.

<img src="assets/cantec-table.jpg" alt="Table Cantec : quatre boucles rythmiques circulaires, deux zones mélodiques et le bouton de tempo au centre" width="100%">

<p align="center">
  <img src="assets/cantec-telephone.jpg" alt="Téléphone d'un joueur : six pads de percussion colorés" width="27%">
  <img src="assets/cantec-regie.jpg" alt="Tablette du professeur : démarrer, figer la table, tempo, volume et liste des boucles" width="68%">
</p>
<p align="center"><em>Le téléphone d'un joueur et la tablette du professeur</em></p>

```mermaid
flowchart LR
    T["📱 Téléphones<br/>percussions et effets"] --> S["Serveur local<br/>sans Internet"]
    Tb["Table tactile<br/>boucles et mélodies"] <--> S
    R["Tablette<br/>le professeur guide"] --> S
```

**Des choix d'interaction**
- Aucune inscription : on scanne un QR code, on choisit une couleur et on joue.
- Créer ou effacer une boucle demande plusieurs mains, contre les erreurs et pour faire collaborer.
- La table se lit de tous les côtés.
- Premiers tests par la méthode du Magicien d'Oz.

**Ma part :** le pavé de percussions sur téléphone, le parcours de leçon sur la table, les retours visuels sous les mains et le lancement de morceaux depuis la tablette.

<p align="right"><a href="#user-content-sommaire">↑ Retour au sommaire</a></p>

<a name="alchemy"></a><br><br>

---

## 🥽 Alchemy Lab

`Unity` `C#` `Meta Quest 3` `suivi des mains` · *2026 · en équipe de 3, en cours*

**Un laboratoire de chimie en réalité virtuelle, à mains nues**, pensé pour un espace réel de 2 m × 1 m. On suit un protocole à l'échelle de la paillasse, puis on plonge dans la potion pour manipuler ses molécules atome par atome.

<table>
  <tr>
    <td width="50%"><img src="assets/alchemy-broyage.jpg" alt="Une main broie la levure dans un mortier, progression à 50 %"></td>
    <td width="50%"><img src="assets/alchemy-chauffe.jpg" alt="Une fiole chauffe sur un brûleur, température affichée à 93 degrés"></td>
  </tr>
  <tr>
    <td align="center"><sub>Broyer</sub></td>
    <td align="center"><sub>Chauffer</sub></td>
  </tr>
  <tr>
    <td><img src="assets/alchemy-verser.jpg" alt="Une main verse de l'eau oxygénée dans une fiole"></td>
    <td><img src="assets/alchemy-molecules.jpg" alt="Scène microscopique : molécules d'eau à assembler, avec l'objectif affiché et les outils"></td>
  </tr>
  <tr>
    <td align="center"><sub>Verser</sub></td>
    <td align="center"><sub>Plonger dans la molécule</sub></td>
  </tr>
</table>

**Ma part :** les postes de travail et leurs gestes (remuer en cercles, broyer, chauffer).

<p align="right"><a href="#user-content-sommaire">↑ Retour au sommaire</a></p>

<a name="football"></a><br><br>

---

## ⚽ Analyse vidéo de matchs de football

`Python` `YOLOv8` `OpenCV` `ByteTrack` · *Grenade, 2026 · en équipe de 4*

**À partir d'une simple retransmission télé, retrouver où se trouve chaque joueur sur le terrain.**

<img src="assets/football-suivi.gif" alt="Animation : les joueurs sont encadrés par équipe et suivis, pendant que leurs positions bougent sur une vue du terrain de dessus" width="100%">

1. **Détecter** joueurs, gardiens, arbitres et ballon (YOLOv8m)
2. **Suivre** chacun d'une image à l'autre (ByteTrack)
3. **Reconnaître les équipes** à la couleur des maillots (K-means)
4. **Projeter** les positions sur une vue de dessus du terrain (homographie)
5. **Estimer** la possession du ballon

| Détecteur comparé | Précision (mAP@50) | Images par seconde |
|---|---|---|
| **YOLOv8m** (retenu) | **0,82** | 29 |
| Faster R-CNN | 0,75 | 8 |
| SSD | 0,27 | 56 |

<p align="right"><a href="#user-content-sommaire">↑ Retour au sommaire</a></p>

<a name="dataviz"></a><br><br>

---

## 📊 Visualisation de données : l'Atlas du terrorisme

`TypeScript` `D3.js` `Vite` · *2026 · en équipe de 4* · [voir le code](https://github.com/raph0603/data-visu-GTD)

**Explorer 181 691 attentats de la Global Terrorism Database** en répondant à trois questions : où, comment, qui ?

<p align="center">
  <img src="assets/gtd-carte-monde.png" alt="Globe avec carte de chaleur des incidents, classement des cinq premiers pays et frise temporelle" width="49%">
  <img src="assets/gtd-carte-pays.png" alt="Zoom sur l'Irak : couleurs des organisations et classement des groupes" width="49%">
</p>

**Ma part :** l'interface commune aux trois vues (mise en page adaptée à la fenêtre, barre de contexte, frise temporelle), la navigation au clavier entre les incidents de la carte, et la mise en page des vues flux et classement.

<p align="right"><a href="#user-content-sommaire">↑ Retour au sommaire</a></p>

<a name="dva"></a><br><br>

---

## 🏔️ Détecteur de victimes d'avalanche

`Arduino` · *2023*

**Retrouver une personne qu'on ne voit pas, guidé par le son.** Un prototype de DVA construit sur Arduino : chaque boîtier envoie sa position au téléphone et peut passer d'**émetteur** à **détecteur**.

```mermaid
flowchart LR
    E["Boîtier émetteur<br/>la personne à retrouver"] -- signal --> D["Boîtier détecteur<br/>la personne qui cherche"]
    D --> B["Bip bip<br/>selon la distance"]
    D -- position --> T["Téléphone"]
```

<p align="right"><a href="#user-content-sommaire">↑ Retour au sommaire</a></p>

<a name="recherche"></a><br><br>

---

## 🔬 Recherche et expérience

- **Stage de recherche, Université du Zhejiang (Chine)** · *mai – août 2026*
  SLAM Lab : drone sous-marin guidé en langage naturel, localisation sonore en simulation (ROS, Gazebo) et modèle audio-texte.
- **Projet de recherche avec l'Inria** · *en cours*
  Outil d'analyse pour une étude sur les émotions en réalité virtuelle.
- **Thales Alenia Space, Cannes** · *juillet 2023* · stage : banc de test solaire
- **McDonald's** · *2024 – 2025* · employé polyvalent, travail en équipe

<a name="competences"></a><br><br>

## 🛠️ Compétences

| | |
|---|---|
| **XR et jeu** | Unity, C#, ARCore, Meta Quest, UI Toolkit |
| **IHM** | Maquettes, personas, tests utilisateurs, audit |
| **Accessibilité** | Jeu audio, lecteur d'écran, retour haptique |
| **IA et vision** | Python, PyTorch, YOLOv8, OpenCV, pandas |
| **Web et mobile** | TypeScript, JavaScript, Node.js, D3.js, HTML, CSS, Flutter, Capacitor |
| **Embarqué et systèmes** | Arduino, ROS, Linux, C |
| **Outils** | Git, Docker, Blender, Android Studio |

<a name="international"></a><br><br>

## 🌍 À l'international

- **Erasmus en Espagne**, Université de Grenade · *septembre 2025 – janvier 2026*
- **Stage en Chine**, Université du Zhejiang · *mai – août 2026*
- **Un mois en solo à travers la Chine** : 5 500 km de Shanghai jusqu'aux portes du Kazakhstan, uniquement en train et en bus.
- Voyages : Canada, USA, Maroc, Europe.

**Langues :** français (maternelle) · anglais B2, TOEIC 880 · espagnol B1 · japonais et chinois (notions)

<a name="art"></a><br><br>

## 🎨 Côté artistique

Dessin, photo et vidéo, animation.

**📸 Photo gagnante du concours Polytech 2026**, organisé chaque année entre les personnes parties en échange. Prise à Yushu, en Chine.

<img src="assets/concours-photo-polytech-2026.jpg" alt="Silhouette de dos, bras ouverts, face à un grand amas de drapeaux de prières à Yushu" width="640">

<a name="formation"></a><br><br>

## 🎓 Formation

- **Polytech Nice Sophia**, ingénieur informatique · *2024 – 2027* · majeure IHM, Licence 3 Sciences et Technologies
- **Polytech Nice Sophia**, prépa intégrée · *2022 – 2024*
- **Lycée Raynouard**, Bac mention Très Bien (17,53/20) · *2022*

**Et aussi :** trail (GR20, 2024), karaté (ceinture noire, 11 ans), permis B.

<p align="right"><a href="#user-content-sommaire">↑ Retour au sommaire</a></p>

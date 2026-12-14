# Axel Dudon

### IHM · Applications web et mobiles · Réalité virtuelle et augmentée · Accessibilité

Élève ingénieur en 5ᵉ année à Polytech Nice Sophia (majeure IHM). Je conçois et développe des **sites web, des applications mobiles**, des expériences en réalité virtuelle et des jeux, avec la même exigence : que tout le monde puisse les utiliser, y compris sans la vue.

**🔎 Je cherche un stage de fin d'études de 6 mois, à partir de février 2027.**

> *Final-year computer engineering student (HCI major) looking for a 6-month internship from February 2027, in web and mobile apps, XR, interaction design and accessibility.*

📫 [axel.dudon2@gmail.com](mailto:axel.dudon2@gmail.com)

---

## 💻 Applications et sites web

| Projet | Ce que c'est | Technologies |
|---|---|---|
| **Khet Online**<br>*à 3 · 2026* | Un site de jeu de stratégie complet : comptes, parties en ligne en temps réel, classement, amis et messagerie, adversaire IA.<br>**Ma part :** l'interface et l'ergonomie sur mobile. | JavaScript, Node.js, Docker |
| [**Visualisation de données**](https://github.com/raph0603/data-visu-GTD)<br>*en équipe · 2026* | Un site pour explorer la Global Terrorism Database à travers quatre vues liées : carte, atlas, classement et flux.<br>**Ma vue :** la carte. | TypeScript, D3.js, Vite |
| **Shawarmagic**<br>*en cours* | Une borne de commande dont l'interface s'adapte à la personne : personas, maquettes scénarisées. | TypeScript |
| **Cantec**<br>*en équipe · 2026* | Une application web pour table tactile et tangible, pour composer de la musique à plusieurs, testée par la méthode du Magicien d'Oz. | TypeScript, Node.js |
| **Guide de musée mobile**<br>*Grenade* | Une application de visite avec réglages d'accessibilité : lecteur d'écran, retour haptique, langue. | Flutter |
| [**Population espagnole**](https://github.com/raido5/practica-poblacion)<br>*Grenade · 2025* | Des scripts qui transforment des données démographiques en tableaux et graphiques consultables en HTML. | Python |

---

## 🎮 Jeux, réalité virtuelle et prototypes

### 🎮 eVRyone can play! · *Unity, C#, ARCore · 2026, en équipe*

**Un jeu de labyrinthe auquel on joue avec ou sans la vue.** Le joueur voyant voit le labyrinthe sortir de sa table en réalité augmentée. Le joueur non voyant parcourt **le même labyrinthe** sur un écran noir, uniquement au son et au toucher. Les deux peuvent faire la course, chacun sur son téléphone.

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

### ⚽ Analyse vidéo de matchs de football · *Python · Grenade, 2026, à 4*

**À partir d'une simple retransmission télé, retrouver où se trouve chaque joueur sur le terrain.**

<img src="assets/football-minimap.jpg" alt="Image d'un match avec les joueurs encadrés par équipe, à côté d'une vue du terrain de dessus où chaque joueur est un point de couleur" width="100%">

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

### 🏔️ Détecteur de victimes d'avalanche · *Arduino · 2023*

**Retrouver une personne qu'on ne voit pas, guidé par le son.** Un prototype de DVA construit sur Arduino : chaque boîtier envoie sa position au téléphone et peut passer d'**émetteur** à **détecteur**.

```mermaid
flowchart LR
    E["Boîtier émetteur<br/>la personne à retrouver"] -- signal --> D["Boîtier détecteur<br/>la personne qui cherche"]
    D --> B["Bip bip<br/>selon la distance"]
    D -- position --> T["Téléphone"]
```

### ⚗️ Alchemy Lab · *Unity, Meta Quest 3 · 2026, à 3, en cours*

**Un laboratoire de chimie en réalité virtuelle, à mains nues**, pensé pour un espace réel de 2 m × 1 m. Le principe : suivre un protocole à l'échelle de la paillasse, puis plonger dans la potion pour construire sa molécule atome par atome.

```mermaid
flowchart LR
    P["Protocole à suivre"] --> Ma["Scène macro<br/>broyer, chauffer, verser, mélanger"]
    Ma --> Mi["Scène micro<br/>assembler la molécule"]
```

**Ma part :** les postes de travail et leurs gestes (remuer en cercles, broyer, chauffer).

## 🔬 Recherche et expérience

- **Stage de recherche, Université du Zhejiang (Chine)** · *mai – août 2026*
  SLAM Lab : drone sous-marin guidé en langage naturel, localisation sonore en simulation (ROS, Gazebo) et modèle audio-texte.
- **Projet de recherche avec l'Inria** · *en cours*
  Outil d'analyse pour une étude sur les émotions en réalité virtuelle.
- **Thales Alenia Space, Cannes** · *juillet 2023* · stage : banc de test solaire
- **McDonald's** · *2024 – 2025* · employé polyvalent, travail en équipe

## 🛠️ Compétences

| | |
|---|---|
| **XR et jeu** | Unity, C#, ARCore, Meta Quest, UI Toolkit |
| **IHM** | Maquettes, personas, tests utilisateurs, audit |
| **Accessibilité** | Jeu audio, lecteur d'écran, retour haptique |
| **IA et vision** | Python, PyTorch, YOLOv8, OpenCV, pandas |
| **Web et mobile** | TypeScript, JavaScript, Node.js, D3.js, HTML, CSS, Flutter |
| **Embarqué et systèmes** | Arduino, ROS, Linux, C |
| **Outils** | Git, Docker, Blender, Android Studio |

## 🌍 À l'international

- **Erasmus en Espagne**, Université de Grenade · *septembre 2025 – janvier 2026*
- **Stage en Chine**, Université du Zhejiang · *mai – août 2026*
- **Un mois en solo à travers la Chine** : 5 500 km de Shanghai jusqu'aux portes du Kazakhstan, uniquement en train et en bus.
- Voyages : Canada, USA, Maroc, Europe.

**Langues :** français (maternelle) · anglais B2, TOEIC 880 · espagnol B1 · japonais et chinois (notions)

## 🎨 Côté artistique

Dessin, photo et vidéo, animation.

**📸 Photo gagnante du concours Polytech 2026**, organisé chaque année entre les personnes parties en échange. Prise à Yushu, en Chine.

<img src="assets/concours-photo-polytech-2026.jpg" alt="Silhouette de dos, bras ouverts, face à un grand amas de drapeaux de prières à Yushu" width="640">

## 🎓 Formation

- **Polytech Nice Sophia**, ingénieur informatique · *2024 – 2027* · majeure IHM, Licence 3 Sciences et Technologies
- **Polytech Nice Sophia**, prépa intégrée · *2022 – 2024*
- **Lycée Raynouard**, Bac mention Très Bien (17,53/20) · *2022*

**Et aussi :** trail (GR20, 2024), karaté (ceinture noire, 11 ans), permis B.

# Axel Dudon

### IHM · Applications web et mobiles · Réalité virtuelle et augmentée · Accessibilité

🇬🇧 [English version](https://github.com/AxelDudon/AxelDudon/blob/main/README.en.md)

Élève ingénieur en 5ᵉ année à Polytech Nice Sophia (majeure IHM). Je conçois et développe des **sites web, des applications mobiles**, des expériences en réalité virtuelle et des jeux. Certains de ces projets sont pensés en priorité pour les personnes en situation de handicap.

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

**Aussi :** [🏔️ Détecteur d'avalanche](#user-content-dva) · [🔬 Stage de recherche en Chine et autres expériences](#user-content-recherche) · [🛠️ Compétences](#user-content-competences) · [🌍 À l'international](#user-content-international) · [🎨 Côté artistique](#user-content-art) · [🎓 Formation](#user-content-formation)

<a name="evryone"></a><br><br>

---

## ♿ eVRyone can play!

`Unity` `C#` `ARCore` `Android` · *en équipe de 3 · un bimestre, d'octobre à novembre 2026*

**Un jeu de labyrinthe auquel on joue avec ou sans la vue, sur un simple téléphone.**

### Pourquoi ce projet

Mon cousin est malvoyant : rendre un jeu accessible est un sujet qui me touche particulièrement. Le cours d'interaction multimodale demandait un jeu en réalité augmentée ou virtuelle, accessible à des profils différents. Nous avons choisi le **téléphone**, parce que presque tout le monde en a un : un jeu accessible doit d'abord être facile d'accès.

### Un même labyrinthe, deux façons de le percevoir

<table>
  <tr>
    <td width="33%"><img src="assets/evryone-accueil.jpg" alt="Écran d'accueil : bouton See and play, et consigne « Double tap anywhere to play by ear »"></td>
    <td width="33%"><img src="assets/evryone-ar.jpg" alt="Le labyrinthe de pierre posé sur une vraie table en réalité augmentée, visible seulement autour du chemin parcouru"></td>
    <td width="33%"><img src="assets/evryone-audio-controle.jpg" alt="Plan du labyrinthe joué à l'oreille, affiché sur fond noir par la version de développement"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>L'accueil</b> : un bouton pour voir, un double tap n'importe où pour jouer à l'oreille</sub></td>
    <td align="center"><sub><b>Avec la vue</b> : le labyrinthe sort de la table et se dévoile autour de la boule</sub></td>
    <td align="center"><sub><b>Sans la vue</b> : le joueur n'a qu'un écran noir ; ce plan est une vue de contrôle, pour le développement</sub></td>
  </tr>
</table>

- **Avec la vue**, on scanne sa table et un labyrinthe de pierre en sort, dans une ambiance de temple ancien. Les murs n'apparaissent qu'autour de la boule. On la guide au doigt, au joystick, au clavier ou à la manette.
- **Sans la vue**, on met des écouteurs et on parcourt le même labyrinthe **uniquement au son et aux vibrations**, au joystick tactile, en inclinant le téléphone, au clavier ou à la manette.

Les menus sont parlés et se parcourent avec les gestes d'un lecteur d'écran. Un tutoriel vocal vérifie d'abord le casque, puis apprend les sons un à un dans un mini-labyrinthe.

### Se repérer à l'oreille

À chaque carrefour, la boule s'arrête et un **« toc »**, le son d'un coup frappé sur du bois, annonce chaque nouveau chemin ouvert.

| Ce qu'on entend | Ce que ça veut dire |
|---|---|
| un toc dans l'oreille gauche, ou droite | on peut aller à gauche, ou à droite |
| un toc plus aigu, dans les deux oreilles | on peut aller vers le haut |
| un toc grave, long et sourd | on peut aller vers le bas |
| rien de ce côté | c'est un mur |
| un choc sourd et une vibration | on a heurté un mur |
| « Dead end. Turn around. » | impasse, il faut faire demi-tour |
| un bourdonnement | la direction à suivre vers la sortie : plus fort, plus aigu et plus rapide quand on approche (niveaux facile et moyen) |

À tout moment, un tap à deux doigts demande **« Where am I? »** : le jeu dit les chemins ouverts et la distance qui reste.

### Trois niveaux, seul ou à deux

| Niveau | Labyrinthe | Aides |
|---|---|---|
| Facile | 6 × 6 cases | son guide le long du chemin, sortie visible, cases déjà visitées marquées |
| Moyen | 8 × 8 cases | son guide, sortie visible seulement de près, cases visitées marquées |
| Difficile | 10 × 10 cases | aucune aide |

Deux téléphones sur le même Wi-Fi peuvent **faire la course** : même labyrinthe, même vitesse, même départ, que l'on joue avec la vue ou à l'oreille.

### Ce que les essais nous ont appris

Mon cousin s'est bien déplacé dans les menus, qu'il a trouvés très clairs, et a **terminé les niveaux sans aide**. Il nous a surtout donné des conseils précieux :

- **dire ce que marque chaque son de pas** : le milieu d'une case, ou le passage à la suivante ;
- **expliquer chaque son et son évolution** : près de la sortie, le son vient du chemin qui y mène, pas forcément de l'endroit où elle se trouve ;
- **respecter les codes sonores** : nous signalions le passage vers le bas par un son dissonant, alors que la dissonance évoque une interdiction, en particulier chez les personnes mal ou non voyantes.

Il nous a aussi fallu admettre une limite : **fermer les yeux ne suffit pas pour tester**. Le mode audio m'était plus facile, parce qu'ayant toujours vu, j'ai une représentation de l'espace bien ancrée. Elle peut être très différente pour une personne non voyante de naissance ou depuis longtemps.

Nous avons aussi fait essayer le jeu pendant la soutenance. Même en course, où les deux boules vont à la même vitesse, jouer à l'oreille reste moins simple : en niveau moyen, il faut environ **1 minute, contre 45 secondes avec la vue**. C'est l'écart qu'il reste à réduire.

<p align="right"><a href="#user-content-sommaire">↑ Retour au sommaire</a></p>

<a name="khet"></a><br><br>

---

## 💻 Khet Online

`JavaScript` `Node.js` `Socket.io` `MongoDB` `Docker` `AWS` `Capacitor` · *en équipe de 3 · de janvier à avril 2026*

**Un jeu de stratégie au laser, développé de bout en bout et mis en ligne sur un serveur AWS où tout le monde pouvait jouer.**

### Le projet

Nos professeurs ont inventé un jeu inspiré des échecs ; à nous d'en faire une **application complète** : jouable sur internet par n'importe qui, avec une page de profil, une page de jeu, des quêtes, et assez de ressorts pour que le joueur ait envie de rester et ne s'ennuie pas. Pour donner plus de profondeur à l'univers, nous en avons fait un affrontement **« communisme contre capitalisme »**.

<img src="assets/khet-partie.jpg" alt="Partie de Khet sur ordinateur : plateau, pièce sélectionnée avec ses déplacements possibles" width="100%">

**Les règles en bref.** À chaque tour, on déplace, on pivote ou on place une pièce, puis son Sphinx tire un laser. Le laser rebondit sur les miroirs, s'arrête sur les boucliers et détruit les pièces touchées sur une face vulnérable. Le premier qui atteint le Pharaon adverse gagne.

### Le jeu en ligne

- **Recherche d'adversaire** et parties en temps réel, avec quatre cadences : sans limite, 1, 3 ou 10 minutes.
- **Le serveur fait autorité** : chaque coup lui est envoyé, il applique les règles et renvoie le nouvel état du plateau aux deux joueurs.
- **Classement ELO**, classement général et historique des parties.
- **Vie sociale** : amis, blocage, défis, chat général, privé et en partie, avec filtre des mots interdits et notifications.

### L'architecture

Le serveur est découpé en **cinq services**. Seule la passerelle est exposée sur internet ; les autres communiquent sur un réseau Docker interne.

```mermaid
flowchart LR
    C["Navigateur<br>ou application Android"] -- "HTTPS et WebSocket" --> G["Passerelle"]
    G --> A["Authentification"]
    G --> J["Jeu<br>règles, parties, IA"]
    G --> S["Social<br>amis, chats, quêtes"]
    G --> F["Fichiers<br>interface"]
    A --> DB[("MongoDB")]
    J --> DB
    S --> DB
```

- **Temps réel avec Socket.io** pour les coups, la recherche d'adversaire et la messagerie ; HTTP pour les actions ponctuelles.
- **Comptes protégés** : mots de passe hachés avec scrypt, sessions par jetons JWT dans des cookies inaccessibles au code de la page, nombre de tentatives de connexion limité.
- **Services séparés par rythme de vie** : une partie dure quelques minutes, une amitié reste ; le jeu et le social évoluent et se redimensionnent chacun de leur côté.

### Donner envie de revenir

Des **quêtes** (parties, victoires, stratégie, combat, vie sociale) rapportent de l'expérience, qui fait monter de niveau et sert de monnaie, les « khetons », pour acheter de quoi **personnaliser son jeu** dans la boutique.

### Jouer contre l'ordinateur

Trois niveaux, du coup au hasard à une recherche *minimax* avec élagage alpha-bêta, limitée en temps de réflexion. Chaque groupe a fait combattre son IA pendant **deux semaines dans une arène commune** : parmi environ 25, la nôtre a terminé **dans les dix premières**.

### Sur téléphone

L'application Android reprend le jeu avec une interface repensée pour le mobile, dans un style d'affiche de propagande de la guerre froide. On peut y jouer à deux sur un seul téléphone : le bandeau de l'adversaire est retourné pour qu'il le lise face à soi.

<p align="center">
  <img src="assets/khet-mobile-accueil.jpg" alt="Version mobile : écran d'accueil du mode à deux, profil du joueur et barre de navigation" width="30%">
  <img src="assets/khet-mobile-cadence.jpg" alt="Version mobile : choix de la cadence dans un panneau en bas de l'écran" width="30%">
  <img src="assets/khet-mobile.jpg" alt="Version mobile : partie à deux, le bandeau de l'adversaire est retourné vers lui" width="30%">
</p>

<p align="right"><a href="#user-content-sommaire">↑ Retour au sommaire</a></p>

<a name="cantec"></a><br><br>

---

## 🎵 Cantec

`TypeScript` `Node.js` `WebSocket` `Vite` · *2026 · en équipe de 4 · mené sur deux bimestres*

**Faire de la musique à plusieurs autour d'une table, sans savoir jouer d'un instrument, puis répartir l'expérience sur plusieurs appareils pour en faire un support de cours.**

| | Premier bimestre | Second bimestre |
|---|---|---|
| **Période** | octobre – début novembre 2026 | mi-novembre – décembre 2026 |
| **Sujet** | une table avec des **objets tangibles** | une interface **répartie sur plusieurs appareils** |
| **Simulation** | Magicien d'Oz pour les objets | aucune : tout fonctionne réellement |

### La démarche : comme une jeune entreprise qui lance un produit

Avant de développer, nous avons réalisé un **état de l'art** des tables tactiles et des tables tangibles existantes, et des interactions qu'elles proposent. Nous avons raisonné comme une start-up : quelle table choisir, quel ordinateur pour la faire tourner, à quel marché nous adresser, et faut-il un produit modulable ?

Le public visé : les **musées et les festivals de musique**. Un novice doit pouvoir apprendre en quelques instants, obtenir vite un résultat qui sonne bien et retrouver dans ce qu'il entend l'idée qu'il avait en tête, le plus fidèlement et le plus simplement possible. D'où deux règles : **un seul tempo** pour toute la table et **une seule gamme** (pentatonique). Quoi que l'on joue, cela reste en mesure et sans fausse note.

### Premier bimestre : des objets tangibles sur la table

Le sujet imposait des **objets tangibles** et des interactions **réalisables uniquement à plusieurs**, originales, cohérentes et réellement fonctionnelles. Nos objets : des pièces représentant des percussions, et une pièce que l'on tourne pour régler le tempo.

- **Boucle rythmique** : un joueur trace un trait avec deux doigts, un second pose une pièce au milieu. Le cercle apparaît avec le son de cette pièce.
- **Batterie en direct** : hors des cercles, les mêmes pièces se frappent comme des tambours.
- **Cordes** : deux joueurs posent chacun une main puis les écartent. Chacun tient la zone d'une main et gratte de l'autre.
- **Vents** : même geste en faisant onduler les doigts. Les notes se tiennent et la boucle devient une courbe que l'on retouche.
- **Effacer** : les deux mains se rapprochent. Personne ne détruit seul le travail du groupe.

<img src="assets/cantec-gestes.jpg" alt="Maquettes des quatre interactions : boucle rythmique, batterie en direct, zone de cordes et zone de vents" width="100%">

Nous avons écrit la **reconnaissance des gestes à plusieurs mains** à partir des contacts de l'écran. En revanche, notre écran ne détectait pas les objets : ils étaient simulés par la méthode du **Magicien d'Oz**, l'un de nous reproduisant depuis un iPad le geste du joueur.

### Second bimestre : répartir l'interface

Nous sommes repartis de cette base avec un nouvel énoncé : **diviser l'interface entre plusieurs appareils**, sans Magicien d'Oz. Les objets ont laissé place à des contrôles dessinés sur la table (une roue pour choisir le son et le rythme d'une boucle, un bouton de tempo), et trois appareils l'ont rejointe, reliés en Wi-Fi à un serveur local, sans Internet.

<img src="assets/cantec-table.jpg" alt="Table Cantec : quatre boucles rythmiques circulaires, deux zones mélodiques et le bouton de tempo au centre" width="100%">

| Appareil | Territoire | Ce qu'on y fait |
|---|---|---|
| **Table tactile** | groupe | construire la musique ensemble : boucles, cordes, vents, tempo |
| **Téléphones** (12 au plus, sans inscription) | personnel | jouer des percussions ou des effets, comme sur une table de mixage |
| **Tablette** | privé, réservé à l'encadrant | la tour de contrôle : volumes général et par piste, tempo, verrous, morceaux prêts, leçons |
| **Grand écran** | groupe, en lecture seule | montrer au public ou à la classe ce qui se joue, sous une forme lisible de loin |

<p align="center">
  <img src="assets/cantec-telephone.jpg" alt="Téléphone d'un joueur : six pads de percussion colorés" width="27%">
  <img src="assets/cantec-regie.jpg" alt="Tablette de supervision : démarrer, figer la table, tempo, volume et liste des boucles" width="68%">
</p>

Chaque tâche est placée sur l'appareil où elle a du sens, selon trois formes de répartition :
- **Migration** : on scanne le QR code de la table et l'activité continue sur le téléphone.
- **Duplication** : le tempo se règle au bouton de la table comme au curseur de la tablette.
- **Complémentarité** : on frappe sur le téléphone, et c'est la table qui sonne.

Le tout doit tenir dans une salle réelle : un appareil qui perd le Wi-Fi se reconnecte seul et retrouve l'état en cours.

### Le mode Leçon

À partir des retours de nos enseignants, nous avons ajouté un cadre pour faire cours.

| Leur demande | Notre réponse |
|---|---|
| Un mode restreint | chaque étape n'ouvre que ce qui sert la notion ; le reste est fermé, et la table explique pourquoi |
| Justifier la répartition entre appareils | une raison pour chaque tâche |
| Pas la même interaction sur chaque téléphone | un **poste** par téléphone : grosse caisse, caisse claire, hi-hat ou effet |
| Guider l'élève en difficulté, libérer le plus avancé | trois niveaux, **guidé, accompagné, libre**, modifiables à tout moment |

Deux leçons sont prêtes : **la pulsation et le contretemps** (batterie, 20 minutes) et **la question-réponse, le grave et l'aigu** (cordes et vents, 25 minutes).

<img src="assets/cantec-lecon.jpg" alt="Une même étape de leçon sur les quatre appareils : table, grand écran, tablette du professeur et téléphone d'un élève" width="100%">

### Scénario : un cours sur la pulsation

Une classe, une table, quelques téléphones, le grand écran face aux élèves. Le professeur circule avec sa tablette.

1. **Entrer.** Il lance la leçon. Un seul QR code s'affiche sur la table ; les élèves le scannent, donnent leur prénom, et il attribue les postes.
2. **Écouter.** Tout est figé sauf l'écoute : la classe frappe dans ses mains avec la grosse caisse, et les téléphones demandent combien de coups elle donne par mesure.
3. **Reprendre la pulsation.** Il coupe la grosse caisse depuis la tablette ; un élève la remplace sur son téléphone. Le grand écran montre où tombent ses frappes, sans score ni prénom.
4. **Construire.** À la table, les élèves créent ensemble la boucle des temps faibles, guidés par les pas affichés en transparence.
5. **Jouer ensemble.** Grosse caisse, caisse claire et hi-hat reviennent aux élèves. Celui qui décroche passe en « guidé » : un seul pad qui s'allume, sans que la classe le sache.
6. **Explorer et conclure.** Un élève filtre le hi-hat, la classe dit si le son devient plus sombre ou plus clair, puis vient le concert et le bilan.

La seconde leçon suit la même trame avec la mélodie : le professeur fixe le tempo et un accompagnement, des élèves enregistrent une question aux cordes, d'autres répondent aux vents, puis on monte d'une octave et on ajoute un écho depuis un téléphone.

```mermaid
flowchart LR
    Tb["Tablette<br/>le professeur mène"] <--> S["Serveur local<br/>sans Internet"]
    T["Table tactile<br/>on construit ensemble"] <--> S
    P["Téléphones<br/>une partie par élève"] <--> S
    S --> E["Grand écran<br/>le tableau de la classe"]
```

### Comment nous avons travaillé

Une branche et une demande de fusion par tâche (plus de 180 fusionnées sur les deux bimestres), des tests automatisés et une intégration continue.

### Les tests, et la suite

Nous avons fait essayer Cantec à des camarades de classe sans expertise musicale. Ce ne sont pas les utilisateurs visés, mais leurs essais nous ont conduits à rendre l'application plus facile à comprendre et à prendre en main. Il reste à la faire essayer à des **musiciens et à des professeurs de musique**, à la tester avec de nombreux téléphones à la fois, à améliorer la vue du grand écran et, peut-être, à ajouter des instruments.

<p align="right"><a href="#user-content-sommaire">↑ Retour au sommaire</a></p>

<a name="alchemy"></a><br><br>

---

## 🥽 Alchemy Lab

`Unity` `C#` `Meta Quest 3` `suivi des mains` `reconnaissance vocale` · *en équipe de 3 · un bimestre, de novembre 2026 à janvier 2027 · **projet en cours***

**Faire ses travaux pratiques de chimie de 3e dans le laboratoire d'un magicien, en réalité virtuelle et à mains nues.**

On enfile le casque et on se retrouve dans le laboratoire d'un magicien, rempli de produits. Derrière le décor, c'est le programme de physique-chimie de 3e que nous y avons transposé. Notre objectif est pédagogique :

- **manipuler comme en vrai TP**, avec des gestes aussi proches que possible de ceux qu'il faudrait faire avec du matériel réel ;
- **apprendre les bons réflexes** face aux produits et au matériel dangereux, sans prendre de risque ;
- **pouvoir s'entraîner n'importe où**, sans disposer d'une salle de physique-chimie ;
- **voir ce qui se passe à l'échelle des molécules**, et agir dessus.

Tout se joue debout, sans se déplacer, à portée de bras : un choix d'accessibilité.

### Le principe : du geste à la molécule

Un **grimoire** donne la mission. On la réalise sur la paillasse (le monde *macro*), puis on **plonge dans la solution** en pinçant des deux mains et en les écartant. On se retrouve au milieu des molécules (le monde *micro*) : ce qu'on y construit change ce qu'on observe en remontant dans le labo.

```mermaid
flowchart LR
  G["📖 Grimoire<br>la mission"] --> M["⚗️ Macro<br>on manipule"]
  M -- "on plonge" --> m["⚛️ Micro<br>on travaille les molécules"]
  m -- "on remonte" --> R["✨ Macro<br>le résultat se voit"]
  R --> B["📝 Compte rendu<br>score et erreurs"]
```

Par exemple : on verse de l'eau oxygénée, on ajoute de la levure broyée, puis on plonge. On coupe les molécules et on les réassemble en eau et en dioxygène, avec les mêmes atomes. De retour dans le labo, le dioxygène formé rallume la bûchette.

### Dans le labo : des gestes de vrai TP

| Pour… | On fait… |
|---|---|
| prendre un produit | on tend la paume vers l'étagère, puis on ferme la main |
| verser | on incline la bouteille : plus on penche, plus ça coule |
| broyer un solide | on fait de petits cercles avec le poing au-dessus du mortier |
| remuer | on trace des cercles du bout de l'index au-dessus de la fiole |
| régler la flamme | on tourne la main comme sur un gros bouton |

<table>
  <tr>
    <td width="50%"><img src="assets/alchemy-broyage.jpg" alt="Une main broie la levure dans un mortier, progression à 50 %"></td>
    <td width="50%"><img src="assets/alchemy-verser.jpg" alt="Une main verse de l'eau oxygénée dans une fiole"></td>
  </tr>
  <tr>
    <td align="center"><sub>Broyer</sub></td>
    <td align="center"><sub>Verser</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="assets/alchemy-chauffer.gif" width="480" alt="On allume le brûleur, on pose la fiole : la température monte jusqu'à l'ébullition"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Allumer le brûleur et chauffer jusqu'à l'ébullition</sub></td>
  </tr>
</table>

### Sous le microscope : les molécules dans les mains

Les atomes se saisissent en les pinçant. On en fait apparaître un en tendant la paume et en disant son nom (« hydrogen », « oxygen », « carbon »), on les assemble, et on coupe une liaison avec des **ciseaux** qui résistent comme des vrais. La chimie est vérifiée par le code : chaque atome n'accepte que le bon nombre de liaisons, et un compteur montre que **rien ne se crée et rien ne disparaît**.

<table>
  <tr>
    <td width="50%"><img src="assets/alchemy-couper.gif" alt="Des ciseaux coupent la liaison d'une molécule d'eau oxygénée"></td>
    <td width="50%"><img src="assets/alchemy-molecules.jpg" alt="Des molécules d'eau autour de l'établi, avec l'objectif affiché et les outils"></td>
  </tr>
  <tr>
    <td align="center"><sub>Couper une liaison</sub></td>
    <td align="center"><sub>La vapeur, c'est encore de l'eau</sub></td>
  </tr>
</table>

### Les travaux pratiques

| TP | Ce qu'on y fait | Notion du programme | État |
|---|---|---|---|
| L'eau, une molécule | remplir une fiole au tonneau, puis construire H₂O | atomes et molécules | ✅ jouable |
| La vapeur, c'est encore de l'eau | broyer des glaçons, chauffer, observer la vapeur de près | changements d'état | ✅ jouable |
| L'eau oxygénée qui rallume la braise | produire du dioxygène et le tester à la bûchette | transformation chimique | ✅ jouable |
| Le gaz des marais | brûler du méthane sans faire de suie | combustion, conservation des atomes | ✅ jouable |
| Le flacon sans étiquette | identifier deux liquides | masse volumique, mélanges | 🔜 à venir |
| Acide contre base | neutraliser un acide | ions et pH | 🔜 à venir |

### Sécurité, score et compte rendu

Chaque TP est noté sur 100. **Une manipulation dangereuse ou ratée coûte 10 points** : faire déborder une fiole, laisser chauffer jusqu'à l'ébullition, remuer si vite que ça éclabousse, jeter un solide non broyé… À la fin, le **compte rendu** rappelle la notion à retenir et décrit chaque erreur commise, pour savoir quoi corriger au prochain essai.

### Les essais, et la suite

Nous avons fait essayer le jeu à plusieurs ami·es : les TP terminés se jouent **de bout en bout**. Ces essais ont aussi montré que, surtout dans le labo, **tous les gestes ne sont pas intuitifs**. Nous allons les revoir, ou ajouter des indications dans le grimoire et sur les objets eux-mêmes.

Le projet est toujours en cours. Au programme : un **grimoire au visuel beaucoup plus soigné et animé**, les deux TP restants, puis un parcours de 1re déjà conçu.

<p align="right"><a href="#user-content-sommaire">↑ Retour au sommaire</a></p>

<a name="football"></a><br><br>

---

## ⚽ Analyse vidéo de matchs de football

`Python` `YOLOv8` `ByteTrack` `K-means` `OpenCV` · *Université de Grenade (Erasmus) · en équipe de 4 · soutenu en janvier 2026*

**À partir d'une simple retransmission télé, retrouver où est chaque joueur sur le terrain, dans quelle équipe il joue et qui a le ballon.**

### Le point de départ

Le football s'analyse de plus en plus avec des données : les clubs professionnels utilisent des services comme SkillCorner, les équipes amateurs des caméras comme Veo. Plusieurs d'entre nous étant passionnés de football, nous avons voulu comprendre **ce qu'on peut tirer de la seule image diffusée à la télévision**, sans capteur ni caméra dédiée. Le rapport et la soutenance ont été faits en espagnol.

<img src="assets/football-suivi.gif" alt="Animation : les joueurs sont encadrés par équipe et suivis, pendant que leurs positions bougent sur une vue du terrain de dessus" width="100%">

### De l'image télé au terrain vu de dessus

```mermaid
flowchart LR
    V["Vidéo télé"] --> D["Détecter"] --> T["Suivre"]
    T --> B["Ballon et possession"]
    T --> E["Équipes"]
    E --> M["Vue de dessus<br>du terrain"]
    B --> M
```

| Étape | La difficulté | Notre réponse |
|---|---|---|
| **Détecter** joueurs, gardiens, arbitres et ballon | des silhouettes petites et nombreuses | YOLOv8m, entraîné sur 663 images annotées de matchs de Bundesliga |
| **Suivre** chacun d'une image à l'autre | les joueurs se croisent et se cachent | ByteTrack, qui exploite aussi les détections peu sûres au lieu de les jeter |
| **Retrouver le ballon** | minuscule, rapide, flou, souvent masqué | un filtre de Kalman qui reconstitue sa trajectoire quand il disparaît |
| **Reconnaître les équipes** | rien ne distingue deux coéquipiers, sinon le maillot | couleur du torse, gazon retiré, puis K-means (deux équipes et l'arbitre) |
| **Estimer la possession** | pendant une passe, le ballon frôle des adversaires | le joueur le plus proche l'emporte, avec une distance adaptée au zoom ; un ballon rapide reste au dernier porteur |
| **Placer sur le terrain** | la caméra voit le terrain en perspective | détection de 32 repères du terrain (modèle pré-entraîné de Roboflow), puis homographie avec OpenCV |

### Choisir le détecteur sur des mesures

| Détecteur comparé | Précision (mAP@50) | Images par seconde |
|---|---|---|
| **YOLOv8m** (retenu) | **0,82** | 29 |
| Faster R-CNN | 0,75 | 8 |
| SSD | 0,27 | 56 |

- Avec **29 images par seconde**, la détection suit le rythme d'une retransmission (25).
- Parmi les tailles de YOLOv8, les deux plus petites restent sous 0,80 ; les deux plus grandes ne gagnent presque rien pour un modèle bien plus lourd. D'où la taille moyenne.
- Sur une carte graphique beaucoup plus puissante, Faster R-CNN rattrape presque YOLO en vitesse : le frein passe alors de la carte graphique au processeur.

### Les limites, et la suite

- Quand la **caméra** se déplace ou zoome fortement, la vue de dessus perd en précision, voire se vide : nous n'estimons pas son mouvement.
- La projection suppose que tout est au sol : un **ballon en l'air** est mal placé.
- Sur une vidéo de **basse résolution**, les éléments lointains peuvent échapper à la détection.

Les pistes suivantes : lire les numéros de maillot pour nommer les joueurs, puis calculer les cartes de chaleur, les vitesses et les distances parcourues.

<p align="right"><a href="#user-content-sommaire">↑ Retour au sommaire</a></p>

<a name="dataviz"></a><br><br>

---

## 📊 Visualisation de données : l'Atlas du terrorisme

`TypeScript` `D3.js` `Python` `Vite` · *Polytech Nice Sophia, cours de visualisation de l'information · octobre – novembre 2026 · en équipe de 4* · [voir le code](https://github.com/raph0603/data-visu-GTD)

**Rendre explorable une base de 181 691 attentats, de 1970 à 2017, pour qu'un visiteur qui n'a jamais vu l'outil en ressorte avec un chiffre juste et un attentat précis, sans mode d'emploi.**

<img src="assets/gtd-zoom.gif" alt="Animation : le globe en carte de chaleur, un clic sur l'Irak colore la carte par organisation, puis un zoom fait apparaître un symbole par attentat" width="100%">

### Le projet

Le cours demandait de choisir un jeu de données multivarié, de le faire valider par les encadrants, puis de construire avec D3 une visualisation interactive à deux niveaux de lecture, **vue d'ensemble puis détail**, avec un rapport, le code et une démonstration exécutable. Nous avons retenu la **Global Terrorism Database**, une base ouverte du consortium START (université du Maryland) qui recense les attentats du monde entier à partir de sources de presse.

Chaque étudiant a conçu une technique de visualisation (carte, atlas des incidents, flux, classement), puis les vues ont été fusionnées dans une seule application : l'atlas des incidents a fini absorbé par la carte, dont le zoom descend jusqu'à l'attentat. Les trois planches partagent la même période, la même mesure, les mêmes pays et les mêmes filtres, de sorte qu'on peut changer de représentation sans perdre sa question.

| Profil visé | Ce qu'il cherche |
|---|---|
| **Journalistes de données** | une tendance, un chiffre à vérifier, un incident à citer, vite |
| **Étudiants et chercheurs** | comparer des périodes et des modes opératoires, croiser des filtres |
| **Analystes d'ONG** | les zones et les cibles les plus touchées, une synthèse |
| **Public curieux** | comprendre la répartition d'ensemble, sans formation préalable |

Le sujet, ce sont des morts : l'outil informe, il ne met pas en scène. Nous visions l'allure d'une **infographie de presse sérieuse**, avec un fond blanc, une seule famille typographique et la couleur réservée aux données, et nous avons écarté l'« écran de surveillance » aux points rouges qui pulsent.

### Des données brutes à l'écran

La base compte 181 691 lignes sur 135 colonnes, avec 205 pays et 3 537 groupes nommés. Elle a aussi ses pièges, que l'outil rend visibles au lieu de les cacher :

| À savoir | Comment l'atlas le traite |
|---|---|
| **1993 manque** (données perdues par les producteurs) | l'année est hachurée, jamais interpolée |
| Le nombre de morts est connu pour **94,3 %** des incidents | un bilan inconnu n'est jamais compté comme zéro, et les moyennes ne portent que sur les bilans connus |
| L'auteur est **inconnu dans 45,6 %** des cas | « auteur inconnu » reste une catégorie à part entière |
| **2,5 %** des incidents n'ont pas de coordonnées | ils comptent dans les totaux d'un pays, mais ne peuvent pas être placés sur le globe |
| La méthode de collecte a changé en **1998 puis en 2012** | signalé dès la page d'accueil, pour ne pas lire une rupture de méthode comme une vague de violence |

```mermaid
flowchart LR
    A["CSV de la GTD<br>181 691 lignes"] --> B["Préparation Python<br>colonnes utiles, pays → codes ISO,<br>nul ≠ inconnu"]
    B --> C["Fichiers JSON agrégés<br>validés au chargement"]
    C --> D["État partagé<br>période, mesure, pays, filtres<br>écrit dans l'URL"]
    D --> E["Où ?<br>globe"]
    D --> F["Comment ?<br>flux"]
    D --> G["Qui ?<br>classement"]
```

- **Un script Python lit une vingtaine de colonnes sur 135**, rapproche les noms de pays (y compris l'URSS, les deux Allemagnes ou la Yougoslavie) des codes ISO du fond de carte et produit des fichiers JSON agrégés en une dizaine de secondes. Il est vérifié par des tests sur le vrai CSV, et une donnée impossible (une longitude hors limites, sur un seul événement au Nicaragua) est comptée comme absente plutôt que corrigée en silence.
- **Le navigateur ne lit jamais le CSV brut.** Les agrégats se chargent au démarrage ; les incidents d'un pays arrivent à la demande, quand on plonge dedans.
- **Chaque fichier est validé à son chargement** : une erreur du script remonte avec le nom du fichier et du champ fautif, au lieu de dessiner une carte fausse.

### Trois planches, trois questions

| Planche | Question | Technique |
|---|---|---|
| **1 · Où ?** | Où et quand le terrorisme a-t-il frappé ? | globe en carte de chaleur, avec zoom sémantique jusqu'à l'attentat |
| **2 · Comment ?** | Avec quels moyens, contre quelles cibles ? | diagramme de Sankey : type d'attaque → arme → cible |
| **3 · Qui ?** | Quels pays ou groupes sont en tête, et depuis quand ? | classement animé en barres horizontales |

La mesure se choisit en haut de page : incidents, morts, blessés ou morts par incident. Les pays (jusqu'à quatre), les filtres et la période suivent l'utilisateur d'une planche à l'autre, et tout est inscrit dans l'adresse de la page : un lien partage exactement la même vue.

#### 1 · Où ? Du monde à l'attentat

La carte change de représentation selon le niveau de zoom, et chaque niveau répond à une seule question.

<table>
<tr>
<td width="33%"><img src="assets/gtd-carte-monde.png" alt="Globe avec carte de chaleur des incidents, classement des cinq premiers pays et frise temporelle" width="100%"></td>
<td width="33%"><img src="assets/gtd-carte-pays.png" alt="Zoom sur l'Irak : territoires colorés par organisation et bulles par groupe" width="100%"></td>
<td width="33%"><img src="assets/gtd-carte-attentats.jpg" alt="Zoom sur Bagdad : un symbole par attentat, dont la forme indique l'arme" width="100%"></td>
</tr>
<tr>
<td align="center"><sub><b>Monde</b> · où se concentrent les attentats ?</sub></td>
<td align="center"><sub><b>Pays</b> · qui frappe ici ?</sub></td>
<td align="center"><sub><b>Attentat</b> · que s'est-il passé ?</sub></td>
</tr>
</table>

| Niveau | Ce qu'on voit |
|---|---|
| **Monde** | une carte de chaleur : la densité d'incidents est floutée, du bleu au rouge, sur une échelle logarithmique, avec le top 5 des pays |
| **Pays** (dès qu'on en sélectionne un) | la chaleur se colore par **organisation dominante** localement, avec une bulle par groupe (aire : incidents, arc noir : part d'attentats-suicides) et le top 5 des groupes |
| **Attentat** (sous 1 500 incidents visibles) | **un symbole par attentat** : couleur de l'organisation, forme de l'arme, taille selon les morts, cercle noir pour un attentat-suicide ; un clic ouvre la fiche de l'événement |

- **Pourquoi une carte de chaleur plutôt que des pays coloriés.** Une choroplèthe de comptages favorise les grands pays et cache où, à l'intérieur d'un pays, se concentre la violence. La GTD place la plupart des incidents au centre de leur ville : à Bagdad, plusieurs milliers se superposent au même point. La densité garde ces différences, et les points reviennent quand on zoome assez pour les séparer.
- **Une couleur ne se lit pas seule.** L'intensité de la chaleur est relative à la zone visible : le chiffre et le rang se lisent dans le top 5, pas dans la couleur. La couleur d'une zone dit « quel groupe pèse le plus *à cet endroit* », alors que le top 5 classe les groupes sur tout le pays : un groupe peut dominer une ville sans être premier au niveau national.
- **Comparer des pays** : un clic en ajoute un (quatre au plus), l'option *Par habitant* ramène les valeurs à un million d'habitants (population de la Banque mondiale), et la frise du bas règle la période ou la lit en animation.
- **De la première version au globe.** Nous avions d'abord fait un tableau de bord de dix panneaux de même poids, sur près de 2 600 pixels de défilement : rien n'indiquait où regarder. Nous l'avons remplacé par un globe unique, où un niveau de zoom répond à une question, puis les hexagones de densité par la carte de chaleur, plus immédiate à lire.

#### 2 · Comment ? Le diagramme de Sankey

<img src="assets/gtd-flux.png" alt="Planche Comment : diagramme de Sankey reliant les types d'attaque, les armes et les cibles, avec ses réglages à gauche" width="100%">

Trois colonnes (type d'attaque, arme, cible) sont reliées par des rubans dont l'épaisseur est le nombre d'incidents, ou les morts et blessés au choix. On part par exemple de l'« assaut armé », on suit son ruban vers les armes à feu, puis on regarde les cibles qui en découlent.

- **Se lire entre deux colonnes voisines seulement** : à la sortie d'un nœud, les rubans de plusieurs types d'attaque se rejoignent. Pour connaître les cibles des seuls assauts armés, il faut filtrer ce type d'attaque.
- **Des cooccurrences, pas des causes** : un même incident passe par plusieurs liaisons, si bien que la somme des rubans n'est pas le nombre total d'incidents.
- On peut **comparer des profils** en gardant le pays et la période et en faisant varier un filtre, par exemple les attentats-suicides contre les autres au Nigeria. Les catégories rares se regroupent sous « Autres », à examiner si l'on s'intéresse justement à l'une d'elles.

#### 3 · Qui ? Le classement animé

<img src="assets/gtd-classement.png" alt="Planche Qui : classement des pays en barres horizontales pour 2010, l'Irak en tête avec 1179 attaques, avec les commandes de lecture" width="100%">

Un classement en barres horizontales, recalculé pour chaque année ou fenêtre glissante : la longueur des barres se compare depuis une origine commune, la position verticale donne le rang, et l'animation montre les pays qui entrent, montent ou sortent. On classe des pays, des groupes, des armes ou des cibles, selon la mesure choisie.

- **L'animation pour découvrir, la pause pour vérifier** : à l'arrêt, les valeurs exactes se lisent au bout des barres (en 2010, l'Irak compte 1 179 attaques et le Pakistan 713), et la frise permet de revenir à n'importe quelle date.
- **Un rang n'est pas un volume** : un pays peut sortir du top 10 alors que son nombre d'attaques monte, parce que les autres montent plus vite. L'axe peut aussi se redimensionner d'une année à l'autre ; pour documenter une variation, il faut relever ensemble le rang, la valeur, l'unité et la période.

### Comment c'est construit

- **Un module indépendant par vue.** Chacun ne connaît que le noyau commun (types, état, palette, chargeur de données), et un test automatique interdit à un module d'en importer un autre.
- **Un état partagé minuscule** (un store d'une centaine de lignes, sans bibliothèque) lu et écrit par toutes les vues, et synchronisé avec l'URL.
- **Une palette commune** : une rampe à une teinte, un zéro distinct de l'absence de donnée (les hachures), et des catégories aux couleurs choisies pour rester distinguables par les daltoniens.
- **Plus de 150 tests automatisés** : contrats de données, séries temporelles, géométrie, règles d'architecture.

Nous nous sommes aussi fixé des principes d'accessibilité : jamais la couleur seule (chaque valeur se lit aussi en texte), un globe qui se pilote au clavier (tourner, zoomer, remonter d'un niveau, passer d'un attentat à l'autre), des animations remplacées par des coupes pour qui l'a demandé, un contraste lisible une fois projeté. Faute de test avec de vrais lecteurs, ce sont des intentions de conception, pas des résultats mesurés.

### Les limites, et la suite

- **Pas de test utilisateur** : l'atlas a été présenté à l'enseignant, et nos quatre scénarios de démonstration sont conçus pour être évalués (réussite de la tâche, temps, erreurs de lecture), mais nous ne les avons pas fait passer à de vrais lecteurs.
- **La rampe de chaleur** (du bleu au rouge) s'écarte de la palette à une teinte et du « rouge sang » que nous voulions éviter ; nous l'avons gardée pour sa lecture immédiate, et le point est resté ouvert.
- **Le globe cache la moitié du monde** et ne montre pas deux périodes côte à côte : la comparaison passe par les chiffres et les rangs.
- **Des données qui s'arrêtent en 2017**, et dont la méthode de collecte a changé : une partie des variations vient de la mesure, pas du terrorisme.
- **Une seule base** : le dossier de conception prévoyait de pouvoir charger un autre jeu de données, ce que nous n'avons pas fait.
- **Pas de version en ligne** : l'application tourne en local, après téléchargement du CSV (compte Kaggle requis) et génération des fichiers par un script.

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

## 🔬 Stage de recherche en Chine : localiser un son sous l'eau

`Python` `PyTorch` `ROS 1` `Gazebo` `Traitement du signal` · *SLAM Laboratory, Université du Zhejiang · 16 semaines, du 11 mai au 28 août 2026*

**Apprendre à un robot sous-marin à savoir d'où vient un bruit, pour qu'on puisse un jour lui dire : « retourne là où tu as entendu cette résonance anormale ».**

### Le cadre

Le **SLAM Laboratory** de l'Université du Zhejiang travaille sur la localisation et la cartographie simultanées des robots. L'équipe comptait trois chercheurs principaux, deux étudiants à plein temps sur le projet, dont moi, et des doctorants sur des sujets voisins, avec qui nous échangions régulièrement. Tout se faisait **en anglais**.

Aucun sujet précis ne m'a été imposé. Mon encadrant m'a confié une liste de sept articles de recherche et un document de synthèse, et le soin de **trouver moi-même un problème ouvert**, assez délimité pour aboutir en trois mois. Le suivi se faisait surtout par écrit (rapports d'avancement, courriels), avec des points de supervision ponctuels, car l'encadrant était en déplacement une partie du stage. J'ai donc appris à rendre mon travail lisible sans explication orale et à trancher seul, y compris pour abandonner une piste.

### Le contexte : donner des ordres à un robot sous-marin

Un **drone sous-marin autonome** (AUV) inspecte des pipelines, des structures en mer ou des coques, et ces missions se répètent : on repasse au même endroit pour comparer. L'objectif du domaine est de pouvoir lui parler en langage naturel plutôt que de lui donner des coordonnées. Pour qu'un ordre comme « retourne là où tu as détecté une résonance anormale » soit exécutable, le robot doit avoir construit une carte où chaque chose perçue est **identifiée** (ce que c'est) et **localisée** (où c'est).

Mon point de départ était **AVLMaps** (Huang et al., 2025), un système qui fusionne vision, son et langage dans une même carte 3D qu'on interroge avec des phrases. Chaque modalité produit une carte de chaleur, et le produit des cartes fait ressortir la zone qui satisfait toutes les contraintes à la fois : « va vers la table où tu as entendu un bébé pleurer » combine la carte de « table » et celle de « bébé qui pleure ». Il a été testé dans des appartements, jamais sous l'eau, où tout change : pas de GPS, une communication acoustique limitée à environ 1 kbit/s, une vision dégradée par la turbidité, et un son qui porte très loin (environ 1 500 m/s, avec peu d'atténuation).

### Trouver le sujet

Les premières semaines ont servi à chercher où travailler :

1. **Lire dans le bon ordre.** J'ai classé les articles par dépendance (NeRF, NICE-SLAM, VLMaps, ConceptFusion, LM-Nav, RT-2, UnderwaterVLA) plutôt que par date, avec une lecture en trois passes et une fiche standard pour chacun. Je n'avais jamais lu d'articles de recherche avant ce stage.
2. **Cartographier les manques.** Six lacunes identifiées : scènes dynamiques, incertitude du matching sémantique, reprise après échec, mémoire entre missions, correction interactive, environnements extrêmes.
3. **Vérifier qu'elles étaient encore ouvertes** dans les travaux de 2024 à 2026. Plusieurs étaient déjà en partie traitées.
4. **Reformuler pour un engin totalement immergé**, ce qui a changé toutes les contraintes.

Le déclic est venu de la lecture approfondie d'AVLMaps, dont les auteurs reconnaissent eux-mêmes une limite (section 5.2). Leur **module audio est monaural** : avec un seul micro, aucune direction n'est mesurable, donc le système enregistre la position du *robot* au moment où il entend un son, pas celle de la *source*. Dans une pièce, les murs confinent le son et l'approximation tient. Sous l'eau, une source s'entend à plusieurs dizaines de mètres : l'erreur est par construction égale à la distance robot-source, et le repère posé sur la carte est inutilisable pour naviguer.

Or un AUV porte déjà **plusieurs hydrophones** sur sa coque, pour d'autres usages. En mesurant les écarts de temps d'arrivée d'un même son entre eux, on peut calculer sa position. À ma connaissance, aucun système de navigation sémantique publié n'exploitait ce matériel.

### Le sujet

> Remplacer le module audio monaural d'AVLMaps par une **triangulation acoustique multi-hydrophones**, pour créer dans la carte d'un AUV des repères sonores **ancrés à la position réelle de la source** et interrogeables en langage naturel.

```mermaid
flowchart LR
    H["Signaux de N hydrophones"] --> G["Délais d'arrivée<br>entre chaque paire"]
    G --> P["Position 3D de la source<br>+ zone d'incertitude"]
    H --> C["Modèle audio-texte CLAP<br>« qu'est-ce que c'est ? »"]
    P --> A["Repère dans la carte<br>position + sens"]
    C --> A
    A --> R["Carte de chaleur sonore<br>fusionnée avec la vision"]
    R --> L["Ordre en langage naturel<br>interprété par un LLM"]
```

| Bloc | Question | Ce que j'ai fait |
|---|---|---|
| **1 · Localiser** | D'où vient le son ? | triangulation par délais d'arrivée, avec une mesure de confiance |
| **2 · Identifier** | Qu'est-ce que c'est ? | adaptation d'un modèle audio-texte aux bruits de navires |
| **3 · Intégrer** | Comment l'insérer dans AVLMaps ? | une classe de remplacement, puis une démonstration en simulation robotique |

### Bloc 1 : localiser la source

Un son n'atteint pas tous les hydrophones au même instant. Pour chaque paire, l'écart de temps restreint la source à une surface dans l'espace ; avec 4 hydrophones, 6 paires donnent **6 contraintes pour 3 inconnues** (x, y, z), ce qui permet de résoudre au sens des moindres carrés, plus robuste au bruit qu'une mesure isolée.

- **Les écarts de temps** sont estimés par corrélation croisée généralisée (GCC-PHAT), puis affinés par interpolation pour descendre sous la durée d'un échantillon (à 96 kHz, un échantillon représente déjà 1,6 cm).
- **La position** est obtenue par une résolution itérative (Gauss-Newton), avec des garde-fous contre la divergence et plusieurs points de départ.
- **La confiance** est calculée avec la borne de Cramér-Rao : le résultat est une position *et* un ellipsoïde d'incertitude à 95 %, parce qu'un repère mal localisé doit peser moins dans une décision de navigation.
- **Le banc d'essai** a lui aussi demandé de la rigueur : décaler les signaux d'un nombre entier d'échantillons introduit une erreur de l'ordre de ce que je cherchais à mesurer. J'ai appliqué les retards dans le domaine fréquentiel, pour que le banc ne mesure pas ses propres défauts.

<img src="assets/zhejiang-precision.png" alt="Courbe de l'erreur de localisation en fonction du bruit : de 1 à 3 cm entre 30 et 5 dB, 5 cm à 0 dB, 11 cm à moins 5 dB" width="100%">

De 30 à 5 dB de rapport signal sur bruit, l'erreur médiane reste **entre 1 et 3 cm**, sans tendance nette : la précision y est limitée par la méthode, pas par le bruit. Elle ne se dégrade qu'en dessous. À titre de comparaison, l'approche remplacée se trompe de la distance entre le robot et la source, soit potentiellement des dizaines de mètres.

**La géométrie du réseau compte.** J'ai comparé quatre dispositions de capteurs :

| Disposition | Erreur |
|---|---|
| Quatre capteurs alignés | 80 cm : un alignement ne permet pas de distinguer deux positions symétriques autour de son axe |
| Rectangle de 4 capteurs | 2,0 cm |
| Croix de 4 capteurs | 5,0 cm |
| Croix en 3D de 6 capteurs | 1,7 cm |

Recommandation pour l'instrumentation : une disposition **non coplanaire**, même avec un faible décalage vertical, et jamais alignée. Ces cas dégénérés m'ont d'abord semblé être des bugs : un calcul qui plante sur une matrice singulière était en fait la bonne réponse mathématique.

### Le moment clé : séparer « où » et « quoi »

En balayant la robustesse selon le bruit et le type de signal, j'ai obtenu des erreurs énormes sur les signaux de bruit de moteur, **à tous les niveaux de bruit, même les plus favorables**. C'était l'indice décisif : une erreur due au bruit diminue quand le bruit diminue, celle-ci ne bougeait pas, donc la cause était ailleurs.

J'ai alors testé chaque maillon avec une entrée idéale. En donnant au solveur les écarts de temps exacts, il convergeait parfaitement : il n'était pas en cause. Il y avait en réalité **deux causes** :

- **Un vrai bug** : la recherche du pic de corrélation était bornée par la durée du signal au lieu de la géométrie du réseau, ce qui laissait l'algorithme choisir des délais physiquement impossibles.
- **Une limite physique** : la précision de GCC-PHAT est bornée par la **bande passante du signal**. Un bruit de moteur est presque périodique : la corrélation présente plusieurs pics équivalents, et rien ne permet de savoir lequel correspond au vrai retard. C'est comme faire coïncider deux rubans : un ruban à marques régulières colle aussi bien décalé de 10, 20 ou 30 cm, alors qu'un ruban aux motifs irréguliers ne coïncide qu'à une seule position.

La solution est **architecturale** : un navire n'émet pas que ses harmoniques de moteur, il rayonne aussi un bruit large bande d'écoulement et de cavitation. Le pipeline utilise donc la **composante large bande pour localiser** (le « où ») et la **signature complète pour identifier** (le « quoi »).

| Même événement, même réseau, même bruit | Erreur de position |
|---|---|
| Corrélation sur la signature du moteur (tonale) | 3 mètres |
| Corrélation sur la composante large bande | 0,7 cm |

Soit un facteur d'environ 400, uniquement dû à la nature spectrale du signal utilisé. Une limite que j'ai gardée en vue : ma composante large bande est un signal synthétique, et je n'ai pas pu vérifier sur de vrais enregistrements qu'un vrai bruit de cavitation se comporte de la même façon.

### Bloc 2 : identifier la source

**CLAP** est un modèle qui place sons et descriptions textuelles dans un même espace : on peut interroger des enregistrements avec une phrase libre, sans liste de classes prédéfinie, ce qui est exactement ce qu'AVLMaps exige. Mais il n'a pas été entraîné sur des bruits de navires.

**Trouver des données a pris une part réelle du stage.** J'ai exploré quatre pistes, dont trois impasses : une demande aux auteurs de ShipsEar restée sans réponse pendant des semaines, un téléchargement de 30 Go de la base Oceanship bloqué par les quotas, et une reconstruction à partir des hydrophones d'Ocean Networks Canada croisés avec le trafic maritime (AIS), qui fonctionnait mais n'a trouvé aucun cas où les deux sources étaient actives en même temps. Je me suis rabattu sur **DeepShip** : 63 enregistrements exploitables de quatre types de navires, découpés en **1 108 extraits de 10 secondes**.

Le modèle de base fait **23,5 %** de réussite pour 25 % au hasard. Une projection de ses représentations montrait pourtant que les classes y formaient déjà des groupes distincts : le modèle *entendait* la différence, ce qui manquait était l'**alignement** entre le son et le texte, un problème bien moins coûteux à corriger que d'apprendre à représenter ces sons. Je l'ai adapté par apprentissage contrastif, en dégelant d'abord les seules couches de projection (1,3 million de paramètres sur 153), puis quatre blocs de l'encodeur.

| Modèle | Réussite moyenne sur 4 classes |
|---|---|
| CLAP d'origine | 23,5 % |
| Après adaptation | 54,1 % |

**Après le rapport, une découverte.** Le rapport rendu le 16 août, il restait deux semaines pour comprendre pourquoi la classification plafonnait. En mesurant les spectres, j'ai trouvé que les fréquences qui distinguent les navires se situent entre 10 et 40 Hz, alors que le préprocesseur de CLAP écarte tout ce qui est sous 50 Hz : l'information utile disparaissait avant d'atteindre le modèle. Abaisser la borne n'a rien changé (57,1 % contre 57,0 %), parce que l'échelle de fréquences du modèle, conçue pour l'oreille humaine, écrase toute cette bande dans un seul filtre. J'ai donc **transposé les signaux d'un facteur 8** (comme en accélérant un enregistrement) pour amener l'information dans une zone que le modèle sait lire.

Les premiers résultats (jusqu'à 79 %) mesuraient surtout de la mémorisation, car les extraits se recouvrent et plusieurs viennent du même navire. J'ai refait l'évaluation en **écartant des enregistrements entiers**, donc des navires jamais entendus :

| Sur des navires jamais entendus | Avant adaptation | Après adaptation |
|---|---|---|
| Sans transposition | 23,9 % | **20,8 %** (en dessous du hasard) |
| Avec transposition ×8 | 26,8 % | **50,0 %** |

Sans la correction, l'adaptation *abîme* le modèle : il apprend du bruit propre aux navires d'entraînement, qui ne se transfère pas. L'écart de 29 points entre les deux configurations vaut environ dix fois la variance d'un essai à l'autre (de l'ordre de 3 points). Le corpus est petit, quatre enregistrements pour la classe des remorqueurs, donc c'est le résultat global qui tient, pas le détail par classe.

### Bloc 3 : intégrer et faire tourner

Avant d'écrire du code, j'ai lu celui d'AVLMaps. La classe qui gère le son n'expose qu'**une seule méthode** réellement utilisée par le reste du système. Au lieu de modifier l'existant, j'ai écrit une classe qui respecte ce contrat et qui remplace l'ancienne **en changeant une seule ligne** : le raisonnement multimodal, le planificateur et la navigation fonctionnent alors sans modification.

Un détail de conception dont je suis satisfait : au lieu d'un point unique, la classe donne à la carte un **nuage de points tirés selon l'incertitude calculée**. Une source mal localisée produit alors une tache large et peu marquée, une source bien localisée une tache nette : la confiance se propage toute seule, sans paramètre ajouté.

Pour le montrer, j'ai monté une **démonstration en simulation robotique** (ROS 1, Gazebo, le véhicule RexROV) : à chaque mise à jour de position du robot en mouvement, le pipeline simule l'arrivée d'une source virtuelle sur chaque hydrophone, la localise, la classe, et publie un repère dont la taille et la couleur indiquent la confiance. Il tourne **de bout en bout et en temps réel**. L'erreur y reste de 6 mètres environ, parce que j'avais placé la source dans une configuration volontairement défavorable, à 90 m de profondeur ; la démonstration valide le fonctionnement de la chaîne, pas la précision.

### Les limites, et la suite

Tout ce travail est resté **en simulation**.

- **Aucune validation sur de vrais enregistrements d'hydrophones** : je n'avais ni données réelles ni matériel à disposition. J'ai écrit un chargeur pour des enregistrements réels, mais je ne l'ai testé que sur des signaux synthétiques.
- **La propagation du son est calculée, pas simulée** : réflexions, trajets multiples et courbure des rayons ne sont pas modélisés.
- **L'intégration n'a jamais tourné sur une vraie carte AVLMaps** : elle demande les scènes Matterport3D, soit 150 Go et un accord de licence. J'ai choisi d'abandonner cette voie plutôt que d'y perdre mon temps, et de valider dans un environnement sous-marin plus proche du cas visé.
- **Pas de comparaison** avec la méthode de référence, et la seconde phase prévue (remplacer le module visuel par un modèle adapté aux récifs) n'a pas été commencée.
- **Un corpus réduit** (63 enregistrements), et une confusion persistante entre cargos et pétroliers.

La suite logique : valider sur de vrais enregistrements, simuler la propagation avec un greffon Gazebo dédié, rejouer l'adaptation sur ShipsEar, dont l'accès m'a finalement été accordé en toute fin de stage, trop tard pour l'exploiter. J'ai ensuite rassemblé le code, les notebooks et un rapport technique en anglais dans un paquet reproductible.

### Ce que j'en retiens

- **Lire pour trouver une lacune**, pas seulement pour comprendre : c'est plus dur, et il faut aussi vérifier que personne ne l'a comblée depuis.
- **Diagnostiquer avant de corriger.** Un même symptôme, une erreur trop grande, pouvait venir d'un bug, d'un banc d'essai qui mesure mal, ou d'une limite physique. Tester chaque maillon avec une entrée connue prend du temps sur le moment, mais évite de régler des paramètres sans comprendre ce qu'on corrige.
- **Dire ce qu'on n'a pas vérifié.** Chaque résultat de cette page est accompagné de ses conditions, parce que c'est ainsi qu'on lit un travail de recherche.

### Autres expériences

- **Projet de recherche avec l'Inria** · *en cours*
  Outil d'analyse pour une étude sur les émotions en réalité virtuelle : rejouer la session d'une personne et synchroniser sur une même frise son regard, ses expressions, son rythme cardiaque, son activité électrodermale et les événements de la scène.
- **Thales Alenia Space, Cannes** · *juillet 2023* · stage : banc de test solaire.
- **McDonald's** · *2024 – 2025* · employé polyvalent, travail en équipe.

<p align="right"><a href="#user-content-sommaire">↑ Retour au sommaire</a></p>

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

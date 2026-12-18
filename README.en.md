# Axel Dudon

### HCI · Web and mobile apps · Virtual and augmented reality · Accessibility

🇫🇷 [Version française](https://github.com/AxelDudon)

Fifth-year engineering student at Polytech Nice Sophia (HCI major). I design and build **websites, mobile apps**, virtual reality experiences and games. Some of these projects are designed first and foremost for people with disabilities.

**🔎 I am looking for a 6-month end-of-studies internship starting in March 2027**, in web and mobile apps, XR, interaction design and accessibility.

📫 [axel.dudon2@gmail.com](mailto:axel.dudon2@gmail.com)

<a name="sommaire"></a><br><br>

---

## 🧭 Contents

**Click a project to jump straight to its description.** Screenshots of the data visualisation project show its interface in French.

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="#user-content-evryone"><img src="assets/vignettes/evryone.jpg" alt="eVRyone can play!"></a><br>
      <a href="#user-content-evryone"><b>eVRyone can play!</b></a><br>
      <sub>♿ Play with or without sight</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="#user-content-khet"><img src="assets/vignettes/khet.jpg" alt="Khet Online"></a><br>
      <a href="#user-content-khet"><b>Khet Online</b></a><br>
      <sub>💻 Online game, web and mobile</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="#user-content-cantec"><img src="assets/vignettes/cantec.jpg" alt="Cantec"></a><br>
      <a href="#user-content-cantec"><b>Cantec</b></a><br>
      <sub>🎵 Multi-user musical touch table</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top">
      <a href="#user-content-alchemy"><img src="assets/vignettes/alchemy.jpg" alt="Alchemy Lab"></a><br>
      <a href="#user-content-alchemy"><b>Alchemy Lab</b></a><br>
      <sub>🥽 Chemistry in virtual reality</sub>
    </td>
    <td align="center" valign="top">
      <a href="#user-content-football"><img src="assets/vignettes/football.jpg" alt="Football video analysis"></a><br>
      <a href="#user-content-football"><b>Match analysis</b></a><br>
      <sub>👁️ Computer vision</sub>
    </td>
    <td align="center" valign="top">
      <a href="#user-content-dataviz"><img src="assets/vignettes/gtd.jpg" alt="Data visualisation"></a><br>
      <a href="#user-content-dataviz"><b>Data visualisation</b></a><br>
      <sub>📊 Interactive atlas in D3.js</sub>
    </td>
  </tr>
</table>

**Also:** [🏔️ Avalanche beacon](#user-content-dva) · [🔬 Research internship in China and other experience](#user-content-recherche) · [🛠️ Skills](#user-content-competences) · [🌍 International](#user-content-international) · [🎨 Art](#user-content-art) · [🎓 Education](#user-content-formation)

<a name="evryone"></a><br><br>

---

## ♿ eVRyone can play!

`Unity` `C#` `ARCore` `Android` · *team of 3 · one two-month term, October to November 2026*

**A maze game you can play with or without sight, on an ordinary phone.**

### Why this project

My cousin is visually impaired, so making a game accessible matters a lot to me. The multimodal interaction course asked for an augmented or virtual reality game accessible to different kinds of players. We chose the **phone**, because almost everyone has one: an accessible game must first be easy to get hold of.

### One maze, two ways to perceive it

<table>
  <tr>
    <td width="33%"><img src="assets/evryone-accueil.jpg" alt="Home screen: a See and play button, and the instruction 'Double tap anywhere to play by ear'"></td>
    <td width="33%"><img src="assets/evryone-ar.jpg" alt="The stone maze placed on a real table in augmented reality, visible only around the path travelled"></td>
    <td width="33%"><img src="assets/evryone-audio-controle.jpg" alt="Map of the maze played by ear, shown on a black background by the development build"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Home</b>: a button to see, a double tap anywhere to play by ear</sub></td>
    <td align="center"><sub><b>With sight</b>: the maze rises from the table and is revealed around the ball</sub></td>
    <td align="center"><sub><b>Without sight</b>: the player only gets a black screen; this map is a control view for development</sub></td>
  </tr>
</table>

- **With sight**, you scan your table and a stone maze rises out of it, in an ancient-temple mood. Walls only appear around the ball. You guide it with a finger, a joystick, the keyboard or a gamepad.
- **Without sight**, you put on headphones and run through the same maze **by sound and vibration alone**, using a touch joystick, by tilting the phone, or with the keyboard or a gamepad.

Menus are spoken and navigated with screen-reader gestures. A voice tutorial first checks the headphones, then teaches the sounds one by one in a mini-maze.

### Finding your way by ear

At each junction the ball stops and a **"knock"**, the sound of a knuckle on wood, announces every new open path.

| What you hear | What it means |
|---|---|
| a knock in the left or right ear | you can go left, or right |
| a higher knock in both ears | you can go up |
| a low, long, dull knock | you can go down |
| nothing on that side | it's a wall |
| a dull thud and a vibration | you hit a wall |
| "Dead end. Turn around." | dead end, turn back |
| a hum | the direction towards the exit: louder, higher and faster as you get close (easy and medium levels) |

At any moment a two-finger tap asks **"Where am I?"**: the game tells you the open paths and the distance left.

### Three levels, alone or in pairs

| Level | Maze | Aids |
|---|---|---|
| Easy | 6 × 6 cells | guide sound along the path, visible exit, visited cells marked |
| Medium | 8 × 8 cells | guide sound, exit visible only when close, visited cells marked |
| Hard | 10 × 10 cells | no aids |

Two phones on the same Wi-Fi can **race**: same maze, same speed, same start, whether players use sight or sound.

### What the tests taught us

My cousin found his way around the menus, which he found very clear, and **finished the levels without help**. Above all he gave us valuable advice:

- **say what each footstep sound marks**: the middle of a cell, or the passage to the next one;
- **explain each sound and how it changes**: near the exit, the sound comes from the path leading to it, not necessarily from where it is;
- **respect sound conventions**: we signalled the way down with a dissonant sound, but dissonance suggests a prohibition, especially for blind and visually impaired people.

We also had to accept a limit: **closing your eyes is not enough to test**. Audio mode was easier for me because, having always seen, I have a well-anchored mental picture of space. It can be very different for someone blind from birth or for a long time.

We also let people try the game during our defence. Even in a race, where both balls move at the same speed, playing by ear is still harder: on medium, it takes about **1 minute, against 45 seconds with sight**. That is the gap left to close.

<p align="right"><a href="#user-content-sommaire">↑ Back to contents</a></p>

<a name="khet"></a><br><br>

---

## 💻 Khet Online

`JavaScript` `Node.js` `Socket.io` `MongoDB` `Docker` `AWS` `Capacitor` · *team of 3 · January to April 2026*

**A laser strategy game, built end to end and put online on an AWS server where anyone could play.**

### The project

Our teachers invented a game inspired by chess; our job was to turn it into a **complete application**: playable on the internet by anyone, with a profile page, a game page, quests, and enough hooks to make players want to stay. To give the universe more depth, we turned it into a **"communism versus capitalism"** showdown.

<img src="assets/khet-partie.jpg" alt="A game of Khet on desktop: board, selected piece with its possible moves" width="100%">

**The rules in brief.** On each turn you move, rotate or place a piece, then your Sphinx fires a laser. The laser bounces off mirrors, stops on shields and destroys any piece hit on a vulnerable side. The first player to reach the opponent's Pharaoh wins.

### The online game

- **Matchmaking** and real-time games, with four time controls: unlimited, 1, 3 or 10 minutes.
- **The server is authoritative**: every move is sent to it, it applies the rules and sends the new board state back to both players.
- **ELO ranking**, global leaderboard and game history.
- **Social life**: friends, blocking, challenges, global, private and in-game chat, with a banned-word filter and notifications.

### The architecture

The server is split into **five services**. Only the gateway is exposed to the internet; the others talk over an internal Docker network.

```mermaid
flowchart LR
    C["Browser<br>or Android app"] -- "HTTPS and WebSocket" --> G["Gateway"]
    G --> A["Authentication"]
    G --> J["Game<br>rules, matches, AI"]
    G --> S["Social<br>friends, chats, quests"]
    G --> F["Files<br>interface"]
    A --> DB[("MongoDB")]
    J --> DB
    S --> DB
```

- **Real time with Socket.io** for moves, matchmaking and messaging; HTTP for one-off actions.
- **Protected accounts**: passwords hashed with scrypt, JWT session tokens in cookies the page's code cannot read, a limit on login attempts.
- **Services separated by lifespan**: a game lasts a few minutes, a friendship stays; the game and social parts evolve and scale independently.

### Making players want to come back

**Quests** (games, wins, strategy, combat, social life) earn experience, which raises your level and serves as currency, the "khetons", to buy ways to **customise your game** in the shop.

### Playing against the computer

Three levels, from random moves to a *minimax* search with alpha-beta pruning, limited by thinking time. Every group had its AI fight for **two weeks in a shared arena**: among about 25, ours finished **in the top ten**.

### On a phone

The Android app brings the game over with an interface redesigned for mobile, in the style of a Cold War propaganda poster. Two people can play on a single phone: the opponent's banner is flipped so they can read it facing you.

<p align="center">
  <img src="assets/khet-mobile-accueil.jpg" alt="Mobile version: home screen of the two-player mode, player profile and navigation bar" width="30%">
  <img src="assets/khet-mobile-cadence.jpg" alt="Mobile version: choosing the time control in a panel at the bottom of the screen" width="30%">
  <img src="assets/khet-mobile.jpg" alt="Mobile version: two-player game, the opponent's banner is flipped towards them" width="30%">
</p>

<p align="right"><a href="#user-content-sommaire">↑ Back to contents</a></p>

<a name="cantec"></a><br><br>

---

## 🎵 Cantec

`TypeScript` `Node.js` `WebSocket` `Vite` · *2026 · team of 4 · run over two two-month terms*

**Making music together around a table without knowing how to play an instrument, then spreading the experience across several devices to turn it into a teaching tool.**

| | First term | Second term |
|---|---|---|
| **Period** | October – early November 2026 | mid-November – December 2026 |
| **Topic** | a table with **tangible objects** | an interface **distributed across several devices** |
| **Simulation** | Wizard of Oz for the objects | none: everything really works |

### The approach: like a young company launching a product

Before developing, we carried out a **state of the art** of existing touch and tangible tables and the interactions they offer. We reasoned like a start-up: which table to pick, which computer to run it, which market to address, and does the product need to be modular?

The target audience: **museums and music festivals**. A novice should learn in moments, quickly get something that sounds good and recognise in what they hear the idea they had in mind, as faithfully and simply as possible. Hence two rules: **a single tempo** for the whole table and **a single scale** (pentatonic). Whatever you play stays in time and free of wrong notes.

### First term: tangible objects on the table

The brief required **tangible objects** and interactions that **can only be done with several people**, original, coherent and really functional. Our objects: pieces representing percussion instruments, and a piece you turn to set the tempo.

- **Rhythm loop**: one player draws a line with two fingers, a second places a piece in the middle. The circle appears with that piece's sound.
- **Live drums**: outside the circles, the same pieces are struck like drums.
- **Strings**: two players each put down a hand, then spread them apart. Each holds the zone with one hand and strums with the other.
- **Winds**: same gesture, wiggling the fingers. Notes are held and the loop becomes a curve you can reshape.
- **Erase**: the two hands move together. Nobody destroys the group's work alone.

<img src="assets/cantec-gestes.jpg" alt="Mock-ups of the four interactions: rhythm loop, live drums, strings zone and winds zone" width="100%">

We wrote the **multi-hand gesture recognition** from the screen's touch points. Our screen did not detect objects, however: they were simulated with the **Wizard of Oz** method, one of us reproducing the player's gesture from an iPad.

### Second term: distributing the interface

We started again from that base with a new brief: **split the interface across several devices**, with no Wizard of Oz. The objects gave way to controls drawn on the table (a wheel to choose a loop's sound and rhythm, a tempo button), and three devices joined it, connected over Wi-Fi to a local server, with no internet.

<img src="assets/cantec-table.jpg" alt="The Cantec table: four circular rhythm loops, two melodic zones and the tempo button in the centre" width="100%">

| Device | Territory | What you do there |
|---|---|---|
| **Touch table** | group | build the music together: loops, strings, winds, tempo |
| **Phones** (up to 12, no sign-up) | personal | play percussion or effects, like on a mixing desk |
| **Tablet** | private, reserved for the supervisor | the control tower: master and per-track volume, tempo, locks, ready-made pieces, lessons |
| **Big screen** | group, read-only | show the audience or class what is being played, in a form readable from afar |

<p align="center">
  <img src="assets/cantec-telephone.jpg" alt="A player's phone: six coloured percussion pads" width="27%">
  <img src="assets/cantec-regie.jpg" alt="Supervision tablet: start, freeze the table, tempo, volume and list of loops" width="68%">
</p>

Each task sits on the device where it makes sense, in three forms of distribution:
- **Migration**: you scan the table's QR code and the activity carries on on your phone.
- **Duplication**: the tempo can be set with the table's button or the tablet's slider.
- **Complementarity**: you tap on the phone, and the table sounds.

All of it has to work in a real room: a device that loses Wi-Fi reconnects by itself and picks up the current state.

### Lesson mode

Based on feedback from our teachers, we added a framework for teaching.

| What they asked for | Our answer |
|---|---|
| A restricted mode | each step opens only what serves the concept; the rest is closed, and the table explains why |
| Justify the split between devices | a reason for every task |
| Not the same interaction on every phone | one **role** per phone: bass drum, snare, hi-hat or effect |
| Guide the struggling student, free the advanced one | three levels, **guided, supported, free**, changeable at any time |

Two lessons are ready: **pulse and off-beat** (drums, 20 minutes) and **question and answer, low and high** (strings and winds, 25 minutes).

<img src="assets/cantec-lecon.jpg" alt="One lesson step on the four devices: table, big screen, teacher's tablet and a student's phone" width="100%">

### Scenario: a lesson on pulse

A class, a table, a few phones, the big screen facing the students. The teacher moves around with a tablet.

1. **Get in.** They start the lesson. A single QR code appears on the table; students scan it, give their first name, and it assigns the roles.
2. **Listen.** Everything is frozen except listening: the class claps along with the bass drum, and the phones ask how many beats it plays per bar.
3. **Take over the pulse.** They mute the bass drum from the tablet; a student replaces it on their phone. The big screen shows where their hits land, with no score or name.
4. **Build.** At the table, students create the off-beat loop together, guided by steps shown in transparency.
5. **Play together.** Bass drum, snare and hi-hat go back to the students. Anyone who drops out is switched to "guided": a single pad lights up, without the class knowing.
6. **Explore and conclude.** A student filters the hi-hat, the class says whether the sound gets darker or brighter, then comes the concert and the review.

The second lesson follows the same pattern with melody: the teacher sets the tempo and an accompaniment, some students record a question on strings, others answer on winds, then we go up an octave and add an echo from a phone.

```mermaid
flowchart LR
    Tb["Tablet<br/>the teacher leads"] <--> S["Local server<br/>no internet"]
    T["Touch table<br/>we build together"] <--> S
    P["Phones<br/>one part per student"] <--> S
    S --> E["Big screen<br/>the class's board"]
```

### How we worked

One branch and one merge request per task (over 180 merged across the two terms), automated tests and continuous integration.

### Tests, and what's next

We had classmates with no musical expertise try Cantec. They are not the target users, but their trials led us to make the application easier to understand and pick up. It still needs to be tried by **musicians and music teachers**, tested with many phones at once, have its big-screen view improved and, perhaps, gain more instruments.

<p align="right"><a href="#user-content-sommaire">↑ Back to contents</a></p>

<a name="alchemy"></a><br><br>

---

## 🥽 Alchemy Lab

`Unity` `C#` `Meta Quest 3` `hand tracking` `voice recognition` · *team of 3 · one two-month term, November 2026 to January 2027 · **ongoing project***

**Doing your year-9 chemistry practicals in a wizard's laboratory, in virtual reality and bare-handed.**

You put on the headset and find yourself in a wizard's laboratory, full of ingredients. Behind the setting, it is the French year-9 physics-chemistry curriculum that we transposed into it. Our aim is educational:

- **handle things like a real practical**, with gestures as close as possible to those real equipment would require;
- **learn the right reflexes** around dangerous products and equipment, without taking any risk;
- **be able to practise anywhere**, without access to a science lab;
- **see what happens at the scale of molecules**, and act on it.

Everything happens standing in place, within arm's reach: an accessibility choice.

### The principle: from gesture to molecule

A **grimoire** gives the mission. You carry it out on the workbench (the *macro* world), then **dive into the solution** by pinching with both hands and spreading them apart. You find yourself among the molecules (the *micro* world): what you build there changes what you observe when you come back up into the lab.

```mermaid
flowchart LR
  G["📖 Grimoire<br>the mission"] --> M["⚗️ Macro<br>we handle things"]
  M -- "we dive in" --> m["⚛️ Micro<br>we work on molecules"]
  m -- "we come back up" --> R["✨ Macro<br>the result is visible"]
  R --> B["📝 Report<br>score and mistakes"]
```

For example: you pour hydrogen peroxide, add crushed yeast, then dive in. You cut the molecules and reassemble them into water and oxygen, with the same atoms. Back in the lab, the oxygen formed relights the glowing splint.

### In the lab: real practical gestures

| To… | You… |
|---|---|
| take a product | hold your palm out to the shelf, then close your hand |
| pour | tilt the bottle: the more you tilt, the more flows |
| grind a solid | make small circles with your fist above the mortar |
| stir | draw circles with your fingertip above the flask |
| adjust the flame | turn your hand like a big knob |

<table>
  <tr>
    <td width="50%"><img src="assets/alchemy-broyage.jpg" alt="A hand grinds yeast in a mortar, progress at 50%"></td>
    <td width="50%"><img src="assets/alchemy-verser.jpg" alt="A hand pours hydrogen peroxide into a flask"></td>
  </tr>
  <tr>
    <td align="center"><sub>Grinding</sub></td>
    <td align="center"><sub>Pouring</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="assets/alchemy-chauffer.gif" width="480" alt="The burner is lit and the flask placed on it: the temperature rises to boiling"></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><sub>Lighting the burner and heating to boiling</sub></td>
  </tr>
</table>

### Under the microscope: molecules in your hands

Atoms are grabbed by pinching. You make one appear by holding out your palm and saying its name ("hydrogen", "oxygen", "carbon"), you assemble them, and you cut a bond with **scissors** that resist like real ones. The chemistry is checked by the code: each atom accepts only the right number of bonds, and a counter shows that **nothing is created and nothing disappears**.

<table>
  <tr>
    <td width="50%"><img src="assets/alchemy-couper.gif" alt="Scissors cut the bond of a hydrogen peroxide molecule"></td>
    <td width="50%"><img src="assets/alchemy-molecules.jpg" alt="Water molecules around the workbench, with the objective displayed and the tools"></td>
  </tr>
  <tr>
    <td align="center"><sub>Cutting a bond</sub></td>
    <td align="center"><sub>Steam is still water</sub></td>
  </tr>
</table>

### The practicals

| Practical | What you do | Curriculum concept | Status |
|---|---|---|---|
| Water, a molecule | fill a flask from the barrel, then build H₂O | atoms and molecules | ✅ playable |
| Steam is still water | crush ice, heat, observe the steam up close | changes of state | ✅ playable |
| Hydrogen peroxide relights the ember | produce oxygen and test it with a splint | chemical transformation | ✅ playable |
| Marsh gas | burn methane without making soot | combustion, conservation of atoms | ✅ playable |
| The unlabelled bottle | identify two liquids | density, mixtures | 🔜 coming |
| Acid against base | neutralise an acid | ions and pH | 🔜 coming |

### Safety, score and report

Each practical is scored out of 100. **A dangerous or botched action costs 10 points**: overflowing a flask, letting it heat to boiling, stirring so fast it splashes, throwing in an uncrushed solid… At the end, the **report** recalls the concept to remember and describes each mistake made, so you know what to fix on the next try.

### The trials, and what's next

We had several friends try the game: the finished practicals can be played **from start to finish**. These trials also showed that, especially in the lab, **not all gestures are intuitive**. We will rework them, or add hints in the grimoire and on the objects themselves.

The project is still going. On the programme: a **much more polished and animated grimoire**, the two remaining practicals, then a year-10 path that is already designed.

<p align="right"><a href="#user-content-sommaire">↑ Back to contents</a></p>

<a name="football"></a><br><br>

---

## ⚽ Football match video analysis

`Python` `YOLOv8` `ByteTrack` `K-means` `OpenCV` · *University of Granada (Erasmus) · team of 4 · defended in January 2026*

**From a plain TV broadcast, find where each player is on the pitch, which team they play for and who has the ball.**

### The starting point

Football is increasingly analysed with data: professional clubs use services like SkillCorner, amateur teams use cameras like Veo. Several of us being football fans, we wanted to understand **what can be drawn from the broadcast image alone**, with no sensors or dedicated camera. The report and defence were in Spanish.

<img src="assets/football-suivi.gif" alt="Animation: players are boxed by team and tracked, while their positions move on a top-down view of the pitch" width="100%">

### From the TV image to the pitch seen from above

```mermaid
flowchart LR
    V["TV video"] --> D["Detect"] --> T["Track"]
    T --> B["Ball and possession"]
    T --> E["Teams"]
    E --> M["Top-down view<br>of the pitch"]
    B --> M
```

| Step | The difficulty | Our answer |
|---|---|---|
| **Detect** players, goalkeepers, referees and ball | small, numerous silhouettes | YOLOv8m, trained on 663 annotated images of Bundesliga matches |
| **Track** each one from frame to frame | players cross paths and hide each other | ByteTrack, which also uses low-confidence detections instead of discarding them |
| **Find the ball** | tiny, fast, blurred, often hidden | a Kalman filter that reconstructs its trajectory when it disappears |
| **Recognise teams** | nothing but the shirt tells two teammates apart | torso colour, grass removed, then K-means (two teams and the referee) |
| **Estimate possession** | during a pass the ball brushes past opponents | the nearest player wins, with a distance adapted to the zoom; a fast ball stays with the last carrier |
| **Place on the pitch** | the camera sees the pitch in perspective | detection of 32 pitch landmarks (pre-trained Roboflow model), then a homography with OpenCV |

### Choosing the detector from measurements

| Detector compared | Accuracy (mAP@50) | Frames per second |
|---|---|---|
| **YOLOv8m** (chosen) | **0.82** | 29 |
| Faster R-CNN | 0.75 | 8 |
| SSD | 0.27 | 56 |

- At **29 frames per second**, detection keeps up with the pace of a broadcast (25).
- Among the YOLOv8 sizes, the two smallest stay below 0.80; the two largest gain almost nothing for a much heavier model. Hence the medium size.
- On a much more powerful graphics card, Faster R-CNN almost catches up with YOLO in speed: the bottleneck then shifts from the graphics card to the processor.

### Limits, and what's next

- When the **camera** moves or zooms strongly, the top-down view loses accuracy or even empties: we do not estimate its motion.
- The projection assumes everything is on the ground: a **ball in the air** is badly placed.
- On **low-resolution** video, distant elements can escape detection.

Next steps: read shirt numbers to name the players, then compute heat maps, speeds and distances covered.

<p align="right"><a href="#user-content-sommaire">↑ Back to contents</a></p>

<a name="dataviz"></a><br><br>

---

## 📊 Data visualisation: the Terrorism Atlas

`TypeScript` `D3.js` `Python` `Vite` · *Polytech Nice Sophia, information visualisation course · October – November 2026 · team of 4* · [see the code](https://github.com/raph0603/data-visu-GTD)

**Making a database of 181,691 attacks, from 1970 to 2017, explorable, so that a visitor who has never seen the tool comes away with an accurate figure and a specific attack, with no manual.**

*The interface is in French; the screenshots below show it as it is.*

<img src="assets/gtd-zoom.gif" alt="Animation: the globe as a heat map, a click on Iraq colours the map by organisation, then a zoom brings up one symbol per attack" width="100%">

### The project

The course asked us to choose a multivariate dataset, get it validated by the supervisors, then build with D3 an interactive visualisation with two reading levels, **overview then detail**, with a report, the code and an executable demo. We chose the **Global Terrorism Database**, an open database from the START consortium (University of Maryland) that records attacks around the world from press sources.

Each student designed one visualisation technique (map, incident atlas, flow, ranking), then the views were merged into a single application: the incident atlas ended up absorbed by the map, whose zoom goes down to the individual attack. The three boards share the same period, measure, countries and filters, so you can change representation without losing your question.

| Target profile | What they look for |
|---|---|
| **Data journalists** | a trend, a figure to check, an incident to cite, fast |
| **Students and researchers** | compare periods and modes of operation, cross filters |
| **NGO analysts** | the most affected areas and targets, a summary |
| **Curious public** | understand the overall distribution, with no prior training |

The subject is deaths: the tool informs, it does not stage. We aimed for the look of a **serious press infographic**, with a white background, one type family and colour reserved for data, and we ruled out the "surveillance screen" with pulsing red dots.

### From raw data to screen

The database has 181,691 rows over 135 columns, with 205 countries and 3,537 named groups. It also has its pitfalls, which the tool makes visible instead of hiding:

| Worth knowing | How the atlas handles it |
|---|---|
| **1993 is missing** (data lost by the producers) | the year is hatched, never interpolated |
| The number of deaths is known for **94.3%** of incidents | an unknown toll is never counted as zero, and averages only cover known tolls |
| The perpetrator is **unknown in 45.6%** of cases | "unknown perpetrator" remains a category in its own right |
| **2.5%** of incidents have no coordinates | they count in a country's totals, but cannot be placed on the globe |
| The collection method changed in **1998 and again in 2012** | flagged from the home page, so a break in method is not read as a wave of violence |

```mermaid
flowchart LR
    A["GTD CSV<br>181,691 rows"] --> B["Python preparation<br>useful columns, countries → ISO codes,<br>null ≠ unknown"]
    B --> C["Aggregated JSON files<br>validated on load"]
    C --> D["Shared state<br>period, measure, countries, filters<br>written in the URL"]
    D --> E["Where?<br>globe"]
    D --> F["How?<br>flow"]
    D --> G["Who?<br>ranking"]
```

- **A Python script reads about twenty columns out of 135**, matches country names (including the USSR, the two Germanys and Yugoslavia) to the ISO codes of the base map and produces aggregated JSON files in about ten seconds. It is checked by tests on the real CSV, and an impossible value (an out-of-range longitude, on a single event in Nicaragua) is counted as missing rather than silently corrected.
- **The browser never reads the raw CSV.** Aggregates load at start-up; a country's incidents arrive on demand, when you dive into it.
- **Each file is validated when loaded**: a script error surfaces with the file name and the faulty field, instead of drawing a wrong map.

### Three boards, three questions

| Board | Question | Technique |
|---|---|---|
| **1 · Where?** | Where and when did terrorism strike? | heat-map globe, with semantic zoom down to the attack |
| **2 · How?** | By what means, against which targets? | Sankey diagram: type of attack → weapon → target |
| **3 · Who?** | Which countries or groups lead, and since when? | animated horizontal bar ranking |

The measure is chosen at the top of the page: incidents, deaths, injured or deaths per incident. Countries (up to four), filters and period follow the user from one board to the next, and everything is written in the page address: a link shares exactly the same view.

#### 1 · Where? From the world to the attack

The map changes representation with the zoom level, and each level answers a single question.

<table>
<tr>
<td width="33%"><img src="assets/gtd-carte-monde.png" alt="Globe with a heat map of incidents, ranking of the top five countries and a timeline" width="100%"></td>
<td width="33%"><img src="assets/gtd-carte-pays.png" alt="Zoom on Iraq: territories coloured by organisation and one bubble per group" width="100%"></td>
<td width="33%"><img src="assets/gtd-carte-attentats.jpg" alt="Zoom on Baghdad: one symbol per attack, whose shape indicates the weapon" width="100%"></td>
</tr>
<tr>
<td align="center"><sub><b>World</b> · where are attacks concentrated?</sub></td>
<td align="center"><sub><b>Country</b> · who strikes here?</sub></td>
<td align="center"><sub><b>Attack</b> · what happened?</sub></td>
</tr>
</table>

| Level | What you see |
|---|---|
| **World** | a heat map: incident density is blurred, from blue to red, on a logarithmic scale, with the top 5 countries |
| **Country** (as soon as one is selected) | the heat is coloured by the locally **dominant organisation**, with one bubble per group (area: incidents, black arc: share of suicide attacks) and the top 5 groups |
| **Attack** (under 1,500 visible incidents) | **one symbol per attack**: organisation colour, weapon shape, size by deaths, black ring for a suicide attack; a click opens the event's record |

- **Why a heat map rather than coloured countries.** A choropleth of counts favours large countries and hides where, inside a country, violence is concentrated. The GTD places most incidents at the centre of their city: in Baghdad, several thousand overlap on the same point. Density keeps those differences, and the points come back when you zoom enough to separate them.
- **A colour is not read on its own.** Heat intensity is relative to the visible area: the figure and the rank are read in the top 5, not in the colour. A zone's colour says "which group weighs most *at this spot*", while the top 5 ranks groups over the whole country: a group can dominate a city without being first nationally.
- **Comparing countries**: a click adds one (four at most), the *Per capita* option brings values down to one million inhabitants (World Bank population), and the timeline at the bottom sets the period or plays it as an animation.
- **From the first version to the globe.** We had first built a dashboard of ten equally weighted panels, over nearly 2,600 pixels of scrolling: nothing showed where to look. We replaced it with a single globe, where one zoom level answers one question, then replaced the density hexagons with the heat map, which is more immediate to read.

#### 2 · How? The Sankey diagram

<img src="assets/gtd-flux.png" alt="How board: Sankey diagram linking attack types, weapons and targets, with its settings on the left" width="100%">

Three columns (attack type, weapon, target) are linked by ribbons whose thickness is the number of incidents, or the deaths and injured as chosen. You can start, for example, from "armed assault", follow its ribbon to firearms, then look at the targets that follow.

- **Readable between neighbouring columns only**: at a node's exit, the ribbons of several attack types merge. To know the targets of armed assaults alone, you must filter on that attack type.
- **Co-occurrences, not causes**: one incident passes through several links, so the sum of the ribbons is not the total number of incidents.
- You can **compare profiles** by keeping the country and period and varying a filter, for example suicide attacks against the others in Nigeria. Rare categories are grouped under "Other", to be examined if you are specifically interested in one of them.

#### 3 · Who? The animated ranking

<img src="assets/gtd-classement.png" alt="Who board: ranking of countries as horizontal bars for 2010, Iraq on top with 1,179 attacks, with the playback controls" width="100%">

A horizontal bar ranking, recomputed for each year or sliding window: bar length is compared from a common origin, vertical position gives the rank, and the animation shows which countries enter, climb or leave. You can rank countries, groups, weapons or targets, depending on the chosen measure.

- **Animation to discover, pause to verify**: when stopped, exact values can be read at the end of the bars (in 2010, Iraq counts 1,179 attacks and Pakistan 713), and the timeline lets you go back to any date.
- **A rank is not a volume**: a country can drop out of the top 10 while its number of attacks rises, because the others rise faster. The axis can also rescale from one year to the next; to document a change, you have to record the rank, value, unit and period together.

### How it is built

- **One independent module per view.** Each knows only the shared core (types, state, palette, data loader), and an automated test forbids a module from importing another.
- **A tiny shared state** (a store of about a hundred lines, with no library) read and written by all views, and synchronised with the URL.
- **A common palette**: a one-hue ramp, a zero distinct from missing data (the hatching), and category colours chosen to stay distinguishable by colour-blind people.
- **Over 150 automated tests**: data contracts, time series, geometry, architecture rules.

We also set ourselves accessibility principles: never colour alone (every value can also be read as text), a globe that can be driven from the keyboard (rotate, zoom, go up a level, move from one attack to the next), animations replaced by cuts for those who ask, a contrast that stays readable when projected. Without testing with real readers, these are design intentions, not measured results.

### Limits, and what's next

- **No user testing**: the atlas was presented to the teacher, and our four demo scenarios are designed to be evaluated (task success, time, reading errors), but we did not run them with real readers.
- **The heat ramp** (blue to red) departs from the one-hue palette and from the "blood red" we wanted to avoid; we kept it for its immediate readability, and the point was left open.
- **The globe hides half the world** and does not show two periods side by side: comparison goes through figures and ranks.
- **Data that stop in 2017**, with a collection method that changed: part of the variation comes from measurement, not from terrorism.
- **A single database**: the design document planned to let users load another dataset, which we did not do.
- **No online version**: the application runs locally, after downloading the CSV (a Kaggle account is required) and generating the files with a script.

<p align="right"><a href="#user-content-sommaire">↑ Back to contents</a></p>

<a name="dva"></a><br><br>

---

## 🏔️ Avalanche victim detector

`Arduino` · *2023*

**Finding a person you cannot see, guided by sound.** A prototype avalanche beacon built on Arduino: each unit sends its position to a phone and can switch from **transmitter** to **detector**.

```mermaid
flowchart LR
    E["Transmitter unit<br/>the person to find"] -- signal --> D["Detector unit<br/>the person searching"]
    D --> B["Beep beep<br/>by distance"]
    D -- position --> T["Phone"]
```

<p align="right"><a href="#user-content-sommaire">↑ Back to contents</a></p>

<a name="recherche"></a><br><br>

---

## 🔬 Research internship in China: locating a sound underwater

`Python` `PyTorch` `ROS 1` `Gazebo` `Signal processing` · *SLAM Laboratory, Zhejiang University · 16 weeks, 11 May to 28 August 2026*

**Teaching an underwater robot to know where a noise comes from, so that one day you can tell it: "go back to where you heard that abnormal resonance".**

### The setting

The **SLAM Laboratory** at Zhejiang University works on simultaneous localisation and mapping for robots. The team had three principal researchers, two full-time students on the project, myself included, and PhD students on neighbouring topics, with whom we talked regularly. Everything was done **in English**.

No precise topic was imposed on me. My supervisor gave me a list of seven research papers and a synthesis document, and left me to **find an open problem myself**, narrow enough to complete in three months. Supervision was mostly written (progress reports, emails), with occasional supervision meetings, as my supervisor was travelling for part of the internship. I therefore learned to make my work legible without oral explanation and to decide alone, including when to abandon a lead.

### The context: giving orders to an underwater robot

An **autonomous underwater vehicle** (AUV) inspects pipelines, offshore structures or hulls, and these missions repeat: you return to the same place to compare. The field's goal is to talk to the robot in natural language instead of giving it coordinates. For an order like "go back to where you detected an abnormal resonance" to be executable, the robot must have built a map in which everything perceived is **identified** (what it is) and **located** (where it is).

My starting point was **AVLMaps** (Huang et al., 2025), a system that fuses vision, sound and language in a single 3D map you query with sentences. Each modality produces a heat map, and the product of the maps brings out the area that satisfies all the constraints at once: "go to the table where you heard a baby crying" combines the "table" map and the "crying baby" map. It was tested in apartments, never underwater, where everything changes: no GPS, acoustic communication limited to about 1 kbit/s, vision degraded by turbidity, and sound that carries very far (about 1,500 m/s, with little attenuation).

### Finding the topic

The first weeks were spent looking for where to work:

1. **Read in the right order.** I ranked the papers by dependency (NeRF, NICE-SLAM, VLMaps, ConceptFusion, LM-Nav, RT-2, UnderwaterVLA) rather than by date, with a three-pass reading and a standard sheet for each. I had never read research papers before this internship.
2. **Map the gaps.** Six gaps identified: dynamic scenes, uncertainty of semantic matching, recovery after failure, memory across missions, interactive correction, extreme environments.
3. **Check they were still open** in 2024–2026 work. Several were already partly addressed.
4. **Reformulate for a fully submerged vehicle**, which changed every constraint.

The spark came from reading AVLMaps in depth, whose authors themselves acknowledge a limitation (section 5.2). Their **audio module is monaural**: with a single microphone, no direction can be measured, so the system records the position of the *robot* when it hears a sound, not that of the *source*. In a room, walls confine sound and the approximation holds. Underwater, a source can be heard tens of metres away: the error is by construction equal to the robot-source distance, and the landmark placed on the map is unusable for navigation.

Yet an AUV already carries **several hydrophones** on its hull, for other purposes. By measuring the arrival-time differences of the same sound between them, you can compute its position. To my knowledge, no published semantic navigation system used this hardware.

### The topic

> Replace AVLMaps' monaural audio module with **multi-hydrophone acoustic triangulation**, to create in an AUV's map sound landmarks **anchored at the true position of the source** and queryable in natural language.

```mermaid
flowchart LR
    H["Signals from N hydrophones"] --> G["Arrival-time differences<br>between each pair"]
    G --> P["3D position of the source<br>+ uncertainty zone"]
    H --> C["CLAP audio-text model<br>'what is it?'"]
    P --> A["Landmark in the map<br>position + meaning"]
    C --> A
    A --> R["Sound heat map<br>fused with vision"]
    R --> L["Natural-language order<br>interpreted by an LLM"]
```

| Block | Question | What I did |
|---|---|---|
| **1 · Locate** | Where does the sound come from? | triangulation from arrival-time differences, with a confidence measure |
| **2 · Identify** | What is it? | adapting an audio-text model to ship noises |
| **3 · Integrate** | How to fit it into AVLMaps? | a replacement class, then a demonstration in robotic simulation |

### Block 1: locating the source

A sound does not reach all hydrophones at the same instant. For each pair, the time difference restricts the source to a surface in space; with 4 hydrophones, 6 pairs give **6 constraints for 3 unknowns** (x, y, z), which allows a least-squares solution, more robust to noise than a single measurement.

- **The time differences** are estimated by generalised cross-correlation (GCC-PHAT), then refined by interpolation to go below the duration of one sample (at 96 kHz, one sample already represents 1.6 cm).
- **The position** is obtained by an iterative solution (Gauss-Newton), with safeguards against divergence and several starting points.
- **Confidence** is computed with the Cramér-Rao bound: the result is a position *and* a 95% uncertainty ellipsoid, because a poorly located landmark should weigh less in a navigation decision.
- **The test bench** also demanded rigour: shifting signals by a whole number of samples introduces an error of the order of what I was trying to measure. I applied the delays in the frequency domain, so the bench does not measure its own flaws.

<img src="assets/zhejiang-precision.png" alt="Curve of localisation error against noise: 1 to 3 cm between 30 and 5 dB, 5 cm at 0 dB, 11 cm at minus 5 dB" width="100%">

From 30 to 5 dB signal-to-noise ratio, the median error stays **between 1 and 3 cm**, with no clear trend: precision there is limited by the method, not by noise. It only degrades below that. By comparison, the approach being replaced is off by the distance between the robot and the source, potentially tens of metres.

**Array geometry matters.** I compared four sensor layouts:

| Layout | Error |
|---|---|
| Four aligned sensors | 80 cm: an alignment cannot tell apart two positions symmetric around its axis |
| Rectangle of 4 sensors | 2.0 cm |
| Cross of 4 sensors | 5.0 cm |
| 3D cross of 6 sensors | 1.7 cm |

Recommendation for instrumentation: a **non-coplanar** layout, even with a small vertical offset, and never aligned. These degenerate cases first looked like bugs to me: a computation crashing on a singular matrix was in fact the right mathematical answer.

### The key moment: separating "where" from "what"

Sweeping robustness over noise and signal type, I got huge errors on engine-noise signals, **at every noise level, even the most favourable**. That was the decisive clue: an error due to noise shrinks when noise shrinks; this one did not move, so the cause was elsewhere.

I then tested each link with an ideal input. Given the exact time differences, the solver converged perfectly: it was not at fault. There were in fact **two causes**:

- **A real bug**: the search for the correlation peak was bounded by the signal's duration instead of the array's geometry, which let the algorithm pick physically impossible delays.
- **A physical limit**: GCC-PHAT's precision is bounded by the signal's **bandwidth**. Engine noise is almost periodic: the correlation shows several equivalent peaks, and nothing says which one matches the true delay. It is like lining up two ribbons: a ribbon with regular marks fits just as well shifted by 10, 20 or 30 cm, while a ribbon with irregular patterns matches in one position only.

The solution is **architectural**: a ship does not emit only its engine harmonics, it also radiates broadband flow and cavitation noise. The pipeline therefore uses the **broadband component to locate** (the "where") and the **full signature to identify** (the "what").

| Same event, same array, same noise | Position error |
|---|---|
| Correlation on the engine signature (tonal) | 3 metres |
| Correlation on the broadband component | 0.7 cm |

That is a factor of about 400, due solely to the spectral nature of the signal used. A limit I kept in view: my broadband component is a synthetic signal, and I could not check on real recordings that real cavitation noise behaves the same way.

### Block 2: identifying the source

**CLAP** is a model that places sounds and text descriptions in the same space: you can query recordings with a free sentence, with no predefined class list, which is exactly what AVLMaps requires. But it was not trained on ship noise.

**Finding data took a real share of the internship.** I explored four routes, three of them dead ends: a request to the ShipsEar authors left unanswered for weeks, a 30 GB download of the Oceanship database blocked by quotas, and a reconstruction from Ocean Networks Canada hydrophones crossed with maritime traffic (AIS), which worked but found no case where both sources were active at the same time. I fell back on **DeepShip**: 63 usable recordings of four types of ship, cut into **1,108 ten-second clips**.

The base model scores **23.5%** against 25% for chance. A projection of its representations showed, however, that the classes already formed distinct groups: the model *could hear* the difference, what was missing was the **alignment** between sound and text, a problem far cheaper to fix than learning to represent these sounds. I adapted it by contrastive learning, first unfreezing only the projection layers (1.3 million parameters out of 153), then four encoder blocks.

| Model | Average success over 4 classes |
|---|---|
| Original CLAP | 23.5% |
| After adaptation | 54.1% |

**After the report, a discovery.** With the report handed in on 16 August, two weeks remained to understand why classification plateaued. Measuring the spectra, I found that the frequencies that distinguish ships lie between 10 and 40 Hz, while CLAP's preprocessing discards everything below 50 Hz: the useful information vanished before reaching the model. Lowering the bound changed nothing (57.1% against 57.0%), because the model's frequency scale, designed for the human ear, crushes this whole band into a single filter. So I **transposed the signals up by a factor of 8** (like speeding up a recording) to bring the information into a zone the model can read.

The first results (up to 79%) mostly measured memorisation, because clips overlap and several come from the same ship. I redid the evaluation by **holding out whole recordings**, hence ships never heard:

| On ships never heard | Before adaptation | After adaptation |
|---|---|---|
| Without transposition | 23.9% | **20.8%** (below chance) |
| With ×8 transposition | 26.8% | **50.0%** |

Without the correction, adaptation *damages* the model: it learns noise specific to the training ships, which does not transfer. The 29-point gap between the two configurations is about ten times the run-to-run variance (around 3 points). The corpus is small, four recordings for the tugboat class, so it is the overall result that holds, not the class-by-class detail.

### Block 3: integrating and running

Before writing code, I read AVLMaps'. The class that handles sound exposes only **one method** actually used by the rest of the system. Instead of modifying the existing code, I wrote a class that respects this contract and replaces the old one **by changing a single line**: multimodal reasoning, the planner and navigation then work unchanged.

A design detail I am pleased with: instead of a single point, the class gives the map a **cloud of points drawn according to the computed uncertainty**. A poorly located source then produces a wide, faint patch, a well-located one a sharp patch: confidence propagates by itself, with no added parameter.

To show it, I built a **demonstration in robotic simulation** (ROS 1, Gazebo, the RexROV vehicle): at each position update of the moving robot, the pipeline simulates the arrival of a virtual source at each hydrophone, locates it, classifies it, and publishes a landmark whose size and colour indicate confidence. It runs **end to end and in real time**. The error there stays around 6 metres, because I had placed the source in a deliberately unfavourable configuration, 90 m deep; the demonstration validates that the chain works, not its precision.

### Limits, and what's next

All of this work stayed **in simulation**.

- **No validation on real hydrophone recordings**: I had neither real data nor hardware available. I wrote a loader for real recordings, but only tested it on synthetic signals.
- **Sound propagation is computed, not simulated**: reflections, multipath and ray bending are not modelled.
- **The integration never ran on a real AVLMaps map**: it requires the Matterport3D scenes, 150 GB and a licence agreement. I chose to abandon this route rather than lose my time on it, and to validate in an underwater environment closer to the target case.
- **No comparison** with the reference method, and the planned second phase (replacing the visual module with a model suited to reefs) was not started.
- **A small corpus** (63 recordings), and a persistent confusion between cargo ships and tankers.

The logical next steps: validate on real recordings, simulate propagation with a dedicated Gazebo plugin, replay the adaptation on ShipsEar, whose access was finally granted to me at the very end of the internship, too late to use. I then gathered the code, notebooks and an English technical report into a reproducible package.

### What I take away

- **Reading to find a gap**, not just to understand: it is harder, and you also have to check that nobody has filled it since.
- **Diagnose before fixing.** The same symptom, an error far too large, could come from a bug, a test bench that measures wrongly, or a physical limit. Testing each link with a known input takes time in the moment, but avoids tuning parameters without understanding what you are fixing.
- **Say what you have not verified.** Every result on this page comes with its conditions, because that is how research work is read.

### Other experience

- **Research project with Inria** · *ongoing*
  Analysis tool for a study on emotions in virtual reality: replay a person's session and synchronise on a single timeline their gaze, expressions, heart rate, electrodermal activity and the events of the scene.
- **Thales Alenia Space, Cannes** · *July 2023* · internship: solar test bench.
- **McDonald's** · *2024 – 2025* · crew member, teamwork.

<p align="right"><a href="#user-content-sommaire">↑ Back to contents</a></p>

<a name="competences"></a><br><br>

## 🛠️ Skills

| | |
|---|---|
| **XR and games** | Unity, C#, ARCore, Meta Quest, UI Toolkit |
| **HCI** | Mock-ups, personas, user testing, audit |
| **Accessibility** | Audio games, screen reader, haptic feedback |
| **AI and vision** | Python, PyTorch, YOLOv8, OpenCV, pandas |
| **Web and mobile** | TypeScript, JavaScript, Node.js, D3.js, HTML, CSS, Flutter, Capacitor |
| **Embedded and systems** | Arduino, ROS, Linux, C |
| **Tools** | Git, Docker, Blender, Android Studio |

<a name="international"></a><br><br>

## 🌍 International

- **Erasmus in Spain**, University of Granada · *September 2025 – January 2026*
- **Internship in China**, Zhejiang University · *May – August 2026*
- **A month solo across China**: 5,500 km from Shanghai to the gates of Kazakhstan, by train and bus only.
- Travel: Canada, USA, Morocco, Europe.

**Languages:** French (native) · English B2, TOEIC 880 · Spanish B1 · Japanese and Chinese (basics)

<a name="art"></a><br><br>

## 🎨 Art

Drawing, photo and video, animation.

**📸 Winning photo of the Polytech 2026 competition**, held every year among students who went on exchange. Taken in Yushu, China.

<img src="assets/concours-photo-polytech-2026.jpg" alt="A silhouette seen from behind, arms open, facing a large mass of prayer flags in Yushu" width="640">

<a name="formation"></a><br><br>

## 🎓 Education

- **Polytech Nice Sophia**, computer science engineering degree · *2024 – 2027* · HCI major, Bachelor's (Licence 3) in Science and Technology
- **Polytech Nice Sophia**, integrated preparatory cycle · *2022 – 2024*
- **Lycée Raynouard**, Baccalauréat with highest honours (17.53/20) · *2022*

**And also:** trail running (GR20, 2024), karate (black belt, 11 years), driving licence.

<p align="right"><a href="#user-content-sommaire">↑ Back to contents</a></p>

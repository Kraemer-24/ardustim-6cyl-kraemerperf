# Conception v2 — cœur ESP32 natif (écran OLED, encodeur, USB + WiFi)

**Conception : Christopher Kraemer — KRAEMER_PERF**
Dossier de conception **v2** — 2026-12-19. Décision de Christopher : remplacer l'Arduino Nano par un **ESP32 qui fait tourner Ardu-Stim nativement**, avec écran OLED, encodeur rotatif, connexion PC conservée (USB) et contrôle WiFi depuis un téléphone.

**Statut : dossier de conception, à valider par Christopher. Aucun code écrit, aucune carte modifiée, rien commandé.**
Ce document ne remplace ni `hardware/SCHEMA.md` (qui fait foi pour la v1) ni la notice de montage : il décrit ce que la v2 change, et pourquoi. La carte v1 (Nano) reste la référence tant que la v2 n'est pas validée au banc.

> ⚠️ **Honnêteté préalable** : Ardu-Stim est un firmware écrit pour AVR (Arduino Nano/Uno). Il ne se « téléverse » pas sur un ESP32. La v2 est un **portage** : on reprend ses tables de motifs de roues et sa logique de commande, mais le moteur de génération des signaux est à réécrire pour l'ESP32. C'est un développement, pas une configuration. L'estimation d'effort et les risques sont en §7.

---

## 1. Architecture retenue

### 1.1 Principe

Un seul microcontrôleur, l'ESP32, remplace le Nano et prend en charge :

- la **génération des signaux** vilebrequin (60-2) et came, en full sequential ;
- la **commande de l'AD9833** (cliquetis) par SPI — ce qui règle au passage le point « à confirmer » §8.2 de `SCHEMA.md` (broche FSYNC jamais affectée en v1) ;
- l'**interface locale** : écran OLED + encodeur rotatif ;
- l'**interface PC** : USB série (configuration, console, flash du firmware) — **conservée, comme demandé** ;
- l'**interface téléphone** : page web servie par l'ESP32 en WiFi — Christopher travaille depuis son téléphone, sans PC : c'est l'interface principale au quotidien, l'USB reste le recours et l'outil de flash.

### 1.2 Génération des signaux : périphérique RMT, pas de boucle logicielle

Le choix central de la v2 : les signaux vilebrequin et came sont produits par le **périphérique RMT** (Remote Control Transceiver) de l'ESP32, conçu pour émettre des trains d'impulsions codés en durées, entièrement en matériel.

Pourquoi pas les timers + interruptions (méthode AVR d'Ardu-Stim, transposée) :

| Critère | Timers + ISR sur ESP32 | **RMT (retenu)** |
|---|---|---|
| Gigue (jitter) | L'ESP32 est un système multitâche (FreeRTOS + pile WiFi) : la latence d'interruption varie, typiquement plusieurs µs sous charge WiFi | Horloge matérielle dédiée : la gigue se réduit à **un pas d'horloge RMT** (≤ 0,5 µs avec les réglages ci-dessous) |
| Charge CPU | Une interruption par dent (120/s à 8 000 tr/min, gérable mais permanente) | **Nulle** pendant l'émission : le CPU ne fait que recalculer la table quand le régime change |
| Stabilité pendant un accès WiFi/USB | À protéger (ISR en IRAM, priorités) — source classique de pertes de synchro | Indépendante : le RMT émet sa table en boucle quoi que fasse le CPU |

La came suit le même principe : sa table est calculée à partir du même compteur de tours que le vilebrequin, les deux canaux RMT partent ensemble et restent **synchrones par construction** (même horloge, aucun recalcul indépendant). Particularité à gérer dans le code : à bas régime, les durées d'un niveau de came dépassent la durée maximale d'un item RMT (32 767 pas) — le firmware **découpe les longues durées en plusieurs items chaînés**. C'est un point de développement identifié, pas un obstacle.

### 1.3 Précision attendue — 60-2 jusqu'à 8 000 tr/min

| Grandeur | Valeur |
|---|---|
| Période d'un tour à 8 000 tr/min | 7,5 ms |
| Période d'une dent (60 dents/tour) | **125 µs** |
| Pas d'horloge RMT retenu | 0,5 µs (horloge APB 80 MHz, diviseur 40) → 250 pas par dent |
| Erreur de quantification max par dent | 0,5 µs, soit **0,4 %** de la période de dent |
| Trou « -2 dents » | 3 périodes de dent au niveau bas (375 µs à 8 000 tr/min) — représenté exactement |
| Came | 1 impulsion par cycle (2 tours) ; tolérance large, la précision RMT est très au-delà du besoin |

À titre de comparaison, le calculateur F407 lit le 60-2 via son conditionneur et sa capture timer : une erreur de 0,4 % sur la période de dent est très en dessous de ce qu'un vrai capteur VR + roue réelle produisent mécaniquement. **La précision n'est pas le risque de la v2 ; la régularité l'est** — et c'est exactement ce que le RMT garantit.

### 1.4 Ce qui doit être validé à l'oscilloscope (avant tout branchement calculateur)

Reprendre la procédure de `SCHEMA.md` §9 / notice §7, avec ces contrôles spécifiques v2 :

1. **60-2 à 8 000 tr/min** : train régulier, dent manquante nette, aucune dent doublée ou avalée pendant un balayage complet montée/descente.
2. **Stabilité longue** : 30 min à régime fixe (ex. 3 000 tr/min) **pendant un trafic WiFi actif** (page téléphone ouverte et rafraîchie) et une session USB ouverte : aucune irrégularité visible — c'est LE test qui valide le choix RMT.
3. **Bas régime (démarrage simulé, ~100 tr/min)** : motif correct malgré les longues durées (test du découpage d'items de la came).
4. **Phase vilebrequin/came** : l'impulsion de came reste à sa place par rapport au repère de dent manquante, à tous les régimes.
5. **Fronts en sortie des buffers** (voir §3.1) : temps de montée avec la commande en 3,3 V.
6. **Signal après l'étage d'adaptation VR** : inchangé par rapport à la v1 — contrôle n°5 de la notice, toujours bloquant avant branchement du F407.
7. **Niveau de sortie AD9833 alimenté en 3,3 V** (voir §3.3) : amplitude mesurée, atténuateurs re-étalonnés si besoin.

---

## 2. Affectation des broches ESP32

Base retenue : **DevKit 30 broches (ESP32-WROOM-32)** — **à confirmer par Christopher** selon le modèle exact de son stock (voir §6). Règles appliquées :

- **UART0 (GPIO1/GPIO3) intouché** : c'est l'USB série (console, flash, protocole de contrôle).
- **Broches de strap évitées** pour les sorties : GPIO0, 2, 5, 12, 15 (GPIO12 notamment peut empêcher le démarrage selon son niveau au boot).
- **GPIO6 à 11 interdits** (flash interne).
- **ADC : ADC1 uniquement** (GPIO32-39). Avec le WiFi actif, l'ADC2 est inutilisable (arbitrage interne de l'ESP32) — toutes les lectures analogiques passent donc par l'ADC1.
- GPIO34-39 sont **entrée seule, sans pull-up interne** : tout signal qui en a besoin reçoit un pull-up externe.

| Fonction | GPIO | Direction | Justification / remarque |
|---|---|---|---|
| **Vilebrequin 60-2** (`CRANK_OUT`) | **GPIO25** | Sortie RMT (canal 0) | Broche libre de tout strap ; entrée du buffer 2N7000 existant |
| **Came** (`CAM_OUT`) | **GPIO26** | Sortie RMT (canal 1) | Idem ; canaux RMT voisins, départ synchronisé |
| 2e came (réserve, comme D10 en v1) | **GPIO27** | Sortie RMT (canal 2) | Réservée, non câblée en v2 initiale — parité avec la v1 |
| OLED SDA (I2C) | **GPIO21** | I2C | Broches I2C par défaut de l'ESP32 |
| OLED SCL (I2C) | **GPIO22** | I2C | Idem |
| Encodeur voie A | **GPIO32** | Entrée (pull-up interne OK) | Interruption ou PCNT (compteur d'impulsions matériel de l'ESP32) |
| Encodeur voie B | **GPIO33** | Entrée (pull-up interne OK) | Idem |
| Encodeur poussoir | **GPIO34** | Entrée seule → **pull-up externe 10 kΩ** obligatoire | GPIO34 n'a pas de pull-up interne |
| Potentiomètre régime (secours, voir §4.3) | **GPIO36** (VP, ADC1 ch.0) | Entrée analogique | Entrée seule = parfait pour de l'analogique ; ADC1 → compatible WiFi actif |
| ADC libre (extension future) | **GPIO39** (VN, ADC1 ch.3) | Entrée analogique | Réserve (ex. relecture d'un niveau), non câblée en v2 initiale |
| AD9833 — SCLK (SPI) | **GPIO18** | Sortie SPI (VSPI) | Bus SPI matériel |
| AD9833 — SDATA (SPI) | **GPIO23** | Sortie SPI (VSPI) | Idem ; pas de MISO (l'AD9833 n'en a pas) |
| AD9833 — FSYNC (CS) | **GPIO13** | Sortie | **Point ouvert de la v1 enfin figé** : FSYNC = GPIO13 |
| LED d'état (carte) | **GPIO4** | Sortie | État : allumée = génération en cours, clignotement = défaut/menu ; la LED intégrée GPIO2 du DevKit reste libre (strap) |
| Libres (réserve) | GPIO14, 19, 16, 17 | — | UART2 possible (GPIO16/17) pour une extension future ; GPIO16/17 absents de certains DevKit 30 broches → ne rien y brancher de critique |

Bilan : tout tient sur un DevKit 30 broches sans toucher aux broches sensibles, et il reste des réserves (2e came, ADC, UART2).

---

## 3. Gestion du 3,3 V

L'ESP32 travaille en **3,3 V** là où le Nano travaillait en 5 V. Trois zones sont concernées : les sorties, les entrées analogiques, les alimentations.

### 3.1 Sorties vilebrequin / came : l'étage buffer existant absorbe le changement

En v1, les sorties du Nano passent déjà par des **buffers 2N7000 en drain ouvert**, dont les pull-ups sont sélectionnés à **5 V ou 12 V par JP-LVL**. Conséquence directe : **le niveau vu par le calculateur ne dépend pas du microcontrôleur** — il dépend de JP-LVL, comme en v1. L'ESP32 ne fait que commander la grille du 2N7000.

Point de vigilance honnête : avec 3,3 V sur la grille, le 2N7000 (Vgs(th) max 3 V) conduit, mais avec une résistance passante plus élevée qu'en 5 V. Les courants en jeu sont minuscules (pull-ups de 10 kΩ : ~0,5 mA sous 5 V, ~1,2 mA sous 12 V) — largement compatibles. Il reste à **vérifier les temps de montée à l'oscilloscope** (contrôle §1.4 n°5) ; si les fronts étaient trop mous, le remède est un FET à seuil logique (ex. 2N7002/BSS138 dimensionné traversant) au même emplacement, sans changer le principe.

**JP-LVL ne change pas** : 5 V par défaut, 12 V seulement si un futur calculateur l'exige, et l'**adaptation VR reste obligatoire** avant l'entrée MAX9926 du F407.

### 3.2 Entrées analogiques : la règle des 3,3 V

- Les **potentiomètres capteurs** (TPS, MAP, IAT, CLT, O2, spare) **ne touchent pas l'ESP32** : ce sont des diviseurs passifs alimentés par le rail +5 V de la carte, dont les curseurs partent **directement vers les entrées du calculateur** (voir décision §4.3). Aucun risque 5 V, rien à modifier.
- Le seul potentiomètre lu par le microcontrôleur est le **potentiomètre régime**. En v2, il est **alimenté par le rail 3,3 V** (et non plus 5 V) : son curseur balaye donc 0-3,3 V, directement dans la plage de l'ADC, **sans pont diviseur**. Il suffit de le câbler sur le 3,3 V au lieu du +5 V — ses voisins de façade restent en 5 V, seuls leurs rails d'alimentation diffèrent.
- Si un jour une lecture 0-5 V devait entrer dans l'ESP32 (extension sur GPIO39), elle passerait par un **pont diviseur** (ex. 10 kΩ / 20 kΩ → 5 V donne 3,33 V ; préférer 12 kΩ / 22 kΩ → 3,24 V, marge incluse) et par l'ADC1. Non prévu en v2 initiale.
- Rappel : l'ADC de l'ESP32 est moins linéaire que celui de l'AVR, surtout aux extrémités. Pour un potentiomètre de régime lu en secours, c'est sans conséquence (étalonnage logiciel min/max + zone morte aux bouts de course).

### 3.3 Alimentations

| Rail | v1 (Nano) | v2 (ESP32) |
|---|---|---|
| +12V_PWR | Charges, JP-LVL 12 V | **Inchangé** |
| +5V | Nano, potentiomètres, AD9833 | Potentiomètres capteurs, **entrée 5 V du DevKit** (broche VIN/5V), logique |
| 3,3 V | — | Fourni par le régulateur du DevKit pour l'ESP32 et l'OLED ; potentiomètre régime alimenté en 3,3 V |

Deux points à dimensionner au routage v2 :

1. **Courant du rail 5 V** : un ESP32 en émission WiFi a des **pics de consommation de l'ordre de 500 mA**. Le régulateur 5 V de la carte (dont le type était resté « à confirmer » en v1, `SCHEMA.md` §8.4) doit être figé en conséquence : **≥ 1 A** disponible pour le rail logique, condensateur réservoir (470 µF + 100 nF) au pied du DevKit. C'est la cause classique des redémarrages ESP32 « sans raison » : elle est traitée ici dès la conception.
2. **AD9833 alimenté en 3,3 V** : le module CJMCU-9833 fonctionne de 2,3 à 5,5 V. En 5 V, ses entrées SPI exigeraient ~3,5 V de niveau haut — trop juste pour les 3,3 V de l'ESP32. En l'alimentant en **3,3 V**, la compatibilité logique est franche. Contrepartie : l'amplitude de sortie du DDS baisse un peu (≈ 0,38 V crête-à-crête contre ≈ 0,6 V en 5 V) ; les atténuateurs de sortie existants absorbent la différence, et le niveau réel sera **mesuré à l'oscilloscope** (§1.4 n°7) — le calculateur attend de toute façon des niveaux faibles, démarrés au minimum.

L'OLED (SSD1306) est alimenté en 3,3 V, niveaux I2C compatibles nativement.

---

## 4. Potentiomètres : ce qui reste physique, ce qui devient numérique

### 4.1 Le problème posé

En v1, tout est potentiomètre : régime + 6 capteurs. En v2, l'ESP32 peut tout régler numériquement (encodeur, USB, WiFi). Faut-il supprimer les potentiomètres capteurs ?

### 4.2 Décision : les potentiomètres capteurs RESTENT, inchangés

**Justification :**

- **Ils ne passent pas par le microcontrôleur.** En v1 comme en v2, les curseurs TPS/MAP/IAT/CLT/O2 partent directement aux entrées du calculateur. Les remplacer par du numérique exigerait d'ajouter des DAC (ou des PWM filtrés) entre l'ESP32 et le calculateur : composants en plus, bruit de filtrage sur des entrées analogiques sensibles, et un mode de panne nouveau — pour zéro gain fonctionnel au banc, où tourner un bouton en regardant TunerStudio est exactement le geste voulu.
- **Robustesse de banc** : potentiomètres branchés = simulation capteur active même ESP32 éteint, en panne ou en cours de flash. Un banc de test ne doit pas dépendre entièrement du logiciel qu'il est censé aider à déboguer.
- **La façade existe déjà** : les perçages et le câblage v1 sont réutilisés tels quels.

### 4.3 Ce qui devient numérique

| Réglage | v1 | v2 |
|---|---|---|
| **Régime** | Potentiomètre A0 (+ interface PC) | **Encodeur/OLED, USB et WiFi en principal** ; le potentiomètre régime est **conservé en secours** (GPIO36, alimenté 3,3 V) : un mode « POT » le relit en continu, comme en v1 — si l'écran ou le WiFi lâchent, le banc reste pilotable |
| **Motif de roue** | Interface PC Ardu-Stim | Menu OLED + commandes USB/WiFi (60-2 préchargé, autres motifs des tables Ardu-Stim activables) |
| **Mode de régime** | Interface PC | Fixe / balayage (sweep) / potentiomètre, sélectionnable partout |
| **Fréquence cliquetis (AD9833)** | (non figé en v1) | **Numérique** : fréquence 5-15 kHz réglée par menu/commandes, envoyée en SPI par l'ESP32. Les **niveaux** restent les atténuateurs physiques existants (démarrage au minimum, geste de sécurité inchangé) |
| Capteurs TPS/MAP/IAT/CLT/O2/spare | Potentiomètres | **Potentiomètres, inchangés** (§4.2) |

---

## 5. Plan du firmware

### 5.1 Nature du travail

Portage, pas téléversement (voir §7 pour l'effort). On reprend d'Ardu-Stim :

- les **tables de motifs de roues** (dont le 60-2) et la logique de sélection ;
- l'esprit de son **protocole série** (commandes courtes), étendu ci-dessous.

Le reste (génération RMT, interface, WiFi) est du code ESP32 nouveau (framework Arduino-ESP32 ou ESP-IDF — Arduino-ESP32 recommandé pour rester proche de l'écosystème Ardu-Stim/Speeduino et faciliter les reprises par la communauté).

### 5.2 Structure en tâches FreeRTOS

| Tâche | Cœur | Rôle |
|---|---|---|
| **Génération** | Cœur 1 | Prépare les tables RMT (vilebrequin + came) et les recharge **uniquement quand le régime ou le motif change** (double tampon : la nouvelle table est construite à côté, bascule propre entre deux tours). Entre deux réglages, elle ne fait rien : le RMT émet seul. |
| **Interface locale** | Cœur 0 | OLED (rafraîchissement ~10/s), encodeur (décodage PCNT + poussoir, anti-rebond), menus, LED d'état |
| **Communications** | Cœur 0 | Console USB série, serveur WiFi (page web + mises à jour temps réel), exécution des commandes |
| **Supervision** | Cœur 0 | Watchdog : si une tâche d'interface plante, la génération continue ; un défaut franc arrête proprement les sorties plutôt que d'émettre un motif faux |

Le découplage est le point important : **le WiFi et l'écran peuvent ramer, la génération ne doit jamais le sentir** — c'est garanti par le RMT (§1.2) et par l'affectation des cœurs.

### 5.3 Protocole de contrôle commun USB + WiFi

Une seule grammaire de commandes texte, identique sur les deux canaux — ce qu'on tape dans la console USB se demande aussi depuis le téléphone :

| Commande | Effet |
|---|---|
| `RPM 2500` | Régime fixe |
| `MODE FIXED` / `MODE SWEEP` / `MODE POT` | Source du régime : commande / balayage / potentiomètre de secours |
| `SWEEP 800 6000 30` | Balayage 800 → 6 000 tr/min en 30 s (aller-retour) |
| `PATTERN 60-2` | Motif de roue (liste = tables reprises d'Ardu-Stim) |
| `KNOCK 9500` | Fréquence AD9833 en Hz (5 000-15 000) ; `KNOCK OFF` pour couper |
| `STATUS` | Retourne régime, motif, mode, fréquence cliquetis, état WiFi |
| `STOP` / `START` | Arrêt / reprise propre des sorties vilebrequin/came |

- **USB** : série 115 200 bauds sur l'UART0 (le même port que le flash) ; sert aussi à la configuration initiale et aux mises à jour du firmware (esptool / Arduino IDE, comme le Nano en v1).
- **WiFi** : mode **point d'accès par défaut** (l'ESP32 crée son réseau, le téléphone s'y connecte, page servie par l'ESP32 — aucun routeur ni PC requis, utilisable partout) ; mode client (réseau de l'atelier) activable en option. Page web simple : régime, motif, mode, cliquetis, boutons START/STOP — mêmes commandes que l'USB, transportées en HTTP/WebSocket. Mises à jour du firmware par WiFi (OTA) possibles ensuite, **l'USB restant la voie de référence**.
- **Réglages persistés** en mémoire non volatile (NVS) : au démarrage, l'ESP32 repart sur le dernier motif/mode connu — **mais sorties arrêtées** tant qu'un `START` (ou l'encodeur) n'a pas relancé la génération. Jamais d'émission surprise à la mise sous tension.

### 5.4 Écran et menus (encodeur)

Écran d'accueil (toujours visible au banc) :

```
   3000 tr/min   60-2
   Mode : FIXE    KNK 9,5 kHz
   WiFi : AP 192.168.4.1
```

Navigation : **tourner** = faire défiler / changer la valeur, **appui court** = valider / entrer, **appui long** = retour. Pages : Régime — Motif — Mode (fixe/balayage/pot) — Cliquetis (fréquence) — WiFi (état, adresse, AP/client) — Infos (version, `STATUS` complet). Le poussoir de l'encodeur suffit ; des boutons supplémentaires sont une question ouverte (§6), pas un prérequis.

---

## 6. Impact sur la carte v1

| Élément | v2 |
|---|---|
| Socket Nano | **Disparaît** |
| Support ESP32 | **Ajouté** : 2 barrettes femelles 15 broches (DevKit 30) au centre de carte, USB du DevKit accessible sans ouvrir le boîtier (même exigence qu'en v1 pour le Nano) |
| Connecteur OLED | **Ajouté** : connecteur 4 points (3,3 V, GND, SDA, SCL) — écran sur la carte ou déporté en façade par 4 fils, au choix au routage |
| Encodeur rotatif | **Ajouté** : empreinte EC11 sur la carte ou déporté en façade (A, B, poussoir, GND + pull-up externe 10 kΩ du poussoir) |
| Rail 3,3 V / courant 5 V | **À redimensionner** : régulateur 5 V ≥ 1 A pour les pics WiFi, réservoir au pied du DevKit, AD9833 et potentiomètre régime alimentés en 3,3 V (§3.3) |
| Broche FSYNC AD9833 | **Figée** : GPIO13 (point ouvert v1 résolu) |
| Étage de sortie (buffers 2N7000, JP-LVL) | **Inchangé** (vérification des fronts au scope, §3.1) |
| Charges injecteurs 15 Ω + JP-INJ, LED INJ/IGN | **Inchangés** |
| Potentiomètres capteurs | **Inchangés** (rails +5 V, curseurs directs au calculateur) |
| Borniers breakout **à pince** | **Inchangés** (modification v1 en cours, indépendante) |
| Connecteur 88 broches à fils + adaptation VR | **Inchangés** |
| Bus CAN de banc (Gauge.S, CANable) | **Inchangé** — il appartient au calculateur, pas au simulateur |
| Alimentation/protections (F1 3 A, D1, polyfuses, masses séparées) | **Inchangées**, hors redimensionnement du régulateur 5 V |
| Boîtier / façade | **À reprendre** : fenêtre écran, bouton d'encodeur, accès USB de l'ESP32 ; les perçages potentiomètres/LED sont conservés |

En résumé : la v2 change le **cœur** et la **façade**, elle ne touche ni à l'étage de puissance, ni au câblage calculateur, ni à la philosophie de banc de la v1. Un PCB v2 est nécessaire ; le PCB v1 reste utilisable avec le Nano.

---

## 7. Points à valider par Christopher

**Décisions qui lui appartiennent (bloquantes pour la suite) :**

1. **Modèle exact de l'ESP32 en stock** : DevKit **30 ou 38 broches** ? WROOM-32 ou autre variante ? (La table §2 suppose un 30 broches WROOM-32 ; un 38 broches change l'empreinte et offre des GPIO en plus.) Idéalement : photo de la carte ou relevé de la référence du module.
2. **Taille d'écran** : **0,96"** (SSD1306, 128×64, le plus courant) ou **1,3"** (souvent SH1106, 128×64 aussi, plus lisible en façade) ? Le pilote logiciel diffère légèrement ; la lisibilité au banc plaide pour le 1,3".
3. **Encodeur seul ou boutons en plus** : l'encodeur + poussoir suffit au plan §5.4. Des boutons dédiés (ex. START/STOP physique) sont possibles sur les GPIO libres — à dire maintenant, c'est gratuit au routage et pénible après.
4. **Potentiomètre régime de secours** : le dossier recommande de le **conserver** (mode POT, §4.3). Confirmer, ou le supprimer pour une façade tout-numérique.
5. **WiFi** : point d'accès autonome par défaut (recommandé, §5.3) — confirmer qu'on ne dépend pas du réseau de l'atelier.

**Effort et risques — en toute honnêteté :**

- **Effort firmware** : le poste principal. Reprise des tables de motifs + moteur RMT + tâches d'interface + protocole + page WiFi : compter **plusieurs jours de développement effectif** (ordre de grandeur : 3 à 6 jours pour un développeur à l'aise en ESP32), puis les validations au scope du §1.4. Ce n'est pas un week-end de configuration.
- **Risque n°1 — synchronisation vilebrequin/came au démarrage des canaux RMT** : traitable (départ groupé, tables calculées sur la même base de tours), mais c'est LE point à prouver à l'oscilloscope, contrôles §1.4 n°2 et n°4.
- **Risque n°2 — bas régimes** : le découpage des longues durées RMT (came à ~100 tr/min) doit être testé spécifiquement (§1.4 n°3).
- **Risque n°3 — alimentation** : pics WiFi sur un rail 5 V sous-dimensionné = redémarrages aléatoires. Traité dès la conception (§3.3), à confirmer en charge réelle.
- **Risque faible** : fronts des buffers en commande 3,3 V (§3.1) et niveau AD9833 en 3,3 V (§3.3) — mesurables en cinq minutes au scope, remèdes connus.
- **Licence** : les tables et la logique reprises d'Ardu-Stim restent sous la licence du projet Ardu-Stim (communauté Speeduino) — la mention firmware du dépôt s'appliquera au portage comme elle s'applique à la v1. La carte et le boîtier restent la conception originale de Christopher (CERN-OHL-S v2).
- **Filet de sécurité** : tant que la v2 n'a pas passé tous les contrôles du §1.4, **la v1 Nano reste la carte de référence** — le développement ESP32 peut se faire sur breadboard (MB-102 du panier) avec le DevKit du stock, sans toucher au PCB v1.

---

*Dossier de conception v2 — 2026-12-19. Conception originale : Christopher Kraemer — KRAEMER_PERF. Firmware Ardu-Stim : projet open source de la communauté Speeduino, dont les tables de motifs sont reprises sous sa propre licence — mention conservée pour la partie firmware uniquement.*

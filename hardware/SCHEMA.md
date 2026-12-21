# Schéma de montage / câblage — ArduStim 6 cylindres full sequential

**Conception : Christopher Kraemer — KRAEMER_PERF**
Schéma de principe **v1** (2026-12-19), dessiné strictement à partir de `docs/SPEC.md`. Dessin associé : [`schema-cablage.svg`](schema-cablage.svg).
**Statut : à valider par Christopher avant tout routage PCB. Rien n'est commandé.**

> Règle appliquée partout dans ce document : tout ce qui n'est pas vérifié est marqué **« à confirmer »**. Les numéros de broches Motronic (ajoutés le 2026-12-19) ne viennent pas de la spec : ils ont été recherchés sur le web et **croisés entre au moins deux sources indépendantes** (voir §3.1) — aucun numéro n'a été écrit de mémoire.

---

## 1. Vue d'ensemble et noms de nets

| Net | Nature | Alimente / relie |
|---|---|---|
| `+12V_PWR` | 12 V banc protégé (après F1 3 A, D1, F2) | Charges injecteurs (bloc retours), entrée régulateur 5 V, niveau 12 V de JP-LVL |
| `+5V` | 5 V régulé | Nano, potentiomètres capteurs, logique, module AD9833 |
| `GND_PWR` | Masse puissance | Retours des charges INJ, (relais optionnels) |
| `GND_SIG` | Masse signal | Nano, curseurs des potentiomètres, LED IGN/aux, AD9833 |
| `CRANK_OUT` | Sortie bufferisée | D8 du Nano → entrée vilebrequin du calculateur (via adaptation VR) |
| `CAM_OUT` | Sortie bufferisée | D9 du Nano → entrée came du calculateur |
| `TPS_SIG`, `MAP_SIG`, `IAT_SIG`, `CLT_SIG`, `O2_SIG`, `SPARE_SIG` | 0-5 V analogiques | Curseurs des potentiomètres → entrées capteurs du calculateur |
| `KNK1_SIG`, `KNK2_SIG` | Sinus 5-15 kHz atténué | Sorties AD9833 → entrées cliquetis 1 et 2 du calculateur |
| `INJ1…INJ6` | Retours calculateur | Sorties injecteurs du calculateur → LED + charges |
| `IGN1…IGN6` | Retours calculateur | Sorties allumage du calculateur → LED seules |
| `FP`, `IDLE`, `MIL`, `AUX1`, `AUX2` | Retours calculateur | Sorties auxiliaires → LED |
| `CAN_H` / `CAN_L` | Bus CAN différentiel (paire torsadée) | Sortie CAN du F407 (SN65HVD230) → bus de banc : afficheur Gauge.S + adaptateur CANable (voir §3.2) |

**Masses :** `GND_SIG` et `GND_PWR` sont **séparées sur toute la carte** et réunies en **un seul point** (étoile), côté potentiomètres, avant retour au bornier d'entrée J1. Aucun autre pont entre les deux masses.

---

## 2. Brochage de l'Arduino Nano (firmware Ardu-Stim)

| Broche Nano | Direction | Signal / net | Rôle |
|---|---|---|---|
| **D8** | Sortie | `CRANK_OUT` (via buffer) | Signal vilebrequin — motif **60-2** (roue du M50) |
| **D9** | Sortie | `CAM_OUT` (via buffer) | Signal arbre à cames — 1 impulsion par cycle, synchronisée ; **obligatoire pour le full sequential** |
| **D10** | Sortie (réservée) | — | 2e came, prévue pour les motifs double came ; **non câblée en v1** |
| **A0** | Entrée analogique | `POT_RPM` | Potentiomètre de régime (10 kΩ) : +5V / curseur → A0 / GND_SIG ; point de test `TP_RPM` |
| **D11 (MOSI)** | Sortie SPI | SDATA → AD9833 | Bus SPI du module CJMCU-9833 — **affectation à confirmer** (voir §8) |
| **D13 (SCK)** | Sortie SPI | SCLK → AD9833 | Horloge SPI du module AD9833 — **affectation à confirmer** (voir §8) |
| **FSYNC (AD9833)** | Sortie | CS/FSYNC → AD9833 | **Broche du Nano à confirmer** : D10 étant réservée à la 2e came, une autre broche libre doit être affectée (voir §8) |
| +5V | Alimentation | `+5V` | Rail 5 V régulé de la carte |
| GND | Masse | `GND_SIG` | Masse signal |
| USB-C | — | PC | Interface Ardu-Stim (réglage régime fixe ou balayage, flash du firmware) ; accessible sans ouvrir le boîtier |
| D2…D7, D12, A1…A7 | — | — | Libres |

---

## 3. Signaux vers le calculateur (connecteur 88 broches + bornier)

Sens : **SIM → ECU** = du simulateur vers le calculateur. Les n° de broches ci-dessous sont ceux du **connecteur 88 broches du DME Bosch Motronic 3.3.1 du M50B25TU** (E36 avec VANOS), vérifiés et croisés le 2026-12-19 — sources et broches incertaines en §3.1. ⚠️ Ne pas confondre avec le Motronic **3.1** du M50 sans VANOS : plusieurs broches diffèrent (vilebrequin en 67/68 sur 3.1 contre 16/43 en 3.3.1, injecteurs et bobines permutés).

| Signal (net) | Sens | Niveau / forme | Broche Motronic 88 | Point de test |
|---|---|---|---|---|
| `CRANK_OUT` (vilebrequin 60-2) | SIM → ECU | Carré bufferisé 5 V (défaut) ou 12 V via JP-LVL, **puis adaptation VR obligatoire** avant l'entrée MAX9926 du F407 | **16** (signal +) ; retour du capteur VR sur **43** (−) — paire différentielle d'origine | `TP_CRANK` |
| `CAM_OUT` (came) | SIM → ECU | Carré bufferisé 5 V (défaut) ou 12 V via JP-LVL | **17** (entrée du capteur à effet Hall d'origine) | `TP_CAM` |
| `TPS_SIG` (papillon) | SIM → ECU | 0-5 V, potentiomètre 10 kΩ | **73** (alimentation 5 V du capteur d'origine : broche 59 ; masse capteur : 44) | Sur curseur |
| `MAP_SIG` (pression collecteur) | SIM → ECU | 0-5 V, potentiomètre 10 kΩ | **41** (entrée débitmètre/MAF d'origine — le manuel TECm la donne « MAF, ou MAP en alternative » ; c'est cette entrée qu'utilisent les cartes type pazi88 pour le MAP) | Sur curseur |
| `IAT_SIG` (temp. d'air) | SIM → ECU | 0-5 V, potentiomètre 10 kΩ | **77** (masse capteur commune : 44) | Sur curseur |
| `CLT_SIG` (temp. d'eau) | SIM → ECU | 0-5 V, potentiomètre **100 kΩ** (courbe large de la sonde) | **78** (masse capteur commune : 44) | Sur curseur |
| `O2_SIG` (lambda large bande) | SIM → ECU | 0-5 V, potentiomètre 10 kΩ — large bande uniquement, pas de lambda d'origine | **13** (signal +) ; masse signal : **40** (−) ; commande du chauffage de sonde : 38 | Sur curseur |
| `SPARE_SIG` ×1-2 (libres) | SIM → ECU | 0-5 V, potentiomètre(s) 10 kΩ (pression d'huile, pression carburant ou spare) | **à confirmer** (affectation libre sur le F407) | Sur curseur |
| `KNK1_SIG` (cliquetis 1) | SIM → ECU | Sinus AD9833 5-15 kHz, niveau atténué réglable (démarrer au minimum) | **70** (capteur 1, cylindres 1-2-3) ; masse cliquetis/blindages : **71** | Sortie atténuateur 1 |
| `KNK2_SIG` (cliquetis 2) | SIM → ECU | Sinus AD9833 5-15 kHz, niveau atténué réglable (démarrer au minimum) | **69** (capteur 2, cylindres 4-5-6) ; masse cliquetis/blindages : **71** | Sortie atténuateur 2 |
| `+12V_PWR` | SIM → ECU | 12 V banc protégé (si le calculateur doit être alimenté par le banc — choix d'alimentation du F407 **à confirmer**, voir §8) | **54** (12 V depuis le relais principal) + **56** (12 V après contact, borne 15) ; **26** = 12 V permanent (borne 30) ; sortie commande du relais principal : **27** | — |
| `+5V` | — | **59** : c'est une **sortie du calculateur** (alimentation 5 V des capteurs, TPS d'origine) — ne pas y injecter le +5V du simulateur ; les potentiomètres restent alimentés par le rail +5V propre de la carte | **59** (sortie ECU) | — |
| `GND_PWR` / `GND_SIG` | SIM → ECU | Masses (point unique côté simulateur) | Masses puissance : **6, 15, 34, 55** → `GND_PWR` ; masses capteurs : **44** (IAT/CLT/TPS) et **28** (masse calculateur et blindages capteurs) → `GND_SIG` ; blindage du circuit d'allumage : **45** | — |

### 3.1 Sources du brochage (vérifié le 2026-12-19)

Chaque broche utilisée par la carte a été confirmée par **au moins deux** des sources suivantes, qui concordent sur toutes les lignes des tables §3 et §4 :

- **Bentley Publishers, *BMW 3 Series (E36) Service Manual 1992–1998***, §130 « Fuel Injection », Tables i et j (affectation des broches ECM, Motronic 3.3.1) — repris dans la fiche « BMW E36 M50 DME pinout cheat sheet » de projekt36 : https://projekt36.com/downloads/e36-m50-dme-pinout-cheat-sheet.pdf
- **Electromotive, *TECm User's Manual v1.0* (2013), §7.4** — carte de remplacement pour boîtiers Motronic 413/506, qui documente le connecteur 88 broches du faisceau d'origine, broche par broche : https://tuning.wales/wiki/revision/12284
- **Contre-vérification : adaptateur rusEFI « BMW Motronic 88 »** (correspondances des broches OEM pour M50TU : injecteurs, bobines, vilebrequin, came, VANOS, 12 V relais principal) : https://rusefi.com/docs/pinouts/bmw88-adapter/

**Broches restées incertaines :**

- **Broche 14** — sources contradictoires : le Bentley (table 3.3.1) la liste comme « entrée débitmètre », le manuel TECm comme « masse capteurs ». Non utilisée par la carte : laissée de côté, ne rien y brancher.
- **Broche 26** — numéro certain (alimentation 12 V du DME), nature débattue : « 12 V permanent, borne 30 » (Bentley) contre « 12 V commuté » (TECm). Sans impact au banc si le F407 est alimenté en 54/56.
- **AUX1 / AUX2** — voir §4.3 : sorties libres du F407, affectation à choisir par Christopher.

**Connectique :** connecteur **femelle 88 broches type Motronic** monté en face arrière ou latérale (branchement direct sur le calculateur, comme dans la voiture) **+ bornier à pince étiqueté en parallèle** (breakout) reprenant chaque ligne, pour intercepter/mesurer facilement — points de test prioritaires : vilebrequin, came, MAP, TPS. Chaque ligne est étiquetée côté PCB (sérigraphie) et côté faisceau.

**Borniers breakout à pince (depuis le 2026-12-19) :** sur le PCB, les borniers breakout **JB1–JB11** sont des **borniers à pince à ressort push-in** (type Phoenix PT 1,5, 3 positions, pas 3,5 mm), et non des borniers à vis : les fils de la prise 88 s'y enfoncent et s'en retirent **sans outil ni soudure**. C'est ce qui permet de **réarranger le brochage en quelques minutes** selon le calculateur testé : **M50 (Bosch Motronic 3.3.1) ou M52 (Siemens MS41) — même prise 88, mais brochages différents**. Les borniers d'alimentation et de CAN dédiés (J1, JCAN1, JCAN2) restent des borniers à vis, inchangés.

**⚠ Adaptation VR :** le signal Ardu-Stim est un carré logique 5 V ; l'entrée vilebrequin du F407 passe par un conditionneur VR type MAX9926 qui attend un signal différentiel alternatif. **Ne jamais brancher le carré en direct** : l'étage d'adaptation (atténuation / mise en forme) est prévu au dossier simulateur, son **schéma exact est à confirmer**, et le signal doit être **validé à l'oscilloscope** avant tout branchement.

**EGT — hors carte :** les 6 entrées thermocouple type K du F407 (MAX31855) se testent avec le simulateur thermocouple externe du banc, déplacé de canal en canal via les connecteurs mini-K. Le simulateur sort en **millivolts** : ne jamais injecter de 5 V ni une sortie de potentiomètre sur une entrée EGT. Rien de l'EGT n'est intégré à ce PCB.

**CAN :** le bus CAN du F407 a sa propre section de banc, détaillée en **§3.2** (reprise CAN-H/CAN-L sur le bornier, terminaisons 120 Ω JP-CAN-TERM, afficheur Gauge.S et adaptateur CANable). Objectif de la section cliquetis : valider les **2 sorties auxiliaires 0-5 V séparées** du F407 (une par capteur) et la diffusion des niveaux/pic/alerte en CAN dashboard.

### 3.2 Bus CAN de banc (bloc 7 du schéma)

Le Motronic M50 d'origine n'a **pas de bus CAN** : le CAN est une fonction du calculateur F407 (transceiver **SN65HVD230**), qui diffuse ses données en **« CAN dashboard » au format Speeduino** (régime, MAP, températures, niveaux/pic/alerte cliquetis…). Il sort donc sur des **broches libres du connecteur 88** — les sorties libres AUX1/AUX2 (§4.3) sont les candidates naturelles — **ou directement sur le bornier**. L'affectation définitive est **à figer au routage** (voir §8).

| Élément | Détail |
|---|---|
| Reprise du bus | CAN-H / CAN-L reprises depuis le calculateur sur le **bornier à pince étiqueté** (breakout JB6, en parallèle du connecteur 88) ; **paire torsadée** entre la carte et les appareils de banc |
| Terminaisons | **120 Ω commutable par cavalier (JP-CAN-TERM)** à **chaque extrémité** du bus de banc. **Consigne : terminaison activée côté carte si le calculateur est en bout de ligne** — un bus CAN sain compte exactement deux terminaisons de 120 Ω, une à chaque bout |
| Branchement n°1 — **Gauge.S (Sorek)** | Afficheur CAN de banc : alimentation **12 V banc + masse + CAN-H / CAN-L**. Il affiche **en direct** les données CAN dashboard du calculateur pendant les essais (le protocole CAN Speeduino est reconnu nativement). Bonus : il peut **enregistrer le trafic CAN brut sur sa carte SD** et se consulter en **WiFi depuis un téléphone** → sniffing de base **sans PC** |
| Branchement n°2 — **CANable (USB-CAN)** | Sniffing et analyse fine des trames (décodage, enregistrement long) — **nécessite un PC** (logiciel SavvyCAN). Déjà au panier AliExpress (voir SPEC §3.1) |

Le Gauge.S est un appareil de banc **externe** (hors carte, et hors panier actuel) : il ne fait pas partie du PCB, il se branche sur le bus comme dans la voiture.

---

## 4. Retours du calculateur : injecteurs et allumage

Sens : **ECU → SIM**. Affichage physique des LED **dans l'ordre d'allumage 1-5-3-6-2-4** (de gauche à droite sur la façade), pour repérer un phasage faux d'un coup d'œil.

### 4.1 Injecteurs (×6) — LED + charge réelle commutable

Canal type (répété 6 fois) : `+12V_PWR` → LED + résistance série → nœud `INJn` ← sortie injecteur du calculateur (**commande par la masse**, low-side). Le cavalier **JP-INJn** branche la **résistance ciment 15 Ω / 10 W** en parallèle de l'ensemble LED (voir réglages §6).

| Position d'affichage | Canal | Broche Motronic 88 | Charge |
|---|---|---|---|
| 1 | INJ1 | **33** | LED + ciment 15 Ω / 10 W via JP-INJ1 |
| 2 | INJ5 | **3** | LED + ciment 15 Ω / 10 W via JP-INJ5 |
| 3 | INJ3 | **31** | LED + ciment 15 Ω / 10 W via JP-INJ3 |
| 4 | INJ6 | **4** | LED + ciment 15 Ω / 10 W via JP-INJ6 |
| 5 | INJ2 | **32** | LED + ciment 15 Ω / 10 W via JP-INJ2 |
| 6 | INJ4 | **5** | LED + ciment 15 Ω / 10 W via JP-INJ4 |

La résistance série de LED (valeur indicative ~330 Ω-1 kΩ selon rail) est **à confirmer au routage**.

### 4.2 Allumage (×6) — LED uniquement

Canal type (répété 6 fois) : broche `IGNn` → résistance série + LED → `GND_SIG`. **LED uniquement : jamais de vraie bobine ni de charge résistive sur les sorties allumage.** La polarité exacte des sorties allumage du F407 (sens du courant LED) est **à confirmer**.

| Position d'affichage | Canal | Broche Motronic 88 |
|---|---|---|
| 1 | IGN1 | **50** |
| 2 | IGN5 | **25** |
| 3 | IGN3 | **52** |
| 4 | IGN6 | **24** |
| 5 | IGN2 | **51** |
| 6 | IGN4 | **23** |

### 4.3 LED auxiliaires (même principe que les canaux IGN : LED + résistance série)

| Canal | Rôle | Broche Motronic 88 |
|---|---|---|
| FP | Pompe à essence (commande du relais de pompe) | **1** |
| IDLE | Ralenti (PWM) — la vanne d'origine a **deux commandes** : fermeture et ouverture | **2** (fermeture) + **29** (ouverture) |
| MIL | Voyant moteur / check | **8** |
| AUX1 | Sortie libre (relais divers F407) | **à confirmer** — affectation libre sur le F407 ; broches de sorties d'origine candidates : **36** (électrovanne purge EVAP), **48** (relais compresseur de clim), **7** (solénoïde VANOS) |
| AUX2 | Sortie libre (relais divers F407) | **à confirmer** — idem AUX1 |

Option **non tranchée** (SPEC §6) : mini-relais 5 V en parallèle des LED pompe et check pour le retour sonore.

---

## 5. Section cliquetis — AD9833

| Élément | Détail |
|---|---|
| Module | CJMCU-9833 (AD9833 DDS), alimenté en `+5V` / `GND_SIG` |
| Commande | Bus SPI depuis le Nano (SDATA, SCLK, FSYNC) — **brochage exact à confirmer** (voir §8) |
| Signal | Sinus réglable **5 à 15 kHz** (zone de résonance cliquetis du M50) |
| Sorties | 2 sorties, une par capteur de cliquetis d'origine du calculateur, chacune avec son **atténuateur / potentiomètre de niveau** |
| Réglage | Le conditionnement du F407 attend des niveaux faibles : **démarrer au minimum, monter progressivement** |
| Option non tranchée | 1 module commuté sur les 2 sorties (schéma dessiné) **ou** 2e module AD9833 pour 2 voies simultanées à fréquences différentes (+~11 €) |

---

## 6. Alimentation et protections

| Élément | Détail |
|---|---|
| J1 | Bornier d'entrée 12 V — alimentation de banc **à courant limité**, banc uniquement, aucun branchement au véhicule |
| F1 | Fusible lame **3 A** en série dès l'entrée (porte-fusible en ligne : retiré du panier le 2026-12-18, **à racheter ou à câbler en ligne**) |
| D1 | Diode de protection contre l'inversion de polarité |
| F2 | Polyfuse sur le rail puissance |
| Régulateur 5 V | Rail `+5V` propre pour Nano, potentiomètres et logique ; polyfuse ou fusible sur le rail 5 V ; **type de régulateur à confirmer** |
| Masses | `GND_SIG` / `GND_PWR` séparées, réunies en **un point unique** côté potentiomètres |

---

## 7. Réglages des cavaliers

| Cavalier | Positions | Réglage par défaut / usage |
|---|---|---|
| **JP-LVL** (niveau sorties vilebrequin/came) | **5 V** / 12 V | **5 V par défaut.** 12 V seulement si un futur calculateur l'exige. Ne change rien à l'obligation d'adaptation VR avant l'entrée MAX9926. |
| **JP-INJ1 … JP-INJ6** (un par injecteur) | Ouvert = **LED seule** / Fermé = **LED + charge ciment 15 Ω** | Démarrer en **LED seule** (débogage doux). Fermer un par un pour valider les drivers en courant réel (≈ impédance d'un injecteur haute impédance 12-16 Ω). Les résistances ciment chauffent en charge : aérations du boîtier à prévoir. |
| **Atténuateurs KNK1 / KNK2** (potentiomètres, pas des cavaliers) | Niveau continu | **Minimum à la mise en route**, montée progressive uniquement. |
| **POT_RPM** (A0) | Continu | Régime moteur simulé ; doublé par l'interface PC Ardu-Stim (fixe ou balayage). |
| **JP-CAN-TERM** (×2, bus CAN de banc) | Ouvert = pas de terminaison / Fermé = **120 Ω** branchée entre CAN-H et CAN-L | Une terminaison à **chaque extrémité** du bus ; côté carte, fermer si le calculateur est en bout de ligne (voir §3.2). |

---

## 8. Points laissés « à confirmer » (aucune donnée dans la spec)

1. **Broches Motronic 88 résiduelles** : le brochage M3.3.1 est rempli et croisé (§3.1) ; restent ouverts : la broche **14** (sources contradictoires, non utilisée), la nature exacte de la broche **26** (12 V permanent ou commuté — numéro certain), et l'affectation des sorties libres **AUX1/AUX2** du F407 (candidates : 36, 48, 7).
2. **Brochage SPI exact de l'AD9833** : SDATA/SCLK supposés sur le SPI matériel du Nano (D11/D13) mais non écrits dans la spec ; **broche FSYNC à affecter** (D10 est réservée à la 2e came).
3. **Schéma de l'étage d'adaptation VR** (atténuation / mise en forme avant le MAX9926) : principe imposé par la spec, valeurs et topologie non fournies.
4. **Type du régulateur 5 V** (linéaire ou découpage) et valeur du polyfuse du rail 5 V.
5. **Valeurs des résistances série des LED** (indicatives sur le schéma, à figer au routage selon le rail utilisé par canal).
6. **Polarité exacte des sorties allumage du F407** pour le sens de branchement des LED IGN.
7. **Alimentation du calculateur par le banc** (+12V/+5V via le connecteur 88) : la spec ne dit pas si le F407 est alimenté par le simulateur ou par une alimentation séparée.
8. **Décisions ouvertes de la SPEC §6** impactant le schéma : option mini-relais sonores (pompe/check), 1 ou 2 modules AD9833, source du connecteur 88 broches (récupération ou neuf).
9. **Affectation définitive des broches CAN du connecteur 88** : le CAN du F407 (absent du Motronic d'origine) sortira sur des broches libres (candidates : AUX1/AUX2) ou uniquement sur le bornier — à figer au routage (voir §3.2). L'afficheur **Gauge.S** du banc est déjà en possession de Christopher (deux exemplaires : une ancienne et une récente version), aucun achat à prévoir.

---

## 9. Procédure de mise en route au banc

Extraite du plan de fabrication et de test de la SPEC (§5) — **banc uniquement, aucun moteur, aucune vraie bobine, aucun vrai injecteur branché** tant que toutes les étapes ne sont pas validées.

1. **Avant toute alimentation** : double vérification du câblage 88 broches ; JP-LVL sur **5 V** ; JP-INJ1…6 **ouverts** (LED seules) ; atténuateurs cliquetis au **minimum** ; alimentation de banc **limitée en courant** avec **fusible 3 A** en série.
2. **Alimentation seule** : mettre sous tension le simulateur sans le calculateur ; contrôler le rail +5V, la consommation, et que rien ne chauffe.
3. **Nano / Ardu-Stim** : flasher le firmware depuis l'interface PC officielle, motif **60-2** ; vérifier le réglage de régime par le potentiomètre A0 et par l'interface PC.
4. **Signaux à vide (oscilloscope FNIRSI)** : forme et amplitude du 60-2 et de la came, synchronisation des deux, plages 0-5 V de chaque potentiomètre capteur (TPS, MAP, IAT, CLT, O2, spare), sinus AD9833 de 5 à 15 kHz sur les 2 sorties.
5. **Adaptation VR** : vérifier à l'oscilloscope le signal **après** l'étage d'adaptation avant de le présenter à l'entrée VR du calculateur.
6. **Branchement calculateur** : raccorder le F407 via le connecteur 88 broches ; démarrage à régime faible ; vérifier dans **TunerStudio** que le calculateur voit régime, TPS, MAP, IAT, CLT et lambda simulés, **sans perte de synchro**.
7. **Test des sorties** : LED INJ/IGN dans l'ordre **1-5-3-6-2-4** d'abord en LED seules, puis fermer les JP-INJ un par un pour passer en charge réelle ; vérifier pompe, ralenti, check ; sorties auxiliaires cliquetis 0-5 V ; trames CAN dashboard affichées **en direct sur le Gauge.S** et contrôlées en analyse fine au CANable (terminaisons JP-CAN-TERM fermées aux deux extrémités du bus) ; entrées EGT une par une au simulateur thermocouple (millivolts).
8. **Balayage et cas limites** : balayage de régime montée/descente, perte de came simulée, TPS/MAP aux extrêmes, coupure capteur — le calculateur doit réagir comme prévu.

---

*Firmware Ardu-Stim : projet open source de la communauté Speeduino — mention conservée pour la partie firmware uniquement. La carte, ce schéma et son câblage sont la conception originale de Christopher Kraemer (KRAEMER_PERF).*

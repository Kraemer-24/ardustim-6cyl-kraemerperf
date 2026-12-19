# Notice de montage — ArduStim 6 cylindres full sequential

**Conception : Christopher Kraemer — KRAEMER_PERF**
Notice v1 — 2026-12-19. Elle accompagne le schéma de principe v1 ([`hardware/schema-cablage.svg`](../hardware/schema-cablage.svg)) et les tables de câblage ([`hardware/SCHEMA.md`](../hardware/SCHEMA.md)).
Licence du matériel : CERN-OHL-S v2 (voir [`LICENSE`](../LICENSE)). Le firmware Ardu-Stim reste sous sa propre licence (voir §2.2).

> Cette notice décrit le montage d'un **simulateur de banc**. À chaque étape, le bloc du schéma concerné et la section de `SCHEMA.md` à consulter sont indiqués. En cas de doute entre la notice et `SCHEMA.md`, c'est `SCHEMA.md` qui fait foi pour le câblage.

---

## 1. Présentation

Ce simulateur génère tous les signaux qu'un moteur BMW M50 envoie à son calculateur, pour tester au banc un calculateur **Speeduino STM32F407** maison (prise Motronic 88 broches, application E36 turbo) — sans moteur, sans risque, avant tout branchement sur la voiture.

Il fait trois choses :

1. **Il génère les signaux de rotation** : vilebrequin (roue **60-2**) et arbre à cames, produits par un Arduino Nano sous firmware Ardu-Stim. Le signal de came est **obligatoire** : sans lui, le calculateur reste en semi-séquentiel.
2. **Il simule les capteurs** par potentiomètres 0-5 V : régime (RPM), papillon (TPS), pression collecteur (MAP), températures d'air (IAT) et d'eau (CLT), lambda large bande (O2), plus des voies libres.
3. **Il visualise les réponses du calculateur** : 12 LED (6 injecteurs + 6 allumages) affichées dans l'**ordre d'allumage 1-5-3-6-2-4**, avec **charges réelles commutables** sur les injecteurs (résistances ciment 15 Ω / 10 W) pour valider les drivers en courant réel. LED auxiliaires : pompe à essence, ralenti, voyant moteur, 2 sorties libres.

Sections complémentaires intégrées au schéma :

- **Cliquetis** : module DDS **AD9833** (sinus réglable 5-15 kHz) à **deux sorties**, une par capteur de cliquetis d'origine.
- **Bus CAN de banc** : reprise CAN-H / CAN-L du calculateur pour un afficheur **Gauge.S** (déjà en possession, voir §4) et un adaptateur **CANable** (sniffing).
- **EGT** : les entrées thermocouple du calculateur se testent avec un simulateur type K **externe** (hors carte, voir §6.9).

Le calculateur se branche comme dans la voiture, sur le **connecteur femelle Motronic 88 broches**, doublé d'un **bornier à vis étiqueté** (breakout) pour mesurer et intercepter chaque ligne.

**Documents à avoir sous les yeux pendant le montage :**

| Document | Contenu |
|---|---|
| [`hardware/schema-cablage.svg`](../hardware/schema-cablage.svg) | Le schéma dessiné, en 7 blocs |
| [`hardware/SCHEMA.md`](../hardware/SCHEMA.md) | Tables de câblage, brochages, réglages des cavaliers, points « à confirmer » (§8) |
| [`docs/SPEC.md`](SPEC.md) | Le cahier des charges complet |
| [`BOM.md`](../BOM.md) | La liste du matériel et son statut (stock / panier / à ajouter) |

---

## 2. Avertissements — à lire avant de toucher un fer à souder

### 2.1 Sécurité électrique et d'usage

- **Usage banc uniquement.** Aucun branchement au véhicule, aucun moteur en prise directe avec le simulateur.
- **Ne jamais brancher ni débrancher à chaud.** Toute connexion ou déconnexion (connecteur 88 broches, borniers, cavaliers, modules) se fait **alimentation coupée**. Un connecteur 88 broches manipulé sous tension peut envoyer du 12 V sur une entrée 5 V et détruire le calculateur ou la carte.
- Alimentation de banc **limitée en courant**, avec un **fusible 3 A en série** dès l'entrée, **à chaque session** — sans exception.
- **Aucune vraie bobine, aucun vrai injecteur** branché sur les sorties tant que toutes les validations de la §7 ne sont pas passées. Les sorties allumage restent **LED uniquement**, définitivement.
- Les **résistances ciment de charge chauffent** en fonctionnement réel : ne pas les toucher en charge, prévoir les aérations du boîtier, ne rien poser dessus.
- Entrées **EGT (thermocouple)** : **millivolts uniquement**. Ne jamais y appliquer 5 V ni une sortie de potentiomètre.
- Section **cliquetis** : démarrer le niveau AD9833 **au minimum**, monter progressivement.

### 2.2 Le piège de la broche 59

> ⚠️ **Broche 59 du connecteur 88 : c'est une SORTIE du calculateur** (alimentation +5 V des capteurs d'origine), **pas une entrée**.
> **Ne jamais y injecter le +5 V du simulateur.** Les potentiomètres de la carte sont alimentés par le rail +5 V propre du simulateur, et par rien d'autre. Voir `SCHEMA.md` §3, ligne `+5V`.

### 2.3 Adaptation VR obligatoire

Le signal vilebrequin d'Ardu-Stim est un **carré logique 5 V**. L'entrée vilebrequin du calculateur F407 passe par un conditionneur VR type **MAX9926** qui attend un signal différentiel alternatif. **Ne jamais brancher le carré en direct** : passer par l'étage d'adaptation prévu (atténuation / mise en forme), et **valider la forme du signal à l'oscilloscope avant** de le présenter au calculateur (voir §6.4 et §7, contrôle n°5). Le schéma exact de cet étage est un point « à confirmer » (`SCHEMA.md` §8.3) : ne pas improviser le branchement sans l'avoir figé.

### 2.4 Motronic 3.3.1 ≠ 3.1

Le brochage de cette notice est celui du **Motronic 3.3.1 du M50B25TU (avec VANOS)**. Le Motronic **3.1** du M50 sans VANOS a des broches différentes (vilebrequin en 67/68 au lieu de 16/43, injecteurs et bobines permutés). Vérifier la référence du faisceau/calculateur avant tout câblage du connecteur 88.

### 2.5 Points « à confirmer »

Le schéma v1 comporte des points volontairement laissés ouverts, listés dans `SCHEMA.md` §8 (brochage SPI exact de l'AD9833 et broche FSYNC, schéma de l'adaptation VR, type de régulateur 5 V, valeurs des résistances série des LED, polarité des sorties allumage, affectation AUX1/AUX2 et des broches CAN, alimentation du calculateur par le banc ou séparée). **Ne pas câbler un point « à confirmer » en devinant** : le figer d'abord, le noter dans `SCHEMA.md`, puis monter.

---

## 3. Outillage nécessaire

| Outil | Usage dans ce montage |
|---|---|
| Fer à souder + étain | Soudure des composants traversants (soudure à la main prévue, pas d'assemblage PCBA) |
| Alimentation de banc réglable, **limitée en courant** | Alimentation 12 V du simulateur et contrôles à vide |
| Multimètre | Contrôles de rails, continuités, résistance du bus CAN (§7) |
| Oscilloscope (FNIRSI DSO510 — au panier, voir §4) | Validation de **tous** les signaux : 60-2, came, adaptation VR, sinus AD9833 |
| PC (Windows / Mac / Linux) | Interface Ardu-Stim (flash du firmware, réglage du régime), TunerStudio (lecture du calculateur), SavvyCAN (analyse CAN fine, optionnel) |
| Tournevis, pince coupante, pince à dénuder | Borniers à vis, câblage du faisceau 88 broches |
| Fils de test à pinces crocodile | Liaisons banc ↔ faisceau pendant les essais (au panier) |
| Breadboard MB-102 + fils Dupont | Prototypage avant PCB définitif (au panier) — voir `SPEC.md` §5, étape 2 |

Aucun outil spécial n'est requis au-delà de l'équipement habituel d'un atelier d'électronique auto.

---

## 4. Matériel — ce qui est déjà là, ce qui reste à se procurer

Le détail chiffré est dans [`BOM.md`](../BOM.md). Statut honnête au 2026-12-19 : **rien n'est commandé**. Le panier AliExpress est constitué et coché (125,93 €), en attente d'un feu vert explicite — cette notice ne pousse à aucun achat.

### 4.1 Déjà en stock à l'atelier (ne pas racheter)

| Matériel | Usage |
|---|---|
| **LED** (stock atelier) | 12 voies INJ/IGN + pompe, ralenti, check, sorties libres |
| **Résistances** (stock atelier) | Résistances série des LED (valeurs indicatives ~330 Ω-1 kΩ selon le rail — à figer au routage, `SCHEMA.md` §8.5), atténuateurs, divers |
| **ESP32** (stock atelier, en réserve) | **Non utilisés dans le schéma v1** — gardés en réserve pour un usage futur éventuel ; le cœur du simulateur est l'Arduino Nano du panier |
| **Gauge.S (Sorek) ×2** — déjà en possession | Afficheur CAN de banc : affiche en direct les données « CAN dashboard » du calculateur, enregistre le trafic CAN brut sur carte SD, consultable en WiFi depuis un téléphone (§6.8). Un exemplaire suffit au banc ; le second reste disponible pour la voiture |
| Alimentation de banc à courant limité | Voir §3 |
| Filament PETG (ou ASA) | Boîtier (§6.9) — imprimante Creality K2 Plus, buse 0,6 mm |

### 4.2 Au panier AliExpress — constitué, **non commandé**

Arduino Nano USB-C, module CJMCU-9833 (AD9833), simulateur thermocouple type K, oscilloscope FNIRSI DSO510, adaptateur USB-CAN **CANable**, résistances ciment 10 W / 15 Ω ×10, potentiomètres WH148 10 kΩ ×10, breadboard MB-102 + fils Dupont, fusibles lame 3 A ×10, fils de test pinces crocodile, connecteurs mini-K. (Le kit LED et le kit de résistances du panier restent utiles en appoint du stock atelier.)

> ⚠️ **Porte-fusible absent du panier** : il a été retiré lors du tri du 2026-12-18. À racheter (quelques euros) **ou** fusible câblé en ligne sur le câble d'alimentation du banc (voir §6.1).

### 4.3 À ajouter le moment venu (pas encore au panier)

- **PCB fabriqué (×5)** chez JLCPCB ou PCBWay — seulement une fois le routage figé
- **Connecteur femelle Motronic 88 broches** — récupération sur faisceau donneur ou neuf (à décider, `SPEC.md` §6)
- Borniers à vis 2 et 3 points, potentiomètre **100 kΩ** (CLT) si absent du stock, cavaliers / interrupteurs / entretoises / visserie
- Options non tranchées : mini-relais 5 V « sonores » (pompe + check), 2e module AD9833 pour deux voies de cliquetis simultanées — voir `SPEC.md` §6

---

## 5. Avant de commencer

1. **Lire le schéma en entier** ([`schema-cablage.svg`](../hardware/schema-cablage.svg)) : 7 blocs — ① alimentation, ② Nano + Ardu-Stim, ③ signaux vers calculateur, ④ AD9833 cliquetis, ⑤ retours INJ/IGN + LED + charges, ⑥ connecteur 88 broches + bornier, ⑦ bus CAN de banc.
2. **Imprimer ou garder ouvertes les tables de `SCHEMA.md`** : brochage du Nano (§2), signaux vers le calculateur (§3), retours injecteurs/allumage (§4), réglages des cavaliers (§7).
3. **Figer les points « à confirmer »** qui touchent l'étape du jour (`SCHEMA.md` §8) avant de souder ce qui en dépend.
4. **Ordre de montage imposé** : celui de la §6. Il va du plus sûr (alimentation seule) au plus exposé (calculateur branché). Ne pas inverser : chaque étape se contrôle **avant** de passer à la suivante, et le calculateur n'arrive qu'à l'étape 7.
5. Règle permanente : **tout branchement se fait hors tension**, et chaque première mise sous tension d'une nouvelle configuration suit la procédure de la §7.

---

## 6. Montage étape par étape

### Étape 1 — Section alimentation, vérifiée seule

*Références : schéma bloc ① ; `SCHEMA.md` §1 (nets) et §6.*

1. Câbler l'entrée : bornier **J1** → **fusible lame 3 A (F1)** en série dès l'entrée → **diode D1** de protection contre l'inversion de polarité → **polyfuse F2** sur le rail puissance `+12V_PWR`.
2. Monter le **régulateur 5 V** (type à confirmer, `SCHEMA.md` §8.4) et le rail `+5V` (polyfuse ou fusible sur le rail 5 V).
3. Réaliser la **séparation des masses** : `GND_SIG` (signal) et `GND_PWR` (puissance) séparées sur toute la carte, réunies en **un seul point** (étoile), côté potentiomètres, avant retour à J1. Aucun autre pont entre les deux masses.
4. Si le porte-fusible n'a pas été racheté : câbler le fusible 3 A **en ligne** sur le câble d'alimentation du banc (solution admise, voir §4.2).

**Contrôle avant de continuer** (procédure détaillée en §7, contrôles n°1-2) : rails présents et stables, aucune consommation anormale, rien ne chauffe. **Ne pas monter le reste tant que l'alimentation n'est pas validée seule.**

### Étape 2 — Arduino Nano et firmware Ardu-Stim

*Références : schéma bloc ② ; `SCHEMA.md` §2 ; [`firmware/README.md`](../firmware/README.md).*

1. Monter le Nano (support ou soudure selon le PCB). Raccorder `+5V` et `GND_SIG`.
2. **Chargement du firmware** : le firmware **Ardu-Stim** officiel (projet open source de la communauté Speeduino, https://github.com/speeduino/Ardu-Stim) se téléverse directement depuis l'interface PC officielle. Le firmware n'est ni développé ni redistribué dans ce projet : on l'utilise tel quel.
3. **Réglages pour ce projet** :
   - Motif de roue : **60-2** (roue vilebrequin du M50)
   - **D8** = signal vilebrequin, **D9** = signal came (1 impulsion par cycle), **D10** = réservé 2e came, **non câblé en v1**
   - Régime : potentiomètre sur **A0** (monté à l'étape 3) et/ou interface PC (fixe ou balayage)
4. Prévoir dès maintenant l'**accès USB du Nano sans ouvrir le boîtier** (reflash et interface PC font partie de l'usage normal au banc).

**Contrôle** : le Nano démarre, l'interface PC le reconnaît, le motif 60-2 est sélectionné (§7, contrôle n°3).

### Étape 3 — Potentiomètres capteurs et points de test

*Références : schéma bloc ③ ; `SCHEMA.md` §3 (table des signaux) ; `SPEC.md` §2.3.*

1. Câbler chaque potentiomètre entre `+5V` (rail propre de la carte — **jamais la broche 59**, voir §2.2) et `GND_SIG` ; le curseur donne le signal 0-5 V.
2. Affectations :

| Potentiomètre | Valeur | Signal | Broche Motronic 88 |
|---|---|---|---|
| RPM | 10 kΩ | Régime → entrée A0 du Nano | — (interne) |
| TPS | 10 kΩ | `TPS_SIG` | 73 |
| MAP | 10 kΩ | `MAP_SIG` | 41 (entrée débitmètre d'origine, utilisée pour le MAP) |
| IAT | 10 kΩ | `IAT_SIG` | 77 |
| CLT | **100 kΩ** | `CLT_SIG` | 78 |
| O2 | 10 kΩ | `O2_SIG` | 13 (masse signal : 40) |
| SPARE ×1-2 | 10 kΩ | `SPARE_SIG` | à confirmer (affectation libre sur le F407) |

3. Prévoir un **point de test sur chaque curseur** (accessible à l'oscilloscope sans démontage) : `TP_RPM`, points de test capteurs sur curseurs.
4. Masse capteurs du connecteur : broche **44** (IAT/CLT/TPS) et **28** → `GND_SIG`.

**Contrôle** : chaque curseur balaye proprement de ~0 V à ~5 V (§7, contrôle n°4).

### Étape 4 — Sorties vilebrequin / came et cavalier de niveau

*Références : schéma bloc ③ ; `SCHEMA.md` §2, §3 et §7 (JP-LVL) ; `SPEC.md` §2.1.*

1. Sorties **bufferisées** : D8 → `CRANK_OUT`, D9 → `CAM_OUT`.
2. Cavalier **JP-LVL** : niveau **5 V (par défaut)** ou 12 V. Rester sur **5 V** ; le 12 V ne servirait qu'à un futur calculateur qui l'exigerait.
3. Destinations au connecteur 88 : vilebrequin **broche 16** (signal +), retour VR **broche 43** (−) — paire différentielle d'origine ; came **broche 17** (entrée du capteur à effet Hall d'origine).
4. Points de test `TP_CRANK` et `TP_CAM` accessibles.
5. **Étage d'adaptation VR** entre `CRANK_OUT` et l'entrée MAX9926 du calculateur : obligatoire (§2.3), schéma à figer avant câblage (`SCHEMA.md` §8.3).

**Contrôle** : forme, amplitude et synchronisation du 60-2 et de la came à l'oscilloscope, **puis** forme du signal après l'étage d'adaptation (§7, contrôles n°4-5).

### Étape 5 — Section cliquetis AD9833

*Références : schéma bloc ④ ; `SCHEMA.md` §5 ; `SPEC.md` §2.4.*

1. Monter le module **CJMCU-9833**, alimenté en `+5V` / `GND_SIG`.
2. Commande par le bus **SPI** du Nano (SDATA, SCLK, FSYNC) — **brochage exact et broche FSYNC à confirmer avant câblage** (`SCHEMA.md` §8.2 ; D10 est réservée à la 2e came, elle n'est pas libre pour FSYNC).
3. Signal : **sinus réglable de 5 à 15 kHz** (zone de résonance cliquetis du M50).
4. **Deux sorties atténuées séparées**, chacune avec son potentiomètre de niveau : `KNK1_SIG` → **broche 70** (capteur 1, cylindres 1-2-3), `KNK2_SIG` → **broche 69** (capteur 2, cylindres 4-5-6) ; masse cliquetis / blindages : **broche 71**.
5. Option non tranchée : 1 module commuté sur les 2 sorties (montage décrit ici) ou 2e module pour 2 voies simultanées à fréquences différentes (`SPEC.md` §6).

**Contrôle** : sinus propre de 5 à 15 kHz sur les 2 sorties, niveau réglable, **démarrage au minimum** (§7, contrôle n°4).

### Étape 6 — Retours LED + charges (ordre 1-5-3-6-2-4)

*Références : schéma bloc ⑤ ; `SCHEMA.md` §4 et §7 (JP-INJ) ; `SPEC.md` §2.2.*

**Principe d'affichage** : les LED sont physiquement disposées **dans l'ordre d'allumage 1-5-3-6-2-4**, de gauche à droite, pour repérer un phasage faux d'un coup d'œil. Les tables ci-dessous sont donc données **dans l'ordre d'affichage**, pas dans l'ordre des cylindres.

1. **Injecteurs (×6) — LED + charge commutable.** Canal type : `+12V_PWR` → LED + résistance série → nœud `INJn` ← sortie injecteur du calculateur (**commande par la masse**, low-side). Le cavalier **JP-INJn** branche la **résistance ciment 15 Ω / 10 W** en parallèle de l'ensemble LED.

| Position d'affichage | Canal | Broche 88 | Cavalier |
|---|---|---|---|
| 1 | INJ1 | 33 | JP-INJ1 |
| 2 | INJ5 | 3 | JP-INJ5 |
| 3 | INJ3 | 31 | JP-INJ3 |
| 4 | INJ6 | 4 | JP-INJ6 |
| 5 | INJ2 | 32 | JP-INJ2 |
| 6 | INJ4 | 5 | JP-INJ4 |

Retours de masse des charges → `GND_PWR`.

2. **Allumage (×6) — LED uniquement.** Canal type : broche `IGNn` → résistance série + LED → `GND_SIG`. **Jamais de charge ni de vraie bobine.** Polarité exacte des sorties allumage du F407 : à confirmer avant soudure définitive des LED (`SCHEMA.md` §8.6).

| Position d'affichage | Canal | Broche 88 |
|---|---|---|
| 1 | IGN1 | 50 |
| 2 | IGN5 | 25 |
| 3 | IGN3 | 52 |
| 4 | IGN6 | 24 |
| 5 | IGN2 | 51 |
| 6 | IGN4 | 23 |

3. **LED auxiliaires** (même principe que les canaux allumage) : **FP** pompe à essence → broche **1** ; **IDLE** ralenti → broches **2** (fermeture) et **29** (ouverture) — la vanne d'origine a deux commandes ; **MIL** voyant moteur → broche **8** ; **AUX1 / AUX2** sorties libres → affectation à confirmer (candidates d'origine : 36 purge EVAP, 48 relais clim, 7 VANOS).
4. Résistances série des LED : valeurs indicatives ~330 Ω-1 kΩ selon le rail, **à figer au routage** (`SCHEMA.md` §8.5) — le stock atelier (§4.1) couvre les valeurs courantes.
5. Laisser les **JP-INJ ouverts** (LED seules) pour toute la suite du montage : les charges ne se ferment qu'à l'étape de test dédiée (§7, contrôle n°7), une par une.

**Contrôle** : continuité de chaque canal, sens des LED vérifié un par un avant le premier branchement du calculateur.

### Étape 7 — Connecteur 88 broches et bornier

*Références : schéma bloc ⑥ ; `SCHEMA.md` §3 (table complète), §3.1 (sources du brochage), §4.*

1. Monter le **connecteur femelle 88 broches type Motronic** en face arrière ou latérale (récupération ou neuf — décision `SPEC.md` §6). C'est lui qui reçoit le calculateur, exactement comme dans la voiture.
2. Câbler chaque ligne selon la table de `SCHEMA.md` §3. Points d'attention :
   - **Broche 59 : ne rien injecter** — sortie +5 V du calculateur (§2.2)
   - **Broche 14 : ne rien brancher** — sources contradictoires, ligne non utilisée (`SCHEMA.md` §3.1)
   - Masses puissance **6, 15, 34, 55** → `GND_PWR` ; masses capteurs **44, 28** → `GND_SIG` ; blindage allumage **45**
   - Alimentation du calculateur : broches **54** (12 V relais principal), **56** (12 V après contact), **26** (12 V, nature permanent/commuté débattue — sans impact si le F407 est alimenté en 54/56), commande relais principal **27**. Le choix « calculateur alimenté par le banc ou par une alimentation séparée » est à confirmer (`SCHEMA.md` §8.7) : le figer avant ce câblage.
3. Monter en parallèle le **bornier à vis étiqueté** (breakout) reprenant chaque ligne, avec points de test prioritaires : vilebrequin, came, MAP, TPS.
4. **Étiqueter chaque ligne** des deux côtés : sérigraphie côté PCB, étiquettes côté faisceau.

**Contrôle** : relecture complète du câblage 88 broches, ligne par ligne, **avant** tout branchement (§7, contrôle n°1). C'est le contrôle le plus important de la notice.

### Étape 8 — Bus CAN de banc : Gauge.S et CANable

*Références : schéma bloc ⑦ ; `SCHEMA.md` §3.2 et §7 (JP-CAN-TERM).*

1. Reprendre **CAN-H / CAN-L** depuis le calculateur sur le bornier (en parallèle du connecteur 88) ; câbler le bus en **paire torsadée**. Le Motronic d'origine n'a pas de CAN : sur le F407, le bus sort du transceiver **SN65HVD230** et sortira sur des broches libres du connecteur 88 (candidates : AUX1/AUX2) ou directement sur le bornier — affectation définitive à figer au routage (`SCHEMA.md` §8.9).
2. **Terminaisons** : cavaliers **JP-CAN-TERM** (un par extrémité du bus) = 120 Ω entre CAN-H et CAN-L. Un bus CAN sain compte **exactement deux** terminaisons de 120 Ω, **une à chaque extrémité**. Côté carte, fermer le JP-CAN-TERM local si le calculateur est en bout de ligne.
3. **Branchement n°1 — Gauge.S (déjà en possession, ×2)** : alimentation **12 V banc + masse + CAN-H / CAN-L**. Il affiche en direct le « CAN dashboard » du calculateur (format Speeduino reconnu nativement) et peut enregistrer le trafic CAN brut sur sa carte SD, consultable en WiFi depuis un téléphone — sniffing de base sans PC.
4. **Branchement n°2 — CANable (au panier, non commandé)** : adaptateur USB-CAN pour le sniffing fin et l'analyse des trames sur PC (SavvyCAN).

**Contrôle** : bus éteint, mesurer au multimètre entre CAN-H et CAN-L : **≈ 60 Ω** attendus si les deux terminaisons de 120 Ω sont en place (§7, contrôle n°7).

### Étape 9 — EGT (rappel) et boîtier

*Références : `SPEC.md` §2.5 et §4 ; [`enclosure/README.md`](../enclosure/README.md).*

1. **EGT — hors carte.** Les 6 entrées thermocouple type K du calculateur (MAX31855) se testent avec le **simulateur thermocouple externe** (au panier), déplacé de canal en canal via les connecteurs **mini-K**. Millivolts uniquement (§2.1). Rien de l'EGT n'est intégré au PCB.
2. **Boîtier — après le PCB, jamais avant.** Boîtier fermé en 2 parties (fond + façade vissée), imprimé sur Creality K2 Plus (buse 0,6 mm) en **PETG** (ASA en alternative ; **éviter le PLA** final, il ramollit dès ~55 °C et les charges chauffent).
3. Façade = panneau de commande libellé : potentiomètres **RPM, TPS, MAP, IAT, CLT, O2** (+ SPARE), rangées **INJ 1-6** et **IGN 1-6** numérotées dans l'ordre 1-5-3-6-2-4, pompe, check, sorties libres, interrupteur général, voyant d'alimentation. Fenêtres LED : LED apparentes ou insert translucide diffusant — à trancher au prototypage.
4. Ouvertures : **USB du Nano accessible sans ouvrir**, fenêtre pour les borniers, découpe arrière au gabarit exact du connecteur 88 retenu, sorties cliquetis et points de test accessibles.
5. Structure : entretoises / inserts filetés, pieds antidérapants, **aérations latérales** (charges), façade démontable pour dépannage.
6. Cotes : cible de travail PCB ~160 × 100 mm → boîtier ~175 × 115 × 55 mm, **à figer uniquement sur le PCB réel mesuré en main**. Un prototype de façade en PLA bon marché peut valider les perçages avant l'impression finale.

---

## 7. Première mise sous tension — procédure de contrôle pas à pas

Cette procédure reprend et étoffe la §9 de `SCHEMA.md`. Elle s'applique à la **première** mise en route, puis, dans sa partie applicable, à **chaque première mise sous tension d'une nouvelle configuration**. Banc uniquement : aucun moteur, aucune vraie bobine, aucun vrai injecteur.

### Réglages de départ (avant tout branchement)

| Réglage | Position de départ |
|---|---|
| Alimentation de banc | Tension 12 V, **limitation de courant active**, **fusible 3 A** en série |
| JP-LVL | **5 V** |
| JP-INJ1…JP-INJ6 | **Ouverts** (LED seules) |
| Atténuateurs KNK1 / KNK2 | **Minimum** |
| JP-CAN-TERM | Selon topologie du bus (§6.8) — vérifié au contrôle n°7 |

### Contrôle n°1 — Avant toute alimentation

- [ ] Câblage 88 broches **revérifié ligne par ligne** contre la table de `SCHEMA.md` §3 (c'est le contrôle le plus important)
- [ ] Broche 59 libre de toute injection de +5 V ; broche 14 non câblée
- [ ] Cavaliers et atténuateurs aux positions du tableau ci-dessus
- [ ] Calculateur **non branché**

### Contrôle n°2 — Alimentation seule (simulateur sans calculateur)

- [ ] Mettre sous tension le simulateur seul
- [ ] Rail `+12V_PWR` : ≈ tension de banc (12 V nominal), stable
- [ ] Rail `+5V` : **5 V ± 0,25 V** au multimètre
- [ ] Consommation : faible et stable, cohérente avec le Nano + la logique seuls ; toute consommation élevée ou croissante = **couper et chercher** (court-circuit, diode ou régulateur à l'envers)
- [ ] Rien ne chauffe au toucher après 2 minutes (régulateur, diode, polyfuses)

### Contrôle n°3 — Nano / Ardu-Stim

- [ ] Interface PC officielle : Nano reconnu, firmware Ardu-Stim téléversé ou confirmé présent
- [ ] Motif sélectionné : **60-2**
- [ ] Le potentiomètre **RPM** (A0) fait varier le régime demandé ; le mode fixe / balayage de l'interface PC répond aussi

### Contrôle n°4 — Signaux à vide, à l'oscilloscope (simulateur seul)

- [ ] **Vilebrequin** (`TP_CRANK`) : train d'impulsions 60-2 régulier, **une dent manquante** nette par tour, amplitude ≈ 5 V (JP-LVL sur 5 V)
- [ ] **Came** (`TP_CAM`) : **1 impulsion par cycle** (2 tours vilebrequin), synchronisée avec le repère de dent manquante
- [ ] **Potentiomètres capteurs** : chaque curseur (TPS, MAP, IAT, CLT, O2, SPARE) balaye proprement de **~0 V à ~5 V** sans sauts ni zones mortes franches
- [ ] **Cliquetis** : sinus AD9833 réglable de **5 à 15 kHz** sur les **deux** sorties, niveau réglable à partir de zéro (atténuateurs)

### Contrôle n°5 — Adaptation VR

- [ ] Signal vilebrequin mesuré **après** l'étage d'adaptation VR : forme conforme à ce qu'attend le conditionneur MAX9926 du calculateur (signal différentiel alternatif)
- [ ] **Ne pas passer au contrôle n°6 si ce point n'est pas validé** (§2.3)

### Contrôle n°6 — Branchement du calculateur

- [ ] **Couper l'alimentation**, brancher le calculateur sur le connecteur 88 broches, rallumer
- [ ] Démarrage à **régime faible**
- [ ] Dans **TunerStudio** : le calculateur voit **régime, TPS, MAP, IAT, CLT et lambda simulés**, valeurs cohérentes avec les positions des potentiomètres, et **aucune perte de synchro** (le compteur de pertes de synchro reste à zéro en régime stabilisé)
- [ ] Faire varier chaque potentiomètre : la valeur TunerStudio correspondante suit

### Contrôle n°7 — Sorties du calculateur

- [ ] **LED INJ/IGN** : clignotement dans l'ordre d'affichage **1-5-3-6-2-4**, régulier, sans canal mort ni doublon
- [ ] **Charges réelles** : fermer les **JP-INJ un par un** ; à chaque fermeture, le canal continue de fonctionner et la résistance ciment tiédit progressivement (chaleur franche ou odeur = couper, vérifier le canal)
- [ ] **Auxiliaires** : pompe à essence (FP) active à la mise du contact simulée puis pendant le régime, ralenti (IDLE) et voyant moteur (MIL) cohérents
- [ ] **Cliquetis** : monter les atténuateurs KNK **progressivement** depuis le minimum ; vérifier les 2 sorties auxiliaires 0-5 V du calculateur (une par capteur)
- [ ] **CAN** : alimentation coupée, résistance entre CAN-H et CAN-L ≈ **60 Ω** (deux terminaisons de 120 Ω en parallèle) ; sous tension, les données CAN dashboard s'affichent **en direct sur le Gauge.S** ; analyse fine des trames au CANable si disponible
- [ ] **EGT** : simulateur thermocouple branché sur un canal mini-K à la fois, valeur lue par le calculateur cohérente avec la consigne du simulateur (millivolts uniquement)

### Contrôle n°8 — Balayage et cas limites

- [ ] **Balayage de régime** montée/descente (potentiomètre ou mode sweep de l'interface PC) : pas de perte de synchro, ordre d'allumage stable
- [ ] **Perte de came simulée** : le calculateur réagit comme prévu (repli semi-séquentiel ou défaut, selon sa configuration)
- [ ] **TPS / MAP aux extrêmes** (0 V et 5 V) : pas de comportement incohérent du calculateur
- [ ] **Coupure capteur** (débrancher un signal capteur, hors tension pour le branchement, puis test) : réaction du calculateur conforme à l'attendu

> Si un contrôle échoue : **couper**, noter le symptôme, et passer par le tableau de dépannage (§8). Ne jamais « forcer » en montant le régime ou le niveau de cliquetis.

---

## 8. Dépannage

| Symptôme | Cause probable | Vérification |
|---|---|---|
| Rien ne s'allume, aucun rail | Fusible 3 A fondu, diode D1 à l'envers, limitation de courant de l'alimentation trop basse | Contrôler F1, le sens de D1, le réglage de l'alimentation de banc ; mesurer à J1 (§6.1) |
| Le rail +5 V est absent ou s'effondre | Régulateur 5 V en défaut ou mal câblé, court-circuit sur le rail +5 V, polyfuse 5 V ouvert | Débrancher les consommateurs un par un (Nano, AD9833) ; type de régulateur : point « à confirmer » §8.4 de `SCHEMA.md` |
| Le Nano n'est pas reconnu par le PC | Câble USB données/charge seul, firmware non téléversé | Changer de câble USB, retéléverser depuis l'interface PC officielle (§6.2) |
| Pas de signal vilebrequin à l'oscilloscope | Motif non sélectionné, D8 mal câblé, buffer de sortie en défaut | Vérifier le motif **60-2** dans l'interface, le câblage D8 → `CRANK_OUT`, mesurer en sortie de buffer (`TP_CRANK`) |
| Signal vilebrequin présent, came absente | D9 non câblé ou motif sans came sélectionné | Câblage D9 → `CAM_OUT` ; motif avec came dans l'interface — sans came, pas de full sequential |
| Le calculateur perd la synchro | Adaptation VR absente ou incorrecte, niveau JP-LVL inadapté, masse signal bruitée | **Ne pas brancher en direct** : valider le signal après l'étage d'adaptation (§7 n°5) ; JP-LVL sur 5 V ; vérifier le point unique de masse `GND_SIG`/`GND_PWR` |
| Le calculateur ne voit pas le régime alors que le 60-2 est propre | Signal présenté sur la mauvaise broche, ou confusion Motronic 3.1 / 3.3.1 | Vilebrequin **16 (+) / 43 (−)** en 3.3.1 (§2.4) ; revérifier la table §3 de `SCHEMA.md` |
| Un potentiomètre capteur ne fait pas varier la valeur dans TunerStudio | Curseur câblé sur la mauvaise broche, potentiomètre alimenté par la broche 59, masse capteur absente | Broches : TPS 73, MAP 41, IAT 77, CLT 78, O2 13 ; alimentation par le rail +5 V de la carte **uniquement** (§2.2) ; masse capteurs broche 44 → `GND_SIG` |
| La température d'eau simulée (CLT) réagit à peine | Potentiomètre 10 kΩ monté à la place du 100 kΩ | CLT = **100 kΩ** (§6.3) |
| Aucune LED INJ/IGN ne s'allume | Calculateur non alimenté ou non synchronisé, LED à l'envers | Vérifier d'abord la synchro dans TunerStudio (§7 n°6), puis le sens des LED canal par canal (§6.6) |
| L'ordre d'allumage affiché est faux (ex. deux canaux permutés) | Permutation au câblage des retours (fréquent entre Motronic 3.1 et 3.3.1) | Tables §4.1/§4.2 de `SCHEMA.md` : INJ 33/3/31/4/32/5 et IGN 50/25/52/24/51/23 **dans l'ordre d'affichage 1-5-3-6-2-4** |
| Une LED INJ s'éteint quand on ferme son cavalier de charge | Court-circuit ou ciment défectueuse sur le canal, driver du calculateur en protection | Ouvrir le cavalier, mesurer la résistance ciment (**≈ 15 Ω** attendus), inspecter le canal |
| Les résistances ciment chauffent fort | Fonctionnement prolongé en charge réelle — partiellement normal ; anormal si un seul canal surchauffe seul | Vérifier le rapport cyclique du canal concerné ; aérations du boîtier ; ne pas laisser en charge sans surveillance |
| Pas de réaction au cliquetis simulé | Atténuateurs au minimum, sinus hors plage, SPI/FSYNC de l'AD9833 non figé | Niveau KNK monté progressivement ; sinus **5-15 kHz** confirmé à l'oscilloscope ; brochage SPI/FSYNC : point « à confirmer » §8.2 de `SCHEMA.md` |
| Aucune donnée sur le Gauge.S | Bus CAN non alimenté, terminaisons absentes ou en trop, CAN-H/CAN-L inversés, broches CAN du connecteur 88 non affectées | Résistance du bus éteint ≈ **60 Ω** ; paire torsadée ; affectation CAN : point « à confirmer » §8.9 de `SCHEMA.md` ; §6.8 |
| Le Gauge.S affiche des valeurs incohérentes | Format CAN dashboard non conforme, débit du bus différent | Contrôler les trames brutes (enregistrement SD du Gauge.S, ou CANable + SavvyCAN) et la configuration d'émission CAN du calculateur |
| Une entrée EGT lit n'importe quoi | 5 V ou signal de potentiomètre appliqué sur l'entrée thermocouple (peut endommager le MAX31855) | **Millivolts uniquement**, simulateur type K externe via mini-K (§6.9) |

---

## 9. Récapitulatif des réglages

Le tableau complet des cavaliers (JP-LVL, JP-INJ1…6, JP-CAN-TERM, atténuateurs KNK, POT_RPM) est dans `SCHEMA.md` §7. Les positions de départ sûres sont celles du tableau d'ouverture de la §7 de cette notice.

## 10. État du projet et limites de cette notice

- Schéma de principe **v1 livré** et brochage Motronic 3.3.1 **croisé entre sources** (`SCHEMA.md` §3.1) ; **PCB non routé** : cette notice décrit le montage de la carte une fois le PCB fabriqué, et le prototypage breadboard qui le précède (`SPEC.md` §5).
- Les points « à confirmer » de `SCHEMA.md` §8 restent ouverts : ils doivent être figés **avant** les étapes qui en dépendent, et la notice sera mise à jour avec eux.
- **Rien n'est commandé** à la date de cette notice : le panier AliExpress (125,93 €) attend un feu vert explicite.

---

*Conception originale : Christopher Kraemer — KRAEMER_PERF. Matériel sous licence CERN-OHL-S v2. Firmware Ardu-Stim : projet open source de la communauté Speeduino, utilisé tel quel sous sa propre licence — mention conservée pour la partie firmware uniquement.*

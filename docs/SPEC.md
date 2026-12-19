# Simulateur moteur 6 cylindres full sequential + boîtier 3D — conception KRAEMER_PERF

Préparé le 2026-12-18. **Rien commandé, rien acheté.** Ce dossier sert de base de décision avant toute commande.

Objectif : un banc de test propre et durable pour le calculateur Speeduino STM32F407 maison de l'E36 turbo (M50, prise Motronic 88 broches). La carte de simulation est une **conception originale de Christopher Kraemer (KRAEMER_PERF)**, dessinée pour son cas : **6 cylindres en full sequential**, section cliquetis, et **boîtier imprimé 3D** sur sa Creality K2 Plus.

---

## 1. Principe

### Le principe Ardu-Stim (firmware)
La génération des signaux de rotation repose sur le firmware **Ardu-Stim** (projet open source de la communauté Speeduino, licence propre). Il tourne sur un **Arduino Nano** et génère les signaux qu'un calculateur attend d'un moteur réel :

- **Broche 8 du Nano = signal vilebrequin** (roue 60-2 dans notre cas)
- **Broche 9 = signal arbre à cames** (indispensable pour le full sequential : sans came, le calculateur reste en semi-séquentiel)
- **Broche 10 = 2e came** (libre chez nous, prévue pour les motifs double came)
- Régime réglable par potentiomètre (sur l'entrée A0), en valeur fixe ou en balayage, via l'interface PC Ardu-Stim (Windows/Mac/Linux, firmware téléversable directement depuis l'interface pour les Nano)

Source : dépôt officiel https://github.com/speeduino/Ardu-Stim

Autour du Nano, la carte de simulation ajoute :
- Des **potentiomètres** qui simulent les capteurs analogiques (TPS, MAP, IAT, CLT, O2/lambda) en 0-5 V
- Des **LED** branchées sur les sorties du calculateur testé (injecteurs, allumage, pompe, ralenti…) pour voir en direct ce que le calculateur commande, et vérifier l'ordre d'allumage **1-5-3-6-2-4**
- Des **borniers à vis** pour un câblage propre et réversible

### La carte de Christopher (conception originale)
La carte elle-même est dessinée par Christopher, pour son calculateur et son atelier. Ses choix de conception :

- **12 voies de visualisation : 6 INJ + 6 IGN**, sérigraphiées dans l'ordre d'allumage 1-5-3-6-2-4
- **Section cliquetis** par module AD9833, à **2 sorties** (une par capteur d'origine)
- **Charges réelles injecteurs commutables** (résistances ciment 15 Ω) : les circuits LED seuls sont à faible courant et ne valident pas les drivers en charge — d'où les vraies charges, voir §3
- **Connecteur dédié vers le faisceau Motronic 88 broches**, comme dans la voiture
- Potentiomètres capteurs 0-5 V, LED + borniers à vis pour un câblage propre et réversible
- Alimentation 12 V / 5 V protégée par **polyfuses**, sorties vilebrequin/came **bufferisées, niveau sélectionnable 5 V / 12 V**
- Potentiomètre **CLT en 100 kΩ** (la sonde de température d'eau a une plage de résistance très large, d'où la valeur différente des autres potentiomètres 10 kΩ)
- **Boîtier 3D fermé** avec façade libellée (voir §4)

---

## 2. Cahier des charges

### 2.1 Génération des signaux de rotation
- Arduino Nano (USB-C, déjà au panier) sous firmware Ardu-Stim officiel
- Motif principal : **60-2** (roue du M50) ; autres motifs disponibles dans le firmware si besoin futur
- Sortie vilebrequin : broche 8 ; sortie came : broche 9 (1 impulsion par cycle, synchronisée) ; broche 10 libre/réservée
- Étage de sortie bufferisé, niveau **5 V par défaut** ; prévoir un cavalier 5 V / 12 V si un futur calculateur l'exige
- ⚠️ **Adaptation VR obligatoire** : le signal Ardu-Stim est un carré 5 V logique. L'entrée vilebrequin du calculateur F407 passe par un conditionneur VR type MAX9926 qui attend un signal différentiel alternatif. Ne pas brancher le carré 5 V en direct sans l'étage d'adaptation prévu au dossier simulateur (atténuation / mise en forme), et valider à l'oscilloscope avant tout branchement.
- Réglage du régime : potentiomètre dédié RPM (entrée A0 du Nano) + contrôle par l'interface PC (fixe ou balayage)

### 2.2 Visualisation des sorties du calculateur (le cœur de la carte)
- **6 LED INJ 1 à 6** + **6 LED IGN 1 à 6**, sérigraphie dans l'ordre d'allumage **1-5-3-6-2-4** pour repérer d'un coup d'œil un phasage faux
- LED supplémentaires : pompe à essence, ralenti (PWM), voyant moteur/check, + 2 sorties libres (relais divers du F407)
- Option : **mini-relais 5 V en parallèle des LED** principales (pompe, check) pour le retour sonore — à trancher (§6)
- **Charges réelles injecteurs** : emplacements pour 6 résistances ciment **10 W / 15 Ω** (≈ impédance d'un injecteur haute impédance 12-16 Ω), commutables par cavaliers : position LED seule (débogage doux) ou LED + charge (validation des drivers en courant réel). **Bobines : LED uniquement au banc**, jamais de vraies bobines ni de charge résistive sur les sorties allumage.

### 2.3 Simulation des capteurs (potentiomètres façade)
Chaque potentiomètre sort une tension 0-5 V propre, avec point de test accessible à l'oscilloscope :
- **RPM** (régime, voir 2.1)
- **TPS** (papillon)
- **MAP** (pression collecteur — critique sur un turbo)
- **IAT** (température d'air)
- **CLT** (température d'eau — potentiomètre **100 kΩ** retenu pour couvrir la courbe de la sonde)
- **O2 / lambda** (signal large bande simulé 0-5 V ; pas de lambda d'origine sur le projet F407, large bande uniquement)
- 1 à 2 potentiomètres **libres** (pression d'huile, pression carburant, ou spare)

### 2.4 Section cliquetis
- Module **DDS AD9833** (déjà au panier) générant un **sinus réglable de 5 à 15 kHz**, zone de résonance cliquetis du M50
- **2 sorties** (une par capteur de cliquetis d'origine), niveau réglable par potentiomètre/atténuateur : le conditionnement du F407 attend des niveaux faibles, on démarre au minimum et on monte progressivement
- Objectif : valider les **2 sorties auxiliaires 0-5 V séparées** du calculateur (une par capteur) et la diffusion des niveaux/pic/alerte en **CAN dashboard** (vérifiable avec le CANable du panier)
- Option : un 2e module AD9833 pour générer les 2 voies en même temps avec des fréquences différentes (à trancher, §6)

### 2.5 EGT (rappel, hors PCB principal)
- Les 6 entrées EGT du F407 (MAX31855) se testent avec le **simulateur thermocouple type K** du panier (24,19 €), déplacé de canal en canal via les connecteurs **mini-K**
- Le simulateur sort en **millivolts** : ne jamais injecter de 5 V ni de tension d'un potentiomètre sur une entrée thermocouple
- Pas d'intégration EGT sur ce PCB : le simulateur thermocouple reste un appareil séparé du banc

### 2.6 Connecteur vers le calculateur
- Sortie principale : **connecteur 88 broches femelle type Motronic** (récupération sur un faisceau d'origine ou neuf) monté en face arrière ou latérale, pour brancher le simulateur directement sur la prise du calculateur F407, exactement comme dans la voiture
- Alternative/complément : borniers à vis + fils étiquetés (breakout) pour les signaux qu'on veut intercepter ou mesurer facilement (points de test vilebrequin, came, MAP, TPS)
- Chaque ligne étiquetée côté PCB (sérigraphie) et côté faisceau

### 2.7 Alimentation et protections
- Entrée **12 V** depuis l'alimentation de banc de Christopher (courant limité), **fusible 3 A en série** dès l'entrée (fusibles déjà au panier ; porte-fusible à re-vérifier, voir §3)
- Régulation 5 V propre pour le Nano, les potentiomètres et la logique ; masse signal séparée de la masse puissance sur le PCB, réunies en un point (point unique côté potentiomètres)
- Polyfuse ou fusible sur la rail 5 V, diode de protection contre l'inversion de polarité
- Aucun branchement au véhicule : banc uniquement

---

## 3. BOM — ce qui est déjà là, ce qui manque

### 3.1 Déjà dans le panier AliExpress (sélection simulateur cochée : 125,93 €)
Panier constitué sur le compte « mendezturbo » via Poulpeo, **non commandé** (le « ne rien commander » tient toujours). Détail dans `panier-aliexpress-v2-full-sequentiel.md`.

| Article | Prix relevé | Rôle dans le projet |
|---|---|---|
| Arduino Nano USB-C | 4,89 € | Cœur Ardu-Stim (vilebrequin D8, came D9) |
| Module CJMCU-9833 AD9833 | 10,89 € (+3,06 € de port) | Section cliquetis 5-15 kHz |
| Simulateur thermocouple type K | 24,19 € | Test des 6 entrées EGT (millivolts) |
| Oscilloscope FNIRSI DSO510 | 42,59 € (au panier) | Validation de tous les signaux |
| USB-CAN CANable | 10,89 € | Contrôle des trames CAN dashboard / cliquetis |
| Résistances ciment 10 W 15 Ω ×10 | 4,29 € | Charges réelles des 6 sorties injecteurs |
| Potentiomètres WH148 10 kΩ ×10 | 2,99 € | TPS, MAP, IAT, O2, RPM, libres |
| Kit LED 5 mm (100 pcs) | 2,30 € | 12 voies INJ/IGN + pompe, check, libres |
| Kit résistances film métallique 300 pcs | 2,59 € | Résistances LED, atténuateurs, divers |
| Connecteurs thermocouple mini-K | 8,18 € (×2 jeux) | Raccordement simulateur EGT ↔ F407 |
| Breadboard MB-102 + fils Dupont | 4,59 € | Prototypage avant PCB définitif |
| Fusibles lame 3 A ×10 | 1,44 € | Protection entrée 12 V |
| Fils de test pinces crocodile ×10 | 4,39 € | Liaisons banc ↔ faisceau pendant les tests |
| **Total coché** | **125,93 €** | |

⚠️ Point de vigilance : le **porte-fusible** a été retiré du panier lors du tri du 2026-12-18. À racheter (quelques euros) ou à souder en ligne sur le câble d'alimentation du banc.

### 3.2 À ajouter (pas encore au panier)
| Article | Estimation | Remarque |
|---|---|---|
| **PCB fabriqué (×5)** chez JLCPCB ou PCBWay | voir §3.3 | Le poste principal du projet |
| Borniers à vis 2 et 3 points (pas 5,08 mm et/ou 3,5 mm) | ~3-6 € le lot | Entrées calculateur + sorties capteurs |
| Connecteur Motronic 88 broches femelle | récupération ou ~15-30 € | À sourcer : casse / faisceau donneur / neuf — prix très variable, à vérifier avant achat |
| Potentiomètre 100 kΩ (CLT) | ~1-2 € | Si absent du stock atelier |
| Mini-relais 5 V ×2-4 (option « sonore ») | ~3-5 € | Seulement si l'option est retenue (§6) |
| 2e module AD9833 (option 2 voies simultanées) | ~11 € | Seulement si l'option est retenue (§6) |
| Interrupteurs / cavaliers / entretoises / visserie boîtier | ~3-5 € | Commutation charges, fixation PCB |
| Filament PETG ou ASA pour le boîtier | stock atelier | Voir §4 |
| **Sous-total ajouts (hors PCB et connecteur 88)** | **~10-20 €** | |

### 3.3 Coût de fabrication du PCB (fourchettes indicatives, à confirmer par devis en ligne)
Pour un PCB 2 couches d'environ 160 × 100 mm (format visé, voir §4), quantité 5 pièces, finition standard :

- **JLCPCB** : typiquement **5 à 15 € les 5 PCB**, port économique ~8-15 € → **~15-30 € livré**
- **PCBWay** : typiquement un peu au-dessus, **~20-40 € livré** pour la même configuration

⚠️ Ce sont des **fourchettes réalistes du marché, pas des prix vérifiés** : le prix exact dépend des cotes finales, des options (couleur, épaisseur) et du mode de livraison. Devis à générer au moment de la commande, jamais avant que le routage soit figé. L'assemblage (PCBA) n'est pas prévu : soudure à la main à l'atelier, composants traversants privilégiés.

### 3.4 Budget total du projet (récap)
- Déjà au panier AliExpress : **125,93 €** (non commandé)
- PCB fabriqué livré : **~15-40 €**
- Petits ajouts (borniers, visserie, CLT 100 kΩ…) : **~10-20 €**
- Connecteur 88 broches : **0 € (récup) à ~30 €**
- **Total projet : ~150 à 215 €** selon les options, hors options relais/2e AD9833

---

## 4. Boîtier 3D

### 4.1 Principe
Boîtier fermé en 2 parties (fond + façade vissée), imprimé sur la **Creality K2 Plus, buse 0,6 mm**. La façade fait office de panneau de commande : tout est libellé, comme un vrai instrument de banc, dans l'esprit du boîtier « KRAEMER_PERF » du calculateur.

### 4.2 Spécifications
- **Façade** :
  - Libellés en relief ou en creux (double extrusion possible via le CFS, ou gravure remplie) : **RPM, TPS, MAP, IAT, CLT, O2**, potentiomètres libres marqués SPARE
  - Rangée **INJ 1 à 6** et rangée **IGN 1 à 6** avec numérotation dans l'ordre d'allumage 1-5-3-6-2-4
  - **Fenêtres LED** : au choix, trous laissant dépasser les LED 5 mm, ou fenêtres fermées par un insert en filament translucide (diffusion propre, aspect instrument) — à trancher au prototypage
  - Emplacements pompe, check engine, sorties libres, interrupteur général, voyant d'alimentation
- **Ouvertures** :
  - **USB du Nano** accessible sans ouvrir le boîtier (reflash et interface PC)
  - **Borniers** : fenêtre latérale ou arrière avec passe-fils, borniers accessibles tournevis à la main
  - **Connecteur 88 broches** : découpe arrière au gabarit exact du connecteur retenu
  - Sorties cliquetis (AD9833) et points de test accessibles
- **Structure** : entretoises et inserts filetés pour le PCB, pieds antidérapants, aérations latérales légères (les résistances ciment chauffent en charge réelle), vis de façade démontables (le boîtier doit s'ouvrir pour dépanner)

### 4.3 Dimensions
- **À figer seulement une fois le PCB routé.** Cible de travail : PCB ~160 × 100 mm → boîtier ~175 × 115 × 55 mm (marges de montage, hauteur des potentiomètres et des résistances ciment comprises). Les cotes définitives seront celles du PCB de Christopher, mesuré en main.

### 4.4 Matériau et paramètres
- **PETG conseillé** (tenue mécanique et thermique suffisante pour un outil de banc, facile à imprimer) ; **ASA** en alternative si le boîtier doit vivre près d'une source chaude — le PLA est à éviter (ramollit dès ~55 °C, les résistances de charge chauffent)
- Buse 0,6 mm : couches de 0,24-0,30 mm, 3 périmètres minimum sur la façade, remplissage 25-40 % (grille), façade imprimée à plat face contre le plateau pour un rendu propre des libellés
- **Ordre imposé : d'abord le PCB, ensuite le boîtier aux cotes.** Un prototype de façade en PLA pas cher peut servir à valider les perçages avant l'impression finale PETG/ASA.

---

## 5. Plan de fabrication et de test

1. **Figer le schéma** : dessiner le schéma de la carte dans EasyEDA selon le cahier des charges du §2 (12 LED, section AD9833, charges commutables, connecteur 88) et figer les cotes du PCB.
2. **Prototyper sur breadboard MB-102** avec le Nano et le firmware Ardu-Stim : valider 60-2 + came à l'oscilloscope FNIRSI avant de router quoi que ce soit.
3. **Router le PCB** (2 couches, composants traversants), générer les Gerber, devis JLCPCB/PCBWay — **commande seulement sur feu vert de Christopher**.
4. **Souder le PCB** : d'abord l'alimentation et le régulateur 5 V, contrôle à vide (tensions, consommation, rien ne chauffe), puis Nano, potentiomètres, LED, borniers.
5. **Flasher Ardu-Stim** depuis l'interface PC officielle (motif 60-2, régime potentiomètre + PC).
6. **Valider chaque signal à l'oscilloscope, simulateur seul** : forme et amplitude du 60-2 et de la came, synchronisation des deux, plages 0-5 V de chaque potentiomètre, sinus AD9833 de 5 à 15 kHz sur les 2 sorties, niveaux au minimum.
7. **Modéliser et imprimer le boîtier** aux cotes réelles du PCB monté (prototype façade PLA, puis PETG/ASA final), assembler.
8. **Brancher sur la carte F407 via le connecteur 88 broches**, alimentation de banc limitée + **fusible 3 A** : démarrage à régime faible, vérifier dans **TunerStudio** que le calculateur voit régime, TPS, MAP, IAT, CLT et lambda simulés, et qu'il répond sans perte de synchro.
9. **Tester les sorties** : LED INJ/IGN dans l'ordre 1-5-3-6-2-4, d'abord en LED seules, puis charges ciment sur les injecteurs ; pompe et check ; sorties auxiliaires cliquetis 0-5 V et trames CAN au CANable ; entrées EGT une par une au simulateur thermocouple.
10. **Balayage de régime** (montée/descente) et tests de cas limites : perte de came simulée, TPS/MAP aux extrêmes, coupure capteur — le calculateur doit réagir comme prévu, toujours au banc.

### ⚠️ Sécurité (non négociable)
- Alimentation de banc **limitée en courant** + **fusible 3 A** en série, à chaque session
- **Aucun moteur, aucune vraie bobine, aucun vrai injecteur branché** tant que toutes les étapes banc ci-dessus ne sont pas validées
- Signal Ardu-Stim = carré 5 V : **adaptation obligatoire** avant l'entrée VR (MAX9926) du calculateur
- Entrées EGT : **millivolts uniquement**, jamais de 5 V
- Cliquetis : démarrer le niveau AD9833 au minimum, monter progressivement
- Double vérification du câblage 88 broches avant chaque première mise sous tension d'une nouvelle configuration

---

## 6. Ce qui reste à décider par Christopher (avant toute commande)

1. **Base du PCB** : tranché — carte **100 % maison**, conception originale de Christopher (aucune reprise d'un design existant).
2. **Format du PCB** : la cible ~160 × 100 mm te convient-elle (elle conditionne le boîtier) ?
3. **Option relais « sonores »** (pompe + check) : oui ou LED seules ?
4. **Cliquetis** : 1 module AD9833 commuté sur les 2 sorties, ou **2 modules** pour 2 voies simultanées indépendantes (+~11 €) ?
5. **Connecteur 88 broches** : récupération sur faisceau donneur ou achat neuf ? (conditionne la découpe du boîtier)
6. **Fenêtres LED du boîtier** : LED apparentes ou insert translucide diffusant ?
7. **Fabricant PCB** : JLCPCB ou PCBWay — devis à comparer une fois les Gerber prêts.
8. **Feu vert commande** : le panier AliExpress (125,93 €) et le PCB ne seront commandés que sur ton OK explicite, comme convenu.

---

## Sources
- Firmware et interface Ardu-Stim (Speeduino) : https://github.com/speeduino/Ardu-Stim
- Dossier simulateur existant : `~/workspace/your_files/simulateur-banc-e36/` (LISEZ-MOI.md, BOM.csv, PROCEDURE-TEST.md, panier-aliexpress-v2-full-sequentiel.md)

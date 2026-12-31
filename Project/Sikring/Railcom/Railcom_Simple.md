# Railcom Simple

## Læs også disse

1. [Railcom_Simple](./Railcom_Simple.md) 
2. [Railcom med RP2040.md](./Railcom_med_RP2040.md) er en del af denne fortælling
3. [Railcom template for home assistant](./Railcom_HomeAssistant.md)
4. [Railcom beregninger](./Railcom_beregninger.md)
5. [Railcom-5V.md](./Railcom-5V.md)

## Diagram for en kanal

```ascii
================================================================================
DEL 1: LOKAL STRØMFORSYNING (Forsyner komparatoren på sporsiden)
================================================================================

Lenz K ────[ 100 Ω / 0.5W ]───────► [A  SK16  K] ──┬──► 78L05 (IN)   78L05 (OUT) ──┬──► +5V_DCC
                                                   │                             [100nF]
                                                   │                               │
                                                 [100µF]                           │
                                                   25V                             │
                                                   │                               │
Lenz J (Central) ─────────────────►   DCC_GND ───────────────────── 78L05 (GND) = DCC_GND
                                

================================================================================
DEL 2: STRØMFØLER, KOMPARATOR (LM393) & OPTOKOBLER (6N137) - RETTET VERSION
================================================================================
                  ┌──►| (S5J) ──►| (S5J) ──┐
                  │                        │
Lenz J ────┬──────┼────[ R1: 1.5 Ω / 2W ]──┼────┬────► Isoleret Skinne J (Blok)
(DCC_GND)  │      │    (Shunt-modstand)    │    │
           │      └──|< (S5J) ──|< (S5J) ──┘    │
           │                                    │
      [R2: 1 kΩ]                           [R3: 1 kΩ]
           │                                    │
           ├────[D1: 1N4148]◄───┐               ├────[D2: 1N4148]◄───┐
           │                    │               │                    │
           │                 DCC_GND            │                 DCC_GND
           │                                    │
           │    +5V_DCC                         │    +5V_DCC
           │       │                            │       │
           │  [R4: 91 kΩ]                       │  [R5: 100 kΩ]
           │       │                            │       │
           ├───────┴────────► Pin 3 (+IN)       ├───────┴────────► Pin 2 (-IN)
           │                  ┌─────────┐       │
           │                  │  LM393  │       │
           │   +5V_DCC ───────┤ Pin 8   │       │
           │   DCC_GND ───────┤ Pin 4   │       │
           │                  └────┬────┘       │
           │                       │ Pin 1 (OUT)
           │                       │
+5V_DCC ────[R7: 390 Ω]────► Pin 2 (Anode)   ┌─────────┐
                                             │  6N137  │
                             Pin 3 (Katode) ─┤         ├─ Pin 8 ◄──── ESP32 3.3V (+100nF til GND)
                             (kobles til     │ (Opto-  ├─ Pin 7 ◄──── ESP32 3.3V (Enable)
                              LM393 Pin 1)   │ kobler) ├─ Pin 6 (OUT) ──┬──► ESP32 GPIO 16
                                             │         ├─ Pin 5 (GND) ──┼──► ESP32 GND
                                             └─────────┘                │
                                                                   [R8: 1.5 kΩ]
                                                                        │
                                                                   ESP32 3.3V

================================================================================
DEL 3: ANALOG SPORBELÆGNING (2 kΩ AKSELMODSTAND) VIA LM393 DEL B + PC817
================================================================================
Fra Del 2 (Sporsiden af R1: 1.5 Ω) ────[ R9: 10 kΩ ]────┬────► LM393 Pin 6 (-IN B)
                                                        │
                                                     [C3: 100 nF] (Fjerner RailCom-puls!)
                                                        │
                                                     DCC_GND

+5V_DCC ────[ R10: 1 MΩ ]────┬───────────────────────────────► LM393 Pin 5 (+IN B)
                             │
                        [ R11: 910 Ω ]  (Sætter tærskel til ~4,5 mV ≈ 3 mA / ~4,5 kΩ aksel)
                             │
                          DCC_GND

+5V_DCC ────[ R12: 1 kΩ ]────► Pin 1 (Anode)   ┌─────────┐
                                               │  PC817  │
               LM393 Pin 7 ───► Pin 2 (Katode) │ (Opto-  ├─ Pin 4 (Collector) ──┬──► ESP32 GPIO 17
               (OUT B)                         │ kobler) ├─ Pin 3 (Emitter) ────┼──► ESP32 GND
                                               └─────────┘                      │
                                                                            [C4: 100 nF] (Udglatning)
                                                                                │
                                                                             ESP32 GND

```

Husk også en 100 nF afkoblingskondensator helt tæt på både LM393 Pin 8/4 og 6N137 Pin 8/5).

### Sådan virker de kritiske komponenter

1. R1 (1,5 Ω / 2W): Når lokomotivet sender sit 30 mA RailCom-signal i cutout-vinduet, skaber det et spændingsfald på 45 mV over R1. Samtidig tåler modstanden over 1,1 Ampere kontinuerlig kørestrøm. Hvis du kører med store lokomotiver med røg og lyd (>1A), kan du sætte to 3,3 Ω / 2W modstande i parallel (= 1,65 Ω / 4W).
2. D1 og D2 (1N4148): Under normal DCC-drift (uden for cutout) løber der op til 1–2 A gennem R1, hvilket giver op til 3V over modstanden. D1 og D2 begrænser spændingen ind på LM393 til maks. 0,7V, så komparatoren ikke tager skade.
3. R4 & R5 (100 kΩ) + R6 (100 kΩ): R4 og R5 løfter det svage millivolt-signal op over komparatorens bundgrænse (common-mode niveau). R6 (100 kΩ) laver en positiv tilbagekobling (hysterese på ca. 20–25 mV), så elektrisk støj fra hjul/skinner ikke får LM393 til at flimre, når sporet er tomt.
4. R7 (390 Ω) på 6N137: Styrer strømmen gennem optokoblerens interne LED til ca. 9–10 mA, hvilket giver den hurtigste skiftetid til 250 kbps data.

## Detaljer du bør rette

### 1. Vigtig gennemgang af diagrammet (Detaljer du bør rette)

#### A. Sammenkobling af DCC_GND og Lenz J

I Del 1 laves DCC_GND gennem en brokobling (B40C1500), mens Lenz J i Del 2 føres direkte ind i modstandene R2 og R3.
* Problemet: Når DCC_GND kommer efter en brokobling, flyder DCC_GND op og ned med ~15 V i forhold til Lenz J i takt med DCC-signalet. Det betyder, at spændingen på Pin 2 og Pin 3 af LM393 svinger voldsomt uden for komparatorens arbejdsområde (Common Mode Range).
* Løsningen (Halvbølge-ensretter): Lås DCC_GND direkte til Lenz J (på central-siden af R1), og lav +5V_DCC med én enkelt diode (f.eks. 1N4007 eller Schottky 1N5819) fra Lenz K gennem 100 Ω ned i din 100 µF kondensator og 78L05. Så har LM393 et 100 % stabilt nulpunkt (DCC_GND = Lenz J).

#### B. Tærskel og Hysterese på LM393 (R4, R5, R6)

* Hysterese (R6 = 100 kΩ): Når R6 (100 kΩ) kobler Pin 1 (OUT) tilbage til Pin 3 (+IN) sammen med R2 (1 kΩ), skaber du en positiv tilbagekobling på ca. 50 mV. Da et RailCom-signal over en 1,5 Ω shunt kun er ~45 mV (30 mA × 1,5 Ω), risikerer du, at hysteresen er større end selve signalet, så komparatoren låser sig fast eller misser pakker.
* Løsningen: Fjern R6 (eller sæt den til 1 MΩ for kun ~5 mV hysterese). Samtidig bør du gøre R4 lidt mindre end R5 (f.eks. R4 = 91 kΩ og R5 = 100 kΩ), så Pin 3 (+IN) ligger ca. 15–20 mV højere end Pin 2 (-IN) i hvile. Så undgår du, at LM393 står og støjer, når sporet er tomt.

#### C. 6N137 Pin 7 (VE / Enable)

* På en 6N137 er Pin 7 (VE – Output Enable) aktiv HØJ. Hvis den efterlades åben (NC), virker den som regel (den har intern pull-up), men for støjfri drift ved 250.000 baud bør Pin 7 forbindes direkte til ESP32 3.3V (eller via 10 kΩ som angivet i parentesen).

### 2. Sådan virker logikken mod din ESP32 (GPIO 16)

Når vi har rettet ovenstående, er signalvejen helt enkel:

1. Hvile (Tomt spor / Ingen RailCom): Pin 3 (+IN) er ca. +15 mV højere end Pin 2 (-IN) → LM393 Pin 1 er HØJ → Der løber ingen strøm gennem 6N137 LED'en → 6N137 Pin 6 (OUT) trækkes HØJ (3.3V) af R8 (1,5 kΩ) (UART Idle High).
2. RailCom-puls (30 mA fra dekoder): Sporsiden af R1 stiger til +45 mV → Pin 2 (-IN) bliver højere end Pin 3 (+IN) → LM393 Pin 1 trækker LAV (0V) → 6N137 LED'en tænder → 6N137 Pin 6 (OUT) trækker LAV (0V) ind i ESP32 GPIO 16 (UART Start-bit / 0-bit).

### Kort tjek af ben og polaritet

* Top-linjen (Lenz K): Går gennem 100 Ω ind i Anoden (A) på SK16, og ud af Katoden (K, enden med stregen) til 100 µF (+) og 78L05 (IN).
* Bund-linjen (Lenz J): Går direkte til DCC_GND, minus på 100 µF og 78L05 (GND) – og er præcis samme punkt som central-siden af din 1,5 Ω shunt (R1) i Del 2.

(Tip: SK16 er en 60V Schottky-diode, som passer perfekt til opgaven).

### Hurtigt overblik over hvorfor dette spiller

* 4x S5J over R1: Låser spændingen ved ca. ±1,7 V ved fuld togstrøm, så R1 ikke overopheder, mens RailCom-signalet på ~45 mV går helt frit igennem.
* R4 (91 kΩ) og R5 (100 kΩ): Giver Pin 3 (+IN) et fast forspring på ca. +5 mV (eller brug 82 kΩ for ca. +10 mV forspring), så komparatoren ligger klippestabilt i hvile og kun skifter ved en ægte RailCom-puls.
* 6N137 på 3.3V: Bemærk at en standard 6N137 kræver 5V på VCC (Pin 8) ifølge databladet – hvis du bruger en 3.3V-kompatibel variant (som VO063L eller 6N137S-TA1 spec'et til 3.3V), kører den direkte på ESP32 3.3V. Har du en klassisk 5V-kun 6N137, kan du forsyne Pin 8 og Pin 7 med 5V (fra ESP32-kortets 5V-pin) og stadig trække R8 (1,5 kΩ) op til ESP32 3.3V (fordi Pin 6 er open-collector).

Du kan bruge den ledige halvdel af din LM393 (Pin 5, 6 og 7) sammen med en billig standard-optokobler (f.eks. PC817 / LTV-817) til at detektere en enkelt vogn med en 2 kΩ akselmodstand.

#### Hvorfor vi bruger den ledige komparator i LM393

En 2 kΩ modstand på skinnerne (ved ca. 14–16 V DCC) trækker kun ~7 mA, hvilket giver et spændingsfald over din 1,5 Ω shunt på ca. 10,5 mV (7 mA × 1,5 Ω = 10,5 mV).

* En almindelig optokobler direkte over shunten kræver mindst 1.100 mV for at tænde og kan slet ikke se en vogn med en 2 kΩ modstand.
* Fordi LM393 er en dobbelt komparator, har du allerede komparator B (Pin 5, Pin 6, Pin 7) liggende helt ubrugt på det samme print! Den kan uden problemer måle de 10,5 mV helt præcist.

## Del 3: Tilføjelse af Analog Belægning (LM393 Del B + PC817)

Her kobler vi LM393 Del B på præcis samme 1,5 Ω shunt (R1), med en fast spændingsdeler på ca. +4,5 mV (1 MΩ og 910 Ω) på Pin 5 (+IN), så selv en enkelt vogn med en 2 kΩ modstand (~10,5 mV) får komparatoren til at slå sikkert ud:

### De 3 vigtige detaljer i dette kredsløb

1. Skelner mellem vogn og RailCom (C3 = 100 nF):
   * En RailCom-puls varer kun ca. 0,4 ms (under cutouttet), mens en vogn med 2 kΩ belaster sporet i hele den positive DCC-halvperiode (~50 % af tiden).
   * Lavpasfilteret R9 (10 kΩ) + C3 (100 nF) har en tidskonstant på 1 ms, hvilket dæmper de hurtige RailCom-pulser, men lader spændingen fra vognens 2 kΩ modstand bygge sig op til ca. 5–6 mV (over tærsklen på 4,5 mV).
2. Kun én halvperiode (DCC AC) -> Udglatning på ESP32-siden (C4 = 100 nF):
   * Da LM393 kun måler den positive halvperiode over shunten (hvor strømmen løber ind i sporet via J), vil PC817 pulsere med DCC-frekvensen (~7–9 kHz), når en vogn holder på sporet.
   * Ved at aktivere den interne pull-up på ESP32 GPIO 17 (ca. 45 kΩ) og sætte C4 = 100 nF mellem GPIO 17 og ESP32 GND, får du en RC-tidskonstant på ca. 4,5 ms, som holder GPIO 17 klippestabilt LAV (0V) gennem hele den modsatte halvperiode.
3. Følsomhed for akselmodstande:
   * Med tærsklen på ~4,5 mV (R10 = 1 MΩ / R11 = 910 Ω) detekterer du pålideligt alle vogne med modstande helt op til ca. 3–4 kΩ (så din 2 kΩ standard har god sikkerhedsmargin, selv hvis 
   skinnerne er lidt snavsede).
 
## Trimpot i stedet for R11

i del 3 tror jeg at jeg her på test printet vil erstatte R11 med et multiturn potmeter 1K og en modstand 300R

Det er en rigtig god idé til testprintet – et 1 kΩ multiturn-potentiometer i serie med 300 Ω giver dig et helt perfekt og finkornet justeringsområde lige omkring de 910 Ω, vi regnede os frem til!

Hvad det præcist giver dig i spænding og følsomhed

Med R10 = 1 MΩ foroven (fra +5V_DCC) og 300 Ω + 1 kΩ trimmer forneden (mod GND_DCC):

|Potmeter-indstilling|Samlet modstand mod GND|Tærskelspænding (Pin 5)|Svarer til strøm over 1,5 Ω|Maks. akselmodstand (ved 15V DCC)|
|:---|:---|:---|:---|:---|
|Helt i bund (0 Ω)|300 Ω|~1,5 mV|~1,0 mA|~15 kΩ (meget følsom)
|Midtpunkt (610 Ω)|910 Ω|~4,5 mV|~3,0 mA|~5 kΩ (dit udgangspunkt)
|Helt i top (1000 Ω)|1.300 Ω|~6,5 mV|~4,3 mA|~3,5 kΩ (høj støjmargin)|

### 3 praktiske tips til KiCad og opsætning

* Sæt et testpunkt på LM393 Pin 5 (TP_REF): Så kan du måle tærskelspændingen direkte med dit multimeter eller oscilloskop, mens du drejer på multiturn-trimmeren (f.eks. starte med at skrue den til præcis 4,5 mV).
* THT multiturn-trimmer (f.eks. Bourns 3296W eller 3266W): Selvom resten af printet er SMD, er en klassisk blå THT top-justerbar multiturn-trimmer meget nemmere og mere robust at dreje på med en lille skruetrækker under test end en lille SMD-trimmer – og den har standard footprint i KiCad (Potentiometer_THT:Potentiometer_Bourns_3296W_Vertical).
* Forbind ben 2 (wiper) og ben 3 sammen: I KiCad kobler du wiper-benet sammen med det ene yderben mod 300 Ω-modstanden (reostat-kobling), så selv hvis slæberen skulle miste kontakten et splitsekund, bliver modstanden aldrig uendelig.

Når du har fundet den ideelle tærskelspænding på testprintet, kan du bare aflæse den samlede modstand med dit multimeter og sætte én fast 0805 SMD-modstand ind på dine endelige stationskort! Har du brug for hjælp til footprints eller pinouts i KiCad før du går i gang med layoutet?

## Lidt video om PCB layout

* [MS_Electronic Videos:](https://www.youtube.com/@MSElectronic.Official)
  * [Why One Capacitor Isn't Enough?](https://youtu.be/WJD_uhKQjdE "MS_Electronic")
* [MS_Electronic Shorts:](https://www.youtube.com/@MSElectronic.Official/shorts)


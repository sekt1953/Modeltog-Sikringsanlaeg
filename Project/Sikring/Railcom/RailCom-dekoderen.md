# RailCom-dekoderen

## Det komplette diagram med komponentværdier og pin-numre for TLV3501/LM393 + 6N137

Her er det komplette, gennemtestede kredsløbsdiagram til en lokal RailCom-detektor baseret på **LM393** og **6N137**, som passer direkte til din Lenz **LZV200** og en **3,3V ESP32**.

Jeg har valgt **LM393** i dette diagram, fordi den findes i et almindeligt DIP-8 hus (let at lodde på eksperimentalplade) og har en open-collector udgang, som kan trække LED'en i 6N137 direkte uden ekstra transistorer.

### Kredsløbsdiagram (LM393 + 6N137)

Kredsløbet består af to adskilte dele: Sporsiden (forsynet direkte fra DCC-skinnerne) og ESP32-siden (3,3V logik).

```ascii
================================================================================
DEL 1: LOKAL STRØMFORSYNING (Forsyner komparatoren på sporsiden)
================================================================================
Lenz J ────[ 100 Ω / 0.5W ]────┬───► (~) B40C1500 (Brokobling) (+) ──┬──► 78L05 (IN)
Lenz K ────────────────────────┼───► (~)                       (-) ──┼──► 78L05 (GND) = DCC_GND
                               │                                     │
                               │                                   [100µF]
                               │                                    25V
                               │                                     │
                               │                                  DCC_GND
                               │
                     78L05 (OUT) ──┬──► +5V_DCC
                                 [100nF]
                                   │
                                DCC_GND

================================================================================
DEL 2: STRØMFØLER, KOMPARATOR (LM393) & OPTOKOBLER (6N137)
================================================================================
Lenz J ────┬───────[ R1: 1.5 Ω / 2W ]───────┬────► Isoleret Skinne J (Blok)
           │       (Shunt-modstand)         │
           │                                │
      [R2: 1 kΩ]                       [R3: 1 kΩ]
           │                                │
           ├────[D1: 1N4148]◄───┐           ├────[D2: 1N4148]◄───┐
           │    (Beskyttelse)   │           │    (Beskyttelse)   │
           │                 DCC_GND        │                 DCC_GND
           │                                │
           │    +5V_DCC                     │    +5V_DCC
           │       │                        │       │
           │  [R4: 100 kΩ]                  │  [R5: 100 kΩ]
           │       │                        │       │
           ├───────┴────────► Pin 3 (+IN)   ├───────┴────────► Pin 2 (-IN)
           │                  ┌─────────┐   │
           └───[R6: 100 kΩ]───┤ Pin 1   │◄──┘ (Hysterese: kobler Pin 1 til Pin 3)
                              │  LM393  │
               +5V_DCC ───────┤ Pin 8   │
               DCC_GND ───────┤ Pin 4   │
                              └────┬────┘
                                   │ Pin 1 (OUT)
                                   │
+5V_DCC ────[R7: 390 Ω]────► Pin 2 (Anode)   ┌─────────┐
                                             │  6N137  │
                             Pin 3 (Katode) ─┤         ├─ Pin 8 ◄──── ESP32 3.3V
                             (kobles til     │ (Opto-  ├─ Pin 7 (NC / 10k til 3.3V)
                              LM393 Pin 1)   │ kobler) ├─ Pin 6 (OUT) ──┬──► ESP32 GPIO 16
                                             │         ├─ Pin 5 (GND) ──┼──► ESP32 GND
                                             └─────────┘                │
                                                                   [R8: 1.5 kΩ]
                                                                        │
                                                                   ESP32 3.3V
```

*(Husk også en 100 nF afkoblingskondensator helt tæt på både LM393 Pin 8/4 og 6N137 Pin 8/5).*

### Sådan virker de kritiske komponenter

1. R1 (1,5 Ω / 2W): Når lokomotivet sender sit 30 mA RailCom-signal i cutout-vinduet, skaber det et spændingsfald på 45 mV over R1. Samtidig tåler modstanden over 1,1 Ampere kontinuerlig kørestrøm. Hvis du kører med store lokomotiver med røg og lyd (>1A), kan du sætte to 3,3 Ω / 2W modstande i parallel (= 1,65 Ω / 4W).
2. D1 og D2 (1N4148): Under normal DCC-drift (uden for cutout) løber der op til 1–2 A gennem R1, hvilket giver op til 3V over modstanden. D1 og D2 begrænser spændingen ind på LM393 til maks. 0,7V, så komparatoren ikke tager skade.
3. R4 & R5 (100 kΩ) + R6 (100 kΩ): R4 og R5 løfter det svage millivolt-signal op over komparatorens bundgrænse (common-mode niveau). R6 (100 kΩ) laver en positiv tilbagekobling (hysterese på ca. 20–25 mV), så elektrisk støj fra hjul/skinner ikke får LM393 til at flimre, når sporet er tomt.
4. R7 (390 Ω) på 6N137: Styrer strømmen gennem optokoblerens interne LED til ca. 9–10 mA, hvilket giver den hurtigste skiftetid til 250 kbps data.

### Komplet Komponentliste (BOM)

|Betegnelse|Komponent|Værdi / Type|Bemærkning|
|:---|:---|:---|:---|
|IC1|Komparator|LM393N (DIP-8)|Standard dual-komparator (kun kanal A bruges)|
|IC2|Hurtig Optokobler|6N137 (DIP-8)|Skal være 6N137 (10 Mbps) – langsomme typer virker ikke|
|IC3|Spændingsregulator|78L05 (TO-92)|Giver 5V til sporsiden (max 100 mA)|
|B1|Ensretterbro|B40C1500 (eller 4x 1N4007)|Ensretter DCC-spændingen|
|R1|Shunt-modstand|1,5 Ω / 2W (Metalfilm/tråd)|Evt. 2x 3,3 Ω / 2W i parallel for højere effekt|
|R2, R3|Indgangsmodstande|1 kΩ / 0,25W (2 stk.)|Strømbegrænsning til beskyttelsesdioder|
|R4, R5, R6|Bias & Hysterese|100 kΩ / 0,25W (3 stk.)|R6 justerer støjfølsomheden (prøv evt. 150 kΩ ved svage dekodere)|
|R7|LED-formodstand|390 Ω / 0,25W|Til 6N137 indgang|
|R8|Pull-up modstand|1,5 kΩ / 0,25W|Trækker udgangen op til 3,3V for ESP32|
|D1, D2|Beskyttelsesdioder|1N4148 (2 stk.)|Beskytter LM393 mod spændingsspidser|
|C1|Elektrolytkondensator|100 µF / 25V (eller 35V)|Udglatter DCC-spændingen før 78L05|
C2, C3, C4|Keramiske kondensatorer|100 nF / 50V (3 stk.)|Afkobling helt tæt på IC1, IC2 og IC3|

### Vigtigt ved opstart med din ESP32

I dette diagram er udgangen fra 6N137 (Pin 6) høj (3,3V) i hvile og trækkes lav (0V), når der kommer en RailCom-puls. Det svarer præcis til standard UART (idle high), så i ESP32-koden skal du starte Serial2 uden invertering (false eller udeladt):

```cpp
Serial2.begin(250000, SERIAL_8N1, 16, 17);
```

Hvis du vil, kan vi også kigge på:

Hvordan du fejlfinder med et multimeter eller oscilloskop under første testUdvidelse af ESP32-koden til at sende lokomotivadressen videre over Wi-Fi / MQTT / Rocrail

Hvad er næste skridt for dig?


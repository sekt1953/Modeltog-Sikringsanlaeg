# Kritiske justeringer til 5A Lenz-booster & præcis tærskelværdi

## Kanal 0–3 & 4-7 på Port A: Strøm-besatmelder med 1,25 ms RC-led

```ascii
Lenz DCC (J) ───┬───────[ R1  (2x 3.0 Ω SMD 2512 hus ) ]───────┬────► Isoleret Blok 1..8
                ├───────[ D1 + D2 (2x S5J)             ]───────┤
                ├───────[ D3 + D4 (2x S5J)             ]───────┤
                │                                              │
                └──[ 100 Ω ]──► Pin 1 (PC817) Pin 2 ───────────┘
                                Pin 3 (GND)   Pin 4 ──┬────► MCP23017 GPA0..7
                                                      │
ESP32 3.3V ───────[ 10 kΩ (R_pullup) ]────────────────┤
ESP32 GND  ───────[ 180 nF (C_rc) ]───────────────────┘
                  (0,693 × 10kΩ × 180nF = 1,25 ms udglatning)
```

![Strøm-besatmelder med 1,25 ms RC-led](./Images/Skærmbillede%20fra%202026-12-25%2016-51-46.png)

### MD-komponentværdierne til dette rettede diagram

Her er den komplette SMD-komponentliste (BOM) med nøjagtige værdier og hustyper til det rettede RailCom-detektordiagram (med reference på Lenz J og tilpasset din 5A Lenz-booster samt varmeplade-lodning).

1. Kritiske justeringer til 5A Lenz-booster & præcis tærskelværdi

* Shunt-modstand (R1 = 1,5 Ω / 2W): Fordi din Lenz-booster kan levere 5A, bør du bygge R1 af 2 stk. 3,0 Ω (1W) SMD-modstande i 2512-hus sat i parallel (= 1,5 Ω / 2W samlet). Når lokomotivet sender sit 30 mA RailCom-signal, får du et rent signal på -45 mV.
* Komparator-tærskel (Pin 2 vs. Pin 3):
  * På Pin 2 (-IN) sætter vi en spændingsdeler på 100 kΩ (mod +5V_DCC) og 470 Ω (mod DCC_GND). Det giver en fast referencespænding på +23 mV.
  * På Pin 3 (+IN) sætter vi en spændingsdeler på 100 kΩ (mod +5V_DCC) og 1,0 kΩ (R3 mod shunt-modstanden). Når sporet er tomt (0V over shunten), ligger Pin 3 på +49 mV (højere end Pin 2 → udgang er HØJ / optokobler slukket).
  * Når lokomotivet sender sine 30 mA i RailCom-cutout, falder spændingen på Pin 3 med ca. 45 mV ned til +4 mV (under de +23 mV på Pin 2) → LM393 skifter knivskarpt, og R6 (100 kΩ hysterese) giver ca. 15 mV støjmargin, så den aldrig flimrer på et tomt spor!

## Jeg vil gerne at rc-ledet kun udglatter opto kobleren i den dobbelte tid af den længste pause i DCC signalet

Brug en 22 nF keramisk kondensator (hvis du bruger MCP23017's interne 100 kΩ pull-up) eller 180 nF–220 nF (hvis du sætter en ekstern 10 kΩ pull-up på) for at ramme præcis ~1,2 ms udglatning.
Sådan fordeler tiderne i et DCC-signal med RailCom sig, og sådan beregner du RC-leddet nøjagtigt:

### 1. Hvor lang er den længste pause i DCC-signalet?

* Almindelig DCC "0"-bit (én halvperiode): Op til 100–120 µs (hvor PC817 ikke leder, fordi polariteten er vendt).
* RailCom cutout-vinduet (den absolut længste pause): Op til 450–488 µs (NMRA S-9.3.2 standarden), hvor Lenz LZV200 kortslutter begge skinner, og ingen strøm løber gennem besatmelderens dioder.
* Den dobbelte tid af den længste pause: \(2 \times 488\text{ µs} \approx \mathbf{1,0 - 1,2\text{ ms}}\) (millisekunder).

### 2. Præcis dimensionering af RC-leddet (~1,2 ms)

På en **MCP23017** skifter indgangen fra "LAV" (`0`) til "HØJ" (`1`), når spændingen stiger over ca. halvdelen af forsyningsspændingen ($0,5 \times 3,3\,\text{V} = 1,65\,\text{V}$), hvilket sker ved:

$$t \approx 0,693 \times R \times C$$

* **Løsning A: Med MCP23017's interne pull-up ($R \approx 100\,\text{k}\Omega$):**
  * **Kondensator ($C$):** $22\,\text{nF}$ (keramisk, $50\,\text{V}$)
  * **Beregnet tid:** $0,693 \times 100.000\,\Omega \times 22\,\text{nF} \approx \mathbf{1,5\,\text{ms}}$ *(ca. $1,1\text{–}1,5\,\text{ms}$ afhængig af chip-tolerance).*
* **Løsning B: Med ekstern pull-up modstand på $10\,\text{k}\Omega$ til $3,3\,\text{V}$ (anbefalet mod krydstale):**
  * **Modstand ($R$):** $10\,\text{k}\Omega$ mellem MCP23017-indgangen og $3,3\,\text{V}$
  * **Kondensator ($C$):** $180\,\text{nF}$ (eller $220\,\text{nF}$ keramisk)
  * **Beregnet tid:** $0,693 \times 10.000\,\Omega \times 180\,\text{nF} \approx \mathbf{1,25\,\text{ms}}$ *(ca. $\mathbf{1,5\,\text{ms}}$ ved $220\,\text{nF}$).*

### 3. Sådan arbejder RC-leddet og ESPHome sammen

* **Hardwaren (RC-leddet på 1,2–1,5 ms):** Fjerner udelukkende selve DCC-firkantsignalet (~100 µs) og RailCom-pausen (~488 µs), så MCP23017 og I2C-bussen aldrig belastes af 10 kHz-pulser.
* **Softwaren (ESPHome delayed_on / delayed_off):** Står derefter alene for selve antiprell-tiden mod snavsede hjul og sporskiftetunger (f.eks. **delayed_on**: 150ms og **delayed_off**: 500ms), som du frit kan finjustere i YAML-filen uden at skulle lodde kondensatorer om.

## jeg vil bruge S5J dioder i stedet for 1N5400 Lenz buster kan levere 5A

Ja, S5J (5A, 600V i SMC / DO-214AB SMD-hus) er en perfekt erstatning til en 5A Lenz-booster – den passer direkte ind i dit kredsløb uden at ændre på øvrige komponentværdier.
Her er et par hurtige detaljer omkring brugen af S5J sammen med din Lenz 5A booster og varmeplade-lodning:

* Fulde 5A gennemstrømning: S5J er godkendt til 5A kontinuerlig strøm (og hele 150A i kortvarig spidsstrøm ved en kortslutning på sporet), så dioderne tager ikke skade, selv hvis et tog afsporer i blokken og trækker boosterens fulde 5A.
* Samme spændingsfald (Vf ≈ 1,0–1,15V): To S5J i serie giver ca. 2,0–2,2V spændingsfald under belastning. Det er rigeligt til at tænde LED'en i PC817 (som kun kræver ~1,2V + ~0,3V over din 100 Ω formodstand), selv når en enkelt godsvogn med modstandsaksel kører ind i blokken.
* Varmeafledning på SMD-printet: Ved 5A kortslutningsstrøm (før boosteren slår fra) udvikler hver S5J ca. 5–6 Watt i kort tid. Giv derfor S5J-padsene i KiCad en bred kobberbane (min. 2,0–2,5 mm) og gerne lidt ekstra kobberflade (kobber-pour med thermal relief), så varmen ledes væk fra SMC-huset.
* Valgfrit: Erstat PC817 med LTV-814S (AC-optokobler): Hvis du vil have optokobleren til at lede i begge halvperioder af DCC-signalet (så du får dobbelt så hyppig opdatering ind i din 180 nF kondensator), kan du bruge SMD-udgaven LTV-814S (som har to indbyggede antiparallelle LED'er), men din standard PC817 / LTV-817S med 10 kΩ + 180 nF fungerer også helt fint med S5J.
Har du styr på footprintet til SMC (DO-214AB) i dit KiCad-bibliotek, eller er der andre komponenter på dit 5A sensorprint, vi skal tjekke?

```text


   DCC J-wire Ind (fra Central)                    DCC J-wire Ud (til Spor 1)

         |                                               |
         +-----------------[ 1,5 Ω Shunt ]---------------+

         |                                               |
         | (Referencepunkt = GND1)                       | (Falder 45 mV under GND1 ved RailCom)
         |                                               |
         +---> GND1 (Fælles lokal jord for LM339 & ISO)  +---[ 1 kΩ ]---+---> LM339 IN- (Pin 4)

         |                                                              |
         +---[ 100 Ω ]---+----------------------------------------------+---> LM339 IN+ (Pin 5)

                         |                                              |
                     [ 33 kΩ ]                                    [ 100 pF ] (Støjfilter)

                         |                                              |
                    VCC1 (+5V)                                         GND1

   LM339 (SOIC-14, forsynet med VCC1 = 5V og GND1)
  +---------------------------------------------------------------+

  |  IN+ (Pin 5) = +15 mV (Fast tærskel fra 33kΩ / 100Ω deler)    |
  |  IN- (Pin 4) = +45 mV i hvile (hvis central->spor) eller      |
  |                -45 mV under RailCom-cutout (strøm spor->central)|
  |                                                               |
  |  OUT 1 (Pin 2) ---+---[ 2,2 kΩ ]---> VCC1 (+5V)               |
  |                   +----------------> ISO7740F INA (Pin 3)     |
  +---------------------------------------------------------------+


   DCC-SIDE (Galvanisk adskilt, f.eks. 3.3V/5V fra DCC-ensretter)        ESP32 / MAX14830 SIDE (3.3V)
  +---------------------------------------------------------------+      +-------------------------------+

  |                                                               |      |                               |
  |  DCC J-wire Ind ---+---[ 1,5 Ω Shunt ]---+---> DCC J-Spor 1   |      |                               |
  |                    |                     |                    |      |                               |
  |                    +--[100Ω]--+          +--[100Ω]--+         |      |                               |
  |                               |                     |         |      |                               |
  |                         (+) --+               (-) --+         |      |                               |
  |                        [ Komparator (LM339 / TLV3204) ]       |      |                               |
  |                                   |                           |      |                               |
  |                        (Pull-up til VCC1)                     |      |                               |
  |                                   |                           |      |      ISO7740FDBQR (SSOP-16)   |
  |                                   +-------------------------->| INA  (3) ----------------> OUTA (14) |---> MAX14830 RX0 (15)
  |  [ Samme kredsløb for Spor 2 ] ------------------------------>| INB  (4) ----------------> OUTB (13) |---> MAX14830 RX1 (29)
  |  [ Samme kredsløb for Spor 3 ] ------------------------------>| INC  (5) ----------------> OUTC (12) |---> MAX14830 RX2 (34)
  |  [ Samme kredsløb for Spor 4 ] ------------------------------>| IND  (6) ----------------> OUTD (11) |---> MAX14830 RX3 (44)
  |                                                               |      |                               |
  |  DCC Lokal 3.3V/5V ------------------------------------------>| VCC1 (1)                 VCC2 (16) |<--- ESP32 3.3V
  |                                                               |      |                     EN (10) |<--- ESP32 3.3V (Enable)
  |  DCC Lokal GND ---------------------------------------------->| GND1 (2, 8)           GND2 (9, 15) |<--- ESP32 GND
  +---------------------------------------------------------------+      +-------------------------------+

```

## Lokale 5V/3.3V strømforsyning (VCC1) direkte fra DCC-sporet

### Pas på med én kritisk fælde, når du laver en lokal strømforsyning direkte fra DCC-sporet sammen med vores 1,5 Ω shunt-komparator: Du må IKKE bruge en fuldbølge-ensretterbro (bridge rectifier) til GND1!

Hvis du sætter en ensretterbro mellem DCC J og K, vil broens minus-udgang (GND1) skiftevis blive koblet til J og K 8.000 gange i sekundet, hvilket kortslutter dine 1,5 Ω shunts gennem broens dioder og ødelægger målereferencen.

I stedet skal du bruge en halvbølge-ensretter (én enkelt hurtig Schottky-diode) fra DCC K-ledningen ned mod GND1 (som er bundet fast til DCC J-ledningen på centralsiden af dine shunts). På den måde ligger GND1 helt fast på J-potentialet hele tiden, mens kondensatoren lades op hver gang K er positiv i forhold til J!

### Diagram: Lokal 5V (VCC1) forsyning direkte fra Lenz DCC J & K

Hele kredsløbet på DCC-siden (1 stk. LM339 + 4x pull-up + primærsiden af ISO7740F) bruger tilsammen kun ca. 5–7 mA. En lille SMD lineær regulator (LDO) som MCP1702-5002E/MB (tåler op til 13.2V) eller 78L05 / LP2950-50 / AMS1117-5.0 / LM317L / HT7550 (tåler op til 24–30V, hvilket er vigtigt, da Lenz DCC ligger på 14–18V) klarer opgaven uden at blive varm:

* **Vigtig grænseværdi (30V $V_{RRM}$):** SK13 har en maksimal spærrespænding på **30V** (hvorimod SK14/SS14 tåler 40V). På et almindeligt Lenz H0-anlæg med ~15–16V DCC-spænding har du fin margen op til de 30V, men hvis du kører havebane/større skala med 20–22V DCC (hvor spidser ved sporskiftespoler kan ramme 28–30V), bør du gå ét trin op til **SK14** (40V) eller **SK16** (60V) i samme SMA-hus.

```text
   Lenz DCC K-wire -----------------[ 47 Ω / 0.5W ]----->| (BAV21 / SS16) ----+----+---> LDO IN
                                                     Hurtig diode              |    |
                                                                           [ 47µF ] [ 100nF ] (25V)

                                                                               |    |
   Lenz DCC J-wire (Central-side) ---------------------------------------------+----+---> GND1 (Fælles reference)
                                                                                    |
                                                                           [ Holtek HT7550-1 ] (SOT-89)
                                                                                    |
                                                                               +----+---> VCC1 (+5.0V)
                                                                               |
                                                                           [ 10µF ] (10V)
                                                                               |
                                                                              GND1
```

### Komponentvalg og forklaring (Mouser-venlige SMD-dele)

* Seriemodstand (47 Ω / 0.5W, f.eks. 1206 eller 2010): Dæmper strømstødet, når DCC-signalet tændes, og beskytter mod høje spændingsspidser fra sporskiftespoler/motorer på anlægget. Ved 7 mA forbrug giver den kun et beskedent spændingsfald på ~0,3V.
* Ensretterdiode (SS14 Schottky eller BAV21 hurtig switch-diode): DCC skifter med ca. 8–10 kHz, så en almindelig langsom 1N4007-diode bliver varm og lækker strøm baglæns. Brug en hurtig SS14 (40V 1A Schottky, SMA-hus) eller BAV21 (250V hurtig diode, SOT-23).
* Glattekondensator (47 µF / 25V eller 100 µF / 25V): Fordi vi bruger halvbølge-ensretning (og DCC har et RailCom-cutout på ~450 µs, hvor spændingen er 0V), skal denne kondensator holde spændingen oppe i pauserne. Ved 7 mA forbrug falder en 47 µF kondensator med under 0,1 V under et helt RailCom-cutout – så din VCC1 forbliver klippestabil.
* 5.0V LDO med høj indgangsspænding (HT7550-1 eller LP2950ACZ-5.0 / NCP785AH50T1G): Almindelige 3.3V/5V LDO'er (som AMS1117) tåler kun 15V ind og brænder af på et Lenz DCC-anlæg (som ofte giver 16V–18V spids). Vælg en LDO med maks. indgangsspænding på 24V–30V, f.eks.:
  * onsemi NCP785AH50T1G (SOT-223, op til 450V ind, 5.0V ud – Mouser nr.: 863-NCP785AH50T1G) – praktisk talt umulig at ødelægge på et modeljernbaneanlæg.
  * Microchip MCP1792T-5002H/DB (SOT-223, op til 55V ind, 5.0V ud – Mouser nr.: 579-MCP1792T-5002HDB).

Samlet overblik over hele dit printkort nu

Du har nu et komplet, fuldt galvanisk adskilt og støjfrit system fra skinne til Home Assistant:

1. DCC J & K -> GND1 + VCC1 (5V): Stabil lokal forsyning låst fast til J-ledningen.
2. 4x 1,5 Ω Shunt -> ILQ621GB-X017T: Analog belægning direkte ind på GPIO 4–7 på ESP32-S3.
3. 4x 1,5 Ω Shunt -> LM339 (15 mV tærskel) -> ISO7740FDBQR: Hurtige 250 kbps RailCom-signaler galvanisk isoleret ind på RX0–RX3 på MAX14830.
4. MAX14830 (4 MHz krystal) + WIZ850io (W5500) -> ESP32-S3-WROOM-1U: Kører ren ESP-IDF i ESPHome og leverer lange lokomotivadresser og sporbelægning direkte til Home Assistant over kablet LAN.

Skal jeg give dig de sidste opdaterede linjer til __init__.py og max14830_railcom.h, så occupancy_sensor-koblingen compiler med det samme i ESPHome, eller har du alt hvad du skal bruge til at gå i gang med dit PCB-layout?

## jeg skal have 4 stk rx indgange, og en int indgang

Her er det komplette principdiagram tilpasset dit behov med 4 RX-indgange (RX0–RX3) og én samlet interrupt-udgang (IRQ) til ESP32-S3 ved 250.000 baud.

MAX14830 samler automatisk interrupts fra alle fire UART-kanaler på den ene IRQ-pin (Pin 7), så ESP32-S3 kun behøver én enkelt interrupt-indgang til at overvåge alle 4 kanaler.

### Komplet diagram (4x RX + 1x INT + 4 MHz Krystal)

```txt
   ESP32-S3 (3.3V)                       MAX14830 (48-TQFN)                 Eksterne signaler
  +---------------+                     +-------------------+

  |           3V3 |----+--------------->| VA / VEXT / VL    |
  |               |    +---[ 10kΩ ]---->| SPI/I2C (Pin 1)   | (SPI-mode)
  |               |    +---[ 10kΩ ]---->| LDOEN   (Pin 2)   | (Intern 1.8V LDO)
  |               |    +---[ 10kΩ ]---->| IRQ     (Pin 7)   | (Pull-up påkrævet)
  |               |                     |                   |
  |  GPIO 11 (MOSI)|------------------->| MOSI/A1 (Pin 6)   |
  |  GPIO 13 (MISO)|<-------------------| MISO/SDA(Pin 3)   |
  |  GPIO 12 (SCLK)|------------------->| SCLK/SCL(Pin 4)   |
  |  GPIO 10 (CS)  |------------------->| CS/A0   (Pin 5)   |
  |               |                     |                   |
  |  GPIO 14 (INT) |<-------------------| IRQ     (Pin 7)   | (Fælles Interrupt)
  |  GPIO 21 (RST) |------------------->| RST     (Pin 8)   |
  |               |                     |                   |
  |               |       +---[ 4 MHz ]-+-> XIN   (Pin 11)  | (0.00% fejl @ 250k)
  |               |       +---[Krystal]-+-> XOUT  (Pin 12)  |
  |               |                     |                   |
  |               |                     | RX0     (Pin 15)  |<---[ RX Kanal 0 ] (3.3V TTL)
  |               |                     | RX1     (Pin 29)  |<---[ RX Kanal 1 ] (3.3V TTL)
  |               |                     | RX2     (Pin 34)  |<---[ RX Kanal 2 ] (3.3V TTL)
  |               |                     | RX3     (Pin 44)  |<---[ RX Kanal 3 ] (3.3V TTL)
  |               |                     |                   |
  |           GND |-------------------->| DGND / AGND / EP  |
  +---------------+                     +-------------------+
```

### Vigtige detaljer for de 4 RX-indgange og INT

* Håndtering af ubrugte TX- og CTS-pins. Da du kun bruger RX-delen, skal du lade de fire TX0–TX3 udgange stå uforbundne (flydende). De fire CTS0–CTS3 indgange bør derimod trækkes til GND (eller 3.3V via 10 kΩ), så de ikke står og svæver og skaber støj i chippen.
* Spændingsniveau på RX0–RX3. Når VEXT er forbundet til 3.3V, forventer RX0–RX3 et 3.3V logikniveau (UART TTL). Hvis dine signaler kommer fra RS-485/DMX eller RS-232, skal du sætte en transceiver (f.eks. MAX3485 eller MAX3232) foran hver RX-indgang.
* Sådan virker den fælles INT (IRQ). IRQ på Pin 7 er active-low (trækkes lav, når der er data) og open-drain, så den skal have en 10 kΩ pull-up modstand til 3.3V. På ESP32-S3 sætter du GPIO 14 til at trigge på FALLING edge.
* Hurtig aflæsning af hvilken kanal der har data. Når ESP32-S3 får et interrupt på GPIO 14, behøver du ikke gætte hvilken af de 4 RX-kanaler der har modtaget data. Du kan aflæse det globale register GlobalIRQ (adresse 0x1F) – de nederste 4 bits (IRQ0–IRQ3) viser øjeblikkeligt, hvilken UART-kanal der har udløst interruptet.

## der kan ske at alle 4 indgange får data på samme tid, da signalerne kommer fra railcom, jeg vil gerne at esp bliver programeret i esphome, da det skal arbejde sammen med home assistant

Hardwaremæssigt er MAX14830 ideel til samtidige RailCom-signaler på alle 4 kanaler, fordi hver UART-kanal har sin egen uafhængige 128-byte RX FIFO-buffer. Når alle 4 sporaftsnit modtager de korte 2- og 6-bytes RailCom-datagrammer præcis samtidig under DCC-cutouttet, griber MAX14830 alle bytes uden datatab, og ESP32-S3 kan derefter tømme bufferne én efter én over SPI.
Der er dog en vigtig ting omkring ESPHome, du skal tage højde for i dit design, før du låser dig fast på MAX14830:

### 1. ESPHome understøtter ikke MAX14830 direkte ud af boksen

ESPHome har ikke en indbygget YAML-komponent til MAX14830 (i modsætning til f.eks. WeiKai UART-udvidere som wk2168_spi). For at bruge MAX14830 i ESPHome skal du:

* Skrive en ESPHome External Component i C++ (som nedarver fra spi::SPIDevice), der sætter MAX14830-registrene op ved opstart, lytter på IRQ-pinnen, læser bytes fra de 4 FIFO-buffere og dekoder dine 4-til-8-bit RailCom-bytes.
* Alternativ uden ekstern chip: En ESP32-S3 har faktisk 3 indbyggede hardware-UART'er (UART0, UART1, UART2) samt en RMT-periferi (8 kanaler), der kan læse 250 kbps UART. Hvis du kun har 4 RailCom-kanaler, kan du evt. overveje at føre de 3 første direkte ind i ESP32-S3's egne hardware-UART'er og den 4. ind på RMT – så slipper du helt for MAX14830 og SPI-driverkode i ESPHome. (Hvis du derimod planlægger at udvide til 8 eller 16 spor senere, er MAX14830 via SPI den helt rigtige vej).

### 2. Sådan spiller RailCom sammen med MAX14830 og ESP32-S3

Når et tog sender RailCom-data i det lille DCC-cutout-vindue (typisk Kanal 1 på 2 bytes og Kanal 2 på 6 bytes ved 250.000 baud), sker følgende:

* Ingen kollision mellem kanaler: De 4 RX-modtagere i MAX14830 arbejder helt parallelt. Alle 4 kanaler lægger deres modtagne bytes i hver deres dedikerede FIFO-kø.
* Hurtig interrupt-håndtering: Da ESPHome kører en standard loop() på ca. 16 ms (hvilket er langsommere end intervallet mellem DCC-pakker), bør din C++-komponent bruge et rigtigt hardware-interrupt (attachInterrupt) på GPIO 14 (IRQ), så den straks tømmer FIFO-bufferne i MAX14830 og gemmer dekoder-adresserne i hukommelsen, klar til at blive sendt til Home Assistant.
* 4/8-bit dekodning: Husk at RailCom-bytes er kodet med en særlig 4-til-8 bit tabel (for at sikre DC-balance på skinnerne). MAX14830 modtager de rå 8-bit bytes, så din kode på ESP32-S3 skal slå hver byte op i RailCom-dekodningstabellen og tjekke fejlkoder (ACK/NACK/BUSY), før den opdaterer en text_sensor eller sensor i Home Assistant.
Vil du holde fast i MAX14830 (f.eks. fordi du skal bruge flere end 4 kanaler senere) og have hjælp til strukturen for en ESPHome External Component, eller vil du se hvordan du kan bruge ESP32-S3's indbyggede UART'er direkte i ESPHome?




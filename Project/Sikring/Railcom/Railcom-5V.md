# Railcom sensor's 5V forsyning

## Læs også disse

1. [Railcom_Simple](./Railcom_Simple.md) 
2. [Railcom med RP2040.md](./Railcom_med_RP2040.md) er en del af denne fortælling
3. [Railcom template for home assistant](./Railcom_HomeAssistant.md)
4. [Railcom beregninger](./Railcom_beregninger.md)
5. [Railcom-5V.md](./Railcom-5V.md)

## Hvordan du laver den flydende 5 V strømforsyning fra boosterens J/K-ledning til LM393 og optokoblerneEn komplet stykliste / pinout-oversigt for en 1- eller 2-kanals blokdetektor ?

Her er guiden til at opbygge en flydende 5 V strømforsyning fra dit DCC-sporsignal (J/K) samt en komplet stykliste og pinout-oversigt til en 2-kanals blokdetektor med en LM393 og optokoblere (f.eks. PC817).

Da et DCC-signal er en højfrekvent vekselspænding (firkantbølge på ca. ± 14 V til ± 18 V), skal vi ensrette det hurtigt og regulere det ned til 5 V, uden at det skaber en elektrisk forbindelse (stel/GND) mellem skinnerne og din centrale (S88/Arduino/LocoNet).

### 1. Sådan laver du den flydende 5 V strømforsyning

For at forsyne din LM393 og optokoblernes LED-side direkte fra boosterens J- og K-udgang, skal du bygge en lille ensretter- og reguleringskreds:

1. Hurtig brokobling (Ensretning): DCC-signalet skifter polaritet meget hurtigt (ca. 8 - 10 kHz). Almindelige ensretterdioder (som 1N4007) er for langsomme og bliver varme. Brug i stedet 4 stk. hurtige Schottky-dioder (f.eks. 1N5819) eller hurtige skiftedioder (1N4148).
   * Forbindelse: J og K går til vekselstrømsindgangene (~) på brokoblingen. Udgangene giver nu en "Flydende +15 V" og en "Flydende GND" (denne GND må aldrig forbindes til din Arduino/S88-stel!).
2. Udglatning: Sæt en elektrolytkondensator (100 μF / 25 V) mellem Flydende +15 V og Flydende GND for at fjerne rippel og holde spændingen stabil under korte udfald (f.eks. når et lokomotiv kører over et sporskifte).
3. Spændingsregulering til 5 V: Brug en lille lineær spændingsregulator, f.eks. 78L05 (TO-92 hus, op til 100 mA, hvilket er rigeligt til en LM393 og 2 optokoblere).
   * Forbindelse: Flydende +15 V til Input (ben 3 på 78L05), Flydende GND til GND (ben 2), og ud kommer en stabil Flydende +5 V på Output (ben 1).
   * Afkobling: Sæt en 100 nF (0,1 µF) keramisk kondensator tæt på 78L05's udgang og stel, samt en ekstra 100 nF helt tæt på LM393's forsyningsben.

### 2. Komplet stykliste (til 2 kanaler)

Denne liste dækker både strømforsyningen og 2 komplette detektorkanaler (f.eks. baseret på spændingsfaldet over antiparallelle dioder på J-ledningen).

|Komponent|Værdi / Type|Antal|Funktion|
|:---|:---|:---|:---|
|Komparator IC|LM393 (DIP-8)|1 stk.|Dobbelte komparatorer (1 til hver kanal)|
|Optokobler|PC817 (eller 2x i én: PC827)|2 stk.|Galvanisk adskillelse mellem spor og tilbagemelding|
|Spændingsregulator|78L05 (TO-92)|1 stk.|Laver stabil flydende 5 V til LM393|
|Ensretterdioder|1N5819 (Schottky)|4 stk.|Hurtig brokobling til DCC-strømforsyningen|
|Strømføler-dioder|1N5404 (3A) eller 1N4004 (1A)|4 stk.|2 antiparallelle pr. kanal til at skabe spændingsfald|
|Elektrolytkondensator|100 μF / 25 V|1 stk.|Udglatter den ensrettede DCC-spænding|
|Keramisk kondensator|100 nF (104)|2 stk.|Støjfiltrering ved 78L05 og LM393|
|Kondensator (forsinkelse)|10 μF / 16 V|2 stk.|Modvirker flimmer ved dårlig hjulkontakt (1 pr. kanal)|
|Modstand (spændingsdeler)|10 kΩ|4 stk.|Sætter referencetærskel for LM393|
|Modstand (filter/beskyttelse)|100 kΩ|2 stk.|Beskytter LM393-indgang mod spidsspændinger|
|Modstand (LED opto)|470 Ω|2 stk.|Begrænser strømmen gennem optokoblerens diode|
|Modstand (Pull-up)|10 kΩ|2 stk.|Pull-up på udgangssiden (kan udelades hvis Arduino INPUT_PULLUP bruges)|

### 3. Pinout-oversigt

#### A. LM393 (8-bens DIP-hus – set oppefra med hakket til venstre/top)

LM393 har såkaldte Open Collector-udgange. Det betyder, at udgangen trækker ned til Flydende GND, når den aktiveres. Derfor forbinder vi optokoblerens diode mellem Flydende +5 V og LM393's udgang.
* Pin 1 (OUT A): Udgang Kanal 1 → via 470 Ω modstand til Optokobler 1 (Pin 2 / Katode).
* Pin 2 (IN- A): Inverterende indgang Kanal 1 → til referencen (f.eks. 2,5 V via spændingsdeler eller 0,2 V over måledioden).
* Pin 3 (IN+ A): Ikke-inverterende indgang Kanal 1 → målesignal fra spor-afsnit 1.
* Pin 4 (GND): Forbindes til Flydende GND.
* Pin 5 (IN+ B): Ikke-inverterende indgang Kanal 2 → målesignal fra spor-afsnit 2.
* Pin 6 (IN- B): Inverterende indgang Kanal 2 → til referencen.
* Pin 7 (OUT B): Udgang Kanal 2 → via 470 Ω modstand til Optokobler 2 (Pin 2 / Katode).
* Pin 8 (VCC): Forbindes til Flydende +5 V.

#### B. PC817 Optokobler (4-bens DIP-hus – prikken markerer Pin 1)

Her opretholdes den galvaniske adskillelse. Venstre side (Pin 1 & 2) hører til sporet; højre side (Pin 3 & 4) hører til din styring.
* Pin 1 (Anode / +): Forbindes til Flydende +5 V.
* Pin 2 (Katode / -): Forbindes til 470 Ω modstanden fra LM393 (Pin 1 eller 7).
* Pin 3 (Emitter): Forbindes til System GND (din Arduino / S88 / LocoNet stel).
* Pin 4 (Collector): Forbindes til Digital Indgang på din Arduino / S88 (trækkes lav/0V ved tog på sporet).

#### C. 78L05 Spændingsregulator (TO-92 hus – set forfra på den flade side med benene nedad)

* Pin 1 (Venstre): OUT → Giver Flydende +5 V.
* Pin 2 (Midt): GND → Forbindes til Flydende GND.
* Pin 3 (Højre): IN → Forbindes til Flydende +15 V (efter brokobling og 100 μF kondensator).

#### Et vigtigt praktisk tip til DCC-målingen

Da DCC-spændingen på J-ledningen skifter mellem +15 V og -15 V i forhold til K, vil du kun få et positivt spændingsfald over dine måledioder (1N5404) i den ene halvperiode af DCC-signalet (når J er positiv i forhold til K).
For at LM393 ikke skal stå og blinke med 8 kHz, skal du lade udgangen (eller indgangen) oplade den 10 μF kondensator gennem en lille diode (f.eks. 1N4148) og aflade den langsomt gennem en 100 kΩ modstand. Det giver et helt rent og stabilt "tog detekteret"-signal til din optokobler, selv når DCC-signalet skifter polaritet eller hjulene hopper lidt på skinnerne.

Vil du have et komplet diagram (f.eks. som ASCII-tegning eller netliste) over, hvordan modstandene og kondensatorerne omkring LM393-indgangene skal forbindes til måledioderne på J-ledningen?

## jeg havde tænkt mig ikke at bruge brokobling men en enkelt dieode SK16 i Kledning

Ja, det er en rigtig god og meget brugt løsning til DCC-blokdetektorer – den sparer både plads og komponenter, og den gør det faktisk meget nemmere at måle strømmen.
Når du nøjes med en enkelt Schottky-diode (SK16) i stedet for en fuld brokobling, laver du det, man kalder en halvbølge-ensretning. Her er hvordan det fungerer, og de to vigtige ting, du skal være opmærksom på, når du kobler det sammen med din LM393:

### 1. Sådan kobler du strømforsyningen med én SK16

Da du sætter dioden i K-ledningen, bliver J-ledningen automatisk dit fælles referencepunkt (Flydende GND) for hele kredsløbet:

* J-ledning (fra booster): Forbindes direkte til Flydende GND (ben 4 på LM393 og ben 2 på 78L05).
* K-ledning (fra booster): Går ind i Anoden på din SK16-diode.
* Katoden på SK16 (stregen på dioden): Giver nu en pulserende Flydende +15 V (den lader kun op, når K er positiv i forhold til J).
* Udglatning (Vigtigt!): Fordi du kun lader kondensatoren op i halvdelen af tiden (halvbølge), skal din udglatningskondensator være lidt større for at undgå spændingsdyk. Brug 220 μF / 25 V (eller mindst 100 μF) mellem katoden på SK16 og J-ledningen (Flydende GND).
* Regulering: Fra katoden på SK16 (og kondensatoren) går du videre ind i din 78L05, præcis som før, for at få dine stabile Flydende +5 V.

### 2. Den store fordel (og én faldgrube) ved målingen

Fordi J-ledningen nu er din Flydende GND, skal dine strømføler-dioder (de to antiparallelle dioder til selve sporafsnittet) sidde i J-ledningen ude ved hvert blokafsnit.

* Fordelen: Når et tog holder i blokken, opstår der et spændingsfald på ca. 0,7 V over måledioderne i J-ledningen. Da J er dit nulpunkt (Flydende GND), kan LM393 måle dette 0,7 V signal direkte i forhold til sin egen GND, uden at du behøver besværlige spændingsdelere til at flytte niveauet.
* Faldgruben (RailCom og asymmetri): Når du trækker strøm fra K-ledningen gennem en enkelt SK16-diode for at føde dit kredsløb, belaster du kun den ene halvperiode af boosterens DCC-signal.
  * Er det et problem? Til 1–2 kanaler (ca. 10–15 mA forbrug) betyder det ingenting.
  * Hvornår skal man passe på? Hvis du bygger mange (f.eks. 16 eller 32) detektorer på samme booster med kun én diode, kan den skæve belastning skabe en lille DC-forskydning (asymmetri) i DCC-signalet. Det kan i sjældne tilfælde forvirre lokomotiver, der har "ABC-bremsning" (Asymmetric DCC) slået til i dekoderen.

Konklusion: Til en 1- eller 2-kanals detektor er én SK16 i K-ledningen og 220 μF kondensator en helt ideel og gennemprøvet løsning.

Skal vi gennemgå hvordan selve måledioderne i J-ledningen kobles til ben 2 og 3 på LM393, så du er helt sikker på, at den trigger rent på de 0,7 V?

## jeg kommer til at have omkring 32 sensor pr. booster

Når du skalerer op til 32 sensorer pr. booster, ændrer det regnestykket ret markant. Jeg vil kraftigt fraråde at bruge en enkelt SK16-diode (halvbølge-ensretning) til 32 kanaler.

Ved 32 aktiverede kanaler (hvis alle spor er optaget samtidig, f.eks. på en skyggebanegård) løber strømforbruget op i ca. 200–250 mA. Trækker du 250 mA udelukkende fra den ene halvperiode af DCC-signalet, skaber du en mærkbar skævvridning (DC-offset) på boosterens udgang. Det kan få dekodere til at tro, at der er aktiv ABC-bremsning, og det belaster boosterens udgangstrin unødigt skævt.

### Her er tre konkrete justeringer, du bør lave, når du bygger til 32 kanaler:

#### 1. Skift til fuld brokobling (4 stk. SK16)

I stedet for én SK16, så brug 4 stk. SK16 i en fuld brokobling. Da du alligevel bruger SMD-komponenter (SK16 er en DO-214AC/SMA SMD-diode), fylder fire stykker næsten ingenting på printet.

* Fordelen: Du trækker strøm ligeligt fra både den positive og negative halvperiode af DCC-signalet. Der opstår nul asymmetri, og boosteren belastes helt symmetrisk.

#### 2. Opgrader fra 78L05 til en almindelig 7805 (eller en lille DC/DC buck-converter)

En lille 78L05 i TO-92 hus kan maksimalt levere 100 mA. Med 32 optokoblere tændt samtidig (ca. 6–7 mA pr. stk. = ca. 200 mA + 16 stk. LM393) vil en 78L05 brænde af eller lukke ned pga. varme.

* Løsning A (Enkel): Brug en standard LM7805 i TO-220 eller DPAK (SMD) hus med en lille køleflade på printet. Ved 250 mA og 15 V indgangsspænding afsætter den ca. (15 V - 5 V) × 0,25 A = 2,5 W i varme, så den bliver lun, men holder fint.
* Løsning B (Bedst/Kold): Brug et lille færdigt 5 V step-down (buck) modul (f.eks. baseret på MP1584 eller LM2596). Det trækker kun ca. 90 mA fra sporet for at levere 250 mA ved 5 V, og det bliver slet ikke varmt.

#### 3. Udnyt den fælles strømforsyning smart

Du behøver naturligvis ikke 32 separate strømforsyninger. Du bygger én central flydende 5 V strømforsyning på dit 32-kanals print (eller pr. 16-kanals modul), som forsyner alle 16 stk. LM393 og alle 32 optokoblere.

### Sådan ser strømregnskabet ud for 32 kanaler:

* 16 stk. LM393: ca. 16 mA i alt (ca. 1 mA pr. chip).
* 32 stk. optokoblere (PC817): Hvis du sætter en 680 Ω eller 820 Ω formodstand ved 5 V, løber der ca. 5,5 mA gennem hver optokobler-LED (hvilket er rigeligt til at trække en S88- eller Arduino-indgang sikkert lav). Det giver maks. 32 × 5,5 mA = 176 mA, hvis alle 32 blokke er optaget på én gang.
* Samlet maks. forbrug: Under 200 mA på den flydende 5 V-side.
Bygger du alle 32 kanaler på ét samlet print eller som flere mindre moduler (f.eks. 2 x 16 eller 4 x 8 kanaler)? Hvis du fortæller mig det, kan vi tilpasse strømforsyningen og diagrammet præcis til din modulstørrelse.

## Hvad med en extern 5v power, jegnhar masser af 12 til rådighed?

Ja, en ekstern strømforsyning (med en lille 7805 til at lave 5 V ud af dine 12 V) er den absolut bedste og mest stabile løsning til 32 kanaler.
Når du bruger dine eksisterende 12 V til at føde komparator-siden af dine detektorer, slipper du for at trække strøm fra boosterens dyrebare DCC-signal, og du undgår al risiko for asymmetri eller støj på sporet.
Der er dog én helt afgørende regel, du skal overholde, for at du ikke brænder din booster eller central af:

### Den gyldne regel: 12 V-forsyningen SKAL være galvanisk adskilt!

Din 12 V strømforsyning (som du laver 5 V ud af) må ikke være den samme strømforsyning, som føder din booster, din central eller din Arduino/S88-bus.

* Hvorfor? Fordi 0 V (stel) fra din nye 5 V forsyning skal kobles sammen med boosterens J-ledning (som referencepunkt til LM393). Hvis 12 V-forsyningen deler stel med din booster eller Arduino, kortslutter du boosterens udgang gennem stellet!
* Løsningen: Brug en helt separat 12 V strømforsyning (f.eks. en klassisk "wall-wart" / stikprop-forsyning med 2 ben uden jord), som kun bruges til dine blokdetektorer. Så forbliver dine 5 V 100 % flydende i forhold til resten af anlægget, præcis som hvis du tog strømmen fra sporet.
(Bonus-tip: Hvis du har 2 eller 3 boostere på anlægget, skal hver booster-gruppe have sin egen separate 12 V strømforsyning til sine 32 detektorer, fordi boosterne ikke må få koblet deres J-ledninger sammen).

### Sådan kobler du det op (12 V → 5 V → 32 kanaler)

Når du har en dedikeret 12 V forsyning til en booster-gruppe på 32 kanaler, bliver det super enkelt og billigt:

1. Spændingsregulering (12 V → 5 V):
   * Sæt en standard LM7805 (TO-220) på dit detektorprint.
   * Input: +12 V (med en 100 μF / 25 V og en 100 nF kondensator til stel).
   * GND: 0 V fra 12 V-forsyningen.
   * Output: Stabil Flydende +5 V (med en 100 nF kondensator til stel).
   * Varme: Ved maks. belastning (alle 32 blokke optaget = ca. 200 mA) afsætter 7805'eren (12 V - 5 V) × 0,2 A = 1,4 W. En lille køleplade til 3 kroner på 7805'eren holder den helt kold.
2. Forbindelse til sporet (J-ledningen):
   * Forbind 0 V (Flydende GND) fra din 7805 direkte til boosterens J-ledning (før strømføler-dioderne).
   * Nu har alle dine 16 stk. LM393 et klippefast referencepunkt på J-ledningen, helt uden at belaste DCC-signalet.
3. Galvanisk adskillelse til styringen (Optokoblerne):
   * Selvom du bruger en ekstern 12 V forsyning, skal du beholde optokoblerne (PC817). Fordi "Flydende GND" nu er forbundet til J-ledningen, er der fuldt DCC-potentiale på LM393-siden. Optokoblerne sikrer, at din Arduino / S88 / LocoNet-bus stadig er 100 % beskyttet.

### Oversigt: Hvad vinder du ved denne løsning?

* Nul belastning på boosteren: Hele boosterens effekt går til togene.
* Perfekt DCC-signal: Ingen ensretterdioder på sporet, der kan skabe skævhed eller støj.
* Færre komponenter: Du sparer brokoblingen på hvert print og nøjes med én 7805 pr. 32-kanals enhed.

Har du tænkt dig at bruge separate 12 V stikprop-forsyninger (én pr. booster), eller vil du gerne høre, hvordan du kan bruge én fælles 12 V forsyning ved hjælp af en lille isoleret DC/DC-konverter (f.eks. en B1205S til ca. 15 kr.)?
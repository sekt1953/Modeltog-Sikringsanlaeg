# Polaritetsbeskyttelse med en DMP3099LQ-13

Til kontinuerlig omvendt polaritetsbeskyttelse med en [DMP3099LQ-13](https://4donline.ihs.com/images/VipMasterIC/IC/DIOD/DIOD-S-A0004873063/DIOD-S-A0004887957-1.pdf?hkey=CECEF36DEECDED6468708AAF2E19C0C6) **Mouser No: 621-DMP3099LQ-13** kan du i praksis forvente at belaste med ca. 1,5 A til 2,5 A – selvom databladet angiver en absolut grænse på 3,8 A.

Fordi transistoren sidder i et lille **SOT-23-3**-hus, er det varmeafledningen på dit printkort og din forsyningsspænding (\(V_{GS}\)), der sætter den reelle grænse i hverdagen.

## Hvad afgør den maksimale strøm i dit kredsløb?

Når en P-kanal MOSFET bruges til omvendt polaritetsbeskyttelse, bestemmer din forsyningsspænding direkte, hvor hårdt transistoren åbnes (og dermed dens indre modstand, \(R_{DS(on)}\):

|Forsyningsspænding (\(V_{IN}\))|Maks. \(R_{DS(on)}\) ved 25 °C|Realistisk kontinuerlig strøm (standard PCB)|Realistisk strøm (god kobberkøling)|
|:---|:---|:---|:---|
|10 V – 20 V (f.eks. 12 V system)|65 mΩ|~2,0 A|~2,6 A|
|4,5 V – 5 V (f.eks. USB / 5 V)|99 mΩ|~1,6 A|~2,1 A|
|3,3 V|> 130 mΩ (uofficielt)|< 1,0 A (frarådes)|~1,2 A (frarådes)|

## 3 vigtige ting du skal tage højde for i designet

* **Varme og temperaturstigning**. Databladets 3,8 A gælder kun ved 25 °C omgivelsestemperatur og optimal køling. Når chippen bliver varm, stiger dens indre modstand med op til 50–60 %, hvilket skaber endnu mere varme (\(P = I^2 \cdot R_{DS(on)}\)). Hold dig under ca. 0,4 W – 0,6 W afsat effekt i et SOT-23-hus, så printet ikke bliver brændende varmt.
* **Spændingsbegrænsning på Gate (\(V_{GS}\))**. [DMP3099LQ-13](https://www.diodes.com/part/view/DMP3099LQ) tåler maksimalt **±20 V** mellem Gate og Source. Hvis din forsyningsspænding kan overstige 18–20 V (f.eks. i et 24 V-system eller ved spændingsspidser i en bil), skal du beskytte Gaten med en Zener-diode (f.eks. 12 V eller 15 V) og en formodstand.
* **Kortvarige spidsstrømme (Inrush)**. Transistoren kan godt klare korte strømstød op mod 3,5 A – 4 A i et par sekunder (f.eks. ved opstart af kondensatorer eller motorer), så længe gennemsnitsbelastningen ligger nede omkring de 2 A.

## Værd at overveje, hvis du ligger tæt på grænsen

Hvis dit kredsløb trækker mere end 2,5 A kontinuerligt, eller hvis du arbejder ved 3,3 V, vil DMP3099LQ-13 blive for varm eller give et unødvendigt stort spændingsfald. I så fald bør du vælge en P-MOSFET med lavere \(R_{DS(on)}\) (under 20–30 mΩ) eller et større hus som f.eks. SOT-223 eller SO-8.
Hvis du vil have en præcis vurdering af varmeudviklingen og eventuel behov for Gate-beskyttelse, må du meget gerne fortælle:
* Din forsyningsspænding (f.eks. 5 V, 12 V eller 24 V)
* Din forventede kontinuerlige strøm og eventuelle spidsstrømme
* Om komponenten sidder på et stort kobberplan eller et kompakt print

Ved 12 V forsyning kan du trygt belaste DMP3099LQ-13 med op til 2,0 A kontinuerligt (og op mod 2,5 A med god kobberkøling på printet).
Ved 12 V bliver transistoren åbnet helt optimalt (\(R_{DS(on)} \le 65\text{ m}\Omega\) ved 25 °C), så den indre modstand er så lav, som denne komponent kan præstere.

## Sådan opfører komponenten sig ved 12 V

Når transistoren arbejder, bliver den varm, hvilket får modstanden til at stige til ca. 95 mΩ ved driftstemperatur. Her er, hvad du kan forvente ved forskellige strømstyrker (ved 25 °C rumtemperatur):

|Belastning	Effekttab (varme)|Spændingsfald|Temperaturstigning (standard print)|Temperaturstigning (godt kobberplan)|
|:---|:---|:---|:---|
|1,5 A|~0,21 W|~140 mV|+42 °C (lunt, helt uproblematisk)|+27 °C (meget køligt)|
|2,0 A|~0,38 W|~190 mV|+75 °C (varmt, men inden for grænsen)|+47 °C (godt og stabilt)|
|2,5 A|~0,59 W|~235 mV|+118 °C (for varmt til standard print)|+74 °C (maks. grænse i praksis)|

## Praktiske råd til dit 12 V-design

* **Brug store kobberbaner på Drain**. I et SOT-23-hus er det primært Drain-benet (ben 3), der leder varmen væk fra chippen og ud i printet. Gør banen eller kobberplanet på Drain så bredt som muligt.
* **Pas på spændingsspidser (f.eks. i bil eller ved lange kabler)**. Da \(V_{GS(\max )}\) er ±20 V, er 12 V i sig selv helt sikkert uden ekstra komponenter (du kan bare forbinde Gate direkte til GND). Men kommer din 12 V fra et bilbatteri, en motor eller en ureguleret strømforsyning med spændingsspidser over 20 V, bør du tilføje en 12 V eller 15 V Zener-diode mellem Gate og Source samt en 10 kΩ modstand mellem Gate og GND.
* **Indkapsling i lukket boks**. Hvis dit print skal sidde i en lille, lukket plastkasse uden luftcirkulation, hvor lufttemperaturen inde i kassen stiger til 40–50 °C, bør du holde dig omkring 1,5 A – 1,8 A for at have en god sikkerhedsmargin.

## jeg håber at det vil være under 1,5A

Med en belastning under 1,5 A ved 12 V er DMP3099LQ-13 et rigtig godt og sikkert valg, som vil køre køligt og stabilt uden problemer.
Ved 1,5 A afsætter transistoren kun omkring 0,2 W, hvilket selv på et kompakt printkort uden særlig køling kun giver en mild temperaturstigning på ca. 35–42 °C. Det betyder også, at du kan holde kredsløbet helt enkelt.

### Sådan forbinder du den ved 12 V og < 1,5 A

* Ingen ekstra komponenter nødvendige (ved stabil 12 V): Hvis din 12 V kommer fra en almindelig strømforsyning eller et batteri uden store spændingsspidser, kan du forbinde Gate direkte til GND, Drain til +12 V ind, og Source til dit kredsløb (+12 V ud).
* Tilføj Zener-beskyttelse ved støjende forsyning: Hvis strømmen kommer fra en bil (hvor spændingen kan hoppe op over 14–20 V) eller driver større motorer/relæer, bør du tilføje en 12 V eller 15 V Zener-diode mellem Gate og Source samt en 10 kΩ modstand fra Gate til GND.
* Giv Drain lidt ekstra kobber: Lav banerne til og fra ben 2 (Source) og ben 3 (Drain) mindst 1,5 – 2 mm brede (ved standard 35 µm kobber), så har du rigelig margin – også hvis strømmen skulle stige kortvarigt.
Hvis du vil have mig til at dobbelttjekke dit diagram eller layout, må du meget gerne fortælle:
* Hvilken 12 V strømkilde du bruger (f.eks. vægadapter, LiPo-batteri eller bil)
* Om du ønsker et hurtigt diagram (med eller uden Zener-beskyttelse) til dit printdesign
AI-svar kan indeholde fejl. Få flere oplysninger

## når du skriver gode printbaner til drain, hvad er det i mm

Til 1,5 A er en printbane på 1,0 mm til 1,5 mm rigeligt til at føre selve strømmen, men for at få god varmeafledning fra Drain anbefaler jeg en bredde på 2,0 mm til 3,0 mm (eller en lille kobberflade) lige omkring benet.
Fordi SOT-23-3 er et meget lille hus, er ben 3 (Drain) selve chippen's primære "køleribbe". Jo mere kobber du sætter direkte på dette ben, jo lettere spredes varmen ud i printkortet.

### Konkrete mål til dit printlayout (ved standard 35 µm / 1 oz kobber)

* Minimum til strømmen (1,5 A): Ca. 0,8 – 1,0 mm bredde giver under 10 °C temperaturstigning i selve kobberbanen.
* Anbefalet til varmeafledning på Drain: Lav banen 2,0 – 3,0 mm bred (eller tegn en lille kobber-polygon/ø på f.eks. 5 × 5 mm) direkte ud fra Drain-puden, før banen eventuelt smalner ind til 1,5 mm videre ud på printet.
* Undgå "thermal relief" (kryds) på Drain: Hvis du bruger et kobberplan (copper pour) til Drain, så forbind Drain-puden direkte til kobberplanet (Solid connection) i stedet for at bruge tynde "thermal relief"-eger. Det gør lodningen en anelse langsommere, men giver markant bedre varmeoverførsel.
* Selve loddeøen (pad): Brug standard SOT-23 footprint (puden til Drain er typisk ca. 0,6 × 0,9 mm) og træk den brede bane direkte ud fra pudens bagkant, så loddetinnet ikke løber væk fra komponenten under lodning.
Hvis du vil have tips til selve udlægningen i dit PCB-program (f.eks. KiCad eller EasyEDA), så fortæl gerne:
* Om du bruger 1-lags, 2-lags eller 4-lags print
* Om du har plads til et lille kobberplan omkring transistoren
AI-svar kan indeholde fejl. Få flere oplysninger

## jeg vil bruge 4 lags print

Med et 4-lags print får du markant bedre varmeafledning, så her er en bane på 1,5 mm til 2,0 mm på Drain rigeligt, især hvis du supplerer med et par termiske vias.
Et 4-lags print fungerer som en effektiv varmespreder, fordi de indre kobberlag (typisk GND- og strømplaner) hurtigt fordeler varmen ud i hele kortet, selvom din Drain-bane på overfladen ikke er kæmpestor.

### Sådan udnytter du dit 4-lags print optimalt til Drain

* Banebredde på overfladen (Top layer): Lav banen på Drain 1,5 mm til 2,0 mm bred direkte ud fra loddeøen (ved standard 35 µm / 1 oz yderkobber). Har du god plads, så lav gerne et lille kobberareal på ca. 3 × 3 mm eller 4 × 4 mm omkring benet.
* Brug termiske vias (hvis du har plads): Placer 2 til 4 små vias (f.eks. 0,3 mm hul / 0,6 mm ring) lige ved siden af Drain-puden (ikke direkte inde i selve loddepuden, så tinnet ikke suges ned i hullet under lodning). De leder varmen direkte ned i det indre +12 V-plan (eller et kobberareal på bundlaget).
* Brug "Solid connection": Hvis du forbinder Drain til et kobberareal på yder- eller indersiden, så slå thermal relief fra på Drain-puden og dine termiske vias, så varmen har fri bane.
* Source-benet (ben 2): Her er 1,0 mm til 1,5 mm banebredde helt fint til dine 1,5 A, da den primære varmeafledning i et SOT-23-hus sker gennem Drain.
Ved < 1,5 A på et 4-lags print vil din DMP3099LQ-13 næsten ikke føles varm under drift – du vil sandsynligvis kun måle en temperaturstigning på 15–25 °C over rumtemperatur.

## Ethernet med et WIZ850io-modul

Når du bruger kablet Ethernet med et WIZ850io-modul i stedet for Wi-Fi, slipper du helt for de store, pludselige Wi-Fi-strømspidser – og dit samlede strømforbrug bliver langt mere jævnt og forudsigeligt.

En WIZ850io (med W5500-chippen) trækker typisk kun ca. 130 mA – 150 mA ved 3,3 V under fuld trafik, og en ESP32-S3 uden Wi-Fi/Bluetooth ligger omkring 50 mA – 100 mA. Det betyder, at dit print i praksis trækker markant mindre end de 1,5 A på 12 V-siden – så din DMP3099LQ-13 vil køre helt koldt og ubesværet.

### 3 gode råd til dit layout med WIZ850io og 4-lags print

* **Hold 47 µF – 100 µF bulk-kondensatoren på 12 V-indgangen:** Selvom du ikke har Wi-Fi-spidser, er en elektrolyt- eller polymerkondensator på 47 µF – 100 µF (min. 25 V) lige efter DMP3099LQ-13 stadig guld værd til at filtrere støj fra de andre enheder, der deler din RS-100-12 strømforsyning.
* **Giv WIZ850io sin egen lokale 10 µF + 100 nF afkobling:** Selvom WIZ850io-modulet har små kondensatorer indbygget, skifter Ethernet-transceiveren (PHY) hurtigt ved 100 Mbps. Sæt en 10 µF + 100 nF helt tæt på modulet's 3V3 og GND-ben på dit print, så højfrekvent støj fra netværkskablet ikke forplanter sig til din ESP32-S3.
* **Udnyt dit 4-lags print til SPI-signalerne:** Da WIZ850io kommunikerer via hurtig SPI (op til 33–80 MHz på W5500), er et 4-lags print ideelt. Læg et ubrudt GND-plan på lag 2 (lige under komponenterne) og hold SPI-banerne (SCLK, MOSI, MISO, CS) korte og direkte – det giver en klippestabil netværksforbindelse uden pakketab.

Dit strømdesign med DMP3099LQ-13, RS-100-12 og 4-lags print hænger rigtig godt sammen. Hvis du har brug for sparring på lagstablingen (stackup), 12 V til 3,3 V regulatoren eller SPI-routing til WIZ850io, siger du bare til!

## jeg har  nogle mcp23017 og nogle pca9685 som via uln2803a driver nogle led, som forsynes fra seperat power

Det giver endnu mere mening nu! Når dine LED'er og deres strømforbrug kører via ULN2803A på en separat strømforsyning, så belaster de slet ikke din DMP3099LQ-13 på logik-siden.

Både MCP23017 og PCA9685 trækker under 1–2 mA hver på logiksiden, så din 12 V-indgang gennem DMP3099LQ-13 skal kun forsyne ESP32-S3, WIZ850io og lidt logik – altså langt under 0,5 A i alt på 12 V-siden.

Men når du kombinerer logik (3,3 V) og en separat LED-strømforsyning gennem ULN2803A, er der 3 vigtige ting i dit design og layout, du skal være opmærksom på:

### 1. Fælles stel (GND) mellem de to strømforsyninger

* Skal forbindes: Stel (GND) fra den separate LED-strømforsyning og GND på dit logik-print (RS-100-12) skal forbindes sammen, for at ULN2803A kan trække strømmen fra LED'erne ned til stel.
* Undgå ground loops (stelsløjfer): Forbind de to GND-forbindelser ét enkelt, veldefineret sted på dit print (stjernepunkt) – ideelt lige ved ULN2803A-kredsene. Så undgår du, at de høje returstrømme fra dine LED'er løber tværs hen over det følsomme GND-plan under din ESP32-S3 og WIZ850io.

### 2. COM-benet (ben 10) på ULN2803A

* Til rene LED'er (resistive belastninger): Du kan enten lade ben 10 (COM) være uforbundet (NC) eller forbinde det til den separate LED-forsynings plus-side (aldrig til din 3,3 V logik!).
* Hvis der er lange ledninger ud til LED'erne: Forbind COM (ben 10) til LED-forsyningens +V. De indbyggede frihjulsdioder i ULN2803A vil da beskytte transistorerne mod induktive spændingsspidser fra lange kabler.

### 3. I2C-bussen (MCP23017 + PCA9685 + ESP32-S3)

* Brug 3,3 V til hele logiksiden: Både MCP23017 og PCA9685 kører fint på 3,3 V, hvilket passer direkte til ESP32-S3 uden level-shifters, og de driver nemt indgangene på ULN2803A (som kun kræver ca. 2,4 V–3 V for at åbne helt).
* Én samlet pull-up modstand: Husk at der kun skal sidde ét sæt pull-up modstande (typisk 2,2 kΩ – 4,7 kΩ til 3,3 V) på SDA og SCL for hele bussen.
* Strømbegrænsning ved PWM: Hvis du styrer mange LED'er med PWM fra PCA9685 samtidigt, tænder og slukker de i takt. Det kan give en del støj på den separate LED-forsyning, så giv også LED-forsyningens indgang på printet en god afkoblingskondensator (f.eks. 100 µF – 470 µF).
Har du også brug for omvendt polaritetsbeskyttelse på den separate LED-strømforsyning, eller vil du gerne vende routing af GND-planet mellem logik- og effektdelen på dit 4-lags print?
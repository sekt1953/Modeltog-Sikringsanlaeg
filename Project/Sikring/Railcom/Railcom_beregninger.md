# Railcom beregninger

## Læs også disse

1. [Railcom_Simple](./Railcom_Simple.md) 
2. [Railcom med RP2040.md](./Railcom_med_RP2040.md) er en del af denne fortælling
3. [Railcom template for home assistant](./Railcom_HomeAssistant.md)
4. [Railcom beregninger](./Railcom_beregninger.md)
5. [Railcom-5V.md](./Railcom-5V.md)

## Kan en lenz power booster være anbragt midt i forsynings kablerne J & K

Ja, du kan godt anbringe boosteren fysisk midt på banen ved dine J- og K-kabler, men den må ikke kobles ind på selve J- og K-kablerne fra din centralstation.
Det er faktisk en rigtig god idé at placere boosteren fysisk tæt på det afsnit af banen, den skal forsyne, fordi korte J- og K-ledninger mindsker spændingstab og elektrisk støj. Du skal blot være helt skarp på, hvordan den kobles til:

### Sådan gør du det rigtigt

* Adskil strømkredsene (Booster-afsnit). Du må aldrig koble en booster direkte på de eksisterende J- og K-kabler fra en anden central eller booster. Det vil kortslutte udgangene og ødelægge udstyret. Banen skal deles op i separate strømafsnit med isolerede skinnelasker på begge skinner (både J og K) mellem hvert afsnit.
* Styresignalet skal komme fra C, D og E. Boosteren (f.eks. en Lenz LV101, LV102 eller LV103) henter sit digitale datasignal fra centralstationen via styrebussen C, D og E. Du kan altså sagtens trække styrekablerne C, D og E ud til midten af banen, placere boosteren der, og derefter føre helt nye, korte J- og K-kabler fra boosteren ud til det isolerede baneafsnit.
* Husk egen strømforsyning. Boosteren skal også have strøm fra sin egen transformator (tilsluttet terminalerne U og V), og du skal sikre dig, at J og K vender ens (samme fase) i alle baneafsnit, så det ikke kortslutter, når et tog kører over isoleringen.
Hvis du vil være helt sikker på din opsætning, så fortæl mig gerne:
* Hvilken Lenz-central og booster-model du bruger (f.eks. LZV200, LV102 eller LV103)
* Om du bruger tilbagemeldingsmoduler (som LB101) på banen
Så kan jeg tjekke de præcise tilslutninger for dit udstyr.

## Jeg er ved at bygge Railcom-mondul

Ja, når du bygger med RailCom, er det stadig præcis samme princip: Boosteren må ikke kobles ind på J- og K-ledningerne fra centralen, men skal have sit eget isolerede baneafsnit – og dit RailCom-modul skal sidde efter boosteren (mellem boosteren og skinnerne).
Når du arbejder med RailCom og Lenz-boostere, er der tre helt afgørende ting, du skal være opmærksom på, for at det virker:

### 1. Boosteren skal understøtte RailCom (Cutout)

For at et RailCom-modul kan "lytte" efter svar fra lokomotivets dekoder, skal boosteren lave et mikroskopisk ophold i strømmen (det såkaldte RailCom Cutout).
* Moderne Lenz-boostere som LV102 og LV103 har indbygget RailCom-generator og kan bruges (på LV102 skal RailCom slås til via CV'er/opsætning, hvis det ikke er aktivt).
* Ældre boostere som LV100 og LV101 kan ikke lave dette cutout. Hvis du bruger en af dem, vil dit RailCom-modul ikke virke i det baneafsnit, boosteren forsyner.

### 2. Rækkefølgen i ledningsføringen

Hvis du placerer boosteren fysisk midt på banen for at undgå spændingstab i lange J- og K-kabler, skal forbindelsen bygges op i denne rækkefølge:

1. Centralstationen sender styresignalet videre gennem C, D og E ud til boosteren.
2. Boosteren (anbragt midt på banen) forstærker signalet og sender ny J og K ud (med indbygget RailCom-cutout).
3. RailCom-modulet (f.eks. en Lenz LRC120, LRC135 eller et selvbygget modul) indsættes på J- og K-ledningen mellem boosterens udgang og selve sporet.

### 3. Pas på krydsning mellem booster-afsnit

* Dobbelt-isolering: Et RailCom-modul måler strømmen i et lokalt afsnit. Hvis et lokomotiv kører hen over en overgang mellem centralens J/K-afsnit og boosterens J/K-afsnit uden fuld isolering på begge skinner, kortslutter du ikke bare boosteren – du forstyrrer også RailCom-aflæsningen i hele området.
* Global vs. Lokal detektor: Bygger du en global detektor (som læser hele booster-afsnittet på én gang), kan den sidde lige ved boosterens udgang. Bygger du en lokal detektor til specifikke blokke (til f.eks. togstyring på PC), skal den placeres ved de enkelte isolerede blokafsnit.
Spændende projekt! Hvis du vil have sparring på selve opbygningen, så fortæl gerne:
* Om det er en global eller lokal RailCom-detektor, du er ved at bygge (og evt. hvilket diagram/projekt du bygger efter)
* Hvilken Lenz-booster (f.eks. LV102 eller LV103) der skal forsyne den
Så kan jeg hjælpe med at tjekke, om tilslutningen og cutout-signalet spiller sammen.

## Mine J & K kabler føres ud til flere mindre afsnit, med hver sin railcom og sporbesat sensor

Ja, i din opbygning med mange mindre blokafsnit fungerer det rigtig godt at anbringe boosteren fysisk midt ude ved fordelingpunktet – men alle de blokke, som boosteren forsyner, skal kobles udelukkende på boosterens J og K (og altså helt adskilles fra centralstationens J og K).
Når du kombinerer booster, sporbesatmelder og RailCom i mange små afsnit, er den elektriske rækkefølge og adskillelsen mellem grupperne helt afgørende.

### Sådan bygger du forgreningen op

Du skal opdele din bane i "booster-distrikter". Hvis centralstationen forsyner halvdelen af dine blokke, og boosteren forsyner den anden halvdel, skal forbindelsen ud til hver enkelt blok i booster-distriktet se sådan ud:

1. Styresignal til boosteren: Træk styrebussen (C, D, E) fra centralstationen ud til boosteren, som du placerer centralt for de blokke, den skal drive.
2. Hovedstamme fra boosteren: Fra boosterens udgang (J og K) trækker du en lokal hovedledning hen til dine kombinerede RailCom- og sporbesat-moduler.
3. Forgrening ud til de små afsnit:
   * J-ledningen går igennem din sporbesat- og RailCom-sensor (én kanal pr. blok) og derefter ud til den isolerede skinne i det enkelte blokafsnit.
   * K-ledningen føres direkte ud som fælles returledning til alle skinnerne i samme booster-distrikt.

### 3 vigtige fælder i en opbygning som din

* Bland aldrig K-ledninger (fælles retur) mellem central og booster: Selvom K ofte bruges som "fælles nul" på et anlæg, skal K-ledningen fra centralstationen og K-ledningen fra boosteren holdes 100 % adskilt. Hvis de rører hinanden (eller via en fælles sporbesatmelder), kortslutter du udgangene, og dine RailCom- og sporbesat-sensorer vil give falske meldinger.
* Hold hvert modul inden for samme booster-distrikt: Hvis du bygger moduler med f.eks. 4 eller 8 kanaler (som f.eks. Lenz LB101 / LRC135 eller DIY-projekter som Arcomora/OpenDCC), så må alle kanaler på det samme printkort kun tilsluttes én booster (eller kun centralen). Bland aldrig to forskellige boostere på samme detektor-print.
* Brug spændingsfald-kompensation (dioder) ved behov: Da en strømføler + RailCom-detektor skaber et lille spændingsfald (typisk 0,7–1,4 V) på vej ud til blokken, bør eventuelle overvågede strækninger uden sensor (f.eks. sporskifter mellem blokkene) forsynes gennem et par antiparallelle dioder fra samme booster. Så oplever lokomotivet ikke et ryk i farten, når det kører ud af en blok.
Det lyder som en rigtig gennemført blok-opbygning! Hvis du vil have et ekstra tjek på selve elektronikken, så sig endelig til:
* Om det er Lenz' egne moduler eller et selvbygget design (f.eks. Arduino/ESP32 eller OpenDCC), du lodder sammen
* Hvilken tilbagemeldingsbus du bruger ind til styringen (f.eks. RS-bus, LocoNet eller BiDiB)
Så kan jeg hjælpe med at sikre, at stel/masse-forbindelserne mellem booster og tilbagemeldingsbus ikke laver en uønsket stelsløjfe.

## Jeg vil læse Railcom-info over 1,5 R modstand ind i en opamp og optokobler

Ja, en 1,5 Ω shunt-modstand kombineret med en op-amp og en optokobler er en klassisk og velfungerende opbygning til en RailCom-detektor – men der er tre kritiske krav til hastighed, overspændingsbeskyttelse og nul-reference, du skal have styr på, for at det virker.

### 1. Optokobleren skal være en hurtig digital type (250 kbaud)

RailCom-data sendes som et serielt UART-signal med hele 250.000 baud (en bit-varighed på kun 4 mikrosekunder).

* Brug IKKE standard optokoblere som PC817, 4N25 eller CNY17. De har en stigetid/faldetid på 4–18 µs og vil fuldstændig udglatte signalet til en ubrugelig grød.
* Vælg en højhastigheds-optokobler som f.eks. 6N137, HCPL-2630 eller TLP2361. De er bygget til logiske højhastighedssignaler og håndterer 250 kbaud uden problemer.

### 2. Signalniveauer og beskyttelse over 1,5 Ω modstanden

Under det normale DCC-signal løber hele togstrømmen igennem din 1,5 Ω modstand, mens selve RailCom-svaret under cutout kun er en lille strømpuls fra dekoderen:

* Selve RailCom-signalet: En dekoder sender typisk med ca. 30 mA strømpulser (NMRA-standarden siger min. 10 mA, typisk 25–35 mA). Over din 1,5 Ω modstand giver 30 mA et spændingsfald på kun 45 mV (og ned til 15 mV ved svage dekodere). Din op-amp (som fungerer som komparator eller differentialforstærker) skal derfor have en lav input-offset (f.eks. en hurtig rail-to-rail op-amp eller komparator som LM393 / MCP6002 / TLV3501) med en tærskel på omkring 10–15 mV.
* Beskyttelse mod normal kørestrøm (Antiparallelle dioder): Når et tungt tog (f.eks. 1 A) kører igennem blokken uden for cutout-vinduet, skaber det \(1\text{ A} \times 1,5\text{ }\Omega = 1,5\text{ V}\) (og ved en kortslutning på banen endnu mere). Sæt to antiparallelle ensretterdioder (f.eks. 1N4004 eller 1N5401) parallelt over din 1,5 Ω modstand. Det begrænser spændingsfaldet til ca. 0,7 V ved normal drift og beskytter din op-amp mod overspænding ved kortslutning, mens dioderne er helt "usynlige" ved de 45 mV, som RailCom-signalet udgør.

### 3. Placering af booster og stelforbindelse (Galvanisk adskillelse)

Fordi du bruger en optokobler på udgangen af din op-amp, opnår du fuld galvanisk adskillelse mellem skinnestrømmen (J & K) og din mikrocontroller/tilbagemeldingsbus:

* Ingen stelsløjfer mellem booster og central: Det betyder, at du sagtens kan placere din Lenz-booster ude midt ved dine forgreninger og sætte et RailCom-kredsløb på hver blok i booster-afsnittet, uden at boosterens J/K-potentiale karambolerer med centralstationens eller din PC/mikrocontrollers GND.
* Op-ampens forsyning: Husk at op-ampen (på "skinne-siden" før optokobleren) skal have sin egen flydende forsyning, der følger det lokale booster-afsnit (ofte lavet lokalt ud fra DCC-spændingen via en ensretter, en lille kondensator og en 5 V regulator/zenerdiode), så du bevarer den galvaniske adskillelse.
* Træk boosteren rent: Som vi var inde på tidligere, føres styrebussen C, D, E ud til boosteren midt på banen, og boosterens J og K føres derfra videre ud gennem dine 1,5 Ω modstande til de enkelte isolerede blokke.
Hvis du vil, kan vi kigge nærmere på selve kredsløbet:
* Hvilken op-amp/komparator og optokobler du har liggende til projektet
* Om modulet kun skal læse RailCom-data, eller om du også bruger den samme 1,5 Ω modstand til sporbesat-detektering
Så kan jeg hjælpe med at tjekke modstandsværdier og tærskelspændinger til din opstilling.

## Er det en ide med en højere modstands værdi?

Nej, som udgangspunkt er det ikke en god idé at gå særlig meget højere op end 1,5 Ω – faktisk ligger standarden i de fleste gennemprøvede RailCom-detektorer på mellem 1,0 Ω og 2,2 Ω.
Hvis du hæver modstanden (f.eks. til 4,7 Ω eller 10 Ω), får du ganske vist et højere spændingssignal til din op-amp, men det giver tre alvorlige ulemper i praksis:

### 1. Du overbelaster dekoderens RailCom-sender

En lokomotivdekoder sender sit RailCom-svar ved kortvarigt at kortslutte de to skinner inde i dekoderen gennem en lille indbygget strømbegrænser/modstand.

* Hvis modstanden ude i dit detektor-kredsløb bliver for høj, kan dekoderen ikke længere drive de ca. 30 mA gennem sløjfen.
* Resultatet er, at du ikke får et tilsvarende højere spændingsfald – du mister i stedet strømstyrke og risikerer, at ældre eller svage dekodere slet ikke kan sende et stabilt signal.

### 2. Større spændingstab og varme ved normal kørsel

Selvom du sætter antiparallelle dioder (0,7 V) hen over modstanden til at tage de store strømme, vil en højere modstand betyde, at dioderne begynder at lede ved langt lavere togstrøm:

* Ved 1,5 Ω skal der ca. 450 mA til, før dioden overtager strømmen (så små lokomotiver kører rent gennem modstanden).
* Ved 10 Ω overtager dioden allerede ved 70 mA. Så vil selv et enkelt lokomotiv give et fast spændingsfald på 0,7 V, og modstanden skal afsætte unødig varme hele tiden.

### 3. Mængden af støj vokser i takt med signalet

En højere modstand gør ikke bare dit ønskede RailCom-signal større – det forstærker også den elektriske støj fra skinnerne, motorbørster og kondensatorer i vognene præcis lige så meget. Signal-støj-forholdet (SNR) bliver altså ikke bedre af at øge modstanden.

### Hvornår giver det mening at ændre lidt på værdien?

* Hold dig på 1,5 Ω (eller op til 2,2 Ω): Det giver et fint arbejdsområde på 35–65 mV ved 25–30 mA RailCom-strøm. Med en fornuftig op-amp (som f.eks. LM358, MCP6002 eller TLV2372) forstærket 20–50 gange, har du over 1 volt rent signal at arbejde med ind i en komparator eller direkte mod optokoblerens LED.
* Husk belastningsmodstanden (Lenz-kravet): I selve boosteren (f.eks. en Lenz LV102/LV103) sidder der allerede en indbygget shunt-modstand på ca. 1,5–2,2 Ω til at skabe selve RailCom-cutout'et. Jo højere modstand du lægger oveni ude i hvert blokafsnit, jo mere dæmper du det samlede kredsløb.
Hvis du vil være helt sikker på, at dit signal bliver rent og stabilt ved 1,5 Ω, så fortæl mig gerne:
* Hvilken op-amp du planlægger at bruge (om den er forsynet med enkeltforsyning som +5V/GND eller symmetrisk +/-)
* Om du kobler op-ampens udgang direkte på optokobleren, eller om der sidder en komparator/Schmitt-trigger imellem
Så kan jeg hjælpe med at tjekke forstærkningen og sikre, at støj fra motorer ikke giver falske start-bits på din UART.

## Hvad med LM393 eller LM339?

Ja, både LM393 (dobbelt) og LM339 (quad) er rigtig gode og gennemprøvede valg til formålet – faktisk bruges LM393 i mange populære DIY RailCom-detektorer (bl.a. OpenDCC og Arcomora).
Fordi både LM393 og LM339 er komparatorer (og ikke lineære op-amps), fungerer de perfekt til at omsætte de små 15–45 mV RailCom-pulser over din 1,5 Ω modstand direkte til et skarpt digitalt signal ind i din optokobler.
Her er de tre vigtigste ting, du skal tage højde for, når du bruger LM393 eller LM339:

### 1. Indgangene kan måle helt ned til 0 V (GND)

* Både LM393 og LM339 har en common-mode input range, der går helt ned til negativ forsyning (GND).
* Det betyder, at hvis du lægger den ene side af din 1,5 Ω modstand (f.eks. skinne-siden eller K-siden) til komparatorens GND, kan indgangene sagtens måle spændinger på blot 10–45 mV lige over GND uden problemer. (Bemærk dog, at den modsatte grænse ligger ca. 1,5–2 V under Vcc, så ved 5 V forsyning skal indgangsspændingen holdes under ca. 3 V – hvilket dine antiparallelle beskyttelsesdioder over 1,5 Ω modstanden automatisk sørger for!).

### 2. Udgangen er "Open Collector" (kræver pull-up eller aktiv lav styring)

* Modsat en almindelig op-amp kan LM393 og LM339 kun trække sin udgang ned mod GND – den kan ikke levere strøm ud af udgangen selv.
* Til optokobleren er det faktisk en kæmpe fordel: Du kan forbinde optokoblerens LED-katode (ben 3 på en 6N137) direkte til udgangen på LM393/LM339, og forbinde LED-anoden (ben 2) via en formodstand (f.eks. 330 Ω ved 5 V) til +5 V. Når komparatoren ser en RailCom-puls, trækker den udgangen lav og tænder optokoblerens LED lynhurtigt og rent.

### 3. Husk en lille reference-tærskel og hysterese (mod støj)

* Input offset: Både LM393 og LM339 har en indbygget offset-spænding på typisk 2 mV (maks. 5 mV). Hvis du sætter de to indgange direkte over 1,5 Ω modstanden uden en lille forskydning, vil støj og offset få udgangen til at blafre vildt.
* Sådan gør du: Lav en simpel spændingsdeler fra +5 V ned mod GND (f.eks. 47 kΩ til +5 V og 100 Ω til GND), så du løfter reference-indgangen med ca. 10–12 mV. Så skal RailCom-strømmen være mindst ca. 7–8 mA (over 1,5 Ω), før komparatoren reagerer – det sorterer al baggrundsstøj fra, men fanger selv svage dekodere.
* Tilføj en smule hysterese: Sæt en modstand på f.eks. 100 kΩ – 220 kΩ mellem udgangen og den ikke-inverterende indgang (+), samt en pull-up modstand (f.eks. 2,2 kΩ – 4,7 kΩ) fra udgangen til +5 V. Det giver 1–2 mV hysterese, så du ikke får dobbelt-triggere på flankerne ved 250 kbaud.

### Hvilken af de to bør du vælge?

* LM393 (8 ben, 2 komparatorer) er oplagt, hvis du bygger et kompakt modul til 1 eller 2 blokafsnit.
* LM339 (14 ben, 4 komparatorer) er genial, hvis du bygger et 4-kanals blokmodul – bemærk dog, at benforbindelserne på LM339 er helt anderledes end på standard quad op-amps (som f.eks. LM324 eller TL074), så tjek databladet nøje inden udlægning!
* Hastighed: Begge har en responstid på ca. 0,3–1,3 µs (afhængig af overdrive). Da 1 bit i RailCom varer 4 µs, er de hurtige nok til 250 kbaud, så længe du ikke bruger alt for store pull-up modstande (hold pull-up på 1–2,2 kΩ eller træk optokoblerens LED direkte mod +5 V med ca. 10 mA LED-strøm for maksimal hastighed).
Vil du have mig til at skitsere de præcise modstandsværdier omkring LM393/LM339 og din optokobler?

#### Fortæl mig gerne:

* Hvilken optokobler du bruger (f.eks. 6N137)
* Om du forsyner komparatoren med 5 V eller 3,3 V
Så kan jeg regne de nøjagtige modstande ud til spændingsdeler, hysterese og LED-strøm.

## Hvis jeg vil hente sporbesat information over den samme 1,5R modstand hvordan skal det så forbindes?

Det kan du sagtens – og fordi du allerede bruger en LM393 (2 komparatorer) eller LM339 (4 komparatorer), kan du lade den ene komparator læse det hurtige RailCom-signal og den anden komparator læse sporbesat-signalet over den præcis samme 1,5 Ω modstand.

Det vigtigste at forstå er, at mens RailCom foregår under cutout (når DCC-spændingen er 0 V, og dekoderen sender en kortvarig strømpuls), så foregår sporbesat-målingen under den almindelige DCC-kørestrøm (f.eks. fra et lokomotiv, en vogn med belysning eller en modstandsaksel på 10–15 kΩ).

Her er hvordan du forbinder de to funktioner parallelt over den samme 1,5 Ω shunt-modstand:

### 1. Samme 1,5 Ω shunt og beskyttelse i bunden

* Din 1,5 Ω modstand sidder i serie med den ene skinneledning (typisk J-ledningen) ud til det isolerede blokafsnit.
* Parallelt hen over 1,5 Ω modstanden sidder de to antiparallelle dioder (f.eks. 1N4004 eller 1N5401), som begrænser spændingen til maks. ca. ±0,7 V ved høj togstrøm.

### 2. Komparator 1: RailCom (Hurtig og ufiltreret)

* Denne kobles næsten direkte på 1,5 Ω modstanden (kun gennem en lille beskyttelsesmodstand på f.eks. 1 kΩ til komparatorens indgang).
* Her må der ikke sidde en kondensator, da de 250 kbaud (4 µs pr. bit) så ville blive udglattet.
* Udgangen går videre til din hurtige optokobler (6N137), og din mikrocontroller ignorerer blot signalet herfra, når der ikke er RailCom-cutout (eller bruger det til at detektere selve cutout-vinduet).

### 3. Komparator 2: Sporbesat (Filtreret og meget følsom)

For at opdage en vogn med en modstandsaksel (typisk 10 kΩ – 15 kΩ), løber der kun omkring 1–1,5 mA ved 15 V DCC-spænding. Over 1,5 Ω giver det kun et spændingsfald på 1,5–2,2 mV (og endda som et vekselstrøms-/firkantsignal i takt med DCC-frekvensen).
For at fange det stabilt uden flimmer skal du forbinde komparator 2 sådan:

1. Ensret og glat signalet (RC-led) før komparatoren:
   * Da DCC er vekselspænding (ca. 7–8 kHz), skal du sætte en lille signaldiode (f.eks. en Schottky-diode som BAT85 eller 1N5819, fordi den kun har 0,2 V spændingsfald – eller en aktiv ensretter) eller en spændingsdeler med forspænding, så komparatoren kun ser den positive halvperiode.
   * Endnu bedre metode til 1,5 Ω shunt: Læg et lille RC-lavpasfilter (f.eks. 10 kΩ i serie og 100 nF – 1 µF til GND) på indgangen til komparator 2. Det fjerner de hurtige DCC-flanker og mikro-afbrydelser fra snavsede hjul, så sporbesat-meldingen ikke "hakker", når et tog kører over skinnerne.
2. Vælg en billig standard-optokobler til sporbesat:
   * Hvor RailCom kræver en dyr højhastigheds-optokobler (6N137), er sporbesat et langsomt signal. Her kan du bruge en helt almindelig og billig PC817 eller LTV-817 (eller en 4-kanals LTV-847).
   * Komparator 2's udgang (Open Collector) kobles på samme måde til optokoblerens LED-katode med en 1 kΩ formodstand til +5 V.

### Et vigtigt praktisk tip til 1,5 Ω og modstandsaksler

* Hvis du kun skal måle lokomotiver og oplyste vogne (som trækker 15–500 mA = 22–750 mV over 1,5 Ω), er LM393/LM339 rigeligt følsom direkte over 1,5 Ω modstanden (med en tærskel på ca. 8–10 mV).
* Hvis du også vil kunne se godsvogne med 15 kΩ modstandsaksler (kun ca. 1 mA = 1,5 mV over 1,5 Ω), ligger 1,5 mV lige på grænsen af LM393/LM339's egen indbyggede offset-fejl (som kan være op til 2–5 mV).
  * Løsningen hvis du bruger modstandsaksler: Sæt en simpel op-amp (f.eks. en halv LM358 eller MCP6002) ind som forforstærker (x20 eller x50) før sporbesat-komparatoren, eller brug en komparator med meget lav offset (som f.eks. LMV393 / TLV3702). Så løfter du de 1,5 mV op til 30–75 mV, og så reagerer den klippestabilt på selv en enkelt modstandsaksel!
Skal dit modul også kunne fange vogne med modstandsaksler (ca. 1 mA), eller er det kun lokomotiver og vogne med lys (over 10 mA)?
Hvis du også fortæller:
* Hvilken mikrocontroller/bus der modtager signalerne på den anden side af optokoblerne
Så kan jeg tegne den præcise kobling med modstande og kondensatorer mellem de to komparatorer.

### Modstande på akslerne er 2K ohm

Med 2 kΩ modstande på akslerne behøver du ingen ekstra forforstærker – en LM393 eller LM339 kan måle det direkte over din 1,5 Ω modstand med stor sikkerhed.

Ved en typisk DCC-spænding på ca. 15–16 V giver én enkelt aksel med 2 kΩ nemlig:

$$\frac{15\text{ V}}{2000\text{ }\Omega} = 7,5\text{ mA}$$

Over din 1,5 Ω modstand giver de 7,5 mA et spændingsfald på ca. 11,25 mV (og ved 18 V spor-spænding hele 13,5 mV). Det ligger et godt stykke over LM393/LM339's interne offset-spænding (maks. 5 mV), så det giver et klippefast signal! (Husk blot, at 2 kΩ ved 16 V afsætter ca. 0,13 W varme i akslen, så 0,25 W SMD-modstande på hjulsættene holder fint til det).

### Sådan kobler du begge dele på 1,5 Ω modstanden

Her er den præcise opbygning til én kanal med en LM393 (eller en halv LM339), hvor GND på komparatoren er forbundet til booster-siden (indgangen) af 1,5 Ω modstanden, og "Sense" måles på skinne-siden af 1,5 Ω modstanden:

1. Shunt og beskyttelse (fælles for begge):
   * 1,5 Ω (min. 1–2 W) i serie med J-ledningen ud til sporet.
   * 2 stk. 1N4004 (antiparallelt) direkte hen over 1,5 Ω modstanden.
2. Fælles reference-spænding (ca. 6–7 mV):
   * Lav en simpel spændingsdeler fra +5 V til GND med f.eks. 68 kΩ (til +5 V) og 100 Ω (til GND) + en lille 100 nF afkoblingskondensator parallelt over 100 Ω modstanden.
   * Det giver en stabil tærskel på 7,3 mV (svarende til ca. 4,9 mA strømforbrug) – den kan du føre til begge komparatorers reference-indgang (- indgangen).
3. Komparator A – RailCom (Hurtig):
   * + indgang: Forbindes til skinne-siden af 1,5 Ω modstanden gennem en 1 kΩ beskyttelsesmodstand (ingen kondensator her!).
   * Udgang: Til katoden (ben 3) på din 6N137 optokobler (med 330 Ω fra anode/ben 2 til +5 V).
4. Komparator B – Sporbesat (Filtreret mod flimmer):
   * + indgang: Forbindes til skinne-siden af 1,5 Ω modstanden gennem et RC-led: 10 kΩ i serie og 100 nF (eller 220 nF) ned til GND.
   * Hvorfor det virker så godt: Kondensatoren oplades i den halvperiode, hvor strømmen løber den rigtige vej gennem 1,5 Ω modstanden, og holder spændingen oppe over 7,3 mV i den modsatte halvperiode (samt under det korte RailCom-cutout og ved kortvarigt snavs på skinnerne). Dermed får du en helt rolig, flimmerfri sporbesat-melding uden at miste følsomhed.
   * Udgang: Til katoden på en standard optokobler (f.eks. PC817 / LTV-817) med 1 kΩ fra anode til +5 V.

## Hvis jeg kun bruger 2 dioder i antiparalel i stedet for 4 dioder over de 1,5 R, hvad vil det ændre?

Med 2 dioder i antiparallel i stedet for 4 (altså 1 diode i hver retning i stedet for 2 i serie i hver retning) begrænses spændingsfaldet over din 1,5 Ω modstand til ca. ±0,7 V i stedet for ±1,4 V – hvilket faktisk kun er en fordel for både dig og dine tog.
Der er ingen grund til at bruge 4 dioder (to i serie i hver retning), når du allerede måler med en følsom komparator som LM393/LM339. Her er præcis hvad forskellen gør i praksis:

### 1. Halvt så stort spændingstab til togene (0,7 V mod 1,4 V)

* Ved 2 dioder (1+1 antiparallel): Dioden åbner ved ca. 0,7 V (svarende til en togstrøm på ca. $0,7\text{ V} / 1,5\text{ }\Omega \approx 470\text{ mA}$. Kører du med flere lokomotiver eller lange oplyste tog i blokken, taber toget kun 0,7 V i stedet for 1,4 V – præcis det samme som i en standard Lenz LB101 sporbesatmelder.
* Ved 4 dioder (2+2 i serie antiparallel): Man brugte typisk 4 dioder i gamle dage, hvor man ikke havde en komparator, men drev optokoblerens LED direkte ud fra spændingsfaldet over dioderne (fordi en optokobler-LED kræver ca. 1,2–1,4 V for at lyse). Når du bruger en LM393/LM339, har du slet ikke brug for 1,4 V – dine 7,3 mV tærskel er rigeligt.

### 2. Bedre beskyttelse og mindre varme i 1,5 Ω modstanden

* Mindre varme i modstanden: Ved 0,7 V begrænsning afsætter din 1,5 Ω modstand maksimalt $P = \frac{0,7^2}{1,5} = \mathbf{0,33\text{ W}}$
 (selv ved fuld kortslutning på skinnerne, hvor dioden tager resten af strømmen). Hvis du brugte 4 dioder (1,4 V), ville modstanden afsætte fire gange så meget varme: $\frac{1,4^2}{1,5} = \mathbf{1,3\text{ W}}$.
* Sikrere for LM393/LM339: LM393/LM339 må maksimalt få -0,3 V negativ spænding på sine indgange i forhold til sin egen GND. Med én diode i modsat retning begrænses den negative spids til ca. -0,7 V, og sammen med din 1 kΩ (RailCom) og 10 kΩ (sporbesat) seriemodstand ind til benene på LM393/LM339 begrænses strømmen ind i IC'ens interne beskyttelsesdioder til under 0,5 mA – hvilket er 100 % ufarligt for chippen. (Ved 4 dioder ville spidsen være -1,4 V, hvilket belaster indgangen dobbelt så meget).

### 3. Ingen påvirkning af RailCom eller 2 kΩ modstandsaksler

* Både dit RailCom-signal (ca. 35–45 mV) og din 2 kΩ modstandsaksel (ca. 11–13 mV) ligger langt under 0,7 V. Dioderne er derfor fuldstændig lukkede og "usynlige" ved disse små signaler, uanset om du bruger 2 eller 4 dioder.
* Husk blot strømstyrken på dioderne: Vælg ensretterdioder på mindst 3 A (f.eks. 1N5401 eller 1N5404), så de kan holde til den fulde kortslutningsstrøm fra din Lenz-booster, indtil boosteren slår fra! (En lille 1 A diode som 1N4004 kan brænde over ved en kortslutning fra en 3–5 A booster).

Det er en rigtig god forenkling – 2 stk. 1N5401 (3 A) er både billigere, køligere og skåner din LM393/LM339 bedre end 4 dioder.

Hvis du mangler de sidste brikker til printudlægget, kan vi kigge på:

* Hvordan du laver den flydende 5 V strømforsyning fra boosterens J/K-ledning til LM393 og optokoblerneEn komplet stykliste / pinout-oversigt for en 1- eller 2-kanals blokdetektor
AI-svar kan indeholde fejl. Få flere oplysninger

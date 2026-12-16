# Lenz Digital Plus-anlæg med flere boostere

## Jeg har flere lenz booster, og flere sporafsnit, hvordan er den bedste måde at forbinde lenz kontroler , booster og sporafsnit

Den bedste måde at forbinde et Lenz Digital Plus-anlæg med flere boostere er at bruge en stjerneforbindelse til strømforsyning, en seriel kæde til styresignalet (CDE-bussen) og fuldstændig dobbeltpolet isolering mellem hvert sporafsnit.

Her er den præcise opsætning, så du undgår kortslutninger, spændingstab og ustabil drift:

### 1. Inddel banen i isolerede sporafsnit (Gaps)

Hver booster (og din centralenhed, hvis den har indbygget booster, som f.eks. LZV100 eller LZV200) skal forsyne sit eget afgrænsede område.

* Dobbeltpolet isolering: Du skal isolere begge skinner (både J og K) mellem to forskellige booster-afsnit ved hjælp af isoleringslasker eller ved at skære et lille gab i skinnerne.
* Vendeløjfer (Reverse Loops): Hvis et booster-afsnit indeholder en vendeløjfe, skal denne stadig håndteres af et separat vendeløjfemodul (f.eks. Lenz LK200) inden for samme booster-område.

### 2. Forbind styresignalet (C, D, E-bussen)

Styresignalet fra centralenheden fortæller boosterne, hvilke DCC-pakker de skal sende ud i sporet.

* Forbind terminalerne C, D og E fra din centralenhed (LZV100/LZV200) til terminalerne C, D og E på den første booster (f.eks. LV102 eller LV103).
* Før derefter tre ledninger videre fra C, D og E på den første booster til den næste booster i rækken (daisy-chain).
* Vigtigt: Hold C, D og E-ledningerne helt adskilt fra de tykke strømkabler (J og K) for at undgå elektrisk støj på datasignalet.

### 3. Tilslut strømforsyning (Transformere)

For at undgå jordsløjfer og farlige krydsstrømme, når et tog krydser overgangen mellem to afsnit, skal du følge denne regel:

* Én dedikeret transformer per booster: Hver eneste booster og din centralenhed skal have sin egen separate transformer (f.eks. Lenz TR150 eller tilsvarende). Du må aldrig dele én stor transformer mellem to boostere.
* Forbind U og V fra transformeren til U og V på den tilhørende booster.

### 4. Forbind boosterne til sporet (J og K) og tjek fase

Når du forbinder J og K fra hver booster til sit respektive sporafsnit, er polariteten (fasen) helt afgørende.
* Ens fase overalt: Sørg for, at J altid går til den samme skinne (f.eks. den yderste/nordlige) og K til den anden skinne (den inderste/sydlige) i alle afsnit.
* Test med en polsøger eller et voltmeter: Tænd for anlægget, og mål vekselspændingen (AC) hen over isoleringsgabet mellem to afsnit (fra J i afsnit 1 til J i afsnit 2).
  * Hvis måleren viser 0 Volt (eller tæt på 0V), er fasen rigtig.
  * Hvis måleren viser ca. 28-32 Volt, er fasen vendt forkert. Byt rundt på J- og K-ledningerne på den ene booster.

### 5. Brug ringledninger (Bus-ledninger)

Træk ikke strømmen langt gennem selve skinnerne, da skinnesamlinger giver spændingstab.
* Træk to kraftige ledninger (minimum 1,5 mm² eller 2,5 mm²) under hele hvert sporafsnit fra boosterens J- og K-udgang.
* Lod tyndere tilslutningsledninger (ca. 0,5 mm²) fra disse hovedledninger og op til skinnerne for hver 1,5 til 2 meter.

### Oversigt over forbindelser

|Forbindelse|Terminalnavne|Hvordan det kobles|
|:---|:---|:---|
|Strøm ind|U, V|1 separat transformer til hver booster/central.|
|Styresignal|C, D, E|Kobles sammen i serie fra centralen til alle boostere.|
|Sporstrøm ud|J, K|Går kun til boosterens eget isolerede sporafsnit.|
|XpressNet (Håndkontrol)|L, M, A, B|Tilsluttes kun centralenheden (ikke til boosterne).|

Hvis du vil have hjælp til at tegne eller planlægge den præcise ledningsføring, kan du oplyse:

* Hvilke præcise Lenz-modeller du har (f.eks. LZV100, LZV200, LV102, LV103)
* Om du bruger tilbagemelding (f.eks. RS-bus til computerstyring)
* Eventuelle vendeløjfer eller krydsspor på anlægget

Du er også velkommen til at dele et billede eller en skitse af din sporplan, så kan jeg markere præcis, hvor isoleringerne bør placeres.

AI-svar kan indeholde fejl. Få flere oplysninger

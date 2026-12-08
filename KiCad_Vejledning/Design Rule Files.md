# Design Rule Files

En .kicad_dru-fil er en tekstbaseret fil med brugerdefinerede designregler (Design Rule Files) i printkort-programmet KiCad. Den styrer avancerede regler for Design Rule Check (DRC), så dit layout overholder krav fra f.eks. din printkortproducent eller særlige elektriske krav.

## Hvad bruges den til?

* **Afstandskrav (clearance)**: Sætter specifikke afstande mellem baner, puder, huller eller zoner – f.eks. ekstra afstand ved højspænding eller lag-specifikke krav.
* **Producentkrav**: Tilpasser regler til en bestemt fabrik (som f.eks. minimumsbanebredde eller afstande), så designet ikke fejler i produktionen.
* **Målrettede regler**: Gør det muligt at skrive betingelser for bestemte nets, fodaftryk eller zoner, som går ud over de almindelige standardindstillinger i projektet.

## Eksempler på brug

* Du henter eller skriver en .kicad_dru-fil til et specifikt printkortprojekt og lader KiCads DRC-kontrol tjekke, om layoutet overholder reglerne, før du sender filer til produktion.
* Du kan genbruge en .kicad_dru-fil på tværs af projekter, der skal produceres under de samme krav.
* Du finder eksempler på regler og syntaks i [KiCad-forummet](https://forum.kicad.info/t/kicad-design-rule-kicad-dru-examples-and-documentation-your-questions/25091) eller færdige regelsæt som [kicad-druid på GitHub](https://github.com/Cimos/kicad-druid). 
* Youtube video: [#11 How To Use DRC In KiCad 7.0 | #PCBCupid](https://www.youtube.com/watch?v=inAkpoFvr0U)

## KiCad version 10.0.8

I KiCad 10.0.8 har du den store fordel, at du ikke længere behøver at skrive **.kicad_dru**-filer i hånden. KiCad 10 introducerede en grafisk DRC-regeleditor, der automatisk opretter og opdaterer filen for dig i baggrunden.

### Sådan arbejder du med .kicad_dru i KiCad 10.0.8

* **Opret regler grafisk**: Åbn PCB-editoren, og gå til **Tools > DRC Rule Editor** (eller via **File > Board Setup > Design Rules > Custom Rules**). Her vælger du den regeltype, du vil tilpasse (f.eks. clearance eller banebredde), angiver værdien og vælger, hvilket net, lag eller område den skal gælde for.
* **Automatisk lagring**: Så snart du gemmer din første brugerdefinerede regel, opretter KiCad automatisk en ***.kicad_dru***-fil i din projektmappe med samme navn som dit projekt.
* **Redigering af tekst**: Hvis du foretrækker at kopiere regler ind eller redigere dem som ren tekst, er den grafiske editor 100 % kompatibel med det tekstbaserede format – ændringer det ene sted slår igennem det andet sted.
* **Genbrug og backup**: Fordi filen ligger separat fra dit .kicad_pcb-kort, kan du nemt kopiere .kicad_dru-filen over i nye projekter eller lægge den i Git. Husk at tage den med, hvis du tager manuel backup af dine projektfiler.

Du kan læse mere om syntaksen og mulighederne i [KiCad 10.0 PCB Editor-dokumentationen](https://docs.kicad.org/10.0/en/pcbnew/pcbnew.html).

## Her er tre typiske konkrete regleksempler, som du både kan sætte op via Tools > DRC Rule Editor eller kopiere direkte ind i din .kicad_dru-fil i KiCad 10.0.8.

### 1. Ekstra afstand omkring 230V / højspænding

Hvis du har et net med netspænding (f.eks. døbt HV_LIVE), som skal have mindst 3 mm afstand til alt andet på kortet:

```lisp
(version 1)

(rule "230V_clearance"
    (constraint clearance (min 3.0mm))
    (condition "A.NetName == 'HV_LIVE'")
)
```

### 2. Tyndere baner under et fint-pitchet IC (f.eks. BGA eller QFN)

Hvis dit standardkrav er 0,2 mm banebredde, men du vil tillade 0,1 mm baner inde i et specifikt rule area (en tegnet zone sat som Rule Area med navnet BGA_ZONE):

```lisp
(version 1)

(rule "BGA_fine_track"
    (constraint track_width (min 0.1mm))
    (condition "A.insideArea('BGA_ZONE')")
)
```

### 3. Minimum afstand fra kobber til printkant (Board Edge)

Mange producenter (som JLCPCB og PCBWay) kræver, at kobberbaner og kobberfyld (zones) holder mindst 0,3 mm afstand til printets yderkant (Edge.Cuts):

```lisp
(version 1)

(rule "Edge_clearance"
    (constraint edge_clearance (min 0.3mm))
)
```

### Sådan tester du dem

1. Indsæt en af reglerne i File > Board Setup > Design Rules > Custom Rules (eller opret den i den grafiske editor).
2. Klik Check Rule Syntax for at sikre, at der ikke er tastefejl.
3. Kør Inspect > Design Rules Checker (DRC) for at se eventuelle overtrædelser markeret direkte på dit printkort.

## AISLER stiller officielle KiCad-skabeloner og designregler til rådighed, så dit layout overholder deres produktionskrav fra start.

### 1. Hent AISLERs officielle KiCad-skabeloner

I stedet for selv at bygge en .kicad_dru-fil helt fra bunden kan du hente AISLERs færdige KiCad-skabeloner direkte fra deres [AISLER Support GitHub-repository](https://github.com/AislerHQ/aisler-support) (de blev opdateret i starten af 2026).

* Skabelonerne indeholder forudindstillede stackups og designregler til både 2-, 4-, 6- og 8-lags printkort.
* Du kan også installere deres plugin **AISLER Push for KiCad** via KiCads ***Plugin and Content Manager*** for at uploade og bestille direkte fra PCB-editoren.

### 2. AISLERs nøgletal til dine designregler (35 µm kobber)

Hvis du vil tjekke dine eksisterende regler eller oprette dem i KiCad 10.0.8 under File > Board Setup > Design Rules, skelner AISLERs PCB Design Rules mellem standard (HASL) og finere print (ENIG):

|Regel / Parameter|Standard (HASL)|Kompleks / Fin (ENIG)|
|:---|:---|:---|
|Min. banebredde (Track width)|0,200 mm|0,125 mm (0,100 mm ved 6+ lag)|
|Min. baneafstand (Clearance)|0,150 mm|0,125 mm (0,100 mm ved 6+ lag)|
|Min. borehul (Min. drill)|≥ 0,30 mm|≥ 0,25 mm|
Afstand mellem huller (Drill spacing)|0,300 mm|0,300 mm|
Min. silkscreen-linjebredde|0,150 mm|0,150 mm|
Min. silkscreen-tekst|0,800 mm høj|0,800 mm høj|

(Bemærk: Vælger du 70 µm tykt kobber, kræves 0,225 mm bane/afstand ved HASL og 0,175 mm ved ENIG).

### 3. Eksempel på en AISLER-specifik .kicad_dru-regel

AISLER understøtter ikke silkscreen oven på loddepuder (pads) og kræver mindst 0,125 mm afstand mellem silkscreen og pads. Det kan du sikre automatisk i KiCad 10.0.8 ved at tilføje denne regel i Tools > DRC Rule Editor (eller som ren tekst i din .kicad_dru-fil):

```lisp
(version 1)

(rule "AISLER_silkscreen_clearance"
    (constraint silk_clearance (min 0.125mm))
)
```

## AISLER Service and Capabilities

* [PCB Design Rules](https://community.aisler.net/t/pcb-design-rules/41)
  * [Component Orientation and Polarity Rules for Assembly](https://community.aisler.net/t/component-orientation-and-polarity-rules-for-assembly/45)
  * [Plated and Non-Plated Holes](https://community.aisler.net/t/plated-and-non-plated-holes/50)
  * [Plated and Non-Plated Slots](https://community.aisler.net/t/plated-and-non-plated-slots/46)
* PCB Layer
  * [2 Layer 1.6mm 35µm](https://community.aisler.net/t/2-layer-1-6mm-35-m/5571)
  * [4 Layers 1.6mm 35µm Stackup](https://community.aisler.net/t/4-layers-1-6mm-35-m-stackup/5457)
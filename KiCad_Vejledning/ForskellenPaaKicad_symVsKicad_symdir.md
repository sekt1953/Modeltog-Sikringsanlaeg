# Forskellen på .kicad_sym vs .kicad_symdir

I KiCad 10.0 handler forskellen på .kicad_sym og .kicad_symdir om, hvorvidt et symbolbibliotek er gemt som én samlet fil ("packed") eller som en mappe med separate filer for hvert symbol ("unpacked").

Det nye ***.kicad_symdir***-format blev introduceret i KiCad 10 for at få symbolbiblioteker til at fungere på præcis samme måde som footprint-biblioteker ***(.pretty-mapper med .kicad_mod-filer).***

## Overblik over forskellene

|Egenskab|.kicad_sym (Fil)|.kicad_symdir (Mappe)|
|:---|:---|:---|
|Type|En enkelt fil ("packed library")|En mappe ("unpacked library")|
|Indhold|Indeholder typisk mange symboler i samme tekstfil (eller ét enkelt symbol, hvis filen ligger inde i en .kicad_symdir-mappe)|Indeholder individuelle .kicad_sym-filer – én fil pr. symbol
|Parallel til PCB|Svarer til ældre monolithiske bibliotekstyper|Svarer til .pretty-mapper for footprints|
|Versionsstyring (Git)|Kan give merge conflicts, hvis to personer retter forskellige symboler i samme fil|Meget nemmere i Git, da ændringer i ét symbol kun berører én lille fil|
|Filhåndtering|Kræver Symbol Editor til at flytte/kopiere symboler mellem biblioteker|Symboler kan kopieres, omdøbes og slettes direkte i stifinderen/terminalen|

### Kort fortalt

* .kicad_sym er selve symbolfilen. Bruger du den alene som et bibliotek, ligger alle bibliotekets komponenter samlet i denne ene fil.
* .kicad_symdir er en mappe, der fungerer som biblioteket. Inde i mappen ligger hvert enkelt symbol som sin egen lille .kicad_sym-fil. (Bemærk: Endelsen .kicad_symdir er en anbefalet konvention i KiCad 10.0 dokumentationen, men KiCad kan i princippet bruge ethvert mappenavn, så længe det tilføjes som et bibliotek i sym-lib-table).

### Hvornår skal du vælge hvad?

Til nye projekter – især hvis du arbejder i teams eller bruger Git – er .kicad_symdir det bedste valg, fordi det gør samarbejde, backup og filhåndtering langt mere overskueligt. .kicad_sym som samlet fil bruges primært til bagudkompatibilitet eller deling af et enkelt, færdigpakket bibliotek.

Hvis du vil have hjælp til at sætte det op, kan du fortælle mig:

* Om du vil konvertere eksisterende .kicad_sym-biblioteker til det nye mappeformat
* Om du bruger versionsstyring (f.eks. Git) i dit workflow

Så kan jeg guide dig gennem den bedste opsætning i KiCad 10.

## I pretty mappen skal filer ende på .kicad_mod, hvad skal .kcad_symdir filer ende med

Inde i en .kicad_symdir-mappe skal filerne ende på .kicad_sym – med én enkelt fil pr. symbol.

Her er den direkte sammenligning med footprint-strukturen:

* Footprints: MitBibliotek.pretty/ ➔ indeholder KomponentA.kicad_mod, KomponentB.kicad_mod
* Symboler: MitBibliotek.kicad_symdir/ ➔ indeholder KomponentA.kicad_sym, KomponentB.kicad_sym
Vigtige detaljer:
* Én komponent pr. fil: Hver .kicad_sym-fil inde i mappen må kun indeholde ét enkelt symbol.
* Filnavnet styrer: KiCad bruger selve filnavnet (uden .kicad_sym) som symbolets navn i biblioteket.

Skal jeg vise dig, hvordan du nemt konverterer et eksisterende bibliotek til det nye .kicad_symdir-format direkte i KiCad 10, eller hvordan du tilføjer mappen i Symbol Libraries?

## ja tak

Den hurtigste måde at opdele og tilføje et eksisterende bibliotek i KiCad 10 er via kommandolinjen (kicad-cli) efterfulgt af en simpel tilføjelse i Symbol Libraries.

### Trin 1: Konverter .kicad_sym til .kicad_symdir

I KiCad 10 kan kicad-cli automatisk splitte en samlet .kicad_sym-fil op i individuelle filer i en mappe.

Åbn din terminal (eller kommandoprompt i Windows), naviger til mappen med dit bibliotek, og kør følgende kommando:

```bash
kicad-cli sym upgrade --force MitBibliotek.kicad_sym MitNyeBibliotek.kicad_symdir/
```

* Husk skråstregen (/) til sidst: Den afsluttende skråstreg i MitNyeBibliotek.kicad_symdir/ fortæller KiCad, at outputtet skal gemmes som en mappe med én fil pr. symbol i stedet for én samlet fil.
* Bemærk om GUI: Selve Symbol Editoren i KiCad 10 har endnu ikke en "Gem som mappe"-knap, så kommandolinjen er den officielle metode til at konvertere eksisterende biblioteker på én gang. (Skal du blot oprette et helt nyt bibliotek fra bunden, kan du oprette en tom mappe med endelsen .kicad_symdir direkte i din stifinder).

### Trin 2: Tilføj mappen i KiCad 10

Når mappen er oprettet, skal du fortælle KiCad, at den findes:

1. Åbn KiCad 10 og gå til Preferences -> Manage Symbol Libraries... (kan også åbnes fra Schematic Editor eller Symbol Editor).
2. Vælg fanen Global Libraries (hvis biblioteket skal bruges i alle projekter) eller Project Specific Libraries (hvis det kun er til ét projekt).
3. Klik på mappe-ikonet (Browse Libraries) nederst.
4. Marker din .kicad_symdir-mappe og klik på Vælg mappe / OK.
5. Giv biblioteket et ønsket Nickname (navnet du ser i KiCad) og klik OK.

Fremover, når du opretter eller gemmer nye symboler i dette bibliotek inde fra Symbol Editor, opretter KiCad automatisk en ny .kicad_sym-fil inde i mappen.

Hvis du vil have hjælp videre, så sig til om du:

* Bruger Windows, Mac eller Linux (hvis du har brug for hjælp til at finde kicad-cli)
* Har flere biblioteker, som du vil konvertere på én gang med et lille script

## Jeg bruger linux, jeg har en frisk installation af 10.0.8

På Linux ligger kicad-cli direkte i din PATH ved en standardinstallation, så du kan køre kommandoen direkte i terminalen uden at angive den fulde sti.

### Tjek og kør på Linux

#### 1. Tjek din version (og at værktøjet er klar):

```bash
kicad-cli --version
```
(Hvis du bruger Flatpak i stedet for systemets pakkehåndtering, skal du i stedet køre: flatpak run --command=kicad-cli org.kicad.KiCad ...)

#### 2. Konverter et bibliotek:

```bash
kicad-cli sym upgrade --force MitBibliotek.kicad_sym MitNyeBibliotek.kicad_symdir/
```

#### 3. Bonus – konverter en hel mappe med biblioteker på én gang:
Hvis du har mange gamle .kicad_sym-filer, du vil flytte over, kan du køre dette one-liner bash-loop i mappen med dine filer:
```bash
for f in *.kicad_sym; do
  kicad-cli sym upgrade --force "$f" "${f%.kicad_sym}.kicad_symdir/"
done
```

Dette opretter automatisk en .kicad_symdir-mappe med samme navn for hver enkelt fil.

### Hvor ligger dine nye biblioteker bedst på Linux?

På en frisk Linux-installation opretter KiCad 10 automatisk brugerbiblioteksmapper under din hjemmemappe:
* Symboler: ~/Documents/KiCad/10.0/symbols/
* Footprints: ~/Documents/KiCad/10.0/footprints/
* 3D-modeller: ~/Documents/KiCad/10.0/3dmodels/

Hvis du lægger dine .kicad_symdir-mapper ind i ~/Documents/KiCad/10.0/symbols/, er de samlet det helt rigtige standardsted, og KiCad finder dem nemt, når du tilføjer dem under Manage Symbol Libraries.

Har du brug for hjælp til at:

* Sætte Git-versionsstyring op omkring dine nye biblioteksmapper
* Migrere indstillinger og biblioteker fra en ældre KiCad-version (f.eks. KiCad 8 eller 9) på Linux

Sig endelig til, så tager vi den derfra.

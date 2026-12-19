# KiCad 10 på ubuntu

## Hvordan er det best at oprette project specifuk lib

Den bedste metode i KiCad 10 på Ubuntu er at samle alle projektspecifikke filer i en undermappe i projektets rodmappe og bruge miljøvariablen ${KIPRJMOD}, så projektet forbliver 100 % transportabelt og virker med Git eller på andre computere.

### 1. Anbefalet mappestruktur

Opret en undermappe (f.eks. libs/ eller local_lib/) direkte inde i din projektmappe på Ubuntu:

```ascii
mit_projekt/
├── mit_projekt.kicad_pro
├── mit_projekt.kicad_sch
├── mit_projekt.kicad_pcb
├── sym-lib-table           (oprettes automatisk af KiCad)
├── fp-lib-table            (oprettes automatisk af KiCad)
└── libs/                   (din lokale biblioteksmappe)
    ├── projekt.kicad_sym   (symboler)
    ├── projekt.pretty/     (footprints - husk .pretty endelsen)
    └── 3dmodels/           (eventuelle .step / .wrl filer)
```

### 2. Opret symbol- og footprint-biblioteker via KiCad

Når du opretter bibliotekerne direkte i KiCad 10, sørger programmet selv for at bruge ${KIPRJMOD} i stierne:

* Symbolbibliotek. Åbn Symbol Editor, vælg File → New Library..., og vælg Add new library to project library table. Gem filen i din libs/-mappe (f.eks. som projekt.kicad_sym).
* Footprint-bibliotek. Åbn Footprint Editor, vælg File → New Library..., og vælg igen Add new library to project library table. Gem mappen i libs/ (f.eks. som projekt.pretty).
* Tjek stierne. Gå ind under Preferences → Manage Symbol Libraries... (og tilsvarende for footprints) under fanen Project Specific Libraries. Bekræft, at stien starter med ${KIPRJMOD}/libs/... i stedet for en fuld sti som /home/brugernavn/....

### 3. Gode vaner på Ubuntu og med 3D-modeller

* 3D-modeller. Når du knytter en 3D-model (.step) til et footprint i Footprint Properties → 3D Models, skal du skrive stien relativt med variablen: ${KIPRJMOD}/libs/3dmodels/komponent.step.
* Undgå versionsnumre i filnavne. Kald biblioteket noget generelt som projekt.kicad_sym fremfor projekt_v1.kicad_sym, så du slipper for at skulle opdatere bibliotekslinks ved fremtidige revisioner.
* Hentede komponenter (SnapEDA / Mouser / DigiKey). Undgå at tilføje enkeltstående downloadede .kicad_sym-filer som separate biblioteker. Åbn i stedet dit eget projektbibliotek i Symbol Editor og brug File → Import → Symbol... til at samle dem i én fil.

|Element|Filtype / Mappe|Anbefalet sti i KiCad 10|
|:---|:---|:---|
|Symboler|.kicad_sym (fil)|${KIPRJMOD}/libs/projekt.kicad_sym|
|Footprints|.pretty (mappe med .kicad_mod)|${KIPRJMOD}/libs/projekt.pretty|
|3D-modeller|.step eller .wrl (filer)|${KIPRJMOD}/libs/3dmodels/fil.step|

Bruger du Git til versionsstyring af dine projekter, eller har du allerede hentet komponenter ned fra f.eks. Mouser/SnapEDA, som skal flettes ind? Hvis du fortæller det, kan jeg give dig en hurtig guide til en passende .gitignore eller import-workflow.

## jeg vil gerne bruge symdir

For at bruge det nye .kicad_symdir-format (udpakket symbolbibliotek) i KiCad 10 på Ubuntu, skal du oprette mappen manuelt i filsystemet og derefter tilføje den i Manage Symbol Libraries.

Formatet fungerer på samme måde som .pretty-mapper til footprints, hvor hvert symbol ligger i sin egen separate .kicad_sym-fil i stedet for én samlet fil – hvilket er ideelt til Git på Linux, fordi du slipper for merge-konflikter. (KiCad 10's File → New Library dialog mangler dog en knap til at oprette .kicad_symdir-mapper direkte, så man opretter mappen udenom).

### 1. Opret mappestrukturen i dit projekt

Åbn din terminal i projektmappen på Ubuntu og opret en .kicad_symdir-mappe (f.eks. under en libs/-mappe):
```bash
mkdir -p libs/projekt.kicad_symdir
```

Din struktur i projektet vil nu se sådan ud:
Skjul kode

```ascii
mit_projekt/
├── mit_projekt.kicad_pro
├── sym-lib-table
├── fp-lib-table
└── libs/
    ├── projekt.kicad_symdir/   <-- Din nye symbol-mappe (indeholder individuelle .kicad_sym filer)
    ├── projekt.pretty/         <-- Din footprint-mappe (indeholder individuelle .kicad_mod filer)
    └── 3dmodels/
```

### 2. Tilføj .kicad_symdir-mappen i KiCad 10

1. Åbn KiCad og gå ind i Preferences → Manage Symbol Libraries....
2. Skift til fanen Project Specific Libraries.
3. Klik på Add existing library to table (mappe-ikonet nederst til venstre).
4. Find og vælg selve mappen libs/projekt.kicad_symdir.
5. KiCad genkender automatisk mappen som et symbolbibliotek og sætter stien til ${KIPRJMOD}/libs/projekt.kicad_symdir. Giv det et kort Nickname (f.eks. projekt) og tryk OK.

### 3. Sådan arbejder du med det bagefter

* Opret nye symboler. Når du nu går i Symbol Editor, vælger dit projekt-bibliotek i venstre side og trykker New Symbol (Ctrl+N), opretter KiCad automatisk en separat .kicad_sym-fil for præcis dét symbol inde i projekt.kicad_symdir/-mappen.
* Importér downloaded komponenter. Har du hentet en enkelt .kicad_sym-fil fra f.eks. Mouser eller SnapEDA, kan du bare smide filen direkte ned i libs/projekt.kicad_symdir/ via filhåndteringen eller terminalen på Ubuntu – så dukker symbolet automatisk op i KiCad.
* Konvertér et eksisterende bibliotek via terminalen. Har du allerede en samlet .kicad_sym-fil, som du vil pakke ud til det nye format, kan du bruge KiCad 10's indbyggede CLI-værktøj på Ubuntu:

```bash
kicad-cli sym upgrade --force gammelt_bib.kicad_sym -o libs/projekt.kicad_symdir/
```

|Egenskab|Pakket bibliotek (.kicad_sym)|Udpakket bibliotek (.kicad_symdir)|
|:---|:---|:---|
|Struktur|Én stor tekstfil med alle symboler|Én mappe med én fil pr. symbol|
|Oprettelse i KiCad 10|Direkte via File → New Library|Opret mappe i Ubuntu først, tilføj derefter|
|Git & Versionsstyring|Kan give merge-konflikter ved flere rettelser|Ideelt – hvert symbol har sin egen fil|
|Tilføjelse af 3. parts symbol|Skal importeres via Symbol Editor|Kopiér blot .kicad_sym-filen ind i mappen|

Har du allerede et eksisterende .kicad_sym-bibliotek, du vil have konverteret til .kicad_symdir, eller skal du også sætte et matchende .pretty-bibliotek op til footprints? Hvis du siger til, kan jeg give dig kommandoerne til begge dele.

## kan jeg have en standard lib mappe som jeg henter ned i hvert project

Ja, du kan oprette en fast standard-biblioteksmappe og inkludere den i hvert nyt projekt via et Git-submodule, en projekt-skabelon (Project Template) i KiCad 10, eller et simpelt symlink på Ubuntu.

Den bedste løsning afhænger af, om du vil have et aktivt link til ét centralt bibliotek (så rettelser slår igennem overalt), eller om hvert projekt skal fryse sin egen version.

### 1. Git Submodule (Bedst hvis du bruger Git)

Du lægger dit standardbibliotek i sit eget Git-repository (f.eks. kicad-std-lib) og trækker det ind i libs/ i hvert projekt.

* Sådan gør du: Kør git submodule add <url-til-dit-lib-repo> libs/std_lib inde i dit nye projekt.
* Fordele: Hvert projekt husker præcis hvilken version (commit) af biblioteket det blev bygget med, men du kan stadig opdatere til nyeste version med git submodule update --remote og pushe nye komponenter tilbage til dit hovedbibliotek.

### 2. KiCad Project Template (Bedst til hurtig opstart af nye projekter)

KiCad 10 har indbygget understøttelse af projekt-skabeloner. Du opretter et tomt "basis-projekt", som allerede indeholder din libs/-mappe, sym-lib-table og fp-lib-table sat op med ${KIPRJMOD}.

* Sådan gør du: Gem dit basis-projekt i Ubuntus bruger-skabelonmappe: ~/.local/share/kicad/10.0/template/mit_standard_projekt/ (inkl. en kort meta/info.html-fil).
* Fordele: Når du i KiCad vælger File → New Project from Template..., kloner KiCad automatisk hele mappestrukturen og dine biblioteker ind i det nye projekt. Rører du noget i det nye projekt, påvirker det ikke dine gamle projekter.

### 3. Symlink på Ubuntu (Hurtigst lokalt uden Git)

Du gemmer dit master-bibliotek ét fast sted på din Linux-maskine (f.eks. ~/kicad_master_lib/) og opretter et symbolsk link i hvert projekt.

* Sådan gør du: Kør ln -s ~/kicad_master_lib libs/std_lib i projektmappen.
* Fordele: KiCad ser det som en helt almindelig undermappe (${KIPRJMOD}/libs/std_lib). 

Tilføjer du et nyt footprint eller symbol i ét projekt, er det øjeblikkeligt tilgængeligt i alle andre projekter på din Ubuntu-maskine. (Ulempe: Det virker ikke direkte på tværs af forskellige computere uden at genskabe linket).

|Metode|Opdateringer på tværs af projekter|Transportabelt (Git / ny PC)|Opsætning|
|:---|:---|:---|:---|
|Git Submodule|Manuelt (du styrer hvornår hvert projekt opdateres)|Ja (fuldt selvforsynende)|Middel (kræver Git)|
|KiCad Template|Nej (hvert projekt får en uafhængig kopi)|Ja (alt kopieres med)|Nem (indbygget i KiCad)|
|Ubuntu Symlink|Øjeblikkeligt (alle projekter deler samme mappe)|Nej (kun lokalt på din Ubuntu-PC)|Meget nem (én terminal-kommando)|

Hvilken af de tre metoder passer bedst til dit workflow – Git Submodule, KiCad Template eller Symlink? Hvis du fortæller dit valg, kan jeg give dig de præcise trin og filstruktur til at sætte det op på Ubuntu med det samme.

## KiCad Template

Du opretter en KiCad 10 Project Template på Ubuntu ved at bygge et basisprojekt med din .kicad_symdir- og .pretty-struktur, tilføje en meta/info.html-fil og placere mappen i ~/.local/share/kicad/10.0/template/.

Når du bagefter opretter et nyt projekt via File → New Project from Template..., kloner og omdøber KiCad automatisk alle projektfilerne, mens dine ${KIPRJMOD}-biblioteker følger med uden at røre ved tidligere projekter.

### 1. Opret skabelonmappen og strukturen

Åbn en terminal på Ubuntu og opret selve skabelonmappen samt undermapperne til metadata og dine biblioteker (her kaldet std_projekt):

```bash
mkdir -p ~/.local/share/kicad/10.0/template/std_projekt/meta
mkdir -p ~/.local/share/kicad/10.0/template/std_projekt/libs/std.kicad_symdir
mkdir -p ~/.local/share/kicad/10.0/template/std_projekt/libs/std.pretty
mkdir -p ~/.local/share/kicad/10.0/template/std_projekt/libs/3dmodels
```

### 2. Opret den obligatoriske meta/info.html

KiCad viser kun en skabelon i menuen, hvis den har en meta/info.html-fil. Opret den direkte fra terminalen:

```bash
cat << 'EOF' > ~/.local/share/kicad/10.0/template/std_projekt/meta/info.html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<title>Standard KiCad 10 Projekt</title>
</head>
<body>
<h1>Standard Projekt med .kicad_symdir</h1>
<p>Indeholder lokal libs-mappe med udpakkede symboler (.kicad_symdir), footprints (.pretty) og 3D-modeller.</p>
</body>
</html>
EOF
```

***(Valgfrit: Du kan også lægge et icon.png på 64×64 pixels ind i meta/-mappen, hvis du vil have et brugerdefineret ikon i KiCad).***

### 3. Opret basisprojektet og tilknyt bibliotekerne

1. Åbn KiCad 10 og opret et nyt tomt projekt direkte inde i mappen:
   * **~/.local/share/kicad/10.0/template/std_projekt/** med præcis samme navn som mappen ***(std_projekt.kicad_pro)***.
   * **Vigtigt:** KiCad bruger filnavnet ***(std_projekt.*)*** til automatisk at omdøbe:
     * ***.kicad_pro, .kicad_sch og .kicad_pcb*** til dit nye projektnavn, når du bruger skabelonen.
2. Åbn **Preferences → Manage Symbol Libraries... → Project Specific Libraries**, klik på mappe-ikonet **(Add existing library)**, og tilføj **libs/std.kicad_symdir** (tjek at stien bliver **${KIPRJMOD}/libs/std.kicad_symdir)**.
3. Åbn **Preferences → Manage Footprint Libraries... → Project Specific Libraries**, og tilføj **libs/std.pretty** (tjek at stien bliver **${KIPRJMOD}/libs/std.pretty)**.
4. (Valgfrit) Åbn PCB-editoren og sæt dine faste Design Rules (banebredder, vias, netclasses) eller sidestørrelse i Schematic Editor – disse gemmes også med i skabelonen.
5. Gem alt og luk projektet.
Din færdige skabelonmappe ser nu sådan ud:

```ascii
~/.local/share/kicad/10.0/template/std_projekt/
├── meta/
│   └── info.html
├── std_projekt.kicad_pro
├── std_projekt.kicad_sch
├── std_projekt.kicad_pcb
├── sym-lib-table
├── fp-lib-table
└── libs/
    ├── std.kicad_symdir/
    ├── std.pretty/
    └── 3dmodels/
```

### 4. Sådan bruger du skabelonen fremover

1. Vælg **File → New Project from Template...** i KiCad.
2. Under fanen User Templates vælger du Standard Projekt med **.kicad_symdir** og trykker OK.
3. KiCad kopierer hele **libs/-mappen** med over i dit nye projekt og omdøber automatisk projektfilerne.

Tip til vedligeholdelse: Når du i et projekt laver et nyt generelt symbol eller footprint, som du vil have med i fremtidige projekter, kopierer du bare den enkelte **.kicad_sym- eller .kicad_mod-fil** over i **~/.local/share/kicad/10.0/template/std_projekt/libs/.**

Vil du have en kort guide til også at tilføje standard tegningshoved (drawing sheet / .kicad_wks) eller faste PCB design rules (f.eks. til JLCPCB/PCBWay) i din nye skabelon, så alt er køreklar fra start?

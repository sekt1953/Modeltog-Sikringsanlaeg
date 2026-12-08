# Kopi symbol,footprint & 3D files med .kicad_symdir

## kicad 10.0, Hvordan kopierer jeg best symbol,footprint & 3d files fra kicad lib til project lib, når jeg vil symdir

I KiCad 10.0 er **.kicad_symdir** det nye mappebaserede symbolformat, hvor hvert symbol gemmes som sin egen fil (ligesom .pretty-mapper til footprints). Det er oplagt sammen med GitHub, fordi ændringer i ét symbol ikke skaber konflikter i en kæmpe biblioteksfil.

Sådan sætter du projektbiblioteket op med .kicad_symdir og flytter symbol, footprint og 3D-model over:

### 1. Opret .kicad_symdir-biblioteket i projektet

1. Opret en ny mappe direkte i din projektmappe og kald den f.eks. **project_symbols.kicad_symdir**.
2. Åbn **Symbol Editor** og vælg **Preferences > Manage Symbol Libraries...**.
3. Gå til fanen **Project Specific Libraries**, klik på mappe-ikonet (Add existing library), og peg på din nye **project_symbols.kicad_symdir**-mappe.
4. Tjek, at stien automatisk bruger **${KIPRJMOD}/project_symbols.kicad_symdir**, og giv biblioteket et kaldenavn (f.eks. **Project_Sym**).

(Opret også en project_footprints.pretty-mappe via **Footprint Editor > File > New Library... > Project** og en **3d_models**-mappe i projektroden).

### 2. Kopiér 3D-modellen til projektet

1. Find footprintet i **Footprint Editor**, tryk **E** (Properties) og gå til fanen **3D Models**.
2. Notér filnavnet og placeringen under **${KICAD10_3DMODEL_DIR}**.
3. Kopiér .step-filen fra KiCads standardmappe ind i din lokale 3d_models-mappe. [KiCad libraries and paths](https://techexplorations.com/guides/kicad/5e/kicad-paths-and-libraries/)

(Tip: I KiCad 10 kan du også bruge **Tools > Collect and Embed 3D Models** i PCB-editoren til at samle 3D-filer automatisk).

### 3. Kopiér footprint og link den lokale 3D-model

1. Højreklik på standard-footprintet i **Footprint Editor** og vælg **Save As...**.
2. Vælg dit projektbibliotek **(project_footprints.pretty)**.
3. Åbn det nye projekt-footprint, tryk **E > 3D Models**, og ret stien til:
**${KIPRJMOD}/3d_models/dit_filnavn.step**
4. Tryk **Ctrl + S**.

### 4. Kopiér symbol ind i .kicad_symdir og link footprintet

1. Find standard-symbolet i **Symbol Editor**, højreklik på det, og vælg **Save As...**.
2. Vælg dit nye .kicad_symdir-bibliotek (Project_Sym). KiCad opretter nu automatisk en separat .kicad_sym-fil inde i mappen kun til dette ene symbol.
3. Åbn dit nye symbol fra Project_Sym, tryk **E** (Symbol Properties), og klik i feltet **Footprint**.
4. Vælg dit lokale projekt-footprint (Project_Fp:DitFootprint) og tryk **Ctrl + S**.

### Vigtigt ved brug af .kicad_symdir og Git

* Tjek sym-lib-table: Når du tilføjer en .kicad_symdir-mappe i KiCad 10, skriver KiCad den ind i projektets sym-lib-table med typen KiCad. Sørg for, at denne fil altid pushes til GitHub.
* Derived symbols (afledte symboler): Hvis du kopierer et symbol, der bygger på et andet symbol (derived/extends), skal basissymbolet enten ligge i samme .kicad_symdir-mappe eller eksporteres som et selvstændigt symbol, så det ikke mangler sin reference på en anden PC.

Har du allerede **eksisterende .kicad_sym-filer**, du vil splitte op i en .kicad_symdir-mappe, eller starter du fra bunden?

## Hvis du vil konvertere dine egne globale standardbiblioteker til .kicad_symdir

Hvis du efter en ny installation vil bruge .kicad_symdir som dit foretrukne globale bibliotekssystem (f.eks. til dine egne komponenter på tværs af projekter):

1. Opret en mappe på din computer (f.eks. Documents/KiCad/10.0/symbols/Mit_Global_Lib.kicad_symdir).
2. Åbn **Symbol Editor** og gå til **Preferences > Manage Symbol Libraries...**.
3. Under fanen **Global Libraries** tilføjer du din nye .kicad_symdir-mappe.
4. Hvis du har gamle .kicad_sym-filer, kan du åbne dem i **Symbol Editor**, markere symbolerne og vælge **Save As...** ned i din nye .kicad_symdir-mappe – så bliver hvert symbol splittet ud i sin egen .kicad_sym-fil.
# KiCad 10.0 Vejledninger for mit project

## install KiCad på Ubuntu med PPA ikke Appimages

* [Installerer KiCad via med PPA på Linux](./Install_KiCad_med_PPA.md#install-kicad-på-ubuntu-med-ppa-ikke-appimages)
* Beskrivelse af Script til oprettelse af Templates fra Master kan [Ses Her](./automatiserede_script_kicad_skabeloner.md)
  * Oprette 6 Template
    1. JLCPCB_2Lag
    2. JLCPCB_4Lag_7628
    3. AISLER_2Lag_HASL
    4. AISLER_4Lag_ENIG
    5. PCBWay_2Lag
    6. PCBWay_4Lag
    7. Opretter ***meta/info.html*** i alle 6. Template
    8. Opretter **icon.png** i ***$TEMPLATE_DIR/\<folder\>/meta***
  * Opdater .kicad_pro (Net Classes)
    1. **Default** (0.20 mm – 0.25 mm bane) og en standard-via på 0.30 mm hul / 0.60 mm diameter.
    2. **Power_300mA** (0.35 mm bane): Op til ca. 0,3A – 0,5A
    3. **Power_1A** (0.50 – 0.60 mm bane): Op til ca. 1,0A – 1,5A
    4. **Power_5A** (2.50 mm bane + 5 vias): Op til 5,0A
    5. **RF_50R** (50 Ω Single-Ended)
    6. **USB_90R** (90 Ω Differential Pair)
  * Stackups til de tre 4-lags skabeloner (Mangler!!!)
    * LCPCB_4Lag_7628
    * AISLER_4Lag_ENIG
    * PCBWay_4Lag
  * En vigtig tommelfingerregel ved 4-lags print
    * På 4-lags print hos f.eks. JLCPCB er de indre kobberlag (In1.Cu og In2.Cu) ofte kun 0,5 oz (17,5 µm) – altså halvt så tykke som de ydre lag. Hvis du trækker en Power-bane på 0.50 mm på et indre lag i stedet for et ydre lag, bør du derfor regne med ca. det halve i strømkapacitet (ca. 0,6 A – 0,8 A) – eller bruge et helt kobberplan (zone) på det indre lag i stedet for en enkelt bane.
  * Drawing Sheet Settings (mangler)
    * f.eks.: 
      * default.kicad_wks
      * OMJK_Banesikring.kicad_wks
  * Script:
    * [Her er script til oprettelse af filen: opret_alle_kicad_skabeloner.sh ](./automatiserede_script_kicad_skabeloner.md)
    * For at hente scriptet klik [opret_alle_kicad_skabeloner.sh](./opret_alle_kicad_skabeloner.sh)
    * Tilføj kørselstilladelse til en fil eller mappe på Linux systemer
      * **chmod +x ~/opret_alle_kicad_skabeloner.sh**
    * Sådan kører du det scriptet
      * **~/opret_alle_kicad_skabeloner.sh <Min_Skabelon>**

## [Kopi symbol,footprint & 3D files med .kicad_symdir](./KopiSymbolFootprint3DFfilesSynDir.md)

1. [Opret .kicad_symdir-biblioteket i projektet](./KopiSymbolFootprint3DFfilesSynDir.md#1-opret-kicad_symdir-biblioteket-i-projektet)
2. [Kopiér 3D-modellen til projektet](./KopiSymbolFootprint3DFfilesSynDir.md#2-kopiér-3d-modellen-til-projektet)
3. [Kopiér footprint og link den lokale 3D-model](./KopiSymbolFootprint3DFfilesSynDir.md#3-kopiér-footprint-og-link-den-lokale-3d-model)
4. [Kopiér symbol ind i .kicad_symdir og link footprintet](./KopiSymbolFootprint3DFfilesSynDir.md#4-kopiér-symbol-ind-i-kicad_symdir-og-link-footprintet)
5. [Hvis du vil konvertere dine egne globale standardbiblioteker til .kicad_symdir](./KopiSymbolFootprint3DFfilesSynDir.md#hvis-du-vil-konvertere-dine-egne-globale-standardbiblioteker-til-kicad_symdir)

## [Hvordan kopierer jeg best symbol,footprint & 3D files fra kicad lib til project lib ?](./KopiSymbolFootprint3DFfiles.md)

I KiCad 10.0 gør du bedst projektet 100 % selvforsynende ved at oprette lokale projektbiblioteker og gemme både symbol, footprint og 3D-model direkte i din projektmappe. Her er den mest pålidelige arbejdsgang:

1. [Opret dine projektbiblioteker](./KopiSymbolFootprint3DFfiles.md#1-opret-dine-projektbiblioteker)
2. [Kopiér 3D-modellen først](./KopiSymbolFootprint3DFfiles.md#2-kopiér-3d-modellen-først)
3. [Kopiér footprint og link den lokale 3D-model](./KopiSymbolFootprint3DFfiles.md#3-kopiér-footprint-og-link-den-lokale-3d-model)
4. [Kopiér symbol og link det lokale footprint](./KopiSymbolFootprint3DFfiles.md#4-kopiér-symbol-og-link-det-lokale-footprint)
5. [Genvej til eksisterende projekter (Archive Project)](./KopiSymbolFootprint3DFfiles.md#5-genvej-til-eksisterende-projekter-archive-project)

## [Project mappe ligger i et github repo, hvordan vil det så vare nemmest at hente det til en anden PC](./ProjectMappeLiggerPaGithubRepo.md)

Når dit projekt er sat op med ${KIPRJMOD} og lokale projektbiblioteker, er hele opsætningen allerede "portable". Den nemmeste måde at hente projektet til en anden PC er ved at bruge git clone og sørge for, at de to bibliotekstabeller (sym-lib-table og fp-lib-table) følger med i repoet.

1. [Tjek at disse filer er med i dit GitHub repo](ProjectMappeLiggerPaGithubRepo.md#1-tjek-at-disse-filer-er-med-i-dit-github-repo)
2. [Hent projektet på den anden PC](./ProjectMappeLiggerPaGithubRepo.md#2-hent-projektet-på-den-anden-pc)
3. [Åbn og arbejd videre](./ProjectMappeLiggerPaGithubRepo.md#3-åbn-og-arbejd-videre)
4. [Undgå disse faldgruber i Git med KiCad](./ProjectMappeLiggerPaGithubRepo.md#undgå-disse-faldgruber-i-git-med-kicad)

## [Færdig .gitignore-skabelon til KiCad 10.0](./FardigGitignore-skabelonTilKiCad.md)

1. [.gitignore-skabelon](./FardigGitignore-skabelonTilKiCad.md#vil-du-have-en-færdig-gitignore-skabelon-tilpasset-kicad-100-så-du-undgår-rodede-commits-og-merge-konflikter-mellem-dine-computere)
2. [Sådan tager du den i brug](./FardigGitignore-skabelonTilKiCad.md#sådan-tager-du-den-i-brug)
3. [Har du allerede pushet midlertidige filer](./FardigGitignore-skabelonTilKiCad.md#hvad-sker-der-på-din-anden-pc)
4. [Hvad sker der på din anden PC?](./FardigGitignore-skabelonTilKiCad.md#hvad-sker-der-på-din-anden-pc)

## [Forskellen på .kicad_sym vs .kicad_symdir](./ForskellenPaaKicad_symVsKicad_symdir.md)

Unpacked libraries have the same structure as footprint libraries. A folder represents the library, and the files inside are the contents of the library.

* KiCad Docs
  * [Unpacked libraries](https://docs.kicad.org/10.0/en/eeschema/eeschema.html#unpacked_libraries)
* Det nye .kicad_symdir-format
  1. [Overblik over forskellene](./ForskellenPaaKicad_symVsKicad_symdir.md#overblik-over-forskellene)
  2. [Hvornår skal du vælge hvad?](./ForskellenPaaKicad_symVsKicad_symdir.md#hvornår-skal-du-vælge-hvad)
  3. [hvad skal .kcad_symdir filer ende med](./ForskellenPaaKicad_symVsKicad_symdir.md#i-pretty-mappen-skal-filer-ende-på-kicad_mod-hvad-skal-kcad_symdir-filer-ende-med)
  4. [Konverter .kicad_sym til .kicad_symdir](./ForskellenPaaKicad_symVsKicad_symdir.md#2-konverter-et-bibliotek)
  5. [Tilføj mappen i KiCad 10](./ForskellenPaaKicad_symVsKicad_symdir.md#trin-2-tilføj-mappen-i-kicad-10)
* kicad-cli - For Linux bruger
  1. [Tjek din version (og at værktøjet er klar):](./ForskellenPaaKicad_symVsKicad_symdir.md#1-tjek-din-version-og-at-værktøjet-er-klar)
  2. [Konverter et bibliotek:](./ForskellenPaaKicad_symVsKicad_symdir.md#2-konverter-et-bibliotek)
  3. [Hvor ligger dine nye biblioteker bedst på Linux?](./ForskellenPaaKicad_symVsKicad_symdir.md#hvor-ligger-dine-nye-biblioteker-bedst-på-linux)

## Design Rule Files

* [Design Rule Files](./Design%20Rule%20Files.md)

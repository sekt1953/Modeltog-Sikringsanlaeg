# Kopi symbol,footprint & 3D files

## Hvordan kopierer jeg best symbol,footprint & 3D files fra kicad lib til project lib ?

I KiCad 10.0 gør du bedst projektet 100 % selvforsynende ved at oprette lokale projektbiblioteker og gemme både symbol, footprint og 3D-model direkte i din projektmappe. Her er den mest pålidelige arbejdsgang:

### 1. Opret dine projektbiblioteker

Før du kopierer noget, skal du have et sted at lægge det i dit projekt:

* **Symbol-bibliotek:** Åbn **Symbol Editor**, vælg **File > New Library...**, og vælg **Project** (gemmer en .kicad_sym-fil i projektmappen).
* **Footprint-bibliotek:** Åbn **Footprint Editor**, vælg **File > New Library...**, og vælg **Project** (opretter en .pretty-mappe i projektmappen).
* **3D-mappe:** Opret en mappe direkte i din projektmappe (f.eks. 3d_models).

### 2. Kopiér 3D-modellen først

3D-modeller kopieres ikke automatisk med, når du kopierer et footprint, så start her:

1. Find det ønskede footprint i KiCads standardbibliotek i Footprint Editor.
2. Tryk **E** (Footprint Properties) og gå til fanen **3D Models**.
3. Se stien til .step- eller .wrl-filen (ofte under \${KICAD10_3DMODEL_DIR}).
4. Kopiér den fysiske 3D-fil fra KiCads installationsmappe over i din nye 3d_models-mappe i projektet.

### 3. Kopiér footprint og link den lokale 3D-model

1. Højreklik på standard-footprintet i **Footprint Editor**, og vælg **Save As...**.
2. Vælg dit nye projektbibliotek (.pretty-mappen).
3. Åbn det nye projekt-footprint, tryk **E**, og gå til **3D Models**.
4. Ret stien til din lokale kopi ved hjælp af projektvariablen: 
   * **\${KIPRJMOD}**/3d_models/dit_filnavn.step. (Brugen af \${KIPRJMOD} sikrer, at stien virker på alle computere).
5. Tryk **Ctrl + S** for at gemme footprintet.

### 4. Kopiér symbol og link det lokale footprint

1. Find standard-symbolet i **Symbol Editor**, højreklik på det, og vælg **Save As...**.
2. Vælg dit nye projekt-symbolbibliotek.
3. Åbn det nye symbol, tryk **E** (Symbol Properties), og klik i feltet **Footprint**.
4. Peg på det footprint, du lige har gemt i dit projektbibliotek (formatet bliver DitProjektLib:DitFootprint).
5. Tryk **Ctrl + S** for at gemme symbolet.

### 5. Genvej til eksisterende projekter (Archive Project)

Hvis du allerede har tegnet færdig og blot vil samle et helt projekt til deling eller backup:

* Gå til **KiCad Project Manager** og vælg **File > Archive Project...**.
* Dette pakker projektet i en ZIP-fil, men bemærk, at **File > Export > Symbol Library / Footprint Library** fra diagram- og PCB-editoren er hurtigere, hvis du vil trække alle brugte komponenter ud i nye projektbiblioteker på én gang.

#### Vil du have hjælp til at

* Eksportere alle brugte komponenter fra et allerede færdigt diagram på én gang?
* Opsætte projektbiblioteker som standard-skabelon (Project Template) til fremtidige projekter?

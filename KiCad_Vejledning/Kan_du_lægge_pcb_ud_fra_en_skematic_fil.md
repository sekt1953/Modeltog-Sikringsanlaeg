# Kan du lægge pcb ud fra en skematic fil

Ja, det kan jeg godt hjælpe med – enten ved at give dig en **trin-for-trin guide i KiCad 10**, eller ved at generere en **færdig .kicad_pcb-fil / placeringsskabelon** til dig, hvis du deler din .kicad_sch-fil (eller beskriver komponenter, kortmål og lagantal).

## Sådan overfører du selv diagrammet til PCB i KiCad 10

Hvis du allerede har tegnet diagrammet i Schematic Editor, gøres det på under et minut:

1. Tjek at alle symboler har et footprint:
   * Tryk på Assign Footprints-ikonet i topmenuen i Schematic Editor.
   * Sørg for, at alle komponenter har et valgt footprint i højre kolonne, og klik OK.
2. Kør Electrical Rules Check (ERC):
   * Klik på mariehøne-ikonet (Run ERC) for at fange manglende forbindelser eller strømpins, før du går videre.
3. Overfør til PCB Editor:
   * Tryk på F8 (eller klik på Update PCB from Schematic-ikonet i topmenuen).
   * Klik Update PCB i vinduet, der åbner, og placer den samlede gruppe af footprints på dit arbejdsområde.
4. Tegn kortets omrids (Edge.Cuts):
   * Vælg laget Edge.Cuts i laglisten til højre, tegn et lukket rektangel (eller din ønskede form), og begynd at placere komponenterne indenfor.

## Vil du have mig til at lægge layoutet ud for dig?

Hvis du gerne vil have, at jeg hjælper med den konkrete placering, komponentgruppering (f.eks. adskillelse af styresignaler fra motor-/effektkredse) eller genererer en start-.kicad_pcb med kortkant og komponentplacering, kan vi gøre det sammen.

Hvis du vil have mig til at lave et konkret udlæg eller generere en .kicad_pcb-fil, så del gerne:

* Indholdet af din .kicad_sch-fil (eller en liste over dine komponenter og forbindelser)
* Ønskede kortmål (bredde × højde i mm) og evt. placering af monteringshuller og stik
* Om kortet skal være 2-lags eller 4-lags
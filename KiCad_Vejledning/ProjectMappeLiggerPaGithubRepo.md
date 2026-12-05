# Project mappe ligger i et github repo, hvordan vil det så vare nemmest at hente det til en anden PC

## Hvis min project mappe ligger i et github repo, hvordan vil det så vare nemmest at hente det til en anden PC ?

Når dit projekt er sat op med ${KIPRJMOD} og lokale projektbiblioteker, er hele opsætningen allerede "portable". Den nemmeste måde at hente projektet til en anden PC er ved at bruge ***git clone*** og sørge for, at de to bibliotekstabeller ***(sym-lib-table og fp-lib-table)*** følger med i repoet.

Her er den helt præcise tjekliste, så det virker direkte uden manglende komponenter på PC nr. 2:

### 1. Tjek at disse filer er med i dit GitHub repo

Når du gemmer biblioteker som **Project** i KiCad, oprettes der to små konfigurationsfiler i roden af din projektmappe. De skal med i dit commit:

* sym-lib-table (fortæller KiCad, hvor dit lokale .kicad_sym-bibliotek ligger)
* fp-lib-table (fortæller KiCad, hvor din lokale .pretty-mappe ligger)
* Selve biblioteksfilerne (.kicad_sym, .pretty/ og din 3d_models/-mappe)

Tip: Hvis du bruger en standard ***.gitignore*** til KiCad, så tjek, at den ikke ignorerer ***sym-lib-table eller fp-lib-table***.

### 2. Hent projektet på den anden PC

Åbn en terminal (eller GitHub Desktop / VS Code) på den anden PC og kør:

```bash
git clone https://github.com
```

### 3. Åbn og arbejd videre

1. Åbn .kicad_pro-filen i KiCad på den nye PC.
2. Da alle stier bruger ${KIPRJMOD}, finder KiCad automatisk dine symboler, footprints og 3D-modeller – uanset om projektet ligger i C:\Users\... på én PC og D:\Projekter\... på en anden.

### Undgå disse faldgruber i Git med KiCad

* **Ignorer midlertidige filer:** Sørg for at have en ***.gitignore-fil***, der udelukker *-backups/, *.lck, *.kicad_prl (lokale vinduesindstillinger) og fp-info-cache, så du undgår unødvendige merge-konflikter mellem dine computere.
* **Luk KiCad før git pull / git push:** KiCad gemmer ofte ændringer i hukommelsen, indtil du lukker editoren eller trykker **Ctrl + S** i alle åbne vinduer (Diagram, PCB og Project Manager).


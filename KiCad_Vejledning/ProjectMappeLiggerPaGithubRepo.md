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

## Vil du have en færdig .gitignore-skabelon tilpasset KiCad 10.0, så du undgår rodede commits og merge-konflikter mellem dine computere?

Her er en færdig .gitignore-skabelon til KiCad 10.0, som filtrerer midlertidige filer og lokale brugerindstillinger fra, mens den bevarer alle dine projektbiblioteker (sym-lib-table, fp-lib-table, .kicad_sym, .pretty og 3D-modeller).

Opret en fil med navnet .gitignore i roden af din projektmappe og indsæt følgende:

```gitignore
# KiCad midlertidige filer og låsefiler
*.lck
*.bak
*.kicad_pcb-bak
*.kicad_sch-bak
*-backups/
fp-info-cache

# Lokale bruger- og vinduesindstillinger (undgår merge-konflikter)
*.kicad_prl

# Auto-gemte filer og midlertidige simulationer
_autosave-*
*.tmp
*.net
*.cir

# Midlertidige eksporter og arkiver (fjern '#' hvis du vil gemme produktionsfiler i Git)
# *.gbr
# *.drl
# *.pos
# *.csv
# *.zip
```

#### Sådan tager du den i brug

1. Gem filen som .gitignore (uden .txt til sidst) i samme mappe som din .kicad_pro-fil.
2. Kør git add .gitignore og git commit -m "Tilføj KiCad gitignore" næste gang du pusher til GitHub.

Bemærk: Hvis du allerede tidligere har comittet en .kicad_prl-fil eller en backup-mappe til GitHub, sletter .gitignore dem ikke automatisk fra repoet – den ignorerer kun fremtidige ændringer i dem.

Har du allerede pushet midlertidige filer (som *.kicad_prl eller backups) til dit GitHub-repo, og vil du have kommandoen til at rydde dem op uden at slette dem lokalt?

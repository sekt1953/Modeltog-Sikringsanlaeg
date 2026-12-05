# Vil du have en færdig .gitignore-skabelon tilpasset KiCad 10.0, så du undgår rodede commits og merge-konflikter mellem dine computere?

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

## Sådan tager du den i brug

1. Gem filen som .gitignore (uden .txt til sidst) i samme mappe som din .kicad_pro-fil.
2. Kør git add .gitignore og git commit -m "Tilføj KiCad gitignore" næste gang du pusher til GitHub.

Bemærk: Hvis du allerede tidligere har comittet en .kicad_prl-fil eller en backup-mappe til GitHub, sletter .gitignore dem ikke automatisk fra repoet – den ignorerer kun fremtidige ændringer i dem.

Har du allerede pushet midlertidige filer (som *.kicad_prl eller backups) til dit GitHub-repo, og vil du have kommandoen til at rydde dem op uden at slette dem lokalt?

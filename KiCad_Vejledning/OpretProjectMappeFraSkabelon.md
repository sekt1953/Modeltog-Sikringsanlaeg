# Opret project mappe fra skabelon

Her er et samlet bash-script til Ubuntu, der kloner din eksisterende skabelon **(inkl. dit tegningshoved .kicad_wks)** ud i de fire mapper **(JLCPCB_2Lag, JLCPCB_4Lag_7628, AISLER_2Lag_HASL og AISLER_4Lag_ENIG)** og lægger alle **.kicad_dru- og meta/info.html**-filerne direkte på plads.

## 1. Opret og kør scriptet i terminalen

Åbn din terminal på Ubuntu og kør nedenstående (husk at rette variablen BASE_TEMPLATE i linje 4, hvis din nuværende skabelonmappe hedder noget andet end Min_Skabelon):

```bash
cat << 'EOF' > ~/opret_kicad_skabeloner.sh
#!/bin/bash
set -e

# RET DETTE NAVN til navnet på din nuværende skabelonmappe:
BASE_TEMPLATE=$1

TEMPLATE_DIR="$HOME/.local/share/kicad/10.0/template"
SOURCE_DIR="$TEMPLATE_DIR/$BASE_TEMPLATE"

if [ ! -d "$SOURCE_DIR" ]; then
    echo "FEJL: Kunne ikke finde kildemappen '$SOURCE_DIR'."
    echo "Ret variablen BASE_TEMPLATE i scriptet til navnet på din eksisterende skabelonmappe."
    exit 1
fi

TARGETS=("JLCPCB_2Lag" "JLCPCB_4Lag_7628" "AISLER_2Lag_HASL" "AISLER_4Lag_ENIG")

for NAME in "${TARGETS[@]}"; do
    DEST="$TEMPLATE_DIR/$NAME"
    echo "Opretter $NAME..."
    rm -rf "$DEST"
    cp -r "$SOURCE_DIR" "$DEST"
    mkdir -p "$DEST/meta"

    # Omdøb projektfiler (.kicad_pro, .kicad_sch, .kicad_pcb, .kicad_wks) til at matche mappenavnet
    for EXT in kicad_pro kicad_sch kicad_pcb kicad_wks; do
        if [ -f "$DEST/$BASE_TEMPLATE.$EXT" ]; then
            mv "$DEST/$BASE_TEMPLATE.$EXT" "$DEST/$NAME.$EXT"
        fi
    done
done

# ---------------------------------------------------------
# 1. JLCPCB 2-lags .kicad_dru & info.html
# ---------------------------------------------------------
cat << 'DRU' > "$TEMPLATE_DIR/JLCPCB_2Lag/JLCPCB_2Lag.kicad_dru"
(version 1)
(rule "Kobber_Clearance" (constraint clearance (min 0.15mm)))
(rule "Min_Banebredde" (constraint track_width (min 0.15mm)))
(rule "Via_Standard" (constraint hole_size (min 0.3mm)) (constraint via_diameter (min 0.5mm)))
(rule "Kobber_Til_Kortkant" (condition "A.Type == 'Track' || A.Type == 'Pad' || A.Type == 'Zone'") (constraint edge_clearance (min 0.3mm)))
(rule "Hul_Til_Kortkant" (constraint hole_to_hole (min 0.25mm)) (constraint edge_clearance (min 0.3mm)))
(rule "Silkscreen_Clearance" (constraint silk_clearance (min 0.15mm)))
DRU

cat << 'HTML' > "$TEMPLATE_DIR/JLCPCB_2Lag/meta/info.html"
<!DOCTYPE html>
<html><head><meta charset="utf-8"><title>JLCPCB 2-lags</title></head><body>
  <h2>JLCPCB 2-lags Standard</h2>
  <ul>
    <li><b>Min. bane/afstand:</b> 0.15 mm (abs. min. 0.127 mm)</li>
    <li><b>Min. via:</b> 0.30 mm hul / 0.50 mm pad</li>
    <li><b>Kortkant:</b> 0.30 mm (0.40 mm ved V-cut)</li>
  </ul>
</body></html>
HTML

# ---------------------------------------------------------
# 2. JLCPCB 4-lags (7628) .kicad_dru & info.html
# ---------------------------------------------------------
cat << 'DRU' > "$TEMPLATE_DIR/JLCPCB_4Lag_7628/JLCPCB_4Lag_7628.kicad_dru"
(version 1)
(rule "4L_Kobber_Clearance" (constraint clearance (min 0.1mm)))
(rule "4L_Min_Banebredde" (constraint track_width (min 0.1mm)))
(rule "4L_Via_Standard" (constraint hole_size (min 0.2mm)) (constraint via_diameter (min 0.45mm)))
(rule "4L_Indre_Via_Til_Kobber" (layer "In1.Cu") (layer "In2.Cu") (condition "A.Type == 'Via'") (constraint hole_clearance (min 0.2mm)))
(rule "4L_Indre_PTH_Til_Kobber" (layer "In1.Cu") (layer "In2.Cu") (condition "A.Type == 'Pad' && A.Pad_Type == 'Through-hole'") (constraint hole_clearance (min 0.3mm)))
(rule "4L_Ydre_Kobber_Til_Kortkant" (layer "F.Cu") (layer "B.Cu") (constraint edge_clearance (min 0.3mm)))
(rule "4L_Indre_Kobber_Til_Kortkant" (layer "In1.Cu") (layer "In2.Cu") (constraint edge_clearance (min 0.4mm)))
(rule "4L_Silkscreen_Clearance" (constraint silk_clearance (min 0.15mm)))
DRU

cat << 'HTML' > "$TEMPLATE_DIR/JLCPCB_4Lag_7628/meta/info.html"
<!DOCTYPE html>
<html><head><meta charset="utf-8"><title>JLCPCB 4-lags (7628)</title></head><body>
  <h2>JLCPCB 4-lags (Stackup JLC04161H-7628)</h2>
  <ul>
    <li><b>Min. bane/afstand:</b> 0.10 mm (abs. min. 0.09 mm)</li>
    <li><b>Min. via:</b> 0.20 mm hul / 0.45 mm pad</li>
    <li><b>Impedans (1.6 mm):</b> 50 &Omega; (0.30 mm), 90 &Omega; USB (0.19 / 0.127 mm)</li>
  </ul>
</body></html>
HTML

# ---------------------------------------------------------
# 3. AISLER 2-lags (HASL) .kicad_dru & info.html
# ---------------------------------------------------------
cat << 'DRU' > "$TEMPLATE_DIR/AISLER_2Lag_HASL/AISLER_2Lag_HASL.kicad_dru"
(version 1)
(rule "AISLER_2L_Kobber_Clearance" (constraint clearance (min 0.15mm)))
(rule "AISLER_2L_Min_Banebredde" (constraint track_width (min 0.20mm)))
(rule "AISLER_2L_Via_Standard" (constraint hole_size (min 0.30mm)) (constraint annular_width (min 0.175mm)) (constraint via_diameter (min 0.65mm)))
(rule "AISLER_2L_PTH_Annular_Ring" (condition "A.Type == 'Pad' && A.Pad_Type == 'Through-hole'") (constraint hole_size (min 0.50mm)) (constraint annular_width (min 0.20mm)))
(rule "AISLER_2L_Drill_Spacing" (constraint hole_to_hole (min 0.30mm)))
(rule "AISLER_2L_Kobber_Til_Kortkant" (constraint edge_clearance (min 0.30mm)))
(rule "AISLER_2L_Silkscreen_Clearance" (constraint silk_clearance (min 0.15mm)))
DRU

cat << 'HTML' > "$TEMPLATE_DIR/AISLER_2Lag_HASL/meta/info.html"
<!DOCTYPE html>
<html><head><meta charset="utf-8"><title>AISLER 2-lags HASL</title></head><body>
  <h2>AISLER 2-lags (35 µm HASL Standard)</h2>
  <ul>
    <li><b>Min. bane / afstand:</b> 0.20 mm / 0.15 mm</li>
    <li><b>Min. via:</b> 0.30 mm hul / 0.65 mm pad</li>
    <li><b>Kortkant:</b> 0.30 mm</li>
  </ul>
</body></html>
HTML

# ---------------------------------------------------------
# 4. AISLER 4-lags (ENIG) .kicad_dru & info.html
# ---------------------------------------------------------
cat << 'DRU' > "$TEMPLATE_DIR/AISLER_4Lag_ENIG/AISLER_4Lag_ENIG.kicad_dru"
(version 1)
(rule "AISLER_4L_Kobber_Clearance" (constraint clearance (min 0.125mm)))
(rule "AISLER_4L_Min_Banebredde" (constraint track_width (min 0.125mm)))
(rule "AISLER_4L_Via_Standard" (constraint hole_size (min 0.25mm)) (constraint annular_width (min 0.10mm)) (constraint via_diameter (min 0.45mm)))
(rule "AISLER_4L_PTH_Annular_Ring" (condition "A.Type == 'Pad' && A.Pad_Type == 'Through-hole'") (constraint hole_size (min 0.50mm)) (constraint annular_width (min 0.20mm)))
(rule "AISLER_4L_Indre_Hul_Clearance" (layer "In1.Cu") (layer "In2.Cu") (constraint hole_clearance (min 0.25mm)))
(rule "AISLER_4L_Drill_Spacing" (constraint hole_to_hole (min 0.30mm)))
(rule "AISLER_4L_Kobber_Til_Kortkant" (constraint edge_clearance (min 0.30mm)))
(rule "AISLER_4L_Silkscreen_Clearance" (constraint silk_clearance (min 0.15mm)))
DRU

cat << 'HTML' > "$TEMPLATE_DIR/AISLER_4Lag_ENIG/meta/info.html"
<!DOCTYPE html>
<html><head><meta charset="utf-8"><title>AISLER 4-lags ENIG</title></head><body>
  <h2>AISLER 4-lags (35 µm ENIG)</h2>
  <ul>
    <li><b>Min. bane/afstand:</b> 0.125 mm</li>
    <li><b>Min. via:</b> 0.25 mm hul / 0.45 mm pad</li>
    <li><b>Impedans (1.6 mm):</b> 50 &Omega; (0.295 mm), 90 &Omega; USB (0.26 / 0.135 mm)</li>
  </ul>
</body></html>
HTML

echo "Færdig! Alle 4 skabeloner er oprettet i $TEMPLATE_DIR"
EOF
```

## Tilføj kørselstilladelse til en fil eller mappe på Linux systemer

```bash
chmod +x ~/opret_kicad_skabeloner.sh
```

## Færdigt dansk tegningshoved (tegningshoved.kicad_wks)

Gem koden herunder som tegningshoved.kicad_wks i dine skabelonmapper. Det tilpasser sig automatisk enhver papirstørrelse (A4, A3 osv.) og udfylder titel, revision, dato og arknummer automatisk fra dine projektindstillinger:

```lisp
(kicad_wks 
  (version 20220228)
  (generator "pl_editor")
  (setup 
    (textsize 1.5 1.5) 
    (linewidth 0.15) 
    (textlinewidth 0.15)
    (left_margin 10) 
    (right_margin 10) 
    (top_margin 10) 
    (bottom_margin 10)
  )
  # Ydre ramme
  (rect 
    (name "YdreRamme") 
    (start 100 100 ltcorner) 
    (end 100 100 rbcorner) 
    (linewidth 0.3)
  )
  # Tegningshoved-boks i nederste højre hjørne (110 mm bred x 32 mm høj)
  (rect  
    (name "TitelBoks") 
    (start 110 32 rbcorner) 
    (end 0 0 rbcorner) 
    (linewidth 0.3)
  )
  # Vandrette skillelinjer
  (line 
    (name "Linje1") 
    (start 110 24 rbcorner) 
    (end 0 24 rbcorner) 
    (linewidth 0.15)
  )
  (line 
    (name "Linje2") 
    (start 110 16 rbcorner) 
    (end 0 16 rbcorner) 
    (linewidth 0.15)
  )
  (line 
    (name "Linje3") 
    (start 110 8 rbcorner) 
    (end 0 8 rbcorner) 
    (linewidth 0.15)
  )
  # Lodrette skillelinjer
  (line
    (name "Lodret1") 
    (start 55 16 rbcorner) 
    (end 55 0 rbcorner) 
    (linewidth 0.15)
  )
  (line 
    (name "Lodret2") 
    (start 28 16 rbcorner) 
    (end 28 0 rbcorner) 
    (linewidth 0.15)
  )
  # --- Tekstfelter med KiCad auto-variabler ---
  # Række 1: Projekttitel
  (tbtext 
    "PROJEKT: ${TITLE}"
    (name "Titel") 
    (pos 108 26.5 rbcorner) 
    (font (size 2.2 2.2) bold)
  )
  # Række 2: Ark-titel / Delkredsløb
  (tbtext
    "ARK: ${SHEETNAME}"
    (name "ArkNavn") 
    (pos 108 18.5 rbcorner) 
    (font (size 1.6 1.6))
  )
  # Række 3: Firma / Konstruktør & Revision
  (tbtext
    "FIRMA: ${COMPANY}" 
    (name "Firma") 
    (pos 108 10.5 rbcorner) 
    (font (size 1.5 1.5))
  )
  (tbtext
    "REV: ${REVISION}" 
    (name "Revision") 
    (pos 53 10.5 rbcorner) 
    (font (size 1.5 1.5) bold)
  )
  (tbtext
    "STR: ${PAPER}" 
    (name "Papir") 
    (pos 26 10.5 rbcorner) 
    (font (size 1.4 1.4))
  )
  # Række 4: Filnavn, Dato & Sidetal
  (tbtext
    "FIL: ${FILENAME}" 
    (name "Filnavn") 
    (pos 108 2.5 rbcorner) 
    (font (size 1.4 1.4))
  )
  (tbtext
    "DATO: ${ISSUE_DATE}" 
    (name "Dato") 
    (pos 53 2.5 rbcorner) 
    (font (size 1.4 1.4))
  )
  (tbtext
    "SIDE: ${SHEETPATH} (${#}/${##})" 
    (name "Side") 
    (pos 26 2.5 rbcorner) 
    (font (size 1.4 1.4))
  )
)
)
```

***(Tip: Du udfylder værdierne for ${TITLE}, ${REVISION}, ${COMPANY} og ${ISSUE_DATE} direkte i KiCad under File → Page Settings – så opdateres alle ark i projektet på én gang).***

### Vi startede med dette

```ascii
~/.local/share/kicad/10.0/template/
│
└── project_default/
    ├── Lips
    │   ├── 3dmodels
    │   ├── footprints
    │   └── symbols
    │
    ├── tegningshoved.kicad_wks
    └── meta/
        └── info.html
```

### Kald filen med template tilføjet

```bash
./opret_kicad_skabeloner.sh project_default
```

### Generer icon.png (64×64 px) til alle 4 skabeloner på Ubuntu

Kør denne kommando i terminalen. Den bruger Python (PIL/Pillow, som følger med Ubuntu) til at oprette et farvekodet 64×64 px ikon i hver af dine fire meta/-mapper (blå for JLCPCB, grøn/orange for AISLER med tydeligt 2L / 4L mærke):

```bash
cat << 'EOF2' > ~/opret_kicad_icon
python3 - << 'EOF'
import os
from PIL import Image, ImageDraw

base = os.path.expanduser("~/.local/share/kicad/10.0/template")
icons = {
    "JLCPCB_2Lag": ("#1565C0", "JLC", "2L"),
    "JLCPCB_4Lag_7628": ("#0D47A1", "JLC", "4L"),
    "AISLER_2Lag_HASL": ("#2E7D32", "AIS", "2L"),
    "AISLER_4Lag_ENIG": ("#E65100", "AIS", "4L"),
    "PCBWay_2Lag":      ("#00838F", "PCB", "2L"),
    "PCBWay_4Lag":      ("#AD1457", "PCB", "4L"),
}

for folder, (bg, line1, line2) in icons.items():
    meta_dir = os.path.join(base, folder, "meta")
    if os.path.isdir(meta_dir):
        img = Image.new("RGB", (64, 64), bg)
        draw = ImageDraw.Draw(img)
        draw.rectangle([2, 2, 61, 61], outline="#FFFFFF", width=2)
        draw.text((14, 14), line1, fill="#FFFFFF")
        draw.text((22, 36), line2, fill="#FFEB3B")
        img.save(os.path.join(meta_dir, "icon.png"))
        print(f"Oprettet ikon for {folder}")
EOF
EOF2
```

### Kald filen med  kommandoen "source"

```bash
source opret_kicad_icon
```

## Vi får nu et resultat som dette

```ascii
~/.local/share/kicad/10.0/template/
│
├── JLCPCB_2Lag/
│   ├── Lips
│   │   ├── 3dmodels
│   │   ├── footprints
│   │   └── symbols
│   │
│   ├── JLCPCB_2Lag.kicad_pro
│   ├── JLCPCB_2Lag.kicad_sch
│   ├── JLCPCB_2Lag.kicad_pcb
│   ├── JLCPCB_2Lag.kicad_dru          <-- Dit 2-lags JLCPCB regelsæt
│   ├── tegningshoved.kicad_wks
│   └── meta/
│       ├── icon.png
│       └── info.html
│
├── JLCPCB_4Lag_7628/
│   ├── Lips
│   │   ├── 3dmodels
│   │   ├── footprints
│   │   └── symbols
│   │
│   ├── JLCPCB_4Lag_7628.kicad_pro
│   ├── JLCPCB_4Lag_7628.kicad_sch
│   ├── JLCPCB_4Lag_7628.kicad_pcb
│   ├── JLCPCB_4Lag_7628.kicad_dru     <-- Dit 4-lags JLCPCB regelsæt
│   ├── tegningshoved.kicad_wks
│   └── meta/
│       ├── icon.png
│       └── info.html
│
├── AISLER_2Lag/
│   ├── Lips
│   │   ├── 3dmodels
│   │   ├── footprints
│   │   └── symbols
│   │
│   ├── AISLER_2Lag.kicad_pro
│   ├── AISLER_2Lag.kicad_sch
│   ├── AISLER_2Lag.kicad_pcb
│   ├── AISLER_2Lag.kicad_dru          <-- Dit 2-lags AISLER regelsæt
│   ├── tegningshoved.kicad_wks
│   └── meta/
│       ├── icon.png
│       └── info.html
│
└── AISLER_4Lag_ENIG/
    ├── Lips
    │   ├── 3dmodels
    │   ├── footprints
    │   └── symbols
    │
    ├── AISLER_4Lag_ENIG.kicad_pro
    ├── AISLER_4Lag_ENIG.kicad_sch
    ├── AISLER_4Lag_ENIG.kicad_pcb
    ├── AISLER_4Lag_ENIG.kicad_dru     <-- Dit 4-lags AISLER regelsæt
    ├── tegningshoved.kicad_wks
    └── meta/
        ├── icon.png
        └── info.html
```

## Sidste finpudsning i KiCad efter kørsel

Når du har rettet BASE_TEMPLATE og kørt ~/opret_kicad_skabeloner.sh:

1. Åbn hver af de fire .kicad_pcb-filer i KiCad én enkelt gang.
2. Indstil Net Classes (fra vores tidligere tabel) under File → Board Setup → Design Rules → Net Classes.
3. For de to 4-lags skabeloner (JLCPCB_4Lag_7628 og AISLER_4Lag_ENIG): Sæt Copper layers til 4 under Board Stackup → Physical Stackup.
4. Tryk Ctrl + S på hver fil – så er hele dit skabelonbibliotek 100 % køreklar!

Her er de præcise tal til Net Classes, som du bør taste ind under File → Board Setup → Design Rules → Net Classes i de tre skabeloners .kicad_pcb-filer.

Når du sætter disse tal som dine standarder, passer det værktøj, du tegner med (routeren), præcist sammen med de hårde grænser i dine .kicad_dru-filer – uden at ligge helt ude på producentens absolutte ydergrænse.

### 1. JLCPCB_2Lag.kicad_pcb

Matcher din 2-lags .kicad_dru (hvor grænsen er 0.15 mm bane/clearance og 0.3 / 0.5 mm via).

|Net Class|Clearance (mm)|Track Width (mm)|Via Size (mm)|Via Hole (mm)|Diff Pair Width (mm)|Diff Pair Gap (mm)|
|:---|:---|:---|:---|:---|:---|:---|
|Default|0.20|0.25|0.60|0.30|0.25|0.20|
|Power|0.25|0.60|0.80|0.40|—|—|

***(Tip: 0.25 mm er en behagelig og robust standard-banebredde til signaler på 2-lags print, og du kan altid gå ned til 0.15 mm ved tætte SMD-ben).***

### 2. JLCPCB_4Lag_7628.kicad_pcb

Matcher din 4-lags .kicad_dru (hvor grænsen er 0.10 mm bane/clearance og 0.2 / 0.45 mm via).

|Net Class|Clearance (mm)|Track Width (mm)|Via Size (mm)|Via Hole (mm)|Diff Pair Width (mm)|Diff Pair Gap (mm)|
|:---|:---|:---|:---|:---|:---|:---|
|Default|0.15|0.20|0.45|0.20|0.20|0.15|
|Power|0.20|0.50|0.70|0.35|—|—|
|RF_50R	0.20|0.30|0.45|0.20|—|—|
|USB_90R|0.15|0.19|0.45|0.20|0.19|0.127|

### 3. AISLER_2Lag_HASL.kicad_pcb

Tast disse værdier ind under File → Board Setup → Design Rules → Net Classes i din nye 2-lags AISLER-skabelon, så routeren matcher reglerne ovenfor:

|Net Class|Clearance (mm)|Track Width (mm)|Via Size (mm)|Via Hole (mm)|
|Default|0.20|0.25|0.70|0.30|
|Power|0.25|0.60|0.90|0.40|

***(Tip: Hvis du en dag får brug for smallere baner på 2-lags hos AISLER, kan du blot skifte overflade til ENIG ved bestilling – så må du gå helt ned til 0.125 mm bane/clearance og 0.25 / 0.45 mm via, ligesom på deres 4-lags print).***

### 4. AISLER_4Lag_ENIG.kicad_pcb

Matcher din AISLER .kicad_dru (hvor grænsen er 0.125 mm bane/clearance og 0.25 / 0.45 mm via).

|Net Class|Clearance (mm)|Track Width (mm)|Via Size (mm)|Via Hole (mm)|Diff Pair Width (mm)|Diff Pair Gap (mm)|
|:---|:---|:---|:---|:---|:---|:---|
|Default|0.15|0.20|0.45|0.25|0.20|0.15|
|Power|0.20|0.50|0.70|0.35|—|—|
|RF_50R|0.20|0.295|0.45|0.25|—|—|
|USB_90R|0.15|0.26|0.45|0.25|0.26|0.135|

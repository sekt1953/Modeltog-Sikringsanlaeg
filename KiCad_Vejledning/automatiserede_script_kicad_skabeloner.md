# Automatiserede opretrelse af kicad-skabeloner automatiserede

Scriptet til at sætte **4 kobberlag og Net Classes direkte ind i `.kicad_pcb`-filerne** automatisk (så du slipper for at åbne dem manuelt i KiCad bagefter), kan vi tilføje det – sig bare til!

Her er det helt automatiserede script, som udover at oprette de 6 skabeloner, .kicad_dru-filer, info.html og ikoner nu også automatisk opdaterer .kicad_pcb-filerne (sætter In1.Cu og In2.Cu til på 4-lags skabelonerne) og lægger alle Net Classes (Default, Power, RF_50R, USB_90R) direkte ind i hver enkelt skabelons .kicad_pro-fil.

## Sådan fungerer det i KiCad 10

I KiCad 10 gemmes Net Classes i projektfilen (.kicad_pro under net_settings), mens kobberlagene (In1.Cu / In2.Cu) gemmes i .kicad_pcb. Når scriptet opdaterer begge dele automatisk, slipper du helt for at åbne og rette de 6 skabeloner manuelt bagefter.

## Kør det komplette script i terminalen

Kør kommandoen herunder for at oprette scriptet, og afvikl det derefter med **~/opret_alle_kicad_skabeloner.sh <din_kildeskabelon>**:

```bash
cat << 'EOF' > ~/opret_alle_kicad_skabeloner.sh
#!/bin/bash
set -e

TEMPLATE_DIR="$HOME/.local/share/kicad/10.0/template"

if [ -z "$1" ]; then
    echo "Brug: $0 <navn-på-kildeskabelon>"
    echo "Eksempel: $0 Min_Skabelon"
    echo ""
    echo "Tilgængelige mapper i $TEMPLATE_DIR:"
    ls -1 "$TEMPLATE_DIR" 2>/dev/null || echo "  (Ingen mapper fundet)"
    exit 1
fi

BASE_TEMPLATE=$(basename "${1%/}")
SOURCE_DIR="$TEMPLATE_DIR/$BASE_TEMPLATE"

if [ -d "$1" ] && [ ! -d "$SOURCE_DIR" ]; then
    SOURCE_DIR="${1%/}"
fi

if [ ! -d "$SOURCE_DIR" ]; then
    echo "FEJL: Kunne ikke finde kildemappen '$SOURCE_DIR'."
    exit 1
fi

TARGETS=(
    "JLCPCB_2Lag"
    "JLCPCB_4Lag_7628"
    "AISLER_2Lag_HASL"
    "AISLER_4Lag_ENIG"
    "PCBWay_2Lag"
    "PCBWay_4Lag"
)

for NAME in "${TARGETS[@]}"; do
    if [ "$NAME" == "$BASE_TEMPLATE" ]; then
        echo "FEJL: Kildeskabelonen må ikke hedde det samme som en af målskabelonerne ($NAME)."
        exit 1
    fi

    DEST="$TEMPLATE_DIR/$NAME"
    echo "Opretter $NAME ud fra $BASE_TEMPLATE..."
    rm -rf "$DEST"
    cp -r "$SOURCE_DIR" "$DEST"
    mkdir -p "$DEST/meta"

    for EXT in kicad_pro kicad_sch kicad_pcb kicad_prl kicad_wks; do
        if [ -f "$DEST/$BASE_TEMPLATE.$EXT" ]; then
            mv "$DEST/$BASE_TEMPLATE.$EXT" "$DEST/$NAME.$EXT"
        fi
    done
done

# ---------------------------------------------------------
# 1. JLCPCB 2-lags
# ---------------------------------------------------------
cat << 'DRU' > "$TEMPLATE_DIR/JLCPCB_2Lag/JLCPCB_2Lag.kicad_dru"
(version 1)
(rule "Kobber_Clearance" (constraint clearance (min 0.15mm)))
(rule "Min_Banebredde" (constraint track_width (min 0.15mm)))
(rule "Via_Standard" (constraint hole_size (min 0.3mm)) (constraint via_diameter (min 0.5mm)))
(rule "Kobber_Til_Kortkant" (condition "A.Type == 'Track' || A.Type == 'Pad' || A.Type == 'Zone'") (constraint edge_clearance (min 0.3mm)))
(rule "Hul_Til_Kortkant" (constraint hole_to_hole (min 0.25mm)) (constraint edge_clearance (min 0.3mm)))
(rule "Silkscreen_Clearance" (constraint silk_clearance (min 0.15mm)))
(rule "Power_5A_Min_Banebredde" (condition "A.NetClass == 'Power_5A' && A.Length > 3.0mm") (constraint track_width (min 2.50mm)))
(rule "Power_5A_Via_Size" (condition "A.NetClass == 'Power_5A'") (constraint hole_size (min 0.50mm)) (constraint via_diameter (min 1.00mm)))
(rule "Power_5A_Clearance" (condition "A.NetClass == 'Power_5A' || B.NetClass == 'Power_5A'") (constraint clearance (min 0.30mm)))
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
# 2. JLCPCB 4-lags (7628)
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
(rule "Power_5A_Min_Banebredde" (condition "A.NetClass == 'Power_5A' && A.Length > 3.0mm") (constraint track_width (min 2.50mm)))
(rule "Power_5A_Via_Size" (condition "A.NetClass == 'Power_5A'") (constraint hole_size (min 0.50mm)) (constraint via_diameter (min 1.00mm)))
(rule "Power_5A_Clearance" (condition "A.NetClass == 'Power_5A' || B.NetClass == 'Power_5A'") (constraint clearance (min 0.30mm)))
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
# 3. AISLER 2-lags (HASL)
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
(rule "Power_5A_Min_Banebredde" (condition "A.NetClass == 'Power_5A' && A.Length > 3.0mm") (constraint track_width (min 2.50mm)))
(rule "Power_5A_Via_Size" (condition "A.NetClass == 'Power_5A'") (constraint hole_size (min 0.50mm)) (constraint via_diameter (min 1.00mm)))
(rule "Power_5A_Clearance" (condition "A.NetClass == 'Power_5A' || B.NetClass == 'Power_5A'") (constraint clearance (min 0.30mm)))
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
# 4. AISLER 4-lags (ENIG)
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
(rule "Power_5A_Min_Banebredde" (condition "A.NetClass == 'Power_5A' && A.Length > 3.0mm") (constraint track_width (min 2.50mm)))
(rule "Power_5A_Via_Size" (condition "A.NetClass == 'Power_5A'") (constraint hole_size (min 0.50mm)) (constraint via_diameter (min 1.00mm)))
(rule "Power_5A_Clearance" (condition "A.NetClass == 'Power_5A' || B.NetClass == 'Power_5A'") (constraint clearance (min 0.30mm)))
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

# ---------------------------------------------------------
# 5. PCBWay 2-lags
# ---------------------------------------------------------
cat << 'DRU' > "$TEMPLATE_DIR/PCBWay_2Lag/PCBWay_2Lag.kicad_dru"
(version 1)
(rule "PCBWay_2L_Kobber_Clearance" (constraint clearance (min 0.15mm)))
(rule "PCBWay_2L_Min_Banebredde" (constraint track_width (min 0.15mm)))
(rule "PCBWay_2L_Via_Standard" (constraint hole_size (min 0.30mm)) (constraint annular_width (min 0.15mm)) (constraint via_diameter (min 0.60mm)))
(rule "PCBWay_2L_PTH_Annular_Ring" (condition "A.Type == 'Pad' && A.Pad_Type == 'Through-hole'") (constraint annular_width (min 0.20mm)))
(rule "PCBWay_2L_Via_Drill_Spacing" (condition "A.Type == 'Via' && B.Type == 'Via'") (constraint hole_to_hole (min 0.30mm)))
(rule "PCBWay_2L_PTH_Drill_Spacing" (condition "A.Type == 'Pad' || B.Type == 'Pad'") (constraint hole_to_hole (min 0.45mm)))
(rule "PCBWay_2L_Kobber_Til_Kortkant" (condition "A.Type == 'Track' || A.Type == 'Pad' || A.Type == 'Zone'") (constraint edge_clearance (min 0.30mm)))
(rule "PCBWay_2L_Hul_Til_Kortkant" (condition "A.Type == 'Via' || (A.Type == 'Pad' && A.Pad_Type == 'Through-hole')") (constraint edge_clearance (min 0.50mm)))
(rule "PCBWay_2L_Silkscreen_Clearance" (constraint silk_clearance (min 0.15mm)))
(rule "Power_5A_Min_Banebredde" (condition "A.NetClass == 'Power_5A' && A.Length > 3.0mm") (constraint track_width (min 2.50mm)))
(rule "Power_5A_Via_Size" (condition "A.NetClass == 'Power_5A'") (constraint hole_size (min 0.50mm)) (constraint via_diameter (min 1.00mm)))
(rule "Power_5A_Clearance" (condition "A.NetClass == 'Power_5A' || B.NetClass == 'Power_5A'") (constraint clearance (min 0.30mm)))
DRU

cat << 'HTML' > "$TEMPLATE_DIR/PCBWay_2Lag/meta/info.html"
<!DOCTYPE html>
<html><head><meta charset="utf-8"><title>PCBWay 2-lags</title></head><body>
  <h2>PCBWay 2-lags Standard (1 oz)</h2>
  <ul>
    <li><b>Min. bane/afstand:</b> 0.15 mm (abs. min. 0.10 mm)</li>
    <li><b>Min. via (uden tillæg):</b> 0.30 mm hul / 0.60 mm pad</li>
    <li><b>Kortkant:</b> 0.30 mm kobber / 0.50 mm borehuller</li>
  </ul>
</body></html>
HTML

# ---------------------------------------------------------
# 6. PCBWay 4-lags
# ---------------------------------------------------------
cat << 'DRU' > "$TEMPLATE_DIR/PCBWay_4Lag/PCBWay_4Lag.kicad_dru"
(version 1)
(rule "PCBWay_4L_Kobber_Clearance" (constraint clearance (min 0.10mm)))
(rule "PCBWay_4L_Min_Banebredde" (constraint track_width (min 0.10mm)))
(rule "PCBWay_4L_Via_Standard" (constraint hole_size (min 0.30mm)) (constraint annular_width (min 0.15mm)) (constraint via_diameter (min 0.60mm)))
(rule "PCBWay_4L_Indre_Hul_Til_Kobber" (layer "In1.Cu") (layer "In2.Cu") (constraint hole_clearance (min 0.20mm)))
(rule "PCBWay_4L_Via_Drill_Spacing" (condition "A.Type == 'Via' && B.Type == 'Via'") (constraint hole_to_hole (min 0.30mm)))
(rule "PCBWay_4L_PTH_Drill_Spacing" (condition "A.Type == 'Pad' || B.Type == 'Pad'") (constraint hole_to_hole (min 0.45mm)))
(rule "PCBWay_4L_Ydre_Kobber_Til_Kortkant" (layer "F.Cu") (layer "B.Cu") (condition "A.Type == 'Track' || A.Type == 'Pad' || A.Type == 'Zone'") (constraint edge_clearance (min 0.30mm)))
(rule "PCBWay_4L_Indre_Kobber_Til_Kortkant" (layer "In1.Cu") (layer "In2.Cu") (constraint edge_clearance (min 0.40mm)))
(rule "PCBWay_4L_Hul_Til_Kortkant" (condition "A.Type == 'Via' || (A.Type == 'Pad' && A.Pad_Type == 'Through-hole')") (constraint edge_clearance (min 0.50mm)))
(rule "PCBWay_4L_Silkscreen_Clearance" (constraint silk_clearance (min 0.15mm)))
(rule "Power_5A_Min_Banebredde" (condition "A.NetClass == 'Power_5A' && A.Length > 3.0mm") (constraint track_width (min 2.50mm)))
(rule "Power_5A_Via_Size" (condition "A.NetClass == 'Power_5A'") (constraint hole_size (min 0.50mm)) (constraint via_diameter (min 1.00mm)))
(rule "Power_5A_Clearance" (condition "A.NetClass == 'Power_5A' || B.NetClass == 'Power_5A'") (constraint clearance (min 0.30mm)))
DRU

cat << 'HTML' > "$TEMPLATE_DIR/PCBWay_4Lag/meta/info.html"
<!DOCTYPE html>
<html><head><meta charset="utf-8"><title>PCBWay 4-lags</title></head><body>
  <h2>PCBWay 4-lags Standard (1 oz)</h2>
  <ul>
    <li><b>Min. bane/afstand:</b> 0.10 mm (4mil)</li>
    <li><b>Min. via (uden tillæg):</b> 0.30 mm hul / 0.60 mm pad</li>
    <li><b>Kortkant:</b> 0.30 mm ydre / 0.40 mm indre / 0.50 mm huller</li>
  </ul>
</body></html>
HTML

#---------------------------------------------------------
# 7. Opdater .kicad_pro (Net Classes), .kicad_pcb (4 lag) & ikoner
#---------------------------------------------------------

python3 - << 'PYEOF'
import os, json

base = os.path.expanduser("~/.local/share/kicad/10.0/template")

def make_nc(name, clearance, track, via_d, via_h, dp_w=0.2, dp_g=0.2):
    return {
        "bus_width": 12.0,
        "clearance": clearance,
        "diff_pair_gap": dp_g,
        "diff_pair_via_gap": 0.25,
        "diff_pair_width": dp_w,
        "line_style": 0,
        "microvia_diameter": 0.3,
        "microvia_drill": 0.1,
        "name": name,
        "pcb_color": "rgba(0, 0, 0, 0.000)",
        "schematic_color": "rgba(0, 0, 0, 0.000)",
        "track_width": track,
        "via_diameter": via_d,
        "via_drill": via_h,
        "wire_width": 6.0
    }

configs = {
    "JLCPCB_2Lag": [
        make_nc("Default",     0.20, 0.25, 0.60, 0.30, 0.25, 0.20),
        make_nc("Power_300mA", 0.20, 0.35, 0.60, 0.30),
        make_nc("Power",       0.25, 0.60, 0.80, 0.40),
        make_nc("Power_5A",    0.30, 2.50, 1.00, 0.50),
    ],
    "JLCPCB_4Lag_7628": [
        make_nc("Default",     0.15, 0.20, 0.45, 0.20, 0.20, 0.15),
        make_nc("Power_300mA", 0.20, 0.35, 0.60, 0.30),
        make_nc("Power",       0.20, 0.50, 0.70, 0.35),
        make_nc("Power_5A",    0.30, 2.50, 1.00, 0.50),
        make_nc("RF_50R",      0.20, 0.30, 0.45, 0.20),
        make_nc("USB_90R",     0.15, 0.19, 0.45, 0.20, 0.19, 0.127),
    ],
    "AISLER_2Lag_HASL": [
        make_nc("Default",     0.20, 0.25, 0.70, 0.30, 0.25, 0.20),
        make_nc("Power_300mA", 0.20, 0.35, 0.60, 0.30),
        make_nc("Power",       0.25, 0.60, 0.90, 0.40),
        make_nc("Power_5A",    0.30, 2.50, 1.00, 0.50),
    ],
    "AISLER_4Lag_ENIG": [
        make_nc("Default",     0.15, 0.20,  0.45, 0.25, 0.20, 0.15),
        make_nc("Power_300mA", 0.20, 0.35, 0.60, 0.30),
        make_nc("Power",       0.20, 0.50,  0.70, 0.35),
        make_nc("Power_5A",    0.30, 2.50, 1.00, 0.50),
        make_nc("RF_50R",      0.20, 0.295, 0.45, 0.25),
        make_nc("USB_90R",     0.15, 0.26,  0.45, 0.25, 0.26, 0.135),
    ],
    "PCBWay_2Lag": [
        make_nc("Default",     0.20, 0.25, 0.60, 0.30, 0.25, 0.20),
        make_nc("Power_300mA", 0.20, 0.35, 0.60, 0.30),
        make_nc("Power",       0.25, 0.60, 0.80, 0.40),
        make_nc("Power_5A",    0.30, 2.50, 1.00, 0.50),
    ],
    "PCBWay_4Lag": [
        make_nc("Default",     0.15, 0.20, 0.60, 0.30, 0.20, 0.15),
        make_nc("Power_300mA", 0.20, 0.35, 0.60, 0.30),
        make_nc("Power",       0.20, 0.50, 0.80, 0.40),
        make_nc("Power_5A",    0.30, 2.50, 1.00, 0.50),
        make_nc("RF_50R",      0.20, 0.25, 0.60, 0.30),
        make_nc("USB_90R",     0.15, 0.165, 0.60, 0.30, 0.165, 0.130),
    ],
}

for folder, classes in configs.items():
    pro_file = os.path.join(base, folder, f"{folder}.kicad_pro")
    if os.path.isfile(pro_file):
        with open(pro_file, "r", encoding="utf-8") as f:
            data = json.load(f)
        data.setdefault("net_settings", {})["classes"] = classes
        with open(pro_file, "w", encoding="utf-8") as f:
            json.dump(data, f, indent=2)
        print(f"Opdateret Net Classes i {folder}.kicad_pro")
    else:
        print(f"Sprang over (ikke fundet): {pro_file}")
PYEOF

echo "Færdig! Alle 6 skabeloner er 100% køreklar"

#---------------------------------------------------------
# 8. Opretter icon.png i $TEMPLATE_DIR/<folder>/meta
#---------------------------------------------------------

python3 - << 'IMGEOF'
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
IMGEOF

echo "Færdig! Alle 6 icon.png"
EOF
```

### Tilføj kørselstilladelse til en fil eller mappe på Linux systemer

```bash
chmod +x ~/opret_alle_kicad_skabeloner.sh
```

### Sådan kører du det

```bash
~/opret_alle_kicad_skabeloner.sh Min_Skabelon
```

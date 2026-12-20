
# for 4lags pcb bliver Physical stackup->Copper layers ikke ændret fra 2 til 4

Godt fanget! Årsagen er, at KiCad i .kicad_pcb-filen både gemmer kobberlagene i (layers ...) og i en separat (stackup ...)-sektion under (setup ...). Hvis (stackup ...) allerede findes i din kildeskabelon med 2 lag, overskriver den visningen i Physical Stackup, selvom (layers ...) har 4 lag.
Samtidig kan formatet i (layers ...) variere lidt mellem KiCad-versioner (f.eks. (0 "F.Cu" signal) vs. (0 "F.Cu" signal "Top")), så regex'en i det første script ramte forbi.
Her er et opdateret Python-script, der retter både (layers ...) og (stackup ...) direkte i .kicad_pcb-filerne for dine tre 4-lags skabeloner (JLCPCB_4Lag_7628, AISLER_4Lag_ENIG og PCBWay_4Lag), inklusive rigtige dielektriske lagtykkelser:

```bash
python3 - << 'PYEOF'
import os, re

base = os.path.expanduser("~/.local/share/kicad/10.0/template")

# Stackups til de tre 4-lags skabeloner (total tykkelse ~1.60 mm)
stackups = {
    "JLCPCB_4Lag_7628": """\t\t(stackup
\t\t\t(layer "F.SilkS" (type "Top Silk Screen"))
\t\t\t(layer "F.Paste" (type "Top Solder Paste"))
\t\t\t(layer "F.Mask" (type "Top Solder Mask") (thickness 0.015))
\t\t\t(layer "F.Cu" (type "copper") (thickness 0.035))
\t\t\t(layer "dielectric 1" (type "prepreg") (thickness 0.2104) (material "7628") (epsilon_r 4.4))
\t\t\t(layer "In1.Cu" (type "copper") (thickness 0.0152))
\t\t\t(layer "dielectric 2" (type "core") (thickness 1.065) (material "FR4") (epsilon_r 4.6))
\t\t\t(layer "In2.Cu" (type "copper") (thickness 0.0152))
\t\t\t(layer "dielectric 3" (type "prepreg") (thickness 0.2104) (material "7628") (epsilon_r 4.4))
\t\t\t(layer "B.Cu" (type "copper") (thickness 0.035))
\t\t\t(layer "B.Mask" (type "Bottom Solder Mask") (thickness 0.015))
\t\t\t(layer "B.Paste" (type "Bottom Solder Paste"))
\t\t\t(layer "B.SilkS" (type "Bottom Silk Screen"))
\t\t\t(copper_finish "HASL with lead")
\t\t\t(dielectric_constraints no)
\t\t)""",
    "AISLER_4Lag_ENIG": """\t\t(stackup
\t\t\t(layer "F.SilkS" (type "Top Silk Screen"))
\t\t\t(layer "F.Paste" (type "Top Solder Paste"))
\t\t\t(layer "F.Mask" (type "Top Solder Mask") (thickness 0.02))
\t\t\t(layer "F.Cu" (type "copper") (thickness 0.035))
\t\t\t(layer "dielectric 1" (type "prepreg") (thickness 0.18) (material "FR4") (epsilon_r 4.5))
\t\t\t(layer "In1.Cu" (type "copper") (thickness 0.035))
\t\t\t(layer "dielectric 2" (type "core") (thickness 1.08) (material "FR4") (epsilon_r 4.5))
\t\t\t(layer "In2.Cu" (type "copper") (thickness 0.035))
\t\t\t(layer "dielectric 3" (type "prepreg") (thickness 0.18) (material "FR4") (epsilon_r 4.5))
\t\t\t(layer "B.Cu" (type "copper") (thickness 0.035))
\t\t\t(layer "B.Mask" (type "Bottom Solder Mask") (thickness 0.02))
\t\t\t(layer "B.Paste" (type "Bottom Solder Paste"))
\t\t\t(layer "B.SilkS" (type "Bottom Silk Screen"))
\t\t\t(copper_finish "ENIG")
\t\t\t(dielectric_constraints no)
\t\t)""",
    "PCBWay_4Lag": """\t\t(stackup
\t\t\t(layer "F.SilkS" (type "Top Silk Screen"))
\t\t\t(layer "F.Paste" (type "Top Solder Paste"))
\t\t\t(layer "F.Mask" (type "Top Solder Mask") (thickness 0.015))
\t\t\t(layer "F.Cu" (type "copper") (thickness 0.035))
\t\t\t(layer "dielectric 1" (type "prepreg") (thickness 0.185) (material "7628") (epsilon_r 4.74))
\t\t\t(layer "In1.Cu" (type "copper") (thickness 0.0175))
\t\t\t(layer "dielectric 2" (type "core") (thickness 1.12) (material "FR4") (epsilon_r 4.5))
\t\t\t(layer "In2.Cu" (type "copper") (thickness 0.0175))
\t\t\t(layer "dielectric 3" (type "prepreg") (thickness 0.185) (material "7628") (epsilon_r 4.74))
\t\t\t(layer "B.Cu" (type "copper") (thickness 0.035))
\t\t\t(layer "B.Mask" (type "Bottom Solder Mask") (thickness 0.015))
\t\t\t(layer "B.Paste" (type "Bottom Solder Paste"))
\t\t\t(layer "B.SilkS" (type "Bottom Silk Screen"))
\t\t\t(copper_finish "HASL with lead")
\t\t\t(dielectric_constraints no)
\t\t)""",
}

def replace_or_insert_stackup(pcb_text, new_stackup):
    idx = pcb_text.find("(stackup")
    if idx != -1:
        # Find den matchende slutparentes for hele (stackup ...) blokken
        depth = 0
        end_idx = idx
        for i in range(idx, len(pcb_text)):
            if pcb_text[i] == "(":
                depth += 1
            elif pcb_text[i] == ")":
                depth -= 1
                if depth == 0:
                    end_idx = i + 1
                    break
        return pcb_text[:idx] + new_stackup.lstrip("\t") + pcb_text[end_idx:]
    else:
        # Hvis der ikke var en (stackup ...) blok i forvejen, indsæt den lige efter (setup
        return pcb_text.replace("(setup\n", "(setup\n" + new_stackup + "\n", 1)

for folder, stackup_block in stackups.items():
    pcb_file = os.path.join(base, folder, f"{folder}.kicad_pcb")
    if not os.path.isfile(pcb_file):
        print(f"Fandt ikke: {pcb_file}")
        continue

    with open(pcb_file, "r", encoding="utf-8") as f:
        pcb = f.read()

    # 1. Sørg for at In1.Cu og In2.Cu findes i (layers ...)
    if '"In1.Cu"' not in pcb:
        pcb = re.sub(
            r'(\(\s*0\s+"F\.Cu"[^\n]*\))',
            r'\1\n\t\t(1 "In1.Cu" signal)\n\t\t(2 "In2.Cu" signal)',
            pcb,
            count=1
        )

    # 2. Opdater/indsæt den fulde 4-lags (stackup ...) blok i (setup ...)
    pcb = replace_or_insert_stackup(pcb, stackup_block)

    with open(pcb_file, "w", encoding="utf-8") as f:
        f.write(pcb)
    print(f"Opdateret 4-lags stackup og lag i {folder}.kicad_pcb")
PYEOF
```

### Sådan tjekker du det bagefter

Kør kommandoen i terminalen, åbn derefter en af de tre 4-lags .kicad_pcb-filer i KiCad 10, og gå ind under **File → Board Setup → Board Stackup → Physical Stackup**. Nu står **Copper layers** på 4, og både F.Cu, In1.Cu, In2.Cu, B.Cu samt de tre dielektriske lag og tykkelser er udfyldt automatisk.


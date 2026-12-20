# install KiCad på Ubuntu med PPA ikke Appimages

## Installerer du KiCad via med PPA på Linux

```bash
sudo add-apt-repository --yes ppa:kicad/kicad-10.0-releases
```

```bash
sudo apt update
```

```bash
sudo apt install --install-recommends kicad
```

## Automatiserede opretrelse af kicad-skabeloner automatiserede

### Her oprettes KiCad Template for JLCPCB, AISLER & PCBWay for 2 og 4 Lags PCB
  
#### Net Classes, som oprettes med script

1. Default
2. Power_300mA
3. Power_1A
4. Power_5A
5. RF_50 (50 Ω Single-Ended)
6. USB_90R (90 Ω Differential Pair)

### Overblik over dine strømklasser (ved 1 oz / 35 µm ydre kobber)

* Power_300mA (0.35 mm bane): Op til ca. 0,3 A – 0,5 A (perfekt til sensorer, logikforsyning og små hjælpekredsløb).
* Power (0.50 – 0.60 mm bane): Op til ca. 1,0 A – 1,5 A (god allround-forsyningsbane til f.eks. 3,3 V / 5 V hovedrails, ESP32/Wi-Fi-spidser eller mindre motorer som TB6612FNG ved normal last).
* Power_5A (2.50 mm bane + 5 vias): Op til 5,0 A (hovedindgang, kraftige motorer, relæ- eller LED-rails).

#### En vigtig tommelfingerregel ved 4-lags print

* På 4-lags print hos f.eks. JLCPCB er de indre kobberlag (In1.Cu og In2.Cu) ofte kun 0,5 oz (17,5 µm) – altså halvt så tykke som de ydre lag. Hvis du trækker en Power-bane på 0.50 mm på et indre lag i stedet for et ydre lag, bør du derfor regne med ca. det halve i strømkapacitet (ca. 0,6 A – 0,8 A) – eller bruge et helt kobberplan (zone) på det indre lag i stedet for en enkelt bane.

### Script:  opret_alle_kicad_skabeloner.sh

* [Her er script til oprettelse af filen: opret_alle_kicad_skabeloner.sh ](./automatiserede_script_kicad_skabeloner.md)
  * [Her kan filen opret_alle_kicad_skabeloner.sh hentes](./opret_alle_kicad_skabeloner.sh)
* Tilføj kørselstilladelse til en fil eller mappe på Linux systemer
  * chmod +x ~/opret_alle_kicad_skabeloner.sh
* Sådan kører du det scriptet
  * ~/opret_alle_kicad_skabeloner.sh <Min_Skabelon>

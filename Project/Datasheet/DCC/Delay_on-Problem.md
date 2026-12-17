# Delay_on Problem ved sporbesat

## når man filter delay on til 100ms, vil der så komme en on signal da dcc heletiden skifter polaritet

Ja, der vil komme et stabilt ON-signal, fordi den ene halvdel af DCC-bølgen varer omkring 58 til 100 mikrosekunder (µs), hvilket er tusind gange kortere end dit filter på 100 millisekunder (ms).

Men du peger på et helt centralt punkt ved DCC-strømfølere, som man skal håndtere rigtigt i både hardware og ESPHome:

Hvad sker der fysisk med optokobleren?

Når DCC-signalet skifter polaritet (ca. 5.000 til 8.000 gange i sekundet):

* Hvis du bruger en enkelt optokobler (DC-input): Tænder lysdioden kun på den ene halvdel af DCC-signalet (50 % af tiden). ESP32'eren vil derfor se et hurtigt pulserende signal (firkantbølge på 5–8 kHz).
* Problemet med delayed_on: 100ms uden udglatning: I ESPHome kræver delayed_on: 100ms, at signalet er uafbrudt højt/lavt i hele 100 ms. Hvis signalet blinker af og på 8.000 gange i sekundet, bliver timeren nulstillet hver gang, og sensoren vil aldrig gå i ON.

Sådan løser du det (2 sikre metoder)

### 1. Løsningen i Hardware (Bedst og renest)

Sæt en lille kondensator (f.eks. 100 nF til 1 µF) parallelt over udgangen på optokobleren (mellem ESP32'erens GPIO-pin og GND), eller brug en AC-optokobler (f.eks. LTV-814 / PC814), som har to lysdioder indbygget modsat hinanden.
* Kondensatoren "sluger" de korte pauser på 58 µs, mens DCC-signalet vender, så ESP32'eren ser et helt glat, uafbrudt ON-signal.
* Derefter virker delayed_on: 100ms præcis efter hensigten.

### 2. Løsningen direkte i ESPHome (Uden ekstra komponenter)

Hvis du ikke sætter en kondensator på, kan du i stedet bruge ESPHomes delayed_off til at glatte de 8 kHz ud, og derefter bruge en template-sensor til dit 100 ms forsinkelsesfilter:

```yaml
binary_sensor:
  # 1. Rå indgang fra optokobleren (udglatter DCC-frekvensen)
  - platform: gpio
    id: spor1_raw
    internal: true
    pin:
      number: GPIO32
      mode:
        input: true
        pullup: true
      inverted: true
    filters:
      - delayed_off: 10ms  # Brobygger de 0,1 ms pauser når DCC vender polaritet

  # 2. Selve sensoren til dit sikringsanlæg i Home Assistant
  - platform: template
    name: "Spor 1 - Besat"
    device_class: occupancy
    lambda: |-
      return id(spor1_raw).state;
    filters:
      - delayed_on: 100ms    # Nu får den et helt uafbrudt signal i 100ms
      - delayed_off: 1500ms  # Holder sporet besat ved dårlig kontakt
```

(Bemærk: Hvis du bruger færdige moduler som Lenz LB101, er denne udglatning allerede bygget ind i selve modulet, så der kommer et rent, konstant signal ud).

Hvis du vil have et præcist diagram til strømføleren, så lad mig vide:

* Om du bygger selv med løse komponenter (dioder, optokobler, kondensator)
* Eller om du bruger færdige moduler som Lenz LB101

## Det her er noget vrøvl

***Ja, der vil komme et stabilt ON-signal, fordi den ene halvdel af DCC-bølgen varer omkring 58 til 100 mikrosekunder (µs), hvilket er tusind gange kortere end dit filter på 100 millisekunder (ms).***

**Du har helt ret** – den første sætning i mit forrige svar var forkert og modsatte sig selv.

Hvis DCC-signalet skifter polaritet hvert 58–100 µs, og du ikke har udglattet det i hardware eller kode først, vil et rent delayed_on: 100ms **aldrig** udløse et ON-signal. Det vil blive nulstillet hver eneste gang polariteten vender (hvert 0,058 ms), så sensoren vil bare forblive på OFF hele tiden.

### Den korrekte sammenhæng er:

* Uden udglatning + delayed_on: 100ms: **Sensoren går aldrig i ON**, fordi signalet blinker af og på i mikrosekunder og konstant nulstiller 100 ms-timeren.
* Med udglatning først (kondensator i hardware eller delayed_off: 10ms på en rå sensor): Først her har du et stabilt ON-signal, som du derefter kan køre gennem et delayed_on: 100ms filter.

Beklager den klodsede formulering i starten af svaret – din observation var fuldstændig skarp.

Skal vi tage udgangspunkt i hardware-udglatning med en kondensator (som er mest skånsomt for ESP32'erens CPU ved mange sporafsnit), eller foretrækker du at køre det rent i ESPHome-koden?


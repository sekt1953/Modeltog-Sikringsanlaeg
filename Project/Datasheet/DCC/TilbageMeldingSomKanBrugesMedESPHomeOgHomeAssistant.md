# Tilbage melding som kan bruges med ESPHome og Home Assistant

## jeg vil gerne have tilbage melding som kan bruges med ESPHome og Home Assistant da jeg bruger det til at lave sikringsanlæg

Den bedste og sikreste løsning til et sikringsanlæg i Home Assistant er at bruge strømfølere (DCC occupancy detectors) med indbygget optokobler, som sender et rent digitalt signal direkte ind på en ESP32 med ESPHome.

Da Lenz' egen RS-bus er proprietær og ikke er understøttet direkte i ESPHome, bør du gå uden om RS-bussen og i stedet aflæse sporbesættelsen direkte via strømforbrug eller reed-kontakter.

### 1. Hardware: Sådan detekterer du toget (og beskytter din ESP32)

DCC-strømmen i skinnerne er en højfrekvent vekselspænding på ca. 14–16V. Hvis den rammer en ESP32, brænder den af med det samme. Derfor skal der altid være galvanisk adskillelse (optokobler).
Her er de to bedste metoder:

* Metode A: Købte DCC-strømfølere (Anbefales til driftssikkerhed)
  * Brug moduler som Lenz LB101 eller endnu billigere alternativer som DCC-EX / DIY strømfølere med optokobler (f.eks. fra Tams Elektronik, Blücher eller færdige 4/8-kanals moduler til modeljernbane).
  * Sådan virker det: Du fører den ene leder (f.eks. J) fra boosteren gennem strømføleren og videre ud til dit isolerede meldeafsnit. Når et tog (eller en vogn med modstand på akslen) kører ind i afsnittet, trækker det strøm, og optokobleren på modulet slutter forbindelsen på udgangen.
* Metode B: Hjemmebygget strømføler (Billigst ved mange afsnit)
  * Du kan bygge dine egne detektorer med 4 anti-parallelle dioder (f.eks. 1N4007) i serie med J-ledningen og en optokobler (f.eks. PC817 eller LTV-817) koblet hen over dioderne med en lille formodstand (ca. 100–220 Ohm).
  * Når toget trækker strøm, opstår et spændingsfald på ca. 1,4V over dioderne, hvilket tænder lysdioden inde i optokobleren og sender signal til ESP32'eren.

Vigtigt om isolering: For hvert enkelt meldeafsnit, du vil have i Home Assistant, skal du lave et isoleringsgab på den ene skinne (J) – præcis som ved almindelig tilbagemelding. Alle meldeafsnit under samme booster deler den samme K-skinne.

### 2. Forbindelse til ESP32 og ESPHome

Når du bruger optokoblere på dine strømfølere, er tilslutningen til din ESP32 helt simpel og sikker:

1. Forbind Emitter (GND) på optokobleren til GND på din ESP32.
2. Forbind Collector (Udgang) på optokobleren til en ledig GPIO-pin på din ESP32 (f.eks. GPIO32, GPIO33, GPIO25, GPIO26).
3. Har du mange sporafsnit? Brug en MCP23017 I/O-expander via I²C-bussen på ESP32'eren. Den giver dig 16 ekstra indgange per chip, og du kan koble op til 8 chips på samme ESP32 (128 sporafsnit i alt).

#### Eksempel på ESPHome-kode

I din ESPHome YAML-konfiguration opsætter du hver indgang som en binary_sensor. Da DCC-signalet kan give korte udfald ved snavsede hjul, er det afgørende for et sikringsanlæg at lægge et lille filter (delayed_off) ind, så sporet ikke melder "frit" i et splitsekund, mens toget kører:

```yaml
binary_sensor:
  - platform: gpio
    name: "Spor 1 - Indkørsel"
    pin:
      number: GPIO32
      mode:
        input: true
        pullup: true
      inverted: true
    device_class: occupancy
    filters:
      - delayed_on: 50ms    # Undgår falske meldinger fra støj
      - delayed_off: 500ms  # Holder sporet besat i 0,5 sek. ved dårlig hjulkontakt
```

### 3. Fordele ved denne opsætning til dit sikringsanlæg

* Uafhængig af boostere: Fordi strømføleren sidder mellem den enkelte booster og det lokale sporafsnit, er det helt ligegyldigt, hvor mange Lenz-boostere du har, så længe ESP32'eren aldrig får elektrisk forbindelse (fælles stel) med selve skinnerne.
* Lynhurtig reaktion i Home Assistant: Via ESPHome API'et opdateres status i Home Assistant på få millisekunder, hvilket gør det ideelt til at låse sporskifter, stille signaler på rødt og styre togveje i realtid.
* Modstand på sidste vogn: Husk at sætte modstandslak eller en SMD-modstand (ca. 10–15 kΩ) på akslen af den bagerste vogn i dine togstammer, så dit sikringsanlæg kan se, hvis en vogn bliver tabt ude på strækningen.

Hvis du vil have et konkret diagram eller hjælp til opsætningen, kan du fortælle mig:

* Hvor mange meldeafsnit du planlægger at have i alt
* Om du vil bygge strømfølerne selv eller foretrækker færdige moduler (som f.eks. Lenz LB101)
* Hvordan du styrer dine sporskifter og signaler (om de også kører over ESPHome/relæer eller via Lenz DCC-dekodere)

## jeg vil have sporbesat melding tilbage med kun en vogn på et sporafsnit, i dag bruger vi en 2k2 ohm modstand over vogn aksler

Når du bruger 2,2 kΩ (2k2) modstande på dine vogne, trækker en enkelt vogn omkring 6–7 mA (ved 14–16V DCC). Det kræver en følsom strømføler, der reagerer på strømme ned til 1–3 mA.

Både Lenz LB101 og den hjemmebyggede diode/optokobler-løsning virker helt fint med 2k2 Ω modstande – her er, hvordan du sikrer 100 % stabil detektering:

### 1. Beregning af strøm med 2k2 Ω

* Ved en typisk DCC-spænding fra Lenz på ca. 15V giver en 2,2 kΩ modstand en strøm på:
\(\frac{15\text{\ V}}{2200\ \Omega }\approx 6,8\text{\ mA}\)
* Lenz LB101 reagerer allerede fra ca. 1–2 mA, så den registrerer en enkelt vogn med 2k2 Ω uden problemer.

### 2. Den optimale DIY-strømføler til 2k2 Ω (6,8 mA)

Hvis du bygger strømfølerne selv, skal du være opmærksom på, at en almindelig optokobler (som PC817) kræver ca. 1,1V–1,2V over sin interne lysdiode for at tænde, og helst omkring 2–5 mA gennem lysdioden for at trække udgangen sikkert ned.

* Brug 4 dioder (2 i serie hver vej): To standard siliciumdioder (f.eks. 1N4007 eller 1N5404) i serie giver et spændingsfald på ca. 1,4V (0,7V + 0,7V) – selv ved meget lave strømme som 6,8 mA.
* Brug en høj-følsom optokobler (Darlington eller høj CTR): Vælg en PC817C / PC817D (høj forstærkning) eller endnu bedre en LTV-817C eller EL817C.
* Brug en lav formodstand til optokobleren: Sæt en 100 Ω modstand i serie med optokoblerens indgang. Ved 1,4V spændingsfald over dioderne giver det ca. 2–3 mA gennem optokobleren, hvilket er rigeligt til at trække en ESP32-indgang sikkert ned til GND (0V).

### 3. Vigtig tilpasning i ESPHome til en enkelt vogn

En enkelt vogn har kun ét akselpar med modstand og vejer ikke meget. Det gør den langt mere følsom over for mikroskopisk snavs på skinnerne end et tungt lokomotiv.

I dit sikringsanlæg bør du derfor øge delayed_off i ESPHome til 1,5–2 sekunder på dine meldeafsnit. Så undgår du, at sikringsanlægget tror, sporet er frit, hvis vognen hopper et øjeblik over en skinnesamling eller et hjertestykke.

```yaml
binary_sensor:
  - platform: gpio
    name: "Spor 1 - Besat"
    pin:
      number: GPIO32
      mode:
        input: true
        pullup: true
      inverted: true
    device_class: occupancy
    filters:
      - delayed_on: 100ms     # Filtrerer elektrisk støj væk
      - delayed_off: 1500ms   # Holder sporet besat i 1,5 sek. ved snavsede hjul
```

### 4. Bonus-tip: Pas på varmeudvikling ved 2k2 Ω

En 2,2 kΩ modstand ved 15V afsætter ca. 0,1 Watt (15 V × 0,0068 A = 0,102 W).

* Bruger du almindelige 0,25W (1/4 W) eller SMD 1206 modstande, er der ingen problemer.
* Bruger du helt små SMD 0603 / 0805 modstande på plastaksler, kan de blive lune ved længere tids stilstand på anlægget – men ved 2k2 Ω er det normalt helt uproblematisk.

Hvis du vil gå videre med opsætningen, kan du fortælle mig:

* Om du vil bygge strømfølerne selv (så kan jeg give dig en komplet komponentliste og et simpelt diagram) eller bruge Lenz LB101
* Hvor mange sporafsnit du skal have tilbagemelding fra i alt
* Om du også vil køre sporskifter og signaler via ESPHome, så vi kan kigge på sammenkoblingen til sikringsanlægget

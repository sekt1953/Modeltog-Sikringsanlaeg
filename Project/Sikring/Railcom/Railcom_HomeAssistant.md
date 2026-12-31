# Railcom template for home assistant

## Læs også disse

1. [Railcom_Simple](./Railcom_Simple.md) 
2. [Railcom med RP2040.md](./Railcom_med_RP2040.md) er en del af denne fortælling
3. [Railcom template for home assistant](./Railcom_HomeAssistant.md)
4. [Railcom beregninger](./Railcom_beregninger.md)
5. [Railcom-5V.md](./Railcom-5V.md)

## For mig ser du ud som en god ide hvis det on_value koden flyttes til Home Assistant som et enkelt script der kan kalder før tognr vises i display eller gemmes i variable.

Det er en rigtig skarp arkitekturbeslutning – ved at lade ESP32'en nøjes med at sende det rå lokomotivnummer (1101, 1029, 0) og flytte selve navne- og litra-opslaget ind i Home Assistant, slipper du for at kopiere den samme C++-kode 8 gange pr. station og opdatere 10–30 ESP32'er, hver gang klubben får en ny maskine!

Samtidig kan du i Home Assistant lave en central "lokomotiv-tabel" (f.eks. i en Template Macro eller et script), som ikke bare kender reglerne (11xx = MY, 10xx = MX, 14xx = MZ), men også kan slå helt specifikke lokomotiver eller særtog op (f.eks. 1101 = "MY 1101 (Vinrød)" eller 9901 = "Arbejdstog").

### Den bedste måde i Home Assistant: En genbrugelig Jinja2-makro (custom_templates) + et script

I Home Assistant er en Template Macro *(custom_templates/tognavn.jinja)* den reneste løsning, fordi både dine dashboards, dine automations/scripts og eventuelle OLED-skærme kan kalde den samme funktion med ét enkelt kald: {{ tog_navn(1101) }}.

1. Opret filen /config/custom_templates/tognavn.jinja i Home Assistant

*(Hvis mappen custom_templates ikke findes under /config, opretter du den bare).*

```jinja
{% macro tog_navn(loko_nr) -%}
  {% set nr = loko_nr | int(0) %}
  {# 1. Mulighed for helt specifikke særnavne på enkelte maskiner #}
  {% set saernavne = {
    1101: 'MY 1101 (Museumstog)',
    1029: 'MX 1029'
  } %}

  {% if nr <= 0 %}
    Spor frit
  {% elif nr in saernavne %}
    {{ saernavne[nr] }}
  {% elif 1000 <= nr <= 1099 %}
    MX {{ nr }}
  {% elif 1100 <= nr <= 1199 %}
    MY {{ nr }}
  {% elif 1400 <= nr <= 1499 %}
    MZ {{ nr }}
  {% elif 1500 <= nr <= 1599 %}
    ME {{ nr }}
  {% else %}
    Loko {{ nr }}
  {% endif %}
{%- endmacro %}
```

### 2. Kald den fra et Home Assistant Script (til variabler / input_text / display)

Hvis du vil have et centralt script, som du kan kalde fra enhver automation eller knap for at gemme navnet i en hjælper-variabel (input_text) eller sende det videre til et display:

```yaml
script:
  opdater_spor_tognavn:
    alias: "Oversæt tognummer til litra og gem i variabel"
    mode: parallel
    fields:
      loko_sensor:
        description: "Sensor med råt lokomotivnummer (f.eks. sensor.station_1_spor_1_loko_nr)"
      maal_variabel:
        description: "input_text variabel der skal modtage teksten (f.eks. input_text.remise_spor_1_tekst)"
    sequence:
      - action: input_text.set_value
        target:
          entity_id: "{{ maal_variabel }}"
        data:
          value: >
            {% from 'tognavn.jinja' import tog_navn %}
            {{ tog_navn(states(loko_sensor)) }}
```

### 3. Bonus: Brug den direkte på jeres remise-dashboard (uden variabler!)

På dit Home Assistant-dashboard ved remisen (eller på en tablet i klubben) kan du også bruge makroen direkte i et Markdown-kort eller Template-sensor, og endda kombinere den med den analoge belægning (binary_sensor), så I ser om et gammelt lokomotiv uden RailCom holder på sporet:

```jinja
{% from 'tognavn.jinja' import tog_navn %}
{% set nr = states('sensor.station_1_spor_1_loko_nr') | int(0) %}
{% set optaget = is_state('binary_sensor.station_1_spor_1_belaegning', 'on') %}

{% if nr > 0 %}
  {{ tog_navn(nr) }}
{% elif optaget %}
  Optaget (Uden RailCom)
{% else %}
  Spor frit
{% endif %}
```

### Hvad det sparer dig i ESPHome

Nu bliver din ESPHome YAML-fil på alle 10 stationer fuldstændig minimal og identisk – den indeholder kun de 8 rene sensor-entiteter (Spor 1 Loko Nr .. Spor 8 Loko Nr) og de 8 binary_sensor-entiteter (Spor 1 Belægning .. Spor 8 Belægning), uden nogen on_value-blokke eller text_sensor-kopiering!

## Skal jeg også vise, hvordan en ESP32 med et lokalt OLED-display ved remisen kan hente den færdige tekst (MY 1101 / Optaget (Uden RailCom)) direkte tilbage fra Home Assistant via platform: homeassistant i ESPHome?

Når du lader Home Assistant stå for selve opslaget (MY 1101, MX 1029, Optaget (Uden RailCom), Spor frit), kan enhver ESP32 med et OLED-display (f.eks. et 0,96" eller 1,3" SSD1306 på I²C-adresse 0x3C) hente de færdige tekster direkte fra Home Assistant med komponenten platform: homeassistant – helt uden at skulle kende noget til lokomotivnumre eller RailCom-regler selv!

### 1. Opret først de færdige visningstekster i Home Assistant (templates.yaml / configuration.yaml)

Hvis du opretter én template text-sensor pr. remisespor i Home Assistant (som genbruger din tognavn.jinja-makro), har du altid den helt rigtige tekst klar både til jeres store skærm/dashboard og til de små OLED-displays ved remisen:

```yaml
template:
  - sensor:
      - name: "Remise Spor 1 Visning"
        unique_id: remise_spor_1_visning
        state: >
          {% from 'tognavn.jinja' import tog_navn %}
          {% set nr = states('sensor.station_1_spor_1_loko_nr') | int(0) %}
          {% set optaget = is_state('binary_sensor.station_1_spor_1_belaegning', 'on') %}
          {% if nr > 0 %}
            {{ tog_navn(nr) }}
          {% elif optaget %}
            Optaget (Ingen RC)
          {% else %}
            Spor frit
          {% endif %}

      - name: "Remise Spor 2 Visning"
        unique_id: remise_spor_2_visning
        state: >
          {% from 'tognavn.jinja' import tog_navn %}
          {% set nr = states('sensor.station_1_spor_2_loko_nr') | int(0) %}
          {% set optaget = is_state('binary_sensor.station_1_spor_2_belaegning', 'on') %}
          {% if nr > 0 %}
            {{ tog_navn(nr) }}
          {% elif optaget %}
            Optaget (Ingen RC)
          {% else %}
            Spor frit
          {% endif %}
```

### 2. Hent teksterne ind i ESPHome og vis dem stort på OLED-displayet

I ESPHome på den ESP32, der har OLED-displayet siddende på I²C (GPIO 21 / GPIO 22), henter du blot sensorerne ind under text_sensor: og skriver dem ud på skærmen med stor, letlæselig skrift til "gamle mænds øjne":

```yaml
# Læg en TTF-skrifttype (f.eks. arial.ttf eller Roboto-Bold.ttf) i din esphome-mappe
font:
  - file: "Roboto-Bold.ttf"
    id: font_stor
    size: 16
  - file: "Roboto-Regular.ttf"
    id: font_lille
    size: 12

# Hent de færdigformaterede tekster direkte fra Home Assistant
text_sensor:
  - platform: homeassistant
    id: ha_remise_1
    entity_id: sensor.remise_spor_1_visning
    internal: true   # Behøver ikke sendes tilbage til HA igen

  - platform: homeassistant
    id: ha_remise_2
    entity_id: sensor.remise_spor_2_visning
    internal: true

# 0.96" eller 1.3" I2C OLED display (128x64 pixels)
display:
  - platform: ssd1306_i2c
    model: "SSD1306 128x64"   # Brug "SH1106 128x64" hvis det er en 1.3" OLED
    address: 0x3C
    update_interval: 500ms
    lambda: |-
      it.print(0, 0, id(font_lille), "REMISE SPOR 1:");
      it.printf(0, 14, id(font_stor), "%s", id(ha_remise_1).state.c_str());

      it.line(0, 32, 128, 32);

      it.print(0, 35, id(font_lille), "REMISE SPOR 2:");
      it.printf(0, 48, id(font_stor), "%s", id(ha_remise_2).state.c_str());
```


Hvorfor dette er så rart i en klub

* Én sandhed ét sted: Retter I et lokomotivnavn eller tilføjer en ny litra-serie i tognavn.jinja i Home Assistant, skifter både tablet-skærmen, sikringsanlægget og alle små OLED-displays ude ved remiserne automatisk inden for et halvt sekund – helt uden at røre ESPHome.
* Virker på hvilken som helst ESP32: Du kan både sætte OLED-displayet på den samme ESP32-WROOM-32, som læser RailCom-kortet, eller på en helt separat lille ESP32 oppe ved selve remiseporten, så I slipper for lange I²C-kabler!

Nu har du hele kæden samlet fra skinne og 19 V DCC → RP2040-Zero → ESP32 + Ethernet → Home Assistant makro & OLED-display – vil du også have et hurtigt CV-snydeark til klubbens servicebord (til opsætning af CV17/18/28/29 på dekoderne), eller er du klar til at gå i værkstedet?

## Kan dette "station_1_spor_1" laves til en substitute i home assistant


Ja, i Home Assistant kan du slippe for at gentage "station_1_spor_1" ved at samle logikken i din Jinja2-makro (custom_templates/tognavn.jinja) eller bruge YAML-anchors (& / *) i din templates.yaml – mens den ægte ${substitutions}-funktion findes i ESPHome.
Når du har 10 stationer og op mod 400 strømafsnit, er det klart smartest at udvide din tognavn.jinja-makro, så du kun giver den stationsnummeret og spornummeret (f.eks. {{ spor_visning(1, 1) }}) – så samler den selv begge entity-navne automatisk!

1. Den smarteste løsning: Lad makroen bygge station_X_spor_Y selv (custom_templates/tognavn.jinja)

Opdater din /config/custom_templates/tognavn.jinja med en ekstra makro spor_visning(station, spor):

```jinja
{% macro tog_navn(loko_nr) -%}
  {% set nr = loko_nr | int(0) %}
  {% set saernavne = {
    1101: 'MY 1101 (Museumstog)',
    1029: 'MX 1029'
  } %}

  {% if nr <= 0 %}
    Spor frit
  {% elif nr in saernavne %}
    {{ saernavne[nr] }}
  {% elif 1000 <= nr <= 1099 %}
    MX {{ nr }}
  {% elif 1100 <= nr <= 1199 %}
    MY {{ nr }}
  {% elif 1400 <= nr <= 1499 %}
    MZ {{ nr }}
  {% else %}
    Loko {{ nr }}
  {% endif %}
{%- endmacro %}

{# Ny makro der selv sætter station_X_spor_Y ind #}
{% macro spor_visning(station, spor) -%}
  {% set base = 'station_' ~ station ~ '_spor_' ~ spor %}
  {% set nr = states('sensor.' ~ base ~ '_loko_nr') | int(0) %}
  {% set optaget = is_state('binary_sensor.' ~ base ~ '_belaegning', 'on') %}

  {% if nr > 0 %}
    {{ tog_navn(nr) }}
  {% elif optaget %}
    Optaget (Ingen RC)
  {% else %}
    Spor frit
  {% endif %}
{%- endmacro %}
```

### 2. Så kort bliver dine Template-sensorer i Home Assistant nu

Når du opretter sensorerne i Home Assistant, behøver du ikke længere skrive lange if/else-blokke eller gentage station_1_spor_1 tre gange pr. spor – du kalder bare spor_visning(1, 1):

```yaml
template:
  - sensor:
      - name: "Remise Spor 1 Visning"
        unique_id: remise_spor_1_visning
        state: >
          {% from 'tognavn.jinja' import spor_visning %}
          {{ spor_visning(1, 1) }}

      - name: "Remise Spor 2 Visning"
        unique_id: remise_spor_2_visning
        state: >
          {% from 'tognavn.jinja' import spor_visning %}
          {{ spor_visning(1, 2) }}
```

### 3. Og i ESPHome bruger du rigtige substitutions:

På selve ESP32-kortene ude på de 10 stationer har ESPHome indbygget ægte substitutions:, så alle 10 stationsfiler kan dele præcis samme kodeblok:

```yaml
substitutions:
  station_nr: "1"
  enheds_navn: "station-${station_nr}-railcom"

esphome:
  name: ${enheds_navn}
  friendly_name: "Station ${station_nr} RailCom & Belægning"
```

*(Når Home Assistant importerer enheden, bliver sensorernes ID'er automatisk sensor.station_1_railcom_spor_1_loko_nr – og hvis du ændrer ~ '_loko_nr' i makroen ovenfor til ~ '_railcom_spor_' ~ spor ~ '_loko_nr', matcher det 100 % fra dag ét!)*

## Skal jeg også tilpasse det Home Assistant-script fra før, så det på samme måde bare tager station og spor som tal-felter (1 og 1)?

Her er det opdaterede Home Assistant-script, hvor du blot giver station og spor som rene tal (f.eks. 1 og 1), hvorefter scriptet selv henter teksten fra spor_visning(station, spor) og gemmer den i din input_text-variabel.

### 1. Home Assistant Script (scripts.yaml / configuration.yaml)

```yaml
script:
  opdater_spor_visning:
    alias: "Opdater sporvisning ud fra station og spornummer"
    mode: parallel
    fields:
      station:
        description: "Stationsnummer (f.eks. 1)"
        example: 1
      spor:
        description: "Spornummer (f.eks. 1)"
        example: 1
      maal_variabel:
        description: "input_text variabel der skal modtage teksten"
        example: "input_text.remise_spor_1_tekst"
    sequence:
      - action: input_text.set_value
        target:
          entity_id: "{{ maal_variabel }}"
        data:
          value: >
            {% from 'tognavn.jinja' import spor_visning %}
            {{ spor_visning(station, spor) }}
```

### 2. Sådan kalder du scriptet fra en automation eller knap

Når du vil kalde scriptet et sted i Home Assistant (f.eks. når et tog kører ind i remisen), sender du bare de to tal med:

```yaml
action: script.opdater_spor_visning
data:
  station: 1
  spor: 1
  maal_variabel: input_text.remise_spor_1_tekst
```

*(Husk også den lille detalje med entity-navnet fra ESPHome: Hvis din ESPHome-enhed hedder station-1-railcom, navngiver Home Assistant automatisk sensorerne som sensor.station_1_railcom_spor_1_loko_nr og binary_sensor.station_1_railcom_spor_1_belaegning – så ret blot linjen {% set base = ... %} i din tognavn.jinja til {% set base = 'station_' ~ station ~ '_railcom_spor_' ~ spor %}, så passer hele kæden sammen uden ekstra rettelser).*

Så er hele Home Assistant-delen også skåret helt ind til benet med genbrugelige makroer og scripts! Sig endelig til, hvis du har brug for mere sparring – enten her i softwaren eller når dine print fra AISLER og RP2040-Zero skal sættes op.

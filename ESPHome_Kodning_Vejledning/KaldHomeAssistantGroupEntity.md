# Sådan kalder vi en Home Assistant group entity fra ESPHome

## Kan mcp23017_input.yaml koden ændres til ved input low at tænde  en homeassistant gruppe ?

* Ja, det kan den sagtens. Når indgangen går LOW (fordi inverted: true er sat sammen med pullup: true), registrerer ESPHome det som et on_press-event. Herfra kan du kalde Home Assistants homeassistant.turn_on-service direkte.
* For at holde koden genbrugelig på tværs af flere MCP23017-chips, kan vi bruge vars: til at give hver enkelt indgang sin egen Home Assistant gruppe-ID (f.eks. group.stue_lys).
* Her er den opdaterede løsning, hvor der også er tilføjet et kort delayed_on-filter (20 ms), så fysiske trykknapper ikke sender dobbelt-signaler ved kontaktprel.

### 1. Opdateret package-fil: packages/mcp23017_input_v2.yaml

```yaml
substitutions:
  mcp_id: "mcp23017_1"
  mcp_address: "0x20"
  i2c_id: "bus_a"
  mcp_name_prefix: "MCP1"
  # Standard tomme værdier for Home Assistant grupper
  entity_a0: ""
  entity_a1: ""
  entity_a2: ""
  entity_a3: ""
  entity_a4: ""
  entity_a5: ""
  entity_a6: ""
  entity_a7: ""
  entity_b0: ""
  entity_b1: ""
  entity_b2: ""
  entity_b3: ""
  entity_b4: ""
  entity_b5: ""
  entity_b6: ""
  entity_b7: ""

mcp23017:
  - id: ${mcp_id}
    address: ${mcp_address}
    i2c_id: ${i2c_id}

binary_sensor:
  # Port A (Pin 0-7)
  - platform: gpio
    id: "${mcp_id}_a0"
    name: "${mcp_name_prefix} A0"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 0
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_a0}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_a0}"

  - platform: gpio
    id: "${mcp_id}_a1"
    name: "${mcp_name_prefix} A1"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 1
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_a1}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_a1}"

  - platform: gpio
    id: "${mcp_id}_a2"
    name: "${mcp_name_prefix} A2"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 2
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_a2}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_a2}"

  - platform: gpio
    id: "${mcp_id}_a3"
    name: "${mcp_name_prefix} A3"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 3
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_a3}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_a3}"

  - platform: gpio
    id: "${mcp_id}_a4"
    name: "${mcp_name_prefix} A4"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 4
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_a4}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_a4}"

  - platform: gpio
    id: "${mcp_id}_a5"
    name: "${mcp_name_prefix} A5"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 5
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_a5}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_a5}"

  - platform: gpio
    id: "${mcp_id}_a6"
    name: "${mcp_name_prefix} A6"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 6
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_a6}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_a6}"

  - platform: gpio
    id: "${mcp_id}_a7"
    name: "${mcp_name_prefix} A7"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 7
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_a7}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_a7}"

  # Port B (Pin 8-15)
  - platform: gpio
    id: "${mcp_id}_b0"
    name: "${mcp_name_prefix} B0"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 8
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_b0}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_b0}"

  - platform: gpio
    id: "${mcp_id}_b1"
    name: "${mcp_name_prefix} B1"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 9
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_b1}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_b1}"

  - platform: gpio
    id: "${mcp_id}_b2"
    name: "${mcp_name_prefix} B2"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 10
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_b2}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_b2}"

  - platform: gpio
    id: "${mcp_id}_b3"
    name: "${mcp_name_prefix} B3"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 11
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_b3}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_b3}"

  - platform: gpio
    id: "${mcp_id}_b4"
    name: "${mcp_name_prefix} B4"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 12
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_b4}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_b4}"

  - platform: gpio
    id: "${mcp_id}_b5"
    name: "${mcp_name_prefix} B5"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 13
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_b5}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_b5}"

  - platform: gpio
    id: "${mcp_id}_b6"
    name: "${mcp_name_prefix} B6"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 14
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_b6}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_b6}"

  - platform: gpio
    id: "${mcp_id}_b7"
    name: "${mcp_name_prefix} B7"
    filters:
      - delayed_on: ${filters_delayed_on}
    pin:
      mcp23xxx: ${mcp_id}
      number: 15
      mode:
        input: true
        pullup: true
      inverted: true
    on_press:
      - if:
          condition:
            lambda: 'return std::string("${entity_b7}") != "";'
          then:
            - homeassistant.service:
                service: homeassistant.turn_on
                data:
                  entity_id: "${entity_b7}"
```

### 2. Sådan styrer du grupperne fra hovedfilen

I din hovedfil angiver du blot entity-ID'et for de grupper (eller lys/switches), du vil tænde under vars:. Hvis en indgang ikke skal tænde noget, udelader du den bare – så sker der ingenting ved tryk.

```yaml
packages:
  ethernet_wiz850io: !include packages/wiz850io_ethernet.yaml
  web_server: !include packages/web_server.yaml

  mcp23017_1: !include
    file: packages/mcp23017_input_v2.yaml
    vars:
      mcp_id: "mcp23017_1"
      mcp_address: "0x20"
      mcp_name_prefix: "MCP1"
      entity_a0: "group.stue_lys"
      entity_a1: "group.koekken_lys"
      entity_b0: "light.gang_gruppe"
```

### 3. Vigtig indstilling i Home Assistant

For at ESPHome må kalde services i Home Assistant (som homeassistant.turn_on), skal du give enheden tilladelse inde i Home Assistant:

1. Gå til Indstillinger -> Enheder og tjenester -> ESPHome.
2. Klik på Konfigurer (eller tandhjulet) ud for din ESP32 WIZ850io-enhed.
3. Sæt flueben i "Tillad at enheden udfører Home Assistant-handlinger" (Allow the device to perform Home Assistant actions).

#### Hvis du vil, kan vi udvide funktionen:

* Skifte fra turn_on til homeassistant.toggle, hvis trykknappen både skal kunne tænde og slukke gruppen
* Tilføje on_release, hvis gruppen skal slukke igen, så snart indgangen slipper LOW (f.eks. ved en vippekontakt eller sensor)
Sig til, hvordan kontakten skal opføre sig.


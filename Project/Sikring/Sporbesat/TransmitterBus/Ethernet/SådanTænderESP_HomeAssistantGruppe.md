# Sådan tænder en ESP en HomeAssistant Gruppe

## Kan mcp23017_input.yaml koden ændres til ved input low at tænde  en homeassistant gruppe ?

* Ja, det kan den sagtens. Når indgangen går LOW (fordi inverted: true er sat sammen med pullup: true), registrerer ESPHome det som et on_press-event. Herfra kan du kalde Home Assistants homeassistant.turn_on-service direkte.
* For at holde koden genbrugelig på tværs af flere MCP23017-chips, kan vi bruge vars: til at give hver enkelt indgang sin egen Home Assistant gruppe-ID (f.eks. group.stue_lys).
* Her er den opdaterede løsning, hvor der også er tilføjet et kort delayed_on-filter (20 ms), så fysiske trykknapper ikke sender dobbelt-signaler ved kontaktprel.

### 1. Opdateret package-fil: packages/mcp23017_input.yaml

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
      - delayed_on: 20ms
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
      - delayed_on: 20ms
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
      - delayed_on: 20ms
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
      - delayed_on: 20ms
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
      - delayed_on: 20ms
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
      - delayed_on: 20ms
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
      - delayed_on: 20ms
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
      - delayed_on: 20ms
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
      - delayed_on: 20ms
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
      - delayed_on: 20ms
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
      - delayed_on: 20ms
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
      - delayed_on: 20ms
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
      - delayed_on: 20ms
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
      - delayed_on: 20ms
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
      - delayed_on: 20ms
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
      - delayed_on: 20ms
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
    file: packages/mcp23017_input.yaml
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

## on_release vil jeg gerne kalde et homeassistant script med 2 parameter

Det kan du sagtens. Når indgangen går tilbage til HIGH (slipper LOW), udløses on_release. Herfra kan du kalde et Home Assistant-script med homeassistant.action (tidligere homeassistant.service) og sende parametre med under data:.

For at holde din package fleksibel på tværs af flere MCP23017-moduler, kan vi sende scriptets navn og de to parametre med fra hovedfilen via vars:. Hvis en indgang ikke har et script angivet, springer den bare handlingen over.

### 1. Opdateret package-fil: packages/mcp23017_input.yaml

Her er filen opdateret med både on_press (tænder din gruppe) og on_release (kalder dit script med 2 parametre).

***(Bemærk: Ret param_1_navn og param_2_navn under data: til de præcise variabelnavne, dit script i Home Assistant forventer – f.eks. zone og tilstand).***

```yaml
substitutions:
  mcp_id: "mcp23017_1"
  mcp_address: "0x20"
  i2c_id: "bus_a"
  mcp_name_prefix: "MCP1"

  # Home Assistant grupper til on_press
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

  # Home Assistant scripts og parametre til on_release
  script_a0: ""
  a0_p1: ""
  a0_p2: ""
  script_a1: ""
  a1_p1: ""
  a1_p2: ""
  script_a2: ""
  a2_p1: ""
  a2_p2: ""
  script_a3: ""
  a3_p1: ""
  a3_p2: ""
  script_a4: ""
  a4_p1: ""
  a4_p2: ""
  script_a5: ""
  a5_p1: ""
  a5_p2: ""
  script_a6: ""
  a6_p1: ""
  a6_p2: ""
  script_a7: ""
  a7_p1: ""
  a7_p2: ""
  script_b0: ""
  b0_p1: ""
  b0_p2: ""
  script_b1: ""
  b1_p1: ""
  b1_p2: ""
  script_b2: ""
  b2_p1: ""
  b2_p2: ""
  script_b3: ""
  b3_p1: ""
  b3_p2: ""
  script_b4: ""
  b4_p1: ""
  b4_p2: ""
  script_b5: ""
  b5_p1: ""
  b5_p2: ""
  script_b6: ""
  b6_p1: ""
  b6_p2: ""
  script_b7: ""
  b7_p1: ""
  b7_p2: ""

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
      - delayed_on: 20ms
      - delayed_off: 20ms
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
            - homeassistant.action:
                action: homeassistant.turn_on
                data:
                  entity_id: "${entity_a0}"
    on_release:
      - if:
          condition:
            lambda: 'return std::string("${script_a0}") != "";'
          then:
            - homeassistant.action:
                action: "${script_a0}"
                data:
                  param_1_navn: "${a0_p1}"
                  param_2_navn: "${a0_p2}"
  - platform: gpio
    id: "${mcp_id}_a1"
    name: "${mcp_name_prefix} A1"
    filters:
      - delayed_on: 20ms
      - delayed_off: 20ms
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
            - homeassistant.action:
                action: homeassistant.turn_on
                data:
                  entity_id: "${entity_a1}"
    on_release:
      - if:
          condition:
            lambda: 'return std::string("${script_a1}") != "";'
          then:
            - homeassistant.action:
                action: "${script_a1}"
                data:
                  param_1_navn: "${a1_p1}"
                  param_2_navn: "${a1_p2}"
  - platform: gpio
    id: "${mcp_id}_a2"
    name: "${mcp_name_prefix} A2"
    filters:
      - delayed_on: 20ms
      - delayed_off: 20ms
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
            - homeassistant.action:
                action: homeassistant.turn_on
                data:
                  entity_id: "${entity_a2}"
    on_release:
      - if:
          condition:
            lambda: 'return std::string("${script_a2}") != "";'
          then:
            - homeassistant.action:
                action: "${script_a2}"
                data:
                  param_1_navn: "${a2_p1}"
                  param_2_navn: "${a2_p2}"

  - platform: gpio
    id: "${mcp_id}_a3"
    name: "${mcp_name_prefix} A3"
    filters:
      - delayed_on: 20ms
      - delayed_off: 20ms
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
            - homeassistant.action:
                action: homeassistant.turn_on
                data:
                  entity_id: "${entity_a3}"
    on_release:
      - if:
          condition:
            lambda: 'return std::string("${script_a3}") != "";'
          then:
            - homeassistant.action:
                action: "${script_a3}"
                data:
                  param_1_navn: "${a3_p1}"
                  param_2_navn: "${a3_p2}"

  - platform: gpio
    id: "${mcp_id}_a4"
    name: "${mcp_name_prefix} A4"
    filters:
      - delayed_on: 20ms
      - delayed_off: 20ms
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
            - homeassistant.action:
                action: homeassistant.turn_on
                data:
                  entity_id: "${entity_a4}"
    on_release:
      - if:
          condition:
            lambda: 'return std::string("${script_a4}") != "";'
          then:
            - homeassistant.action:
                action: "${script_a4}"
                data:
                  param_1_navn: "${a4_p1}"
                  param_2_navn: "${a4_p2}"

  - platform: gpio
    id: "${mcp_id}_a5"
    name: "${mcp_name_prefix} A5"
    filters:
      - delayed_on: 20ms
      - delayed_off: 20ms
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
            - homeassistant.action:
                action: homeassistant.turn_on
                data:
                  entity_id: "${entity_a5}"
    on_release:
      - if:
          condition:
            lambda: 'return std::string("${script_a5}") != "";'
          then:
            - homeassistant.action:
                action: "${script_a5}"
                data:
                  param_1_navn: "${a5_p1}"
                  param_2_navn: "${a5_p2}"

  - platform: gpio
    id: "${mcp_id}_a6"
    name: "${mcp_name_prefix} A6"
    filters:
      - delayed_on: 20ms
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
            - homeassistant.action:
                action: homeassistant.turn_on
                data:
                  entity_id: "${entity_a6}"
    on_release:
      - if:
          condition:
            lambda: 'return std::string("${script_a6}") != "";'
          then:
            - homeassistant.action:
                action: "${script_a6}"
                data:
                  param_1_navn: "${a6_p1}"
                  param_2_navn: "${a6_p2}"

  - platform: gpio
    id: "${mcp_id}_a7"
    name: "${mcp_name_prefix} A7"
    filters:
      - delayed_on: 20ms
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
            - homeassistant.action:
                action: homeassistant.turn_on
                data:
                  entity_id: "${entity_a7}"
    on_release:
      - if:
          condition:
            lambda: 'return std::string("${script_a7}") != "";'
          then:
            - homeassistant.action:
                action: "${script_a7}"
                data:
                  param_1_navn: "${a7_p1}"
                  param_2_navn: "${a7_p2}"

  # Port B (Pin 8-15)
  - platform: gpio
    id: "${mcp_id}_b0"
    name: "${mcp_name_prefix} B0"
    filters:
      - delayed_on: 20ms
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
            - homeassistant.action:
                action: homeassistant.turn_on
                data:
                  entity_id: "${entity_b0}"
    on_release:
      - if:
          condition:
            lambda: 'return std::string("${script_b0}") != "";'
          then:
            - homeassistant.action:
                action: "${script_b0}"
                data:
                  param_1_navn: "${b0_p1}"
                  param_2_navn: "${b0_p2}"

  - platform: gpio
    id: "${mcp_id}_b1"
    name: "${mcp_name_prefix} B1"
    filters:
      - delayed_on: 20ms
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
            - homeassistant.action:
                action: homeassistant.turn_on
                data:
                  entity_id: "${entity_b1}"
    on_release:
      - if:
          condition:
            lambda: 'return std::string("${script_b1}") != "";'
          then:
            - homeassistant.action:
                action: "${script_b1}"
                data:
                  param_1_navn: "${b1_p1}"
                  param_2_navn: "${b1_p2}"

  - platform: gpio
    id: "${mcp_id}_b2"
    name: "${mcp_name_prefix} B2"
    filters:
      - delayed_on: 20ms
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
            - homeassistant.action:
                action: homeassistant.turn_on
                data:
                  entity_id: "${entity_b2}"
    on_release:
      - if:
          condition:
            lambda: 'return std::string("${script_b2}") != "";'
          then:
            - homeassistant.action:
                action: "${script_b2}"
                data:
                  param_1_navn: "${b2_p1}"
                  param_2_navn: "${b2_p2}"

  - platform: gpio
    id: "${mcp_id}_b3"
    name: "${mcp_name_prefix} B3"
    filters:
      - delayed_on: 20ms
      - delayed_off: 20ms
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
            - homeassistant.action:
                action: homeassistant.turn_on
                data:
                  entity_id: "${entity_b3}"
    on_release:
      - if:
          condition:
            lambda: 'return std::string("${script_b3}") != "";'
          then:
            - homeassistant.action:
                action: "${script_b3}"
                data:
                  param_1_navn: "${b3_p1}"
                  param_2_navn: "${b3_p2}"
  - platform: gpio
    id: "${mcp_id}_b4"
    name: "${mcp_name_prefix} B4"
    filters:
      - delayed_on: 20ms
      - delayed_off: 20ms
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
            - homeassistant.action:
                action: homeassistant.turn_on
                data:
                  entity_id: "${entity_b4}"
    on_release:
      - if:
          condition:
            lambda: 'return std::string("${script_b4}") != "";'
          then:
            - homeassistant.action:
                action: "${script_b4}"
                data:
                  param_1_navn: "${b4_p1}"
                  param_2_navn: "${b4_p2}"
  - platform: gpio
    id: "${mcp_id}_b5"
    name: "${mcp_name_prefix} B5"
    filters:
      - delayed_on: 20ms
      - delayed_off: 20ms
    pin:
mcp23xxx: ${mcp_id}
number: 13
mode:
input: true
pullup: true
inverted: true
on_press:
	* if:
condition:
lambda: 'return std::string("${entity_b5}") != "";'
then:
- homeassistant.action:
action: homeassistant.turn_on
data:
entity_id: "${entity_b5}"
on_release:
	* if:
condition:
lambda: 'return std::string("${script_b5}") != "";'
then:
- homeassistant.action:
action: "${script_b5}"
data:
param_1_navn: "${b5_p1}"
param_2_navn: "${b5_p2}"
* platform: gpio
id: "${mcp_id}_b6"
name: "${mcp_name_prefix} B6"
filters:
	* delayed_on: 20ms
	* delayed_off: 20ms
pin:
mcp23xxx: ${mcp_id}
number: 14
mode:
input: true
pullup: true
inverted: true
on_press:
	* if:
condition:
lambda: 'return std::string("${entity_b6}") != "";'
then:
- homeassistant.action:
action: homeassistant.turn_on
data:
entity_id: "${entity_b6}"
on_release:
	* if:
condition:
lambda: 'return std::string("${script_b6}") != "";'
then:
- homeassistant.action:
action: "${script_b6}"
data:
param_1_navn: "${b6_p1}"
param_2_navn: "${b6_p2}"
* platform: gpio
id: "${mcp_id}_b7"
name: "${mcp_name_prefix} B7"
filters:
  - delayed_on: 20ms
  - delayed_off: 20ms
pin:
mcp23xxx: ${mcp_id}
number: 15
mode:
input: true
pullup: true
inverted: true
on_press:
	* if:
condition:
lambda: 'return std::string("${entity_b7}") != "";'
then:
- homeassistant.action:
action: homeassistant.turn_on
data:
entity_id: "${entity_b7}"
on_release:
	* if:
condition:
lambda: 'return std::string("${script_b7}") != "";'
then:
- homeassistant.action:
action: "${script_b7}"
data:
param_1_navn: "${b7_p1}"
param_2_navn: "${b7_p2}"
```

### 2. Opsætning i din hovedfil (`esp32-wiz850io.yaml`)

Her angiver du blot de relevante variabler under `vars:` for de indgange, du vil bruge:

```yaml
packages:
  ethernet_wiz850io: !include packages/wiz850io_ethernet.yaml
  web_server: !include packages/web_server.yaml

  mcp23017_1: !include
    file: packages/mcp23017_input.yaml
    vars:
      mcp_id: "mcp23017_1"
      mcp_address: "0x20"
      mcp_name_prefix: "MCP1"
      
      # Pin A0: Tænder gruppe ved tryk, kører script med 2 parametre ved slip
      entity_a0: "group.stue_lys"
      script_a0: "script.mit_release_script"
      a0_p1: "stue"
      a0_p2: "sluk_forsinket"

      # Pin A1: Tænder kun gruppe (intet script ved slip)
      entity_a1: "group.koekken_lys"
```
Hvis du vil, kan jeg indsætte dine rigtige feltnavne direkte i koden, hvis du oplyser:

* De præcise navne på de to parametre i dit Home Assistant-script (i stedet for param_1_navn og param_2_navn)
* Om parametre er tekst, tal eller boolean

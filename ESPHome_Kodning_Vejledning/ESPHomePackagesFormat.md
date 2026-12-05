# ESPHome Packages format

## hvis jeg har substitutions i packages-filen vil de blive overskrevet af substitutions i hovedfilen ?

* Ja, det vil de. **Hovedfilen vinder altid og overskriver** de værdier, der står i package-filen.

### Det giver dig det bedste fra begge verdener

* Hvis du beholder dem i begge filer: Værdierne i packages/wiz850io_ethernet.yaml fungerer som standardværdier (fallback). Hvis du på en fremtidig ESP32-enhed ikke skriver nogen eth_... pins i hovedfilen, bruger den automatisk standarderne fra pakken.
* Hvis du skriver dem i hovedfilen: Så overskriver hovedfilen pakkens værdier for præcis de pins, du angiver – også selvom de har præcis samme navn og værdi.

### Eksempel på hvordan det virker i praksis

* Hvis pakken har **eth_cs: GPIO16**, og du i hovedfilen skriver **eth_cs: GPIO5**, så **kompilerer ESPHome koden med GPIO5**.
* Hvis du sletter eth_cs fra hovedfilen, falder den tilbage på GPIO16.
* Du kan altså trygt lade substitutions blive stående i packages/wiz850io_ethernet.yaml som en sikkerhedsnet-standard, og samtidig have dem stående i din hovedfil for overblikkets skyld.

### Filstrukturen for Home Assistant & ESPHome med Packages

```text
config
  ├─ esphome
  │    ├─ packages
  │    │    ├─ wiz850io_ethernet.yaml
  │    │    ├─ web_server.yaml
  │    │    ├─ mcp23017_input.yaml
  │    │    ├─ dsb_lyssignal_2lys.yaml
  │    │    ├─ dsb_dvaerg_2lys.yaml
  │    │    ├─ dsb_dvaerg_3lys.yaml
  │    │    └─ dsb_vingesignal_2arm.yaml
  │    │
  │    ├─ esp32-wiz850io.yaml
  │    │
  │    └─ secrets.yaml
  ├─ tts
  │    ├─ 
  │    └─
  ├─ www
  │    ├─ 
  │    └─
  ├─ automations.yaml
  ├─ configuration.yaml
  ├─ scenes.yaml
  ├─ scripts.yaml
  └─ secrets.yaml
```

## 1. Package-filen: packages/wiz850io_ethernet.yaml

* Denne fil indeholder standardværdier (substitutions) for dine pins samt selve ethernet-konfigurationen. 
* Fordi substitutions ligger i pakken, fungerer de som standardværdier, du stadig kan overskrive i dine enhedsfiler, hvis et projekt bruger andre pins.

```yaml
substitutions:
  eth_clk: GPIO18
  eth_mosi: GPIO23
  eth_miso: GPIO19
  eth_cs: GPIO16
  eth_interrupt: GPIO4
  eth_reset: GPIO25

ethernet:
  type: w5500
  clk_pin: ${eth_clk}
  mosi_pin: ${eth_mosi}
  miso_pin: ${eth_miso}
  cs_pin: ${eth_cs}
  interrupt_pin: ${eth_interrupt}
  reset_pin: ${eth_reset}
```

## 2a. Tilføj til din secrets.yaml

* Åbn din secrets.yaml-fil (ligger i samme mappe som dine enhedsfiler) og tilføj disse to linjer:

```yaml
web_server_username: "admin"
web_server_password: "1234567890"
```

## 2b. Ny package-fil: packages/web_server.yaml

* Opret denne fil i din packages-mappe. 
* Den indeholder standardværdier og selve konfigurationen for web-serveren.

```yaml
substitutions:
  web_port: "80"

web_server:
  port: ${web_port}
  version: 3
  include_internal: true
  auth:
    username: !secret web_server_username
    password: !secret web_server_password
  local: true
```

### Hvorfor denne løsning er smart ?

* Én samlet adgangskode: Hvis du en dag vil skifte adgangskoden til web-serveren på alle dine ESPHome-enheder på én gang, skal du kun rette den ét sted (i secrets.yaml) og gen-flashe enhederne.
* Ingen ændringer i hovedfilen: Din esp32-wiz850io.yaml skal ikke røres, da den allerede indlæser packages/web_server.yaml.

## 3. Opdateret package-fil: packages/mcp23017_input_v1.yaml

* Her er pakken klargjort til at modtage variabler udefra.
* Jeg har også tilføjet id: på hver indgang, så ESPHome altid kan kende forskel på dem internt.

```yaml
substitutions:
  mcp_id: "mcp23017_1"
  mcp_address: "0x20"
  i2c_id: "bus_a"
  mcp_name_prefix: "MCP1"

mcp23017:
  - id: ${mcp_id}
    address: ${mcp_address}
    i2c_id: ${i2c_id}

binary_sensor:
  # Port A (Pin 0-7)
  - platform: gpio
    id: "${mcp_id}_a0"
    name: "${mcp_name_prefix} A0"
    pin:
      mcp23xxx: ${mcp_id}
      number: 0
      mode:
        input: true
        pullup: true
      inverted: true

  - platform: gpio
    id: "${mcp_id}_a1"
    name: "${mcp_name_prefix} A1"
    pin:
      mcp23xxx: ${mcp_id}
      number: 1
      mode:
        input: true
        pullup: true
      inverted: true

  - platform: gpio
    id: "${mcp_id}_a2"
    name: "${mcp_name_prefix} A2"
    pin:
      mcp23xxx: ${mcp_id}
      number: 2
      mode:
        input: true
        pullup: true
      inverted: true

  - platform: gpio
    id: "${mcp_id}_a3"
    name: "${mcp_name_prefix} A3"
    pin:
      mcp23xxx: ${mcp_id}
      number: 3
      mode:
        input: true
        pullup: true
      inverted: true

  - platform: gpio
    id: "${mcp_id}_a4"
    name: "${mcp_name_prefix} A4"
    pin:
      mcp23xxx: ${mcp_id}
      number: 4
      mode:
        input: true
        pullup: true
      inverted: true

  - platform: gpio
    id: "${mcp_id}_a5"
    name: "${mcp_name_prefix} A5"
    pin:
      mcp23xxx: ${mcp_id}
      number: 5
      mode:
        input: true
        pullup: true
      inverted: true

  - platform: gpio
    id: "${mcp_id}_a6"
    name: "${mcp_name_prefix} A6"
    pin:
      mcp23xxx: ${mcp_id}
      number: 6
      mode:
        input: true
        pullup: true
      inverted: true

  - platform: gpio
    id: "${mcp_id}_a7"
    name: "${mcp_name_prefix} A7"
    pin:
      mcp23xxx: ${mcp_id}
      number: 7
      mode:
        input: true
        pullup: true
      inverted: true

  # Port B (Pin 8-15)
  - platform: gpio
    id: "${mcp_id}_b0"
    name: "${mcp_name_prefix} B0"
    pin:
      mcp23xxx: ${mcp_id}
      number: 8
      mode:
        input: true
        pullup: true
      inverted: true

  - platform: gpio
    id: "${mcp_id}_b1"
    name: "${mcp_name_prefix} B1"
    pin:
      mcp23xxx: ${mcp_id}
      number: 9
      mode:
        input: true
        pullup: true
      inverted: true

  - platform: gpio
    id: "${mcp_id}_b2"
    name: "${mcp_name_prefix} B2"
    pin:
      mcp23xxx: ${mcp_id}
      number: 10
      mode:
        input: true
        pullup: true
      inverted: true

  - platform: gpio
    id: "${mcp_id}_b3"
    name: "${mcp_name_prefix} B3"
    pin:
      mcp23xxx: ${mcp_id}
      number: 11
      mode:
        input: true
        pullup: true
      inverted: true

  - platform: gpio
    id: "${mcp_id}_b4"
    name: "${mcp_name_prefix} B4"
    pin:
      mcp23xxx: ${mcp_id}
      number: 12
      mode:
        input: true
        pullup: true
      inverted: true

  - platform: gpio
    id: "${mcp_id}_b5"
    name: "${mcp_name_prefix} B5"
    pin:
      mcp23xxx: ${mcp_id}
      number: 13
      mode:
        input: true
        pullup: true
      inverted: true

  - platform: gpio
    id: "${mcp_id}_b6"
    name: "${mcp_name_prefix} B6"
    pin:
      mcp23xxx: ${mcp_id}
      number: 14
      mode:
        input: true
        pullup: true
      inverted: true

  - platform: gpio
    id: "${mcp_id}_b7"
    name: "${mcp_name_prefix} B7"
    pin:
      mcp23xxx: ${mcp_id}
      number: 15
      mode:
        input: true
        pullup: true
      inverted: true
```

## Hovedfil: esp32-wiz850io.yaml

* Nu indlæses både Ethernet, Web Server & Sporbesat under packages:.

```yaml
substitutions:
  # esphome
  esphome_name: "esp32-wiz850io"
  esphome_friendly_name: "ESP32 WIZ850io"

  # I2C Port settings  
  i2c_sda: "21"
  i2c_scl: "22"
  i2c_scan: "true"
  i2c_id: "bus_a"
  i2c_frequency: "100kHz"

  # Kablet Ethernet via WIZ850io (W5500) - Wi-Fi er automatisk slukket
  # GPIO 0, 2, 5, 12 og 15 er helt uberørte
  eth_clk: GPIO18
  eth_mosi: GPIO23
  eth_miso: GPIO19
  eth_cs: GPIO16
  eth_interrupt: GPIO4
  eth_reset: GPIO25

packages:
  ethernet_wiz850io: !include packages/wiz850io_ethernet.yaml
  web_server: !include packages/web_server.yaml

  # Første MCP23017 (16 indgange på adresse 0x20)
  mcp23017_1: !include
    file: packages/mcp23017_input_v1.yaml
    vars:
      mcp_id: "mcp23017_1"
      mcp_address: "0x20"
      mcp_name_prefix: "MCP1"

  # Anden MCP23017 (16 indgange på adresse 0x21)
  mcp23017_2: !include
    file: packages/mcp23017_input_v1.yaml
    vars:
      mcp_id: "mcp23017_2"
      mcp_address: "0x21"
      mcp_name_prefix: "MCP2"

esphome:
  name: ${esphome_name}
  friendly_name: ${esphome_friendly_name}

esp32:
  board: esp32dev
  framework:
    type: esp-idf

i2c:
  - id: ${i2c_id}
    sda: ${i2c_sda}
    scl: ${i2c_scl}
    scan: ${i2c_scan}  
    frequency: ${i2c_frequency}
    
logger:

api:
  encryption:
    key: !secret api_key_omjk

ota:
  - platform: esphome
    encryption:

# 1 stk. switch (udgang) på GPIO 2 (LED D2)
switch:
  - platform: gpio
    pin: GPIO2
    name: "Switch 1"
    id: switch_1
    restore_mode: ALWAYS_OFF  # Sikrer at udgangen starter slukket (LOW) ved opstart
    
button:
  - platform: restart
    name: "Genstart ESP32 WIZ850io"
```

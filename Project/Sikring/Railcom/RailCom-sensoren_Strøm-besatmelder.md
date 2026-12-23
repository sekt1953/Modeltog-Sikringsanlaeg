# kombinerer RailCom-sensoren med en almindelig strøm-besatmelder

## Hvordan du omskriver railcom_sensor.h til en moderne ESPHome External Component, hvis din ESPHome-version melder fejl på platform: custom

I nyere versioner af ESPHome er platform: custom blevet fjernet helt og erstattet af External Components. En lokal External Component er heldigvis meget nem at lave, og den gør faktisk din YAML-fil meget pænere og mere genbrugelig på tværs af flere ESP32'ere i dit sikringsanlæg.

Du skal oprette en lille mappe med tre filer i din ESPHome-konfigurationsmappe (f.eks. /config/esphome/components/railcom/).

### Mappestruktur

Opret følgende filer under /config/esphome/:

```ascii
/config/esphome/
├── sikringsanlaeg-node-1.yaml
└── components/
    └── railcom/
        ├── __init__.py
        ├── sensor.py
        ├── railcom.h
        └── railcom.cpp
```

### 1. components/railcom/__init__.py

Denne fil fortæller ESPHome, at der findes en komponent ved navn railcom, som bruger UART.

```python
import esphome.codegen as cg
import esphome.config_validation as cv
from esphome.components import uart
from esphome.const import CONF_ID

DEPENDENCIES = ["uart"]

railcom_ns = cg.esphome_ns.namespace("railcom")
RailComComponent = railcom_ns.class_(
    "RailComComponent", cg.Component, uart.UARTDevice
)

CONFIG_SCHEMA = (
    cv.Schema(
        {
            cv.GenerateID(): cv.declare_id(RailComComponent),
        }
    )
    .extend(cv.COMPONENT_SCHEMA)
    .extend(uart.UART_DEVICE_SCHEMA)
)

async def to_code(config):
    var = cg.new_Pvariable(config[CONF_ID])
    await cg.register_component(var, config)
    await uart.register_uart_device(var, config)
```

### 2. components/railcom/sensor.py

Denne fil opretter selve sensor:-platformen, så du kan skrive platform: railcom direkte i din YAML.

```python
import esphome.codegen as cg
import esphome.config_validation as cv
from esphome.components import sensor
from esphome.const import ICON_TRAIN
from . import railcom_ns, RailComComponent

CONF_RAILCOM_ID = "railcom_id"

CONFIG_SCHEMA = sensor.sensor_schema(
    icon=ICON_TRAIN,
    accuracy_decimals=0,
).extend(
    {
        cv.GenerateID(CONF_RAILCOM_ID): cv.use_id(RailComComponent),
    }
)

async def to_code(config):
    parent = await cg.get_variable(config[CONF_RAILCOM_ID])
    var = await sensor.new_sensor(config)
    cg.add(parent.set_loco_address_sensor(var))
```

### 3. components/railcom/railcom.h

Header-filen for C++-klassen.

```cpp
#pragma once

#include "esphome/core/component.h"
#include "esphome/components/uart/uart.h"
#include "esphome/components/sensor/sensor.h"

namespace esphome {
namespace railcom {

class RailComComponent : public Component, public uart::UARTDevice {
 public:
  void set_loco_address_sensor(sensor::Sensor *s) { loco_address_sensor_ = s; }

  void setup() override;
  void loop() override;

 protected:
  sensor::Sensor *loco_address_sensor_{nullptr};

  uint8_t addr_high_{0};
  uint8_t addr_low_{0};
  bool has_high_{false};
  bool has_low_{false};
  uint16_t current_address_{0};
  uint32_t last_byte_time_{0};
  uint32_t last_valid_read_{0};
  uint8_t ch1_buffer_[2];
  uint8_t ch1_index_{0};
};

}  // namespace railcom
}  // namespace esphome
```

### 4. components/railcom/railcom.cpp

Selve afkodningslogikken (identisk med før, men nu i moderne ESPHome-struktur).

```cpp
#include "railcom.h"
#include "esphome/core/hal.h"

namespace esphome {
namespace railcom {

static const uint8_t DECODE_TABLE[256] = {
  0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,
  0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0x3F,0xFF,0xFF,0xFF,0x3E,0xFF,0x3D,0x3C,0xFF,
  0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0x3B,0xFF,0xFF,0xFF,0x3A,0xFF,0x39,0x38,0xFF,
  0xFF,0xFF,0xFF,0x37,0xFF,0x36,0x35,0xFF,0xFF,0x34,0x33,0xFF,0x32,0xFF,0xFF,0xFF,
  0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0x31,0xFF,0xFF,0xFF,0x30,0xFF,0x2F,0x2E,0xFF,
  0xFF,0xFF,0xFF,0x2D,0xFF,0x2C,0x2B,0xFF,0xFF,0x2A,0x29,0xFF,0x28,0xFF,0xFF,0xFF,
  0xFF,0xFF,0xFF,0x27,0xFF,0x26,0x25,0xFF,0xFF,0x24,0x23,0xFF,0x22,0xFF,0xFF,0xFF,
  0xFF,0x21,0x20,0xFF,0x1F,0xFF,0xFF,0xFF,0x1E,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,
  0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0x1D,0xFF,0xFF,0xFF,0x1C,0xFF,0x1B,0x1A,0xFF,
  0xFF,0xFF,0xFF,0x19,0xFF,0x18,0x17,0xFF,0xFF,0x16,0x15,0xFF,0x14,0xFF,0xFF,0xFF,
  0xFF,0xFF,0xFF,0x13,0xFF,0x12,0x11,0xFF,0xFF,0x10,0x0F,0xFF,0x0E,0xFF,0xFF,0xFF,
  0xFF,0x0D,0x0C,0xFF,0x0B,0xFF,0xFF,0xFF,0x0A,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,
  0xFF,0xFF,0xFF,0x09,0xFF,0x08,0x07,0xFF,0xFF,0x06,0x05,0xFF,0x04,0xFF,0xFF,0xFF,
  0xFF,0x03,0x02,0xFF,0x01,0xFF,0xFF,0xFF,0x00,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,
  0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,
  0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF
};

void RailComComponent::setup() {
  if (this->loco_address_sensor_ != nullptr) {
    this->loco_address_sensor_->publish_state(0);
  }
}

void RailComComponent::loop() {
  while (this->available()) {
    uint8_t raw_byte = this->read();
    uint32_t now = micros();

    if (now - this->last_byte_time_ > 400) {
      this->ch1_index_ = 0;
    }
    this->last_byte_time_ = now;

    if (this->ch1_index_ < 2) {
      this->ch1_buffer_[this->ch1_index_++] = raw_byte;

      if (this->ch1_index_ == 2) {
        uint8_t val1 = DECODE_TABLE[this->ch1_buffer_[0]];
        uint8_t val2 = DECODE_TABLE[this->ch1_buffer_[1]];

        if (val1 < 64 && val2 < 64) {
          uint16_t datagram = ((uint16_t) val1 << 6) | val2;
          uint8_t msg_id = (datagram >> 8) & 0x0F;
          uint8_t payload = datagram & 0xFF;

          if (msg_id == 1) {
            this->addr_high_ = payload;
            this->has_high_ = true;
          } else if (msg_id == 2) {
            this->addr_low_ = payload;
            this->has_low_ = true;
          }

          if (this->has_high_ && this->has_low_) {
            uint16_t new_address = 0;
            if ((this->addr_high_ & 0xC0) == 0xC0) {
              new_address = ((uint16_t) (this->addr_high_ & 0x3F) << 8) | this->addr_low_;
            } else {
              new_address = this->addr_low_ & 0x7F;
            }

            this->last_valid_read_ = millis();

            if (new_address != this->current_address_ && new_address > 0) {
              this->current_address_ = new_address;
              if (this->loco_address_sensor_ != nullptr) {
                this->loco_address_sensor_->publish_state(this->current_address_);
              }
            }

            this->has_high_ = false;
            this->has_low_ = false;
          }
        }
      }
    }
  }

  if (this->current_address_ != 0 && (millis() - this->last_valid_read_ > 1500)) {
    this->current_address_ = 0;
    if (this->loco_address_sensor_ != nullptr) {
      this->loco_address_sensor_->publish_state(0);
    }
  }
}

}  // namespace railcom
}  // namespace esphome
```

### 5. Din opdaterede YAML-fil (sikringsanlaeg-node-1.yaml)

Nu kan du bruge platform: railcom direkte i YAML uden lambda eller custom:

```yaml
esphome:
  name: sikringsanlaeg-node-1

esp32:
  board: esp32dev
  framework:
    type: esp-idf # Virker nu med både esp-idf og arduino!

logger:
  baud_rate: 115200

api:
  encryption:
    key: "DIN_API_NØGLE"

ota:
  - platform: esphome

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

# Indlæs din lokale External Component
external_components:
  - source:
      type: local
      path: components

# De to hardware-UART'er
uart:
  - id: railcom_uart_1
    rx_pin:
      number: GPIO16
      inverted: false
    baud_rate: 250000
    rx_buffer_size: 256

  - id: railcom_uart_2
    rx_pin:
      number: GPIO17
      inverted: false
    baud_rate: 250000
    rx_buffer_size: 256

# Opret selve RailCom-komponenterne (én pr. UART)
railcom:
  - id: rc_blok_1
    uart_id: railcom_uart_1
  - id: rc_blok_2
    uart_id: railcom_uart_2

# Loko-nummer sensorer i Home Assistant
sensor:
  - platform: railcom
    railcom_id: rc_blok_1
    name: "Blok 1 Loko Nummer"
    id: blok1_loko

  - platform: railcom
    railcom_id: rc_blok_2
    name: "Blok 2 Loko Nummer"
    id: blok2_loko

# Automatiske besat-meldere
binary_sensor:
  - platform: template
    name: "Blok 1 RailCom Besat"
    device_class: occupancy
    lambda: |-
      return id(blok1_loko).state > 0;

  - platform: template
    name: "Blok 2 RailCom Besat"
    device_class: occupancy
    lambda: |-
      return id(blok2_loko).state > 0;
```

En ekstra fordel ved denne løsning er, at den nu også virker med esp-idf frameworket (som ESPHome anbefaler frem for Arduino til ESP32 i dag).

Hvis du vil gå et skridt videre med dit sikringsanlæg i Home Assistant, kan vi se på:

Hvordan du kombinerer RailCom-sensoren med en almindelig strøm-besatmelder, så efterløbende vogne uden dekoder holder blokken besatEn Home Assistant template / kort-opsætning, der oversætter loko-nummeret til tognavn og billede på din sporplan
Hvad vil du helst kigge på?

## Hvordan du kombinerer RailCom-sensoren med en almindelig strøm-besatmelder, så efterløbende vogne uden dekoder holder blokken besat

Den bedste måde at kombinere dem på i et sikringsanlæg er at lade strøm-besatmelderen styre selve besat-meldingen, mens RailCom-sensoren kun bruges til at "låse" det seneste lokomotivnummer fast i blokken, indtil hele toget har forladt sporet.

På den måde falder lokomotivnummeret ikke tilbage på 0, så snart lokomotivet kører ind i næste blok, mens de efterløbende vogne (med modstandsaksler eller slutlys) stadig befinder sig i blokken.

### 1. Sådan kobles strøm-besatmelderen på hardwaren

Du bruger allerede en 1,5 Ω shunt-modstand (R1) i RailCom-detektoren til at måle strømmen til blokken. Du kan bygge en simpel strøm-besatmelder hen over den præcis samme modstand ved hjælp af to antiparallelle dioder og en almindelig optokobler (f.eks. PC817):

```ascii
Lenz J ────┬───────[ R1: 1.5 Ω / 2W ]───────┬────► Isoleret Skinne J (Blok)
           │                                │
           ├─────────►|─────────►|──────────┤  (2x 1N5401 dioder i serie hver vej)
           ├─────────|<─────────|<──────────┤  (Giver ca. 1,4V spændingsfald ved strøm)
           │                                │
           └───[ 100 Ω ]───► Pin 1 (Anode)  │
                               ┌────────┐   │
                               │ PC817  │   │
                             ┌─┤        ├───┘  Pin 2 (Katode)
                             │ │ (Opto) ├─ Pin 4 (Collector) ──► ESP32 GPIO 18 (INPUT_PULLUP)
                             │ └────────┘
                             └──────────── Pin 3 (Emitter)   ──► ESP32 GND

```

* **Hvorfor dioderne?** Når selv en enkelt vogn med en 10 kΩ modstandsaksel (ca. 1,5 mA) eller indvendig belysning kører ind i blokken, tvinges strømmen gennem dioderne (eller skaber spændingsfald), som tænder LED'en i PC817.
* **Tilslutning:** Pin 4 fra PC817 forbindes direkte til GPIO 18 på ESP32'eren (med intern pullup slået til i ESPHome).

### 2. Sådan kombineres logikken i ESPHome YAML

I stedet for at lade RailCom nulstille lokomotivnummeret efter 1,5 sekund, lader vi en **Global variabel** eller en **Template Sensor** i ESPHome huske det sidst sete lokomotivnummer, så længe **GPIO 18 (strøm-besatmelderen)** er aktiv.

Tilføj dette til din eksisterende sikringsanlaeg-node-1.yaml:

```yaml
# 1. Fysisk strøm-besatmelder (fanger både lokomotiver og vogne med modstandsaksel)
binary_sensor:
  - platform: gpio
    id: blok1_stroem_besat
    name: "Blok 1 Besat"
    device_class: occupancy
    pin:
      number: GPIO18
      mode:
        input: true
        pullup: true
      inverted: true   # PC817 trækker benet lavt (GND), når der er tog på sporet
    filters:
      # 500 ms forsinkelse på 'off', så kortvarige strømsvigt fra beskidte hjul ikke frigiver blokken!
      - delayed_off: 500ms
    on_release:
      # Når HELE toget (inkl. sidste vogn) har forladt blokken, nulstilles loko-nummeret
      then:
        - globals.set:
            id: blok1_gemt_loko
            value: '0'

# 2. Variabel der husker lokomotivet, mens vognene ruller igennem
globals:
  - id: blok1_gemt_loko
    type: int
    restore_value: no
    initial_value: '0'

# 3. Rå RailCom-sensor (opdaterer den gemte variabel, når et loko kører ind)
sensor:
  - platform: railcom
    railcom_id: rc_blok_1
    id: blok1_railcom_raa
    internal: true   # Skjul den rå sensor i Home Assistant, så du kun ser den "smarte" herunder
    on_value:
      then:
        - if:
            condition:
              lambda: 'return x > 0;'
            then:
              - globals.set:
                  id: blok1_gemt_loko
                  value: !lambda 'return (int)x;'

  # 4. Den færdige "Sikringsanlægs-sensor" til Home Assistant
  - platform: template
    name: "Blok 1 Loko Nummer"
    id: blok1_loko_endelig
    icon: "mdi:train"
    accuracy_decimals: 0
    update_interval: 250ms
    lambda: |-
      return id(blok1_gemt_loko);
```

### Hvad du opnår i dit sikringsanlæg med denne opsætning

1. **Lokomotivet kører ind i Blok 1:** Strøm-besatmelderen (Blok 1 Besat) skifter øjeblikkeligt til ON, og RailCom aflæser f.eks. loko 1101 og gemmer det i Blok 1 Loko Nummer.
2. **Lokomotivet kører videre ind i Blok 2, mens 5 godsvogne stadig er i Blok 1:** RailCom i Blok 1 mister kontakten til dekoderen, men fordi modstandsakslerne på vognene stadig holder GPIO18 aktiv, bliver Blok 1 Besat stående på ON, og Blok 1 Loko Nummer viser stadig 1101.
3. **Sidste vogn forlader Blok 1:** Efter 500 ms (delayed_off) skifter Blok 1 Besat til OFF, og Blok 1 Loko Nummer nulstilles automatisk til 0.
4. **Hvad hvis en løs vogn tabes i blokken?** Hvis en vogn uden lokomotiv efterlades i blokken, melder Blok 1 Besat stadig ON (sikkerhed i orden!), mens Blok 1 Loko Nummer står på 0, så du i Home Assistant kan se, at sporet er spærret af hensatte vogne.
Hvis du vil bygge videre på logikken i Home Assistant, kan vi se på:
Hvordan du laver en Home Assistant sporplan (Picture Elements / SVG), der farver sporet rødt ved besat og viser lokomotivets navn og billede automatiskHvordan du håndterer sporskifter og togveje (interlocking) direkte i ESPHome, så sporskifter låses, så snart en blok melder besat
Hvilken del vil du helst tage fat på?
AI-svar kan indeholde fejl. Få flere oplysninger

## jeg bruger esp32-s3 wroom-1U N16R8

Med en ESP32-S3-WROOM-1U N16R8 har du masser af hukommelse (16 MB Flash / 8 MB PSRAM) og fuld GPIO-fleksibilitet til dit sikringsanlæg, men du skal ændre både board-typen og dine GPIO-pins i ESPHome, fordi pin-layoutet er helt anderledes end på en klassisk ESP32.

På en ESP32-S3 N16R8 (med Octal PSRAM) er GPIO 35, 36 og 37 internt optaget af PSRAM'en og må aldrig bruges! Til gengæld har ESP32-S3 hele 3 hardware-UART'er (UART0, UART1, UART2) samt indbygget USB-JTAG/Serial, så du har alle 3 hardware-UART'er fri til RailCom-detektorer, hvis du vil.

### Anbefalede GPIO-pins til ESP32-S3-WROOM-1U N16R8

Brug disse helt sikre, frie pins (ingen konflikt med strapping-pins, USB eller Octal PSRAM):

* Blok 1 RailCom RX (UART1): GPIO 16
* Blok 1 Strøm-besatmelder: GPIO 17
* Blok 2 RailCom RX (UART2): GPIO 18
* Blok 2 Strøm-besatmelder: GPIO 8
* Blok 3 RailCom RX (UART0): GPIO 9 (valgfrit – hvis du vil have 3 blokke på én S3)
* Blok 3 Strøm-besatmelder: GPIO 10

***(Undgå GPIO 0, 3, 45, 46 da det er strapping-pins, GPIO 19 & 20 som er USB D-/D+, samt GPIO 35–37 som er Octal PSRAM).***

Opdateret ESPHome YAML til ESP32-S3 N16R8 (2 blokke med RailCom + Besatmelder)

Her er din fulde konfiguration tilpasset ESP32-S3 N16R8 med både RailCom-låsning og strøm-besatmelder for 2 blokke:

```yaml
esphome:
  name: sikringsanlaeg-node-1

esp32:
  board: esp32-s3-devkitc-1
  variant: esp32s3
  flash_size: 16MB
  framework:
    type: esp-idf

# Aktiverer de 8 MB Octal PSRAM på N16R8-modulet
psram:
  mode: octal
  speed: 80MHz

logger:
  baud_rate: 115200
  # Bruger S3'erens indbyggede USB-port til logs, så alle 3 UART'er er frie!
  hardware_uart: USB_SERIAL_JTAG

api:
  encryption:
    key: "DIN_API_NØGLE"

ota:
  - platform: esphome

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

# Indlæser din lokale RailCom External Component
external_components:
  - source:
      type: local
      path: components

# Hardware-UART'er (250 kbps) på sikre ESP32-S3 pins
uart:
  - id: railcom_uart_1
    rx_pin:
      number: GPIO16
      inverted: false
    baud_rate: 250000
    rx_buffer_size: 256

  - id: railcom_uart_2
    rx_pin:
      number: GPIO18
      inverted: false
    baud_rate: 250000
    rx_buffer_size: 256

railcom:
  - id: rc_blok_1
    uart_id: railcom_uart_1
  - id: rc_blok_2
    uart_id: railcom_uart_2

# Variabler til at fastholde loko-nummer, mens vogne ruller igennem blokken
globals:
  - id: blok1_gemt_loko
    type: int
    restore_value: no
    initial_value: '0'
  - id: blok2_gemt_loko
    type: int
    restore_value: no
    initial_value: '0'

# Fysiske strøm-besatmeldere (PC817 optokoblere)
binary_sensor:
  - platform: gpio
    id: blok1_stroem_besat
    name: "Blok 1 Besat"
    device_class: occupancy
    pin:
      number: GPIO17
      mode:
        input: true
        pullup: true
      inverted: true
    filters:
      - delayed_off: 500ms
    on_release:
      then:
        - globals.set:
            id: blok1_gemt_loko
            value: '0'

  - platform: gpio
    id: blok2_stroem_besat
    name: "Blok 2 Besat"
    device_class: occupancy
    pin:
      number: GPIO8
      mode:
        input: true
        pullup: true
      inverted: true
    filters:
      - delayed_off: 500ms
    on_release:
      then:
        - globals.set:
            id: blok2_gemt_loko
            value: '0'

# RailCom rå-sensorer + endelige blok-sensorer til Home Assistant
sensor:
  # --- BLOK 1 ---
  - platform: railcom
    railcom_id: rc_blok_1
    id: blok1_railcom_raa
    internal: true
    on_value:
      then:
        - if:
            condition:
              lambda: 'return x > 0;'
            then:
              - globals.set:
                  id: blok1_gemt_loko
                  value: !lambda 'return (int)x;'

  - platform: template
    name: "Blok 1 Loko Nummer"
    id: blok1_loko_endelig
    icon: "mdi:train"
    accuracy_decimals: 0
    update_interval: 250ms
    lambda: |-
      return id(blok1_gemt_loko);

  # --- BLOK 2 ---
  - platform: railcom
    railcom_id: rc_blok_2
    id: blok2_railcom_raa
    internal: true
    on_value:
      then:
        - if:
            condition:
              lambda: 'return x > 0;'
            then:
              - globals.set:
                  id: blok2_gemt_loko
                  value: !lambda 'return (int)x;'

  - platform: template
    name: "Blok 2 Loko Nummer"
    id: blok2_loko_endelig
    icon: "mdi:train"
    accuracy_decimals: 0
    update_interval: 250ms
    lambda: |-
      return id(blok2_gemt_loko);
```

### Husk på spændingsniveauet på ESP32-S3

Ligesom på den almindelige ESP32 er **ESP32-S3 kun 3,3V-tolerant** på alle GPIO-ben. Sørg for at pull-up modstanden (R8: 1.5 kΩ) på udgangen af **6N137** (Pin 6) udelukkende er forbundet til ESP32-S3'erens 3V3-ben og aldrig til 5V.
Hvis du vil bygge videre på dit ESP32-S3 sikringsanlæg, kan jeg hjælpe med:
Hvordan du tilføjer en **3. RailCom-blok** på samme ESP32-S3 (da USB_SERIAL_JTAG frigør UART0)Styring af signaler og sporskifter direkte fra de samme GPIO-pins med interlocking (togvejsaflåsning) i ESPHome
Hvad vil du helst kigge på?

## En Home Assistant template / kort-opsætning, der oversætter loko-nummeret til tognavn og billede på din sporplan

Den nemmeste og mest overskuelige måde at styre hele din lokomotivflåde på i Home Assistant er at oprette én central lokomotiv-tabel (via en Template Sensor for hver blok), der oversætter det rå RailCom-nummer (1101, 1402, 3, osv.) til et tognavn og en billedsti under /local/tog/.

Så behøver du kun at opdatere listen ét sted, når du køber et nyt lokomotiv, hvorefter hele din sporplan automatisk viser både navn og billede.

### 1. Læg dine togbilleder i Home Assistant

Opret en mappe under din Home Assistant config-mappe (f.eks. via Samba eller File Editor):

* Sti på serveren: /config/www/tog/
* Læg dine billeder heri med lokomotivets adresse som filnavn (f.eks. 1101.png, 1402.png, 3.png), samt et standardbillede (ukendt.png og et gennemsigtigt tom.png på 1x1 pixel til når blokken er fri).
* I Home Assistant tilgås filer i /config/www/tog/ altid via URL'en /local/tog/1101.png.

### 2. Opret Template Sensor i Home Assistant (configuration.yaml)

Tilføj denne konfiguration til din configuration.yaml (eller i din templates.yaml, hvis du har delt konfigurationsfilen op). Den laver en sensor sensor.blok_1_tog, der både har tognavnet som tekst og billedstien som attribut:

```yaml
template:
  - sensor:
      - name: "Blok 1 Tog"
        unique_id: blok_1_tog
        icon: mdi:train
        state: >
          {% set loko = states('sensor.blok_1_loko_nummer') | int(0) %}
          {% set besat = is_state('binary_sensor.blok_1_besat', 'on') %}
          {% set navne = {
            3: 'DSB MY 1101',
            1101: 'DSB MY 1101',
            1402: 'DSB MZ 1402',
            2005: 'DSB ME 1505',
            4010: 'DSB IC3 Sæt 10'
          } %}
          {% if not besat %}
            Fri
          {% elif loko in navne %}
            {{ navne[loko] }}
          {% elif loko > 0 %}
            Ukendt Loko ({{ loko }})
          {% else %}
            Hensatte vogne
          {% endif %}
        attributes:
          entity_picture: >
            {% set loko = states('sensor.blok_1_loko_nummer') | int(0) %}
            {% set besat = is_state('binary_sensor.blok_1_besat', 'on') %}
            {% set kendte = [3, 1101, 1402, 2005, 4010] %}
            {% if not besat %}
              /local/tog/tom.png
            {% elif loko in kendte %}
              /local/tog/{{ loko }}.png
            {% else %}
              /local/tog/ukendt.png
            {% endif %}
```

***(Genstart Home Assistant eller klik på Udviklerværktøjer → YAML → Skabelonenheder for at aktivere sensoren).***

### 3. Vis toget på din sporplan (Picture Elements-kort)

På dit dashboard tilføjer du et Picture Elements-kort (Billedelementer) med din sporplan som baggrundsbillede (/local/sporplan.png).

Her indsætter du to elementer oven på Blok 1: et billede af lokomotivet og et tekstskilt med tognavnet (som kun vises, når blokken er besat):

```yaml
type: picture-elements
image: /local/sporplan.png
elements:
  # 1. Selve billedet af lokomotivet på sporet
  - type: image
    entity: sensor.blok_1_tog
    state_image:
      "Fri": /local/tog/tom.png
      "Hensatte vogne": /local/tog/vogne.png
      "DSB MY 1101": /local/tog/1101.png
      "DSB MZ 1402": /local/tog/1402.png
      "DSB ME 1505": /local/tog/2005.png
      "DSB IC3 Sæt 10": /local/tog/4010.png
    style:
      top: 42%
      left: 30%
      width: 10%
      pointer-events: none

  # 2. Tekst-boks (tognummer-skilt) lige under/over sporet
  - type: conditional
    conditions:
      - entity: binary_sensor.blok_1_besat
        state: "on"
    elements:
      - type: state-label
        entity: sensor.blok_1_tog
        style:
          top: 47%
          left: 30%
          color: "#ffffff"
          background-color: "#b71c1c"
          border: "1px solid #ff8a80"
          border-radius: 4px
          padding: "2px 6px"
          font-size: 11px
          font-weight: bold
```

### Sådan ser det ud i drift på din sporplan

* Når Blok 1 er fri (off): tom.png gør billedfeltet usynligt, og det røde tognummer-skilt er helt skjult via conditional-kortet.
* Når DSB MY 1101 kører ind: Billedet af MY-lokomotivet dukker op direkte på sporet ved top: 42%, left: 30%, og under det tænder et rødt sikringsanlægs-skilt med teksten DSB MY 1101.
* Når kun godsvogne holder i blokken: Skiltet skifter til Hensatte vogne, så du straks kan se, at blokken er spærret uden trækkraft.

Hvis du vil bygge videre på sporplanen i Home Assistant, kan vi se på:

Hvordan du laver røde/grønne sporafsnit (SVG / farveskift) på sporplanen, der skifter farve automatisk ved besat blok og indlagt togvejHvordan du styrer sporskifter og signaler med interlocking (togvejsaflåsning) direkte i ESPHome, så en togvej ikke kan stilles ind i en besat blok
Hvad vil du helst kigge på?

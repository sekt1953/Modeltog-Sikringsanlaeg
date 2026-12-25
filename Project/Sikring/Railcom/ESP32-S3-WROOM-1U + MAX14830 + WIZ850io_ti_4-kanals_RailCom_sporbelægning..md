## Her er en samlet, nøglefærdig projektdokumentation i ren Markdown, der forener dit hardware-design og din ESPHome-konfiguration for ESP32-S3-WROOM-1U + MAX14830 + WIZ850io til 4-kanals RailCom og sporbelægning.

Projektdokumentation: 4-Kanals RailCom & Sporbelægningsdetektor (LAN)

### 1. Systemarkitektur & Signalvej

Systemet er opdelt i to galvanisk adskilte domæner for at beskytte ESP32-S3 og netværket mod fejlstrømme fra modeljernbanen:

1. DCC-Side (Galvanisk adskilt, GND1 / VCC1 = 5V):
   * Lokal strømforsyning: Halvbølge-ensrettet via SK13 fra DCC K-ledningen med GND1 låst fast på DCC J-ledningen (centralside), reguleret ned til 5V af en MCP1792 LDO.
   * Belægningsmåling: Spændingsfaldet over fire 1,5 Ω shunts driver en 4-kanals AC-optokobler (ILQ621GB-X017T).
   * RailCom-detektering: Under DCC-cutouttet forstærkes RailCom-strømpulsen (~45 mV over 1,5 Ω) af en LM339 komparator (med 15 mV tærskel-offset) og sendes gennem en 4-kanals digital isolator (ISO7740FDBQR) ved 250.000 baud.
2. Controller-Side (GND2 / 3.3V):
   * MAX14830ETM+ (SPI2): Modtager de 4 samtidige 250 kbps UART-strømme i hver sin 128-byte RX FIFO-buffer (klokket af et 4,000 MHz krystal for 0,00 % baudrate-fejl) og giver samlet besked til ESP32-S3 via én hardware-interrupt pin (IRQ).
   * WIZ850io (SPI3): Leverer kablet Ethernet (W5500) til Home Assistant uden Wi-Fi-udfald.
   * ESP32-S3-WROOM-1U (ESP-IDF): Kører ren ESP-IDF i ESPHome, dekoder de 3-bytes lange RailCom-adresser (ID=1 og ID=2 iht. RCN-217) og låser adressen til den analoge belægningssensor.

3. Samlet Pinout-tabel (ESP32-S3-WROOM-1U)

|ESP32-S3 Pin|Funktion|Forbundet til|Note|
|:---|:---|:---|:---|
|GPIO 4|Belægning Spor 1|ILQ621GB Collector 1|Intern pull-up + 100 nF til GND2|
|GPIO 5|Belægning Spor 2|ILQ621GB Collector 2|Intern pull-up + 100 nF til GND2|
|GPIO 6|Belægning Spor 3|ILQ621GB Collector 3|Intern pull-up + 100 nF til GND2
|GPIO 7|Belægning Spor 4|ILQ621GB Collector 4|Intern pull-up + 100 nF til GND2
|GPIO 10|MAX_CS|MAX14830 Pin 5 (CS/A0)|SPI2 Chip Select|
|GPIO 11|SPI2_MOSI|MAX14830 Pin 6 (MOSI/A1)|SPI2 Data In|
|GPIO 12|SPI2_CLK|MAX14830 Pin 4 (SCLK/SCL)|SPI2 Clock (8 MHz)|
|GPIO 13|SPI2_MISO|MAX14830 Pin 3 (MISO/SDA)|SPI2 Data Out|
|GPIO 14|MAX_INT|MAX14830 Pin 7 (IRQ)|Hardware Interrupt (10 kΩ pull-up til 3.3V)|
|GPIO 21|MAX_RST|MAX14830 Pin 8 (RST)|Hardware Reset (10 kΩ pull-up til 3.3V)|
|GPIO 38|SPI3|CLK|WIZ850io SCLK|SPI3 Ethernet Clock (20 MHz)|
|GPIO 39|SPI3|MOSI|WIZ850io MOSI|SPI3 Ethernet Data In|
|GPIO 40|SPI3|MISO|WIZ850io MISO|SPI3 Ethernet Data Out|
|GPIO 41|ETH_CS|WIZ850io SCSn|SPI3 Ethernet Chip Select|
|GPIO 42|ETH|INT|WIZ850io INTn|Ethernet Interrupt|
|GPIO 2|ETH_RST|WIZ850io RSTn|Ethernet Reset|

4. Samlet Pinout-tabel (ESP32-S3-WROOM-1U)Eksportér til Sheets

5. ESPHome Konfiguration (railcom-s3-lan.yaml)

Læg denne hovedkonfiguration i /config/esphome/railcom-s3-lan.yaml:

```yaml
esphome:
  name: railcom-s3-lan
  friendly_name: RailCom S3 LAN Detektor

esp32:
  board: esp32-s3-devkitc-1
  framework:
    type: esp-idf

external_components:
  - source:
      type: local
      path: components

logger:
api:

# 1. Kablet LAN via WIZ850io (W5500) på dedikeret SPI3-bus
ethernet:
  type: W5500
  clk_pin: GPIO38
  mosi_pin: GPIO39
  miso_pin: GPIO40
  cs_pin: GPIO41
  interrupt_pin: GPIO42
  reset_pin: GPIO2
  clock_speed: 20MHz

# 2. Dedikeret SPI2-bus til MAX14830 Quad UART
spi:
  id: max_spi_bus
  clk_pin: GPIO12
  mosi_pin: GPIO11
  miso_pin: GPIO13

# 3. Analoge belægningssensorer fra ILQ621GB-X017T
binary_sensor:
  - platform: gpio
    id: occ_spor_1
    name: "Spor 1 Belægning"
    pin:
      number: GPIO4
      mode: { input: true, pullup: true }
      inverted: true
    filters:
      - delayed_on: 50ms
      - delayed_off: 400ms

  - platform: gpio
    id: occ_spor_2
    name: "Spor 2 Belægning"
    pin:
      number: GPIO5
      mode: { input: true, pullup: true }
      inverted: true
    filters:
      - delayed_on: 50ms
      - delayed_off: 400ms

  - platform: gpio
    id: occ_spor_3
    name: "Spor 3 Belægning"
    pin:
      number: GPIO6
      mode: { input: true, pullup: true }
      inverted: true
    filters:
      - delayed_on: 50ms
      - delayed_off: 400ms

  - platform: gpio
    id: occ_spor_4
    name: "Spor 4 Belægning"
    pin:
      number: GPIO7
      mode: { input: true, pullup: true }
      inverted: true
    filters:
      - delayed_on: 50ms
      - delayed_off: 400ms

# 4. Native ESP-IDF MAX14830 RailCom-komponent (Lang adresse + belægningslås)
max14830_railcom:
  spi_id: max_spi_bus
  cs_pin: GPIO10
  irq_pin:
    number: GPIO14
    mode: { input: true, pullup: true }
  rst_pin: GPIO21
  spor_1:
    name: "RailCom Spor 1"
    icon: "mdi:train"
    occupancy_sensor: occ_spor_1
  spor_2:
    name: "RailCom Spor 2"
    icon: "mdi:train"
    occupancy_sensor: occ_spor_2
  spor_3:
    name: "RailCom Spor 3"
    icon: "mdi:train"
    occupancy_sensor: occ_spor_3
  spor_4:
    name: "RailCom Spor 4"
    icon: "mdi:train"
    occupancy_sensor: occ_spor_4
```

4. Custom Component Filer (components/max14830_railcom/)

#### __init__.py

```python
import esphome.codegen as cg
import esphome.config_validation as cv
from esphome.components import spi, text_sensor, binary_sensor
from esphome import pins
from esphome.const import CONF_ID

DEPENDENCIES = ["spi", "text_sensor"]
AUTO_LOAD = ["text_sensor"]

CONF_IRQ_PIN = "irq_pin"
CONF_RST_PIN = "rst_pin"
CONF_OCCUPANCY_SENSOR = "occupancy_sensor"
CONF_SPOR_1 = "spor_1"
CONF_SPOR_2 = "spor_2"
CONF_SPOR_3 = "spor_3"
CONF_SPOR_4 = "spor_4"

max14830_ns = cg.esphome_ns.namespace("max14830_railcom")
MAX14830RailCom = max14830_ns.class_(
    "MAX14830RailCom", cg.Component, spi.SPIDevice
)

SPOR_SCHEMA = text_sensor.text_sensor_schema().extend(
    {
        cv.Optional(CONF_OCCUPANCY_SENSOR): cv.use_id(binary_sensor.BinarySensor),
    }
)

CONFIG_SCHEMA = (
    cv.Schema(
        {
            cv.GenerateID(): cv.declare_id(MAX14830RailCom),
            cv.Required(CONF_IRQ_PIN): pins.gpio_input_pin_schema,
            cv.Required(CONF_RST_PIN): pins.gpio_output_pin_schema,
            cv.Required(CONF_SPOR_1): SPOR_SCHEMA,
            cv.Required(CONF_SPOR_2): SPOR_SCHEMA,
            cv.Required(CONF_SPOR_3): SPOR_SCHEMA,
            cv.Required(CONF_SPOR_4): SPOR_SCHEMA,
        }
    )
    .extend(cv.COMPONENT_SCHEMA)
    .extend(spi.spi_device_schema(cs_pin_required=True))
)


async def to_code(config):
    var = cg.new_Pvariable(config[CONF_ID])
    await cg.register_component(var, config)
    await spi.register_spi_device(var, config)

    irq_pin = await cg.gpio_pin_expression(config[CONF_IRQ_PIN])
    cg.add(var.set_irq_pin(irq_pin))

    rst_pin = await cg.gpio_pin_expression(config[CONF_RST_PIN])
    cg.add(var.set_rst_pin(rst_pin))

    for i, key in enumerate([CONF_SPOR_1, CONF_SPOR_2, CONF_SPOR_3, CONF_SPOR_4]):
        spor_conf = config[key]
        sens = await text_sensor.new_text_sensor(spor_conf)
        cg.add(var.set_spor_sensor(i, sens))

        if CONF_OCCUPANCY_SENSOR in spor_conf:
            occ = await cg.get_variable(spor_conf[CONF_OCCUPANCY_SENSOR])
            cg.add(var.set_occupancy_sensor(i, occ))
```

#### max14830_railcom.h

```cpp
#pragma once

#include "esphome/core/component.h"
#include "esphome/core/hal.h"
#include "esphome/components/spi/spi.h"
#include "esphome/components/text_sensor/text_sensor.h"
#include "esphome/components/binary_sensor/binary_sensor.h"

namespace esphome {
namespace max14830_railcom {

struct MAX14830Store {
  volatile bool irq_triggered{false};
  ISRInternalGPIOPin irq_pin;
  static void IRAM_ATTR gpio_intr(MAX14830Store *arg);
};

class MAX14830RailCom : public Component,
                        public spi::SPIDevice<spi::BIT_ORDER_MSB_FIRST, spi::CLOCK_POLARITY_LOW,
                                              spi::CLOCK_PHASE_LEADING, spi::DATA_RATE_8MHZ> {
 public:
  void set_irq_pin(InternalGPIOPin *pin) { this->irq_pin_ = pin; }
  void set_rst_pin(GPIOPin *pin) { this->rst_pin_ = pin; }
  void set_spor_sensor(uint8_t idx, text_sensor::TextSensor *sensor) {
    if (idx < 4) this->sensors_[idx] = sensor;
  }
  void set_occupancy_sensor(uint8_t idx, binary_sensor::BinarySensor *occ) {
    if (idx < 4) this->occ_sensors_[idx] = occ;
  }

  void setup() override;
  void loop() override;
  float get_setup_priority() const override { return setup_priority::DATA; }

 protected:
  void write_reg_(uint8_t ch, uint8_t reg, uint8_t val);
  uint8_t read_reg_(uint8_t ch, uint8_t reg);
  uint8_t decode_4to8_(uint8_t raw);
  void process_railcom_byte_(uint8_t ch, uint8_t raw, uint32_t now);

  InternalGPIOPin *irq_pin_{nullptr};
  GPIOPin *rst_pin_{nullptr};
  text_sensor::TextSensor *sensors_[4]{nullptr, nullptr, nullptr, nullptr};
  binary_sensor::BinarySensor *occ_sensors_[4]{nullptr, nullptr, nullptr, nullptr};
  MAX14830Store store_{};

  struct ChannelState {
    uint8_t nibbles[3]{0, 0, 0};
    uint8_t nibble_idx{0};
    uint8_t adr_high{0};
    bool has_high{false};
    bool was_occupied{false};
    uint16_t last_addr{0};
    uint32_t last_seen_ms{0};
  } state_[4];
};

}  // namespace max14830_railcom
}  // namespace esphome
```

#### max14830_railcom.cpp

```cpp
#include "max14830_railcom.h"
#include "esphome/core/log.h"

namespace esphome {
namespace max14830_railcom {

static const char *const TAG = "max14830_railcom";

void IRAM_ATTR MAX14830Store::gpio_intr(MAX14830Store *arg) {
  arg->irq_triggered = true;
}

void MAX14830RailCom::setup() {
  ESP_LOGCONFIG(TAG, "Initialiserer MAX14830 RailCom (ESP-IDF)...");

  this->rst_pin_->setup();
  this->rst_pin_->digital_write(false);
  delay(10);
  this->rst_pin_->digital_write(true);
  delay(10);

  this->spi_setup();
  this->irq_pin_->setup();
  this->store_.irq_pin = this->irq_pin_->to_isr();
  this->irq_pin_->attach_interrupt(MAX14830Store::gpio_intr, &this->store_, gpio::INTERRUPT_FALLING_EDGE);

  for (uint8_t ch = 0; ch < 4; ch++) {
    this->write_reg_(ch, 0x1E, 0x02);  // CLKSource: CrystalEn = 1 (4,000 MHz krystal)
    this->write_reg_(ch, 0x1B, 0x00);  // BRGConfig: 16x sampling, frac = 0
    this->write_reg_(ch, 0x1C, 0x01);  // DIVLSB = 1 (250.000 baud)
    this->write_reg_(ch, 0x1D, 0x00);  // DIVMSB = 0
    this->write_reg_(ch, 0x0B, 0x03);  // LCR: 8N1
    this->write_reg_(ch, 0x0A, 0x02);  // MODE2: Nulstil RX FIFO
    this->write_reg_(ch, 0x0A, 0x00);
    this->write_reg_(ch, 0x10, 0x00);  // FIFOTrgLvl: Trigger ved 1 byte i RX FIFO
    this->write_reg_(ch, 0x01, 0x08);  // IRQEn: Aktivér RX FIFO interrupt (RFifoTrgIEn)

    if (this->sensors_[ch] != nullptr) {
      this->sensors_[ch]->publish_state("Tomt");
    }
  }
}

void MAX14830RailCom::loop() {
  uint32_t now = millis();

  if (this->store_.irq_triggered || !this->irq_pin_->digital_read()) {
    this->store_.irq_triggered = false;
    this->read_reg_(0, 0x1F);  // Ryd GlobalIRQ

    for (uint8_t ch = 0; ch < 4; ch++) {
      uint8_t count = this->read_reg_(ch, 0x12);  // RxFIFOLvl
      while (count > 0) {
        uint8_t raw = this->read_reg_(ch, 0x00);  // RHR
        this->process_railcom_byte_(ch, raw, now);
        count--;
      }
    }
  }

  for (uint8_t ch = 0; ch < 4; ch++) {
    bool is_occupied = (this->occ_sensors_[ch] != nullptr) ? this->occ_sensors_[ch]->state : true;

    if (!is_occupied) {
      if (this->state_[ch].last_addr != 0 || this->state_[ch].was_occupied) {
        this->state_[ch].last_addr = 0;
        this->state_[ch].nibble_idx = 0;
        this->state_[ch].has_high = false;
        this->state_[ch].was_occupied = false;
        if (this->sensors_[ch] != nullptr) {
          this->sensors_[ch]->publish_state("Tomt");
        }
      }
    } else {
      if (!this->state_[ch].was_occupied && this->state_[ch].last_addr == 0) {
        this->state_[ch].was_occupied = true;
        if (this->sensors_[ch] != nullptr) {
          this->sensors_[ch]->publish_state("Belagt");
        }
      }
    }
  }
}

uint8_t MAX14830RailCom::decode_4to8_(uint8_t raw) {
  switch (raw) {
    case 0xAC: return 0x00; case 0xAA: return 0x01;
    case 0xA9: return 0x02; case 0xA5: return 0x03;
    case 0xA3: return 0x04; case 0xA6: return 0x05;
    case 0x9C: return 0x06; case 0x9A: return 0x07;
    case 0x99: return 0x08; case 0x95: return 0x09;
    case 0x93: return 0x0A; case 0x96: return 0x0B;
    case 0x8E: return 0x0C; case 0x8D: return 0x0D;
    case 0x8B: return 0x0E; case 0x74: return 0x0F;
    default:   return 0xFF;
  }
}

void MAX14830RailCom::process_railcom_byte_(uint8_t ch, uint8_t raw, uint32_t now) {
  uint8_t val = this->decode_4to8_(raw);
  if (val == 0xFF) {
    this->state_[ch].nibble_idx = 0;
    return;
  }

  this->state_[ch].nibbles[this->state_[ch].nibble_idx++] = val;

  if (this->state_[ch].nibble_idx == 3) {
    this->state_[ch].nibble_idx = 0;
    uint8_t msg_id = this->state_[ch].nibbles[0];
    uint8_t payload = (this->state_[ch].nibbles[1] << 4) | this->state_[ch].nibbles[2];

    if (msg_id == 1) {
      this->state_[ch].adr_high = payload & 0x3F;
      this->state_[ch].has_high = true;
    } else if (msg_id == 2 && this->state_[ch].has_high) {
      uint16_t full_addr = (this->state_[ch].adr_high << 8) | payload;
      this->state_[ch].has_high = false;
      this->state_[ch].last_seen_ms = now;

      if (full_addr >= 128 && full_addr <= 9999 && full_addr != this->state_[ch].last_addr) {
        bool is_occupied = (this->occ_sensors_[ch] != nullptr) ? this->occ_sensors_[ch]->state : true;
        if (is_occupied) {
          this->state_[ch].last_addr = full_addr;
          this->state_[ch].was_occupied = true;
          if (this->sensors_[ch] != nullptr) {
            this->sensors_[ch]->publish_state(std::to_string(full_addr));
          }
        }
      }
    }
  }
}

void MAX14830RailCom::write_reg_(uint8_t ch, uint8_t reg, uint8_t val) {
  this->enable();
  this->write_byte(0x80 | ((ch & 0x03) << 5) | (reg & 0x1F));
  this->write_byte(val);
  this->disable();
}

uint8_t MAX14830RailCom::read_reg_(uint8_t ch, uint8_t reg) {
  this->enable();
  this->write_byte(((ch & 0x03) << 5) | (reg & 0x1F));
  uint8_t val = this->read_byte();
  this->disable();
  return val;
}

}  // namespace max14830_railcom
}  // namespace esphome
```

Hvis du vil have tilføjet noget ekstra til dokumentationen, kan jeg hjælpe med:

Fejlfindings-tjekliste ved første opstart af PCB'et (målepunkter med oscilloskop/multimeter)Udvidelse af RailCom-dekoderen til også at aflæse lokomotivets retning eller hastighed (Kanal 2 datagrammer)Statisk IP-opsætning for WIZ850io i ESPHome YAML

## Her er en trinvis fejlfindings-tjekliste i ren Markdown til din projektdokumentation. Den er opbygget, så du tester hvert kredsløb isoleret, før du kobler alle spændinger og DCC-banestrøm til samtidig.

### Fejlfindings- & Opstartstjekliste (PCB Testplan)

VIGTIG SIKKERHEDSREGEL FOR OSCILLOSKOP:
Brug aldrig oscilloskopets stelklemme på både GND1 (DCC-siden) og GND2 (ESP32/LAN-siden) samtidig, og tilslut kun stelklemmen til GND1, hvis dit oscilloskop er isoleret (batteridrevet) eller du bruger en differentialprobe. Mål altid på GND1-siden med et håndholdt multimeter, og brug oscilloskopet på GND2-siden (eller differentialt).

Trin 1: Visuel & Ohm-kontrol (Uden strøm)

### Før du sætter strøm eller DCC på kortet, skal du kontrollere følgende med et multimeter på gennemgang/modstand:

* Ingen kortslutning på 3.3V (GND2-side): Mål modstanden mellem 3.3V og GND2. Skal være > 1 kΩ (typisk flere kΩ).
* Ingen kortslutning på VCC1 (GND1-side): Mål modstanden mellem VCC1 (+5V) og GND1. Skal være > 1 kΩ.
* Galvanisk adskillelse: Mål modstanden mellem GND1 og GND2. Skal vise OL (uendelig) – ingen kobberbaner eller loddebroer må krydse isolationsgabet under ISO7740F og ILQ621GB.
* Shunt-modstande (4x 1,5 Ω): Mål over hver af de fire 1,5 Ω modstande (med frakoblet DCC-spor). Skal måle ca. 1,5–1,8 Ω (inkl. prøveledninger).
* IC-orientering (Pin 1-mærke): Kontrollér at MAX14830, ISO7740F, LM339, ILQ621GB, SK13 (katodestreg mod 47 µF) og MCP1792 vender korrekt.

### Trin 2: Opstart af Controller-siden (3.3V / GND2 – Uden DCC)

Tilslut kun 3.3V forsyningen (eller USB-UART/programmeringsforsyning) til controller-siden, mens DCC-klemmerne er afbrudt:

|Målepunkt|Reference|Forventet værdi|Hvad det bekræfter|
|:---|:---|:---|:---|
|3.3V skinne|GND2|3,25–3,35 V (DC)|Hovedregulator til ESP32-S3, MAX14830 og WIZ850io er OK.|
|MAX14830 Pin 47 (V18)|GND2|1,75–1,85 V (DC)|Den interne 1.8V LDO i MAX14830 virker (kræver 1 µF kondensator).|
|MAX14830 Pin 11/12 (XIN/XOUT)|GND2|4,000 MHz sinuskurve (osc.)|Krystallet svinger (brug 10x probe for ikke at dæmpe svingningen).|
|MAX14830 Pin 7 (IRQ)|GND2|3,3 V i hvile|Pull-up virker, og ingen falske interrupts hænger fast.|
|MAX14830 Pin 8 (RST)|GND2|3,3 V efter boot|Chippen er ude af reset.|
|ISO7740F Pin 10 (EN)|GND2|3,3 V|Udgangene OUTA–OUTD er aktiveret.|
|MAX14830 RX0–RX3|GND2|3,3 V (eller 0 V hvis VCC1 er slukket|* *) Bemærk: Når VCC1 på DCC-siden er slukket, sætter ISO7740F sine udgange lavt (0 V). Så snart DCC tændes i Trin 3, skal RX0–RX3 stige til 3,3 V.*|

#### Trin 2: Opstart af Controller-siden (3.3V / GND2 – Uden DCC)Eksportér til Sheets

#### Trin 3: Opstart af DCC-siden (VCC1 / GND1 – Tomt spor)

#### Tilslut nu Lenz DCC J og K til indgangsklemmerne (uden lokomotiver på sporene):

|Målepunkt|Reference|Forventet værdi|Hvad det bekræfter|
|:---|:---|:---|:---|
|Før MCP1792 (over 47 µF)|GND1|13–17 V (DC)|Halvbølge-ensretteren (47 Ω + SK13) lader kondensatoren op.|
|VCC1 (efter MCP1792)|GND1|4,95–5,05 V (DC)|Lokal 5V forsyning til LM339 og ISO7740F er stabil.|
|LM339 Pin 5, 7, 9, 11 (IN+)|GND1|+14 til +16 mV (DC)|Spændingsdeleren (33 kΩ / 100 Ω) giver korrekt tærskel-offset.|
|LM339 Pin 4, 6, 8, 10 (IN-)|GND1|0,0 mV (ved tomt spor)|Ingen lækstrøm over 1,5 Ω shunt ved tomt spor.|
|LM339 Pin 1, 2, 13, 14 (OUT1–4)|GND1|5,0 V (DC)|Komparatorerne hviler HØJ (IN+ > IN-).|
|MAX14830 RX0–RX3 (Controller-side)|GND2|3,3 V (DC)|ISO7740F overfører nu HØJ hviletilstand (UART Idle High) til MAX14830.|
|ESP32-S3 GPIO 4–7 (Belægning)|GND2|3,3 V (DC)|ILQ621GB er slukket -> Home Assistant viser "Tomt" på alle 4 spor.|

#### Trin 3: Opstart af DCC-siden (VCC1 / GND1 – Tomt spor)Eksportér til Sheets

#### Trin 4: Live-test med Lokomotiv (Belægning & RailCom)

Sæt et lokomotiv med RailCom-dekoder (lang adresse 128–9999) på Spor 1:

1. Belægningstest (ILQ621GB):
	* Mål på ESP32-S3 GPIO 4 mod GND2: Spændingen skal falde fra 3,3 V til < 0,4 V.
	* I ESPHome-loggen skal Spor 1 Belægning skifte til ON, og RailCom Spor 1 skal skifte fra "Tomt" til "Belagt".
2. RailCom-datatest (ISO7740F -> MAX14830):
	* Sæt oscilloskopets probe på MAX14830 Pin 15 (RX0) med stelklemmen på GND2.
	* Du skal nu se et skarpt 3,3 V digitalt serielt signal (pakker af 4 µs korte bits) ca. hvert 10.–30. millisekund (under hvert RailCom-cutout).
	* Hvis signalet er der, men ESPHome bliver stående på "Belagt":
		* Tjek i Lenz-centralen, at RailCom er slået til (og at CV29 bit 3 = 1 samt CV28 = 3 i lokomotivets dekoder).
		* Tjek at MAX14830 Pin 7 (IRQ) pulser lavt samtidig med RX0-pakkerne.

### Hurtig Fejlfindingsguide (Hvis noget driller)

* Problem: RX0–RX3 står fast på 0V, selvom DCC er tændt.
	* Årsag: VCC1 mangler (tjek SK13-retning og MCP1792), eller ISO7740F Pin 10 (EN) er ikke trukket til 3.3V.
* Problem: RX0 har masser af aktivitet, men også når sporet er tomt.
	* Årsag: Tærskelspændingen på LM339 IN+ er for lav (under 5 mV) på grund af støj. Prøv at øge 100 Ω modstanden i spændingsdeleren til 150 Ω (hvilket hæver tærsklen til ca. 22 mV).
* Problem: Spor 1 Belægning blinker ON/OFF, når toget kører.
	* Årsag: Manglende eller for lille glattekondensator på GPIO 4–7. Kontrollér at der sidder 100 nF mellem GPIO 4–7 og GND2, eller øg delayed_off i YAML til 600ms.
* Problem: WIZ850io får ikke link-lys eller IP-adresse.
	* Årsag: WIZ850io trækker ~140 mA ved opstart. Mål om 3.3V-skinnen dykker under 3,1 V ved opstart, og tjek at GPIO 2 (ETH_RST) ikke holdes lavt.
Har du alt til din samlede projektdokumentation nu, eller vil du have tilføjet et blokdiagram i ASCII/Mermaid øverst i dokumentet?
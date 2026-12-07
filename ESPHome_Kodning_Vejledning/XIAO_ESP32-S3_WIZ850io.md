# XIAO_ESP32-S3_WIZ850io.md

## Ledningsføring mellem XIAO ESP32-S3,  WIZ850io og MCP23017

Her er en komplet oversigt over ledningsføringen mellem XIAO ESP32-S3, WIZ850io (SPI) og MCP23017 (I2C). Da de to moduler bruger hver sin kommunikationsbus (SPI og I2C), kan de køre sideløbende uden ben-konflikter på XIAO ESP32-S3.

### 1. Samlet Ledningsdiagram (Tabel)

|XIAO ESP32-S3|GPIO|WIZ850io (SPI)|MCP23017 (I2C)|Funktion|
|:---|:---|:---|:---|:---|
|3V3|-|3V3|VDD (Ben 9) + RESET (Ben 18)|3,3V strøm (+ aktiv reset)|
|GND|-|GND|VSS (Ben 10) + A0, A1, A2 (Ben 15-17)|Stel + I2C adresse 0x20|
|D4|GPIO5|-|SDA (Ben 13)|I2C Data|
|D5|GPIO6|-|SCL (Ben 12)|I2C Clock|
|D8|GPIO7|SCLK|-|SPI Clock|
|D9|GPIO8|MISO|-|SPI Data ind|
|D10|GPIO9|MOSI|-|SPI Data ud|
|D3|GPIO4|SCSn|-|SPI Chip Select|
|D1|GPIO2|INTn|-|Ethernet Interrupt (valgfri)|
|D2|GPIO3|RSTn|-|Ethernet Reset (valgfri)|
|D0|GPIO1|-|INTA / INTB (Ben 20/19)|MCP Interrupt (kun hvis ønsket)|

## YAML Kode

I ESPHome slukkes Wi-Fi og Bluetooth helt automatisk, så snart du udelader wifi: og bluetooth_proxy: / esp32_ble_tracker: fra din konfiguration og i stedet bruger ethernet:. Når komponenterne ikke er med i YAML-filen, bliver driverne slet ikke inkluderet eller aktiveret i firmwaren.

Her er en komplet basis-konfiguration til XIAO ESP32-S3 med WIZ850io (W5500) tilsluttet via SPI:

```yaml
substitutions:

# esphome name
  esphome_name: "xiao-s3-wiz850io"
  esphome_friendly_name: "XIAO S3 WIZ850io"

# I2C Settings
  i2c_sda: "4"
  i2c_scl: "5"
  i2c_scan: "true"
  i2c_id: "bus_a"
  i2c_frequency: "400kHz"

# Kablet Ethernet med WIZ850io (W5500) - Wi-Fi er automatisk slukket
  eth_clk: GPIO7
  eth_mosi: GPIO9
  eth_miso: GPIO9
  eth_cs: GPIO4
  eth_interrupt: GPIO2
  eth_reset: GPIO3

esphome:
  name: ${esphome_name}
  friendly_name: ${esphome_friendly_name}

esp32:
  board: seeed_xiao_esp32s3
  variant: esp32s3
  framework:
    type: esp-idf

i2c:
  - id: ${i2c_id}
    sda: ${i2c_sda}
    scl: ${i2c_scl}
    scan: ${i2c_scan}  
    frequency: ${i2c_frequency}

# Ethernet-opsætning (W5500 chippen i WIZ850io)
ethernet:
  type: W5500
  clk_pin: GPIO7
  miso_pin: GPIO8
  mosi_pin: GPIO9
  cs_pin: GPIO4    # D3 (SCSn) - kan ændres til et andet frit GPIO
  interrupt_pin: GPIO2 # D1 (INTn) - anbefales for lavere CPU-brug
  reset_pin: GPIO3     # D2 (RSTn) - valgfrit, men sikrer ren opstart

# Home Assistant API & OTA over Ethernet
api:
  encryption:
    key: !secret api_key_omjk

ota:
  - platform: esphome
    encryption:

logger:

# Hvis du vil bruge den orange LED på GPIO21 som statusindikator for 
# netværksforbindelsen i din konfiguration, kan du tilføje dette til
# din YAML:
# Når den er sat op som status_led, blinker den hurtigt, hvis der er 
# fejl (f.eks. intet netværk), blinker langsomt ved advarsler (f.eks. 
# hvis Home Assistant ikke er forbundet), og slukker helt, når alt 
# kører normalt.
status_led:
  pin:
    number: GPIO21
    inverted: true

# Configuration
button:
  - platform: restart
    name: "Genstart ESP32 WIZ850io"

# Diagnostic, Ethernet & Temperatur

text_sensor:
  - platform: ethernet_info
    ip_address:
      name: "IP Address ${esphome_name}"
      icon: "mdi:ip-network"
    dns_address:
      name: "DNS Address ${esphome_name}"
      icon: "mdi:ip-network"
    mac_address:
      name: MAC Address ${esphome_name}
      icon: "mdi:ip-network"

sensor:
  # Internal Temperature Sensor
  - platform: internal_temperature
    #id: wiz850_internal_temperature
    name: ${esphome_name} "Internal Temperature"
    update_interval: 30s
    icon: "mdi:coolant-temperature"
    disabled_by_default: false

```
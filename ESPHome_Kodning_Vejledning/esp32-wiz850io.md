# Test af ESP32-Wroom-32D & WIZ850io

## ESP32-WROOM-D32

![ESP32-Wroom-32D Pinout](./Images/ESP32-Wroom-32D_30Pin.jpeg)

* Datasheet: [https://documentation.espressif.com/esp32-wroom-32d_esp32-wroom-32u_datasheet_en.pdf](https://documentation.espressif.com/esp32-wroom-32d_esp32-wroom-32u_datasheet_en.pdf)

### Vigtigste ben-kategorier på ESP32-WROOM-32D

* **Strøm og kontrol**: 3V3 (3,3 V forsyning), GND (jord) og EN (Enable/Reset – trækkes lav for at genstarte modulet). Logikniveauet på alle GPIO-ben er **3,3 V** (ikke 5 V-tolerant).
* **Sikre standard-GPIO'er**: GPIO 4, 13, 14, 16, 17, 18, 19, 21, 22, 23, 25, 26, 27, 32 og 33 kan bruges frit som både input og output uden at forstyrre opstarten.
* **Kun input (Input-only)**: GPIO 34, 35, 36 (SENSOR_VP) og 39 (SENSOR_VN) kan kun læse signaler (f.eks. analoge sensorer via ADC1). De har ingen interne pull-up/pull-down-modstande og kan ikke bruges som output.
* **Strapping-ben (forsigtig ved opstart)**: GPIO 0, 2, 5, 12 og 15 bestemmer chippen opstartstilstand (boot mode). Undgå at trække dem høje eller lave med eksterne komponenter under opstart. **NB!** GPIO2 har LED D2 forbundet.
* **Interne Flash-ben (må IKKE bruges)**: GPIO 6 til 11 (CLK, SD0, SD1, SD2, SD3, CMD) er forbundet til modulets indbyggede SPI-flashhukommelse og vil få ESP32'en til at gå ned, hvis du tilslutter noget til dem.

### Standardfunktioner (kommunikation og analog)

|Funktion|Standardben|Bemærkning|
|:---|:---|:---|
|UART0 (Programmering/Serial)|GPIO 1 (TX0), GPIO 3 (RX0)|Bruges til USB-kommunikation og upload af kode.|
|I2C|GPIO 21 (SDA), GPIO 22 (SCL)|Standard i Arduino/ESP-IDF, men kan flyttes i kode.|
|SPI (VSPI)|GPIO 23 (MOSI), 19 (MISO), 18 (SCK), 5 (CS)|Hurtig hardware-SPI.|
|DAC (Analog output)|GPIO 25 (DAC1), GPIO 26 (DAC2)|Ægte 8-bit analog spændingsudgang.|
|ADC1 (Analog input)|GPIO 32–39|Foretrækkes frem for ADC2, da ADC2 ikke virker, når Wi-Fi er aktivt.|

Du kan finde den fulde benoversigt i det officielle datablad hos [Espressif Systems](https://documentation.espressif.com/esp32-wroom-32d_esp32-wroom-32u_datasheet_en.pdf) eller i den praktiske guide hos [Random Nerd Tutorials](https://randomnerdtutorials.com/esp32-pinout-reference-gpios/).

Bruger du selve ESP32-WROOM-32D-modulet på et eget printkort, eller et udviklingsboard (f.eks. et 38-bens DevKit)? Hvis du fortæller hvilke sensorer eller komponenter du vil tilslutte, kan jeg pege på de bedste ben til formålet.

## WIZ850io

|Pinout|Footprint|
|:---:|:---:|
|![WIZ850io Pinout](./Images/WIZ850io.png)|![WIZ850io Footprint](./Images/WIZ850io_Footprint.png)|

* Datasheet: [https://wiznet.io/products/ethernet-modules/wiz850io](https://wiznet.io/products/ethernet-modules/wiz850io)

### J1 - SPI interface

|Pin|Type|Name|Description|
|:---|:---|:---|:---|
|1|P|GND|Ground|
|2|P|GND|Ground|
|3|I|MOSI|SPI Master-Out / Slave-In|
|4|I|SCLK|SPI clock input|
|5|I|SCNn|SPI chip select (active low)|
|6|O|INTn|Interrupt output (low-active) — indicates socket events like connection, disconnection, data reception, and WOL|

### J2 - Power & Control

|Pin|Type|Name|Description|
|:---|:---|:---|:---|
|1|P|GND|Ground|
|2|P|3V3D|3.3 V Power supply|
|3|P|3V3D|3.3 V Power supply|
|4|–|NC|Not connected|
|5|I|RSTn|Hardware reset input (active low, ≥ 500 µs)|
|6|O|MISO|SPI Master-In / Slave-Out|

### ESPHome Kode

* API, OTA encryption & key's Læs mere her:
  * [Encryption:](https://esphome.io/components/ota/esphome/#encryption)
  * [Generate a unique encryption key:](https://esphome.io/components/api/#configuration-variables)
* Using secrets.yaml Læs mere her:
  * [Using secrets.yaml:](https://esphome.io/guides/security_best_practices/#using-secrets-yaml)
* Best practices:
  * Generate a unique encryption key for each device - see the [API component documentation](https://esphome.io/components/api/#configuration-variables) for an on-demand key generator
  * Store keys in **secrets.yaml (never commit this file to version control)**; the ***device_name__encryption_key*** name follows the ***<hostname>__<base>*** shape the Device Builder writes, see Using secrets.yaml
  * Never reuse encryption keys across devices
  * If a device is compromised, regenerate its key immediately

#### /config/esphome/secrets.yaml 

```yaml
api_key_omjk: "d16mbkM2RJSpMhjFDOlHcgmfLl5s4tUTXPLklr/arAo=" # Brug IKKE denne KEY, lav en ny!!!
```

#### /config/esphome/esp32-wiz850io.yaml

```yaml
substitutions:

# esphome name
  esphome_name: "esp32-wiz850io"
  esphome_friendly_name: "ESP32 WIZ850io"

# I2C Settings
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
# web_server:
  web_port: "80"

esphome:
  name: ${esphome_name}
  friendly_name: ${esphome_friendly_name}

esp32:
  board: esp32dev
  framework:
    type: esp-idf

ethernet:
  type: W5500
  clk_pin: ${eth_clk}
  mosi_pin: ${eth_mosi}
  miso_pin: ${eth_miso}
  cs_pin: ${eth_cs}
  interrupt_pin: ${eth_interrupt}
  reset_pin: ${eth_reset}

i2c:
  - id: ${i2c_id}
    sda: ${i2c_sda}
    scl: ${i2c_scl}
    scan: ${i2c_scan}  
    frequency: ${i2c_frequency}

web_server:
  port: ${web_port}
  version: 3
  include_internal: true
  auth:
    username: "admin"
    password: "1234567890"
  local: true

logger:

api:
  encryption:
    key: !secret api_key_omjk

ota:
  - platform: esphome
    encryption:

# Sensor and Control
# 1 stk. switch (udgang) på GPIO 2 (LED D2)
switch:
  - platform: gpio
    pin: GPIO2
    name: "Switch 1"
    id: switch_1
    restore_mode: ALWAYS_OFF  # Sikrer at udgangen starter slukket (LOW) ved opstart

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

# Mappestruktur i ESPHome

Opdeling i ESPHome packages: er en rigtig god struktur til et stort modelbaneanlæg, fordi du kan adskille hardware-opsætningen (ESP32-S3, LAN, busser) fra dine moduler (sporbesat, Tortoise-sporskifter, signaler og belysning). Det gør det nemt at genbruge samme grund-package, hvis du senere bygger flere centraler til anlægget.

Jeg lægger alle dine pakkefiler i en undermappe kaldet packages/ i din ESPHome-mappe. Her er Hovedfilen og Package 1 (board_base.yaml), inkl. forberedelse til I2S, hvis du vil tilføje lyd/højtaler senere.

## 1. Opret en mappe packages i din ESPHome-konfigurationsmappe

(f.eks. /config/esphome/packages/):

```ascii
/config/esphome/
├── modelbane-central-1.yaml        <-- Hovedfil (samler alle packages)
└── packages/
    ├── 1_board_base.yaml           <-- ESP32-S3, PSRAM, LAN (WIZ850io), I2C, SPI & I2S
    ├── 2_sporbesat.yaml            <-- De 32 sporbesat-meldinger (kommer i næste trin)
    ├── 3_sporskifter.yaml          <-- 16 Tortoise-sporskifter + talkode + fejllog
    └── 4_signaler_lys.yaml         <-- 8 signaler (PCA9685 + TBD62183) + 30 SK6812
```


## 2. Hovedfil: modelbane-central-1.yaml

Denne fil er helt kort og styrer kun enhedens navn, API-nøgle og hvilke packages der skal indlæses:

```yaml
substitutions:
  device_name: "modelbane-central-1"
  friendly_name: "Modelbane Central 1"

esphome:
  name: ${device_name}
  friendly_name: ${friendly_name}

api:
  encryption:
    key: !secret api_encryption_key

ota:
  - platform: esphome
    password: !secret ota_password

# Indlæser dine moduler som packages
packages:
  board: !include packages/1_board_base.yaml
  # De næste 3 aktiveres, så snart vi opretter filerne:
  # sporbesat: !include packages/2_sporbesat.yaml
  # sporskifter: !include packages/3_sporskifter.yaml
  # signaler: !include packages/4_signaler_lys.yaml
```

## 3. Package 1: packages/1_board_base.yaml

Denne fil indeholder hele dit hardware-fundament: ESP32-S3 N16R8, 8 MB Octal PSRAM, WIZ850io LAN (over SPI), I2C-bussen til modul-busstikket, samt I2S-audio (klargjort til evt. stationshøjtaler/lydmoduler på ledige pins).

***(Bemærk: I ESPHome opretter ethernet: type: W5500 sin egen dedikerede SPI-bus til netværkschippen. Hvis du også vil have en ekstra generel SPI-bus til andre komponenter, kan du tilføje en spi:-blok på separate pins, ellers anbefaler jeg at holde SPI dedikeret til WIZ850io for maksimal LAN-hastighed).***

```yaml
substitutions:
  # ethernet:
  eth_clk_pin: GPIO12
  eth_mosi_pin: GPIO11
  eth_miso_pin: GPIO13
  eth_cs_pin: GPIO10
  eth_interrupt_pin: GPIO14
  eth_reset_pin: GPIO9
  eth_clock_speed: 25MHz
  # i2c:
  i2c_id: bus_i2c
  i2c_sda: GPIO4
  i2c_scl: GPIO5
  i2c_scan: true
  i2c_frequency: 400kHz

esp32:
  board: esp32-s3
  variant: esp32s3
  flash_size: 16MB
  framework:
    type: esp-idf
    sdkconfig_options:
      CONFIG_SPIRAM_USE_MALLOC: y
      CONFIG_SPIRAM_TRY_ALLOCATE_WIFI_LWIP: y

psram:
  mode: octal
  speed: 80MHz

# Udnytter PSRAM til store TCP-netværksbuffere over LAN
network:
  enable_high_performance: true

logger:
  level: INFO

# ==============================================================================
# 1. LAN VIA WIZ850io (Dedikeret SPI-bus til W5500-chippen + DHCP)
# ==============================================================================
ethernet:
  type: W5500
  clk_pin: ${eth_clk_pin}
  mosi_pin: ${eth_mosi_pin}
  miso_pin: ${eth_miso_pin}
  cs_pin: ${eth_cs_pin}
  interrupt_pin: ${eth_interrupt_pin}
  reset_pin: ${eth_reset_pin}
  clock_speed: ${eth_clock_speed}

# ==============================================================================
# 2. I2C-BUS TIL MODUL-BUSSTIKKET (400 kHz)
# ==============================================================================
i2c:
  id: ${i2c_id}
  sda: ${i2c_sda}
  scl: ${i2c_scl}
  scan: ${i2c_scan}
  frequency: ${i2c_frequency}400kHz

# ==============================================================================
# 3. SYSTEM-DIAGNOSTIK (Overvåger fri PSRAM og LAN-status i Home Assistant)
# ==============================================================================
debug:
  update_interval: 60s

sensor:
  - platform: debug
    free:
      name: "Fri Intern RAM"
    psram:
      name: "Fri PSRAM"
    loop_time:
      name: "Maks Loop Tid"

text_sensor:
  - platform: ethernet_info
    ip_address:
      name: "Ethernet IP-adresse"
      icon: "mdi:ip-network"
    mac_address:
      name: "Ethernet MAC-adresse"
      icon: "mdi:network-outline"
    dns_address:
      name: ESP DNS Address
      icon: "mdi:network-outline"
```

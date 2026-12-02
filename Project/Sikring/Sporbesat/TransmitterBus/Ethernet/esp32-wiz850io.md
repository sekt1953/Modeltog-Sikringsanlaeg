# Test af ESP32-Wroom32D & wiz850io

## ESP32-WROOM-D32 dev

![1035x637.jpeg](../Images/77ead2a2a7d13b189ad9b6ba24c1d55b2c3e4645_2_1035x637.jpeg)

### Vigtigste ben-kategorier på ESP32-WROOM-32D

* **Strøm og kontrol**: 3V3 (3,3 V forsyning), GND (jord) og EN (Enable/Reset – trækkes lav for at genstarte modulet). Logikniveauet på alle GPIO-ben er **3,3 V** (ikke 5 V-tolerant).
* **Sikre standard-GPIO'er**: GPIO 4, 13, 14, 16, 17, 18, 19, 21, 22, 23, 25, 26, 27, 32 og 33 kan bruges frit som både input og output uden at forstyrre opstarten.
* **Kun input (Input-only)**: GPIO 34, 35, 36 (SENSOR_VP) og 39 (SENSOR_VN) kan kun læse signaler (f.eks. analoge sensorer via ADC1). De har ingen interne pull-up/pull-down-modstande og kan ikke bruges som output.
* **Strapping-ben (forsigtig ved opstart)**: GPIO 0, 2, 5, 12 og 15 bestemmer chippen opstartstilstand (boot mode). Undgå at trække dem høje eller lave med eksterne komponenter under opstart.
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
|![WIZ850io](../Images/Skærmbillede%20fra%202026-12-02%2020-40-20.png)|![2020-50-13.png](../Images/Skærmbillede%20fra%202026-12-02%2020-50-13.png)|

* Kilde: [https://wiznet.io/products/ethernet-modules/wiz850io](https://wiznet.io/products/ethernet-modules/wiz850io)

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

### Electrical Characteristics

#### DC Charracteristics

|Symbol|Parameter|Pins|Min|Typ|Max|Unit|
|:---|:---|:---|:---|:---|:---|:---|
|VDD|Supply voltage|3.3 V|2.97|3.3|3.63|V|
|VIH|High-level input|ALL|0.7×Vcc|–|5.5|V|
|VIL|Low-level input|ALL|–0.3|–|0.3×Vcc|V|
|VOH|High-level output|ALL|2.9|3.3|–|V|
|VOL|Low-level output|ALL|0.0|–|0.52|V|
|IDD|Supply current (Normal)|3.3 V|–|141|–|mA|
|IPD|Supply current (Power-down)|3.3 V|–|13|–|mA|

#### Power Dissipation

|Condition|Min|Typ|Max|Unit|
|:---|:---:|:---:|:---:|:---:|
|100 Mb/s Link|–|135|–|mA|
|10 Mb/s Link|–|80|–|mA|
|Unlink (Auto-negotiation)|62|–|75|mA|
|100 Mb/s Tx|137|–|141|mA|
|10 Mb/s Tx|–|83|–|mA|
|Power-down|–|13|–|mA|

### YAML - ESPHome

```yaml
esphome:
  name: esp32-wiz850io
  friendly_name: ESP32 WIZ850io

esp32:
  board: esp32dev
  framework:
    type: esp-idf

# Kablet Ethernet via WIZ850io (W5500) - Wi-Fi er automatisk slukket
# GPIO 0, 2, 5, 12 og 15 er helt uberørte
ethernet:
  type: W5500
  clk_pin: GPIO18
  mosi_pin: GPIO23
  miso_pin: GPIO19
  cs_pin: GPIO16        # Flyttet fra GPIO5 til GPIO16 
  interrupt_pin: GPIO4
  reset_pin: GPIO25

logger:

api:
  encryption:
    key: !secret api_key_omjk

ota:
  - platform: esphome
    encryption:

# 1 stk. switch (udgang) på GPIO 2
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

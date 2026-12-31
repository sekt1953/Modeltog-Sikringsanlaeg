# Railcom med RP2040-Zero & ESP32-Wroom-32

## Læs også disse

1. [Railcom_Simple](./Railcom_Simple.md)
2. [Railcom med RP2040.md](./Railcom_med_RP2040.md) er en del af denne fortælling
3. [Railcom template for home assistant](./Railcom_HomeAssistant.md)
4. [Railcom beregninger](./Railcom_beregninger.md)
5. [Railcom-5V.md](./Railcom-5V.md)

## 2 address jumper

jeg har en rp2040-Zero, så jeg vil bruge den, og min esp vil være en ESP32-Wroom-32, i den første udgave

Så er alt helt på plads – på en RP2040-Zero med USB-C har du alle 20 GPIO-ben siddende direkte ude i de tre standard 2,54 mm kantrækker, så du slipper helt for at røre loddepadsene på undersiden!

Det er en helt genial og ren løsning – ved at nøjes med 2 adresse-jumpere (0x30, 0x31, 0x32, 0x33 – altså op til 4 RP2040-kort = 32 RailCom-spor på én ESP32!) får du plads til samtlige 8 RailCom-kanaler OG samtlige 8 analoge belægningskanaler ude i de 20 normale kantben på din RP2040-Zero (USB-C), helt uden at røre et eneste pad på undersiden!

### 1. Den præcise pinout på RP2040-Zero (USB-C) – 100 % kantben

* Højre række (9 ben):
  * GP0 – GP7 → RailCom Kanal 1 – 8 (6N137 nr. 1–8)
  * GP8 → I²C SDA (til ESP32-WROOM-32 GPIO 21)
* Bundrække (5 ben):
  * GP9 → I²C SCL (til ESP32-WROOM-32 GPIO 22)
  * GP10 → Adresse-jumper 1 (+1 ved jumper til GND)
  * GP11 → Adresse-jumper 2 (+2 ved jumper til GND → giver 0x30, 0x31, 0x32, 0x33)
  * GP12 → Belægning Kanal 1 (PC817 nr. 1)
  * GP13 → Belægning Kanal 2 (PC817 nr. 2)
* Venstre række (9 ben):
  * GP14 → Belægning Kanal 3 (PC817 nr. 3)
  * GP15 → Belægning Kanal 4 (PC817 nr. 4)
  * GP26 → Belægning Kanal 5 (PC817 nr. 5)
  * GP27 → Belægning Kanal 6 (PC817 nr. 6)
  * GP28 → Belægning Kanal 7 (PC817 nr. 7)
  * GP29 → Belægning Kanal 8 (PC817 nr. 8)
  * 3V3 → 3.3V ind fra Mini560 Pro
  * GND → Fælles GND_ESP
  * 5V → Ikke forbundet

### 2. Den færdige kode til RP2040-Zero (8 RailCom + 8 Belægning + 2 Jumpere 0x30–0x33)

```cpp
#include <Arduino.h>
#include <Wire.h>
#include <SerialPIO.h>

// ============================================================================
// PINOUT TIL RP2040-ZERO (USB-C) - KUN 2,54 mm KANTBEN
// ============================================================================
#define ANTAL_KANALER 8

const uint8_t RC_PINS[ANTAL_KANALER]  = {0, 1, 2, 3, 4, 5, 6, 7};          // 8x RailCom RX
const uint8_t BEL_PINS[ANTAL_KANALER] = {12, 13, 14, 15, 26, 27, 28, 29}; // 8x Analog belægning
const uint8_t ADR_PINS[2]             = {10, 11};                         // 2 jumpere -> 0x30..0x33

#define I2C_SDA_PIN 8
#define I2C_SCL_PIN 9

// ============================================================================
// 8x PIO-UART MODTAGERE (250.000 baud RailCom)
// ============================================================================
SerialPIO rcUart[ANTAL_KANALER] = {
  SerialPIO(SerialPIO::NOPIN, RC_PINS[0], 64),
  SerialPIO(SerialPIO::NOPIN, RC_PINS[1], 64),
  SerialPIO(SerialPIO::NOPIN, RC_PINS[2], 64),
  SerialPIO(SerialPIO::NOPIN, RC_PINS[3], 64),
  SerialPIO(SerialPIO::NOPIN, RC_PINS[4], 64),
  SerialPIO(SerialPIO::NOPIN, RC_PINS[5], 64),
  SerialPIO(SerialPIO::NOPIN, RC_PINS[6], 64),
  SerialPIO(SerialPIO::NOPIN, RC_PINS[7], 64)
};

// ============================================================================
// DELTE DATA TIL I2C-MASTER (ESP32-WROOM-32)
// ============================================================================
volatile uint16_t lokoAdresse[ANTAL_KANALER] = {0}; // 8x 16-bit tognumre (128..9999)
volatile uint8_t  belaegningMaske = 0;              // 8 bit (bit 0..7 = spor 1..8)

struct RailComState {
  int8_t   forrige6Bit = -1;
  uint8_t  adrHigh = 0;
  uint32_t adrHighMs = 0;
  uint16_t kandidatAdr = 0;
  uint8_t  ensTaeller = 0;
  uint32_t sidstSetMs = 0;
} rcState[ANTAL_KANALER];

struct BelaegningState {
  bool     dccGlat = false;
  uint32_t sidstLavMs = 0;
  bool     stabilTilstand = false;
  uint32_t skiftStartMs = 0;
} belState[ANTAL_KANALER];

// ============================================================================
// NMRA S-9.3.2 8-bit -> 6-bit RAILCOM DEKODER
// ============================================================================
int8_t decodeRailCom(uint8_t b) {
  static const uint8_t table[64] = {
    0xAC, 0xB2, 0x56, 0xC6, 0xAA, 0x9A, 0x5A, 0x66,
    0x9C, 0x5C, 0xCA, 0xB4, 0x6C, 0x3C, 0xCC, 0xE2,
    0xB8, 0x96, 0x5E, 0x6E, 0x9E, 0xAE, 0xBA, 0xD2,
    0x92, 0xA6, 0x6A, 0x72, 0x8E, 0x4E, 0xCE, 0xE4,
    0xA8, 0xB6, 0x52, 0xC2, 0xA4, 0x94, 0x54, 0x62,
    0x98, 0x58, 0xC8, 0xB0, 0x68, 0x38, 0xC4, 0xE8,
    0xD8, 0x76, 0x3A, 0x7A, 0x8A, 0xA2, 0xD4, 0xE6,
    0x86, 0x64, 0x74, 0x8C, 0x4C, 0x2C, 0xD6, 0xF0
  };
  for (uint8_t i = 0; i < 64; i++) {
    if (table[i] == b) return i;
  }
  return -1;
}

// ============================================================================
// I2C SLAVE CALLBACK (Sender 17 bytes: 16 bytes loko-adr + 1 byte belægning)
// ============================================================================
void onI2CRequest() {
  uint8_t txBuf[17];
  for (int ch = 0; ch < ANTAL_KANALER; ch++) {
    uint16_t adr = lokoAdresse[ch];
    txBuf[ch * 2]     = (adr >> 8) & 0xFF;
    txBuf[ch * 2 + 1] = adr & 0xFF;
  }
  txBuf[16] = belaegningMaske;
  Wire.write(txBuf, 17);
}

// ============================================================================
// SETUP
// ============================================================================
void setup() {
  // 1. Læs 2 adresse-jumpere (jumper til GND = LOW -> 0x30..0x33)
  uint8_t adrOffset = 0;
  for (int i = 0; i < 2; i++) {
    pinMode(ADR_PINS[i], INPUT_PULLUP);
    if (digitalRead(ADR_PINS[i]) == LOW) {
      adrOffset |= (1 << i);
    }
  }
  uint8_t i2cAdresse = 0x30 + adrOffset;

  // 2. Klargør 8 analoge belægningsindgange med intern pull-up
  for (int ch = 0; ch < ANTAL_KANALER; ch++) {
    pinMode(BEL_PINS[ch], INPUT_PULLUP);
  }

  // 3. Start alle 8 PIO-UART'er ved 250.000 baud
  for (int ch = 0; ch < ANTAL_KANALER; ch++) {
    rcUart[ch].begin(250000);
  }

  // 4. Start I2C Slave på den valgte adresse (0x30..0x33)
  Wire.setSDA(I2C_SDA_PIN);
  Wire.setSCL(I2C_SCL_PIN);
  Wire.begin(i2cAdresse);
  Wire.onRequest(onI2CRequest);
}

// ============================================================================
// HOVEDLOOP
// ============================================================================
void loop() {
  uint32_t nu = millis();

  // --- A. OPDATER 8 ANALOGE BELÆGNINGSKANALER ---
  uint8_t nyMaske = 0;
  for (int ch = 0; ch < ANTAL_KANALER; ch++) {
    bool pinLav = (digitalRead(BEL_PINS[ch]) == LOW);

    // Trin 1: 2 ms DCC-udglatning
    if (pinLav) {
      belState[ch].sidstLavMs = nu;
      belState[ch].dccGlat = true;
    } else if (nu - belState[ch].sidstLavMs > 2) {
      belState[ch].dccGlat = false;
    }

    // Trin 2: Antiprell (50 ms ON / 400 ms OFF)
    if (belState[ch].dccGlat != belState[ch].stabilTilstand) {
      uint32_t kravTid = belState[ch].dccGlat ? 50 : 400;
      if (belState[ch].skiftStartMs == 0) {
        belState[ch].skiftStartMs = nu;
      } else if (nu - belState[ch].skiftStartMs >= kravTid) {
        belState[ch].stabilTilstand = belState[ch].dccGlat;
        belState[ch].skiftStartMs = 0;
      }
    } else {
      belState[ch].skiftStartMs = 0;
    }

    if (belState[ch].stabilTilstand) {
      nyMaske |= (1 << ch);
    }
  }
  belaegningMaske = nyMaske;

  // --- B. OPDATER 8 RAILCOM KANALER (LANGE TOGNUMRE 128..9999) ---
  for (int ch = 0; ch < ANTAL_KANALER; ch++) {
    while (rcUart[ch].available() > 0) {
      int8_t ny = decodeRailCom(rcUart[ch].read());
      if (ny < 0) {
        rcState[ch].forrige6Bit = -1;
        continue;
      }

      if (rcState[ch].forrige6Bit >= 0) {
        uint16_t datagram = ((uint16_t)rcState[ch].forrige6Bit << 6) | ny;
        uint8_t idType = (datagram >> 8) & 0x0F;
        uint8_t data   = datagram & 0xFF;

        if (idType == 1) {
          rcState[ch].adrHigh     = data & 0x3F;
          rcState[ch].adrHighMs   = nu;
          rcState[ch].forrige6Bit = -1;
        } else if (idType == 2 && rcState[ch].adrHigh > 0 && (nu - rcState[ch].adrHighMs < 250)) {
          uint16_t langAdr = ((uint16_t)rcState[ch].adrHigh << 8) | data;
          rcState[ch].forrige6Bit = -1;

          if (langAdr >= 128 && langAdr <= 9999) {
            rcState[ch].sidstSetMs = nu;
            if (langAdr == rcState[ch].kandidatAdr) {
              if (rcState[ch].ensTaeller < 5) rcState[ch].ensTaeller++;
              if (rcState[ch].ensTaeller == 2) {
                lokoAdresse[ch] = langAdr;
              }
            } else {
              rcState[ch].kandidatAdr = langAdr;
              rcState[ch].ensTaeller  = 1;
            }
          }
        } else {
          rcState[ch].forrige6Bit = ny;
        }
      } else {
        rcState[ch].forrige6Bit = ny;
      }
    }

    // Nulstil til 0 efter 1,5 sek. uden RailCom
    if (lokoAdresse[ch] > 0 && (nu - rcState[ch].sidstSetMs > 1500)) {
      lokoAdresse[ch]          = 0;
      rcState[ch].kandidatAdr  = 0;
      rcState[ch].ensTaeller   = 0;
      rcState[ch].adrHigh      = 0;
      rcState[ch].forrige6Bit  = -1;
    }
  }
}
```

#### Jumper-oversigt til dit PCB-silkscreen

* Ingen jumpere sat: 0x30
* Jumper 1 (GP10 ↔ GND): 0x31
* Jumper 2 (GP11 ↔ GND): 0x32
* Begge jumpere (GP10 + GP11 ↔ GND): 0x33

Så passer hver eneste pin og linje kode 100 % sammen med RP2040-Zero (USB-C) og ESP32-WROOM-32! Sig endelig til, hvis du vil have ESPHome-koden til ESP32-WROOM-32 samlet med læsning af de 17 bytes + MY/MX-navngivning, eller når du har dine testprint på bordet.

## Koden til ESP32-Wroom-32

### 1. Pinout-tjek på ESP32-WROOM-32 (esp32dev)

* WIZ850io (W5500 Ethernet via SPI):
  * CLK: GPIO 18
  * MOSI: GPIO 23
  * MISO: GPIO 19
  * CS: GPIO 5
  * INT: GPIO 4
  * RST: GPIO 15 (eller GPIO 25)
* I²C-bus til RP2040-Zero (0x30) og evt. OLED-display (0x3C):
  * SDA: GPIO 21
  * SCL: GPIO 22

### 2. Komplet ESPHome YAML-fil (station-1.yaml)

```yaml
esphome:
  name: station-1-railcom
  friendly_name: "Station 1 RailCom & Belægning"

esp32:
  board: esp32dev
  framework:
    type: arduino   # Mest stabilt til W5500 Ethernet på klassisk ESP32-WROOM-32

# Kablet Ethernet via WIZ850io (W5500) - ingen Wi-Fi!
ethernet:
  type: W5500
  clk_pin: GPIO18
  mosi_pin: GPIO23
  miso_pin: GPIO19
  cs_pin: GPIO5
  interrupt_pin: GPIO4
  reset_pin: GPIO15

logger:
  level: INFO

# Krypteret Home Assistant API
api:
  encryption:
    key: !secret api_key

# OTA uden særskilt password (bruger automatisk ovenstående api_key)
ota:
  - platform: esphome

# I2C-bus til RP2040-Zero (0x30..0x33) og evt. OLED display (0x3C)
i2c:
  sda: GPIO21
  scl: GPIO22
  scan: true
  frequency: 100kHz

# RP2040-Zero modul 1 på I2C-adresse 0x30 (ingen jumpere sat)
i2c_device:
  - id: rp2040_kort_1
    address: 0x30

# ============================================================================
# 8 ANALOGE SPORBELÆGNINGER (fra Byte 16 på RP2040-Zero)
# ============================================================================
binary_sensor:
  - platform: template
    name: "Spor 1 Belægning"
    id: spor_1_bel
    device_class: occupancy
  - platform: template
    name: "Spor 2 Belægning"
    id: spor_2_bel
    device_class: occupancy
  - platform: template
    name: "Spor 3 Belægning"
    id: spor_3_bel
    device_class: occupancy
  - platform: template
    name: "Spor 4 Belægning"
    id: spor_4_bel
    device_class: occupancy
  - platform: template
    name: "Spor 5 Belægning"
    id: spor_5_bel
    device_class: occupancy
  - platform: template
    name: "Spor 6 Belægning"
    id: spor_6_bel
    device_class: occupancy
  - platform: template
    name: "Spor 7 Belægning"
    id: spor_7_bel
    device_class: occupancy
  - platform: template
    name: "Spor 8 Belægning"
    id: spor_8_bel
    device_class: occupancy

# ============================================================================
# 8 LANGE TOGNUMRE (128..9999) + AUTOMATISK MY / MX TEKST-VISNING
# ============================================================================
sensor:
  - platform: template
    name: "Spor 1 Loko Nr"
    id: spor_1_loko
    accuracy_decimals: 0
    icon: "mdi:train"
    on_value:
      then:
        - text_sensor.template.publish:
            id: spor_1_navn
            state: !lambda |-
              int nr = (int)x;
              char buf[24];
              if (nr <= 0) return std::string("Spor frit");
              if (nr >= 1100 && nr <= 1199) { snprintf(buf, sizeof(buf), "MY %d", nr); return std::string(buf); }
              if (nr >= 1000 && nr <= 1099) { snprintf(buf, sizeof(buf), "MX %d", nr); return std::string(buf); }
              if (nr >= 1400 && nr <= 1499) { snprintf(buf, sizeof(buf), "MZ %d", nr); return std::string(buf); }
              snprintf(buf, sizeof(buf), "Loko %d", nr);
              return std::string(buf);

  - platform: template
    name: "Spor 2 Loko Nr"
    id: spor_2_loko
    accuracy_decimals: 0
    icon: "mdi:train"
    on_value:
      then:
        - text_sensor.template.publish:
            id: spor_2_navn
            state: !lambda |-
              int nr = (int)x;
              char buf[24];
              if (nr <= 0) return std::string("Spor frit");
              if (nr >= 1100 && nr <= 1199) { snprintf(buf, sizeof(buf), "MY %d", nr); return std::string(buf); }
              if (nr >= 1000 && nr <= 1099) { snprintf(buf, sizeof(buf), "MX %d", nr); return std::string(buf); }
              if (nr >= 1400 && nr <= 1499) { snprintf(buf, sizeof(buf), "MZ %d", nr); return std::string(buf); }
              snprintf(buf, sizeof(buf), "Loko %d", nr);
              return std::string(buf);

  - platform: template
    name: "Spor 3 Loko Nr"
    id: spor_3_loko
    accuracy_decimals: 0
    icon: "mdi:train"
  - platform: template
    name: "Spor 4 Loko Nr"
    id: spor_4_loko
    accuracy_decimals: 0
    icon: "mdi:train"
  - platform: template
    name: "Spor 5 Loko Nr"
    id: spor_5_loko
    accuracy_decimals: 0
    icon: "mdi:train"
  - platform: template
    name: "Spor 6 Loko Nr"
    id: spor_6_loko
    accuracy_decimals: 0
    icon: "mdi:train"
  - platform: template
    name: "Spor 7 Loko Nr"
    id: spor_7_loko
    accuracy_decimals: 0
    icon: "mdi:train"
  - platform: template
    name: "Spor 8 Loko Nr"
    id: spor_8_loko
    accuracy_decimals: 0
    icon: "mdi:train"

text_sensor:
  - platform: template
    name: "Spor 1 Lokomotiv"
    id: spor_1_navn
    icon: "mdi:label-outline"
  - platform: template
    name: "Spor 2 Lokomotiv"
    id: spor_2_navn
    icon: "mdi:label-outline"

# ============================================================================
# POLLING AF RP2040-ZERO (17 BYTES HVERT 100 ms)
# ============================================================================
interval:
  - interval: 100ms
    then:
      - lambda: |-
          uint8_t rx[17];
          if (id(rp2040_kort_1).read_bytes_raw(rx, 17)) {
            uint16_t adr[8];
            for (int i = 0; i < 8; i++) {
              adr[i] = ((uint16_t)rx[i * 2] << 8) | rx[i * 2 + 1];
            }

            // Opdater kun Home Assistant, når et lokomotivnummer ændrer sig
            if (id(spor_1_loko).state != adr[0]) id(spor_1_loko).publish_state(adr[0]);
            if (id(spor_2_loko).state != adr[1]) id(spor_2_loko).publish_state(adr[1]);
            if (id(spor_3_loko).state != adr[2]) id(spor_3_loko).publish_state(adr[2]);
            if (id(spor_4_loko).state != adr[3]) id(spor_4_loko).publish_state(adr[3]);
            if (id(spor_5_loko).state != adr[4]) id(spor_5_loko).publish_state(adr[4]);
            if (id(spor_6_loko).state != adr[5]) id(spor_6_loko).publish_state(adr[5]);
            if (id(spor_7_loko).state != adr[6]) id(spor_7_loko).publish_state(adr[6]);
            if (id(spor_8_loko).state != adr[7]) id(spor_8_loko).publish_state(adr[7]);

            // Byte 16 indeholder alle 8 analoge belægninger (bit 0..7)
            uint8_t maske = rx[16];
            bool b1 = (maske & 0x01) != 0;
            bool b2 = (maske & 0x02) != 0;
            bool b3 = (maske & 0x04) != 0;
            bool b4 = (maske & 0x08) != 0;
            bool b5 = (maske & 0x10) != 0;
            bool b6 = (maske & 0x20) != 0;
            bool b7 = (maske & 0x40) != 0;
            bool b8 = (maske & 0x80) != 0;

            if (id(spor_1_bel).state != b1) id(spor_1_bel).publish_state(b1);
            if (id(spor_2_bel).state != b2) id(spor_2_bel).publish_state(b2);
            if (id(spor_3_bel).state != b3) id(spor_3_bel).publish_state(b3);
            if (id(spor_4_bel).state != b4) id(spor_4_bel).publish_state(b4);
            if (id(spor_5_bel).state != b5) id(spor_5_bel).publish_state(b5);
            if (id(spor_6_bel).state != b6) id(spor_6_bel).publish_state(b6);
            if (id(spor_7_bel).state != b7) id(spor_7_bel).publish_state(b7);
            if (id(spor_8_bel).state != b8) id(spor_8_bel).publish_state(b8);
          }
```

(Tip: Ligesom på Spor 1 og Spor 2 kan du bare kopiere on_value:-blokken og text_sensor: ind på Spor 3–8, så får alle 8 spor både det rene tal i Home Assistant og den læsevenlige tekst som MY 1101 / MX 1029!)

Så har du nu både RP2040-Zero-koden og ESP32-WROOM-32 ESPHome-koden 100 % synkroniseret og klar til brug! Sig endelig til, hvis du skal have hjælp til at lægge OLED-displayet (0x3C) ind i den samme YAML-fil eller når du går i gang med KiCad-layoutet.
AI-svar kan indeholde fejl. Få flere oplysninger

## Programeringen af RP2040-Zero

Ja – i PlatformIO skal du blot bruge Earle Philhowers arduino-pico-kerne i din platformio.ini, så virker SerialPIO (de 8 PIO-UART'er) og Wire (I²C-slave) direkte ud af boksen.
Standard-platformen i PlatformIO (raspberrypi) bruger den gamle Arduino Mbed-kerne, som ikke har SerialPIO. Ved at pege platform direkte på maxgerhardt/platform-raspberrypi + board_build.core = earlephilhower, får du hele arduino-pico-pakken helt automatisk.

### 1. Komplet platformio.ini til Waveshare RP2040-Zero

```ini
[env:waveshare_rp2040_zero]
platform = https://github.com
board = waveshare_rp2040_zero
framework = arduino
board_build.core = earlephilhower

; Upload via USB (efter første gang med BOOT-knappen nede kan den uploade automatisk)
upload_protocol = picotool

; Valgfrit: Serial monitor hvis du vil debugge via USB-C
monitor_speed = 115200
```

### 2. Sådan opretter og flasher du projektet første gang

1. Opret projektet i PlatformIO: Vælg et vilkårligt RP2040-board (f.eks. Raspberry Pi Pico), og erstat derefter hele indholdet i filen platformio.ini med teksten ovenfor. PlatformIO henter selv earlephilhower-kernen og picotool ved første build.
2. Indsæt koden: Læg vores RP2040-Zero-kode ind i src/main.cpp.
3. Første upload (med BOOT-knappen):
   * Hold den lille BOOT-knap nede på din RP2040-Zero, mens du sætter USB-C-kablet i computeren (så dukker den op som et USB-drev RPI-RP2).
   * Tryk på Upload (→) i PlatformIO.
   * (Alle efterfølgende gange behøver du ikke røre BOOT-knappen – PlatformIO sender automatisk et USB-reset og flasher ny kode).

*(Husk blot: Hvis du har loddet RP2040-Zero i en sokkel eller på et print med 3.3V fra Mini560 Pro, så træk den enten ud af soklen eller sluk for 12V / 3.3V-forsyningen, før du sætter USB-C-kablet i computeren).*

Kører PlatformIO-kompileringen glat igennem på din RP2040-Zero, eller får du brug for et par debug-linjer over USB-serial til at se de indkomne RailCom-bytes under test?

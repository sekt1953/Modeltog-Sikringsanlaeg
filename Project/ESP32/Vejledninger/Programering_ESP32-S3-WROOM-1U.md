# Programering ESP32-S3-WROOM-1U R8N16

* ![ESP32-S3-WROOM-1U](../Images/Skærmbillede%20fra%202026-12-08%2023-01-49.png)
* [Datasheet Version 1.8](https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf)

Ja, du kan godt programmere et ESP32-S3-modul med en FTDI USB-til-UART-adapter via UART (U0TXD / U0RXD).

## Vigtige forudsætninger

* 3,3 V logikniveau: ESP32-S3 er et 3,3 V-modul. Sørg for, at din FTDI-adapter kører på 3,3 V (både VCC og signaler) – 5 V kan skade modulet.
* Strøm: FTDI-adapteren leverer typisk kun begrænset strøm (ofte ~50 mA), hvilket kan være for lidt, når Wi-Fi/BLE starter. Brug en ekstern 3,3 V strømforsyning, hvis modulet genstarter eller fejler under upload.

### Grundlæggende tilslutning

* FTDI GND → ESP32-S3 GND
* FTDI 3V3 / VCC (3,3 V) → ESP32-S3 3V3 / VDD33
* FTDI TXD → ESP32-S3 U0RXD (RX)
* FTDI RXD → ESP32-S3 U0TXD (TX)

### Bootloader-tilstand (flash-mode)

Hvis du ikke har auto-reset/boot-kredsløb (med DTR/RTS) på dit print/modul, skal du sætte ESP32-S3 i bootloader-tilstand manuelt:

1. Hold GPIO0 (BOOT) nede (trækkes lav / GND).
2. Tryk kort på EN / CHIP_PU (RST) og slip.
3. Slip GPIO0.
4. Start upload fra Arduino IDE, PlatformIO eller ESP-IDF, og tryk 
bagefter på RST, når overførslen er færdig.

(Tip: ESP32-S3 har også indbygget USB Serial/JTAG på GPIO19 (D-) og GPIO20 (D+), så du ofte kan programmere direkte via USB uden FTDI, hvis de ben er ført ud på et USB-stik.)

## ESP32-s3-wroom-1u n16r8

På et ESP32-S3-WROOM-1U (N16R8)-modul er det helt bestemte ben (pins), du skal bruge til FTDI-programmering.

### Pin-forbindelser (ESP32-S3-WROOM-1U → FTDI)

Brug denne oversigt til at forbinde dit modul med din 3,3 V FTDI-adapter:

|ESP32-S3-WROOM-1U Pin|Navn / Funktion|FTDI / Kredsløb|
|:---|:---|:---|
|Pin 1|GND|FTDI GND (samt GND-pad under modulet)|
|Pin 2|3V3|3,3 V strømforsyning (helst ekstern 3,3 V, min. 500 mA)|
|Pin 3|EN (Reset)|10 kΩ pull-up til 3,3 V + trykknap til GND|
|Pin 27|GPIO0 (Boot)|Trykknap til GND (bruges til bootloader-mode)|
|Pin 36|RXD0 (U0RXD / GPIO44)|FTDI TXD|
|Pin 37|TXD0 (U0TXD / GPIO43)|FTDI RXD|

(Se evt. det officielle ESP32-S3-WROOM-1U datablad fra Espressif for fysisk placering af benene.)

### Vigtige detaljer til N16R8 og WROOM-1U

* N16R8-indstillinger i software: Modulet har 16 MB Flash og 8 MB Octal PSRAM (R8). I Arduino IDE eller PlatformIO skal du vælge OPI PSRAM (Octal) – hvis du vælger QSPI PSRAM, vil koden ofte crashe ved opstart.
* Undgå GPIO35, 36 og 37: Fordi det er en R8-variant (Octal PSRAM), er GPIO35–37 optaget internt af hukommelsen og kan ikke bruges som almindelige I/O-ben.
* Strøm og kondensatorer: Et råt modul kræver mindst en 10 µF og 100 nF kondensator tæt mellem 3V3 (Pin 2) og GND (Pin 1) for at undgå brownout-genstart under flashing. En almindelig FTDI-adapter kan sjældent levere nok strøm alene.
* Ekstern antenne (1U): Modulet har ikke indbygget PCB-antenne, så husk at tilslutte en 2,4 GHz antenne til U.FL/IPEX-stikket, hvis du bruger Wi-Fi eller Bluetooth.

### Sådan flasher du modulet

1. Forbind GPIO0 (Pin 27) til GND.
2. Tryk kort på EN (Pin 3) til GND (eller tænd for 3,3 V-strømmen), og slip igen.
3. Afbryd forbindelsen mellem GPIO0 og GND.
4. Start upload fra din computer.
5. Når upload er færdig, trækkes EN (Pin 3) kort til GND for at genstarte modulet og køre dit program.

## USB stik firekte til ESP32-S3 Wroom-1U

På et ESP32-S3-WROOM-1U-modul tilsluttes USB-dataledningerne direkte til pin 13 (GPIO19 / USB D-) og pin 14 (GPIO20 / USB D+).

Modulet har indbygget native USB, så du behøver ikke en ekstern USB-til-UART-chip (som f.eks. CP2102 eller CH340) for at programmere eller debugge det.

### Pin-oversigt for USB-tilslutning og Programering

|USB-stik|ESP32-S3-WROOM-1U Pin|GPIO / Funktion|Bemærkning|
|:---|:---|:---|:---|
|D-|Pin 13|GPIO19|USB Data Minus|
|D+|Pin 14|GPIO20|USB Data Plus|
|GND|Pin 1 (samt 40 & 41)|GND|Fælles stel|
|VBUS (5V)|Tilsluttes IKKE direkte|3.3V spændingsregulator|Kræver nedregulering til 3,3V (Pin 2)|

### Vigtige detaljer ved opkobling

* **Spænding (5V til 3,3V)**. ESP32-S3 tåler kun **3,0V – 3,6V** (optimalt 3,3V) på forsyningsbenet (Pin 2). Du skal derfor sende USB-stikkets 5V (VBUS) gennem en 3,3V spændingsregulator (f.eks. AMS1117-3.3 eller en LDO på minimum 500 mA), før strømmen føres til modulet.
* **USB-C modstande.** Hvis du bruger et USB-C-stik, skal du sætte en 5,1 kΩ pull-down modstand fra både CC1 og CC2 til GND, ellers leverer en moderne USB-C-oplader eller computer ikke strøm.
* **Første programmering (Boot-mode).** For at sætte et helt nyt modul i programmeringstilstand første gang, skal **Pin 27 (GPIO0)** holdes lav (forbundet til GND), mens modulet tændes eller nulstilles via **Pin 3 (EN).** Derefter kan det flashes direkte via USB.

Du kan finde det fulde pinout-diagram og referencekredsløb i det officielle [Espressif ESP32-S3-WROOM-1U](https://documentation.espressif.com/esp32-s3-wroom-1_wroom-1u_datasheet_en.pdf) datablad.

Skal du designe dit eget printkort (PCB), eller bruger du et færdigt udviklingsboard (som f.eks. DevKitC)? Hvis du oplyser:

* Type af USB-stik (USB-C, Micro-USB eller USB-A)
* Om modulet skal fungere som USB-device eller USB-host (OTG)

## USB-A Pinout

På et standard USB-A-stik (USB 2.0 med 4 ben) er pinout-rækkefølgen fra venstre mod højre (når du kigger ind i hun-stikket med plastiktungen nederst): Pin 1 er VBUS (5V), Pin 2 er D-, Pin 3 er D+, og Pin 4 er GND.

### Pin-oversigt og farvekode for USB-A

Hvis du klipper et gammelt USB-A-kabel over for at lodde det direkte på dit projekt, følger ledningerne næsten altid denne standardfarvekode:

|Pin|Navn|Standard farve|Funktion|Tilslutning til ESP32-S3-WROOM-1U|
|:---|:---|:---|:---|:---|
|1|VBUS|Rød|+5V strømforsyning|Til 3,3V spændingsregulator (IKKE direkte på ESP32!)|
|2|D-|Hvid|Data Minus|Pin 13 (GPIO19)|
|3|D+|Grøn|Data Plus|Pin 14 (GPIO20)|
|4|GND|Sort|Stel / Jord|Pin 1 (GND) samt regulator GND|

### Vigtige forholdsregler ved USB-A

* **Skærm (Shield):** Metalhuset omkring selve stikket (og evt. fletværket i kablet) bør forbindes til GND – eventuelt gennem en 1 MΩ modstand parallelt med en 4,7 nF kondensator for at undgå støj, men direkte til GND virker også til hobbyprojekter.
* **Ingen CC-modstande nødvendige:** Modsat USB-C kræver USB-A ingen ekstra modstande for at få 5V ud af computeren – så snart kablet sættes i, er der 5V på den røde ledning.
* **Mål altid med multimeter:** Hvis du genbruger et billigt ladekabel, kan farverne i sjældne tilfælde afvige, eller dataledningerne (hvid/grøn) kan mangle helt. Mål derfor altid efter, før du sætter strøm til.

Bruger du et **løst USB-A-stik** til lodning på print, eller et **overklippet kabel?** Hvis du oplyser:

* Hvilken 3,3V spændingsregulator du bruger
* Om du har brug for ekstra beskyttelse (ESD-dioder eller sikring)

kan jeg tegne den præcise opkobling til dig.

## WIZ850io (W5500 Ethernet) i stedet for Wi-Fi

Når du bruger en WIZ850io (W5500 Ethernet) i stedet for Wi-Fi, behøver du kun at programmere din ESP32-S3-WROOM-1U (N16R8) via FTDI én gang. Derefter kører både Home Assistant API og OTA-opdateringer direkte over Ethernet-kablet.

### 1. ESPHome YAML-konfiguration (Ethernet + OTA, uden Wi-Fi)

Brug denne opsætning i ESPHome, hvor ethernet: (med type W5500) erstatter wifi:-blokken ESPHome Ethernet Component:

```yaml
esphome:
  name: esp32-s3-ethernet
  friendly_name: ESP32-S3 Ethernet

esp32:
  board: esp32-s3-devkitc-1
  variant: esp32s3
  flash_size: 16MB
  framework:
    type: esp-idf

psram:
  mode: octal
  speed: 80MHz

# Ethernet via WIZ850io (W5500 SPI) - Wi-Fi er helt udeladt
ethernet:
  type: W5500
  clk_pin: GPIO12
  mosi_pin: GPIO11
  miso_pin: GPIO13
  cs_pin: GPIO10
  interrupt_pin: GPIO9
  reset_pin: GPIO14

# Gør det muligt at opdatere over netværkskabel fremover
ota:
  - platform: esphome
    password: "dit_ota_kodeord"

api:
  encryption:
    key: "din_api_krypteringsnogle"

logger:
```

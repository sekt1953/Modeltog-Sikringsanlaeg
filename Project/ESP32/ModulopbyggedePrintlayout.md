# Modulopbyggede printlayout

## Tre vigtige regler til dit modulopbyggede printlayout

Når du bygger et bussystem med én fælles interrupt-ledning mellem flere printkort, er der tre ting, du skal sikre på dit print:

* **Kun ÉN pull-up modstand på bussen (på hovedprintet)**. Sæt én **4,7 kΩ eller 10 kΩ pull-up modstand** til +3,3V på dit hovedprint (ved ESP32-S3). Sæt ikke pull-up modstande på dine udvidelsesmoduler – ellers ender du med 6 parallelle modstande, som kan gøre det svært for en enkelt MCP23017 at trække linjen helt ned til 0V.
* **Brug open_drain_interrupt: true på ALLE chips**. Det er kritisk på en fælles linje. Uden open_drain_interrupt: true vil en chip, der ikke har interrupt, aktivt drive linjen op til 3,3V, mens en anden chip prøver at trække den ned til 0V (hvilket giver kortslutning mellem udgangene). Med open_drain_interrupt: true kan chippen kun trække linjen til GND eller slippe den.
* **Hvad sker der, hvis to moduler udløser samtidig?** Når den fælles GPIO6 går lav, beder ESPHome de tilknyttede MCP23017-chips om at tjekke deres interrupt-flag (INTF-registret). En MCP23017 holder sit INTA-ben lavt, helt indtil ESP32'en har læst dens port-register – så selv hvis et tog kører ind på modul 1 i præcis samme mikrosekund som et sporskifte klikker på plads på modul 4, bliver linjen holdt lav, indtil begge chips er aflæst.

## Et 8-polet eller 10-polet båndkabelstik

Et 8-polet eller 10-polet båndkabelstik(IDC/Box Header 2×4 eller 2×5 pin) er den bedste standard til et modulopbygget modelbanesystem, fordi det både bærer logiksignalerne, adskiller følsomme I2C-ledninger med stel (GND), og kan føre en separat forsyning med ud til dine Tortoise-sporskifter og signaler.

Her er en gennemtænkt pinout-oversigt til et 10-polet modul-busstik (2×5 pin), som binder hele dit system sammen fra hovedkortet (med ESP32-S3 og WIZ850io) ud til dine MCP23017- og PCA9685-moduler.

### 1. Forslag til 10-polet Modul-busstik (2×5 pin IDC)

Ved at placere GND og +3,3V mellem SDA, SCL og INT undgår du krydstale (støj) på I2C-bussen, selv hvis kablerne mellem modulerne bliver 30–50 cm lange:

|Pin|Signal|Retning|Forbindes til på Hovedkort (ESP32-S3)|Formål på udvidelsesmoduler|
|:---|:---|:---|:---|:---|
|1|+3,3V|Ud|3,3V regulator (min. 500 mA)|Logikstrøm til MCP23017 og PCA9685|
|2|GND|Fælles|Fælles stel (GND)|Signalstel + skærm mellem SDA og +3,3V|
|3|SDA|Tovejs|GPIO4 (med 4,7 kΩ pull-up til 3,3V)|I2C Data til alle 10 chips|
|4|GND|Fælles|Fælles stel (GND)|Adskiller SDA og SCL mod støj|
|5|SCL|Ud|GPIO5 (med 4,7 kΩ pull-up til 3,3V)|I2C Clock til alle 10 chips|
|6|INT|Ind|GPIO6 (med 10 kΩ pull-up til 3,3V)|Fælles open-drain interrupt (INTA fra MCP23017)|
|7|GND|Fælles|Fælles stel (GND)|Kraftig effekt-stel retur fra 12V-last|
|8|+12V|Ud|12V DC strømforsyning|Driftsspænding til Tortoise H-broer & signal-LED'er|
|9|GND|Fælles|Fælles stel (GND)|Ekstra effekt-stel (tåler højere samlet strøm)|
|10|+12V|Ud|12V DC strømforsyning|Ekstra +12V leder (fordeler strømmen over 2 ben)|

(Tip: Et standard 10-polet 2,54 mm IDC-båndkabel med nøgle/hak kan ikke vendes forkert, og hver ledning klarer ca. 1 A – med to ledere til +12V og fire til GND har du rigeligt strømkapacitet til 16 Tortoise-motorer og 64 signallamper).

### 2. Komplet Pinout-oversigt på Hovedkortet (ESP32-S3-WROOM-1U N16R8)

Her er den samlede oversigt over alle ben på din ESP32-S3, så intet konflikter med de interne Octal PSRAM-pins (GPIO35, 36, 37) eller boot-pins (GPIO0, 3, 45, 46):

|ESP32-S3 Pin|Funktion i dit projekt|Tilsluttes til|Vigtig note|
|:---|:---|:---|:---|
|GPIO4|I2C SDA|Modul-bus Pin 4|Sæt én 4,7 kΩ pull-up til +3,3V på hovedkortet|
|GPIO5|I2C SCL|Modul-bus Pin 5|Sæt én 4,7 kΩ pull-up til +3,3V på hovedkortet|
|GPIO6|Fælles INT (MCP23017)|Modul-bus Pin 6|Sæt én 10 kΩ pull-up til +3,3V på hovedkortet|
|GPIO9|WIZ850io RST|WIZ850io Reset|Hardware-reset af LAN-modul|
|GPIO10|WIZ850io SCSn (CS)|WIZ850io Chip Select|SPI Chip Select|
|GPIO11|WIZ850io MOSI|WIZ850io MOSI|SPI Data ud|
|GPIO12|WIZ850io SCLK|WIZ850io Clock|SPI Clock (25 MHz)|
|GPIO13|WIZ850io MISO|WIZ850io MISO|SPI Data ind|
|GPIO14|WIZ850io INTn|WIZ850io Interrupt|Hurtig netværksrespons|
|GPIO18|SK6812 LED Data|74AHCT125 -> 330 Ω -> LED DIN|Konverteres fra 3,3V til 5V til dine 30 RGBW-dioder|
|GPIO35–37|OPTAGET (Octal PSRAM)|MÅ IKKE BRUGES|Reserveret internt til de 8 MB Octal PSRAM på N16R8|

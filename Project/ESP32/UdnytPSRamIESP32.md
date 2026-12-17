# Udnyt PSRam i ESP32-S3 Wroom-1U

Jeg ville starte med at aktivere psram:-komponenten og bruge esp-idf som framework, da det er forudsætningen for, at ESPHome flytter tunge hukommelsesopgaver væk fra den begrænsede interne RAM og over i den eksterne PSRAM.
I ESPHome bruges PSRAM ikke til almindelige sensorer og relæer, men gør en afgørende forskel i datatunge projekter.

### 1. Korrekt opsætning i YAML

Før noget kan udnytte PSRAM, skal det defineres eksplicit i din konfiguration (især på ESP32-S3, hvor mode er påkrævet):

```yaml
esp32:
  board: esp32-s3-devkitc-1 # Tilpas til dit board
  framework:
    type: esp-idf # Giver markant bedre hukommelseshåndtering end Arduino

psram:
  mode: octal # Brug 'octal' til S3 med 8MB+ PSRAM (R8), ellers 'quad'
  speed: 80MHz
```

Du kan læse om de præcise indstillinger i ESPHome PSRAM-dokumentationen.

### 2. De bedste anvendelser i ESPHome

Når PSRAM er aktivt, kan du køre funktioner, som ellers ville få din ESP32 til at crashe eller genstarte på grund af hukommelsesmangel (Out of Memory):

* Grafiske skærme (LVGL). Hvis du bygger et vægpanel med farveskærm og touch, bruger ESPHome LVGL PSRAM til skærmbuffere, billeder og fonte. Det giver flydende animationer og forhindrer flimmer.
* Kamera-streaming. En esp32_camera bruger PSRAM til at lagre billedframes i høj opløsning. Uden PSRAM er du tvunget ned i meget lav opløsning og billedhastighed.
* Voice Assistant og lyd. Kører du en lokal stemmeassistent (f.eks. med micro_wake_word og voice_assistant) eller afspiller lydfiler, bruges PSRAM til lydbuffere og talebehandling, så Wi-Fi-forbindelsen forbliver stabil.
* Bluetooth Proxy + Wi-Fi. Bluetooth-stakken sluger meget intern RAM. Med PSRAM og esp-idf aflastes systemet, så enheden kan agere stabil Bluetooth-proxy for Home Assistant samtidig med andre tunge opgaver.
* Store JSON-data og HTTP-kald. Hvis du henter store datamængder fra eksterne API'er (f.eks. vejrudsigter eller elpriser) via http_request, sikrer PSRAM, at ESP32'en har plads til at parse dataene uden at gå ned.

### 3. Sådan tjekker du, om det virker

Tilføj en debug-sensor i din YAML for at se, hvor meget fri PSRAM du har tilbage under drift:

```yaml
debug:
  update_interval: 30s

sensor:
  - platform: debug
    psram:
      name: "Fri PSRAM"
```

## esp32-s3 wroom-1u N16R8

Med et ESP32-S3-WROOM-1U (N16R8) har du et af de kraftigste moduler på markedet til ESPHome, med 16 MB Flash (N16) og 8 MB Octal PSRAM (R8) – samt ekstern antennetilslutning (U), som giver stærk Wi-Fi-rækkevidde til tunge opgaver.

For at udnytte både de 16 MB Flash og de 8 MB Octal PSRAM optimalt, skal du bruge denne præcise grundkonfiguration i din YAML:

```yaml
esp32:
  board: esp32-s3-devkitc-1
  variant: esp32s3
  flash_size: 16MB
  framework:
    type: esp-idf
    sdkconfig_options:
      # Tvinger Wi-Fi, Bluetooth og LWIP til at allokere buffere i PSRAM,
      # så din hurtige interne SRAM frigøres til systemopgaver
      CONFIG_SPIRAM_USE_MALLOC: y
      CONFIG_SPIRAM_TRY_ALLOCATE_WIFI_LWIP: y
      CONFIG_BT_ALLOCATION_FROM_SPIRAM_FIRST: y

psram:
  mode: octal
  speed: 80MHz
```

### Hvorfor denne opsætning er ideel til N16R8:

* mode: octal: R8-chippen på S3-modulet kommunikerer over 8 datalinjer (Octal SPI) i stedet for 4 (Quad). Angiver du ikke octal, vil din ESP32 enten ikke boote eller fejle under opstart.
* flash_size: 16MB: Giver dig rigelig plads til store firmware-filer, lokalt lagrede billeder, ikoner og skrifttyper (f.eks. til en skærm) eller lydklip til en stemmeassistent.
* De tre sdkconfig_options: De er guld værd på en S3'er. De beder ESP-IDF om automatisk at lægge netværks- og Bluetooth-hukommelse ud i dine 8 MB PSRAM, hvilket gør enheden markant mere stabil, hvis du kombinerer Wi-Fi, Bluetooth Proxy og andre funktioner.

### Vigtigt om GPIO-pins på N16R8

Da din PSRAM kører i Octal-tilstand, beslaglægger den internt GPIO 35, 36 og 37 på ESP32-S3-chippen. Du må ikke tilslutte sensorer, skærme eller knapper til disse tre pins, da det vil få enheden til at crashe eller nægte at starte.

## jeg vil ikke komme til at bruge wifi men lan via wiz850io

Når du dropper Wi-Fi og kører rent LAN via et [WIZ850io-modul](https://wiznet.io/products/ethernet-modules/wiz850io) (som er baseret på W5500-chippen), frigør du ikke bare den eksterne antenneport – du sparer også en stor mængde intern SRAM og CPU-kraft, fordi hele Wi-Fi-radioen og dens drivere slet ikke kompileres med i firmwaren.

Samtidig har ESPHome fået dedikeret understøttelse til at lade dine 8 MB PSRAM booste netværksydelsen på dit kablede LAN.

### 1. Opdateret YAML til WIZ850io + PSRAM (uden Wi-Fi)

Fjern wifi:-blokken helt fra din fil, og brug i stedet ethernet: samt network::

```yaml
esp32:
  board: esp32-s3-devkitc-1
  variant: esp32s3
  flash_size: 16MB
  framework:
    type: esp-idf
    sdkconfig_options:
      CONFIG_SPIRAM_USE_MALLOC: y
      CONFIG_SPIRAM_TRY_ALLOCATE_WIFI_LWIP: y # Gælder også TCP/IP-stakken (LWIP) til Ethernet

psram:
  mode: octal
  speed: 80MHz

# Udnytter din PSRAM til større TCP-buffere og hurtigere LAN-dataoverførsel
network:
  enable_high_performance: true

# WIZ850io bruger W5500-chippen over SPI
ethernet:
  type: W5500
  clk_pin: GPIO12
  mosi_pin: GPIO11
  miso_pin: GPIO13
  cs_pin: GPIO10
  interrupt_pin: GPIO14
  reset_pin: GPIO9
  clock_speed: 25MHz # Kan ofte sættes til 30MHz ved korte ledninger
```

(Du kan læse om netværksoptimering i ESPHome Network-dokumentationen og opsætning af W5500 i ESPHome Ethernet-dokumentationen).

### 2. Sådan udnytter du PSRAM bedst i dette setup

* enable_high_performance: true under network:: Denne indstilling i ESPHome er bygget specifikt til ESP32 med PSRAM. Den flytter netværksbuffere (LWIP) ud i PSRAM og øger TCP-vinduesstørrelsen, hvilket giver markant hurtigere og mere stabil dataoverførsel over LAN – ideelt til OTA-opdateringer, kamera eller lydstreaming.
* Maksimal fri plads til tunge opgaver: Uden Wi-Fi-stakken har du nu næsten al den hurtige interne SRAM fri til realtidsopgaver, mens dine 8 MB PSRAM står urørt klar til f.eks. skærmbuffere (LVGL), lydbuffere eller stor data-logging.

### 3. Vigtige praktiske detaljer til WIZ850io på ESP32-S3

* Strømforsyning: WIZ850io bruger 3,3V og trækker spidsbelastninger på omkring 130–150 mA under datatrafik. Sørg for at forsyne den fra en stabil 3,3V-regulator (ikke en svag USB-UART-adapters 3,3V-pin), ellers vil netværket falde ud.
* Ledningslængde og SPI-hastighed: Brug så korte ledninger som muligt mellem ESP32-S3 og WIZ850io. Hvis du oplever ustabilitet eller DHCP-fejl, så sænk clock_speed til 16MHz eller 20MHz.
* Pin-valg: De valgte pins i eksemplet (GPIO9–GPIO14) bruger S3-chippens hurtige SPI-bus og holder sig helt væk fra GPIO35, 36 og 37, som din Octal PSRAM bruger.

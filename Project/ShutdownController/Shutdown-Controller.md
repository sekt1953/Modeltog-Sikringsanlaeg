# Shutdown-Controller

## Shutdown OPNsense og Home Assistant når Main kontakt slukkes

### Opret en API-nøgle for OPNsense

1. Opret en API-nøgle:
   * Log ind i OPNsense webgrænsefladen.
   * Gå til System -> Access -> Users.
   * Rediger din bruger (eller opret en dedikeret bruger med begrænsede rettigheder, f.eks. kun System: Firmware eller Lobby: Login / Logout / Dashboard – tjek evt. præcise rettigheder, eller brug en admin-bruger til test).
   * Rul ned til API keys og klik på + for at generere en nøgle. Der downloades automatisk en tekstfil med din key og secret.
2. Kald API'et for at lukke ned:
   * Kør følgende curl-kommando fra en anden maskine på netværket:

#### Test 1

```bash
curl -X POST -d "" -k -u "DIN_API_KEY:DIN_API_SECRET" https://<OPNSENSE_IP>/api/core/system/halt
```

### FreeBSD ACPI-bug på visse bundkort

* På nogle ældre pc'er eller mini-pc'er (f.eks. visse Intel- eller Jetway-boards) fejler FreeBSD's standard ACPI-nedlukning og udløser i stedet en hardware-reset.
* Løsning i OPNsense: Prøv at deaktivere ACPI-nedlukning for at se, om det ændrer adfærden:
  1. Gå til System -> Settings -> Tunables.
  2. Klik Add (+) og opret en ny regel:
     * Tunable: hw.acpi.disable_on_reboot
     * Value: 1
  3. Gem og tryk Apply.
  4. Hvis det ikke virker, kan du også teste tunablen hw.efi.poweroff
     * Tunable: hw.efi.poweroff
     * Value: 0
  5. Gem og tryk Apply.

#### Test 2  (Dette virker med vores OPNsense PC)

```bash
curl -X POST -d '{}' -H "Content-Type: application/json" -k -u DIN_API_KEY:DIN_API_SECRET http://<OPNSENSE_IP>/api/core/firmware/poweroff
```

***(Udskift DIN_API_KEY, DIN_API_SECRET og <OPNSENSE_IP> med dine egne oplysninger).***

### Opret et Long-Lived Access Token i Home Assistant

For at ESP32'en må tale med Home Assistants API, skal den bruge en adgangsnøgle:

1. Åbn Home Assistant og klik på dit brugernavn nederst i venstre menu.
2. Gå til fanen Sikkerhed (Security) i toppen.
3. Rul helt ned til Langvarige adgangstokens (Long-Lived Access Tokens) og klik på Opret token.
4. Giv det et navn (f.eks. ESP32 Shutdown) og kopiér den lange token-streng med det samme (den vises kun én gang).

#### Test din Long-Lived Access Token

Du kan lukke Home Assistant ned fra kommandolinjen på en anden PC ved at sende et HTTP POST-kald med curl til endpointet /api/services/hassio/host_shutdown.

1. Linux, macOS og nyere Windows (CMD / Terminal)

Kør følgende kommando i din terminal (udskift <HOME_ASSISTANT_IP> og <DIT_TOKEN>):

```bash
curl -X POST \
  -H "Authorization: Bearer <DIT_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{}' \
  http://<HOME_ASSISTANT_IP>:8123/api/services/hassio/host_shutdown
```

## 1. Tilføj dine nøgler i secrets.yaml

Åbn din secrets.yaml (klik på Secrets øverst til højre i ESPHome Dashboard) og indsæt dine hemmelige nøgler og IP-adresser:

```yaml
# ESPHome API- og OTA-krypteringsnøgle
olimex_api_key: "INDSÆT_32_BYTE_BASE64_NØGLE"

# Home Assistant oplysninger
ha_ip_address: "192.168.1.10"
ha_shutdown_token: "INDSÆT_DIT_HA_LONG_LIVED_TOKEN"

# OPNsense oplysninger
opnsense_ip_address: "192.168.1.1"
opnsense_api_base64: "INDSÆT_DIN_OPNSENSE_BASE64_STRENG"
```

## 2. Komplet kode (olimex-shutdown-controller.yaml)

Her henter substitutions:-blokken automatisk alle værdierne fra secrets.yaml via !secret.
Derudover er der tilføjet to knapper nederst i koden:

* Virtuel testknap ("Test Fuld Nedlukning"): Vises i Home Assistant, så du kan teste hele sekvensen (inkl. relæafbrydelse) med ét klik.
* Fysisk knap på Olimex (GPIO34 / BUT1): Olimex ESP32-POE har en indbygget trykknap på kortet mærket BUT1 (forbundet til GPIO34). Den er sat til at udløse nedlukningen, hvis du holder den inde i 3 sekunder (så du ikke aktiverer den ved et uheld).

```yaml
substitutions:
  # Henter værdier sikkert fra secrets.yaml
  api_encryption_key: !secret olimex_api_key
  ha_ip: !secret ha_ip_address
  ha_token: !secret ha_shutdown_token
  opnsense_ip: !secret opnsense_ip_address
  opnsense_auth: !secret opnsense_api_base64

esphome:
  name: olimex-shutdown-controller
  friendly_name: Lokalets Strømvagt

esp32:
  board: esp32-poe
  framework:
    type: arduino

logger:

# Gør enheden synlig for Home Assistant og ESPHome Dashboard
api:
  encryption:
    key: "${api_encryption_key}"

# Krypteret OTA-opdatering (genbruger automatisk nøglen fra api:)
ota:
  - platform: esphome
    encryption:

# Indbygget Ethernet på Olimex ESP32-POE (LAN8710)
ethernet:
  type: LAN8720
  mdc_pin: GPIO23
  mdio_pin: GPIO18
  clk:
    pin: GPIO17
    mode: CLK_OUT
  phy_addr: 0
  power_pin: GPIO12

# HTTP-klient til at kalde Home Assistant og OPNsense
http_request:
  verify_ssl: false
  timeout: 5s

# Relæ til at styre 230V strøm til PC'er (tilsluttet GPIO32)
switch:
  - platform: gpio
    pin: GPIO32
    id: pc_power_relay
    name: "230V Strøm til PC'er"
    restore_mode: ALWAYS_OFF

# Nedlukningsscript der kan afbrydes, hvis strømmen kommer tilbage
script:
  - id: shutdown_sequence
    mode: single
    then:
      # 1. Luk Home Assistant PC ned først
      - logger.log: "Starter nedlukning! Lukker Home Assistant ned..."
      - http_request.post:
          url: "http://${ha_ip}:8123/api/services/hassio/host_shutdown"
          headers:
            Authorization: "Bearer ${ha_token}"
            Content-Type: "application/json"
          json: {}

      - delay: 3s

      # 2. Luk OPNsense ned bagefter
      - logger.log: "Lukker OPNsense ned..."
      - http_request.post:
          url: "https://${opnsense_ip}/api/core/system/halt"
          headers:
            Authorization: "Basic ${opnsense_auth}"
            Content-Type: "application/json"

      # 2a. Luk OPNsense ned bagefter (version2)
      - logger.log: "Lukker OPNsense ned..."
      - http_request.post:
          url: http://<OPNSENSE_IP>/api/core/firmware/poweroff
          headers:
            Authorization: "Basic ${opnsense_auth}"
            Content-Type: "application/json"

      # 3. Vent 90 sekunder på fuld nedlukning af begge PC'er
      - logger.log: "Venter 90 sekunder før 230V afbrydes..."
      - delay: 90s

      # 4. Sluk relæet så 230V fra UPS'en afbrydes
      - logger.log: "Afbryder 230V strøm til PC'er!"
      - switch.turn_off: pc_power_relay

# Overvågning af 230V strøm via 5V lader + spændingsdeler på GPIO4
binary_sensor:
  - platform: gpio
    pin:
      number: GPIO4
      mode: INPUT_PULLDOWN
    name: "Hovedstrøm i lokale"
    device_class: power
    filters:
      - delayed_on: 1s
      - delayed_off: 5s

    # TÆND: Afbryd evt. igangværende nedlukning og tænd relæet
    on_press:
      then:
        - script.stop: shutdown_sequence
        - logger.log: "Spænding registreret! Tænder relæ."
        - switch.turn_on: pc_power_relay

    # SLUK: Start nedlukningsscriptet
    on_release:
      then:
        - script.execute: shutdown_sequence

  # Indbygget fysisk knap på Olimex ESP32-POE (BUT1 på GPIO34)
  - platform: gpio
    pin:
      number: GPIO34
      inverted: true
    name: "Olimex Fysisk Testknap"
    filters:
      # Kræver 3 sekunders tryk for at undgå utilsigtet nedlukning
      - delayed_on: 3s
    on_press:
      then:
        - logger.log: "Fysisk testknap holdt nede i 3 sek! Starter nedlukning..."
        - script.execute: shutdown_sequence

# Virtuel testknap i Home Assistant
button:
  - platform: template
    name: "Test Fuld Nedlukning"
    icon: "mdi:power-standby"
    on_press:
      then:
        - logger.log: "Virtuel testknap aktiveret! Starter nedlukning..."
        - script.execute: shutdown_sequence
```

### Godt råd til første test

* Når du tester via Test Fuld Nedlukning eller BUT1 (mens der stadig er strøm på lokalet), vil relæet slukke efter ca. 93 sekunder og tage strømmen til PC'erne. Da hovedstrømmen på GPIO4 ikke har været afbrudt og tændt igen, vil relæet blive ved med at være slukket, indtil du enten tænder det manuelt eller slukker/tænder for 5V-laderen på GPIO4.
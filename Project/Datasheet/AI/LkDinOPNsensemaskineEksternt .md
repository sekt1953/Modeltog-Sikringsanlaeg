# Luk din OPNsense maskine fra extern enhed

## Du kan lukke din OPNsense-maskine ned eksternt på flere måder afhængigt af, om du vil gøre det manuelt eller automatisk via et script. Den sikreste metode til automatisering er via OPNsense API'et, mens SSH eller webgrænsefladen er nemmest til manuel betjening.

### Her er de 3 mest brugte metoder:

#### 1. Via OPNsense API (Bedst til scripts og Home Assistant)

Dette kræver ikke SSH-adgang og kan køres med en simpel HTTP-forespørgsel (f.eks. fra en anden server, et script eller et smarthome-system).

1. Opret en API-nøgle:
   * Log ind i OPNsense webgrænsefladen.
   * Gå til System -> Access -> Users.
   * Rediger din bruger (eller opret en dedikeret bruger med begrænsede rettigheder, f.eks. kun System: Firmware eller Lobby: Login / Logout / Dashboard – tjek evt. præcise rettigheder, eller brug en admin-bruger til test).
   * Rul ned til API keys og klik på + for at generere en nøgle. Der downloades automatisk en tekstfil med din key og secret.
2. Kald API'et for at lukke ned:
   * Kør følgende curl-kommando fra en anden maskine på netværket:

```bash
curl -X POST -d "" -k -u "DIN_API_KEY:DIN_API_SECRET" https://<OPNSENSE_IP>/api/core/system/halt
```

(Udskift DIN_API_KEY, DIN_API_SECRET og <OPNSENSE_IP> med dine egne oplysninger).

#### 2. Via SSH (Godt til kommandolinje og Linux/Mac)

Hvis du foretrækker at sende en direkte systemkommando over SSH:

1. Aktiver SSH i OPNsense:
   * Gå til System -> Settings -> Administration.
   * Rul ned til Secure Shell og sæt flueben i Enable Secure Shell.
   * Sørg for at vælge en bruger med adgang (f.eks. root eller en bruger i admins-gruppen), og opsæt gerne SSH-nøgler (SSH keys) under System -> Access -> Users, så du slipper for at indtaste adgangskode.
2. Send nedlukningskommandoen:
   * Fra din fjerncomputer kan du nu lukke den ned med én linje:

```bash
ssh root@<OPNSENSE_IP> "shutdown -p now"
```

(-p sørger for, at maskinen slukker strømmen helt efter nedlukning).

#### 3. Via Webgrænsefladen (Hurtigst til manuel nedlukning)

Hvis du blot sidder ved en browser (evt. via VPN, hvis du ikke er hjemme):

1. Log ind på OPNsense webgrænsefladen.
2. Gå til Power -> Power Off i menuen til venstre.
3. Bekræft handlingen.

### Sammenligning af metoder

|Metode|Kræver opsætning|Bedst til|Sikkerhed|
|:---|:---|:---|:---|
|API (cURL)|Middel (API-nøgle)|Automatisering, scripts, UPS/Home Assistant|Høj (kan begrænses på bruger)|
|SSH|Middel (SSH + keys)|Linux/Mac-brugere, terminal-scripts|Høj (med SSH-nøgler)|
|Web GUI|Ingen|Lejlighedsvis manuel nedlukning|Høj (kræver login/2FA)|

## Ja, du kan sende en nedlukningskommando direkte fra din ESP32 med ESPHome ved at bruge komponenten http_request til at kalde OPNsense API'et.

Det kræver, at du Base64-koder din OPNsense API-nøgle og tilføjer den som en header i din ESPHome-konfiguration.

### Trin 1: Klargør OPNsense API-nøgle og Base64-streng

1. Hent API-nøgle. Opret en bruger (med rettigheder til system-nedlukning eller som admin) under System -> Access -> Users i OPNsense, og download API-nøglen (key og secret).
2. Base64-kod nøglen. OPNsense bruger HTTP Basic Auth. Sæt nøglen og hemmeligheden sammen med et kolon imellem (DIN_API_KEY:DIN_API_SECRET) og konverter det til Base64.
   * På Linux/Mac/Windows terminal kan du køre: echo -n "DIN_API_KEY:DIN_API_SECRET" | base64
   * Gem den lange tekststreng, den spytter ud.

### Trin 2: Konfigurer ESPHome (```yaml)

Tilføj http_request til din ESP32's ```yaml-fil. Da OPNsense som standard bruger et selvsigneret HTTPS-certifikat, skal du sætte verify_ssl: false.

Her er et komplet eksempel, hvor et tryk på en fysisk knap (eller en virtuel knap i Home Assistant) lukker OPNsense ned:

```yaml
# Aktivér HTTP Request komponenten
http_request:
  verify_ssl: false  # Nødvendigt pga. OPNsenses selvsignerede certifikat
  timeout: 5s

# Eksempel 1: Virtuel knap (kan trykkes på i Home Assistant eller ESPHomes webserver)
button:
  - platform: template
    name: "Luk OPNsense ned"
    icon: "mdi:power"
    on_press:
      - http_request.post:
          url: "https://<OPNSENSE_IP>/api/core/system/halt"
          headers:
            Authorization: "Basic <DIN_BASE64_STRENG>"
            Content-Type: "application/json"

# Eksempel 2: Fysisk knap tilsluttet GPIO-ben på ESP32
binary_sensor:
  - platform: gpio
    pin:
      number: GPIO4
      mode: INPUT_PULLUP
      inverted: true
    name: "Fysisk Nødstop Knap"
    on_press:
      - http_request.post:
          url: "https://<OPNSENSE_IP>/api/core/system/halt"
          headers:
            Authorization: "Basic <DIN_BASE64_STRENG>"
            Content-Type: "application/json"
```

(Husk at erstatte <OPNSENSE_IP> og <DIN_BASE64_STRENG>, og behold ordet Basic  før strengen).

### Vigtige detaljer ved brug af ESP32

* Hukommelse (RAM). HTTPS-kald på en ESP32 bruger en del RAM til SSL/TLS-kryptering. Hvis din ESP32 crasher eller genstarter, når den trykker på knappen, kan det skyldes manglende hukommelse (især hvis du også kører Bluetooth/BLE på samme ESP32).
* Sikkerhed. Undgå at eksponere ESP32'ens webgrænseflade ud mod internettet, og brug helst ESPHome's secrets.```yaml til at gemme din Basic <DIN_BASE64_STRENG>, så den ikke ligger synligt i koden.
Hvis du vil have hjælp til at tilpasse koden præcist til dit projekt, så fortæl mig:
* Hvad der skal udløse nedlukningen (f.eks. en fysisk knap, et strømsvigt målt af ESP32, eller Home Assistant)
* Hvilken ESP32-model du bruger (f.eks. standard ESP32, S3 eller C3)

## Det er en klassisk og rigtig smart løsning at lade en ESP32 agere "UPS-vagt" for OPNsense.

Den sikreste og simpleste måde at detektere strømsvigt på er at lade ESP32'en køre på samme UPS som OPNsense, og bruge en almindelig 5V mobiloplader sat direkte i stikkontakten (uden om UPS'en) til at sende et signal til en GPIO-pin.
Når strømmen går i huset, mister mobilopladeren spændingen med det samme, og ESP32'en registrerer, at signalet falder fra HIGH (3.3V) til LOW (0V).

### 1. Hardware-opsætning (Spændingsdeler)

Da en ESP32 kun tåler 3.3V på sine GPIO-ben (og en mobiloplader giver 5V), skal du sætte to små modstande imellem for at sænke spændingen:

* 5V (+) fra mobiloplader → 10kΩ modstand → GPIO4 (på ESP32) → 20kΩ modstand → GND
* GND (-) fra mobiloplader → GND (på ESP32)
(Dette sænker de 5V til ca. 3.33V, hvilket er helt sikkert for ESP32'en).

### 2. Netværk (Vigtigt ved strømsvigt!)

Når strømmen går, slukker dit Wi-Fi-access point sikkert også, hvis det ikke er på UPS.

* Brug en ESP32 med Ethernet (f.eks. Olimex ESP32-POE eller WT32-ETH01) forbundet direkte til OPNsense, ELLER
* Sæt dit Wi-Fi AP på den samme lille UPS, så ESP32'en stadig kan nå OPNsense over netværket, når strømmen forsvinder.

### 3. ESPHome-kode med forsinkelse (Debounce)

Da din UPS kun holder 5 minutter, bør du lægge en kort forsinkelse ind (f.eks. 30-60 sekunder). Så undgår du, at OPNsense lukker ned ved et kortvarigt blink i strømmen, men har stadig rigeligt med batteritid tilbage til en sikker nedlukning (som tager ca. 30-45 sekunder).
Her er ```yaml-koden til din ESPHome-konfiguration:

```yaml
http_request:
  verify_ssl: false
  timeout: 5s

binary_sensor:
  - platform: gpio
    pin:
      number: GPIO4
      mode: INPUT_PULLDOWN # Trækker benet til 0V, når 5V-laderen mister strømmen
    name: "230V Netstrøm Status"
    device_class: power
    filters:
      # Vent 60 sekunder før strømsvigt godkendes (undgå falsk alarm ved kort blink)
      - delayed_off: 60s
    on_release:
      # Når strømmen har været væk i 60 sekunder, sendes nedlukning til OPNsense
      then:
        - logger.log: "Strømsvigt bekræftet! Lukker OPNsense ned..."
        - http_request.post:
            url: "https://<OPNSENSE_IP>/api/core/system/halt"
            headers:
              Authorization: "Basic <DIN_BASE64_STRENG>"
              Content-Type: "application/json"
```

### Husk dette ved genstart efter strømsvigt!

Når strømmen kommer tilbage i huset, starter OPNsense ikke automatisk op igen, hvis den er blevet lukket ned via halt – medmindre du har indstillet det i computerens BIOS.

* Gå ind i BIOS på din OPNsense-PC.
* Find indstillingen Restore on AC/Power Loss (hedder nogle gange After Power Loss eller AC Back).
* Sæt den til Always On (eller Power On).

(Bemærk: Hvis UPS'en ikke nåede at løbe tør for strøm, før strømmen kom igen, skal du muligvis genstarte OPNsense manuelt, da strømmen til PC'en aldrig blev helt afbrudt).

Hvis du vil have hjælp til at finpudse opsætningen, så lad mig vide:

* Om din ESP32 kører over Wi-Fi eller Ethernet
* Hvilken ESP32-model du bruger (så vi sikrer, at du vælger det rigtige GPIO-ben)

## Når der er tale om en kontrolleret nedlukning, hver gang I slukker for hovedafbryderen i lokalet, ændrer det behovet en smule: Du behøver ikke en lang forsinkelse på 60 sekunder, og du skal sikre dig, at UPS'en slukker helt til sidst, så OPNsense starter automatisk op næste gang, I tænder for strømmen.

Her er de vigtigste tilpasninger til jeres setup:

### 1. Skær forsinkelsen ned til 3-5 sekunder

Da I aktivt slukker på kontakten, er der ingen grund til at vente et helt minut og bruge unødigt af batteriet.

* Sæt delayed_off: 5s i ESPHome-koden. Det er nok til at filtrere elektrisk støj fra, når kontakten slås fra, og giver OPNsense næsten alle 5 minutter til at lukke helt rent ned.

### 2. Sørg for at UPS'en slukker (Vigtigt for næste opstart!)

Hvis I forlader lokalet i 10 minutter og tænder strømmen igen, mens UPS'en stadig har batteri tilbage, har OPNsense-PC'en ikke oplevet et strømsvigt – den er bare slukket via software (halt). Derfor vil den ikke starte af sig selv, når I tænder på kontakten, medmindre UPS'en også slukker.
* Løsning: Vælg en lille UPS (f.eks. en mini DC-UPS på 12V/19V afhængig af din OPNsense-PC, eller en lille 230V UPS), eller lad UPS'en løbe helt tør/gå i dvale, når den er uden netstrøm.
* Husk stadig at sætte Restore on AC/Power Loss = Always On i OPNsense-PC'ens BIOS. Så starter den helt automatisk, så snart I tænder for hovedafbryderen i lokalet næste gang.

### 3. Tilpasset ESPHome-kode til kontrolleret nedlukning

Her er den opdaterede del af koden med kort reaktionstid og et ekstra sikkerhedskald (for en sikkerheds skyld, hvis det første HTTP-kald skulle fejle):

```yaml
binary_sensor:
  - platform: gpio
    pin:
      number: GPIO4
      mode: INPUT_PULLDOWN
    name: "Hovedstrøm i lokale"
    device_class: power
    filters:
      # Kort filter på 5 sekunder for at undgå støj når kontakten slukkes
      - delayed_off: 5s
    on_release:
      then:
        - logger.log: "Hovedstrøm slukket! Lukker OPNsense ned..."
        - http_request.post:
            url: "https://<OPNSENSE_IP>/api/core/system/halt"
            headers:
              Authorization: "Basic <DIN_BASE64_STRENG>"
              Content-Type: "application/json"
        # Vent 10 sekunder og send kommandoen én gang til for en sikkerheds skyld
        - delay: 10s
        - http_request.post:
            url: "https://<OPNSENSE_IP>/api/core/system/halt"
            headers:
              Authorization: "Basic <DIN_BASE64_STRENG>"
              Content-Type: "application/json"
```

### Husk denne detalje ved genstart

Når I tænder for hovedstrømmen igen, vil ESP32'en tænde med det samme og registrere, at der er 5V på GPIO4. Den gør intet ved on_press (når strømmen kommer tilbage), men er straks klar til næste gang, I slukker lokalet.

## Det er en helt ideel kombination til opgaven. WIZ850io er baseret på W5500-chippen, som er fuldt understøttet i ESPHome, og med kablet netværk direkte mellem ESP32-S3 og OPNsense er forbindelsen klippestabil, selv når alt andet i lokalet slukker.

Her er den komplette opsætning til din ESP32-S3 + WIZ850io:

### 1. Forbindelse mellem ESP32-S3 og WIZ850io (SPI)

WIZ850io kommunikerer via SPI og kræver 3.3V strømforsyning. Du kan bruge næsten alle frie GPIO-ben på ESP32-S3, men standard SPI-benene (FSPI) er et godt udgangspunkt:

|WIZ850io Pin|ESP32-S3 Pin|Funktion|
|:---|:---|:---|
|3V3D|3.3V|Strøm (3.3V – ikke 5V!)|
|GND|GND|Jord|
|MOSI|GPIO11|Data ud (SPI MOSI)|
|MISO|GPIO13|Data ind (SPI MISO)|
|SCLK|GPIO12|Clock (SPI CLK)|
|SCNn (CS)|GPIO10|Chip Select|
|RSTn|GPIO9|Reset (aktiv lav)|
|INTn|GPIO14|Interrupt (valgfri, men anbefalet)|

(Tip: Brug korte ledninger mellem ESP32-S3 og WIZ850io, og sørg for en god 3.3V forsyning, da W5500 trækker omkring 130-140 mA under drift).

### 2. Komplet ESPHome ```yaml-konfiguration

I ESPHome skal du fjerne wifi:-blokken (hvis du kun bruger kabel) og i stedet bruge ESPHome Ethernet-komponenten med type: W5500. Samtidig bruger vi esp-idf frameworket, som kører bedst og bruger mindst RAM til HTTPS-kald på en ESP32-S3.

```yaml
esphome:
  name: opnsense-shutdown-controller
  friendly_name: OPNsense Nedlukning

esp32:
  board: esp32-s3-devkitc-1
  framework:
    type: esp-idf

# Aktiver logning over USB
logger:

# Kablet netværk via WIZ850io (W5500)
ethernet:
  type: W5500
  clk_pin: GPIO12
  mosi_pin: GPIO11
  miso_pin: GPIO13
  cs_pin: GPIO10
  interrupt_pin: GPIO14
  reset_pin: GPIO9
  clock_speed: 25MHz
  # Valgfrit: Sæt fast IP for hurtigere opstart uden at vente på DHCP
  # manual_ip:
  #   static_ip: 192.168.1.50
  #   gateway: 192.168.1.1
  #   subnet: 255.255.255.0

# HTTP-klient til at kalde OPNsense API
http_request:
  verify_ssl: false
  timeout: 5s

# Overvågning af lokalets 230V strøm (via 5V lader + spændingsdeler til GPIO4)
binary_sensor:
  - platform: gpio
    pin:
      number: GPIO4
      mode: INPUT_PULLDOWN
    name: "Hovedstrøm i lokale"
    device_class: power
    filters:
      - delayed_off: 5s
    on_release:
      then:
        - logger.log: "Hovedstrøm slukket! Sender halt til OPNsense..."
        - http_request.post:
            url: "https://<OPNSENSE_IP>/api/core/system/halt"
            headers:
              Authorization: "Basic <DIN_BASE64_STRENG>"
              Content-Type: "application/json"
        - delay: 10s
        - http_request.post:
            url: "https://<OPNSENSE_IP>/api/core/system/halt"
            headers:
              Authorization: "Basic <DIN_BASE64_STRENG>"
              Content-Type: "application/json"
```

### 3. Hurtige tjekpunkter før du tester

* Direkte kabel eller switch: Hvis du sætter netværkskablet fra WIZ850io direkte i en ledig port på din OPNsense-PC (uden en switch imellem), slipper du for, at en switch også skal holdes på UPS. Husk blot at give porten på OPNsense en fast IP og oprette en firewall-regel, der tillader HTTPS (port 443) fra ESP32'ens IP til firewallen.
* Strøm til ESP32-S3 + WIZ850io: Begge moduler skal forsynes fra din lille UPS (f.eks. via USB-porten på UPS'en eller en 5V DC-udgang), så de forbliver tændt i de 15-20 sekunder, det tager at sende nedlukningskommandoen.
Hvis du vil have hjælp til det næste skridt, så fortæl mig:
* Om du kobler WIZ850io direkte i OPNsense eller via en switch
* Om du har brug for hjælp til firewall-reglen eller OPNsense brugerrettighederne til API-nøglen

## ESP32-S3-WROOM-1U bruger nøjagtig samme pinout og konfiguration som standard WROOM-1, da "U"-betegnelsen blot betyder, at modulet har et U.FL-stik til en ekstern Wi-Fi-antenne i stedet for en indbygget PCB-antenne. Da du kører kablet Ethernet via WIZ850io, behøver du slet ikke at tilslutte en antenne.

Her er de specifikke ting, du skal være opmærksom på ved netop WROOM-1U modulet:

### 1. Sikre GPIO-ben til WIZ850io og strømsensor

De ben, vi valgte før (GPIO 4, 9, 10, 11, 12, 13, 14), er 100 % sikre at bruge på alle varianter af ESP32-S3-WROOM-1U.
Hvis du flytter rundt på ledningerne, skal du dog undgå følgende ben på en WROOM-1U:

* GPIO 35, 36 og 37: Hvis dit modul har 8MB PSRAM (hedder typisk N8R8 eller N16R8 på skjoldet), er disse tre ben optaget internt til hukommelsen og vil få ESP'en til at crashe, hvis du bruger dem.
* GPIO 0, 3, 45 og 46: Er "strapping pins", som styrer boot-tilstand ved opstart. Hvis din 5V-mobiloplader holder et af disse ben højt eller lavt, når ESP32'en genstarter, kan den nægte at boote.
* GPIO 19 og 20: Bruges til indbygget USB.

### 2. Korrekt board-valg i ESPHome

Hvis din WROOM-1U sidder på et almindeligt udviklingsboard (f.eks. et DevKitC-1U), skal du blot bruge board: esp32-s3-devkitc-1 i din ```yaml-fil.

Har du en variant med 16MB Flash (står på metalhuset på modulet som N16), kan du specificere det for at udnytte hele pladsen, men standardindstillingen virker fint til dette projekt.

```yaml
esp32:
  board: esp32-s3-devkitc-1
  framework:
    type: esp-idf
```

### 3. Husk en fælles GND (Jord)

Når du forbinder din 5V mobiloplader (via spændingsdeleren på 10kΩ og 20kΩ) til GPIO4 på WROOM-1U, er det helt afgørende, at GND fra mobilopladeren er forbundet til GND på ESP32-S3-boardet. Uden en fælles GND kan ESP32'en ikke måle spændingsfaldet, når strømmen i lokalet slukkes.

Hvis du mangler det sidste for at få det op at køre, kan jeg hjælpe med:
Firewall-reglen og interface-opsætningen i OPNsense, hvis du sætter WIZ850io direkte i en port på firewallenDe præcise API-rettigheder for en begrænset bruger i OPNsense, så du ikke behøver bruge admin-kontoen

## ESP32-S3-WROOM-1-N16R8 (ofte trykt som N16R8, eller N8R8) betyder, at dit modul har 16MB Flash og 8MB Octal PSRAM.

Fordi dit modul har den store R8 (Octal PSRAM) hukommelse, er der to vigtige ting, du skal tilføje i din ESPHome-konfiguration, så den ikke fejler under opstart eller løber tør for RAM ved HTTPS-kald:

### 1. Opdateret ESP32- og PSRAM-blok til N16R8

Tilføj flash_size: 16MB og aktiver psram: i octal-tilstand i toppen af din ```yaml-fil:

```yaml
esp32:
  board: esp32-s3-devkitc-1
  flash_size: 16MB
  framework:
    type: esp-idf

psram:
  mode: octal
  speed: 80MHz
```

(Hvis modulet mod forventning skulle være en N8R8 med 8MB flash, sætter du bare flash_size: 8MB – ellers er resten identisk).

### 2. Vigtigt om GPIO-ben på en R8-model

På en R8-model (Octal PSRAM) er GPIO 35, 36 og 37 fysisk låst til den indbyggede PSRAM-chip.

* Brug ikke GPIO 35, 36 eller 37 til hverken WIZ850io eller din strømsensor.
* De ben, vi brugte i eksemplet tidligere (GPIO 4 til strømsensor, og GPIO 9, 10, 11, 12, 13, 14 til WIZ850io), ligger helt uden for det låste område og er 100 % sikre at bruge.

Nu er hardware- og ESPHome-delen på plads. Vil du have hjælp til at opsætte den begrænsede API-bruger i OPNsense eller netværksporten/firewall-reglen til din WIZ850io?
AI-svar kan indeholde fejl. Få flere oplysninger

## Ja, din ESP32-S3 kan nemt lukke din Home Assistant-PC ned samtidig med OPNsense. Den mest direkte metode er at sende et HTTP POST-kald til Home Assistants REST API (eller et webhook), som udløser handlingen hassio.host_shutdown.

Ved at bruge HTTP-kald direkte fra ESP32'en er den 100 % uafhængig og kan lukke både Home Assistant og OPNsense ned i én samlet sekvens, selvom netværket er ved at gå ned.

### Trin 1: Opret et Long-Lived Access Token i Home Assistant

For at ESP32'en må tale med Home Assistants API, skal den bruge en adgangsnøgle:

1. Åbn Home Assistant og klik på dit brugernavn nederst i venstre menu.
2. Gå til fanen Sikkerhed (Security) i toppen.
3. Rul helt ned til Langvarige adgangstokens (Long-Lived Access Tokens) og klik på Opret token.
4. Giv det et navn (f.eks. ESP32 Shutdown) og kopiér den lange token-streng med det samme (den vises kun én gang).

1a. Linux, macOS og nyere Windows (CMD / Terminal)

Kør følgende kommando i din terminal (udskift <HOME_ASSISTANT_IP> og <DIT_TOKEN>):

```bash
curl -X POST \
  -H "Authorization: Bearer <DIT_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{}' \
  http://<HOME_ASSISTANT_IP>:8123/api/services/hassio/host_shutdown
```

### Trin 2: Opdater din ESPHome yaml-kode

I din ESPHome-konfiguration udvider vi on_release-handlingen på din strømsensor (GPIO4), så den sender et HTTP-kald til Home Assistant før den lukker OPNsense ned (vigtigt, hvis Home Assistant og ESP32 kommunikerer gennem en switch eller router, som OPNsense styrer).
Her er den opdaterede binary_sensor-blok (resten af din N16R8 + WIZ850io kode forbliver uændret):

```yaml
binary_sensor:
  - platform: gpio
    pin:
      number: GPIO4
      mode: INPUT_PULLDOWN
    name: "Hovedstrøm i lokale"
    device_class: power
    filters:
      - delayed_off: 5s
    on_release:
      then:
        # 1. Luk Home Assistant PC ned først
        - logger.log: "Hovedstrøm slukket! Lukker Home Assistant ned..."
        - http_request.post:
            url: "http://<HOME_ASSISTANT_IP>:8123/api/services/hassio/host_shutdown"
            headers:
              Authorization: "Bearer <DIT_HA_LONG_LIVED_TOKEN>"
              Content-Type: "application/json"
            json: {}

        # 2. Vent et par sekunder så HA-kald er sendt sikkert afsted
        - delay: 3s

        # 3. Luk OPNsense ned
        - logger.log: "Lukker OPNsense ned..."
        - http_request.post:
            url: "https://<OPNSENSE_IP>/api/core/system/halt"
            headers:
              Authorization: "Basic <DIN_OPNSENSE_BASE64_STRENG>"
              Content-Type: "application/json"
```

(Bemærk: Hvis du kører Home Assistant med HTTPS/SSL, skal URL'en starte med https:// i stedet for http://).

Vigtige tjekpunkter til dette dobbelt-setup

* Rækkefølgen er vigtig. Home Assistant lukkes ned først, så netværket og routing gennem OPNsense stadig virker i det øjeblik, kaldet sendes.
* Installationstype. Kaldet /api/services/hassio/host_shutdown virker, hvis din PC kører Home Assistant OS (HAOS) eller Home Assistant Supervised. Kører du Home Assistant i Docker (Container) på f.eks. Ubuntu eller Proxmox, skal host-maskinen lukkes på en anden måde.
* UPS og BIOS. Husk at sætte både Home Assistant-PC'en, OPNsense, din ESP32-S3 og en eventuel switch mellem dem på din lille UPS, samt aktivere Restore on AC/Power Loss = Always On i BIOS på begge computere.

## jeg vil gerne have et relæ som slukket for 220v når alt er lukket ned

Et relæ, der afbryder 230V-strømmen fra UPS'en efter nedlukning, løser problemet med, at PC'erne skal opleve et fuldt strømsvigt for at kunne tænde automatisk næste gang. Den sikreste løsning er at bruge et 3.3V-kompatibelt relæmodul (med optokobler) tilsluttet GPIO32 (CFG) eller GPIO14 på din WT32-ETH01, og sætte relæet til at afbryde strømmen ca. 60-90 sekunder efter nedlukningskommandoen.

Sikkerhedsbemærkning: Da dette involverer 230V netspænding, skal relæet monteres i en godkendt, berøringssikker kapsling/dåse, og installationen på 230V-siden bør udføres efter gældende sikkerhedsregler.

### 1. Hvilket relæ skal du vælge?

WT32-ETH01 arbejder med 3.3V logik på sine GPIO-ben. Mange billige 5V-relæmoduler slår ikke ordentligt til eller fra med 3.3V.

* Vælg et 3.3V relæmodul med optokobler (eller et 5V-modul med "High/Low level trigger" jumper sat til Low, som forsynes med 5V på VCC, men trigges med 3.3V).
* Kontaktsæt (NC vs. NO): Du kan enten bruge NO (Normally Open), hvor relæet holdes trukket, mens lokalet er tændt (koster lidt strøm, men slukker automatisk hvis ESP32'en selv mister strømmen til sidst), eller NC (Normally Closed), hvor relæet kun trækker i et par sekunder for at afbryde strømmen.
  * Anbefaling: Brug NO (Normally Open) til PC'erne, eller lad relæet afbryde en kontaktor/strømskinne. Når WT32-ETH01 til sidst selv slukker (eller hvis du lader relæet slukke for selve UPS-udgangen til PC'erne), falder relæet tilbage og afbryder 230V helt.

### 2. Forbindelse til WT32-ETH01

På WT32-ETH01 er de fleste ben optaget af Ethernet. De to bedste ledige ben til et relæ er GPIO14 (mærket IO14) eller GPIO32 (mærket CFG).

|Relæmodul Pin|WT32-ETH01 Pin|Funktion|
|:---|:---|:---|
|VCC|5V (eller 3V3)|Strøm til relæspolen (afhænger af relætypen)|
|GND|GND|Fælles jord|
|IN (Signal)|GPIO14 (IO14)|Styresignal fra ESP32|

***(Bemærk: Undgå GPIO12 (IO12) til relæet, da et aktivt signal på GPIO12 under opstart kan forhindre ESP32'en i at boote).***

### 3. Opdateret ESPHome YAML med relæ-sekvens

I koden herunder tænder relæet automatisk (restore_mode: ALWAYS_ON), så snart WT32-ETH01 får strøm, når I tænder for lokalet. Når hovedstrømmen slukkes, lukkes Home Assistant og OPNsense ned først, og efter 90 sekunder slår relæet 230V-strømmen til PC'erne fra.

```yaml
# Relæ til at afbryde 230V efter nedlukning
switch:
  - platform: gpio
    pin: GPIO14
    id: pc_power_relay
    name: "230V Strøm til PC'er"
    # Tænd automatisk for relæet, når lokalet får strøm igen
    restore_mode: ALWAYS_ON

# Overvågning af lokalets 230V strøm via 5V lader på IO4
binary_sensor:
  - platform: gpio
    pin:
      number: GPIO4
      mode: INPUT_PULLDOWN
    name: "Hovedstrøm i lokale"
    device_class: power
    filters:
      - delayed_off: 5s
    on_release:
      then:
        # 1. Luk Home Assistant PC ned
        - logger.log: "Hovedstrøm slukket! Lukker Home Assistant ned..."
        - http_request.post:
            url: "http://<HOME_ASSISTANT_IP>:8123/api/services/hassio/host_shutdown"
            headers:
              Authorization: "Bearer <DIT_HA_LONG_LIVED_TOKEN>"
              Content-Type: "application/json"
            json: {}

        - delay: 3s

        # 2. Luk OPNsense ned
        - logger.log: "Lukker OPNsense ned..."
        - http_request.post:
            url: "https://<OPNSENSE_IP>/api/core/system/halt"
            headers:
              Authorization: "Basic <DIN_OPNSENSE_BASE64_STRENG>"
              Content-Type: "application/json"

        # 3. Vent 90 sekunder så begge PC'er er 100% slukket
        - logger.log: "Venter 90 sekunder på fuld nedlukning..."
        - delay: 90s

        # 4. Afbryd 230V via relæet
        - logger.log: "Afbryder 230V strøm til PC'er!"
        - switch.turn_off: pc_power_relay
```

### Hvad sker der, når I kommer tilbage og tænder lokalet?

1. I tænder for hovedafbryderen i lokalet.
2. UPS'en får strøm igen, og WT32-ETH01 starter op (eller vågner).
3. Fordi relæet har restore_mode: ALWAYS_ON, trækker WT32-ETH01 relæet med det samme, så der kommer 230V ud til både Home Assistant-PC'en og OPNsense.
4. Begge PC'er oplever nu, at strømmen vender tilbage (pga. BIOS-indstillingen Restore on AC/Power Loss = Always On), og starter helt automatisk op.

***(Tip: Hvis WT32-ETH01 også sidder på den lille UPS og ikke nåede at løbe tør for batteri, mens lokalet var slukket, skal du tilføje en on_press: på din GPIO4-sensor, som kører - switch.turn_on: pc_power_relay, så relæet også tænder igen, hvis WT32-ETH01 aldrig var slukket).***

## Relæet skal tænde når vores binary sensor ser spænding

Ved at styre relæet direkte ud fra din binary_sensor (med både on_press og on_release) sikrer du, at relæet altid følger spændingen i lokalet – uanset om din WT32-ETH01 har været helt slukket eller har holdt sig vågen på UPS'en.

Her er den tilpassede YAML-kode, hvor relæet tænder øjeblikkeligt, så snart sensoren på GPIO4 registrerer spænding (on_press), og afbryder 90 sekunder efter, at spændingen forsvinder (on_release):

```yaml
# Relæ til at styre 230V strøm til PC'er
switch:
  - platform: gpio
    pin: GPIO14
    id: pc_power_relay
    name: "230V Strøm til PC'er"
    # Starter som slukket (OFF) ved boot, indtil sensoren på GPIO4 bekræfter spænding
    restore_mode: ALWAYS_OFF

# Overvågning af 230V strøm via 5V lader + spændingsdeler på IO4
binary_sensor:
  - platform: gpio
    pin:
      number: GPIO4
      mode: INPUT_PULLDOWN
    name: "Hovedstrøm i lokale"
    device_class: power
    filters:
      # Kort filter ved tænding (1s) og slukning (5s) for at undgå elektrisk støj
      - delayed_on: 1s
      - delayed_off: 5s

    # TÆND: Når sensoren ser spænding, trækkes relæet med det samme
    on_press:
      then:
        - logger.log: "Spænding registreret i lokale! Tænder relæ til PC'er..."
        - switch.turn_on: pc_power_relay

    # SLUK: Når spændingen forsvinder, lukkes alt ned i rækkefølge
    on_release:
      then:
        # 1. Luk Home Assistant PC ned
        - logger.log: "Hovedstrøm slukket! Lukker Home Assistant ned..."
        - http_request.post:
            url: "http://<HOME_ASSISTANT_IP>:8123/api/services/hassio/host_shutdown"
            headers:
              Authorization: "Bearer <DIT_HA_LONG_LIVED_TOKEN>"
              Content-Type: "application/json"
            json: {}

        - delay: 3s

        # 2. Luk OPNsense ned
        - logger.log: "Lukker OPNsense ned..."
        - http_request.post:
            url: "https://<OPNSENSE_IP>/api/core/system/halt"
            headers:
              Authorization: "Basic <DIN_OPNSENSE_BASE64_STRENG>"
              Content-Type: "application/json"

        # 3. Vent 90 sekunder på fuld nedlukning af begge PC'er
        - logger.log: "Venter 90 sekunder før 230V afbrydes..."
        - delay: 90s

        # 4. Sluk relæet så 230V fra UPS'en afbrydes
        - logger.log: "Afbryder 230V strøm til PC'er!"
        - switch.turn_off: pc_power_relay
```

### Sådan opfører systemet sig nu i alle scenarier:

* Ved opstart (koldstart): Relæet starter slukket (ALWAYS_OFF), så PC'erne ikke får strøm, før sensoren på GPIO4 har været stabil i 1 sekund (delayed_on: 1s). Derefter udløses on_press, og relæet tænder.
* Hvis strømmen kommer hurtigt tilbage (mens UPS'en stadig kører): Hvis I slukker lokalet, men ombestemmer jer efter 20 sekunder og tænder igen, vil on_press sørge for, at relæet forbliver tændt (eller tænder igen). (Bemærk: Hvis du vil være sikker på, at en igangværende 90-sekunders nedtælling afbrydes helt, hvis strømmen kommer tilbage midt i forløbet, kan det også nemt tilføjes med et script-blok).

Vil du have mig til at lægge nedlukningssekvensen i en ESPHome script-blok, så en igangværende nedtælling automatisk afbrydes, hvis strømmen kommer tilbage inden de 90 sekunder er gået?

## ja tak

Ved at flytte nedlukningssekvensen over i en script-blok med mode: restart (eller ved at stoppe scriptet med script.stop), kan vi afbryde nedtællingen øjeblikkeligt, hvis spændingen vender tilbage.

Her er den komplette og samlede ESPHome YAML-konfiguration til din WT32-ETH01, hvor alle delene (Ethernet, sensor, relæ og afbrydeligt nedlukningsscript) er samlet ét sted:

```yaml
esphome:
  name: wt32-shutdown-controller
  friendly_name: Lokalets Strømvagt

esp32:
  board: wt32-eth01
  framework:
    type: arduino

logger:

# Indbygget Ethernet på WT32-ETH01 (LAN8720)
ethernet:
  type: LAN8720
  mdc_pin: GPIO23
  mdio_pin: GPIO18
  clk:
    pin: GPIO0
    mode: CLK_EXT_IN
  phy_addr: 1
  power_pin: GPIO16

http_request:
  verify_ssl: false
  timeout: 5s

# Relæ til at styre 230V strøm til PC'er
switch:
  - platform: gpio
    pin: GPIO14
    id: pc_power_relay
    name: "230V Strøm til PC'er"
    restore_mode: ALWAYS_OFF

# Script der håndterer nedlukningen, så den kan afbrydes undervejs
script:
  - id: shutdown_sequence
    mode: single
    then:
      # 1. Luk Home Assistant PC ned
      - logger.log: "Hovedstrøm slukket! Lukker Home Assistant ned..."
      - http_request.post:
          url: "http://<HOME_ASSISTANT_IP>:8123/api/services/hassio/host_shutdown"
          headers:
            Authorization: "Bearer <DIT_HA_LONG_LIVED_TOKEN>"
            Content-Type: "application/json"
          json: {}

      - delay: 3s

      # 2. Luk OPNsense ned
      - logger.log: "Lukker OPNsense ned..."
      - http_request.post:
          url: "https://<OPNSENSE_IP>/api/core/system/halt"
          headers:
            Authorization: "Basic <DIN_OPNSENSE_BASE64_STRENG>"
            Content-Type: "application/json"

      # 3. Vent 90 sekunder på fuld nedlukning af begge PC'er
      - logger.log: "Venter 90 sekunder før 230V afbrydes..."
      - delay: 90s

      # 4. Sluk relæet så 230V fra UPS'en afbrydes
      - logger.log: "Afbryder 230V strøm til PC'er!"
      - switch.turn_off: pc_power_relay

# Overvågning af 230V strøm via 5V lader + spændingsdeler på IO4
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
        - logger.log: "Spænding registreret! Nedlukning afbrudt (hvis aktiv) og relæ tændt."
        - switch.turn_on: pc_power_relay

    # SLUK: Start nedlukningsscriptet
    on_release:
      then:
        - script.execute: shutdown_sequence
```

### En vigtig ekstra sikkerhed ved "fortrydelse"

Hvis I slukker lokalet, venter 15 sekunder (så Home Assistant og OPNsense er begyndt at lukke ned), og derefter tænder strømmen igen inden de 90 sekunder er gået, vil script.stop forhindre relæet i at slukke.

* Konsekvens: PC'erne vil stadig slukke færdigt pga. API-kaldet, men fordi relæet aldrig tog strømmen fra dem, starter de ikke automatisk op igen.
* Løsning (hvis I vil gardere jer mod det): Hvis I blot venter 2 minutter, før I tænder igen (så relæet har nået at slukke og tænde), genstarter begge PC'er helt af sig selv. Alternativt kan I altid slukke og tænde relæet manuelt via ESPHomes webgrænseflade (hvis I aktiverer web_server: i koden).

Hvis du vil have tilføjet en lokal webgrænseflade på WT32-ETH01 (så du kan styre relæet manuelt via en browser, hvis Home Assistant er slukket), eller har brug for hjælp til OPNsense API-rettighederne, så sig til!

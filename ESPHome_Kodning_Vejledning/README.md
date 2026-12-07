# Vejledning i kodning med ESPHome

## Filstrukturen for denne vejledning i Home Assistant & ESPHome med Packages

```text
config
  ├─ esphome
  │    ├─ packages
  │    │    ├─ boards
  │    │    │    ├─ esp32-wroom32d-usbc.yaml
  │    │    │    ├─ xiao-s3.yaml
  │    │    │    └─
  │    │    ├─ wiz850io_ethernet.yaml
  │    │    ├─ web_server.yaml
  │    │    ├─ mcp23017_input_v1.yaml
  │    │    ├─ mcp23017_input_v2.yaml # Kalder Home Assistant group entity
  │    │    ├─ mcp23017_input_v3.yaml # Kalder Home Assistant script med parameter
  │    │    ├─ dsb_lyssignal_2lys.yaml
  │    │    ├─ dsb_dvaerg_2lys.yaml
  │    │    ├─ dsb_dvaerg_3lys.yaml
  │    │    └─ dsb_vingesignal_2arm.yaml
  │    │
  │    ├─ ju-esp32-wiz850io.yaml
  │    │
  │    └─ secrets.yaml
  ├─ tts
  │    ├─ 
  │    └─
  ├─ www
  │    ├─ 
  │    └─
  ├─ automations.yaml
  ├─ configuration.yaml
  ├─ scenes.yaml
  ├─ scripts.yaml
  └─ secrets.yaml
```

## Ethernet interface (LAN 10/100Mb) med WIZ850io

### Her er en basic opsætning af ESP32-Wroom-32D & WIZ850io

* Her bliver vist brug af substitutions,
* Her er vist en Switch, som kan tænde og slukke (LED D2) fra HomeAssistant
* Her er vist en Button, så man fra HomeAssistant kan Restarte ESP32
* Her er en Webserver, med brugernavn og password
* link til siden [Test af ESP32-Wroom-32D & WIZ850io](./esp32-wiz850io.md)

## Hvordan kan vi bruge ESPHome Packages format

* Her forsøger vi at pakke det hele ned i [ESPHome Packages](https://esphome.io/components/packages/), så det hele bliver mere medgørlig når koden vokser.
* Der er også til føjet en MCP23017, som skal tage sig af Sporbesat sensorne.
* opsætningen at MCP23017, viser også hvordan man kan genbruge en ESPHome Package.
* Web-Serveren's brugernavn & Password er flyttet til ESPHome's secrets.yaml fil
* Link til siden [Sådan kan det se ud hvis vi bruger ESPHome Packages format](./ESPHomePackagesFormat.md).

## Sådan kalder vi en Home Assistant group entity fra ESPHome

* mcp23017_input.yaml koden ændres til ved input low at tænde  en homeassistant gruppe
* jeg tænker her på når et spor bliver besat skal vi have de løde lamper til at tænde i sporet, der kan være flere i samme spor, så jeg bruger en HA-Gruppe til at tænde dem.
* Link til siden [Sådan kalder vi en Home Assistant group entity fra ESPHome](./KaldHomeAssistantGroupEntity.md).

## Sådan kalder vi et Home Assistant Script med parameter

* on_release vil jeg gerne kalde et homeassistant script med 2 parameter
* on_release er ikke så simpel at vi kan bare slukke den røde lampe, vi skal måske tænde den grønne, hvis sporet indgår i en togvej, eller måske opløse en togvej, derfor vil jeg kalde et HA-Script med parameter, og få den rette handling udført.
* Nu begynder koden at blive rigtig lang så det er rart ikke at skulle indsætte kopi med små ændringer, men bare tilføje parameter.
* Link til siden [Sådan kalder vi et Home Assistant Script med parameter](./KaldHomeassistantScriptMedParameter.md)

## Sæt signal billeder med PCA9685

* her er eksamble på flere signaler på den samme esp
* Her er et samlet eksempel på, hvordan din hovedfil (esp32-wiz850io.yaml) ser ud, når du har flere forskellige DSB Epoke III-signaler på den samme ESP32. For at dække en typisk dansk station i Epoke III er her både:
  * Et 3-lys indkørselssignal (dsb_lyssignal_3lys.yaml)
  * Et 2-lys udkørselssignal (dsb_lyssignal_2lys.yaml – ny lille fil herunder)
  * Et 1-vinget armsignal på servo (dsb_vingesignal_1arm.yaml)
* Link til siden [Sæt signal billeder med PCA9685](./SetSignalBillederMedPCA9685.md)
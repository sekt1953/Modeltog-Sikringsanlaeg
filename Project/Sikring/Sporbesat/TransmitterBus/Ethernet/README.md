# ESPHome med Ethernet med WIZ850io

## Her er en basic opsætning af ESP32 Wroom32D & WIZ850io

* Her bliver vist brug af substitutions,
* Her er vist en Switch, som kan tænde og slukke (LED D2) fra HomeAssistant
* Her er vist en Button, så man fra HomeAssistant kan Restarte ESP32
* Her er en Webserver, med brugernavn og password
* link til siden [Test af ESP32-Wroom32D & wiz850io](./esp32-wiz850io.md)

## Hvordan man kan bruge ESPHome Packages format

* Her forsøger vi at pakke det hele ned i [ESPHome Packages](https://esphome.io/components/packages/), så det hele bliver mere medgørlig når koden volser.
* Der er også til føjet en MCP23017, som skal tage sig af Sporbesat sensorne.
* opsætningen at MCP23017, viser også hvordan man kan genbruge en ESPHome Package.
* Link tiol siden [Sådan kan det se ud hvis vi bruger ESPHome Packages format](./ESPHomePackagesFormat.md)
* Web-Serveren's brugernavn & Password er flyttet til ESPHome's secrets.yaml fil

## Sådan tænder en ESP en HomeAssistant Gruppe

* mcp23017_input.yaml koden ændres til ved input low at tænde  en homeassistant gruppe
* Link til siden [Sådan tænder en ESP en HomeAssistant Gruppe](./SådanTænderESP_HomeAssistantGruppe.md)

## Kald homeassistant script med parameter tilføjet

* on_release vil jeg gerne kalde et homeassistant script med 2 parameter
* Nu begynder koden at blive rigtig lang så det er rart ikke ak skulle indsætte kopi med små ændringer, men bare tilføje parameter.
* Link til siden [Kald homeassistant script med parameter](./KaldHomeassistantScriptMedParameter.md)
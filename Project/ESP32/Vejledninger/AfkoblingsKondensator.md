# Afkoblings kondensator og brug af disse

## Ethernet med et WIZ850io-modul

Når du bruger kablet Ethernet med et WIZ850io-modul i stedet for Wi-Fi, slipper du helt for de store, pludselige Wi-Fi-strømspidser – og dit samlede strømforbrug bliver langt mere jævnt og forudsigeligt.

En WIZ850io (med W5500-chippen) trækker typisk kun ca. 130 mA – 150 mA ved 3,3 V under fuld trafik, og en ESP32-S3 uden Wi-Fi/Bluetooth ligger omkring 50 mA – 100 mA. Det betyder, at dit print i praksis trækker markant mindre end de 1,5 A på 12 V-siden – så din DMP3099LQ-13 vil køre helt koldt og ubesværet.

### 3 gode råd til dit layout med WIZ850io og 4-lags print

* **Hold 47 µF – 100 µF bulk-kondensatoren på 12 V-indgangen:** Selvom du ikke har Wi-Fi-spidser, er en elektrolyt- eller polymerkondensator på 47 µF – 100 µF (min. 25 V) lige efter DMP3099LQ-13 stadig guld værd til at filtrere støj fra de andre enheder, der deler din RS-100-12 strømforsyning.
* **Giv WIZ850io sin egen lokale 10 µF + 100 nF afkobling:** Selvom WIZ850io-modulet har små kondensatorer indbygget, skifter Ethernet-transceiveren (PHY) hurtigt ved 100 Mbps. Sæt en 10 µF + 100 nF helt tæt på modulet's 3V3 og GND-ben på dit print, så højfrekvent støj fra netværkskablet ikke forplanter sig til din ESP32-S3.
* **Udnyt dit 4-lags print til SPI-signalerne:** Da WIZ850io kommunikerer via hurtig SPI (op til 33–80 MHz på W5500), er et 4-lags print ideelt. Læg et ubrudt GND-plan på lag 2 (lige under komponenterne) og hold SPI-banerne (SCLK, MOSI, MISO, CS) korte og direkte – det giver en klippestabil netværksforbindelse uden pakketab.

Dit strømdesign med DMP3099LQ-13, RS-100-12 og 4-lags print hænger rigtig godt sammen. Hvis du har brug for sparring på lagstablingen (stackup), 12 V til 3,3 V regulatoren eller SPI-routing til WIZ850io, siger du bare til!

## jeg har  nogle mcp23017 og nogle pca9685 som via uln2803a driver nogle led, som forsynes fra seperat power

Det giver endnu mere mening nu! Når dine LED'er og deres strømforbrug kører via ULN2803A på en separat strømforsyning, så belaster de slet ikke din DMP3099LQ-13 på logik-siden.

Både MCP23017 og PCA9685 trækker under 1–2 mA hver på logiksiden, så din 12 V-indgang gennem DMP3099LQ-13 skal kun forsyne ESP32-S3, WIZ850io og lidt logik – altså langt under 0,5 A i alt på 12 V-siden.

Men når du kombinerer logik (3,3 V) og en separat LED-strømforsyning gennem ULN2803A, er der 3 vigtige ting i dit design og layout, du skal være opmærksom på:

### 1. Fælles stel (GND) mellem de to strømforsyninger

* Skal forbindes: Stel (GND) fra den separate LED-strømforsyning og GND på dit logik-print (RS-100-12) skal forbindes sammen, for at ULN2803A kan trække strømmen fra LED'erne ned til stel.
* Undgå ground loops (stelsløjfer): Forbind de to GND-forbindelser ét enkelt, veldefineret sted på dit print (stjernepunkt) – ideelt lige ved ULN2803A-kredsene. Så undgår du, at de høje returstrømme fra dine LED'er løber tværs hen over det følsomme GND-plan under din ESP32-S3 og WIZ850io.

### 2. COM-benet (ben 10) på ULN2803A

* Til rene LED'er (resistive belastninger): Du kan enten lade ben 10 (COM) være uforbundet (NC) eller forbinde det til den separate LED-forsynings plus-side (aldrig til din 3,3 V logik!).
* Hvis der er lange ledninger ud til LED'erne: Forbind COM (ben 10) til LED-forsyningens +V. De indbyggede frihjulsdioder i ULN2803A vil da beskytte transistorerne mod induktive spændingsspidser fra lange kabler.

### 3. I2C-bussen (MCP23017 + PCA9685 + ESP32-S3)

* Brug 3,3 V til hele logiksiden: Både MCP23017 og PCA9685 kører fint på 3,3 V, hvilket passer direkte til ESP32-S3 uden level-shifters, og de driver nemt indgangene på ULN2803A (som kun kræver ca. 2,4 V–3 V for at åbne helt).
* Én samlet pull-up modstand: Husk at der kun skal sidde ét sæt pull-up modstande (typisk 2,2 kΩ – 4,7 kΩ til 3,3 V) på SDA og SCL for hele bussen.
* Strømbegrænsning ved PWM: Hvis du styrer mange LED'er med PWM fra PCA9685 samtidigt, tænder og slukker de i takt. Det kan give en del støj på den separate LED-forsyning, så giv også LED-forsyningens indgang på printet en god afkoblingskondensator (f.eks. 100 µF – 470 µF).
Har du også brug for omvendt polaritetsbeskyttelse på den separate LED-strømforsyning, eller vil du gerne vende routing af GND-planet mellem logik- og effektdelen på dit 4-lags print?
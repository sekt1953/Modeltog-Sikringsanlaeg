# software til at læse loko nr. fra DCC Railcom for esp32

## er der et bibliotek med software til at læse loko nr. fra DCC Railcom for esp32

Ja, biblioteket DCC-LocoAddr til ESP32 kan læse lokomotivnumre direkte via RailCom.

Det er udviklet specifikt til at opfange tovejs-feedback (Channel 1) fra skinnerne ved hjælp af ESP32'ens hardware-UART.

### Relevante biblioteker og projekter

* DCC-LocoAddr (PlatformIO / C++). Det mest direkte bibliotek til formålet, som afkoder både korte og lange DCC-lokomotivadresser via UART (250.000 baud, 8N1).
* Railcom-Detector-Display. Et komplet open-source projekt på GitHub af samme udvikler, der viser selve koden til at modtage adressen på en ESP32-WROOM-32, tjekke signalets stabilitet og sende det videre til et display.
* Locoduino RailCom-eksempler. På Locoduino findes kodeeksempler (bl.a. railcom_detector_ESP32 og railcom_detector_inClass), der bruger FreeRTOS til at håndtere op til tre RailCom-detektorer på én ESP32.
* DCC-esp32 (Rust). Hvis du programmerer i Rust, findes projektet DCC-esp32 på GitHub, som har indbygget RailCom-håndtering til ESP32-C6.

### Vigtigt om hardware

Softwaren kan ikke stå alene, da ESP32 ikke må kobles direkte til skinnerne:

* Detektorkredsløb. Du skal bruge et analogt kredsløb med strømføler-modstande og en komparator (f.eks. LM339), der opfanger strømpulserne i RailCom-pausen (cutout) og omsætter dem til et digitalt 3,3V UART-signal.
* Central med RailCom. Din DCC-central skal understøtte og have aktiveret RailCom-cutout, for at lokomotivets dekoder kan sende sit nummer tilbage.
Hvis du fortæller mig:
* Hvilket udviklingsmiljø du bruger (Arduino IDE, PlatformIO eller ESP-IDF)
* Om du allerede har et detektor-print (f.eks. DIY, Tams eller ESU)

Så kan jeg hjælpe med konkret opsætning eller kodeeksempler til din ESP32.

AI kan begå fejl, så sørg for at dobbelttjekke dens svar 

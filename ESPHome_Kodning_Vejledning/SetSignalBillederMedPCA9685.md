# Sæt signal billeder med PCA9685

## jeg vil gerne have et eksamble på flere signaler på den samme esp

Her er et samlet eksempel på, hvordan din hovedfil (esp32-wiz850io.yaml) ser ud, når du har flere forskellige DSB Epoke III-signaler på den samme ESP32.
For at dække en typisk dansk station i Epoke III er her både:

1. Et 3-lys indkørselssignal (dsb_lyssignal_3lys.yaml)
2. Et 2-lys udkørselssignal (dsb_lyssignal_2lys.yaml – ny lille fil herunder)
3. Et 1-vinget armsignal på servo (dsb_vingesignal_1arm.yaml)

### 1. Den lille ekstra package-fil til udkørselssignal: packages/dsb_lyssignal_2lys.yaml

Opret denne fil i din packages-mappe til dine 2-lys signaler (Rød / Grøn):

```yaml
output:
  - platform: pca9685
    pca9685_id: ${pca_id}
    id: "${sig_id}_roed_out"
    channel: ${ch_roed}
  - platform: pca9685
    pca9685_id: ${pca_id}
    id: "${sig_id}_groen_out"
    channel: ${ch_groen}

light:
  - platform: monochromatic
    id: "${sig_id}_roed"
    output: "${sig_id}_roed_out"
    default_transition_length: 0.3s
    internal: true
  - platform: monochromatic
    id: "${sig_id}_groen"
    output: "${sig_id}_groen_out"
    default_transition_length: 0.3s
    internal: true

select:
  - platform: template
    name: "${sig_navn}"
    id: "${sig_id}_billede"
    optimistic: true
    options:
      - "Stop (Rød)"
      - "Kør (Grøn)"
      - "Slukket"
    initial_option: "Stop (Rød)"
    on_value:
      - if:
          condition:
            lambda: 'return x == "Stop (Rød)";'
          then:
            - light.turn_on: "${sig_id}_roed"
            - light.turn_off: "${sig_id}_groen"
      - if:
          condition:
            lambda: 'return x == "Kør (Grøn)";'
          then:
            - light.turn_off: "${sig_id}_roed"
            - light.turn_on: "${sig_id}_groen"
      - if:
          condition:
            lambda: 'return x == "Slukket";'
          then:
            - light.turn_off: "${sig_id}_roed"
            - light.turn_off: "${sig_id}_groen"
```

### 2. Din samlede hovedfil: esp32-wiz850io.yaml

Her er to PCA9685-kort tilsluttet samme I2C-bus:

* pca_lys (0x40) kører på 1000 Hz og styrer op til 16 lysdioder (fordelt på flere signaler).
* pca_servo (0x41) kører på 50 Hz og styrer op til 16 servoer til vingesignaler.

***(Hvis du kun bruger lyssignaler, udelader du blot pca_servo og vingesignalet).***

```yaml
substitutions:
  esphome_name: "esp32-wiz850io"
  esphome_friendly_name: "ESP32 Station Nord"

  # I2C Port settings  
  i2c_sda: "21"
  i2c_scl: "22"
  i2c_scan: "true"
  i2c_id: "bus_a"
  i2c_frequency: "100kHz"

  # Ethernet pins
  eth_type: W5500
  eth_clk: GPIO18
  eth_mosi: GPIO23
  eth_miso: GPIO19
  eth_cs: GPIO16
  eth_interrupt: GPIO4
  eth_reset: GPIO25

esphome:
  name: ${esphome_name}
  friendly_name: ${esphome_friendly_name}

esp32:
  board: esp32dev
  framework:
    type: esp-idf

i2c:
  - id: ${i2c_id}
    sda: ${i2c_sda}
    scl: ${i2c_scl}
    scan: ${i2c_scan}  
    frequency: ${i2c_frequency}

# To PCA9685-moduler på samme I2C-bus
pca9685:
  - id: pca_lys
    address: 0x40
    i2c_id: ${i2c_id}
    frequency: 1000

  - id: pca_servo
    address: 0x41
    i2c_id: ${i2c_id}
    frequency: 50

packages:
  ethernet_wiz850io: !include packages/wiz850io_ethernet.yaml
  web_server: !include packages/web_server.yaml

  # --- SIGNAL 1: Indkørselssignal A (3 lys på kanal 0, 1, 2) ---
  signal_ia: !include
    file: packages/dsb_lyssignal_3lys.yaml
    vars:
      pca_id: "pca_lys"
      sig_id: "sig_ia"
      sig_navn: "Indkørsel I A"
      ch_roed: "0"
      ch_groen: "1"
      ch_gul: "2"

  # --- SIGNAL 2: Udkørselssignal Spor 1 (2 lys på kanal 3, 4) ---
  signal_u1: !include
    file: packages/dsb_lyssignal_2lys.yaml
    vars:
      pca_id: "pca_lys"
      sig_id: "sig_u1"
      sig_navn: "Udkørsel U 1"
      ch_roed: "3"
      ch_groen: "4"

  # --- SIGNAL 3: Udkørselssignal Spor 2 (2 lys på kanal 5, 6) ---
  signal_u2: !include
    file: packages/dsb_lyssignal_2lys.yaml
    vars:
      pca_id: "pca_lys"
      sig_id: "sig_u2"
      sig_navn: "Udkørsel U 2"
      ch_roed: "5"
      ch_groen: "6"

  # --- SIGNAL 4: Vingesignal B (Servo på kanal 0 på servo-kortet) ---
  signal_vb: !include
    file: packages/dsb_vingesignal_1arm.yaml
    vars:
      pca_id: "pca_servo"
      sig_id: "sig_vb"
      sig_navn: "Vingesignal B"
      kanal: "0"

logger:

api:
  encryption:
    key: !secret api_key_omjk

ota:
  - platform: esphome
    encryption:

button:
  - platform: restart
    name: "Genstart ${esphome_friendly_name}"
```

#### Overblik over kanalerne i dette eksempel

* Kort 1 (0x40 - Lys): Bruger kanal 0–6 til de tre lyssignaler. Du har stadig kanal 7–15 fri til flere signaler (f.eks. dværgsignaler eller fremskudte signaler).
* Kort 2 (0x41 - Servo): Bruger kanal 0 til vingesignalet og har kanal 1–15 fri til flere arm-signaler eller sporskiftemotorer.
* Husk det vigtigste: Hvert signal skal have et helt unikt sig_id (f.eks. sig_ia, sig_u1, sig_u2), så ESPHome holder styr på de interne lys og servoer hver for sig.

## Package-filer til DSB dværgsignaler (med 2 eller 3 hvide/røde lys) eller 2-vingede armsignaler (med 2 servoer til Stop, Kør og Kør med begrænset hastighed)

Her er de tre package-filer, der dækker DSB dværgsignaler (både 2-lys og 3-lys fra Epoke III) samt 2-vingede armsignaler.

I Epoke III viste DSB's dværgsignaler typisk følgende signalbilleder:

* 2-lys dværgsignal (Rangerdværg): To hvide lys vandret (Stop / Forbud mod forbikørsel) eller to hvide lys skråt (Forbikørsel tilladt).
* 3-lys dværgsignal (Hoveddværg): Ét rødt lys (Stop), ét hvidt lys (Forbikørsel tilladt under rangering) og to hvide lys skråt (Kør / Togvej sikret).

### 1. DSB 2-lys Dværgsignal: packages/dsb_dvaerg_2lys.yaml

Bruger 2 PWM-kanaler på PCA9685 (ch_hvid1 og ch_hvid2).

```yaml
output:
  - platform: pca9685
    pca9685_id: ${pca_id}
    id: "${sig_id}_hvid1_out"
    channel: ${ch_hvid1}
  - platform: pca9685
    pca9685_id: ${pca_id}
    id: "${sig_id}_hvid2_out"
    channel: ${ch_hvid2}

light:
  - platform: monochromatic
    id: "${sig_id}_hvid1"
    output: "${sig_id}_hvid1_out"
    default_transition_length: 0.3s
    internal: true
  - platform: monochromatic
    id: "${sig_id}_hvid2"
    output: "${sig_id}_hvid2_out"
    default_transition_length: 0.3s
    internal: true

select:
  - platform: template
    name: "${sig_navn}"
    id: "${sig_id}_billede"
    optimistic: true
    options:
      - "Stop (2 hvide vandret)"
      - "Forbikørsel tilladt (2 hvide skråt)"
      - "Slukket"
    initial_option: "Stop (2 hvide vandret)"
    on_value:
      - if:
          condition:
            lambda: 'return x == "Stop (2 hvide vandret)";'
          then:
            - light.turn_on: "${sig_id}_hvid1"
            - light.turn_off: "${sig_id}_hvid2"
      - if:
          condition:
            lambda: 'return x == "Forbikørsel tilladt (2 hvide skråt)";'
          then:
            - light.turn_off: "${sig_id}_hvid1"
            - light.turn_on: "${sig_id}_hvid2"
      - if:
          condition:
            lambda: 'return x == "Slukket";'
          then:
            - light.turn_off: "${sig_id}_hvid1"
            - light.turn_off: "${sig_id}_hvid2"
```

***(Bemærk: De fleste modeljernbane-dværgsignaler kobler de to vandrette lys sammen på én ledning og de to skrå lys sammen på den anden ledning – derfor styrer hvid1 de vandrette og hvid2 de skrå).***

### 2. DSB 3-lys Dværgsignal (Hoveddværg): packages/dsb_dvaerg_3lys.yaml

Bruger 3 PWM-kanaler (ch_roed, ch_hvid_nederst og ch_hvid_skraa).

```yaml
output:
  - platform: pca9685
    pca9685_id: ${pca_id}
    id: "${sig_id}_roed_out"
    channel: ${ch_roed}
  - platform: pca9685
    pca9685_id: ${pca_id}
    id: "${sig_id}_hvid1_out"
    channel: ${ch_hvid_nederst}
  - platform: pca9685
    pca9685_id: ${pca_id}
    id: "${sig_id}_hvid2_out"
    channel: ${ch_hvid_skraa}

light:
  - platform: monochromatic
    id: "${sig_id}_roed"
    output: "${sig_id}_roed_out"
    default_transition_length: 0.3s
    internal: true
  - platform: monochromatic
    id: "${sig_id}_hvid1"
    output: "${sig_id}_hvid1_out"
    default_transition_length: 0.3s
    internal: true
  - platform: monochromatic
    id: "${sig_id}_hvid2"
    output: "${sig_id}_hvid2_out"
    default_transition_length: 0.3s
    internal: true

select:
  - platform: template
    name: "${sig_navn}"
    id: "${sig_id}_billede"
    optimistic: true
    options:
      - "Stop (Rød)"
      - "Forbikørsel tilladt (1 hvid)"
      - "Kør (2 hvide skråt)"
      - "Slukket"
    initial_option: "Stop (Rød)"
    on_value:
      - if:
          condition:
            lambda: 'return x == "Stop (Rød)";'
          then:
            - light.turn_on: "${sig_id}_roed"
            - light.turn_off: "${sig_id}_hvid1"
            - light.turn_off: "${sig_id}_hvid2"
      - if:
          condition:
            lambda: 'return x == "Forbikørsel tilladt (1 hvid)";'
          then:
            - light.turn_off: "${sig_id}_roed"
            - light.turn_on: "${sig_id}_hvid1"
            - light.turn_off: "${sig_id}_hvid2"
      - if:
          condition:
            lambda: 'return x == "Kør (2 hvide skråt)";'
          then:
            - light.turn_off: "${sig_id}_roed"
            - light.turn_on: "${sig_id}_hvid1"
            - light.turn_on: "${sig_id}_hvid2"
      - if:
          condition:
            lambda: 'return x == "Slukket";'
          then:
            - light.turn_off: "${sig_id}_roed"
            - light.turn_off: "${sig_id}_hvid1"
            - light.turn_off: "${sig_id}_hvid2"
```

### 3. DSB 2-vinget Armsignal: packages/dsb_vingesignal_2arm.yaml

Bruger 2 servo-kanaler (ch_vinge1 for øverste vinge og ch_vinge2 for nederste vinge) på dit 50 Hz PCA9685-kort.

```yaml
output:
  - platform: pca9685
    pca9685_id: ${pca_id}
    id: "${sig_id}_pwm1"
    channel: ${ch_vinge1}
  - platform: pca9685
    pca9685_id: ${pca_id}
    id: "${sig_id}_pwm2"
    channel: ${ch_vinge2}

servo:
  - id: "${sig_id}_servo1"
    output: "${sig_id}_pwm1"
    transition_length: 1.2s
    auto_detach_time: 2s
  - id: "${sig_id}_servo2"
    output: "${sig_id}_pwm2"
    transition_length: 1.2s
    auto_detach_time: 2s

select:
  - platform: template
    name: "${sig_navn}"
    id: "${sig_id}_billede"
    optimistic: true
    options:
      - "Stop (Begge vandret)"
      - "Kør (Øverste vinge op)"
      - "Kør med begrænset hastighed (Begge vinger op)"
    initial_option: "Stop (Begge vandret)"
    on_value:
      - if:
          condition:
            lambda: 'return x == "Stop (Begge vandret)";'
          then:
            - servo.write:
                id: "${sig_id}_servo1"
                level: -0.5
            - servo.write:
                id: "${sig_id}_servo2"
                level: -0.5
      - if:
          condition:
            lambda: 'return x == "Kør (Øverste vinge op)";'
          then:
            - servo.write:
                id: "${sig_id}_servo1"
                level: 0.5
            - servo.write:
                id: "${sig_id}_servo2"
                level: -0.5
      - if:
          condition:
            lambda: 'return x == "Kør med begrænset hastighed (Begge vinger op)";'
          then:
            - servo.write:
                id: "${sig_id}_servo1"
                level: 0.5
            - servo.write:
                id: "${sig_id}_servo2"
                level: 0.5
```

Sådan tilføjer du dem i din hovedfil under packages:

```yaml
  # 2-lys dværgsignal
  dvaerg_1: !include
    file: packages/dsb_dvaerg_2lys.yaml
    vars:
      pca_id: "pca_lys"
      sig_id: "dv1"
      sig_navn: "Dværgsignal 1"
      ch_hvid1: "7"
      ch_hvid2: "8"

  # 3-lys hoveddværg
  dvaerg_2: !include
    file: packages/dsb_dvaerg_3lys.yaml
    vars:
      pca_id: "pca_lys"
      sig_id: "dv2"
      sig_navn: "Hoveddværg 2"
      ch_roed: "9"
      ch_hvid_nederst: "10"
      ch_hvid_skraa: "11"

  # 2-vinget indkørselssignal (på 50 Hz servo-kortet)
  vinge_2arm: !include
    file: packages/dsb_vingesignal_2arm.yaml
    vars:
      pca_id: "pca_servo"
      sig_id: "sig_ind_vest"
      sig_navn: "Indkørsel Vest (2-vinget)"
      ch_vinge1: "1"
      ch_vinge2: "2"
```

Hvis du vil finjustere mekanikken på dine vingesignaler, kan jeg også vise:

Hvordan du sender individuelle servo-vinkler (v1_stop, v1_koer osv.) med via vars:, så du kan finjustere hver eneste servo direkte fra hovedfilen uden at røre package-filen.


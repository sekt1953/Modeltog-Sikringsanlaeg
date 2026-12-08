# ESPHome Packagesfiles for dsb_lyssignal

## dsb_lyssignal_2lys.yaml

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

## 2. DSB 2-lys Dværgsignal: packages/dsb_dvaerg_2lys.yaml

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

(Bemærk: De fleste modeljernbane-dværgsignaler kobler de to vandrette lys sammen på én ledning og de to skrå lys sammen på den anden ledning – derfor styrer hvid1 de vandrette og hvid2 de skrå).

## 3. DSB 3-lys Dværgsignal (Hoveddværg): packages/dsb_dvaerg_3lys.yaml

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

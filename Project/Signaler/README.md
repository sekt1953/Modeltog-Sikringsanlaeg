# Signaler

## Kilder

* Her lige et link til Modeljernbaneklubben H0 i Albertslund, https://www.mjk-h0.dk/, der har sikringsanlæg og sportavler også, og næsten 100% korrekte.
  * Under Download ses også betjeningsvejledningerne. Og lidt mere inspiration:
[Åbent hus hos Modeljernbaneklubben H0 i Albertslund](https://www.youtube.com/watch?v=Jih5Z4pfphw)
  * Signalposten forum: [Åbent hus i MJK H0 Albertslund nu på lørdag](https://www.signalposten.dk/forum/index.php?mode=thread&id=9688)
  * Signal-leksikon: [Oversigt over danske signal- og sikringstekniske begreber](https://www.lundsten.dk/dk_signaling/sign_lex/)
* [DSB Signalreglement af 1944](https://jernbanearkivalier.dk/dsb-signalreglementer/DSB-Signalreglement-af-1944-original.pdf)

## Signaler på OMJK's anlæg

* [Hovedsignaler SIR af 1944](./Signaler_OMJK.md)
  * [Hovedsignaler anvendes som følger](./Signaler_OMJK.md#hovedsignaler-anvendes-som-følger)
  * [I hovedsignaler anvendes signallysene således](./Signaler_OMJK.md#i-hovedsignaler-anvendes-signallysene-således)
  * [Perronudkørselssignaler, dværgsignaler og venstresporsignaler](./Signaler_OMJK.md#perronudkørselssignaler-dværgsignaler-og-venstresporsignaler)
  * [Venstresporsignaler VI, VU, VM, VM/DS](./Signaler_OMJK.md#venstresporsignaler-vi-vu-vm-vmds)

### 10Polet sokkel forbindelser for gamle signaler

## Tegninger af signaler

## KiCad Filer for signal interface PCB

### ESPHome Kode for signaler

Gamle signaler vil lys tænd,sluk & styrke blive styret af en [PCA9685](https://www.mouser.dk/en/ProductDetail/NXP-Semiconductors/PCA9685PW-Q900118?qs=MWRe%252BjyhxRtZfKNN86P1Tg%3D%3D), som via I2C taler med en ESP32 node.

* [ESPHome Packagesfiles for dsb_lyssignal](ESPHomePackagesfilesForDSB_lyssignal.md)
  * [dsb_lyssignal_2lys.yaml](ESPHomePackagesfilesForDSB_lyssignal.md#dsb_lyssignal_2lysyaml)
  * [DSB 2-lys Dværgsignal: packages/dsb_dvaerg_2lys.yaml](ESPHomePackagesfilesForDSB_lyssignal.md#2-dsb-2-lys-dværgsignal-packagesdsb_dvaerg_2lysyaml)
  * [DSB 3-lys Dværgsignal (Hoveddværg): packages/dsb_dvaerg_3lys.yaml](ESPHomePackagesfilesForDSB_lyssignal.md#3-dsb-3-lys-dværgsignal-hoveddværg-packagesdsb_dvaerg_3lysyaml)

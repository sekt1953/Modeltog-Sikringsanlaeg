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

### Pdf filer med alle signaler i Hjulby og deres sokkel forbindelser

1. [!0 Polet sokkel](./pdf/Skannet%20dokument_01.pdf)
2. [Forbindelser i loddeliste](./pdf/Skannet%20dokument_02.pdf)
3. [Cat5 kabel til PU-Signaler](./pdf/Skannet%20dokument_03.pdf)
4. [Signaler tilslutning til sokkel](./pdf/Skannet%20dokument_04.pdf)
5. [Gammel / Ny](./pdf/Skannet%20dokument_05.pdf)
6. [Hjulby Signal A type I2](./pdf/Skannet%20dokument_06.pdf)
7. [Hjulby Signal G type I1](./pdf/Skannet%20dokument_07.pdf)
8. [Fremskudt 2 lamper](./pdf/Skannet%20dokument_08.pdf)
9. [Fremskudt 3 lamper ](./pdf/Skannet%20dokument_09.pdf)
10. [Hjulby Signa C type I1l](./pdf/Skannet%20dokument_10.pdf)
11. [PU 6 lamper](./pdf/Skannet%20dokument_11.pdf)
12. [Hjulby Signal B type L](./pdf/Skannet%20dokument_12.pdf)
13. [Hjulby Signal D type L](./pdf/Skannet%20dokument_13.pdf)
14. [Hjulby Signal E1 type H2](./pdf/Skannet%20dokument_14.pdf)
15. [Hjulby Signal E3 type H2](./pdf/Skannet%20dokument_15.pdf)
16. [Hjulby Signal F2 type H2](./pdf/Skannet%20dokument_16.pdf)
17. [Hjulby Signal F3 type ](./pdf/Skannet%20dokument_17.pdf)
18. [Hjulby Signal H type L](./pdf/Skannet%20dokument_18.pdf)
19. [Hjulby Signal J type I2](./pdf/Skannet%20dokument_19.pdf)
20. [Hjulby Signal K type L](./pdf/Skannet%20dokument_20.pdf)
21. [Hjulby Signal type I1 / I2](./pdf/Skannet%20dokument_21.pdf)
22. []()
23. [Hjulby Signal type Dværg 4 Lamper](./pdf/Skannet%20dokument_23.pdf)
24. [Hjulby Signal type ](./pdf/Skannet%20dokument_24.pdf)
25. []()
26. [Hjulby Station](./pdf/Skannet%20dokument_26.pdf)

## Tegninger af signaler

* [DSB Signaltegninger](./signaltegninger/DSB_Signaltegninger.md)

## KiCad Filer for signal interface PCB

### ESPHome Kode for signaler

Gamle signaler vil lys tænd,sluk & styrke blive styret af en [PCA9685](https://www.mouser.dk/en/ProductDetail/NXP-Semiconductors/PCA9685PW-Q900118?qs=MWRe%252BjyhxRtZfKNN86P1Tg%3D%3D), som via I2C taler med en ESP32 node.

* [ESPHome Packagesfiles for dsb_lyssignal](ESPHomePackagesfilesForDSB_lyssignal.md)
  * [dsb_lyssignal_2lys.yaml](ESPHomePackagesfilesForDSB_lyssignal.md#dsb_lyssignal_2lysyaml)
  * [DSB 2-lys Dværgsignal: packages/dsb_dvaerg_2lys.yaml](ESPHomePackagesfilesForDSB_lyssignal.md#2-dsb-2-lys-dværgsignal-packagesdsb_dvaerg_2lysyaml)
  * [DSB 3-lys Dværgsignal (Hoveddværg): packages/dsb_dvaerg_3lys.yaml](ESPHomePackagesfilesForDSB_lyssignal.md#3-dsb-3-lys-dværgsignal-hoveddværg-packagesdsb_dvaerg_3lysyaml)

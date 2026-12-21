# Debug-sensor i din YAML

Tilføj en **[debug-sensor](https://esphome.io/components/debug/)** i din YAML for at se, hvor meget fri PSRAM du har tilbage under drift:

```yaml
# ==============================================================================
# SYSTEM-DIAGNOSTIK (Overvåger fri PSRAM og LAN-status i Home Assistant)
# ==============================================================================
debug:
  update_interval: 60s

sensor:
  - platform: debug
    free:
      name: "Fri Intern RAM"
    psram:
      name: "Fri PSRAM"
    loop_time:
      name: "Maks Loop Tid"
```

I ESPHome bruges **[ethernet_info](https://esphome.io/components/text_sensor/ethernet_info/)**-platformen under text_sensor: til at udlæse både **IP-adresse** og **MAC-adresse** (samt DNS, gateway og subnet, hvis du ønsker det) fra dit WIZ850io-modul.

```yaml
# ==============================================================================
# 5. ETHERNET-INFO (IP-adresse og MAC-adresse i Home Assistant)
# ==============================================================================
text_sensor:
  - platform: ethernet_info
    ip_address:
      name: "Ethernet IP-adresse"
      icon: "mdi:ip-network"
    mac_address:
      name: "Ethernet MAC-adresse"
      icon: "mdi:network-outline"
    dns_address:
      name: ESP DNS Address
      icon: "mdi:network-outline"
```
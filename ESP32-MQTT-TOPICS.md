|topic| type |notes | HW 1 | HW 1.2 |
|-----|------|------|------|--------|
|b2500/1/battery/discharge_threshold|number|lesen der Entladeschwelle|X|X|
|b2500/1/battery/discharge_threshold/set|number|schreiben der Entladeschwelle|X|-|
|b2500/1/battery/dod|number|Entladetiefe|X|X|
|b2500/1/battery/dod/set|number|setzen der Entladetiefe|X|X|
|b2500/1/battery/remaining_capacity|number|Kapazität in Wh|X|X|
|b2500/1/battery/remaining_percent|number|Kapazität in %|X|X|
|b2500/1/bluetooth/enabled|string|Bluetooth ON/OFF|X|X|
|b2500/1/device/ble_mac|string|mac der Bluetooth-Adresse|X|X|
|b2500/1/device/ble_ok|string|Bluetooth verbunden ON/OFF|X|X|
|b2500/1/device/factory_settings/set|string|Werkseinstellungen laden, PRESS senden|X|X|
|b2500/1/device/fc41d_fw|string|Firmwareversion des Kommunikationsmodules|X|X|
|b2500/1/device/fw_version|string|Firmwareversion des Gerätes|X|X|
|b2500/1/device/id|string|Geräte-id|X|X|
|b2500/1/device/last_response|string|letzte Antwort|X|X|
|b2500/1/device/mode|string|charge - discharge - flow - passthrough - pt2|X|X|
|b2500/1/device/mqtt_ok|string|MQTT verbunden ON/OFF|X|X|
|b2500/1/device/device_reboot/set|string|Speicher rebooten, PRESS senden|X|X|
|b2500/1/device/region|string|Land, Region , z.b. EU|X|X|
|b2500/1/device/scene|string|Tag/Nacht|X|X|
|b2500/1/device/temp1|number|Temperatur 1|X|X|
|b2500/1/device/temp2|number|Temperatur 2|X|X|
|b2500/1/device/type|string|Hardwaretyp|X|X|
|b2500/1/device/wifi_ok|string|WiFi verbunden ON/OFF|X|X|
|b2500/1/device/wifi_ssid|string|WiFi SSID|X|X|
|b2500/1/extern1/connected|string|Erweiterungsspeicher 1 ON/OFF|X|X|
|b2500/1/extern2/connected|string|Erweiterungsspeicher 2 ON/OFF|X|X|
|b2500/1/power1/active|string|Power Out 1 aktiv ON/OFF|X|X|
|b2500/1/power1/enabled|string|Power Out 1 eingeschaltet ON/OFF|X|X|
|b2500/1/power1/enabled/set|string|Power Out 1 einschalten ON/OFF|X|-|
|b2500/1/power1/power|number|ausgegebene Leistung Out 1|X|X|
|b2500/1/power2/active|string|Power 2 aktiv ON/OFF|X|X|
|b2500/1/power2/enabled|string|Power 2 eingeschaltet ON/OFF|X|X|
|b2500/1/power2/enabled/set|string|Power Out 2 einschalten ON/OFF|X|-|
|b2500/1/power2/power|number|ausgegebene Leistung Out 2|X|X|
|b2500/1/power/enabled|string|Speicher eingeschaltet ON/OFF ???|X|X|
|b2500/1/power/power|number|gesamte abgegebene Leistung|X|X|
|b2500/1/pv1/active|string|Eingang In 1 aktiv ON/OFF|X|X|
|b2500/1/pv1/power|number|Eingangsleistung Eingang In 1|X|X|
|b2500/1/pv1/transparent|string|Eingang In 1 transparent geschaltet ON/OFF|X|X|
|b2500/1/pv2/active|string|Eingang In 2 aktiv ON/OFF|X|X|
|b2500/1/pv2/passthrough|string|Eingang IN 2 Passthrough (gleichzeitiges laden und entladen)|X|X|
|b2500/1/pv2/passthrough/set|string|setze Passthrough Eingang In 2|X|-|
|b2500/1/pv2/power|number|Eingangsleistung Eingang In 2|X|X|
|b2500/1/pv2/transparent|string|Eingang In 2 transparent geschaltet ON/OFF|X|-|
|b2500/1/pv/power|number|Gesamteingangsleistung In 1 + In 2|X|X|
|b2500/esp32/enforce_dod/enabled|||X|X|
|b2500/esp32/enforce_dod/enabled/set|||X|X|
|b2500/esp32/internal_hexdump/enabled|||X|X|
|b2500/esp32/internal_hexdump/enabled/set|||X|X|
|b2500/esp32/reboot/set|string|ESP rebooten, PRESS senden|X|X|
|b2500/esp32/uptime|string|Laufzeit des ESP|X|X|
|b2500/npw/enabled|||X|-|
|b2500/npw/enabled/set|||X|-|
|b2500/npw/max_limit|||X|-|
|b2500/npw/max_limit/set|||X|-|
|b2500/S/power/power|number|gesamt power out bat1 und bat2|X|X|
|b2500/S/pv/power|number|gesamt pv in bat1 und bat2|X|X|

additional topics for v1.2/v2

|topic| type |notes | HW 1 | HW 1.2 |
|-----|------|------|------|--------|
|b2500v2/1/device/loadfirst||off = laden und entladen, on = erst laden dann entladen|-|X|
|b2500v2/1/device/loadfirst/set||setzen von loadfirst|-|X|
|b2500v2/1/timer/0/enabled/set||setze alle timer auf disabled|-|X|
|b2500v2/1/timer/1/enabled||Timer 1 eingeschaltet|-|X|
|b2500v2/1/timer/1/enabled/set||Timer 1 ein-/ausschalten|-|X|
|b2500v2/1/timer/1/value|||-|X|
|b2500v2/1/timer/1/power||Timer 1 aktuell gesetzer output|-|X|
|b2500v2/1/timer/2/enabled||Timer 2 eingeschaltet|-|X|
|b2500v2/1/timer/2/enabled/set||Timer 2 ein-/ausschalten|-|X|
|b2500v2/1/timer/2/value|||-|X|
|b2500v2/1/timer/2/power||Timer 2 aktuell gesetzer output|-|X|
|b2500v2/1/timer/3/enabled||Timer 3 eingeschaltet|-|X|
|b2500v2/1/timer/3/enabled/set||Timer 3 ein-/ausschalten|-|X|
|b2500v2/1/timer/3/power||Timer 3 aktuell gesetzer output|-|X|
|b2500v2/1/timer/3/power/set|number|Timer 3 setze output power|-|X|


|batterie cells / stats |||||
|----------------------|-|-|-|-|
|b2500v2/%i/battery/cells/%02d/voltage|number|Zellenspannung|X|X|
|b2500v2/%i/battery/cells/sum/cavg|number|Mittelwert Zellenspannungen|X|X|
|b2500v2/%i/battery/cells/sum/cdiff|number|max. Differenz der Zellenspannungen|X|X|
|b2500v2/%i/battery/cells/sum/cmax|number|höchste Zellenspannung über alle Zellen|X|X|
|b2500v2/%i/battery/cells/sum/cmin|number|niedrigste Zellenspannung über alle Zellen|X|X|
|b2500v2/%i/battery/cells/sum/soccalc|number|berechnete SOC der Zellenspannungen in %|X|X|
|b2500v2/%i/battery/cells/sum/voltage|number|Summenspannung über alle Zellen|X|X|
|b2500v2/%i/battery/temp1|number|Temperatur 1|X|X|
|b2500v2/%i/battery/temp2|number|Temperatur 2|X|X|


|still unsorted / sorted out|
|---------------------------|
|b2500/1/bluetooth/enabled/set|
|b2500/1/test/mqtt/set|
|b2500/1/test/notify/set|
|b2500/1/test/wifi/set|

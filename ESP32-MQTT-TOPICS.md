|topic| type |notes | HW 1 | HW 1.2 |
|-----|------|------|------|--------|
|b2500/1/battery/discharge_threshold||lesen der entladeschwelle|X|X|
|b2500/1/battery/discharge_threshold/set||schreiben der entladeschwelle|X|X|
|b2500/1/battery/dod||entladetiefe|X|X|
|b2500/1/battery/dod/set||setzen der entladetiefe|X|X|
|b2500/1/battery/remaining_capacity|||X|X|
|b2500/1/battery/remaining_percent|||X|X|
|b2500/1/bluetooth/enabled|||X|X|
|b2500/1/device/ble_mac|||X|X|
|b2500/1/device/ble_ok|||X|X|
|b2500/1/device/fc41d_fw|||X|X|
|b2500/1/device/fw_version|||X|X|
|b2500/1/device/id|||X|X|
|b2500/1/device/last_response|||X|X|
|b2500/1/device/mode|||X|X|
|b2500/1/device/mqtt_ok|||X|X|
|b2500/1/device/region|||X|X|
|b2500/1/device/scene|||X|X|
|b2500/1/device/temp1|||X|X|
|b2500/1/device/temp2|||X|X|
|b2500/1/device/type|||X|X|
|b2500/1/device/wifi_ok|||X|X|
|b2500/1/device/wifi_ssid|||X|X|
|b2500/1/extern1/connected|||X|X|
|b2500/1/extern2/connected|||X|X|
|b2500/1/power1/active|||X|X|
|b2500/1/power1/enabled|||X|X|
|b2500/1/power1/enabled/set|||X|-|
|b2500/1/power1/power|||X|X|
|b2500/1/power2/active|||X|X|
|b2500/1/power2/enabled|||X|X|
|b2500/1/power2/enabled/set|||X|-|
|b2500/1/power2/power|||X|X|
|b2500/1/power/enabled|||X|X|
|b2500/1/power/power|||X|X|
|b2500/1/pv1/active|||X|X|
|b2500/1/pv1/power|||X|X|
|b2500/1/pv1/transparent|||X|X|
|b2500/1/pv2/active|||X|X|
|b2500/1/pv2/passthrough|||X|X|
|b2500/1/pv2/passthrough/set|||X|-|
|b2500/1/pv2/power|||X|X|
|b2500/1/pv2/transparent|||X|-|
|b2500/1/pv/power|||X|X|
|b2500/esp32/enforce_dod/enabled|||X|X|
|b2500/esp32/enforce_dod/enabled/set|||X|X|
|b2500/esp32/internal_hexdump/enabled|||X|X|
|b2500/esp32/internal_hexdump/enabled/set|||X|X|
|b2500/esp32/reboot/set|||X|X|
|b2500/esp32/uptime|||X|X|
|b2500/npw/enabled|||X|-|
|b2500/npw/enabled/set|||X|-|
|b2500/npw/max_limit|||X|-|
|b2500/npw/max_limit/set|||X|-|
|b2500/S/power/power|||X|X|
|b2500/S/pv/power|||X|X|

additional topics for v1.2/v2

|topic| type |notes | HW 1 | HW 1.2 |
|-----|------|------|------|--------|
|b2500v2/1/device/loadfirst|||-|X|
|b2500v2/1/device/loadfirst/set|||-|X|
|b2500v2/1/timer/0/enabled/set|||-|X|
|b2500v2/1/timer/1/enabled|||-|X|
|b2500v2/1/timer/1/enabled/set|||-|X|
|b2500v2/1/timer/1/value|||-|X|
|b2500v2/1/timer/1/power|||-|X|
|b2500v2/1/timer/2/enabled|||-|X|
|b2500v2/1/timer/2/enabled/set|||-|X|
|b2500v2/1/timer/2/value|||-|X|
|b2500v2/1/timer/2/power|||-|X|
|b2500v2/1/timer/3/enabled|||-|X|
|b2500v2/1/timer/3/enabled/set|||-|X|
|b2500v2/1/timer/3/power|||-|X|
|b2500v2/1/timer/3/power/set|||-|X|


|batterie cells / stats |||||
|----------------------|-|-|-|-|
|b2500v2/%i/battery/cells/%02d/voltage|||-|X|
|b2500v2/%i/battery/cells/sum/cavg|||-|X|
|b2500v2/%i/battery/cells/sum/cdiff|||-|X|
|b2500v2/%i/battery/cells/sum/cmax|||-|X|
|b2500v2/%i/battery/cells/sum/cmin|||-|X|
|b2500v2/%i/battery/cells/sum/soccalc|||-|X|
|b2500v2/%i/battery/cells/sum/voltage|||-|X|
|b2500v2/%i/battery/temp1|||-|X|
|b2500v2/%i/battery/temp2|||-|X|


|still unsorted / sorted out|
|---------------------------|
|b2500/1/bluetooth/enabled/set|
|b2500/1/device/device_reboot/set|
|b2500/1/device/factory_settings/set|
|b2500/1/test/cmd11/set|
|b2500/1/test/cmd1e/set|
|b2500/1/test/hw_reset/set|
|b2500/1/test/mqtt/set|
|b2500/1/test/notify/set|
|b2500/1/test/wifi/set|

# interne BLE Schnitstelle

# NOCH IN BEARBEITUNG ... nicht herauf verweisen ...

# V0.0a


Zur Basis Steuerung ber BLE.
( WIP ... BIG WIP ... VERY BIG WIP ... VERY VERY BIG ... :grin: )

auch erstmal ein passendes format/layout finden ..

# Befehle

| cmd  | param | diz | FW/HW |
|------|-------|-----|-------|
| 0x02 | 1 Byte | set Region ||
|      | | 0x00 = EU <br> 0x01 = China <br> 0x02 = Non-EU <br> ||
| 0x03 | 1 Byte | get runtimeInfo ||
|      | | 0x01 ||
| 0x04 | 1 Byte | get DeviceInfo||
|      | | 0x01 ||
| 0x05 | String | set Wifi-Config ||
|      | | ssid<.,.>pwd ||
| 0x08 | 1 Byte | get Wifi-State ||
|      | | 0x01 ||
| 0x0B | 1 Byte | set DOD ||
|      | | 0x01-0x64 ( 1-100 ) ||
| 0x0C | 2Byte | set Entladeschwelle | V1 |
|      | | (0-500)  ||
| 0x0D | 1 Byte  | set PV2-Passtrough | V1 |
|      | | 0x00 = on <br> 0x01 = off ||
| 0x0E | 1 Byte  | set PowerOut | V1 |
|      | | 0x00 = 1-2 off <br> 0x01 = 1 on <br> 0x02 = 2 on <br> 0x03 = 1-2 on ||
| | | | |
| 0x09 | | ssid/strength | 134 |
| | | | |
| 0x0F | | soc | 131 |
| | | | |
| 0x1E | | errlog | 137 |
| | | | |
| 0x30 | | errlog | 131 |
| | | | |
| | | | |
| 0x20 | | set mqtt | 137 |
| | | | |
| 0x23 | | get fc41d version | 134 |
| | | | |
| 0x24 | | upload fc41d fw | 134 |
| | | | |
| 0x25 | | reboot | 134 |
| | | | |
| 0x26 | | factory settings | 134 |
| | | | |
| | | | |
| 0x11 | | enable adaptiv | 160 * |
| | | | |
| 0x12 | | set timers | 160 * |
| | | | |
| 0x13 | | get timers | 160 * |
| | | | |
| 0x21 | | reset mqtt | 212.18 |
| | | | |
| | | | |
| 0x2a | | Set Adaptive Channel | 216.18 |
| | | | |
| 0x2b | | | 216.18 |
| | | | |
| 0x2c | | | 216.18 |
| | | | |
| 0x2d | | | 220.12 |
| | | | |
| 0x2e | | | 224.3  |
| | | | |
| | | | |
| 0x31 | | Set Smartmeter | 224.3  |
| | | | |
| 0x32 | | Get Smartmeter | 224.3  |
| | | | |
| 0x33 | | Get CT PowerInfo | 224.3  |
| | | | |
| 0x34 | | | 224.8  |
| | | | |
| 0x35 | | Überschusseinspeisung | 226.5  |
| | | | |
| 0x36 | | | 226.5  |
| | | | |
| 0x37 | | | 228.2  |
| | | | |
| 0x38 | | | 230.x  |
| | | | |
| 0x39 | | | V4 - 114.3  |
| | | | |
| 0x3a | | | 228.2  |
| | | | |
| 0x3b | | | 228.2  |
| | | | |
| 0xfd | | | xxxxx  |
| | | | |
| 0xff | | | dont use !!! - for now :) |
| | | | |


# Details

**Befehl 0x09** Status 09

**Befehl 0x11** Status 11
**Befehl 0x12** Status 12
**Befehl 0x13** Status 13
**Befehl 0x14** Status 14

**Befehl 0x1E** errorLog

**Befehl 0x20** set mqtt
**Befehl 0x21** reset mqtt

**Befehl 0x23** get fc41d version
**Befehl 0x24** upload fc41d fw
**Befehl 0x25** reboot
**Befehl 0x26** factory reset

**Befehl 0x2a** Status 2a
**Befehl 0x2b** Status 2b
**Befehl 0x2c** Status 2c
**Befehl 0x2d** Status 2d
**Befehl 0x2e** Status 2e

**Befehl 0x30** errorLog

**Befehl 0x31** set Smartmeter
**Befehl 0x32** get Smartmeter
**Befehl 0x33** Get CT PowerInfo

**Befehl 0x34** Status 0x34

**Befehl 0x35** Überschusseinspeisung

**Befehl 0x36** Status 0x36
**Befehl 0x37** Status 0x37
**Befehl 0x38** Status 0x39






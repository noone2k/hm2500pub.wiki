
| FW    |   cmd     |   param   | diz   |
|-------|-----------|-----------|-------|
| 1.31  |           |           |       |
|       |   0x0F    |   0x01    | soc_temp1_temp2_14-cell-voltage(s) |
|       |   0x30    |   0x01    | ~ error_log ²|
| **1.32**|           |           | **RELEASE** |
| 1.34  |           |           |            |
|       |   0x09    |   0x01    |   SSID / SignalStrength|
|       |   0x23    |   0x01    |   get FC41D Version|
|       |   0x24    |   0xaa URL|   updates FC41D firmware ¹    |
|       |   0x25    |   0x01    |   Reboot           |
|       |   0x26    |   0x01    |   Factory Settings |
| **1.35**|           |           | **RELEASE** |
| 1.37  |           |           |            |
|       |   0x20    |   STRING  |   set own MQTT    |
|       |           |           |   0<.,.>HOST<.,.>PORT<.,.>USER<.,.>PASSWD<.,.> |
|       |           |           |   0   = no ssl|
|       |           |           |   1   = encryption|
|       |           |           |   note: leaving user/passwd empty works ...|
|       |  0x1e     |           |   ~ error_log , prev 0x30 ² |
| **1.38**|           |           | **RELEASE** |

**_notes_**

* ¹ needs url to firmware-file
* ² [Decoding Errorcodes](https://github.com/noone2k/hm2500pub/wiki/ERROR-codes)

| FW    |   cmd     |   param   | diz   |
|-------|-----------|-----------|-------|
| **1.60**| | | **RELEASE** | 
|         |0x11     | 0x01 | enable adaptiv |
|         |0x12     | 0x00 | set timers |
|         |0x13     | 0x00 | get timers |
| **212.18**| | | **RELEASE** | 
|         |0x21     | 0x0   | reset to original mqtt ( amazon/hametech - app/remote ) |
| **216.18**    |       |         | **Release** |
|           |0x2a   | 0x00/0x01/0x02/0xFF   | Set Adaptive Channel ??? |
|           |0x2b   | 0x01    | ??? |
|           |0x2c   | ???     | ??? |
|           |||
| **220.12**    |       |         | **Release** |
|           |0x2d   | ???     | ??? - maybe earlier |
|           |||
| **224.3**    |       |         | **Beta** |
|           |0x2e   |       | ??? |
|           |0x31   | ???     | Set Smartmeter ??? |
|           |0x32   | 0\|1      | Get Smartmeter ??? |
|           |0x33   | 0x01     | Get CT PowerInfo |
|           |||
| **224.8**    |       |         | **Beta** |
|           |0x34   | 0\|1      | ??? |
|           |||
| **226.5**    |       |         | **Beta** |
|           |0x35   | 0\|1     | Überschusseinspeisung |
|           |0x36   | <.,.>     | ??? |
| **228.2**    |       |         | **Beta** |
|           |0x37   | ???     | ??? |
| **230.5**    |       |         | **Beta** |
|           |0x38   | ???     | network info ( ip/net/sub/gw etc. ) |
|           |0x39   | ???     | ??? |
|           |0x3a   | ???     | ??? |
|           |0x3b   | ???     | ??? |



**_notes_**

* habe erst ab version 1.60 bei der v2 angefangen, die befehle könnten also schon vorher da gewesen sein ;)
* **aus aktuellem Anlass ( getestet mit FW 230.5 ) : der befehl 0xff mit parm 0x01, versemmelt die Datenpartition .. konnte nur mit einem backup die kiste von nem HMF auf ein HMA "zurück verwandeln" ... have a deeper look ... maybe ...**
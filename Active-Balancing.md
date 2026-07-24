# Active Balancing - WIP / Draft

**Wenn die Zellen extrem driften, kann ein aktives Balancing die typischen Symptome fixen:**

*   Wesentlich geringere Kapazität des Gesamtsystems.
*   **Beispiel:** Eine Zelle ist am unteren Ende zuerst leer (~ 2,8 V) und/oder eine andere am oberen Ende zuerst voll (~ 3,65 V).
*   **Zellenproblem:** Ist dieselbe Zelle immer als Erste leer *und* voll, liegt meist ein Defekt vor. Da hilft auch kein Balancen. Das Hauptproblem bleibt die Zelle.
*   **Tipp:** Defekte Zellen aussortieren. Entweder als Ersatzteil aufheben oder für kleine DIY-Projekte nutzen (z. B. 2-3 Zellen mit Mini-BMS + DC-Step-Down für 5 V USB / 3,3 V ESP32-Projekte oder Powerbanks).

### ⚠️ Muy Importante
Beschaltung vor dem Einschalten unbedingt doppelt prüfen! Dieser Draft entsteht aus der Retrospektive und mit Blick in den **[[BigBoy](https://github.com/noone2k/hm2500pub/wiki/Aftermarket)]**. Beachte immer die aktuellen Anleitungen deiner Geräte (Erweiterungen folgen).

---

## Anleitung: Balancing mit dem "Blue Daly"
Hier wird der Vorgang beispielhaft mit einem **100A Daly BMS (inkl. 1A Active Balancer)** erklärt. Jeder andere Balancer funktioniert ähnlich – beachte dessen Anleitung.

Beim **B2500** reicht es, das Gehäuse so weit zu öffnen, bis der Deckel und das Zwischenstück abgenommen werden können. Das Zwischenstück kann theoretisch dran bleiben, ohne arbeitet es sich aber bequemer.

👉 **[Teardown](https://github.com/noone2k/hm2500pub/wiki/Teardown)**

### Benötigte Komponenten

| Bauteil | Beschreibung | Link |
| :--- | :--- | :--- |
| **JST-PH-8** | 8-Pin Sampling-Kabel für die Zellen (auch zum Balancen) | |
| **JST-PH-9** | 9-Pin Sampling-Kabel für die Zellen (auch zum Balancen) | |
| **Blue Daly** | z. B. DALY 100A 8S-17S mit 1A Active Balancer (40A reichen auch) | |

**Kabel-Tipp:** Es gibt Crimpsets für JST-PH (2,0 mm Pitch). Fertige Kabel sind bequemer, aber schwer zu finden. 
Meine Lazy-Variante: Fertige Silikonkabel von Amazon **[hier bestellen](https://www.amazon.de/vuniversum-Verl%C3%A4ngerung-Flexibel-Computer-Modellbau/dp/B0CLJDT3Z4/)** (oder bei AliExpress schauen).
Falls ausverkauft: Mal bei RC-Coptern und anderen ähnliche Spielereien gucken. Da sollte man fündig werden.

### Verkabelung
Mit Schere, Abisolierzange und Wago-Klemmen verbindest du die Kabel des Daly Balancers mit den JST-PH-Stecker-Verlängerungen. Die Kabel sind für 1A ausgelegt. Die Pin-Belegung erfolgt im Kreuzschema:

*   **1. PH9** (Schwarz) ➡️ **1. Balancer** (Schwarz / B0)
*   **1. PH8** (Schwarz) ➡️ **2. Balancer** (Blau / B1)
*   **2. PH9** (Rot) ➡️ **3. Balancer** (Blau / B2)
*   **2. PH8** (Rot) ➡️ **4. Balancer** (Blau / B3)
*   **3. PH9** (Weiß) ➡️ **5. Balancer** (Blau / B4)
*   **3. PH8** (Weiß) ➡️ **6. Balancer** (Blau / B5)
*   *(Pins 4, 5, 6)* (Weiß) ➡️ *(Balancer-Kabel 7 bis 12)*
*   **7. PH8** (Weiß) ➡️ **13. Balancer** (Blau)
*   **7. PH8** (Weiß) ➡️ **14. Balancer** (Blau)
*   **8. PH9** (Weiß) ➡️ **15. Balancer** (Blau)
*   **RED (+)** ➡️ **RED (+)**

*Hinweis:* Wiederholen, bis alle PH8/PH9-Pins belegt sind. Das jeweils letzte weiße Kabel am Stecker bleibt unbenutzt.
Die Farbangabe bei den PH? beziehen sich auf die verlinkte Verlängerung.
Wenn sich die Farben der Verkabelung bei den Gerätegenerationen nicht gändert hat, ist das jeweils Rote Kabel vom Akku, die Nummer 1,
oder wenn man auf die Buchse auf dem Board anschaut, wo die Aussparung für die Halterung unten ist ( also die Buchse auch unten ), ist die Nummer 1 , jeweils rechts.


![example aus dem bigboy](img/20260721_130044.jpg)

### Inbetriebnahme (Daly)
1.  **Zuerst** das dicke, schwarze **B- Hauptkabel** anschließen.
2.  **Zum Schluss** das rote Extra-Kabel anlegen.
3.  Die LED am Balancer sollte jetzt anspringen (Farbe ist egal, Settings fehlen noch).

---

### 📲 App & Parameter einstellen
Nutze die Daly App (die Version mit dem grünen Symbol, gelabelt als **SMART BMS**). Die Verbindung läuft via Bluetooth, UART oder RS485.

*   **Daly BMS via ESP32:** Das BMS lässt sich per BLE auslesen und schalten. Das passende ESPHome-Projekt dafür stammt von GitHub-User **[syssi/esphome-daly-bms](https://github.com/syssi/esphome-daly-bms)**. Damit wird das BMS direkt über Bluetooth in Home Assistant eingebunden.
*   **Zellenzahl:** Die AutoConfig sollte automatisch **14 Zellen** erkennen.

#### Richtwerte für das 14S 50Ah Setup des B2500:

| Parameter | Einzelzelle | Gesamt (14S) |
| :--- | :--- | :--- |
| **Zellenzahl (Cell Count)** | – | 14 |
| **Nennkapazität (Capacity)** | – | 50 Ah |
| **Oberspannungsschutz (Overvoltage Protection)** | 3,60 V | 50,4 V |
| **Unterspannungsschutz (Undervoltage Protection)** | 3,00 V | 42 V |
| **Balancing Startspannung (Start Voltage)** | 3,40 V | – |
| **Max. Zelldifferenz (Trigger Delta)** | 0,01 V | – |

Ober- und Unterspannung-schutz, kann man ausreizen bis 3,65V und 2.8V. Habe mich aber für ne etwas moderatere Einstellung entschieden.

*Da es hier primär um die Hardware geht: Detaillierte Hinweise, Diagramme und Parameter-Tabellen folgen oder können von der Community ergänzt werden.*



Nochmal kurz ein Verweise auf 3rd Party Tools, die helfen, ggf., Probleme zu identifizieren:

* **YAML-Generator:** Das Projekt **[tomquist/esphome-b2500](https://github.com/tomquist/esphome-b2500)** bietet einen Generator zur einfacheren Erstellung der ESPHome-Konfiguration für den BC2500. Erleichtert das Kontrolling der Zellen.
* Für nen schnellen Check per Chrome ( tablet/handy/Laptop/PC ):  [WEB](https://tomquist.github.io/hmjs/)

* Ganz vergessen: per [[MQTT](https://github.com/noone2k/hm2500pub/wiki/MQTT)] kann man sich natürlich auch die Zellspannungen in eine DB/HA/OH Setup speichern und visualisieren ;)

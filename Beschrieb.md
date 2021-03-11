_Das Produkt Harveg UNI-HUB dient als universelle Schnittstelle für Sensoren sowie Aktoren._
_Es lässt sich in für eine beliebige Anlage konfigurieren und bietet die Möglichkeit für den Anschluss von bis zu 3 Erweiterungen._ 

## Komponenten:

### Shelly-UNI (Microcontroller Wifi implant)
**2-Kanal Modul**
* Universell flexible Spannungsversorgung: 12V-36V DC oder 12V-24V AC
* Universell klein: Maße (L X B X H): 20 x 33 x 13 mm
* Universelle digitale Eingänge: 2 digitale Eingänge, die unterschiedliche Spannungen unterstützen können und getrennt von 2,2-36V DC und/oder 12-24V AC arbeiten.
* Universelle Ausgänge: 2 potentialfreie Ausgänge ermöglichen die Steuerung über die Eingänge oder separat, und können bis zu 36VAC und/oder 24VDC mit einem maximalen Strom von jeweils 100 mA schalten.
* Universal-ADC: Der ADC-Bereich kann jede Spannung von 0 bis 30 VDC messen. Zwei Bereiche, 0-12 V und 12-30 V, bieten eine außergewöhnlich hohe Genauigkeit.
* Universelle Temperatur- und Feuchtigkeitssensoren: Anschluss von bis zu 3x DS18B20 Temperatursensoren oder 1Х DHT22 Feuchtigkeitssensor. (Siehe Erweiterungen)
* Universelle Beständigkeit: Obwohl es kein Gehäuse gibt, schützt die transparente Isolierabdeckung über dem Chip diesen während seiner langen Arbeitszeit vor hoher Feuchtigkeit, Staub und der Gefahr von Kurzschlüssen.

ADC: <mark>Analog-to-Digital Converter</mark> -> Analog-Digital-Wandler: Umsetzung analoger Eingangssignale in einen digitalen Datenstrom zum Speichern oder Weiterverarbeiten.

![Shelly UNI](https://www.shelly-support.eu/index.php?attachment/11350-shelly-uni-anschluss-2-png/)
### UNI-Breakout (RJ11/RJ12 6P6C Jack 4-Way Buss Breakout)

**Anschlüsse**
1. VCC_Sensor 3.3V (2)
2. GND             (3)
3. DATA_Sensor     (4)
4. DATA_GND        (5)
5. VCC             (6)
6. ADC_IN          (7)

![CZH 4-Way Buss Breakout wiring](https://ueeshop.ly200-cdn.com/u_file/UPAH/UPAH371/1811/products/29/e07ad5217c.jpg.240x240.jpg) 

**RJ-Variante** | **Kontaktpositionen** | **Kontakte** | **Typ** | **Kontakt-Nr. (vorne)** 
----------------|-----------------------|--------------|---------|------------------------
RJ-11           |6                      |2             |6P2C     |![Typ RJ11](https://upload.wikimedia.org/wikipedia/commons/thumb/5/52/Rj11.png/160px-Rj11.png)
RJ-14           |6                      |4             |6P4C     |![Typ RJ14](https://upload.wikimedia.org/wikipedia/commons/thumb/4/48/Rj_11.png/160px-Rj_11.png)
RJ-12           |6                      |6             |6P6C     |![Typ RJ12](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a9/Rj_12.png/160px-Rj_12.png)

***

## Varianten
Es stehen verschiedene Varianten des UNI-HUB zur Verfügung welche sich in ihrer Projektierung unterscheiden damit verschiedene Anwendungsfälle abgedeckt werden können:  

**Anschlüsse**   |  **Beschreibung**       | **UNI-HUB**  | **UNI-HUB-HT**    | **UNI-HUB-R**   | **UNI-HUB-CO2**   | **UNI-HUB-X**
-----------------|-------------------------|--------------|-------------------|-----------------|-------------------|---------------
DATA_Sensor (3)  | 1-Wire Bus - 3 Geräte   | NO           | YES (3xTemp.)     | YES (2xTemp.)   | YES (2xTemp.)     |
DATA_GND (4)     | Bezugs-GND für ADC      | NO           | YES               | YES             | YES               |
VCC (5)          | Speisung Erweiterung    | YES          | YES (ext. Sensor) | YES             | YES (ext. Sensor) |
ADC_IN (6)       | Eingang für analog Sig. | NO           | YES (ext. Sensor) | YES             | YES (ext. Sensor) |
IN 1 (Klemme)    | Eingang pot.-Frei 2-36V | YES          | YES (ext. Sensor) | YES             | YES (ext. Sensor) |
IN 2 (Klemme)    | Eingang pot.-Frei 2-36V | YES          | NO                | YES             | NO                |
OUT 1 (Schn.Kl.) | Ausgang pot.-Frei 24V   | YES          | NO                | YES             | NO                |
OUT 2 (Schn.Kl.) | Ausgang pot.-Frei 24V   | YES          | NO                | YES             | NO                |
 
***

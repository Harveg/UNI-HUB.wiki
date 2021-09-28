##  Zweck
Das Produkt wird in Zusammenhang mit dem Modul Steuerung & Smarte Sensoren eingesetzt und dient zur Auswertung und Verarbeitung von diversen Signalen. Das Modul ist über Funk angeschlossen und wird vom Hersteller so konfiguriert, dass es Innerhalb der von Ihm hier definierten Einsatzgebiet verwendet werden kann.
Einsatz in Gewerbe und Heimanwendung innerhalb 30m von der Funkstation entfernt wobei keine geschlossene metalische Umhausung zwischen dieser und dem Produkt sich befinden darf.
Für viele besondere Anwendungen stehen Optionen zur Verfügung. Die in Openhab erlaubten Funktionen sind wie folgt festgelegt:

|Parameter |Beschreibung |Pflicht |Standard |
|------------------|--------------------------------------------------------------|---------|--------------------------------------------------|
|deviceIp |IP-Adresse des Shelly Gerätes | yes |none |
|userId |Die für die HTTP-Authentifizierung verwendete Benutzerkennung | no |none |
|password |Passwort für HTTP-Authentifizierung | no |none |
|brightnessAutoOn |true: Der Ausgang wird aktiviert, wenn die Helligkeit > 0 eingestellt ist | no |true |
|lowBattery |Schwellenwert für den Batteriestand. Setzt einen Alarm, wenn der Füllstand unter diesem Wert liegt.   | no |20 (=20%), nur für batteriebetriebene Geräte |
|updateInterval |Intervall für die Statusüberprüfung im Hintergrund in Sekunden.          | no |1h für batteriebetriebene Geräte, 60s für alle anderen|
|eventsButton |true: Ereignis "Auslösen, wenn ein Knopf gedrückt wird" registrieren | no |false |
|eventsPush |true: Ereignis "Auslösung bei kurzem und langem Druck" registrieren | no |false |
|eventsSwitch |true: registriere Ereignis "Auslösung beim Schalten des Relaisausgangs" | no |true |
|eventsSensorReport|true: registriere Ereignis "posted updated sensor data" | no |true für Sensorgeräte |
|eventsCoIoT |true: Auf CoIoT/COAP-Ereignisse hören | no |true für Batteriegeräte, false für andere |
|eventsRoller |true: Ereignis "Trigger" registrieren, wenn der Roller seinen Status aktualisiert | no |true für Roller-Geräte |



### Allgemeine Hinweise

Jedes Gerät hat eine Kanalgruppe `Gerät` mit den folgenden Kanälen:

|Group |Channel |Type |read-only|Description |
|----------|-------------------|--------|---------|---------------------------------------------------------------------------------|
|device |deviceName |String |yes |Gerätename wie in der Shelly App konfiguriert |
|uptime |Number |yes |Anzahl der Sekunden seit dem Einschalten des Geräts |
|wifiSignal |Zahl |yes |WiFi-Signalstärke (4=ausgezeichnet, 3=gut, 2=nicht string, 1=unzuverlässig, 0=keine) |
|InternalTemp |Number |yes |Interne Gerätetemperatur (wenn vom Gerät bereitgestellt) |
|selfTest |String |yes |Ergebnis des Geräteselbsttests (ausstehend/nicht abgeschlossen/laufend/abgeschlossen/unbekannt) |
|Alarm |Trigger |yes |Ergebnis des Selbsttests (nicht_abgeschlossen/abgeschlossen/laufend/anhängig) |
| |supplyVoltage |Number |yes |Shelly 1PM, 1L, 2.5: Versorgungsspannung (fest oder gemessen je nach Gerät) |
| |accumulatedWatts |Number |yes |Akkumulierte Leistung in W des Geräts (einschließlich aller Zähler) |
|accumulatedTotal |Number |yes |Akkumulierte Gesamtleistung des Geräts in kwh (einschließlich aller Zähler) |
|accumulatedReturned|Number |yes |Kumulierte zurückgegebene Leistung in kwh des Geräts (einschließlich aller Zähler) |
|heartBeat |DateTime|yes |Zeitstempel der letzten erfolgreichen Gerätekommunikation |
|updateAvailable |Switch |yes |ON: Ein Firmware-Update ist verfügbar |
| |statusLed |Schalter |r/w |ON: Status-LED ist deaktiviert, OFF: LED aktiviert |
|powerLed |Schalter |r/w |EIN: Power-LED ist deaktiviert, AUS: LED aktiviert |
|Ladegerät |Schalter |yes |EIN: USB-Ladekabel ist angeschlossen, externe Stromversorgung aktiviert.             |

Die Verfügbarkeit von Kanälen hängt vom Gerätetyp ab.
Die Bindung erkennt viele dieser Kanäle on-the-fly (wenn das Thing in den ONLINE-Status wechselt) und passt die Kanalstruktur des Thing an.
Das Gerät muss erkannt werden und ONLINE sein, um diesen Prozess erfolgreich abzuschließen.

### Geräte-Watchdog

Die Bindung überwacht die Verfügbarkeit des Geräts, sobald es ONLINE wird, indem sie periodische Statusanfragen an das Gerät sendet. Der Watchdog wird neu gestartet, wenn das Gerät ordnungsgemäß antwortet.

Kommunikationsfehler werden je nach Gerätetyp behandelt:

- Geräte mit normaler Stromversorgung wechseln zu OFFLINE, da dieser Status einen Fehler anzeigt
- batteriebetriebene Geräte bleiben ONLINE, da sich das Gerät normalerweise im Ruhezustand befindet.

Die Bindung überwacht auch, dass das Gerät mindestens einmal innerhalb eines bestimmten Zeitraums antwortet.
Der Zeitraum wird je nach Gerätetyp und Konfiguration berechnet:

- Batteriebetriebene Geräte: &lt;sleepPeriod aus Gerätekonfiguration&gt; + 10min, normalerweise 12h+10min=730min
- sonst, wenn CoIoT aktiviert ist: 3*&lt;updatePeriod aus den Geräteeinstellungen&gt;+10sec, normalerweise3*15+10=45sec
- sonst 2*60+10sec = 130sec

Sobald der Timer abläuft, schaltet das Gerät auf OFFFLINE und die Bindung beginnt, das Gerät regelmäßig neu zu initialisieren. 

Übersetzt mit www.DeepL.com/Translator (kostenlose Version)

## Sicherheit
![Installation, electrotechnical expertise](https://www.iso.org/obp/graphics/grs/40979e4a-aaa6-4564-bbfe-169131101e49_200.png)
Zur Installation dieses Produktes werden besondere elektrotechnische Fachkenntnisse gefordert.


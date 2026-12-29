# Bedienung mit Kamera und Roboter

Ohne Hardware hilft der [Schnellstart mit der Ballsimulation](../README.md#schnellstart-ohne-roboter).

> **Sicherheit:** Beim ersten Motortest müssen beide Ketten frei laufen. Den Ausschalter des Boards erreichbar halten. Die App erkennt weder Hindernisse noch Tischkanten und kann bei abgerissener Funkverbindung keinen Stopp mehr senden.

## 1 · Bild prüfen

Der Roboter kann dabei ausgeschaltet bleiben.

1. **Kamera und Ballverfolgung** öffnen und den Kamerazugriff erlauben.
2. Den Ball ins Bild halten. Ein gelber Kreis markiert den Rand, ein Kreuz die Mitte. Zwischen den blauen Linien gilt der Ball als mittig.
3. Den Ball nach links halten. Die App muss **Links** anzeigen. Ist die Kamera kopfüber montiert, unter **Bild und Farbe** die Drehung um 180° einschalten.

Wird der Ball schlecht erkannt, hilft **Bild und Farbe**. Mit **Nur Rot farbig anzeigen** sieht man, welche Pixel als Rot gelten.

| Problem | Einstellung |
| --- | --- |
| Ball bleibt im Schatten grau | Mindesthelligkeit senken |
| Orange Gegenstände gelten als Rot | Farbton verkleinern |
| Alles verstellt | **Standard** tippen |

**OK** speichert die Werte auf dem Handy.

## 2 · Abstand messen

1. Handy fest montieren, Kamera in Fahrtrichtung.
2. Den Ball mittig hinlegen, genau 50 cm von der Kamera bis zur Ballmitte.
3. **50 cm merken** tippen, sobald der Kreis ruhig ist.
4. Zur Kontrolle den Ball auf 75 und 100 cm legen und mit dem Maßband vergleichen.

Die Messung gilt nur für diesen Ball und diese Kameraansicht. Nach dem erneuten Öffnen der Kamera, nach Änderungen unter **Bild und Farbe** und bei einem anderen Ball muss neu gemessen werden.

## 3 · Drehrichtung prüfen

Beide Ketten müssen frei laufen.

1. Das ORB in den Bluetooth-Einstellungen des Handys koppeln.
2. In der App **Verbinden** tippen und das Board auswählen.
3. **Vorwärts** kurz halten und loslassen. Beide Ketten laufen vorwärts und stoppen.
4. **Links drehen** genauso prüfen.

| Problem | Lösung |
| --- | --- |
| Roboter fährt rückwärts statt vorwärts | **Vorwärts und rückwärts tauschen** einschalten |
| Roboter dreht zur falschen Seite | **Links und rechts tauschen** einschalten |

Beide Schalter gelten für Tasten, Joystick und Automatik. Nach jedem App-Start neu prüfen.

## 4 · Ausrichten und folgen

1. Mit verbundenem Roboter die Kamera öffnen.
2. **Nur ausrichten** tippen. Nach drei Sekunden dreht sich der Roboter zum Ball. Vorwärts fährt er dabei nicht.
3. **Stopp** tippen und den Abstand wie oben bei 50 cm messen.
4. Den Ball weiter weg legen und **Folgen** tippen. Nach drei Sekunden fährt der Roboter los.
5. Zuerst bei frei laufenden Ketten prüfen, was passiert, wenn der Ball verschwindet. Erst danach auf freier, ebener Fläche fahren.

**Stopp** wirkt sofort beim Berühren, auch während des Countdowns.

## Wann die Automatik endet

| Ereignis | Verhalten |
| --- | --- |
| Ball nicht mehr vollständig im Bild | Stopp, Neustart nur per Taste |
| 500 ms lang kein neues Bild | Stopp, Neustart nur per Taste |
| App verlassen oder Dialog geöffnet | Stopp, Neustart nur per Taste |
| App bemerkt den Verbindungsabbruch | Automatik endet. Ob das Board selbst anhält, ist noch zu prüfen |
| Ball näher als etwa 40 cm | Roboter wartet. Ab mehr als 45 cm fährt er von selbst weiter |

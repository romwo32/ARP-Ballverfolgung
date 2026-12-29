# Tests

## Ergebnisse vom 29.12.2026

| Test | Ergebnis |
| --- | --- |
| Lokale Tests (Fahrlogik, Farbe, Joystick) | 22 von 22 bestanden |
| Tests im Android-Emulator | 54 von 54 bestanden, 0 übersprungen |
| Debug- und Release-Build | erfolgreich |
| Lint | 0 Fehler, 25 Warnungen |
| Echter Roboter, echte Kamera, echtes Bluetooth | **noch nicht durchgeführt** |

Die 54 Emulator-Tests verteilen sich so:

| Testklasse | Anzahl | Prüft |
| --- | ---: | --- |
| [MainActivity2TouchTest](../app/src/androidTest/java/com/hbrs/MainActivity2TouchTest.java) | 39 | Tasten, Joystick, Ausrichten, Folgen, Stopp |
| [BallErkennungTest](../app/src/androidTest/java/com/hbrs/BallErkennungTest.java) | 10 | Erkennung in künstlichen Bildern |
| [BallSimulationTest](../app/src/androidTest/java/com/hbrs/BallSimulationTest.java) | 5 | Bedienung der Simulation, kein Zugriff auf die Motoren |

**Umgebung:** JDK 21, Gradle 8.13, Android SDK 36, Emulator mit Profil Pixel 5 (Android 11, API 30, x86_64). Die Bluetooth-Verbindung war simuliert.

**Herkunft:** Die Emulator-Tests liefen im früheren Arbeits-Repository mit Commit `ac7d40f`. Der Ordner `app` wurde von dort unverändert übernommen.

**Messreihe:** In 300 künstlichen Bildern mit je 200 roten Störpixeln wurde der Ball jedes Mal innerhalb der Toleranz gefunden. Farbmaske und Formsuche brauchten im Emulator im Median 0,59 ms. Die Bildrate auf einem echten Handy ist damit nicht gemessen.

**Abgebrochene Läufe:** Ein erster Emulator-Lauf endete nach 22 von 49 Tests, weil der Emulator beendet wurde. Ein Zwischenbuild scheiterte an einem veralteten Textverweis. Beides wurde behoben und wiederholt.

## Versuche mit der Simulation

Vorher den Ball mittig bei 80 px lassen, **50 cm merken** und **Folgen** tippen.

| Eingabe | Erwartung |
| --- | --- |
| Durchmesser 40 px, Ball mittig | Etwa 100 cm, nach dem Countdown M1 / M4 = 350 / 350 |
| Ball auf x = 100 ziehen | Linksdrehung, −200 / 200 |
| Ball auf x = 250 ziehen | Linkskurve, 175 / 350 |
| Ball auf x = 390 ziehen | Rechtskurve, 350 / 175 |
| Ball auf x = 540 ziehen | Rechtsdrehung, 200 / −200 |
| Mittig nacheinander 67, 105, 93 und 83 px | Fahren, Halt (38 cm), weiter Halt (43 cm), Fahren (48 cm) |
| **Ball ausblenden** oder Helligkeit auf 50 | Stopp, kein automatischer Neustart |
| **Bilder pausieren** | Stopp nach 500 ms |
| **Verbindung trennen** oder App wechseln | Stopp, 0 / 0 |

Die Simulation prüft Erkennung und Befehle. Der Ball im Bild bewegt sich nicht mit, wenn die Motorwerte sich ändern.

## Prüfblatt für das externe Team

Vom anderen Team auszufüllen. Bis dahin bleiben die Felder leer.

**Vorbereitung**

1. App laut [README](../README.md#schnellstart-ohne-roboter) installieren.
2. Handy montieren, Board koppeln, Bild und Drehrichtung prüfen ([Bedienung](BEDIENUNG.md)).
3. Freie, ebene Fläche ohne andere rote Gegenstände wählen.
4. Ball bei 50 cm messen und **50 cm merken** tippen.

Datum: ____________ · Team: ____________ · Handy: ____________ · Licht: ____________ · Commit: ____________

**Abstand**

| Maßband | Anzeige | Abweichung |
| ---: | --- | --- |
| 50 cm | | |
| 75 cm | | |
| 100 cm | | |

**Verhalten**

Versuche 1 bis 6 mit frei laufenden Ketten, erst danach auf dem Boden.

| Nr. | Versuch | Erwartung | OK | Nicht OK | Bemerkung |
| ---: | --- | --- | :---: | :---: | --- |
| 1 | **Vorwärts** halten und loslassen | Beide Ketten vorwärts, dann Stopp | | | |
| 2 | **Links drehen** und **Rechts drehen** | Dreht zur richtigen Seite, dann Stopp | | | |
| 3 | **Nur ausrichten**, Ball links und rechts | Dreht zum Ball, hält in der Mitte | | | |
| 4 | **Folgen**, dann Ball verdecken | Stopp, kein automatischer Neustart | | | |
| 5 | **Stopp** im Countdown und während der Fahrt | Sofortiger Stopp | | | |
| 6 | Bluetooth während langsamer Fahrt trennen | Ketten halten an. Zeit notieren | | | |
| 7 | Ruhenden Ball aus 1 bis 2 m anfahren | Hält bei etwa 40 cm vor der Kamera | | | |
| 8 | Ball nach dem Halt wegschieben | Fährt über 45 cm von selbst weiter | | | |
| 9 | Ball langsam rollen | Folgt dem Ball | | | |
| 10 | Roten Karton daneben stellen | Folgt weiter dem Ball | | | |

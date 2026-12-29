# ARP-Ballverfolgung

Eine Android-App, mit der ein Kettenroboter (mBot Ranger) einem roten Ball folgt. Das Handy sitzt auf dem Roboter, erkennt den Ball mit der Rückkamera und schickt die Fahrbefehle per Bluetooth an das Open Robotic Board (ORB).

Projekt von Roman und Daniel im Modul *Android Robotic Project* an der Hochschule Bonn-Rhein-Sieg, betreut von Prof. Thomas Breuer.

> **Stand 29.12.2026** · Die App ist fertig programmiert und im Emulator getestet. **Am echten Roboter wurde diese Version noch nicht erprobt.** Was noch fehlt, steht in [Offene Punkte](docs/OFFENE-PUNKTE.md).

<img src="docs/bilder/ballsimulation.png" alt="Ballsimulation im Emulator: Der Ball liegt rechts der Mitte, die App meldet Rechtskurve mit M1 350 und M4 175" width="300">

*Ballsimulation im Emulator. Der Ball liegt rechts, die App fährt eine Rechtskurve.*

## Schnellstart ohne Roboter

Du brauchst nur Android Studio, keinen Ball und kein Board.

1. Repository klonen und den **Hauptordner** in Android Studio öffnen.
   ```
   git clone https://github.com/romwo32/ARP-Ballverfolgung.git
   ```
2. Gradle synchronisieren lassen. Benötigt werden JDK 21 und Android SDK 36.
3. Unter **Build Variants** für `app` die Variante **debug** wählen.
4. Emulator oder Handy auswählen und **app ▶** starten.
5. In der App auf **Ball simulieren** tippen.
6. Den Ball in der Mitte lassen und **50 cm merken** tippen.
7. **Durchmesser** auf 40 px stellen. Die App zeigt jetzt etwa 100 cm an.
8. **Folgen** tippen, drei Sekunden warten und den Ball mit Maus oder Finger verschieben. Unten stehen die Motorwerte M1 und M4.

Mit dem echten Roboter geht es in der [Bedienungsanleitung](docs/BEDIENUNG.md) weiter.

## Was funktioniert

| Funktion | Umgesetzt | Automatisch getestet | Am Roboter geprüft |
| --- | :---: | :---: | :---: |
| Fahren mit vier Tasten und Joystick | ✅ | ✅ | offen |
| Bluetooth-Verbindung zum ORB | ✅ | nur simuliert | offen |
| Roten Ball erkennen (Farbe und runde Form) | ✅ | ✅ künstliche Bilder | offen |
| Farbwerte und Kameradrehung einstellen | ✅ | teilweise | offen |
| Abstand schätzen nach Messung bei 50 cm | ✅ | ✅ künstliche Bilder | offen |
| **Nur ausrichten**: auf der Stelle zum Ball drehen | ✅ | ✅ | offen |
| **Folgen**: hinfahren, lenken, bei etwa 40 cm halten | ✅ | ✅ | offen |
| Stopp bei Ballverlust, Bildausfall oder App-Wechsel | ✅ | ✅ | offen |
| Ballsimulation ohne Kamera und Roboter | ✅ | ✅ | entfällt |
| Ball suchen, wenn keiner zu sehen ist | ❌ | – | – |

Verschwindet der Ball, bleibt der Roboter stehen und wartet auf einen neuen Tastendruck. Eine Suchdrehung gibt es in dieser Version nicht.

## So funktioniert es

```mermaid
flowchart LR
    A[Kamerabild] --> B[Rote Pixel<br/>finden]
    B --> C[Rundesten roten<br/>Fleck wählen]
    C --> D[Position und<br/>Durchmesser]
    D --> E[Fahrbefehl<br/>bestimmen]
    E --> F[Bluetooth<br/>zum ORB]
    F --> G[Ketten<br/>M1 und M4]
```

1. **Farbe:** Jedes Pixel wird im HSV-Farbraum auf Rot geprüft.
2. **Form:** OpenCV sucht zusammenhängende rote Flächen. Die rundeste gewinnt.
3. **Richtung:** Liegt der Ball links oder rechts der Bildmitte, lenkt der Roboter dorthin.
4. **Abstand:** Je größer der Ball im Bild, desto näher ist er. Dafür misst man ihn einmal bei 50 cm.
5. **Halt:** Bei geschätzten 40 cm stoppt der Roboter. Erst über 45 cm fährt er weiter.

Formeln, Motorwerte und Klassendiagramm stehen in der [Funktionsweise](docs/FUNKTIONSWEISE.md).

## Wo steht was?

| Dokument | Inhalt |
| --- | --- |
| [Offene Punkte](docs/OFFENE-PUNKTE.md) | **Hier weitermachen.** Alles, was bis zur Abgabe noch fehlt |
| [Aufgabe](docs/AUFGABE.md) | Was der Kurs verlangt und welches Material dafür schon da ist |
| [Bedienung](docs/BEDIENUNG.md) | App mit Kamera und Roboter in Betrieb nehmen |
| [Funktionsweise](docs/FUNKTIONSWEISE.md) | Aufbau des Codes, Rechnung, Diagramme |
| [Tests](docs/TESTS.md) | Testergebnisse, Simulationsversuche und Prüfblatt für das externe Team |
| [Entwicklung](docs/ENTWICKLUNG.md) | Zeitlicher Verlauf und Entscheidungen |

Der eigene Code liegt in [`app/src/main/java/com/hbrs`](app/src/main/java/com/hbrs), die Simulation in [`app/src/debug`](app/src/debug).

## Bauen und testen

```
./gradlew :app:testDebugUnitTest :app:assembleDebug :app:lintDebug
./gradlew :app:connectedDebugAndroidTest
```

Der zweite Befehl braucht einen laufenden Emulator oder ein angeschlossenes Handy. Unter Windows heißt es `.\gradlew.bat` statt `./gradlew`. Die fertige App liegt danach unter `app/build/outputs/apk/debug/app-debug.apk`.

## Mitarbeiten

Für jede Änderung einen eigenen Branch anlegen, die Tests ausführen und einen Pull Request öffnen.

## Herkunft und Lizenz

Der eigene Code steht unter der [MIT-Lizenz](LICENSE). Die Klassen im Ordner [`ORB`](app/src/main/java/com/hbrs/ORB) stammen aus dem Kursmaterial von Thomas Breuer und sind davon ausgenommen. Drei davon wurden für dieses Projekt angepasst, siehe [Funktionsweise](docs/FUNKTIONSWEISE.md#orb-klassen). Bei Programmierung und Dokumentation wurden KI-Werkzeuge eingesetzt.

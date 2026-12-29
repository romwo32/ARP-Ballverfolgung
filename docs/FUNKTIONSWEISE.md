# Funktionsweise

## Ablauf pro Bild

```mermaid
flowchart TD
    S[Neues Bild] --> F{Bild jünger<br/>als 500 ms?}
    F -- nein --> X[Stopp]
    F -- ja --> V{Verbunden?}
    V -- nein --> X
    V -- ja --> A{Automatik<br/>gestartet?}
    A -- nein --> W[Nur Messung anzeigen]
    A -- ja --> B{Ball vollständig<br/>erkannt?}
    B -- nein --> X
    B -- ja --> C{Countdown<br/>vorbei?}
    C -- nein --> H[Motoren 0 / 0]
    C -- ja --> M{Modus}
    M -- Folgen --> Z{Ziel erreicht?}
    Z -- ja --> H
    Z -- nein --> L[Fahren und lenken]
    M -- Nur ausrichten --> D[Drehen, in der Mitte halten]
```

Nach einem **Stopp** ist die Automatik aus und muss neu gestartet werden. Bei **Motoren 0 / 0** läuft sie weiter und wartet.

## Aufbau des Codes

```mermaid
classDiagram
    class MainActivity2 {
        Tasten, Joystick, Bluetooth
    }
    class BallSimulation {
        künstliche Bilder, nur Debug
    }
    class Antrieb {
        <<interface>>
        verbunden()
        motoren(links, rechts)
    }
    class BallModus {
        Start, Countdown, Stopp
    }
    class BallFahrt {
        entscheide(x, durchmesser, bildZeit)
    }
    class CameraPreviewController {
        CameraX öffnen und schließen
    }
    class BildAnalyse {
        verarbeite(bild, zeit)
    }
    class BallErkennung {
        farbmaske()
        rundesterBall()
    }
    Antrieb <|.. MainActivity2
    Antrieb <|.. BallSimulation
    BallModus --> Antrieb
    BallModus --> BallFahrt
    MainActivity2 --> BallModus
    MainActivity2 --> CameraPreviewController
    MainActivity2 --> ORB
    BallSimulation --> BallModus
    BallSimulation --> BildAnalyse
    CameraPreviewController --> BildAnalyse
    BildAnalyse --> BallErkennung
```

Kamera und Simulation nutzen dieselbe Erkennung und dieselbe Fahrlogik. Nur `MainActivity2` spricht mit dem ORB. Die Simulation zeigt die Motorwerte lediglich an.

| Datei | Aufgabe |
| --- | --- |
| [MainActivity2](../app/src/main/java/com/hbrs/MainActivity2.java) | Startbildschirm, Tasten, Joystick, Bluetooth, Motoranschlüsse |
| [DriveMixer](../app/src/main/java/com/hbrs/DriveMixer.java) | Joystick in linke und rechte Geschwindigkeit umrechnen |
| [DrivePadView](../app/src/main/java/com/hbrs/DrivePadView.java) | Joystick zeichnen |
| [CameraPreviewController](../app/src/main/java/com/hbrs/CameraPreviewController.java) | Kamera öffnen, immer nur das neueste Bild auswerten |
| [KameraEinstellungen](../app/src/main/java/com/hbrs/KameraEinstellungen.java) | Dialog **Bild und Farbe** |
| [BildAnalyse](../app/src/main/java/com/hbrs/BildAnalyse.java) | Bild auswerten und Markierungen zeichnen |
| [BallErkennung](../app/src/main/java/com/hbrs/BallErkennung.java) | Rote Pixel und rundeste Form finden |
| [BallModus](../app/src/main/java/com/hbrs/BallModus.java) | Start, Countdown, 50-cm-Messung, Stopp, Überwachung |
| [BallFahrt](../app/src/main/java/com/hbrs/BallFahrt.java) | Fahrregeln und alle Grenzwerte |
| [BallSimulation](../app/src/debug/java/com/hbrs/BallSimulation.java) | Künstliche Ballbilder, fehlt im Release-Build |

## Ball erkennen

**Farbe.** Ein Pixel gilt als rot, wenn sein Farbton weniger als 20° von Rot abweicht, die Sättigung über 50 % und die Helligkeit über 50 von 255 liegt. Diese drei Werte lassen sich in der App ändern.

**Form.** Ein 3×3-Medianfilter entfernt einzelne Störpixel. Danach sucht OpenCV die Umrisse der roten Flächen. Eine Fläche kommt infrage, wenn sie

- mindestens 200 Pixel² groß ist,
- einen Kreisfaktor über 0,85 hat und
- nicht am Bildrand abgeschnitten ist.

`Kreisfaktor = 4 · π · Fläche / Umfang²`

Ein perfekter Kreis hat den Wert 1. Der höchste Wert gewinnt, bei Gleichstand die größere Fläche. Der kleinste umschließende Kreis liefert Mittelpunkt und Durchmesser.

## Abstand schätzen

`Abstand in cm ≈ 50 · Durchmesser bei 50 cm / aktueller Durchmesser`

Beispiel mit 80 Pixeln bei 50 cm:

| Durchmesser | Geschätzter Abstand |
| ---: | ---: |
| 40 px | 100 cm |
| 80 px | 50 cm |
| 100 px | 40 cm |

Das setzt denselben Ball, dieselbe Kamera und denselben Zoom voraus. Gemessen wird ab der Kamera, nicht ab der Vorderkante des Roboters.

## Fahrbefehle

`x = 2 · Ballmitte / Bildbreite − 1` ergibt −1 ganz links, 0 in der Mitte und +1 ganz rechts.

| Situation beim Folgen | M1 links | M4 rechts |
| --- | ---: | ---: |
| Ziel erreicht oder kein Ball | 0 | 0 |
| Weit links, x unter −0,35 | −200 | 200 |
| Leicht links, x unter −0,10 | 175 | 350 |
| Mitte | 350 | 350 |
| Leicht rechts, x über 0,10 | 350 | 175 |
| Weit rechts, x über 0,35 | 200 | −200 |

Das sind logische Werte: positiv heißt vorwärts. `MainActivity2` passt sie an die Einbaurichtung der Motoren an. Bei **Nur ausrichten** gibt es ausschließlich Drehung und Halt.

Der Halt bei 40 cm hat Vorrang vor dem Lenken. Weiter geht es erst über 45 cm. Dieser Abstand zwischen den Schwellen verhindert Ruckeln durch kleine Messfehler.

## Grenzwerte anpassen

Alle Werte stehen als Konstanten in `BallFahrt.java` und `BallErkennung.java`.

| Konstante | Wert | Bedeutung |
| --- | ---: | --- |
| `REFERENZ_CM` | 50 | Abstand bei der Messung |
| `ZIEL_CM` | 40 | Hier hält der Roboter |
| `NEUSTART_CM` | 45 | Darüber fährt er weiter |
| `MITTE` | 0,10 | Toleranz um die Bildmitte |
| `GROSSE_ABWEICHUNG` | 0,35 | Ab hier auf der Stelle drehen |
| `COUNTDOWN_MS` | 3000 | Wartezeit vor dem Start |
| `TIMEOUT_MS` | 500 | Höchstalter eines Bildes |
| `MIN_FLAECHE` | 200 | Kleinste Ballfläche in Pixel² |
| `MIN_KREISFAKTOR` | 0,85 | Mindestrundung |

## Bibliotheken

| Baustein | Version |
| --- | --- |
| Android Gradle Plugin / Gradle | 8.13.2 / 8.13 |
| compileSdk / targetSdk / minSdk | 36 / 35 / 23 (Android 6) |
| OpenCV | 4.13.0 |
| CameraX | 1.6.2 |
| AndroidX Activity | 1.10.1 |
| JUnit / AndroidX Test Runner | 4.13.2 / 1.7.0 |

## ORB-Klassen

Die Klassen in [`ORB`](../app/src/main/java/com/hbrs/ORB) stammen von Thomas Breuer. Gegenüber dem Kursmaterial wurden drei Dateien geändert:

- **ORB.java**: Variable für den Sendethread als `volatile` markiert.
- **ORB_RemoteBT.java**: Verbindungsauf- und -abbau abgesichert, damit Lese- oder Schreibfehler die Verbindung sauber schließen.
- **ORB_RemoteHandler.java**: Motorwerte und Konfiguration synchronisiert, damit beide Ketten ihre Werte gemeinsam erhalten.

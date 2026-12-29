# Entwicklung

Dieses Repository enthält nur den aktuellen Stand. Der vollständige Verlauf mit allen früheren Versionen liegt im [alten Arbeits-Repository ARP](https://github.com/romwo32/ARP). Die Angaben unten stammen aus dessen Git-Historie.

## Verlauf

| Datum | Schritt | Commit |
| --- | --- | --- |
| 17.11.2026 | Projektstart mit dem Kursmaterial | `0181371` |
| 18.11.2026 | Einfache Fahrsteuerung, Tests für Halten und Stoppen, erster Projektplan mit ML-Modell | `5f0ee75`, `0d7c2ec` |
| 23.11.2026 | Neue Fernsteuerung, Kameravorschau mit CameraX, beides zusammengeführt | `a5e2371`, `81dece8`, `743febc` |
| 30.11.2026 | Daniel ergänzt Tasten für links und rechts in der Button-Demo | `1bfe0c5` |
| 02.12.2026 | Erkennung roter Pixel nach Kursvorlage, Joystick statt Regler | `7817925`, `57902bc` |
| 16.12.2026 | Runde Formen mit OpenCV erkennen, Roboter auf den Ball ausrichten | `7db7506`, `78da1f3` |
| 18.12.2026 | Eigene App für die Ballverfolgung mit Abstandsschätzung und Folgen | `461bd98` |
| 29.12.2026 | Interaktive Ballsimulation, 54 Emulator-Tests | `ac7d40f` |
| 29.12.2026 | Aufgeräumtes Repository mit neuer Dokumentation | dieses Repository |

## Wichtige Entscheidungen

| Frage | Entscheidung | Grund |
| --- | --- | --- |
| Eigenes ML-Modell oder Bildverarbeitung? | Farbe und Form mit OpenCV | Kein Training und kein Datensatz nötig, für einen roten Ball gut nachvollziehbar |
| Größter oder rundester roter Fleck? | Der rundeste | Eine große rote Fläche kann auch ein Karton sein |
| Wie wird der Abstand bestimmt? | Eine Messung bei 50 cm | Kommt mit der Handykamera aus, ohne zusätzliche Sensoren |
| Was passiert bei Ballverlust? | Stopp und Neustart per Taste | Der Roboter soll nicht unerwartet losfahren |
| Eine oder zwei Abstandsgrenzen? | Halt bei 40 cm, weiter ab 45 cm | Verhindert ständiges Anfahren und Bremsen |
| Wie testen ohne Roboter? | Simulation mit derselben Erkennung und Fahrlogik | Emulator reicht aus, echte Motoren werden nicht angesprochen |

## Handyhalter

Der Halter wird 3D-gedruckt. Laut Konstruktionsdaten besteht er aus einer Platte mit 80 × 32 × 5 mm, acht 4-mm-Bohrungen und einem verstellbaren Kugelgelenk. Die Passform am Roboter ist noch ungeprüft. Fotos und Druckdateien liegen bei Roman und fehlen hier noch.

## Werkzeuge

Android Studio, Java 17, Gradle, Git und GitHub. Bei Code, Entwürfen und Dokumentation kamen KI-Werkzeuge zum Einsatz. Geprüft wurde der Code mit den [automatischen Tests](TESTS.md), die Prüfung am Roboter steht aus.

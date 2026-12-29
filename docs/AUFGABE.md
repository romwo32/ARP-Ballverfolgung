# Aufgabe

Zusammengefasst aus dem Kursmaterial von Prof. Thomas Breuer ([GitLab des Fachbereichs](https://git.inf.h-brs.de/vorlesungen/bi-androidroboticproject), Ordner `4_Project`). Die Unterlagen selbst sind hier nicht enthalten. Maßgeblich sind das Original und die Angaben in LEA.

## Was gebaut werden soll

Eine Android-App soll einen mobilen Roboter so steuern, dass er mit einer Kamera selbstständig einem vorgegebenen Objekt folgt.

| Vorgabe | Umsetzung im Projekt |
| --- | --- |
| Zielobjekt frei wählbar, empfohlen wird ein einfarbiges, rundes Objekt | Roter Ball |
| Roboter ist ein mBot Ranger von Makeblock | Kettenfahrzeug, Motoren an M1 (links) und M4 (rechts) |
| Keine Sensoren am Roboter, das Android-Gerät wird daran befestigt | Nur die Rückkamera des Handys, 3D-gedruckter Halter |
| Steuerbefehle per Bluetooth | Verbindung zum Open Robotic Board |
| Entwicklung in Java mit Android Studio | Java 17, CameraX und OpenCV |

## Was abgegeben werden muss

- Vorführung und Erläuterung des Projekts
- vollständiges Software-Projektverzeichnis
- Projektdokumentation
- Upload in LEA, Termin beachten

Nach dem Abgleich in LEA vom 29.12.2026 ist die Dokumentation als PDF abzugeben, alles Übrige geordnet als ZIP.

## Dokumentation

Außenstehende sollen das Projekt damit verstehen können. Verlangt werden diese Kapitel:

| Kapitel | Inhalt laut Kurs | Material hier | Fehlt noch |
| --- | --- | --- | --- |
| Introduction | Anforderungen, Aufbau, Kommunikation, Verhalten des Roboters | Diese Seite, [README](../README.md) | Fotos vom Aufbau |
| Method | Werkzeuge, Vorgehen, Teamorganisation, Versionierung | [Entwicklung](ENTWICKLUNG.md) | Aufgabenverteilung |
| Concept | Ideen, Skizzen, Probleme und Lösungen | [Entscheidungen](ENTWICKLUNG.md#wichtige-entscheidungen) | Skizzen, Halter und Druck |
| Architecture and Design | Ablauf- und Klassendiagramm, Bibliotheken, Code | [Funktionsweise](FUNKTIONSWEISE.md) | – |
| Test and Validation | Testbeschreibung für Externe, Ergebnisse mit OK / nicht OK | [Tests](TESTS.md) | Ergebnisse des externen Teams |
| Evaluation | Neutrale Bewertung der Testergebnisse | [Bekannte Grenzen](OFFENE-PUNKTE.md#bekannte-grenzen) | Auswertung nach dem Fahrtest |

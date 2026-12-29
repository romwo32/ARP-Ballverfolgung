# Offene Punkte

Stand 29.12.2026. Diese Liste ersetzt den früheren Projektplan.

## 1 · Sofort möglich, ohne Roboter

**App**

- [ ] Projekt klonen, bauen und die Ballsimulation einmal durchspielen ([Schnellstart](../README.md#schnellstart-ohne-roboter)).
- [ ] In der **Kameraansicht** anzeigen, warum **Folgen** gesperrt ist: keine Verbindung, kein Ball oder keine 50-cm-Messung. In der Simulation gibt es diese Anzeige schon. Einstieg: Methode `freigabe` in [BallModus.java](../app/src/main/java/com/hbrs/BallModus.java) und ihr Gegenstück in [BallSimulation.java](../app/src/debug/java/com/hbrs/BallSimulation.java).
- [ ] Screenshots der Startansicht, der Kameraansicht und von **Bild und Farbe** aufnehmen. Ein Bild der Simulation liegt unter [bilder](bilder/ballsimulation.png).
- [ ] Kurze Bildschirmaufnahme der Simulation als Demo aufnehmen.

**Unterlagen**

- [ ] Abgabefrist und Vorführtermin in LEA prüfen.
- [ ] Vorhandene Arbeitsfassung der Projektdokumentation mit dem aktuellen Stand abgleichen. Sie liegt bei Roman und ist **nicht** in diesem Repository. Die [Zuordnung der Kapitel](AUFGABE.md#dokumentation) zeigt, welche Texte von hier übernommen werden können.
- [ ] Fotos vom Roboter und Aufbau ergänzen. Sie liegen bei Roman. Vorher Personen und private Bildschirminhalte entfernen.
- [ ] Druckdateien des Handyhalters (3MF) ergänzen. Vorher klären, welche Teile selbst konstruiert und welche übernommen sind und welche Lizenz für fremde Teile gilt.
- [ ] Drucker, Material, Einstellungen und Druckdauer nur eintragen, wenn sie belegt sind.
- [ ] Aufgabenverteilung im Team gemeinsam festhalten.

## 2 · Erst mit Handy, Ball und Roboter

Reihenfolge einhalten. Vor der ersten Bodenfahrt müssen die Ketten frei laufen.

- [ ] **Halter:** Handy montieren. Sitz, Kabel und Blickfeld prüfen. Die Passform ist noch nicht bestätigt.
- [ ] **Kalibrierung:** Ball bei 50 cm merken, dann bei 75 und 100 cm mit dem Maßband vergleichen. Bisher gibt es keine echten Messwerte. Die 80 px in der Simulation sind nur ein Beispiel.
- [ ] **Drehrichtung:** Bei frei laufenden Ketten prüfen, ob vorwärts, links und rechts stimmen.
- [ ] **Funkabbruch:** Bei frei laufenden Ketten Bluetooth trennen. Hält das Board von selbst an? Solange das ungeklärt ist, keine Bodenfahrt.
- [ ] **Fahrt:** Ruhenden Ball anfahren, danach einem langsam rollenden Ball folgen. Endabstand, Bremsweg und Rutschen notieren.
- [ ] **Licht:** Schatten, Spiegelungen und andere rote Gegenstände ausprobieren.
- [ ] **Externer Test:** Ein anderes Team füllt das [Prüfblatt](TESTS.md#prüfblatt-für-das-externe-team) aus. Der Kurs verlangt diese Ergebnisse.

## 3 · Abgabe

- [ ] Projektdokumentation als PDF
- [ ] ZIP mit dem vollständigen Android-Projekt, zulässigen Druckdateien, Testbelegen und Demo
- [ ] ZIP in einem leeren Ordner entpacken und das Projekt probeweise öffnen
- [ ] In LEA hochladen und die Bestätigung sichern
- [ ] Vorführung aufteilen und üben

## Bekannte Grenzen

- Eine runde rote Scheibe wird ebenfalls als Ball erkannt.
- Bei mehreren roten Bällen kann das Ziel wechseln.
- Ein am Bildrand angeschnittener Ball gilt als nicht erkannt.
- Die App erkennt keine Hindernisse und keine Tischkanten.
- Reißt die Funkverbindung ab, kann die App keinen Stoppbefehl mehr senden.
- 40 und 45 cm sind Schaltschwellen im Code, keine gemessenen Anhaltewege.

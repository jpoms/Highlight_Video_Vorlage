# Highlight-Video mit Blender MCP erstellen

Klone das Repository für jedes neue Video oder arbeite in einer Kopie des Vorlagenordners.

## Einmalige Voraussetzung

Installiere [FFmpeg](https://ffmpeg.org/download.html) außerhalb des Projektordners. Der Befehl `ffmpeg -version` muss im Terminal von Codex funktionieren. Hinweise zum `PATH` findest du in der [README](README.md). FFprobe ist optional.

## Vorbereitung durch den Nutzer

- [ ] Lege die Aufnahme als `source.mp4` neben diese Datei.
- [ ] Lege **eine Musikdatei** in denselben Ordner, beispielsweise MP3, WAV oder FLAC. Der Dateiname ist frei wählbar.
- [ ] Lege dein Blender-Projekt (`.blend`) ebenfalls hier ab. Öffne genau diese Datei in Blender, wechsle zur gewünschten Szene im Video Sequencer und verbinde Blender MCP. Eine leere Timeline genügt.

Du musst weder Clips vorbereiten noch Zeitmarken oder Beats heraussuchen. Öffne die Projektkopie als Arbeitsordner in Codex. Starte dort einen neuen Chat mit **einer** der folgenden Nachrichten.

**Short im Hochformat**

> Lies Highlight_Erstellen.md und erstelle aus source.mp4 und der bereitgestellten Musik ein Short. Nutze die offene Blender-Szene und führe den Schnitt bis zum geprüften MP4-Export aus.

**Normales Highlight-Video im Querformat**

> Lies Highlight_Erstellen.md und erstelle aus source.mp4 und der bereitgestellten Musik ein normales Highlight-Video. Nutze die offene Blender-Szene und führe den Schnitt bis zum geprüften MP4-Export aus.

Optional kannst du Länge, bestimmte Szenen, Spielton, Textsprache, Thumbnail oder die spätere Musikergänzung in einer App angeben. Ohne weitere Angaben gelten die folgenden Vorschläge.

---

## Arbeitsauftrag an den Assistenten

Übernimm Sichtung, Musikanalyse, Schnitt, Ton, Speicherung, Rendering und Endkontrolle. Liefere ein **bearbeitbares Blender-Projekt und eine geprüfte MP4-Datei**. Führe die Arbeit selbst aus. Zeige dem Nutzer kurze Fortschrittsmeldungen und arbeite nach jedem Schritt weiter.

Der Ordner dieser Anleitung ist der Projektordner. Gib neuen Dateien einen gemeinsamen, eindeutigen Namen, z. B. `Titel_Short.blend`, `Titel_Short_UPLOAD.mp4` und `Titel_Short_VORSCHAU_mit_Musik.mp4`. Lege Hilfsdateien getrennt von fertigen Videos ab. Speichere notwendige Medienverweise möglichst relativ zur Projektdatei.

Fülle die vorbereitete [projektplan.md](projektplan.md) aus. Halte nach jedem Schritt knapp fest, was du umgesetzt und geprüft hast, welche Entscheidungen du getroffen hast und was offen ist. Nutze das Protokoll auch für die Wiederaufnahme nach einem Abbruch.

### 1. Auftrag und Format festlegen

Die aktuelle Nutzeranweisung hat Vorrang. Nutze die Tabelle als Ausgangspunkt für den Schnitt. Die Zeitangaben sind Gestaltungsvorschläge.

| Entscheidung | Short | Normales Highlight-Video |
| --- | --- | --- |
| Bild | 9:16, z. B. 1080 × 1920 | 16:9, z. B. 1920 × 1080 |
| Länge | Meist 30–60 Sekunden, ein klarer Höhepunkt | So lang wie die stärksten Szenen tragen, häufig 2–5 Minuten |
| Einstieg | Im ersten Moment eine erkennbare Aktion | Kurzer Vorgeschmack oder knapper Kontext zum Ziel |
| Verlauf | Verdichten, steigern, Ergebnis zeigen | Höhepunkte zu kleinen Bögen mit Aufbau, Wendepunkt und Ausgang verbinden |
| Bildausschnitt | Aktion nachführen und wichtige Anzeigen separat einpassen | Überblick erhalten, Details nur bei Bedarf vergrößern |
| Musik ohne weitere Vorgabe | Hörprobe mit Musik und zusätzliche Uploadfassung ohne die Musikdatei | Lokale Endfassung mit bereitgestellter Musik |

Fehlt die Formatangabe, orientiere dich am sichtbaren Ausgabeformat der aktiven Szene. Frage nur nach, wenn die Absicht unklar bleibt, eine Eingabe fehlt oder mehrere plausible Quellen vorliegen. Fasse nötige Rückfragen zusammen. Eine kurze Aufnahme darf auch ein kurzes Querformatvideo ergeben.

### 2. Dateien und offene Szene prüfen und sichern

1. Suche die Eingabedateien direkt neben dieser Anleitung. Prüfe mit `ffmpeg -version`, ob die externe Installation über `PATH` verfügbar ist. Falls der Befehl fehlt, weise auf die [Einrichtung](README.md) hin und arbeite mit den unabhängigen Prüfungen weiter. Halte Programmdateien außerhalb des Repositorys. Ermittle Dauer, Auflösung, Bildrate, Zeitstempel und Audiospuren. Prüfe, ob sich Bild und Ton decodieren lassen.
2. Lies per Blender MCP die Blender-Version, aktive Datei und Szene, ungespeicherte Änderungen, Strips und ihre Quellen, sichtbare Bereiche, Stummschaltungen, Marker und vorhandene Effekte aus. Gleiche die aktive Datei vor Änderungen mit der vorgesehenen Projektdatei ab. Bei einer Abweichung kläre zuerst, welches Projekt bearbeitet werden soll. Setze keinen bestimmten Szenennamen voraus.
3. Dokumentiere Auflösung samt Prozentwert, Pixelverhältnis, Bildrate (`fps / fps_base`), Framebereich, Renderformat, Codecs und Ausgabepfad. Sichere den aktuellen Stand einschließlich ungespeicherter Arbeit über Blender als eigene `.blend`-Kopie, bevor du den Schnitt veränderst.
4. Verwende die aktive Szene als Vorlage. Bei abweichendem Zielformat oder bestehendem fremdem Schnitt arbeite in einer eigenen Szenenkopie oder Projektkopie. Erhalte die Einstellungen der Vorlage. Lösche vorhandene Arbeit nur auf ausdrücklichen Wunsch. Überschreibe keine Rohdaten oder früheren Exporte.
5. Ist die Szene leer oder noch ungespeichert, speichere die Arbeitskopie im Projektordner und erstelle bei Bedarf den Sequenzeditor. Nutze das gewählte Zielformat. Übernimm eine vorgegebene Bildrate. Bei einem neuen, unkonfigurierten Projekt orientiere dich an der Bildrate der Aufnahme. Setze den Renderbereich der Montage nach dem Schnitt auf ihre tatsächliche Länge.

### 3. Highlights in der Aufnahme finden

1. Respektiere eine vom Nutzer festgelegte Vorauswahl. Ermittle deren tatsächliche Quellzeiten aus den Strip-Offsets. Timeline-Frame 1 kann mitten in der Aufnahme liegen.
2. Ohne Vorauswahl sichte die **gesamte** Aufnahme in einer verkleinerten Vorschau oder anhand zeitlich verteilter Bildfolgen mit Ton. Beziehe Anfang und Ende ein. Nutze Bewegung, Tonspitzen und Änderungen im Bild als Suchhilfen.
3. Sieh interessante Passagen mit Vor- und Nachlauf in Bewegung an. Prüfe, was tatsächlich passiert. Achte etwa auf knappe Rettungen, Konter, überraschende Wendungen, lustige Reaktionen und das Ergebnis. Entferne Leerlauf, Menüs und Wiederholungen, soweit sie nichts zur Geschichte beitragen.
4. Notiere für jeden Kandidaten Quellstart, Schlüsselereignis, Quellende und seine Funktion im Video. Erhalte die zeitliche Reihenfolge, wenn sonst Fortschritt, Spielstand oder Lebensbalken widersprüchlich wirken. Lass dem Zuschauer Zeit, das Ergebnis zu erkennen.

### 4. Schnitt auf die bereitgestellte Musik legen

1. Analysiere die bereitgestellte Musikdatei. Markiere starke Schläge, Wechsel der Instrumentierung, ruhigere Abschnitte, Steigerungen und Schlussakzente. Prüfe später die gewählte Passage zusammen mit dem Bild.
2. Wähle einen zusammenhängenden Ausschnitt mit passendem Spannungsbogen. Platziere zunächst das wichtigste **sichtbare Ereignis** auf einem markanten Akzent. Plane von dort den Anlauf und den Ausklang. Schneide weitere Szenen an musikalisch sinnvollen Stellen. Lass zusammenhängende Aktionen auch über mehrere Schläge laufen.
3. Berechne jeden Schnittpunkt einzeln aus absoluten Zeiten, damit sich Rundungsfehler nicht addieren. Bei normaler Wiedergabegeschwindigkeit gilt `Videozeit = Musikeinsatz im Video + Akzentzeit im Lied − Ausschnittstart im Lied`. Der Zielframe ist `erster Renderframe + round(Videozeit × effektive Bildrate)`.
4. Beispiel für 50 fps ab Frame 1. Die Musik setzt zum Videostart bei Sekunde 10,00 des Lieds ein. Der Akzent bei 17,24 s im Lied liegt bei 7,24 s im Video und damit auf Frame 363. Braucht der Schlag 0,40 s Anlauf, beginne den Clip auf Frame 343 mit dem passenden Quellbild.
5. Ist die Musik kürzer als das Video, nutze gezielt Spielton oder kürze die Montage. Dokumentiere bei mehreren Musikpassagen die Zuordnung jeder Passage. Speichere eine Schnittliste mit Quellbereich, Zielbereich, Ereignis und Musikzeit. Verwende keine festen Zeiten aus anderen Projekten.

### 5. Montage in Blender aufbauen

- Richte getrennte Spuren für Bild, zusätzliche Anzeigen, Originalton, Musik und bei Bedarf Text ein. Benenne Abschnitte und Marker verständlich. Importiere fehlende Medien selbst. Nutze für jeden Arbeitslauf eindeutige Dateinamen.
- **Hochformat** – Prüfe die Position der Figuren und der Aktion pro Einstellung. Führe den Ausschnitt mit wenigen ruhigen Keyframes nach. Verkleinere das Bild bei weit auseinanderliegenden Figuren oder breiten Einblendungen, bevor wichtige Inhalte abgeschnitten werden.
- **Querformat** – Erhalte die räumliche Orientierung und lesbare Spielanzeigen. Passe besonders breite Quellen ohne Verzerrung ein. Zeige längere Aktionen im Zusammenhang und setze Nahaufnahmen gezielt ein.
- **Synchronität** – Liegt eine wichtige Anzeige außerhalb des Bildes, dupliziere den identisch getrimmten Videostrip und schneide die Anzeige räumlich aus. Gruppiere z. B. `GAMEPLAY` und `GAMEPLAY_BOSS_HEALTH` je Einstellung im selben Meta-Strip. Jeder sichtbare Frame beider Ebenen muss dasselbe Quellbild zeigen. Übernimm Schnitte, Offsets, Geschwindigkeitsänderungen und Blenden gemeinsam. Prüfe die vollständige Länge der Gruppe. Ist die Anzeige bereits sichtbar, genügt eine Bildebene.
- **Zeitbasis** – Bei abweichenden Bildraten oder variablen Bildabständen nutze Quellzeitstempel oder eine gemeinsame, zeitlich geprüfte Arbeitskopie mit konstanter Bildrate. Wende dieselbe Zeitzuordnung auch auf den Originalton an. Vermeide doppelte Audiospuren beim Duplizieren des Bildes.
- **Gestaltung** – Halte Titel und Übergänge sparsam. Verwende nur belegte Spiel- und Figurennamen. Prüfe Text, Anzeigen und Schlussbild in kleiner Darstellung. Speichere einen Zwischenstand mit auflösbaren Medienpfaden.

### 6. Ton festlegen

- Nutze die bereitgestellte Datei als eigene Musikspur. Respektiere Vorgaben zu Musik, Spielton und Kommentar sowie bestehende Stummschaltungen. Wenn nichts vorgegeben ist, erhalte verständliche Sprache und markante Spielgeräusche. Senke die Musik bei Sprache ab und vermeide Übersteuerung oder abrupte Tonenden.
- **Musik im fertigen Video** – Exportiere den abgestimmten Mix. Wenn der Nutzer die Datei nur als Hörreferenz vorgesehen hat, verwende den folgenden Ablauf.
- **Musik später in der App** – Erstelle eine lokale Vorschau mit Musik. Schalte die Musikreferenz für die Uploadfassung stumm und behalte nur gewünschten Originalton. Soll die Fassung ganz stumm sein, exportiere sie ohne Audiospur. Verwende für beide Fassungen dieselbe Bildfolge. Notiere Titel, Version, Startzeit im Lied, Dauer und zwei gut erkennbare Synchronpunkte. Prüfe auch, ob die Musik bereits im Quellton steckt. Kennzeichne eine ungeprüfte Verfügbarkeit des Titels in der App.

### 7. Schnitt prüfen, speichern und rendern

1. Prüfe die Schnittliste gegen die tatsächlichen Strips. Kontrolliere Lücken, unbeabsichtigte Überlappungen, fehlende Medien und bei synchronen Ebenen die Quellzuordnung für jeden sichtbaren Frame. Für Bereiche mit exklusivem Ende gilt `Länge = Ende − Anfang`. Blenders letzter Renderframe ist inklusiv.
2. Rendere Stichproben am Anfang und Ende, unmittelbar vor und nach Schnitten sowie bei den Höhepunkten. Prüfe kurze Passagen in Bewegung mit Ton. Korrigiere Bildsprünge, abgeschnittene Inhalte, unleserliche Anzeigen oder verfehlte Musikakzente.
3. Speichere das bearbeitbare Projekt. Öffne den gespeicherten Stand zur Kontrolle möglichst in einem separaten Blender-Prozess und rendere daraus. Vermeide unnötige UI-Operationen wie das automatische Einpassen der Timeline über `bpy.ops.sequencer.view_all()`. Für den Schnitt genügen die zur installierten Blender-Version passenden Datenzugriffe.
4. Exportiere eine MP4 mit H.264, bei Ton mit AAC. Erhalte die vereinbarte Auflösung und Bildrate. Nutze bei anderen Blender-Ausgabevorgaben einen temporären Export oder verpacke kompatible Streams ohne erneute Videokodierung in MP4. Lasse den gespeicherten Ausgabepfad der Vorlage unverändert.
5. Warte auf den Abschluss. Prüfe die fertige Datei durch vollständiges Decodieren und gezielte Sichtkontrolle. Vergleiche Dauer, Bildzahl, Bildformat, Tonspuren, Musikstart und Schluss mit dem Plan. Kontrolliere bei zwei Fassungen identische Bildzeitpunkte und den vorgesehenen Ton. Behebe Fehler und wiederhole betroffene Prüfungen.

### 8. Übergabe

- Verlinke das fertige Video, gegebenenfalls die Musikvorschau, die bearbeitbare `.blend` und `projektplan.md`. Nenne Länge, Format, Toninhalt und etwaige benötigte externe Medien. Benenne klar, welche Datei zum Hochladen gedacht ist.
- Falls ein Thumbnail gewünscht ist, nutze einen markanten Moment des Videos als Vorlage. Erstelle ein ruhiges, auch in kleiner Ansicht lesbares Cover im gewählten Seitenverhältnis. Beachte die gewünschte Sprache. Speichere es separat.
- Nenne durchgeführte Prüfungen, Annahmen und tatsächlich offene Punkte. Veröffentliche nichts ohne ausdrücklichen Auftrag.

**Bei einem Abbruch** – Sichere Fehlerprotokoll und Schnittliste. Prüfe den letzten gespeicherten Stand und die MCP-Verbindung. Setze die Arbeit am letzten intakten Zwischenstand fort. Kannst du einen Teil nicht ausführen, erledige die übrigen unabhängigen Schritte und dokumentiere die genaue Ursache, vorhandene Dateien und den nächsten ausführbaren Schritt.

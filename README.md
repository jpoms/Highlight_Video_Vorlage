# Highlight-Videos mit Blender MCP

Mit dieser Vorlage kann ein neuer Codex-Chat aus einer Aufnahme und einer Musikdatei ein Short im Hochformat oder ein Highlight-Video im Querformat schneiden, in Blender speichern und als MP4 exportieren.

## Einmalige Voraussetzungen

- Blender mit verbundenem Blender MCP und einem Codex-Chat, der darauf zugreifen kann
- [FFmpeg](https://ffmpeg.org/download.html) als separat installiertes Kommandozeilenprogramm im `PATH` von Codex. FFprobe ist optional.

Unter Windows kannst du einen Windows-Build über die verlinkte FFmpeg-Seite beziehen. Entpacke ihn außerhalb des Projektordners und füge den Ordner mit `ffmpeg.exe` zum Benutzer-`PATH` hinzu, zum Beispiel `C:\FFmpeg\bin`. Starte Codex und das Terminal nach einer Änderung am `PATH` neu.

Prüfe im Terminal des Arbeitsordners, ob die Versionsnummer ausgegeben wird.

```sh
ffmpeg -version
```

## Neues Video erstellen

1. Klone das Repository für dein Video oder erstelle eine Arbeitskopie.
2. Lege `source.mp4`, eine Musikdatei und dein Blender-Projekt (`.blend`) neben diese README.
3. Öffne die Projektdatei in Blender, aktiviere die Schnittszene und verbinde Blender MCP. Eine leere Timeline genügt.
4. Öffne den Ordner in Codex und wähle eine Startnachricht.

**Short**

> Lies Highlight_Erstellen.md und erstelle mir ein Short.

**Querformat**

> Lies Highlight_Erstellen.md und erstelle mir ein normales Highlight-Video.

Die [Arbeitsanleitung](Highlight_Erstellen.md) beschreibt den Schnitt und die Tonvarianten. Der Assistent hält die Ergebnisse im [Projektplan](projektplan.md) fest. Die [Git-Ausschlussliste](.gitignore) hält FFmpeg, gängige Mediendateien und Blender-Projekte aus neuen Commits heraus.

# Schnitt

Lokale Desktop-App für Gebäudepunktwolken im E57-Format. Schnitt unterstützt die Ausrichtung an Boden, Decke und Wänden, Schnitte entlang X, Y und Z sowie einen CAD-Editor.

## Download

[Neueste stabile Version für Mac und Windows](https://github.com/JPE-Studio/Schnitt-Updates/releases/latest)

- **macOS 14 und neuer mit Apple Silicon** — Das ZIP mit der Endung `macOS-arm64.zip` entpacken und Schnitt.app öffnen. Lokal signiert, nicht notarisiert.
- **Windows 10 oder 11 x64** — Das ZIP mit der Endung `Windows-x64.zip` vollständig entpacken und Schnitt.exe starten. Der Ordner runtime muss daneben bleiben. Die Anwendung ist unsigniert.

## Updates

Ab Version 0.10.0 prüft Schnitt beim Start die neueste stabile Version. „Jetzt installieren“ lädt das passende Paket, prüft die SHA-256-Prüfsumme, installiert und öffnet die neue Version. Der bisherige Programmordner bleibt als Rückfallmöglichkeit erhalten. Künftig die neue Version öffnen und gegebenenfalls die Verknüpfung aktualisieren.

Dafür ist kein GitHub-Konto erforderlich. Zur Updateprüfung verbindet sich die App mit GitHub. Punktwolken und Projekte werden dabei nicht übertragen.

Automatisch erkannte Bauteile und Maße am Scan überprüfen.

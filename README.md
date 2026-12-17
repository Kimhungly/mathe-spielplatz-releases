# Mathe-Spielplatz – Windows-Installer

Hier liegen nur die fertigen Installer der Windows-App **Mathe-Spielplatz** (Lern- und Simulations-App für das
Maschinenbau-Studium). Der Quellcode liegt in einem privaten Repository.

## Installieren

1. Unter **[Releases](../../releases/latest)** die Datei `Mathe-Spielplatz_1.0.NNN_x64-setup.exe` herunterladen.
   Blockiert Chrome den Download: `chrome://downloads` öffnen → bei der Datei **Behalten** wählen, oder Edge nehmen.
2. Doppelklick. Windows SmartScreen fragt beim ersten Mal nach, weil der Installer kein gekauftes
   Microsoft-Zertifikat hat: **Weitere Informationen → Trotzdem ausführen**.
3. Keine Administratorrechte nötig. Danach steht **Mathe-Spielplatz** im Startmenü.

## Updates

Die installierte App prüft bei jedem Start
[`latest.json`](../../releases/latest/download/latest.json) im neuesten Release. Gibt es eine neue Version, zeigt die
Startseite **„Neue Version … – Jetzt aktualisieren“**. Ein Klick lädt den Installer, prüft dessen Signatur gegen den
in die App eingebauten Schlüssel, installiert und startet neu. Lernstand und Studio-Modelle bleiben erhalten.

## Wie die Releases entstehen

Jeder Push auf `main` im privaten Repository startet dort den Workflow **Windows-App**. Er baut und signiert den
Installer und legt hier ein Release an mit:

| Datei | Zweck |
| --- | --- |
| `Mathe-Spielplatz_1.0.NNN_x64-setup.exe` | Installer |
| `…setup.exe.sig` | Update-Signatur (minisign) |
| `latest.json` | Version, Notiz, Download-Adresse und Signatur für die App |

Dafür braucht das private Repository die Secrets `RELEASES_TOKEN` (Fine-grained Token, nur dieses Repository,
„Contents: Read and write“) und `TAURI_SIGNING_PRIVATE_KEY`.

## KI in der App

Die KI nutzt die lokal installierte Claude Code CLI mit deinem Claude-Konto (kein API-Key):
PowerShell → `irm https://claude.ai/install.ps1 | iex`, danach einmal `claude` starten und anmelden.

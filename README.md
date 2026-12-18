
<div align="center">

# 🦆 Escape From Duckov Coop Mod · Stabile Version

**Macht das Einzelspieler-Abenteuer von „Escape From Duckov" zu einer Koop-Erfahrung, die ihr zusammen mit Freunden erkunden, kämpfen und flüchten könnt.**

[![Version](https://img.shields.io/badge/Version-1.4.8.1-2ea44f?style=flat-square)](https://github.com/Mr-sans-and-InitLoader-s-team/Escape-From-Duckov-Coop-Mod-Preview/releases/tag/v1.4.8.1)
[![Steam Workshop](https://img.shields.io/badge/Steam-Workshop-1b2838?style=flat-square&logo=steam)](https://steamcommunity.com/sharedfiles/filedetails/?id=3591341282)
[![Stars](https://img.shields.io/github/stars/Mr-sans-and-InitLoader-s-team/Escape-From-Duckov-Coop-Mod-Preview?style=flat-square&logo=github)](https://github.com/Mr-sans-and-InitLoader-s-team/Escape-From-Duckov-Coop-Mod-Preview/stargazers)
[![Forks](https://img.shields.io/github/forks/Mr-sans-and-InitLoader-s-team/Escape-From-Duckov-Coop-Mod-Preview?style=flat-square&logo=github)](https://github.com/Mr-sans-and-InitLoader-s-team/Escape-From-Duckov-Coop-Mod-Preview/network/members)
[![Issues](https://img.shields.io/github/issues/Mr-sans-and-InitLoader-s-team/Escape-From-Duckov-Coop-Mod-Preview?style=flat-square&logo=github)](https://github.com/Mr-sans-and-InitLoader-s-team/Escape-From-Duckov-Coop-Mod-Preview/issues)
[![Last Commit](https://img.shields.io/github/last-commit/Mr-sans-and-InitLoader-s-team/Escape-From-Duckov-Coop-Mod-Preview?style=flat-square&logo=github)](https://github.com/Mr-sans-and-InitLoader-s-team/Escape-From-Duckov-Coop-Mod-Preview/commits/master)
[![License](https://img.shields.io/badge/License-Modified%20AGPL--3.0-blue?style=flat-square)](LICENSE.txt)

**[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3591341282)** · **[Änderungsprotokoll](CHANGELOG.md)** · **[Fehler melden](https://github.com/Mr-sans-and-InitLoader-s-team/Escape-From-Duckov-Coop-Mod-Preview/issues)**

[English](README_EN.md) | [简体中文](README.md) | **Deutsch**

</div>

> [!IMPORTANT]
> Die aktuelle Version ist die **stabile Version 1.4.8.1**. Sie behebt das Problem, dass die Maus im Online-Menü nach dem Laden eines Spielstands versteckt war und Klicks durch das Menü hindurch zum Charakter-Durchschlagen führten. Die interne Versionsnummer lautet **1.4.8.1**.
> Ladet das komplette Paket über den [GitHub Release](https://github.com/Mr-sans-and-InitLoader-s-team/Escape-From-Duckov-Coop-Mod-Preview/releases/tag/v1.4.8.1) herunter und entpackt es in das Mod-Verzeichnis für den Online-Modus. Der Host (Spielleiter) **und alle Mitspieler** müssen auf diese korrigierte Version aktualisieren.
> Bei Mods mit erweiterten Inventarplätzen oder eigenen Slots kann es zu zusätzlichen Problemen kommen. Falls etwas nicht funktioniert, prüft bitte selbst, ob ein anderer Mod dafür verantwortlich ist.

## 📖 Was ist dieses Projekt?

**Escape From Duckov Coop Mod** ist eine Koop-Modifikation für das Spiel **Escape From Duckov (逃离鸭科夫)**. Die Mod synchronisiert alle wichtigen Spielinhalte – Spieler, KI-Gegner, Kämpfe, Interaktionen mit der Spielwelt und Beute – damit ihr das eigentliche Einzelspieler-Erlebnis jetzt gemeinsam mit Freunden spielen könnt.

| Punkt | Info |
| --- | --- |
| Veröffentlichte Version | **1.4.8.1** |
| Interne Version | **1.4.8.1** |
| Status | **Stabile Version** |
| Download über | [GitHub Release](https://github.com/Mr-sans-and-InitLoader-s-team/Escape-From-Duckov-Coop-Mod-Preview/releases/tag/v1.4.8.1) |
| Steam Workshop ID | `3591341282` |
| Multiplayer | Lokales Netzwerk (LAN) / Online |
| Build-Ziel | .NET Standard 2.1 |

## ✨ Funktionen im Überblick

| Modul | Was unterstützt wird |
| --- | --- |
| 👥 Spieler-Sync | Position, Aktionen, Aussehen, Ausrüstung, Leben und Spielernamen |
| 🤖 KI-Sync | Gegner spawnen, sich bewegen, Schaden nehmen, sterben und ihre Lebensbalken |
| ⚔️ Kampf-Sync | Schusswaffen, Nahkampf, Wurfwaffen, Schaden und Statuseffekte |
| 📦 Beute-Sync | fallen gelassene Items, Beutekisten, Aufheben und Behälter in der Welt |
| 🗺️ Welt-Sync | Türen, zerstörbare Objekte, kostenpflichtige Interaktionen, Lotterie-Geräte und Challenge-Trigger |
| 🚙 Fahrzeuge | Fahrzeugstatus, Mitfahren, Kontrolle über das Fahrzeug und Tanken |
| 🎮 Online-Ablauf | Versionsprüfung der Räume, Abstimmung für Kartenwechsel, Wiederverbinden und Zuschauen nach dem Tod |
| 🖥️ Online-Menü | Raumverwaltung, Sync-Einstellungen, Statusanzeige und angepasstes Design |

## 🚀 Schnellstart (für normale Spieler)

Ihr müsst **keinen** Quellcode herunterladen und **nichts** selbst kompilieren:

1. Ladet das komplette Paket über den GitHub-Link oben herunter und entpackt es in das Mod-Verzeichnis für den Online-Modus – **oder** abonniert die Mod direkt im [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3591341282). Wichtig: Vor dem Spielen sicherstellen, dass wirklich alle die **gleiche Version** haben.
2. Startet das Spiel und aktiviert die Mod in der Mod-Verwaltung.
3. Stellt sicher, dass alle Spieler, die miteinander spielen wollen, **dieselbe Version** verwenden.
4. **Eigenes Koop-Spiel (getrennte Spielstände):** Host und Gäste müssen zuerst ihren jeweils eigenen Spielstand laden – also das Tutorial abgeschlossen und einmal den Bunker betreten haben – bevor sie einen Raum erstellen oder beitreten. Eine Verbindung direkt im Hauptmenü funktioniert hier **nicht**. Beim **gemeinsamen Koop-Modus** bleibt der Hauptmenü-Einstieg erhalten.
5. Ein Spieler erstellt den Online-Raum, die anderen treten bei – und schon kann es losgehen.

Wer selbst mitentwickeln oder die Mod bauen möchte, liest weiter bei der Kompilierungs-Anleitung. 👇

## 🛠️ Kompilierungs-Anleitung (für Entwickler)

### Voraussetzungen

- Visual Studio 2019 oder neuer
- Ein .NET SDK, das .NET Standard 2.1 unterstützt
- „Escape From Duckov" muss installiert sein

### 1. Spielpfad festlegen

Vor dem ersten Kompilieren müsst ihr die Umgebungsvariable `DUCKOV_GAME_DIRECTORY` auf euren Spiel-Installationsordner setzen.

#### Automatisch (empfohlen)

1. Doppelklick auf die Datei `SetEnvVars_Permanent.bat` im Projekt-Hauptordner.
2. Gebt den kompletten Pfad zum Spielfolder ein, z. B.:

   ```text
   C:\Steam\steamapps\common\Escape from Duckov
   ```

3. Das Skript speichert die Variable dauerhaft für euren Windows-Benutzer.
4. **Visual Studio bzw. die Kommandozeile komplett schließen und neu öffnen**, damit die Variable übernommen wird.

#### Manuell

In den Windows-Einstellungen unter „Umgebungsvariablen" eine neue Benutzervariable anlegen:

```text
Name: DUCKOV_GAME_DIRECTORY
Wert: Kompletter Pfad zum Spiel-Installationsordner
```

### 2. Abhängigkeiten vorbereiten

Stellt sicher, dass sich im Ordner `Shared` folgende Dateien befinden:

- `0Harmony.dll`
- `LiteNetLib.dll`

Die Spiel-Dateien selbst werden automatisch über `DUCKOV_GAME_DIRECTORY` aus dem Ordner `Duckov_Data\Managed` geladen.

### 3. Projekt bauen

1. Öffnet `EscapeFromDuckovCoopMod.sln`.
2. Wählt die Konfiguration `Release`.
3. Klickt auf „Projektmappe erstellen".

Die fertige Datei liegt danach in `EscapeFromDuckovCoopMod/bin/Release/`.

### Häufige Probleme

<details>
<summary><strong>Beim Kompilieren wird eine Spiel-DLL nicht gefunden</strong></summary>

Prüft, ob `DUCKOV_GAME_DIRECTORY` auf den **Hauptordner** des Spiels zeigt – nicht auf `Duckov_Data` oder `Managed`. Nach dem Setzen der Variable Visual Studio neu starten.

</details>

<details>
<summary><strong>Wie teste ich, ob die Umgebungsvariable gesetzt ist?</strong></summary>

In einem **neuen** Kommandozeilen-Fenster eingeben:

```bat
echo %DUCKOV_GAME_DIRECTORY%
```

</details>

<details>
<summary><strong>Spielpfad enthält Leerzeichen oder Klammern</strong></summary>

Das Skript kommt problemlos mit Leerzeichen und Klammern klar, z. B. bei `Program Files (x86)`. Einfach den vollständigen Pfad normal eintippen.

</details>

## 🤝 Mitmachen & Feedback

Fehler könnt ihr gerne über [Issues](https://github.com/Mr-sans-and-InitLoader-s-team/Escape-From-Duckov-Coop-Mod-Preview/issues) melden, Vorschläge und Ideen gehören in die [Discussions](https://github.com/Mr-sans-and-InitLoader-s-team/Escape-From-Duckov-Coop-Mod-Preview/discussions).

Hilfreich für eine schnelle Lösung ist, wenn ihr beim Melden Folgendes angebt:

- Mod-Version und Spiel-Version
- Ob ihr Host oder Gast wart
- Schritte, wie man das Problem nachstellen kann
- Log-Dateien, Screenshots oder Videos

Die speziellen Multiplayer-Logs liegen im Spielstand-Ordner unter `CoopLogs`. Unter Windows standardmäßig hier: `%USERPROFILE%\AppData\LocalLow\TeamSoda\Duckov\CoopLogs`. `latest.log` enthält die aktuelle Sitzung, `previous.log` die vorherige. Beim jedem Spielstart werden die beiden Dateien überschrieben – mehr als diese zwei gibt es nicht.

## 💡 Danksagung

Ein großes Dankeschön an alle Entwickler und Tester, die dieses Projekt möglich gemacht haben:

- **Neko17** — Hauptentwicklung
- **Prototype-alpha** — Funktionen & Optimierung
- **Alle, die beim Debuggen und beim Online-Testing mitgeholfen haben**

Diese Open-Source-Projekte werden verwendet:

- [HarmonyLib](https://github.com/pardeike/Harmony) — Framework zur Laufzeit-Codeänderung
- [LiteNetLib](https://github.com/RevenantX/LiteNetLib) — UDP-Netzwerkbibliothek

## 📄 Lizenz

Dieses Projekt wird unter einer **modifizierten Version der AGPL-3.0** veröffentlicht. Bevor ihr das Projekt nutzt oder etwas darauf aufbaut, lest bitte die vollständige Lizenz:

- [LICENSE.txt](LICENSE.txt) — vollständiger Lizenztext
- [LICENSE_RESTRICTIONS.txt](LICENSE_RESTRICTIONS.txt) — zusätzliche Einschränkungen

Die wichtigsten Regeln:

- ❌ Keine kommerzielle Nutzung
- ❌ Keine geschlossene Verwendung auf privaten Servern
- ✅ Die ursprünglichen Autoren müssen genannt werden

---

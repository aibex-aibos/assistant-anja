# Praxis — Oberflächen

Quellen: Spec v0.7.0 (bis v0.6.6 mit „aios“), 03 *Oberflächen*, *`/gui`*; Spec v0.8.0, 06 *Mods*. AA-AIbex-AIOS, V0.3, Memo 60 und A10; V0.4, Memos 29, 31, 66 (B4), 67. Pakete `assistant-gaertner`, `app-taschenrechner` 0.5.1.

| # | Regel | Beispiel |
|---|---|---|
| O1 | Eine Oberfläche ist eine **Abkürzung** zu Prompts und Skills, kein eigenes Programm; alles läuft über Claude und die Rückfragen von AIBOS | — |
| O2 | Sie ist ein eigener Skill `<name>-gui` mit `SKILL.md`, `version`, `gui.yaml` und optionalen HTML-Teilen | `gaertner-gui` |
| O3 | Ein Assistent hat **eine** Oberfläche (`gui:`, aufgerufen mit `/gui`); eine App ebenso (`contents.gui`, aufgerufen über ihren Skill oder die Kachel *Apps* von `/aibos-gui`, nicht über `/gui`) | `/taschenrechner-gui` |
| O4 | 1 bis 12 Kacheln, je mit genau einem von `prompt`, `skill`, `html` | — |
| O5 | Kacheln senden nie einen Text mit `/` am Anfang (die Desktop-App verwirft ihn), sondern „Run the skill /<skill>. …" | Taschenrechner, Kachel *Funktionstasten anzeigen* |
| O6 | Ein HTML-Teil ist ein Fragment ohne `<html>`, `<head>`, `<body>`, mit eingebettetem CSS und JavaScript, ohne Inline-Handler (`onclick`), Skripte auf oberster Ebene, ohne Netz | `rechner.html` |
| O7 | **Jede Aktion braucht einen Ausweg im Chat**, weil `sendPrompt` nicht in jeder Session ankommt: Die Oberfläche zeigt den Satz, den der User tippen kann, und der Skill versteht ihn | „Gespeichert wird im Chat. Kommt dort keine Nachricht an, schreib: Speichere die Funktionstaste A …" |
| O8 | Was erst Claude erledigt, darf in der Oberfläche **nicht erledigt aussehen** | „Belegt: A …" sah gespeichert aus (B4) |
| O9 | In der CLI erscheint dieselbe Beschreibung als Menü; Kacheln mit `html` fehlen dort | — |
| O10 | `/gui` ist ein Alias: im A/W als Hülle an der Vault-Root und in jedem Projekt registriert; er zeigt die Oberfläche des Assistenten, ohne Assistenten verweist er auf `/aibos-gui` | — |
| O11 | Die **Spec einer Oberfläche legt für jede Liste die Reihenfolge fest** (Kacheln, Einträge, Optionen), sonst ordnet das Modell bei jedem Aufruf anders | „Kacheln in dieser Reihenfolge: Neu, Liste, Hilfe“ |
| O12 | **Design vor dem ersten Kandidaten:** Bei einem Paket mit Oberfläche gibt der Auftraggeber das Design am Prototyp im Browser frei, bevor `-rc1` entsteht; festgehalten als Memo mit Bildschirmfoto | Prototyp als HTML-Datei im Konzeptprojekt, Freigabe-Memo mit Bild |
| O13 | **Schwebende Teile einer Mod** (Karten, Menüs) siehst du vor dem Kandidaten in der Desktop-App an, am Rand des Fensters und mit langem Text; dafür genügt eine Ansichtskopie, kein Kandidat | Karte am rechten Rand mit einem Titel über zwei Zeilen |

## Zu beachten

- Eine Oberfläche ist optional; sie lohnt sich, wenn Anwender ohne Befehlskenntnis wiederkehrende Aufgaben haben.
- In **zwei** Sessions testen: in der eigenen und in einer frischen, weil `sendPrompt` sich je Session unterschiedlich verhielt (V0.4, Memo 66).

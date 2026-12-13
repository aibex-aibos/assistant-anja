# STATUS — assistant-anja 0.10.0

Umsetzungsplan: Memo 321 im Konzeptprojekt MAA-Anja-AIBOS-Expert, freigegeben am 2026-12-12 (Memo 322).

| # | Schritt | Stand | Ergebnis |
|---|---|---|---|
| 1 | Rollentext (Spec 02) | ☑ | `ASSISTANT.md` 0.10.0: *Deine Verbesserung* mit `ticket` (Absetzen, Probebetrieb `/ticket try`, Coach mit `/ticket collect` und `anja-adopt`), ohne `improve` und Sammelregel; Fragen einer Gruppe einzeln bis zum Memo (Wunsch 293) |
| 2 | Workflow (Spec 03) | ☑ | `workflow.md`: KRG 0.4; 1.4 Fragen einzeln bis zum Memo; 2.1 Testprojekt im Test-Vault, interaktiv nach der Installation, drei bzw. zwei Läufe, *Skript vor Prosa*, *Fester Satz*, Ausgangslage ausgeführt; 3.2 Oberfläche, Kernel, Nachtrag; 4.1 Bestandslauf mit Kandidaten zuerst, Auswahlwerkzeug headless; 4.2 je Runde ein Kandidat; 4.3 Teilläufe; 5.1 Probe gegen den Hub, `erledigt`, Test-Vault abmelden; 6.2 Schublade und Aufgreifen je Typ |
| 3 | Leitfaden und Inhalt (Spec 01, 02) | ☑ | `leitfaden.md`: Spec v0.8; Begriffe Ticket mit vier Typen, Schublade, Absetzen, Probebetrieb, Sammeln, Aufgreifen; Manifest `">=0.8,<1.0"`; `inhalt.md` ohne `rule-collect.md`, Vorlage mit `skill-ticket` |
| 4 | Praxis (Spec 02) | ☑ | `rule-collect.md` entfernt; M2 bzw. W12, B3 `">=0.8,<1.0"`; T5, T8, neu T11 (ein Kandidat je Runde); Selbstverbesserung mit `skill-ticket` und Regel in eigenen Worten; O11–O13; R11 *Skript vor Prosa*, R12 *Fester Satz*; Probe: Namen, Test-Vault per Skript, trockene Prüfung mit Aufräumen; V3a; E9 korrigiert, E16–E20; *Nachträge* im Entwicklungsprozess |
| 5 | Private Skills (Spec 04) | ☑ | `anja-anlegen` 0.8.0 und `anja-pruefen` 0.9.0 mit M2 `">=0.8,<1.0"`; `anja-veroeffentlichen` 0.7.0 mit Begleitpaketen aus dem Hub und Schritt 9 `erledigt`; `anja-adopt` 0.3.0 neu: Schublade mit fester Folge, Reihenfolge und Optionen je Typ, feste Sätze |
| 6 | Manifest und README (Spec 01) | ☑ | `version: 0.10.0`, `requires.aibos: ">=0.8,<1.0"`, `depends` mit `skill-ticket ~=0.2.0` und `knowledge-guided-dialog ~=0.4.0`, ohne `skill-improve`; README mit AIBOS 0.8, Upgrade von 0.9.x, *Verbesserungsvorschlag* mit `/ticket` |
| 7 | Prüfen | ☑ | `anja-pruefen` ohne Befund: Manifest, `contents`, Versionen (Rolle 0.10.0, private Skills eigene), Verweise auf `@@Praxis/` auflösbar, `depends` im Hub (`skill-ticket` 0.2.0, `knowledge-guided-dialog` 0.4.0, `skill-cleanup` 0.2.1), keine Kennungen des Konzeptprojekts im Wissen |
| 8 | Kandidat `v0.10.0-rc1` | ☑ | eigener Commit mit `version: 0.10.0-rc1`, annotierter Tag lokal; `skill-ticket` 0.2.0 und `knowledge-guided-dialog` 0.4.0 im Hub |
| 9 | Kandidat `v0.10.0-rc2` (4.2) | ☑ | B87: fester Satz zum Commit nach dem Sammeln (`261e79a`); B85, B86, B88 ohne Änderung am Paket |
| 10 | Kandidat `v0.10.0-rc3` (4.2) | ☑ | `requires.aibos: ">=0.9,<1.0"`, `knowledge-guided-dialog ~=0.5.0`; README und Leitfaden auf AIBOS 0.9 mit Dialog-Stil; M2 mit 0.9; B89 Plan vor der ersten Antwort, B90 Schluss nach dem festen Satz und Testprojekt-Regel, B91 Reihenfolge beim Sammeln (`38d8843`) |
| 11 | Kandidat `v0.10.0-rc4` (4.2) | ☑ | B92 Plan mit `**Phase:** 1.1 Einstieg`, B93 fester Satz als ganze Antwort (`anja-adopt` 0.3.1), B94 Sammeln und Aufgreifen ohne Workflow-Frage, B95 Workflow ohne KRG-Version (`a06a3b4`) |
| 12 | Kandidat `v0.10.0-rc5` (4.2) | ☑ | B96 Workflow-Frage nach eben angelegtem Plan (`3fd35a0`) |
| 13 | Kandidat `v0.10.0-rc6` (4.2) | ☑ | B97 Plan nur bei neuem Vorhaben, nicht beim Probebetrieb, Sammeln, Aufgreifen (`caf76cd`) |
| 14 | Kandidat `v0.10.0-rc7` (4.3) | ☑ | B98 README und Praxis auf KRG 0.5 (`c2cb2e9`) |
| 15 | Kandidat `v0.10.0-rc8` (4.2) | ☑ | B99 Leitfaden mit der Schublade `<workspace>-<projektordner>/` von `skill-ticket` 0.2.1, `skill-ticket ~=0.2.1` |

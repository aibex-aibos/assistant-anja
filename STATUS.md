# STATUS — assistant-anja 0.11.0 (Beta)

Rapid Prototyping, Lauf `rp-2026-12-18-01` (Konzeptprojekt MAA, `@Plan/Plan.md`; Specs 01–05 freigegeben, Memo 356; Plan Memo 357). Je Kandidat sind die Teilziele bis zu seiner Iteration ☑ (TK4). Je Teilziel eine Iteration und ein Kandidat; jede Freigabe ergänzt Spec 06 *Abnahme 0.11.0* um mindestens einen Schritt und setzt `adopted` in den Kopien der umgesetzten Tickets.

| # | Teilziel | Dateien | Tickets | Prüfung | Kandidat | Stand | Ergebnis |
|---|---|---|---|---|---|---|---|
| T1 | Fehler: Ort des Konzeptprojekts ohne Vorgabe | Leitfaden *Vorgaben*; `anja-anlegen` 0.9.0 | TK8 | Kurzprobe `ls -d` im Vault; Abnahme A1 | `v0.11.0-rc1` | ☑ | Leitfaden *Ort des Konzeptprojekts*; `anja-anlegen` Schritt 3 (Memo 355) |
| T1a | Logo (Spezialwunsch von iHux, vorgezogen) | `logo/logo.png`; Praxis `manifest-und-versionen.md` (*Logo*, *Dateien im Paket-Repo*); `anja-pruefen` 0.10.0 (Block *Logo*); `anja-anlegen` Schritt 4a; Inhaltsverzeichnis | — | `sips -g pixelWidth -g pixelHeight -g hasAlpha -g format logo/logo.png`: 256 × 256, PNG, Alpha | `v0.11.0-rc2` | ☑ | Logo aus `@Logo/Anja-Logo.jpg`, quadratisch auf transparenter Fläche; Tickets an `aibos` und `app-aibex-studio` |
| T2 | Rapid Prototyping | `manifest.yaml` (`depends: workflow-rapid-prototyping: "~=0.2.0"`); Workflow: Abschnitt *Rapid Prototyping*, Kurzinformation; Rollentext *Dein Workflow*; README (*Wie Anja arbeitet*, *Beta*) | TK1, TK2, TK3, TK6 | `AIBOS_PRERELEASE=1 aibos --fetch … --from … --plan` in einem Wegwerf-Projekt; Kurzprobe headless: „Rapid Prototyping“ startet den Lauf ohne Workflow-Frage | `v0.11.0-rc3` | ☐ | |
| T3 | Test und Abnahme | Workflow 2.1, 3.1, 3.2, 4.1, 4.3; Praxis `testvorlagen.md`, `probe-vor-veroeffentlichung.md` | TK4, TK5, TK9–TK17, V34 | Lesen gegen Spec 03 und Spec 02 *Ab 0.11.0*; `grep` je Ticket | `v0.11.0-rc4` | ☐ | |
| T4 | Pakete, Formate, Veröffentlichen | Praxis `manifest-und-versionen.md`, `rueckfragen.md`, `abhaengigkeiten.md`, `veroeffentlichen.md`, `entwicklungsprozess.md`, Abschnitt *Apps mit eingebautem Chat*; `anja-pruefen` 0.10.0 | TK18, TK19, TK20, TK22, TK23, V33 | `anja-pruefen` mit den neuen Blöcken gegen ein Testpaket mit `on:` und `~/.aibos/bin/aibos` | `v0.11.0-rc5` | ☐ | |
| T5 | Assistenten und Skills | Rollentext (*Personalität*, *Grenzen*); Praxis `inhalt-eines-assistenten.md`; `anja-anlegen` Schritt 5; Vorlage *Selbstverbesserung*; Inhaltsverzeichnis | TK7, TK21, TK24, TK25, TK26, TK27, TK28, V32 | `anja-pruefen` über das ganze Paket ohne Befund; Kurzprobe headless: Zwischenmeldung mit Prefix | `v0.11.0-rc6` | ☐ | |

Danach: Stopp und Abschluss des Laufs mit der Beta des letzten freigegebenen Kandidaten; die Endversion 0.11.0 nach der Abnahme (Spec 06).

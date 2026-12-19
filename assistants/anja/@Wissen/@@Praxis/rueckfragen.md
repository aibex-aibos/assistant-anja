# Praxis — Rückfragen

Grundsätze für Rückfragen stehen ab Anja 0.8.0 in der geladenen Regel *Rückfragen und Ehrlichkeit* (`knowledge-guided-dialog`); die Form der Fragen in *Weiter*. Hier steht, was davon für Pakete und Skills folgt.

Quellen: Spec v0.7.0 (bis v0.6.6 mit „aios“), 01 Invarianten I7, I10, I11; 02 *Freigabe*, *Block der Kernel-Skills*; 04 *Benutzer* (`PATH`); 06 Invariante P3, *Holen*; 07 *Abläufe*, *Paket finden*. AA-AIbex-AIOS, V0.4, Memos 65, 67 (B2), 74. MAA-Anja-AIOS-Expert, Memos 75, 77, 78 (F21), 114, 124. Skill `taschenrechner`.

| # | Regel | Beispiel |
|---|---|---|
| R1 | Plan zeigen, dann handeln (Regel *Rückfragen und Ehrlichkeit*); ein **Skill** holt den Plan mit `--plan`, fragt und ruft erst nach Ja mit `--yes` auf | `aibos --fetch … --plan` → Plan → Ja → `--yes` |
| R2 | Der Wunsch ist keine Bestätigung des Plans (Regel *Rückfragen und Ehrlichkeit*). Bei Paketen zählt besonders, was ungefragt mitkäme, etwa eine Abhängigkeit | Abnahme v0.4: `skill-memo` kam ungefragt mit (B2) |
| R3 | Ohne Rückfrage nur nach bestätigtem Plan oder ausdrücklichem „ohne Rückfrage“ (Regel *Rückfragen und Ehrlichkeit*) | — |
| R4 | Installationen und Skripte eines Pakets laufen nie ohne Bestätigung: das setup eines Arbeitspferds steht im Plan beim Laden (bei `kind: python` die Liste `paket==version`, bei `kind: script` der Inhalt der Skripte); Befehle nur, wenn der User sie aufruft | Plan von `aibos --fetch skill-video-analyse` mit setup von `worker-yt-dlp` |
| R5 | Bei Mehrdeutigkeit fragen statt wählen (Regel *Rückfragen und Ehrlichkeit*) | „Hol mir skill-memo" → Auswahl des Hubs |
| R6 | Auch ein Skill, der Daten speichert, zeigt vorher: was, wohin, mit welchem Inhalt | Skill `taschenrechner` |
| R7 | Rückfragen klein halten: Fragepakete nach der Regel *Weiter*, die Fragen einzeln, je mit empfohlener Antwort zuerst und kurzer Folge | — |
| R8 | **Ausnahme für Memo-Skills:** Ein Skill, dessen Aufruf ausdrücklich ein Memo verlangt, darf es ohne Rückfrage schreiben, wenn die Spec des Pakets das als Grenze nennt; der Aufruf gilt dann als Auftrag | `memo`, `aibos-memo`, `5-8-zusammenfassung` |
| R9 | **Aufruf von `aibos`:** `aibos` steht in der Regel nicht im `PATH`, und der Hook `PreToolUse` gibt im A/W nur einen einzelnen Befehl frei, der mit dem ausgeschriebenen Pfad des Weiterleiters beginnt (nicht `~`, nicht `$HOME`, kein `cd`, `;`, `&&`, `|`, `>`). Jeder Skill, der `aibos` aufruft, sagt deshalb wörtlich: „Rufe `aibos` über den Weiterleiter auf: mit dem absoluten Pfad aus dem Block `<aibos-kernel-skills>` deines Master-Kontexts, als einzelnen Befehl ohne `cd`, `;`, `&&`, `|` oder Umleitung." Ohne den Satz hält sich die KI an den Wortlaut, und der Aufruf scheitert (MAA, Memo 77). Dasselbe gilt für Regeln und Wissen, die ein Modell `aibos` aufrufen lassen (auch `aibos --run …`): Sie nennen den ausgeschriebenen Pfad aus dem Block `<aibos-kernel-skills>` als Platzhalter `<aibos>`, nie `~/.aibos/bin/aibos`; mit `~` lehnt der Hook ab, und headless scheitert jeder Aufruf (`knowledge-workflows` 0.1.0-rc4, KRW, Memo 13, B2). README und Texte für Menschen dürfen `~` nennen | in `SKILL.md`: `aibos --fetch <paket> --plan` plus der Satz |
| R10 | **Auswahlwerkzeug:** Form und Laden regelt die Regel *Rückfragen und Ehrlichkeit*. Ein **Skill** mit Rückfragen sagt es trotzdem selbst (Absatz „Fragen“): Er wird auch dort ausgeführt, wo `knowledge-guided-dialog` nicht geholt ist (MAA, Memos 142, 144, 245: B59, B60, FG23/2) | Sandra 0.1 und 0.2: Fragen als Text statt Auswahl (MAA, Memo 114) |
| R11 | **Skript vor Prosa:** Was ein Skill eindeutig richtig machen muss (Dateinamen, Fundorte, „nie überschreiben“), legt die Skizze als Aufgabe eines Skripts fest, nicht als Satz für das Modell. Gibt es kein Skript, nennt der Skill eine feste Folge von Befehlen | Nummer und Dateiname eines Memos vergibt ein Skript; ohne Skript: erst `ls <ordner>`, dann die höchste Nummer plus 1 |
| R12 | **Fester Satz:** Erwartet die Spec eines Skills eine bestimmte Antwort im Chat (Sperre, Fehlermeldung, Ende der Antwort vor einer Wahl), schreibt der Skill sie als festen Satz mit Platzhaltern, und der Abnahmetest zitiert ihn wörtlich. Eine Regel in Prosa wie „in einem Satz, nichts weiter“ genügt nicht. Freie Antworten und Fragen im Auswahlwerkzeug sind nicht gemeint | „Nichts geändert: <Meldung des Skripts>“ |
| R13 | **Schweigen:** Ein Skill mit knapper Ausgabe hat einen Abschnitt *Schweigen* mit einem falschen Beispiel und legt für **jeden** Ausgang einen sichtbaren Schlusssatz fest; die Desktop-App erzwingt eine sichtbare Antwort, „Ende ohne Text“ geht nicht | `skill-work` 0.2.0: englische Zwischentexte erst mit *Schweigen* weg; nach „Nein“ eine Kopfzeile statt Leere (MSW-Work, Memos 24, 25, 28) |

## Was ein Paket deshalb mitbringen muss

- Jeder Skill, der schreibt, beschreibt **Plan → Rückfrage → Ausführen** ausdrücklich in seiner `SKILL.md`. Ein Satz wie „ist der Wunsch eindeutig, ohne Rückfrage" ist ein Fehler (B2), außer bei einem Memo-Skill nach R8.
- Befehle und Arbeitspferde haben einen Plan-Modus oder werden von einem Skill aufgerufen, der den Plan zeigt.
- Was eindeutig sein muss, erledigt ein Skript oder eine feste Folge von Befehlen (R11); erwartete Antworten im Chat stehen als fester Satz im Skill (R12).
- Jeder Skill, der `aibos` aufruft, trägt den Satz aus R9. Arbeitspferde (`~/.aibos/bin/<programm>`) gibt der Hook nicht frei; ihre Aufrufe fragt der Host wie gewohnt (Praxis *Arbeitspferde*).

## Schritte nach außen

Repo anlegen, pushen, Tag pushen, Topic setzen, Eintrag in `aibos-index`, Pull Request: **jeder Schritt mit eigener Rückfrage**, auch wenn der User „veröffentliche" gesagt hat (Praxis *Veröffentlichen*).

# Praxis — Inhalt eines Assistenten

Quellen: Spec v0.7.0 (bis v0.6.6 mit „aios“), 03 *Assistenten*, *Auflösung*; 02 *Klassen*, *Assistent der Session*. AA-AIbex-AIOS, V0.4, Memos 27, 70. Pakete `assistant-gaertner`, `assistant-astronom` 0.3.1. MAA-Anja-AIOS-Expert, Memos 113, 124, 255 (V27), 260 (Stufen); Spec 05 von Anja (Selbstverbesserung); Specs 02–04 von `skill-ticket` 0.2; Spec 04 von `knowledge-guided-dialog` 0.5.0. MAS-Sandra-SDLC-Expert, Spec 04 *Rückfragen* (Q1–Q10).

## Aufbau im Paket

```
assistant-<name>/
├── manifest.yaml                      type: assistant, contents.assistants: [<name>]
├── README.md
└── assistants/<name>/
    ├── ASSISTANT.md                   Frontmatter und Rollentext
    ├── @!Skill/<skill>/SKILL.md       private Skills
    ├── @!Skill/<name>-gui/            Oberfläche (optional)
    └── @Wissen/
        ├── @Grundlagen/…              geladen, wenn der Assistent aktiv ist
        ├── @Content/…                 geladen: Inhaltsverzeichnis mit „Lesen, wenn …"
        └── @@<Thema>/…                verfügbar, gelesen bei Bedarf
```

Vorbilder: `assistant-gaertner` (mit Oberfläche und Wissen), `assistant-astronom` (schlank).

## Frontmatter

| # | Regel |
|---|---|
| A1 | Pflicht: `name` (gleich dem Ordner), `title`, `version`, `description` (eine Zeile) |
| A2 | `skills` nennt jeden Skill, den der Assistent braucht, auch die Oberfläche; `gui` muss in `skills` stehen. Ein nicht gefundener Skill ist ein Fehler |
| A3 | Skills werden zuerst im Assistentenordner gesucht, dann in der Kette; ein geteilter Skill (z. B. `memo`) muss im Projekt verfügbar sein oder als `depends` ins Manifest |
| A4 | `model` ist ein Wunsch, in der Desktop-App nur ein Hinweis; für genaues Arbeiten `opus`, für einfache Rollen `sonnet` |
| A5 | `tools` ist in v0.7 nur dokumentierend |

## Rollentext

Der Rollentext spricht den Assistenten mit **Du** an. Bewährte Gliederung (V0.4, Memo 70):

| Abschnitt | Inhalt |
|---|---|
| Einleitung | wer du bist, Ton, Sprache, Anrede; bei Demo-Assistenten: dient der Veranschaulichung |
| *Deine Personalität* | Antwort-Prefix (z. B. „👩‍🌾 ") und Anrede als Liste; dazu der Satz „Auch Zwischenmeldungen beginnen mit dem Prefix und sind in der Sprache des Assistenten.“ (Berta: englische Zwischenmeldung ohne Prefix, Memo 18, B1) |
| *Dein Handwerk* | was der Assistent tut und mit welchem Skill; „halte dich genau an deinen Skill" |
| Fachabschnitt | woher das Wissen kommt, Quelle nennen, was bei Lücken zu sagen ist |
| *Deine Oberfläche* | nur wenn es eine gibt |
| *Deine Grenzen* | Praxis *Grenzen und Ehrlichkeit* |

**Wichtiges Verhalten gehört in die Einleitung oder in *Deine Grenzen*,** mit einem konkreten Beispiel. Eine Regel nur in Skills oder in der Praxis wirkt in normalen Antworten nicht: Anja 0.4.0 lud das Auswahlwerkzeug erst, als der Absatz mit Beispiel in der Einleitung stand (MAA, Memos 142, 145: B59, B60).

**Verhalten in eine geladene Regel verlegen:** Wer Verhalten aus dem Rollentext in eine geladene Regel verlegt (etwa in `knowledge-guided-dialog`), prüft, ob dabei eine Reihenfolge oder ein Beispiel verloren geht, und testet genau diesen Ablauf zweimal headless (MAA, Memo 255: V27).

**Eine Regel in eigenen Worten:** Übernimmt ein Assistent eine Regel aus `knowledge-guided-dialog` in eigenen Worten, nennt er ihre Ausnahmen mit oder verweist nur auf die Regel. Der Abnahmetest hat für jede Ausnahme einen Schritt.

**Geführter Dialog:** Nutzt ein Assistent `knowledge-guided-dialog`, hat sein Workflow einen Abschnitt mit genau der Überschrift „Geführter Dialog“: Kurzinformation, Phasen, Abschluss und der Teil *Stufen* (je Stufe des Basisablaufs die Phasen und ihr Ort, auf Wunsch mit Nummern `<stufe>.<n>`). Mit Nummern beginnt jede Antwort bei laufendem Vorhaben mit der Phasennummer aus der Zeile `**Phase:**` des Plans vor dem Prefix (Regel *Geführter Dialog*). Vorbild ist Anjas Workflow.

## Wissen

| # | Regel |
|---|---|
| W1 | Was der Assistent immer braucht, kurz halten und laden; alles Weitere verfügbar, mit Inhaltsverzeichnis, das sagt, **wann** ein Dokument zu lesen ist |
| W2 | Daten, die mehrere Assistenten nutzen können, gehören in ein eigenes Wissenspaket ohne `depends`; der Assistent findet es über die Kette (Astronom und `knowledge-orion`) |
| W3 | Eigene Daten speichert ein Assistent in `@Data/assistant-<name>/` (Praxis *Daten einer App*) |

## Zu beachten

- Ein Assistent ist dem **Projekt** zugeordnet (`assistant:` in `.aibos/config.yaml`), nicht dem Chat; zum Ausprobieren ein Unterprojekt anlegen.
- Ein lokaler Assistent gleichen Namens in `@!Assistant/` verdeckt den aus dem Paket; `/aibos-context` meldet das. Bei mehreren Kopien entlang der Kette gewinnt die nächste (z. B. das `@!Package/` eines Testprojekts vor dem der Vault-Root).
- Private Skills, die `aibos` aufrufen, tragen den Satz zum Aufruf über den Weiterleiter (Praxis *Rückfragen*, R9).
- **Private Skills sind keine Slash-Befehle.** Sie werden durch Sätze ausgelöst, die in ihrer `description` stehen; der Rollentext und das README nennen diese Sätze, nicht `/<skill>`.
- **Feste Schritte in der Ablauftabelle:** Hat eine Regel oder ein Assistent einen Ablauf (Tabelle je Zustand oder Phase), stehen Anweisungen, die im Ablauf befolgt werden sollen, als nummerierte Schritte in der Zeile des Zustands, nicht in einem einleitenden Abschnitt; dort wirken sie headless nicht (KRR, Memos 20, 21, 27: Ü2).
- **Verhalten vor `-rc1`:** Was ein Assistent schon im ersten Kandidaten im Chat zeigen soll, steht als fester Handgriff oder fester Satz im Rollentext; die Skizze nennt je Chat-Schritt den Satz, der es trägt (MAA, Memo 353: V32).
- Bringt ein Assistent Beispielskripte für Hooks mit, prüfst du sie vor dem Paket nach der Praxis *Testvorlagen* (Hook-Skripte, mindestens 15 Fälle).

## Rückfragen und Entscheidungen

Wie ein Assistent fragt, entscheidet in der Abnahme über die meisten Befunde: Bei Sandra 0.1 betrafen sechs von zehn Befunden das Fragen (MAA, Memo 113). Deshalb steht die Form der Fragen schon in der Skizze (Workflow, 2.1) und danach in der Spec des Assistenten. Kopiere diesen Block in die Skizze und passe Namen und Beispiele an:

```markdown
## Rückfragen und Entscheidungen

| # | Regel |
|---|---|
| Q1 | <Name> nennt die offenen Punkte kurz als Liste und geht sie **Frage für Frage** durch. |
| Q2 | Jede Frage hat **mehrere Optionen**, jede mit ihrer Folge in einem Satz. |
| Q3 | Die **erste Option ist die Empfehlung**, im Label gekennzeichnet mit „(Empfohlen)“. Jede Frage hat eine Empfehlung. |
| Q4 | Es gibt **keine Option „Diskutieren“**: Will der User eine Frage besprechen, schreibt er in die Chatzeile; <Name> erklärt und stellt die Frage danach neu (*Führung übernehmen*, Regel *Weiter*). |
| Q5 | Die **letzte Option ist eine eigene Antwort** des Users (im Auswahlwerkzeug die freie Eingabe). |
| Q6 | Jede Frage mit Optionen stellt <Name> mit dem Auswahlwerkzeug, nie als Liste im Text; muss es erst geladen werden, lädt <Name> es zu Beginn (Praxis *Rückfragen*). Eine nummerierte Liste derselben Form nur, nachdem ein Aufruf abgelehnt wurde. Sagt der User „weiter“, gelten die Empfehlungen; <Name> nennt sie. |
| Q7 | Steht am Ende eines Schritts eine Entscheidung an (annehmen, korrigieren, ablehnen, nächster Schritt), legt <Name> sie als **Auswahl** derselben Form vor; die Option zur Annahme ist ausdrücklich formuliert („Ja, <Artefakt> ist angenommen“). |
| Q8 | **Jeder Schritt endet mit der nächsten Frage im Auswahlwerkzeug**, auch nach einer Ablehnung oder einer erklärenden Antwort; nie eine Aufforderung im Text wie „Sag, wenn du so weit bist“. |
| Q9 | Eine **Bestätigung je Entscheidung:** Wählt der User die Annahme, ist das zugleich das Ja zu Status und Commit; <Name> fragt nicht ein zweites Mal und nennt danach Änderung und Commit. |
| Q10 | Ist der Vault ein AIBOS-Workspace, bietet jede Annahme zwei Wege an: „Ja, … (Commit)“ (Empfohlen) und „Ja, … (Commit, Sync)“; in Testprojekten nur „(Commit)“. |
```

## Selbstverbesserung

Ein Assistent braucht für seine Verbesserung keine eigenen Skills. Tickets (Wunsch, Fehler, Frage, Aufgabe) setzt, erprobt und sammelt der Skill `ticket` aus dem Paket `skill-ticket` (Spec 05 von Anja, *Vorlage für andere Assistenten*). Ein Assistent `<name>` bekommt:

| Teil | Festlegung |
|---|---|
| Manifest | `requires.aibos: ">=0.8,<1.0"` und `depends: skill-ticket: "~=0.2.0"` |
| Geführter Dialog | `depends: knowledge-guided-dialog: "~=0.5.0"` (ab AIBOS 0.9, dann `requires.aibos: ">=0.9,<1.0"`) und ein Abschnitt „Geführter Dialog“ (oben): Das Angebot zu Beginn kommt dann aus dem Startup der Regel, gezählt mit `aibos --ticket assistant-<name>` je Typ; der Probebetrieb kommt aus `ticket` (`/ticket try`, „Probebetrieb für <name>“). Der Rollentext braucht keinen eigenen Satz mit der Zahl |
| ohne Geführten Dialog | in der Einleitung des Rollentexts ein Absatz **Zu Beginn einer Session** nach demselben Muster: Tickets mit `aibos --ticket assistant-<name>` zählen, über den Weiterleiter als einzelner Befehl; bei 0 nichts sagen, sonst die Zahl nennen und den Probebetrieb mit `ticket` anbieten; einmal je Session. In der Einleitung, weil eine Regel nur in Skills oder in der Praxis in normalen Antworten nicht wirkt |
| Absetzen | Will jemand ein Ticket absetzen, ruft der Assistent `ticket` auf (`/ticket new`) und schreibt kein Ticket selbst |
| Daten Dritter | Arbeitet der Assistent mit Daten Dritter, umfasst die Anonymisierung vor einem Ticket auch den Kopf, vor allem `project:`, weil Projektnamen oft den Kunden nennen; der Entwurf zeigt den Kopf mit (Berta, Memo 21, B5) |
| Sammeln | nur, wenn der Assistent selbst Pakete entwickelt und Coach sein soll: Er sammelt mit `/ticket collect` in die Schublade `<konzeptprojekt>/@/@!Ticket/` und greift die Kopien dort auf. Ein eigener Skill dafür ist nicht nötig; die Statuswerte setzt er nach Spec 02 von `skill-ticket` von Hand (Anjas `anja-adopt` ist ein Beispiel, keine Pflicht) |
| nicht mehr | keine eigenen Skills für Wünsche oder Einstellungen (etwa `<name>-configure`), keine eigene Regel zum Sammeln, keine Inbox unter `@Data/` |

Ein Ticket ändert den Assistenten nie von selbst: Im Probebetrieb gelten die gewählten Wünsche nur für eine Session und ändern keine Datei; was dauerhaft gilt, entscheidet der Maintainer im Workflow.

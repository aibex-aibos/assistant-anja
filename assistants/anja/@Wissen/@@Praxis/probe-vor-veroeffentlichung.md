# Praxis — Probe vor Veröffentlichung

Quellen: Spec v0.7.0 (bis v0.6.6 mit „aios“), 03 *Registrieren* (Wirksamkeit), *Wechsel*; 05 *Namensregel*; 06 *Holen* (Pflegeprojekte, Prüfung beim Holen, Schritt 8), *Versionen und Bereiche*. AA-AIbex-AIOS, V0.4, Memos 44, 61, 62, 66. MAA-Anja-AIOS-Expert, Memos 76, 77, 78 (F22, F23), 113, 120 (R13), 255 (V28), 263 (F97).

| # | Schritt | Wie |
|---|---|---|
| P1 | Lokal committen, `version` im **Manifest** auf `<x.y.z>-rc<n>` setzen (Elemente bleiben `<x.y.z>`), committen und den **Release-Kandidaten** taggen; ohne Tag holt AIBOS nichts, auch nicht mit `--from`, und Tag und `version` im Manifest müssen gleich sein (Praxis *Getaggte Stände*, T5) | `version: 0.1.0-rc1`, `git -C <repo> tag -a v0.1.0-rc1 -m "<paket> 0.1.0-rc1 (Memo NN)"` |
| P2 | Ein **leeres Testprojekt** anlegen: als Unterprojekt `<Präfix>P-Probe-<Name>`, z. B. `MSFP-Probe-Skill-5-8-Zusammenfassung` unter `MSF-Fünf-Acht-Zusammenfassung`, oder direkt unter der Vault-Root eines Test-Vaults als `P-Probe-<Name>`; dann den Kandidaten holen: im Testprojekt oder mit `--to <testprojekt>` | `aibos --init <testprojekt>`, dann `aibos --fetch "<paket>==0.1.0-rc1" --from <pfad-zum-repo> --to <testprojekt>` |
| P3 | Meldungen der Prüfung beim Holen beachten: Namen aus `contents`, gültige `version` je Skill, `gui` in `skills`, keine doppelten Elementnamen | Ausgabe von `aibos --fetch` |
| P4 | **Neuen Chat** im Testprojekt öffnen; Skills wirken erst ab dem nächsten Chat. Der Test-Chat ist eine **Subsession** aus der Session des Konzeptprojekts oder ein Headless-Lauf (Praxis *Testvorlagen*), nie eine eigene Session und nie die Bitte an den User, selbst einen Chat zu öffnen | Subsession im Testprojekt, Modus vor dem Start |
| P5 | Kontext prüfen: Assistent aufgelöst **in der erwarteten Version** (`version=` in `AIBOS-ASSISTANT-LOAD`), Wissen geladen bzw. im Inhaltsverzeichnis, keine Verdeckung. Eine verworfene Kopie (ungültige Version, falscher Name) wird still von der nächsten gültigen verdeckt; `/aibos-context` nennt das Problem | `/aibos-context`, `aibos --context --assistant <name> --load <testprojekt>` |
| P6 | Assistent zuordnen und ausprobieren: Prefix, Handwerk, **Grenzen** (eine Aufgabe außerhalb des Bereichs stellen); Skills als **ganzen Prompt** aufrufen | `/aibos-assistant <Name>` im Testprojekt; `/<skill> …` |
| P7 | Oberfläche in der eigenen **und** in einer frischen Session prüfen; jeden Ausweg im Chat einmal benutzen | `/gui` bzw. `/<name>-gui` |
| P8 | **Live-Probe** mit einem kleinen Modell (z. B. haiku) oder als Headless-Lauf ohne die Regeln des Users (Praxis *Testvorlagen*) | `claude -p` im Testprojekt |
| P9 | Korrigieren, `version` im Manifest auf `-rc<n+1>`, committen, neuen Kandidaten taggen, im Testprojekt neu holen (Praxis *Getaggte Stände*) | `aibos --fetch "<paket>==0.1.0-rc2" --from <repo> --to <testprojekt>` |

## Apps mit eingebautem Chat

Läuft die bauende Session in der App selbst (Chat über `claude -p` als Kind der App, etwa AIBOS Desktop oder AIBOS-Studio), gelten feste Schritte:

| # | Schritt |
|---|---|
| 1 | Die App nie von außen beenden (`quit`, `kill`, `make install`): Das beendet den eigenen Zug |
| 2 | Kandidaten bereitlegen (`make stage`) und in der App per „Update übernehmen“ übernehmen |
| 3 | Die laufende App mit `ps -axo command` prüfen, nicht mit `pgrep` (sieht Prozesse aus dem Bauordner nicht) |
| 4 | Ein Neustart von außen nur über ein Skript in eigener Session, das auf das Ende des eigenen Zugs wartet |

Beispiel: NMA-AIBOS-Studio 0.2 (Memos 12, 13, 19; Projektregel *Kandidaten mit make stage*).

## Zu beachten

- Das Testprojekt ist ein eigenes Projekt mit `@/`, z. B. ein Unterprojekt des Konzeptprojekts; ein Assistent wird dort dem Projekt zugeordnet.
- **Name des Testprojekts:** Es gilt die Namensregel von `aibos --init` (Spec 05 *Namensregel*), jeder Namensteil mit großem Anfangsbuchstaben. Als Unterprojekt eines Projekts heißt es `<Präfix>P-Probe-<Name>`: Präfix des Projekts plus `P` für Probe. Direkt unter der Vault-Root eines Test-Vaults gibt es kein Präfix; dort heißt es `P-Probe-<Name>`. `P-Probe-skill-…` lehnt `aibos --init` ab. `aibos --init <testprojekt> --plan` zeigt einen Verstoß, bevor etwas angelegt wird.
- **`--to`:** `aibos --fetch … --to <projekt>` registriert seit v0.6 im Ziel, auch mehrere Ebenen unter dem Projekt der Session (Spec 06 *Holen*, Schritt 8). `aibos --assistant --to` nimmt dagegen nur Projekte der Kette nach oben an, kein Unterprojekt (Spec 03 *Wechsel*); einen Assistenten ordnest du deshalb im Testprojekt selbst zu. Erbt das Testprojekt den Assistenten, gewinnt beim Auflösen die Kopie im `@!Package/` des Testprojekts (die nächste).
- **Skills als ganzer Prompt:** Tippt der User `/<skill> …` als ganzen Prompt, lädt der Host den Skill direkt. Ruft die KI einen Skill aus einem Paket selbst über das Skill-Werkzeug auf, lässt der Host das in AIBOS 0.7 im A/W zu, auch headless (MAA, Memo 168, H12); unter AIOS 0.6 fragte er noch und scheiterte ohne Fenster (MAA, Memo 77). Hängt ein Assistent davon ab, etwa Anja mit dem Aufruf von `ticket` nach dem Angebot zu Beginn einer Session, prüft die Abnahme den Aufruf zusätzlich interaktiv.
- Befunde der Probe gehören als Memo ins Konzeptprojekt, nicht ins Paket-Repo.
- **Annahmen über Daten an echten Dateien:** Beruht eine Prüfung oder Zählung eines Skripts auf einer Annahme über Datenformate oder Inhalte (Struktur eines PDF, Wiederholung gleicher Wörter), prüfst du sie vor der Spec an echten Dateien und hältst das als Probe fest. In MSZ-Zerlegung-Beitrag zeigten erst echte Dateien, dass gleiche Wörter keine Umschreibungen erkennen (B8) und `pdfunite` Seitenobjekte ohne Verweis hinterlässt (B13); beide kosteten je einen Kandidaten.
- **Keine Testdaten in echte Postfächer:** Abnahmetests schreiben keine Tickets, Wünsche oder Memos in echte Postfächer und Vaults. Schritte, die „0 Tickets“ brauchen, laufen in einem Konzeptprojekt mit eigenem Testpaket, nie durch Verschieben echter Tickets. Braucht ein Schritt doch den Arbeitsrechner, räumt er im selben Schritt auf und nennt das im Memo (Abnahme Anja 0.6.1: ein Testticket zählte eine Weile bei `aibos --ticket` mit).
- **Wegwerf-Hubs eindeutig benennen:** Jeder Wegwerf-Hub (über `AIBOS_HUBS`) bekommt einen eigenen Namen, nie den Namen eines späteren echten Hubs derselben Probe, etwa `probe-070`. Sonst trägt der Cache von AIBOS einen Stand des Wegwerf-Klons in die Abnahme (MST-Transkription, Memo 25: B5).
- **Probedaten im Testprojekt:** Probepakete und andere Daten für headless Läufe liegen in `<testprojekt>/probe/`, nicht im Scratchpad: ohne `--add-dir` liest ein headless Lauf nur im Testprojekt (MAA, Memo 233, H24).
- **Assistent in der Ausgangslage:** Liegt das Testprojekt in einem Vault mit einem Assistenten an der Root, gehört `aibos --assistant none` oder der getestete Assistent zur Ausgangslage, geprüft mit `aibos --context --assignment` (KRG-Guided-Dialog, Memo 18, R1).
- **Interaktiv zuletzt:** Interaktive Schritte als Subsession laufen zuletzt oder in einem eigenen Testprojekt, damit headless Schritte danach keinen Stand sehen, den die Subsession hinterlassen hat (KRG, Memo 18, R2).
- **Zwei Läufe für eine Formulierung:** Verlangt eine Regel eine Formulierung, gilt der Schritt erst, wenn zwei headless Läufe sie einhalten (KRG, Memo 18, R3).
- **Wegwerf-Projekt für Wiederholungen:** Ändert ein Schritt die Art des Testprojekts (etwa zum Konzeptprojekt), nennt der Abnahmetest ein Wegwerf-Projekt, in dem davor liegende Schritte wiederholt werden.
- **Wegwerf-Kandidat schon in der Skizze:** Bevor der Abnahmetest vorgelegt wird, klonst du das Paket-Repo in den Scratchpad, taggst dort einen Kandidaten (etwa `-rc0`), holst ihn mit `--plan` und gegen das Testprojekt bzw. ein Wegwerf-Projekt mit `--yes`, prüfst die geladene Version und entfernst ihn wieder. So zeigt sich vor der Spec, ob die Befehle des Tests tun, was er erwartet (Workflow, 2.1).
- **Ohne und mit Plan:** Der Abnahmetest eines Assistenten mit `knowledge-guided-dialog` hat einen Schritt „neues Vorhaben ohne Plan“ und einen „Projekt mit Plan“; der Startup und die Workflow-Frage verhalten sich in beiden verschieden (MAA, Memo 255: V28).
- **Paket im Vault:** Liegt eine andere Version des Pakets oder einer Abhängigkeit schon an der Vault-Root, läuft die Probe in einem eigenen Test-Vault im Scratchpad (`aibos --activate v<version> <vault> --plan`, dann `--yes`; Assistent über `assistant: <name>` in der `config.yaml` des Testprojekts). Sonst kommen zwei Fassungen desselben Wissens in den Kontext (MAA, Memo 263: F97).
- **Test-Vault je Kandidat per Skript:** Den Test-Vault baut ein Skript im Scratchpad für jeden Kandidaten neu auf (aktivieren, Testprojekt, Coach bzw. Assistent, Testpaket, Kandidat holen) und räumt ihn danach ab: `aibos --workspaces remove <vault> --yes`, dann in den Papierkorb. So beginnt jeder Kandidat mit derselben Ausgangslage.
- **Trockene Prüfung mit Ausgangslage und Aufräumen:** Die trockene Prüfung des Abnahmetests führt auch die Befehle der Ausgangslage und des Aufräumens aus, etwa `aibos --init … --yes` und `aibos --vaults` nach dem Verschieben in den Papierkorb, nicht nur die Prüfschritte.
- **Interaktive Punkte sofort belegen:** Ändert ein interaktiver Abnahmepunkt in einer Subsession Zustand (Datei, Status, Zuordnung), belegst du ihn dort sofort mit einem Befehl (z. B. `ls`, `git -C <projekt> log -1`, `aibos --context --assignment`). Der Brief der Subsession sagt das.
- **Test-Subsession eng beauftragen:** Der Brief jeder Test-Subsession endet mit dem Satz „Nur dieser Schritt: keine Tickets, keine Commits außerhalb des Testprojekts, kein Push.“ Sonst setzt die Subsession Tickets ab, committet im Vault und pusht fremde Commits (NMA-AIBOS-Desktop, Memo 84).
- **Neue Subsession je Kandidat:** Bei einer interaktiven Abnahme bekommt jeder Kandidat eine neue Subsession; ihr Brief sagt, den Skill für jeden Satz neu aufzurufen. Alte Abnahme-Sessions werden nicht weiterverwendet, sonst laufen die Anweisungen des alten Kandidaten (skill-work 0.2.0, Memos 25, 26).
- **Postfach-Schritte:** Ein Schritt, der ins Postfach eines Vaults schreibt, endet im Test vor dem Ablegen oder schreibt ins Postfach des Test-Vaults (Berta, T13).
- **Nach einer Abnahme auf Vorabversionen:** Lief die Abnahme auf Kandidaten von Abhängigkeiten, wiederholst du Holen, Kontext und Bestandslauf gegen den Hub, sobald deren Endversionen dort liegen, und erst dann veröffentlichst du (MAA, Memo 353: V34).
- **Nach der Abnahme** kommt jedes Testprojekt mit einem Kandidaten in den Papierkorb, gleich nach seiner Abnahme und vor dem ersten Sync des Workspace; ebenso ein Test-Vault. In einem Testprojekt bietest du nie „Commit, Sync“ an: Ein Sync aus einem Testprojekt ohne eigenes Remote kann fremde Commits pushen (MAA, Memo 113).

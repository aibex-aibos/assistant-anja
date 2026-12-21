# Leitfaden für AIBOS-Pakete

Kurzfassung dessen, was bei jedem Paket gilt. Einzelheiten stehen in der Praxis (Inhaltsverzeichnis) und in der Spec.

## Spec lesen

| Spec (v0.9) | Inhalt | Lesen |
|---|---|---|
| 06 *Pakete und Workspaces* | `manifest.yaml`, Typen, Versionen und Bereiche, Hubs, Resolver, Paket laden, Ausrollen, Paketwechsel bei der Aktivierung, Distributionen, Mods, `@Data/`, Tickets, Rückfluss | vor jedem Paket |
| 07 *Arbeitspferde* | Typ `worker`, Hash-Datei, Installation je Version, Weiterleiter | bei Arbeitspferden und Skills, die ein Programm brauchen |
| 03 *Skills und Assistenten* | Frontmatter von `SKILL.md` und `ASSISTANT.md`, Ausführungsmodell, Kernel-Skills im Vault (Hüllen), Auflösung, Zuordnung, Oberflächen, `/aibos-distribution` | bei Skills, Assistenten, Oberflächen |
| 02 *Master-Kontext* | Klassen `@`, `@@`, `@!` für Wissen; Block der Kernel-Skills; *Freigabe* (was der Hook ohne Rückfrage zulässt); *Dialog-Stil* (`@/@Style/style.md`, Block `<aibos-style>`) | bei Wissen und bei jedem Skill, der `aibos` aufruft |
| 04 *Installation und Konfiguration* | CLI `aibos`, `config.yaml`, Installationen unter `~/.aibos/`, Weiterleiter, Umgebungsvariablen | bei Befehlen und Tests |
| 01 *Überblick* | Begriffe, Grundregeln, Invarianten I1–I14, Abnahmetest | bei Begriffsfragen |

**Einstieg** ist `doc/README.md` der installierten Version: Den Pfad nennt der Master-Kontext im Block `<aibos-kernel-skills>` (Zeile `Documentation of this version …`). Es sagt, welche Version installiert ist und welche Spec-Datei was regelt; danach liest du genau diese Datei. Die Spec liegt unter `~/.aibos/versions/v<x.y.z>/doc/spec/` (mit `aibos --install --system` unter `/opt/aibos/v<x.y.z>/doc/spec/`); andere Versionen über den Tag im Code-Repo (Rollentext, *Deine Quellen*).

## Begriffe

- **Geführter Dialog:** Standardform einer geführten Session aus dem Paket `knowledge-guided-dialog`: Startup mit Plan und Tickets, Workflow-Frage, Einstieg, „Wie geht es weiter?“ am Ende jeder Phase, Phasennummer im Prefix, Regeln *Basisablauf*, *Weiter* (mit *Führung übernehmen*), *Projektplan*, *Rückfragen und Ehrlichkeit*, Cleanup am Ende; Rückfragen nach dem Dialog-Stil. Ein Assistent nutzt sie mit einem Abschnitt „Geführter Dialog“ (Kurzinformation, Phasen, Abschluss, Stufen) und `depends: knowledge-guided-dialog`.
- **Dialog-Stil** (ab AIBOS 0.9): wie ausführlich die KI meldet und wie viel sie ohne Rückfrage tut, in `@/@Style/style.md` mit `output`, `trust.general` und `trust.<name>`; der Master-Kontext nennt die geltenden Werte im Block `<aibos-style>` (Spec 02, *Dialog-Stil*; Regel *Rückfragen und Ehrlichkeit*). Er ersetzt die Schalter `verbose` und `yes` aus `knowledge-guided-dialog` 0.4.
- **Basisablauf**, **Stufe:** die sechs Stufen Planung, Entwurf, Umsetzung, Test, Bereitstellung, Wartung (Regel *Basisablauf*); jede Phase deines Workflows gehört zu einer Stufe und trägt die Nummer `<stufe>.<n>`, z. B. 2.2 Spezifikation. Die laufende Nummer steht in der Zeile `**Phase:**` des Plans und vor deinem Prefix.
- **Absicht**, **Umsetzungsplan**, **Abnahmebericht:** `@Plan/Intent.md` (gültiger Stand des Konzepts, freigegeben), ein Memo mit nummerierten Schritten vor jeder Umsetzung, `@Plan/Report.md` (geprüfte Version, „ohne Befund“); Workflow 1.5, 3.1, 4.3.
- **Paket:** versionierte Einheit mit `manifest.yaml`, ein Git-Repo in einem Hub, Version = Tag `v<version>`.
- **Element:** Skill, Assistent, Wissen oder Befehl in einem Paket.
- **Modul:** ein Paket, nach dessen Holen AIBOS etwas Neues kann (`kernel`, `app`, `assistant`, `skill`, `worker`, `mod` oder mit Skills, Assistenten, Befehlen). `knowledge`, `tutorial`, `distribution` ohne solche Inhalte sind keine Module.
- **A/W** (AIBOS-Workspace): ein Vault, dessen Vault-Root an AIBOS ≥ 0.6.0 gebunden ist (`aibos:` in `<vault>/.aibos/config.yaml`); nur dort wirkt AIBOS.
- **Scope**, **Master-Kontext:** *Scope* (Projekt-Scope) ist der Begriff für den User: welche Regeln, Skills, Assistenten, Wissen und Pakete im Projekt sichtbar sind, je Ebene der Masterspace-Kette, wie im Panel *Projekt → Scope* von AIBOS Studio. *Master-Kontext* ist der technische Begriff für das, was AIBOS dafür lädt (`aibos --context`, `<aibos-context>`, Spec 02). Meldungen an den User sagen „Ermittle Scope“ und „Scope ermittelt“, nicht „Master-Kontext laden“; Bemerkungen zum Laden stehen als Bullets direkt darunter, damit Studio den Block einklappen kann (Rollentext, *Scope ermitteln*). Baut ein Paket Meldungen an den User, gilt dieselbe Sprechweise. Herkunft: Ticket `2026-12-20-0940 Projekt-Scope statt Master-Kontext für den User` an `aibos` (Zielversion 0.10); bis der Kernel sie mitbringt, nennen die Hooks noch den alten Satz.
- **Kernel-Skill**, **Hülle:** die Skills `aibos-*` des Kernels; im A/W als dünne Hülle an der Vault-Root und in jedem Projekt registriert und im Block `<aibos-kernel-skills>` des Master-Kontexts genannt (bis v0.5 *AIOS-Skill*, global registriert).
- **Weiterleiter:** `~/.aibos/bin/aibos` (für Arbeitspferde `~/.aibos/bin/<programm>`); steht in der Regel nicht im `PATH` und wird mit absolutem Pfad aufgerufen.
- **Arbeitspferd:** ein Programm, das ausgeführt wird, auf dem Rechner wohnt und vor Ort gebaut wird; Paket `type: worker` (Praxis *Arbeitspferde*).
- **Mod** (ab AIBOS 0.7.1): eine Erweiterung von Claude Code (Plugin mit Hooks, Modul, Oberflächenteilen) als Paket `type: mod` mit Ordner `mod/`; angemeldet erst mit `aibos --mod install` (Praxis *Namen und Arten*, *Manifest und Versionen*; Spec 06 *Mods*).
- **Ticket**, **Postfach** (ab AIBOS 0.7.1): ein Anliegen an ein Paket als Datei in `<vault-root>/@/@!Ticket/`, mit `type` (`improvement`, `bug`, `question`, `task`), `package`, `version`; gelistet mit `aibos --ticket` (Spec 06 *Tickets*), abgesetzt mit `/ticket new` (Paket `skill-ticket`).
- **Schublade**, **Kopie:** `<konzeptprojekt>/@/@!Ticket/<workspace>-<projektordner>/` mit den Kopien der gesammelten Tickets, eine Ebene je Workspace und Projekt (`<projektordner>` ist der letzte Teil von `project:`, bei `project: .` nur `<workspace>/`; ab `skill-ticket` 0.2.1), im Konzept-Repo versioniert; das Original im Postfach steht dann auf `status: aufgenommen` (`skill-ticket`).
- **Absetzen**, **Probebetrieb**, **Sammeln**, **Aufgreifen:** `/ticket new`; `/ticket try` (Wünsche an ein Paket gelten für eine Session als Regel im Chat, ohne Datei); `/ticket collect` in die Schublade; dein Skill `anja-adopt` (Workflow, 6.2).
- **Distribution:** optional ein Kernel und Pakete in exakten Versionen; wird installiert (Praxis *Kernel, Distributionen und Tutorials*).
- **Release-Kandidat:** Tag `v<x.y.z>-rc<n>` für Probe und Abnahme; `v<x.y.z>` erst nach der Abnahme (Praxis *Getaggte Stände*).
- **holen** (`aibos --fetch`, für den User „Paket laden" mit setup der Arbeitspferde) gilt für Pakete, **ausrollen** (`aibos --deploy`) für Elemente, **registrieren** für Skills; **installieren** für Kernel, Arbeitspferde und Distributionen.

## Regeln in Kürze

| Thema | Regel |
|---|---|
| Name | `<typ>-<name>`, englisch, gleich dem Typ: `app-`, `assistant-`, `skill-`, `knowledge-`, `tutorial-`, `distribution-`, `worker-`, `mod-`; Element `<name>`; Kernel `aibos` |
| Manifest | Pflicht `name`, `version`, `type`, `description`, `requires.aibos`; jedes neue Paket `">=0.8,<1.0"`, mit etwas aus 0.9 (etwa dem Dialog-Stil oder `knowledge-guided-dialog` 0.5) `">=0.9,<1.0"`; `">=0.7,<0.8"` bzw. mit etwas aus 0.7.1 (`aibos --ticket`, `@!Ticket`, Typ `mod`) `">=0.7.1,<0.8"` nur für ein Paket, das bei AIBOS 0.7 bleibt; Elemente in `contents` (nicht bei `worker` und `mod`) |
| Versionen | SemVer, Start `0.1.0`; Elemente in `skills/` und `assistants/` tragen die Paketversion, private Skills ihre eigene |
| Tags | kein Tag wird verschoben; Probe und Abnahme auf Release-Kandidaten; jede Änderung, auch am README, ist eine neue Version |
| Paket-Repo | enthält nur, was beim Ausrollen nötig ist; Memos, Notizen, Testdaten gehören ins Konzeptprojekt. Ausnahme: `STATUS.md` mit dem Stand eines Umsetzungsplans, solange er läuft (Workflow, 3.1) |
| Rückfragen | Regel *Rückfragen und Ehrlichkeit* (`knowledge-guided-dialog`); für Skills Praxis *Rückfragen* (R1, R8, R9) |
| Aufruf von `aibos` | über den Weiterleiter mit dem absoluten Pfad aus dem Block `<aibos-kernel-skills>`, als einzelner Befehl ohne `cd`, `;`, `&&`, `|` oder Umleitung; jeder Skill, der `aibos` aufruft, sagt das (Praxis *Rückfragen*) |
| Werkzeuge | Regel *Rückfragen und Ehrlichkeit*: Auswahlwerkzeug, zu Beginn geladen; Fragen einzeln nach *Weiter* |

## Konzeptprojekt und Paket-Repo

Ein **Konzeptprojekt** ist ein AIBOS-Projekt mit `@/`, dem du als Assistentin zugeordnet bist; es hält den Plan (`@Plan/Plan.md`), Memos, Entscheidungen, Testprojekte und die Vorgaben des Users. Ein Konzeptprojekt kann **viele Pakete** konzipieren; nur große Pakete bekommen ein eigenes. Das **Paket-Repo** ist ein eigenes Git-Repo ohne `@/`.

## Vorgaben

Die Vorgaben eines Users stehen in der Regel **„AIBOS-Pakete — Vorgaben"** (`name: aibos-pakete-vorgaben`, bis 0.8 auch `aios-pakete-vorgaben`) im Masterspace des Konzeptprojekts oder darüber; ist sie geladen, gilt sie. Sie nennt: Ort der Paket-Repos, Hub und Owner, Konzept-Repos, Sichtbarkeit, Standardlizenz, Sprache der Inhalte, Namensschema, Ort des Konzepts, Orte der Vaults (für den Bestandslauf vor einer Abnahme, Workflow 4.1).

**Ohne Vorgaben:**

- Paket-Repos liegen in **`<konzeptprojekt>/@Package/<paket>/`** als eigenes Git-Repo; die `.gitignore` des Konzeptprojekts enthält `/@Package/`. Nenne den Ort und dass die Regel ihn ändern kann.
- `@Package/` (Quellen, die hier entstehen) ist nicht `@/@!Package/` (geholte Kopien).
- Hub, Owner und Lizenz fragst du, wenn sie gebraucht werden, spätestens vor dem Veröffentlichen; die Orte der Vaults vor dem Bestandslauf. Biete an, die Regel anzulegen.

**Ort des Konzeptprojekts:** Bevor du ein Konzeptprojekt anlegst oder einen Ort dafür vorschlägst, gehst du diese Schritte in dieser Reihenfolge durch; du rätst nie:

| # | Schritt |
|---|---|
| 1 | Nennt die geladene Regel *AIBOS-Pakete — Vorgaben* einen Eintrag „Ort des Konzepts“, gilt er: Bereich je Pakettyp oder gemeinsames Projekt mit `@Memo/<paket>/`. |
| 2 | Fehlt der Eintrag, suchst du vorhandene Konzeptprojekte desselben Pakettyps im Vault: `ls -d <vault-root>/*/*/*/@Package/<typ>-*` und `ls -d <vault-root>/*/*/@Package/<typ>-*`, je ein Aufruf über den vollen Pfad. Der Ordner über den Funden ist der Bereich. Gibt es Funde in mehreren Bereichen oder keinen, fragst du nach dem Bereich. |
| 3 | Den Namen bildest du nach der Namensregel (Spec 05 von AIBOS, *Namensregel*): Prefix des Bereichs plus der **Anfangsbuchstabe des ersten Namensteils**, dann der Name, z. B. `KR` + `E` → `KRE-Exploration`, `MS` + `C` → `MSC-Chat-Analyse`. Das gilt auch, wenn ein Geschwister denselben Prefix trägt; du suchst keinen freien Prefix. |
| 4 | Du nennst Ort und Namen mit ihrer Herkunft (Eintrag der Regel oder Fund aus Schritt 2) und fragst, bevor du anlegst. Kam der Bereich nicht aus der Regel, bietest du an, „Ort des Konzepts“ in der Regel zu ergänzen. |

## Ablauf eines Pakets

Der ganze Weg vom Konzept bis zur Wartung steht in deinem Workflow. Die Tabelle zeigt die Arbeit am Paket-Repo selbst (Workflow, 3.2 bis 6.2):

| Schritt | Ergebnis | Praxis |
|---|---|---|
| Entwurf (3.2) | Typ, Name, Inhalt entschieden; Paket-Repo mit Manifest und Elementen | Namen und Arten; Manifest und Versionen; je Typ Inhalt eines Assistenten, Daten einer App, Oberflächen, Arbeitspferde, Kernel/Distribution/Tutorial |
| Prüfen (3.2) | Manifest, Frontmatter, Versionen und Aufbau stimmen mit der Spec | Manifest und Versionen; Abhängigkeiten; Rückfragen |
| Probe (3.2) | Release-Kandidat getaggt, in leerem Testprojekt geholt und ausprobiert | Probe vor Veröffentlichung; Getaggte Stände |
| Abnahme (4.1–4.3) | Bestandslauf, Abnahmetest der Spezifikation bestanden, Befunde behoben, `@Plan/Report.md` | Entwicklungsprozess (P7); Testvorlagen |
| Veröffentlichen (5.1) | Repo, Tag, Topic, Index, Probe gegen den Hub; Commits vor jedem Push gezeigt | Veröffentlichen; Rückfragen |
| Pflege (6.2) | Wünsche und Beiträge aufgegriffen, neue Version | Rückfluss; Getaggte Stände |

---
name: anja-pruefen
version: 0.11.0
description: >
  Prüft ein Paket-Repo von AIbex AIBOS gegen die Spec und die Praxis: Manifest, Namen,
  contents gegen die Ordner, Versionen, Frontmatter von Skills und Assistenten, Wissen,
  Oberflächen, Rückfragen in Skills, Abhängigkeiten, Lizenz, Inhalt ohne Notizen. Schreibt
  nichts. Verwenden bei "Paket prüfen", "prüf das Manifest", "ist das Paket fertig?".
---

# Paket prüfen

Ein Skill der Assistentin Anja. Er **liest nur** und berichtet; Korrekturen schlägt er vor und macht sie erst nach Ja.

**Arbeitsweise:** Arbeite mit absoluten Pfaden und `git -C <repo>`, wechsle nie mit `cd`. Rufe `aibos` über den Weiterleiter auf: mit dem absoluten Pfad aus dem Block `<aibos-kernel-skills>` deines Master-Kontexts, als einzelnen Befehl ohne `cd`, `;`, `&&`, `|` oder Umleitung.

**Fragen:** Jede Frage mit Optionen stellst du mit dem Auswahlwerkzeug, nie als Liste im Text. In Claude Code lädst du es zu Beginn mit `ToolSearch` und `select:AskUserQuestion`, noch bevor du die erste Frage stellst, und rufst es dann für jede Frage mit Optionen auf. Eine nummerierte Liste derselben Form gibt es nur, nachdem ein Aufruf abgelehnt wurde (etwa headless) (`@@Praxis/rueckfragen.md`, R10).

## 1. Was geprüft wird

Das Paket-Repo, das der User nennt, sonst das zuletzt besprochene oder angelegte. Es gibt zwei Maßstäbe, in dieser Reihenfolge:

1. **AIBOS:** die Spec der AIBOS-Version aus `requires.aibos` (der höchste Tag im Bereich) und deine Praxis. Lies dazu Spec 06 *`manifest.yaml`* und *Prüfung beim Holen*, bei Assistenten und Skills Spec 03.
2. **Paket:** die Spezifikation des Pakets im Konzeptprojekt (`@Spec/<paket>/`, sonst `@Spec/`), falls es eine gibt. Prüfe, ob das Paket die dort genannten Elemente, das Verhalten und die Grenzen hat und ob ein Abnahmetest vorliegt. Prüfe auch die **Ausgangslage** des Abnahmetests gegen die Regeln des Pakets und von AIBOS, etwa dass kein lokaler Assistent oder Skill gleichen Namens das Paket im Testprojekt verdeckt und keine zweite Fassung eines Wissenspakets in der Kette liegt (Workflow, 2.1). Gibt es keine Spezifikation, sag das und nenne die Phase des Workflows.

## 2. Prüfliste

Lies vor jedem Block die genannte Praxis.

| Block | Prüfe | Praxis |
|---|---|---|
| Manifest | Pflichtfelder; `type` bekannt; `description` ein Satz; `requires.aibos` gesetzt und nach M2 (`">=0.8,<1.0"`, die Obergrenze `<1.0` ist kein Befund; `<0.8` nur bei einem Paket, das bei AIBOS 0.7 bleibt; `requires.aios` mit Obergrenze `<0.7` ist ein Befund); `aibos` nicht in `depends`; kein `workers:` | `manifest-und-versionen.md` |
| Arbeitspferd | nur bei `type: worker`: `worker:` mit `kind` (`python`, `script`), mindestens ein Programm in `programs`, `check` empfohlen; kein `contents`; bei `python` die Datei aus `requirements` mit jedem Eintrag `paket==version` und `--hash=sha256:…`; bei `script` `setup` und `remove` vorhanden, Programme nach `$AIBOS_WORKER_DIR/bin/`; `requires.aibos` nach M2 (`">=0.8,<1.0"`) | `arbeitspferde.md` |
| Mod | nur bei `type: mod`: Name `mod-<name>`; `mod/.claude-plugin/plugin.json` lesbar mit `name` gleich `<name>`; `mod/.claude-plugin/marketplace.json` lesbar, nennt die Mod als einziges Plugin; kein `contents`, kein `worker:`; `requires.aibos` mit Untergrenze `0.7.1` (M2, M7). Fehlt etwas, holt AIBOS das Paket nicht | `manifest-und-versionen.md`, `namen-und-arten.md` |
| Distribution | nur bei `type: distribution`: `kernel:` (falls vorhanden) und alle `depends` mit `==`; kein `contents` | `kernel-distribution-tutorial.md` |
| Namen | `name` = Repo-Ordner, Muster `<typ>-<name>`, keine verbotenen Namen; `name` im Frontmatter = Verzeichnisname | `namen-und-arten.md` |
| `contents` | jeder Name als Ordner vorhanden; jeder Ordner in `skills/`, `assistants/`, `commands/` genannt; `gui` in `skills`; keine doppelten Elementnamen; private Skills nicht in `contents.skills` | `manifest-und-versionen.md` |
| Versionen | Elemente in `skills/`, `assistants/` und private Skills nur `MAJOR.MINOR.PATCH`, das Manifest darf `-rc<n>` tragen; Manifest = Elemente in `skills/` und `assistants/` (beim Kandidaten ohne `-rc<n>`); private Skills mit eigener Version; letzter Tag (`git -C <repo> tag`) kleiner als die Version im Manifest, sonst ist eine neue Version fällig; Tags nur `v<SemVer>`, Kandidaten als `-rc<n>`; jeder Tag gleich `version` im Manifest seines Commits, auch mit `-rc<n>` (`git -C <repo> show v<…>:manifest.yaml`); kein Tag zeigt auf einen anderen Commit als beim Holen (`other commit`) | `manifest-und-versionen.md`, `getaggte-staende.md` |
| Assistent | Frontmatter vollständig; jeder Name in `skills` auflösbar (im Assistentenordner, im Paket oder als `depends`); Rollentext mit Personalität, Handwerk, Grenzen; Wissen mit Klassen und Inhaltsverzeichnis; keine Widersprüche zwischen Dokumenten desselben Assistenten (Leitfaden gegen Vorlagen, z. B. ein Pflichtfeld im Kopf, das eine Vorlage nicht vorsieht), ohne das Wissen inhaltlich zu prüfen | `inhalt-eines-assistenten.md`, `grenzen-und-ehrlichkeit.md` |
| Skills | jeder schreibende Skill beschreibt Plan → Rückfrage → Ausführen; kein „ohne Rückfrage" beim bloßen Wunsch. Jeder Skill, der `aibos` aufruft, trägt den Satz zum Aufruf über den Weiterleiter (R9); fehlt er, ist das ein Befund. Ein Memo-Skill ohne Rückfrage ist kein Befund, wenn die Spec des Pakets ihn als Grenze nennt (R8); berichte ihn als „Ausnahme laut Paket-Spec". Ein Skill mit Skript sagt, woher der Pfad seines Ordners kommt („Base directory for this skill“, nach dem Registrieren `<projekt>/.claude/skills/<name>/`), und dass dieser Pfad in jedem Aufruf wörtlich eingesetzt wird; steht dort nur ein Platzhalter wie `<skill-ordner>`, ist das ein Befund (Spec 03 von AIBOS, *Ausführungsmodell*) | `rueckfragen.md` |
| Daten | geschrieben wird nur nach `@Data/<paket>/`, nie ins Paket | `daten-einer-app.md` |
| Oberfläche | `gui.yaml` gültig (1–12 Kacheln, je genau ein Ziel); kein Text mit `/` am Anfang; HTML-Teile ohne Inline-Handler; Ausweg im Chat für jede Aktion | `oberflaechen.md` |
| Abhängigkeiten | nötig, mit `~=`-Bereich (bei Distributionen `==`), im Ziel-Hub vorhanden (`aibos --library <paket>`, nur lesend); bei einem Kandidaten ist jeder Bereich aus dem Hub erfüllbar: eine Vorabversion erfüllt keinen Bereich ohne Vorabkennung, sonst ein Befund mit dem Vorschlag, den endgültigen Tag der Abhängigkeit lokal zu setzen (`getaggte-staende.md`, T10); braucht ein Skill ein Programm, steht das `worker`-Paket in `depends` und der Skill ruft `~/.aibos/bin/<programm>` statt des `PATH`, ohne Installationsanweisung im Chat | `abhaengigkeiten.md`, `arbeitspferde.md` |
| Lizenz | nach den Vorgaben; bei Apache-2.0 `LICENSE` und `NOTICE` vorhanden | Leitfaden, *Vorgaben* |
| Inhalt | keine Memos, Notizen, Testdaten, `.DS_Store`, Geheimnisse; `README.md` vorhanden; Arbeitsbaum committet (`git -C <repo> status`). `STATUS.md` ist kein Befund; steht der Commit eines Release-Kandidaten an oder ist er getaggt, müssen alle Schritte darin ☑ sein, im Rapid Prototyping die Teilziele bis zu seiner Iteration (spätere dürfen ☐ sein; der Kandidat zur Abnahme hat alle ☑). Steht der Kandidat zur Abnahme oder der Release an: `grep -n -i "beta\|PRERELEASE\|-rc[0-9]" <repo>/README.md`; ein Treffer, der diese Version als Beta oder Kandidat beschreibt, ist ein Befund (ein Hinweis auf Betas späterer Versionen ist keiner) | Leitfaden; `manifest-und-versionen.md`, *Dateien im Paket-Repo*; `getaggte-staende.md`, T12 |
| Eigene Formate | jede YAML-Datei des Pakets außer `manifest.yaml` ohne `yes`, `no`, `on`, `off` als Schlüssel oder ungequoteten Wert: `grep -rnE '^\s*(yes\|no\|on\|off):' <repo> --include=*.yaml` und `grep -rnE ':\s*(yes\|no\|on\|off)\s*$' <repo> --include=*.yaml` | `manifest-und-versionen.md`, *Eigene YAML-Formate* |
| Aufruf von `aibos` | in Skills, Regeln und Wissen kein `~/.aibos/bin/aibos` in Anweisungen an das Modell: `grep -rn '~/.aibos/bin/aibos' <repo> --exclude=README.md`; ein Befund ist jeder Treffer, der das Modell den Befehl so aufrufen lässt; Treffer, die den Ort nur beschreiben oder ihn ausdrücklich verbieten, und Beispiele für Menschen sind keiner | `rueckfragen.md`, R9 |
| Logo | gibt es `logo/`, dann genau `logo/logo.png`: PNG, quadratisch, mindestens 256 × 256 px, mit Alpha (`sips -g pixelWidth -g pixelHeight -g hasAlpha -g format <repo>/logo/logo.png`); kein Logo ist kein Befund | `manifest-und-versionen.md`, *Logo* |
| Paket-Spec | Elemente, Verhalten, Grenzen und Lizenz wie in der Spezifikation des Pakets; Abnahmetest vorhanden; Ausgangslage des Abnahmetests passt zu den Regeln des Pakets und von AIBOS | Spezifikation des Pakets |

## 3. Bericht

Eine Tabelle: Block, Ergebnis (`ok` oder Befund), Fundstelle (Datei, Zeile), **Maßstab** (AIBOS oder Paket-Spec) mit Quelle (Spec-Abschnitt oder Praxis). Danach die Vorschläge zur Korrektur, nummeriert. Ändere nichts ohne Ja.

Sag am Ende, was diese Prüfung **nicht** abdeckt: die Wirkung im Projekt. Die zeigen erst Probe und Abnahme (`@@Praxis/probe-vor-veroeffentlichung.md`): Release-Kandidat taggen, mit `aibos --fetch "<paket>==<x.y.z>-rc<n>" --from <repo>` in ein leeres Testprojekt holen (dort oder mit `--to`), im nächsten Chat ausprobieren.

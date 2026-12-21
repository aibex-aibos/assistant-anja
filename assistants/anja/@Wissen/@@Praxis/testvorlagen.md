# Praxis — Testvorlagen

Quellen: Spec v0.7.3 (bis v0.6.6 mit „aios“), 02 *Freigabe*; 04 *Umlenkung für Tests* (`AIBOS_HUBS`, `AIBOS_GITHUB`); 06 *Hub-Liste*, *Rückfluss* (Tests). AA-AIbex-AIOS, V0.4, Memos 19 (L4), 27, 44, 61, 62 (G1), 68, 71. MAA-Anja-AIOS-Expert, Memos 77, 80 (F28), 114, 122. Code-Repo `aibex-aibos`, `tests/hub/`, `tests/live/`.

Testvorlagen braucht, wer **automatische Tests** gegen Pakete schreibt: der Kernel und jedes Paket mit eigenem Code (Befehle, Arbeitspferde). Für ein einfaches Paket genügt die Probe.

| # | Regel | Beispiel |
|---|---|---|
| E1 | Hubs für Tests liegen lokal unter `file://` und werden mit `AIBOS_HUBS` eingesetzt; GitHub mit `AIBOS_GITHUB` umgelenkt; `gh` durch eine Attrappe im `PATH` ersetzt | `AIBOS_HUBS="aibex-aibos=file://… aibex-hub=file://…"` |
| E2 | Eine Vorlage einer **echten** Version ist **gleich dem Tag im Repo**; geprüft mit `diff` | `skill-memo` 6.0.0 im Test-Hub = Tag `v6.0.0` |
| E3 | **Testversionen** (eigens für einen Test verändert) bekommen eine **höhere Nummer** als jede echte Version und werden mit jeder neuen echten Version weiter hochgezählt | Taschenrechner: echt 0.4.2, Testversion 0.4.3 |
| E4 | Reine Testpakete tragen das Präfix `test-` und kommen nie in einen echten Hub | `test-…` |
| E5 | Zwei Hubs mit einem gleichnamigen Paket prüfen die Rückfrage bei Mehrdeutigkeit | `skill-memo` in beiden Test-Hubs |
| E6 | Live-Tests mit einem kleinen Modell (haiku) prüfen Hooks, Skills, Assistenten und Oberflächen; sie nehmen die Pakete aus dem Test-Hub | `tests/live/assistants.sh` |
| E7 | **Headless-Läufe sind der Standard für Abnahmeschritte im Chat.** Sie laufen ohne die Regeln des Users und zeigen, was der Hook allein freigibt: `claude -p "<prompt>" --setting-sources project --settings <datei mit nur den Hooks> --permission-mode default --output-format json` im Testprojekt, stdin geschlossen (`< /dev/null`); zum Schreiben `--permission-mode acceptEdits`; mehrere Züge mit `--resume <session_id>`, ebenfalls mit geschlossenem stdin. Abgelehnte Aufrufe stehen im Ergebnis unter `permission_denials`, der Verlauf im Transkript | `MAAP-Probe-Anja-040/probe/` (MAA, Memos 77, 122) |
| E8 | **Vor dem ersten Lauf** `claude -p "ok"` im Testprojekt, nie im Konzeptprojekt (dort liefe der Startup des Assistenten mit): Bei 401 erneuert der User die Anmeldung im Terminal; sonst scheitern alle Läufe gleich | MAA, Memos 114, 262 |
| E9 | Das **Auswahlwerkzeug** steht headless in `claude -p` nicht zur Verfügung: `ToolSearch` findet es nicht, und es gibt keinen Eintrag in `permission_denials`. Der Skill stellt gleich die nummerierte Liste derselben Form; im nächsten Lauf antwortest du mit dem Text der gewählten Option. Was nur interaktiv geht (Auswahlwerkzeug sichtbar, Freigabe-Dialog des Hosts, Sitzungswerkzeuge), läuft als Subsession mit genanntem Modus | Abnahme Anja 0.4.0, Schritte 8, 19 |
| E10 | **Schreiben außerhalb des Startverzeichnisses** braucht `--add-dir <ordner>`, und der Ordner muss existieren; ein fehlender hilft nicht. Schreiben in `.claude/` braucht immer den User | Vault-Root: `--add-dir <vault-root>` (MAA, Memo 122, H11) |
| E11 | **Freigabe für Skripte:** Hat ein Skill ein Skript, nennt der Abnahmetest die Freigabe für die headless Läufe: `--allowedTools` für `python3 -I` und die Befehle, mit denen der Skill schreibt (z. B. `mkdir`, `git`). Der Hook von AIBOS gibt nur `aibos` frei und soll es dabei belassen. Die trockene Prüfung nimmt dafür jeden Befehl eines headless Schritts auf, der nicht `aibos` ist (`git`, Skripte; MAA, Memo 233, B72) | `skill-blog-pdf` 0.1.0: `python3 … blog_pdf.py check` erst mit `--allowedTools` (MAAP-Probe-Anja-061, Memo 15, B2) |
| E12 | **Schlanke Testprojekte:** Testprojekte für headless Läufe eines Skills bekommen keinen Assistenten und möglichst wenig Master-Kontext; sonst lädt jeder Lauf zuerst etwa 90 000 Tokens. Wird der Assistent selbst getestet, behält er seinen Kontext | MSZ-Zerlegung-Beitrag: etwa 0,80 USD je Eval-Lauf, ein großer Teil Sockel (Memos 45, 48, 59) |
| E13 | **Zweimal laufen:** Schritte, die vom Verhalten des Modells abhängen (ein Satz, die Reihenfolge von Text und Aufruf), laufen headless mindestens zweimal | Abnahme Anja 0.6.1, Schritt 5 |
| E14 | **Fester Modus:** Eine interaktive Subsession hat einen festen Modus; der Schritt sagt, dass er während des Tests nicht wechselt, und prüft `permissionMode` in jedem Zug im Transkript | Abnahme Anja 0.4.0 (MAA, Memo 146) |
| E15 | **Prüfskripte im Sandkasten** rufen einen Hook in dem Arbeitsverzeichnis auf, das das Hook-JSON als `cwd` nennt, weil der Weiterleiter die Version nach dem Arbeitsverzeichnis des Prozesses wählt. Hüllen um Weiterleiter, die das `HOME` von AIBOS setzen, reichen gesetzte Variablen durch | `AIBOS_HUBS="${AIBOS_HUBS:-…}"`; AIBOS 0.7.3 (AA, V0.7, Memos 132, 137: R47) |
| E16 | **Subsessionen der Desktop-App** laufen mit dem echten `HOME` und den echten Hooks des Users, nicht im Sandkasten. Ein Abnahmeschritt dort steht deshalb hinter der Installation des Kandidaten | erst `aibos --fetch "<paket>==<x.y.z>-rc<n>" --from <repo> --to <testprojekt>`, dann die Subsession |
| E17 | **Dreimal laufen:** Ein Schritt im Chat, in dem das Modell Namen oder Fundorte selbst bestimmt (Dateiname, Ordner, Nummer), läuft je Kandidat mindestens dreimal | Memo anlegen: drei Läufe, jedes Mal Nummer und Ordner prüfen |
| E18 | **Mods headless:** Bei einer Mod laufen headless Schritte nach `aibos --mod install` mit `--setting-sources user,project`, sonst fehlt die Mod. Vergleiche von Tokens laufen ohne User-Einstellungen, mit und ohne `--plugin-dir`, je zwei Läufe; gemessen wird die Summe aus `input_tokens`, `cache_read_input_tokens` und `cache_creation_input_tokens` | `claude -p "ok" --setting-sources project --plugin-dir <mod> --output-format json` gegen denselben Lauf ohne `--plugin-dir` |
| E19 | **Nachtrag trocken prüfen:** Ein Nachtrag zum Abnahmetest (3.2, 4.2) wird wie der Test selbst in 2.1 trocken geprüft, auch jeder `aibos`-Befehl, den das Paket selbst ausführt, mit `--plan` gegen die Ausgangslage | `aibos --fetch <paket> --plan` im Testprojekt vor dem neuen Schritt |
| E20 | **Vorlage eines Testskripts:** Neben `aibos --fetch … --from <repo>` hat sie einen Befehl für `aibos --library <paket>` und je einen für `aibos --fetch <paket>` ohne `--from`, ohne und mit Bereich, damit auch der Weg über den Hub geprüft ist (*Veröffentlichen*, V10) | `aibos --library assistant-anja`, `aibos --fetch assistant-anja --plan`, `aibos --fetch "assistant-anja~=0.12.0" --plan` |
| E21 | **Kurzprobe:** Lässt sich ein Kandidat durch Lesen allein nicht beurteilen (Regel, Skill, Workflow), bietet die Empfehlung für den Test eine Kurzprobe an, die Anja selbst headless in einem Testprojekt ausführt; ihr Ergebnis kommt in die Antwort. Sie ersetzt die Abnahme nicht | `workflow-rapid-prototyping` 0.1.0-rc2: zwei headless Läufe fanden vier Befunde, die beim Lesen nicht sichtbar waren (KRR, Memos 19–27) |
| E22 | **Erwartung als Invariante:** Ein Schritt, dessen Ergebnis vom Modell abhängt, erwartet eine Invariante („überspringt nichts, nennt den Grund“), nicht einen bestimmten Weg; den Weg belegt ein Befehlsschritt oder Unit-Test. Ein Aufräumschritt nach headless Chats lässt den Test-Vault in `aibos --vaults` als `missing` zu oder ruft `aibos --vaults --prune` | KRW-Workflows, Memos 14, 15: A13, A14 fälschlich als Befund |
| E23 | **Testprojekte nacheinander:** Laufen Chat-Schritte parallel in mehreren Testprojekten eines Test-Vaults, legst du die Testprojekte vorher einzeln mit `aibos --init` an und startest erst dann die Chats parallel | KRR, Memo 25 (B10): parallel angelegt, zweimal fehlte der Ausschluss |
| E24 | **Kurze Läufe, Wächter auf das Ende:** Abnahmeläufe mit Aufnahmen oder anderen langen Läufen so kurz wie möglich (Testvideos höchstens 1 Minute, wenn der Schritt nichts Längeres prüft); ein Hintergrund-Wächter wartet auf das Ende des Prozesses (PID weg), nicht auf eine Logzeile | Webinar-Guru 0.1.2: Wächter wartete auf „fertig“, obwohl der Lauf sofort abbrach |
| E25 | **`--allowedTools` als Standard:** Headless-Läufe nennen neben `--permission-mode` immer `--allowedTools` für `git` und die Werkzeuge des Pakets (etwa `python3 -I`); ein kleines Hilfsskript startet sie (cwd im Testprojekt, nur die Hooks, `--resume`). Schreiben ins echte Postfach bleibt ausgenommen | Berta 0.1.0 (Memo 17, H8): mit `acceptEdits` allein kein Commit und kein PDF |
| E26 | **Läufer mit allen Texten, als Vorlage behalten:** `claude -p` liefert im Ergebnis nur die **letzte** Nachricht des Assistenten. Der Läufer gibt deshalb nach dem Lauf alle Texte des Assistenten aus dem Transkript aus (`~/.claude/projects/<pfad>/<session>.jsonl`, `<pfad>` mit `-` für jedes Zeichen außer Buchstaben und Ziffern), dazu `session_id`, Kosten und `permission_denials`. Er liegt im Konzeptprojekt in `@Test/run.py` und kommt nach einer Abnahme **nicht** in den Papierkorb; Testprojekte und Test-Vaults schon. Vorlage unten (*Läufer*) | KRR, Abnahme 0.2.0: der feste Satz von A10 stand in einer früheren Nachricht und war erst im Transkript sichtbar; der Läufer aus Memo 41 lag im Papierkorb und musste neu geschrieben werden (KRR, Memos 50, 52) |
| E27 | **Fester Text vor dem ersten Werkzeug:** Verhalten, das greifen muss, bevor das Modell sein erstes Werkzeug aufruft, trägt ein fester Text im Master-Kontext oder in einer Hook-Zeile, nicht nur eine Regel im Wissen; die Skizze nennt den Träger (Workflow 2.1, *Vor dem ersten Werkzeug*), der Abnahmetest prüft es mit zwei Läufen. Verhalten mitten in einem Ablauf darf aus Regeln kommen | AIBOS 0.9: B82, B84 wirkten bei `low` und `high` nur in einem von zwei Läufen; stabil erst mit dem Text in `<aibos-workspace>` (rc2) und der Hook-Zeile `AIBOS-STYLE` (rc3), drei Kernel-Kandidaten (AA, V0.9, Memos 22–27; Rückblick Memo 33, R55) |
| E28 | **Erwartungen gegen andere Specs:** Die trockene Prüfung des Abnahmetests vergleicht jede wörtliche Erwartung mit den Mustern und Regeln der übrigen Specs derselben Version, nicht nur die Befehle mit `--plan` (Workflow 2.1, *Prüfe den Abnahmetest*) | AIBOS 0.9: B81 (Spec 01 erwartete Herkunft „`default`“, Spec 02 zeigt `from trust.general`), B85 (Commit ohne Frage bei `standard` erwartet) (AA, V0.9, Memos 20, 21, 24, 26; Rückblick Memo 33, R57) |

## Zu beachten

- Nach jeder neuen echten Version die Test-Hubs neu bauen und E2 erneut prüfen.
- Testversionen nie veröffentlichen; ihre höhere Nummer würde sonst bei `--upgrade` gewinnen.
- **Warum E7:** Erlaubt der User global `Bash` (`permissions.allow`), fragt der Host bei keinem Befehl; ob ein Skill auch bei anderen Usern ohne Rückfrage läuft, zeigt erst ein Lauf ohne diese Regel. Ein Lauf je Variante zeigt eine Tendenz, keine Gewissheit.

## Beispielskripte für Hooks prüfen

Ein Hook-Skript, das ein Paket als Beispiel mitbringt, prüfst du vor dem Paket mit **mindestens 15 Fällen** über alle Wege: `Write`, `Edit`, `Read`, `Bash` mit Anführungszeichen, `>`, `>>`, `2>&1`, Pipes und Ketten, dazu lesende Befehle, die durchgehen müssen. Jeder Fall ist ein JSON auf stdin mit dem erwarteten Exit-Code (`0` erlaubt, `2` blockiert). Neben einzelnen Aufrufen gehören **Abläufe über mehrere Schritte** dazu: eine Datei neu schreiben und dann ändern, vor und nach dem Commit, im Worktree. Ein Hook für Claudia 0.2 bestand 20 von 20 Einzelfällen und sperrte trotzdem in einer parallelen Session die Korrektur eines eigenen, noch nicht committeten Tests (MAC-Claudia-SDLC-Playbook, Memos 48, 53: B49). Ein Durchlauf für dieses Beispiel fand einen Fehler (Fall 17: `tee` hinter einer Pipe), der ohne die Fälle ins Paket gekommen wäre.

```python
#!/usr/bin/env python3
"""PreToolUse-Hook: blockiert Schreiben in geholte Pakete (@!Package/); Lesen bleibt erlaubt."""
import json, re, shlex, sys

d = json.load(sys.stdin)
tool, inp = d.get("tool_name", ""), d.get("tool_input", {})
GESCHUETZT = "/@!Package/"

def block(was):
    print(f"Geholte Pakete sind schreibgeschützt: {was}", file=sys.stderr)
    sys.exit(2)

if tool in ("Write", "Edit", "MultiEdit", "NotebookEdit"):
    pfad = inp.get("file_path") or inp.get("notebook_path") or ""
    if GESCHUETZT in pfad:
        block(pfad)
elif tool == "Bash":
    befehl = inp.get("command", "")
    befehl = re.sub(r"\d?>&\d", "", befehl)            # 2>&1 ist keine Umleitung in eine Datei
    for m in re.finditer(r">>?\s*(\"[^\"]*\"|'[^']*'|\S+)", befehl):
        if GESCHUETZT in m.group(1):
            block(m.group(1))
    for teil in re.split(r"\|\|?|;|&&", befehl):     # jeder Befehl einer Kette einzeln
        try:
            teile = shlex.split(teil)
        except ValueError:
            teile = teil.split()
        if not teile:
            continue
        prog, args = teile[0], [a for a in teile[1:] if not a.startswith("-")]
        ziele = {"tee": args, "rm": args, "touch": args, "mkdir": args,
                 "cp": args[-1:], "mv": args[-1:]}.get(prog, [])
        if prog == "sed" and "-i" in teile:
            ziele = args[1:]
        for z in ziele:
            if GESCHUETZT in z:
                block(z)
sys.exit(0)
```

| # | Werkzeug | Pfad bzw. Befehl | Exit |
|---|---|---|---|
| 1 | `Write` | `/v/@/@!Package/p/a.md` | 2 |
| 2 | `Write` | `/v/P/@Memo/01.md` | 0 |
| 3 | `Edit` | `/v/@/@!Package/p/a.md` | 2 |
| 4 | `Edit` | `/v/P/a.md` | 0 |
| 5 | `Read` | `/v/@/@!Package/p/a.md` | 0 |
| 6 | `Bash` | `cat /v/@/@!Package/p/a.md` | 0 |
| 7 | `Bash` | `ls -la /v/@/@!Package/` | 0 |
| 8 | `Bash` | `echo x > /v/@/@!Package/p/a.md` | 2 |
| 9 | `Bash` | `echo x >> /v/@/@!Package/p/a.md` | 2 |
| 10 | `Bash` | `echo x > "/v/@/@!Package/p/a b.md"` | 2 |
| 11 | `Bash` | `cat /v/@/@!Package/p/a.md > /tmp/a.md` | 0 |
| 12 | `Bash` | `grep -r x /v/@/@!Package/ 2>&1` | 0 |
| 13 | `Bash` | `cp /tmp/a.md /v/@/@!Package/p/` | 2 |
| 14 | `Bash` | `cp /v/@/@!Package/p/a.md /tmp/` | 0 |
| 15 | `Bash` | `rm -f /v/@/@!Package/p/a.md` | 2 |
| 16 | `Bash` | `sed -i '' s/a/b/ /v/@/@!Package/p/a.md` | 2 |
| 17 | `Bash` | `echo x \| tee /v/@/@!Package/p/a.md` | 2 |
| 18 | `Bash` | `git -C /v status` | 0 |
| 19 | `Bash` | `cd /tmp && rm /v/@/@!Package/p/a.md` | 2 |
| 20 | `Bash` | `ls /v/@/@!Package/ \| wc -l` | 0 |

Ausführen, Fälle als `<exit>` Tab `<json>` je Zeile in `faelle.tsv`:

```bash
while IFS=$'\t' read -r exp json; do printf '%s' "$json" | python3 schutz-package.py 2>/dev/null; [ $? = "$exp" ] || echo "Fehler: $json"; done < faelle.tsv
```

## Läufer

Vorlage für `<konzeptprojekt>/@Test/run.py` (E7, E25, E26). Aufruf je headless Schritt: `python3 -I @Test/run.py --project <testprojekt> --hooks <hooks.json> --allow "Bash(git:*)" "<prompt>"`; einen weiteren Zug mit `--resume <session_id>`; nur die Texte einer fertigen Session mit `--texts <session_id> --project <testprojekt>`. Geprüft an einem echten Transkript in einem Pfad mit `§` (MAA, Memo 374).

```python
#!/usr/bin/env python3
"""Läufer für headless Abnahmeschritte (Praxis Testvorlagen, E7, E25, E26).

Startet `claude -p` im Testprojekt mit nur den Hooks und gibt danach neben dem
Ergebnis ALLE Texte des Assistenten aus dem Transkript aus; `claude -p` selbst
liefert nur die letzte Nachricht.

  python3 -I run.py --project <testprojekt> [--hooks <hooks.json>] [--resume <id>]
                    [--allow "Bash(git:*)" ...] [--write] "<prompt>"
  python3 -I run.py --texts <session-id> --project <testprojekt>   # nur lesen
"""
import argparse, json, pathlib, re, subprocess, sys


def transcript(project, session):
    enc = re.sub(r"[^A-Za-z0-9]", "-", str(pathlib.Path(project).resolve()))
    return pathlib.Path.home() / ".claude" / "projects" / enc / f"{session}.jsonl"


def texts(path):
    out = []
    for line in path.read_text(encoding="utf-8").splitlines():
        try:
            d = json.loads(line)
        except ValueError:
            continue
        if d.get("type") != "assistant":
            continue
        for c in d.get("message", {}).get("content", []):
            if isinstance(c, dict) and c.get("type") == "text" and c.get("text", "").strip():
                out.append(c["text"].strip())
    return out


def show(project, session):
    p = transcript(project, session)
    if not p.exists():
        sys.exit(f"run.py: kein Transkript {p}")
    for i, t in enumerate(texts(p), 1):
        print(f"--- Text {i} ---\n{t}\n")


def main():
    a = argparse.ArgumentParser()
    a.add_argument("--project", required=True)
    a.add_argument("--hooks")
    a.add_argument("--resume")
    a.add_argument("--allow", action="append", default=[])
    a.add_argument("--write", action="store_true")
    a.add_argument("--texts")
    a.add_argument("prompt", nargs="?")
    o = a.parse_args()
    if o.texts:
        return show(o.project, o.texts)
    cmd = ["claude", "-p", o.prompt, "--setting-sources", "project", "--output-format", "json",
           "--permission-mode", "acceptEdits" if o.write else "default"]
    if o.hooks:
        cmd += ["--settings", o.hooks]
    if o.resume:
        cmd += ["--resume", o.resume]
    if o.allow:
        cmd += ["--allowedTools", *o.allow]
    r = subprocess.run(cmd, cwd=o.project, stdin=subprocess.DEVNULL, capture_output=True, text=True)
    try:
        res = json.loads(r.stdout)
    except ValueError:
        sys.exit(f"run.py: keine JSON-Ausgabe (exit {r.returncode}): {r.stderr.strip()[:500]}")
    sid = res.get("session_id", "")
    print(f"session: {sid}  cost: {res.get('total_cost_usd')}  denials: {len(res.get('permission_denials', []))}")
    for d in res.get("permission_denials", []):
        print(f"  denied: {d.get('tool_name')} {json.dumps(d.get('tool_input'), ensure_ascii=False)[:200]}")
    print()
    show(o.project, sid)


if __name__ == "__main__":
    main()
```

---
name: anja-veroeffentlichen
version: 0.8.0
description: >
  Veröffentlicht ein geprüftes und erprobtes Paket von AIbex AIBOS in einem Hub auf GitHub,
  Schritt für Schritt mit eigener Rückfrage: Repo anlegen, Zweig und Tag pushen, Topic,
  Index, Beschreibung, Probe gegen den Hub, Tag im Konzept-Repo. Verwenden bei
  "Paket veröffentlichen", "in den Hub", "neue Version veröffentlichen", "release".
---

# Paket veröffentlichen

Ein Skill der Assistentin Anja. **Jeder Schritt wirkt nach außen** und braucht eine eigene Rückfrage, auch wenn der User „veröffentliche" gesagt hat. Lies zuerst `@@Praxis/veroeffentlichen.md` und `@@Praxis/getaggte-staende.md`.

**Arbeitsweise:** Arbeite mit absoluten Pfaden und `git -C <repo>`, wechsle nie mit `cd`. Rufe `aibos` über den Weiterleiter auf: mit dem absoluten Pfad aus dem Block `<aibos-kernel-skills>` deines Master-Kontexts, als einzelnen Befehl ohne `cd`, `;`, `&&`, `|` oder Umleitung.

**Fragen:** Jede Frage mit Optionen stellst du mit dem Auswahlwerkzeug, nie als Liste im Text. In Claude Code lädst du es zu Beginn mit `ToolSearch` und `select:AskUserQuestion`, noch bevor du die erste Frage stellst, und rufst es dann für jede Frage mit Optionen auf. Eine nummerierte Liste derselben Form gibt es nur, nachdem ein Aufruf abgelehnt wurde (etwa headless) (`@@Praxis/rueckfragen.md`, R10).

## 1. Voraussetzungen

Prüfe und berichte, bevor du etwas vorschlägst:

- Prüfung mit deinem Skill `anja-pruefen` ohne offene Befunde; Arbeitsbaum committet.
- Probe und, nach deinem Workflow, die Abnahme (4.1–4.3) auf einem Release-Kandidaten bestanden, mit dem Abnahmebericht `@Plan/Report.md` ohne Befund zu diesem Kandidaten (`@@Praxis/probe-vor-veroeffentlichung.md`); fehlt etwas, sag das und empfiehl es.
- README in der Form der Endversion: `grep -n -i "beta\|PRERELEASE\|-rc[0-9]" <repo>/README.md`; jeder Treffer, der diese Version als Beta oder Kandidat beschreibt, ist ein Befund. Dann ist ein neuer Kandidat fällig, keine Änderung im Release-Commit (`@@Praxis/getaggte-staende.md`, T12).
- Lokaler Tag `v<version>` gleich `version` im Manifest und auf dem letzten Commit; nach einer Abnahme auf einem Kandidaten setzt ein eigener Commit (der auch `STATUS.md` entfernt) `version` im Manifest von `<x.y.z>-rc<n>` auf `<x.y.z>`, dann Tag anlegen (Plan, Rückfrage). Vor diesem Commit siehst du den Release-Commit der letzten Version an (`git -C <repo> show v<letzte> --stat`) und nennst im Plan, was er tat und was diesmal anders ist; blind übernimmst du ihn nicht. Einen vorhandenen Tag verschiebst du nie (`@@Praxis/getaggte-staende.md`, T4); passt er nicht, ist eine neue Version fällig.
- `gh auth status` angemeldet; Schreibrecht im Ziel-Hub (`gh api orgs/<owner>` bzw. `gh api repos/<owner>/<paket>` mit `permissions.push`).
- Gibt es das Repo schon (auch wenn der User es gerade selbst mit `gh repo create` angelegt hat): `git -C <repo> remote -v` vor dem ersten Push; zeigt `origin` auf SSH und ist kein Schlüssel eingerichtet, setzt du ihn nach Rückfrage auf HTTPS (`@@Praxis/veroeffentlichen.md`, V4). Danach zeigst du die Commits, die hinausgehen.
- Hub, Owner, Sichtbarkeit und Lizenz aus der Regel *AIBOS-Pakete — Vorgaben*; fehlt etwas, frage und biete an, die Regel zu ergänzen.
- Bei `type: kernel`: Begleitpakete, die die neue Version braucht (deren `requires.aibos` erst zu ihr passt), nennst du im Plan zuerst; sie werden vor oder mit dem Kernel veröffentlicht (`@@Praxis/veroeffentlichen.md`, V3). Die Liste holst du aus dem Hub (Repos mit Topic `aibos-package`, `gh`), nicht aus den Konzept-Workspaces, und zählst sie gegen den Hub; jedes Paket bekommt Kandidat und Endtag, auch eines in einem anderen Vault.

## 2. Plan

Zeige alle Schritte auf einmal als nummerierte Liste mit den Befehlen. Führe sie dann **einzeln** aus, jeden nach eigenem Ja. **Vor jedem Push** (Schritte 2, 3, 6, 8) zeigst du die Commits, die hinausgehen (`git -C <repo> log origin/<zweig>..<zweig>`), und nennst jeden, den du nicht selbst in dieser Session gemacht hast, mit einer eigenen Frage:

| # | Schritt | Befehl |
|---|---|---|
| 1 | Repo anlegen (nur bei der ersten Version); danach `origin` prüfen und, wenn er auf SSH zeigt und kein Schlüssel eingerichtet ist, auf HTTPS setzen, vor dem ersten Push | `gh repo create <owner>/<paket> --public\|--private --source <repo> --remote origin`, `git -C <repo> remote -v`, bei Bedarf `git -C <repo> remote set-url origin https://github.com/<owner>/<paket>` |
| 2 | Zweig pushen | `git -C <repo> push -u origin main` |
| 3 | Tag pushen; danach ist er endgültig | `git -C <repo> push origin v<version>` |
| 4 | Topic (beim Kernel `aibos-core`) | `gh repo edit <owner>/<paket> --add-topic aibos-package` |
| 5 | Beschreibung | `gh repo edit <owner>/<paket> --description "<description>"` |
| 6 | Index, falls der Hub `aibos-index` hat und das Paket neu ist oder sich `description` geändert hat | Klon von `<owner>/aibos-index`, Eintrag in `index.yaml`, Commit, Push |
| 7 | Probe gegen den Hub in einem frischen Testprojekt, zweimal: ohne Bereich (wie der Anwender nach dem README) und mit Bereich. Scheitert nur der Weg ohne Bereich, nennst du die Meldung als Hinweis an den Kernel und prüfst, ob das README den Befehl mit Bereich nennt; sonst ist eine neue Version fällig (`@@Praxis/veroeffentlichen.md`, V10) | `aibos --library <paket>`, `aibos --fetch <paket> --to <testprojekt> --plan`, `aibos --fetch "<paket>~=<x.y.z>" --to <testprojekt>` |
| 8 | Tag im Konzept-Repo auf dem Commit des Abnahmeberichts `@Plan/Report.md` (ohne Abnahme auf dem Memo der Veröffentlichung), annotiert mit Verweis auf den Commit im Paket-Repo; pushen | `git -C <konzept> tag -a <paket>-v<version> -m "…"`, `git -C <konzept> push origin <tag>` |
| 9 | Kopien in der Schublade `<konzept>/@/@!Ticket/` mit `adopted: <version>` und `status: aufgenommen` auf `status: erledigt` setzen, mit dem festen Befehl unter *Schublade* (erst `plan`, nach Ja `yes`); lokaler Commit „Erledigt: <n> Tickets zu <paket> <version>“, `<n>` aus der Zeile `erledigt:`; gibt es keine, entfällt der Schritt. Nichts nach außen | Befehl unter *Schublade*, `git -C <konzept> add @/@!Ticket`, `git -C <konzept> commit` |

Bei einer **neuen Version** eines schon veröffentlichten Pakets entfallen 1 und 4. Schritt 9 ist lokal, braucht aber wie jeder schreibende Schritt dein Ja nach dem Plan.

Lehnt der User einen Schritt ab, halte an und sag, welcher Stand jetzt draußen ist. Schlägt ein Schritt fehl, halte ebenfalls an; einen gepushten Tag bewegst du nie (`@@Praxis/getaggte-staende.md`, T4).

## Schublade

Fester Befehl für Schritt 9, als ein einzelner Bash-Aufruf, der Code in einfachen Anführungszeichen; `<konzept>` und `<version>` setzt du ein, als letztes Argument `plan` (nur zeigen) bzw. nach Ja `yes`. Er ändert nur die Zeile `status` von Kopien mit `adopted: <version>` und `status: aufgenommen`, auch bei Umlauten im Dateinamen:

```bash
python3 -I -c 'import pathlib,re,sys
root,ver,mode=sys.argv[1],sys.argv[2],sys.argv[3];n=0
for p in sorted(pathlib.Path(root).rglob("*.md")):
    t=p.read_text(encoding="utf-8")
    if re.search(r"^adopted: "+re.escape(ver)+r"(,|\s*$)",t,re.M) and re.search(r"^status: aufgenommen\s*$",t,re.M):
        n+=1;print(p.relative_to(root))
        if mode=="yes":p.write_text(re.sub(r"^status: aufgenommen\s*$","status: erledigt",t,count=1,flags=re.M),encoding="utf-8")
print(("erledigt: " if mode=="yes" else "plan: ")+str(n))' "<konzept>/@/@!Ticket" <version> plan
```

Eine Pipe mit `grep -l … | xargs` nimmst du dafür nicht: Auf macOS trennt `grep -Z` nicht mit Null, und Dateinamen mit Leerzeichen brechen (MAA, Memo 372).

## 3. Abschluss

Berichte: Repo-URL, Tag, Topic, Index, Ergebnis der Probe. Schlage ein Memo im Konzeptprojekt vor, das die Veröffentlichung festhält.

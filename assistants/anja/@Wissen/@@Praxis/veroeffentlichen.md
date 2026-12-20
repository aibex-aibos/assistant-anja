# Praxis — Veröffentlichen

Quellen: Spec v0.7.0 (bis v0.6.6 mit „aios“), 06 *Hubs*, *Index und Suche*, *Paketwechsel bei der Aktivierung*. AA-AIbex-AIOS, Memo 04 (Tags im Konzept-Repo); V0.4, Memos 28, 45, 46, 61, 62, 76; V0.6, Memos 77 (R4), 112, 113 (R9). MAA-Anja-AIOS-Expert, Memos 82 (F33, F34), 113.

Jeder Schritt ist nach außen wirksam und bekommt eine **eigene Rückfrage**.

| # | Schritt | Wie |
|---|---|---|
| V1 | Abnahme auf einem Release-Kandidaten bestanden, README schon in der Form der Endversion (*Getaggte Stände*, T12); Commit, der `version` im Manifest von `<x.y.z>-rc<n>` auf `<x.y.z>` setzt, getaggt mit `v<x.y.z>`; die Elemente tragen schon `<x.y.z>` | `git -C <repo> status`, Manifest lesen |
| V2 | Hub, Owner, Sichtbarkeit aus den Vorgaben des Users; sonst fragen. Öffentlich heißt: `aibos --fetch` braucht keine Anmeldung | Regel *AIBOS-Pakete — Vorgaben* |
| V3 | **Beim Kernel:** Begleitpakete, die die neue Version braucht (deren `requires.aibos` erst zu ihr passt), vor oder mit dem Kernel veröffentlichen; sonst bricht `aibos --activate` bei Usern ab oder findet keine passende Version | v0.6.0: Begleitpakete mit `<0.7` (V0.6, Memo 51) |
| V3a | **Liste der Begleitpakete aus dem Hub:** Für einen Kernel-Release holst du die Liste der Begleitpakete aus dem Hub (alle Repos mit Topic `aibos-package`), nicht aus den Konzept-Workspaces, und zählst sie vor dem ersten Kandidaten gegen den Hub. Jedes Paket der Liste bekommt einen Kandidaten und einen Endtag, auch eines, dessen Konzeptprojekt in einem anderen Vault liegt | `gh repo list <owner> --topic aibos-package --limit 200 --json name` |
| V4 | Repo im Hub anlegen, Name gleich dem Paketnamen; danach `origin` prüfen und, wenn er auf SSH zeigt und kein Schlüssel eingerichtet ist, auf HTTPS setzen, vor dem ersten Push | `gh repo create <owner>/<paket> --public --source <repo>`, `git -C <repo> remote -v`, `git -C <repo> remote set-url origin https://github.com/<owner>/<paket>`. `gh repo create … --source` setzt `origin` immer auf SSH; ohne eingerichteten Schlüssel stellst du ihn gleich danach auf HTTPS (AIBOS-Studio 0.1: dreimal, Memo 08, Ü2) |
| V5 | **Vor jedem Push** die Commits zeigen, die hinausgehen, nicht nur zählen; Commits, die nicht aus dieser Session stammen, nennen und fragen | `git -C <repo> log origin/main..main` |
| V6 | Zweig und Tag pushen | `git -C <repo> push -u origin main`, `git -C <repo> push origin v<x.y.z>` |
| V7 | Topic **`aibos-package`** setzen (beim Kernel `aibos-core`) | `gh repo edit <owner>/<paket> --add-topic aibos-package` |
| V8 | Eintrag in `aibos-index` des Hubs (`index.yaml`: `name`, `type`, `description`), falls der Hub einen Index hat | Commit und Push in `<owner>/aibos-index` |
| V9 | Beschreibung des Repos setzen (ein Satz, wie `description`) | `gh repo edit <owner>/<paket> --description "…"` |
| V10 | Probe gegen den echten Hub in einem frischen Testprojekt, **zweimal**: ohne Bereich, wie ein Anwender nach dem README holt, und mit Bereich `~=<x.y.z>`. Scheitert nur der Weg ohne Bereich, ist das ein Hinweis an den Kernel und eine Zeile im README, kein Halt | `aibos --library <paket>`, `aibos --fetch <paket> --to <testprojekt> --plan`, `aibos --fetch "<paket>~=<x.y.z>" --to <testprojekt>`. Anja 0.11.0: ohne Bereich Abbruch am Manifest von 0.4.0, mit Bereich geholt; README in 0.11.1 nachgeführt (MAA, Memos 371–373) |
| V11 | Tag `<paket>-v<version>` im Konzept-Repo auf dem Commit des Abnahmeberichts `@Plan/Report.md` (ohne Abnahme auf dem Memo der Veröffentlichung), mit Verweis auf den Commit im Paket-Repo; pushen (V5 gilt auch hier) | annotierter Tag |
| V12 | Ergebnis als Memo im Konzeptprojekt | — |

## Zu beachten

- Ab dem Push ist der Tag endgültig. Jede spätere Änderung, auch am README, ist eine neue Version: committen, Kandidat taggen, Probe, endgültig taggen, V5, V6, gegebenenfalls V8, V10, V11.
- **Warum V4 mit `remote -v`:** `--source` setzte `origin` bei Sandra auf SSH; ohne Schlüssel schlug der erste Push fehl (MAA, Memo 113).
- **Warum V5:** Andere Sessions schreiben im selben Repo mit; beim Push von AIBOS v0.6.1 ging ein fremder Commit unbemerkt mit (V0.6, Memo 112).
- Ein Repo im Hub ohne `manifest.yaml` ist kein Paket; `aibos --fetch` meldet es als ungültig.
- Ein Hub auf GitHub ist am besten eine Organisation; ein persönlicher Account lässt sich nicht umwandeln (V0.4, Memo 28).

# Praxis — Manifest und Versionen

Quellen: Spec v0.7.0 (bis v0.6.6 mit „aios“), 03 *Format eines Skills*, *Versionen*, *Assistenten*; 06 *`manifest.yaml`*, *Prüfung beim Holen*, *Versionen und Bereiche*, *Distributionen*; 07 *Paket `worker-<name>`*; ab v0.7.1 06 *Mods*, *Tickets*; Spec v0.8.0, 06 *`manifest.yaml`*, *Versionen und Bereiche*. AA-AIbex-AIOS, V0.7, Memos 75, 78; V0.4, Memos 19 (L5), 44 (X1), 70; V0.6, Memos 38, 50. MAA-Anja-AIOS-Expert, Memo 83 (F37). Pakete im Hub `aibex-aibos`.

## Manifest

```yaml
name: app-taschenrechner
version: 0.6.0
type: app
description: Programmierbarer RPN-Taschenrechner nach dem Vorbild des HP-15C mit lernenden Funktionstasten (Demo-App von AIbex AIBOS)
requires:
  aibos: ">=0.7,<0.8"
depends:
  skill-memo: "~=6.0"
contents:
  skills: [taschenrechner, taschenrechner-gui]
  knowledge: true
  gui: taschenrechner-gui
license: MIT
```

| # | Regel |
|---|---|
| M1 | Pflicht: `name`, `version`, `type`, `description` (ein Satz), `requires.aibos` |
| M2 | `requires.aibos` nach der AIBOS-Version, für die das Paket gebaut ist. Für AIBOS 0.8 bekommt **jedes neue Paket** `">=0.8,<1.0"`, für jeden Typ, auch ein bestehendes in seiner nächsten Minor-Version. Braucht es etwas aus 0.9 (etwa den Dialog-Stil oder `knowledge-guided-dialog` 0.5), bekommt es `">=0.9,<1.0"`. Die Obergrenze `<0.8` (`">=0.7,<0.8"`, `">=0.7.1,<0.8"`) behält nur ein Paket, das bei AIBOS 0.7 bleibt; das Beispiel oben ist so ein Stand für 0.7. Ein Paket mit einer Obergrenze unter der laufenden AIBOS-Version lässt sich nicht holen; `aibos --activate` stellt es auf seine Version für die neue AIBOS-Version um oder bricht ab (Spec 06, *Alter Schlüssel bis 0.8*; Praxis *Abhängigkeiten*). Bis 0.8 liest AIBOS auch den alten Schlüssel `requires.aios`. Vorabkennungen des Kernels zählen nicht (`0.8.0-rc1` gilt als `0.8.0`) |
| M3 | `contents` nennt jedes Element; jeder Name muss als Ordner vorhanden sein, sonst holt `aibos --fetch` das Paket nicht. `gui` muss in `skills` stehen; Elementnamen dürfen sich nicht wiederholen |
| M4 | Ein Assistent steht unter `contents.assistants`; seine privaten Skills (`assistants/<name>/@!Skill/`) stehen **nicht** in `contents.skills` |
| M5 | `depends` nur für Pakete, ohne die das Paket nicht läuft; `aibos` gehört nach `requires` (Praxis *Abhängigkeiten*) |
| M6 | `license` setzen, wenn Daten Dritter enthalten sind (`knowledge-orion`: CC-BY-4.0); sonst nach den Vorgaben des Users |
| M7 | Eine Mod (`type: mod`, ab 0.7.1) hat kein `contents` und kein `worker:`; der Typ bestimmt den Inhalt: Ordner `mod/` mit `mod/.claude-plugin/plugin.json` (`name` gleich `<name>`) und `mod/.claude-plugin/marketplace.json`, der die Mod als einziges Plugin nennt, dazu ihre Dateien (`hooks/`, Modul). Fehlt eine der beiden Dateien oder passt `name` nicht, holt AIBOS das Paket nicht. Ihr einziges Element heißt `mod`; Holen meldet sie nicht bei Claude Code an, das tut nur `aibos --mod install` (Spec 06 v0.7.1, *Mods*) |
| M7 | `contents.hooks` ist in v0.7 ohne Wirkung; `aibos --fetch` meldet ihn |
| M8 | `type` ist einer von `kernel`, `app`, `assistant`, `skill`, `knowledge`, `tutorial`, `distribution`, `worker`; `worker:` nur bei `type: worker` (Praxis *Arbeitspferde*), `kernel:` nur bei `type: distribution` (Praxis *Kernel, Distributionen und Tutorials*); `workers:` aus v0.4 wird abgelehnt |

## Versionen

| # | Regel | Beispiel |
|---|---|---|
| V1 | SemVer `MAJOR.MINOR.PATCH`; ein neues Paket beginnt mit `0.1.0` | `knowledge-orion` 0.1.0 |
| V2 | Jedes `SKILL.md` und `ASSISTANT.md` braucht eine gültige `version`, sonst wird das Element nicht registriert bzw. aufgelöst | — |
| V3 | Die Elemente in `skills/` und `assistants/` tragen die **Version des Pakets ohne Vorabkennung** (Konvention von AIbex; die Spec verlangt es nicht). Ein Element mit `0.3.0-rc1` verwirft AIBOS (Spec 03: `MAJOR.MINOR.PATCH`), und eine andere Kopie gewinnt still | `assistant-gaertner` 0.3.1 → `ASSISTANT.md` 0.3.1 |
| V4 | **Private Skills** eines Assistenten behalten ihre eigene Version und steigen nur bei eigener Änderung | `gaertner-gui` mit eigener Version in `assistant-gaertner` |
| V5 | Vor 1.0 darf jede Minor-Version brechen: Korrektur = Patch, neue Funktion oder Bruch = Minor | Taschenrechner 0.3.2 → 0.4.0 (Funktionstasten statt Kacheln) |
| V6 | Ohne Bereich geholt gilt unter 1.0 `~=0.Y.Z` (nur Patches derselben Minor-Version), ab 1.0 `~=X.Y`, jeweils von der höchsten Version, die zur Bindung passt (`requires.aibos`) | `app-taschenrechner` 0.1.0 → `>=0.1.0,<0.2.0` |
| V7 | Jede Änderung am Inhalt, auch ein Satz im Rollentext, ist eine neue Version | Astronom 0.1.0 → 0.2.0 für einen Satz (V0.4, Memo 27) |

## Eigene YAML-Formate

Legt ein Paket ein eigenes YAML-Format fest (etwa eine Definition `workflow.yaml`), meidet es die Wörter `yes`, `no`, `on`, `off` als Schlüssel und als ungequotete Werte. PyYAML folgt YAML 1.1 und liest sie als `True` bzw. `False`, und der Kernel liest Manifeste und andere Dateien mit PyYAML. Braucht ein Wert eines dieser Wörter, steht er in Anführungszeichen. Beispiel: In `knowledge-workflows` wurde der Schlüssel `on:` für Übergänge als `True` gelesen und in `events` umbenannt (KRW-Workflows, Memo 12, B1). `anja-pruefen` prüft das im Block *Eigene Formate*.

## Dateien im Paket-Repo

Das Paket-Repo enthält nur, was beim Ausrollen gebraucht wird: `manifest.yaml`, `README.md`, Lizenzdateien, die Elemente und, wenn es eines gibt, das Logo `logo/logo.png` (*Logo*). Einzige Ausnahme ist **`STATUS.md`** mit dem Stand eines freigegebenen Umsetzungsplans (Schritte mit ☐/☑ und Ergebnis), solange er läuft; jedes Vorhaben hat einen Umsetzungsplan, auch in der verkürzten Form; im Tag eines Release-Kandidaten sind alle Schritte ☑ (Workflow, 3.1; MAA, Memo 120, R18, R19; Memo 259, F86). Der Commit nach der Abnahme, der `version` auf `<x.y.z>` setzt, entfernt `STATUS.md`; sonst kommt es beim Holen in die Projekte der Anwender (MAA, Memo 138, B57). Memos, Notizen und Testdaten gehören ins Konzeptprojekt.

## Logo

Ein Paket darf ein Logo mitbringen, damit Oberflächen wie das AIBOS-Studio es anzeigen können (MAA, Memo 358; Konvention von iHux, noch nicht in der Spec von AIBOS 0.9).

| # | Regel |
|---|---|
| L1 | **Ort:** genau eine Datei `logo/logo.png` im Paket-Repo, neben `manifest.yaml`; kein Feld im Manifest. Beim Holen kommt sie mit dem ganzen Paket nach `@/@!Package/<paket>/logo/logo.png`; ins Wissen gerät sie nicht, weil nur `assistants/`, `skills/`, `knowledge/` ausgerollt werden |
| L2 | **Format:** PNG, quadratisch, mindestens 256 × 256 px, mit Alpha; ein nicht quadratisches Bild wird ohne Verzerrung auf eine transparente Fläche gesetzt, nicht beschnitten |
| L3 | **Optional:** Ein Paket ohne Logo ist kein Befund; ein Logo mit anderem Namen, Format oder Ort schon |
| L4 | **Quelle:** Das Original bleibt im Konzeptprojekt (`@Logo/`), im Paket liegt nur die fertige Datei |

Beispiel: `assistant-anja` 0.11.0, aus `@Logo/Anja-Realistisch.png` (1036 × 1044 px) als `logo/logo.png` (512 × 512 px, links und rechts transparent).

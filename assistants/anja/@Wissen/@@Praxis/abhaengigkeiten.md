# Praxis — Abhängigkeiten

Quellen: Spec v0.7.0 (bis v0.6.6 mit „aios“), 06 *`manifest.yaml`*, *Versionen und Bereiche*, *Resolver*, *Holen*, *Ausrollen*, *Vorrang*, *Paketwechsel bei der Aktivierung*. AA-AIbex-AIOS, V0.4, Memos 17, 21, 24 (H4), 26 (H5), 27, 74 (B8).

| # | Regel | Beispiel |
|---|---|---|
| B1 | `depends` **sparsam**: nur Pakete, ohne die das Paket nicht läuft. Was nur gut zusammenpasst, bleibt unabhängig und findet sich über die Kette | Astronom und `knowledge-orion` ohne `depends` |
| B2 | Bereiche mit `~=`: ab 1.0 `~=X.Y`, darunter `~=0.Y.Z` | `skill-memo: "~=6.0"` |
| B3 | `aibos` gehört nach `requires`, nie nach `depends` | `requires: {aibos: ">=0.8,<1.0"}` |
| B4 | Eine Abhängigkeit wird **zuerst im Hub des verlangenden Pakets** gesucht, dann in der Hub-Liste; zusammengehörige Pakete am besten im selben Hub | — |
| B5 | Ein gleichnamiges Paket in mehreren Hubs der Hub-Liste führt zum Abbruch mit Exit 3 und einer Rückfrage; Namen im eigenen Hub eindeutig halten | `skill-memo` in zwei Test-Hubs |
| B6 | Mit `--from <repo>` hat das Paket keinen Hub; seine Abhängigkeiten kommen aus der Hub-Liste. Bei mehreren Treffern die Abhängigkeit vorher mit vollem Namen holen | `aibos --fetch aibex-aibos/skill-memo`, dann `--from` |
| B7 | Abhängigkeiten werden **ganz** ausgerollt (`only` gilt nur für Pakete aus `packages:`) und immer in dasselbe Projekt geholt wie das verlangende Paket | — |
| B8 | Kein Backtracking: Erfüllt keine Version alle Bereiche, bricht der Resolver mit den Konflikten ab. Enge Bereiche (`==`) in `depends` vermeiden (Ausnahme: Distributionen) | — |
| B9 | Zwei Pakete mit Elementen gleichen Namens im selben Masterspace sind ein Fehler; Elementnamen über Pakete hinweg eindeutig wählen | — |

## Prüfen vor dem Veröffentlichen

- Jede Abhängigkeit gibt es mit passender Version im Ziel-Hub (`aibos --library <paket>`).
- Die Probe holt in ein leeres Testprojekt, damit fehlende Abhängigkeiten nicht von Paketen darüber verdeckt werden.
- **Vorabversionen erfüllen keinen Bereich** ohne Vorabkennung: `~=0.1.0` nimmt `0.1.0-rc1` nicht (Spec 06, *Versionen und Bereiche*). Ist eine Abhängigkeit noch nicht veröffentlicht, setzt du ihren endgültigen Tag lokal (Praxis *Getaggte Stände*, T10).
- **„no version fulfils the ranges“** im `--plan`: Lies die Bereiche, die die Meldung nennt, und woher sie kommen (`packages:`, `depends`, Distribution), bevor du etwas änderst.
- **Distribution mit `==`:** Legt eine Distribution an einer Vault-Root das Paket mit `==` fest (`required_by` in `lock.yaml`), ist eine neue Distribution ein eigener Schritt vor dem Upgrade; der Bestandslauf und die Skizze nennen ihn. Beispiel: `distribution-capricorn` 0.11.0 hielt `assistant-anja ==0.5.0` fest (MAA, Memos 188, 199: B67).

- **Verweis statt Abschrift:** Pfade und Formate einer Abhängigkeit (Schublade, Dateinamen, Felder) nennt ein Paket per Verweis auf deren Spec mit Version, z. B. „Schublade nach Spec 02 von `skill-ticket` 0.2.1“, nicht wörtlich; sonst veraltet die Abschrift mit der nächsten Version der Abhängigkeit (MAA, Memo 353: V33; B99).

## Paketwechsel bei der Aktivierung

`aibos --activate v<version> <vault-root>` prüft für alle Projekte des Vaults, ob die geholten Pakete mit dem neuen Kernel laufen (`requires.aibos`), und stellt sie im selben Plan auf die höchste passende Version um; der Plan zeigt das unter `packages for AIBOS <version>` mit allen Unterschritten. Gibt es keine passende Version, bricht die Aktivierung ab, bevor etwas geschieht. Ein Paket braucht deshalb vor einer neuen Kernel-Version eine Version mit passender Obergrenze (Praxis *Veröffentlichen*, V3).

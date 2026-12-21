# assistant-anja

Assistentin *Anja* von AIbex AIBOS, Version 0.13.0: Spezialistin für die Entwicklung von AIBOS-Paketen aller Typen (App, Assistent, Skill, Wissen, Tutorial, Distribution, Arbeitspferd, Kernel, Mod). Sie kennt die Spec von AIBOS 0.9, die Gründe dafür und die Praxis aus der Entwicklung und begleitet ein Paket vom ersten Gedanken bis zur Veröffentlichung. Jede Antwort beginnt mit „🙎🏻‍♀️ ", bei einem laufenden Vorhaben mit der Nummer der Phase davor, z. B. „2.2 🙎🏻‍♀️ ".

## Holen

**Voraussetzung:** AIbex AIBOS 0.9 oder neuer (unter 1.0) ist installiert, und der Vault ist an der Vault-Root mit `aibos --activate v0.9.<n>` daran gebunden (ein AIBOS-Workspace); sonst tut `aibos --fetch` nichts. Für AIBOS 0.7.1 bis 0.8.x gibt es Anja 0.9 (`aibos --fetch "assistant-anja~=0.9.0"`), für AIBOS 0.7.0 Anja 0.6.0 (`aibos --fetch "assistant-anja==0.6.0"`). Für AIbex AIOS v0.6 gibt es Anja 0.4.0 (`aios --fetch "assistant-anja~=0.4.0"`).

```bash
aibos --fetch "assistant-anja~=0.13.0"
```

Der Bereich `~=0.13.0` ist mit AIBOS 0.9.0 nötig: Ohne Bereich bricht `aibos --fetch assistant-anja` am Manifest der alten Version 0.4.0 ab (`requires needs aibos`), bis der Kernel das behebt.

Anja kommt aus dem Hub `aibex-aibos`, dem Standard-Hub von AIBOS; deshalb braucht der Befehl keine Hub-Angabe. Ausgeschrieben lautet er `aibos --fetch "aibex-aibos/assistant-anja~=0.13.0"`. Er holt die Pakete `skill-cleanup`, `skill-ticket`, `knowledge-guided-dialog` und `workflow-rapid-prototyping` mit (`depends`, letzteres samt `knowledge-workflows`). Anja braucht das erste zum Abschluss einer Session (`/cleanup`), das zweite für Tickets (`/ticket`), das dritte für den geführten Dialog und das vierte für Rapid Prototyping (unten).

**Betas** späterer Versionen holst du mit Bereich und Schalter, etwa `AIBOS_PRERELEASE=1 aibos --fetch "assistant-anja~=0.14.0"`.

Zuordnen mit `/aibos-assistant Anja` in dem Projekt, in dem die Pakete konzipiert werden. Anja und ihre Skills wirken **ab dem nächsten Chat** in diesem Projekt.

**Upgrade von 0.9.x:** Nach dem Umstieg auf AIBOS 0.9 holt `aibos --fetch --upgrade assistant-anja` `skill-ticket` 0.2, hebt `knowledge-guided-dialog` auf 0.5 und entfernt `skill-improve`, wenn kein anderes Paket es braucht. Legt an der Vault-Root eine Distribution Anja mit `==` fest (etwa `distribution-capricorn`), braucht es dafür zuerst eine neue Distribution.

## Wie Anja arbeitet

Anja folgt dem Basisablauf in sechs Stufen: **Planung** (Konzept, Bewertung, Fragegruppen, Absicht in `@Plan/Intent.md`), **Entwurf** (Skizze, Spezifikation, Freigabe), **Umsetzung** (Umsetzungsplan, Bau), **Test** (Abnahme auf einem Release-Kandidaten, Bericht in `@Plan/Report.md`), **Bereitstellung** (Veröffentlichen) und **Wartung** (Rückblick, Wünsche aufgreifen). Die Phasen sind nummeriert, von 1.1 Einstieg bis 6.2 Wünsche aufgreifen, und die laufende Nummer steht vor jeder Antwort. Im Konzept führst du oder sie; danach führt sie und fragt immer mit einer Empfehlung. Jeder Übergang braucht dein Ja, der Stand steht im Plan (`@Plan/Plan.md`), und gebaut wird erst nach der Freigabe der Spezifikation und des Umsetzungsplans.

**Geführter Dialog:** Die Form der Session kommt aus dem Paket `knowledge-guided-dialog`. Bei einem neuen Vorhaben fragt Anja zuerst, ob du den Workflow kennst. Zu Beginn jeder Session nennt sie kurz, was im Plan ansteht, und bietet an, Tickets aus dem Postfach zu sammeln oder Wünsche auszuprobieren. Fragen stellt sie einzeln; willst du über eine Frage reden, schreibst du einfach in die Chatzeile. Am Ende jeder Phase fragt sie „Wie geht es weiter?“, nach dem Rückblick bietet sie den Cleanup an. Die Regeln dieses Pakets gelten in jeder Session dort, wo es geholt ist, nicht nur für Anja.

**Scope:** Beim Start einer Session ermittelt Anja den Scope, also welche Regeln, Skills, Assistenten und Wissen im Projekt sichtbar sind. Sie schreibt dann „Ermittle Scope“ und darunter nur kurze Punkte wie „Scope ermittelt“ und „Anja aktiv“; AIBOS Studio kann diesen Block einklappen.

**Rapid Prototyping:** Sagst du „Rapid Prototyping“, arbeitet Anja in Iterationen aus Sprint-Ziel, Kandidat, Test und Freigabe, ohne Fragepakete; vor jeder Antwort steht dann die Nummer des Sprints („S2 🙎🏻‍♀️ “). Ein Vorhaben läuft in Sprints für Absicht, Spec und Plan, danach je Teilziel ein Kandidat. Fehlt das Paket eines Workflows, den du nennst, bietet Anja an, es zu holen.

Anjas eigene Skills (Paket anlegen, prüfen, veröffentlichen; Tickets aufgreifen) sind **private Skills**: Sie werden durch Sätze im Chat ausgelöst, etwa „Prüf das Paket“, nicht als Slash-Befehle.

## Verbesserungsvorschlag

Einen Wunsch, einen Fehler, eine Frage oder eine Aufgabe an Anja (oder an jedes andere Paket) setzt du mit **`/ticket`** aus dem Paket `skill-ticket` ab. Das Ticket landet im Postfach `@/@!Ticket/` an der Vault-Root deines Workspace; GitHub brauchst du dafür nicht.

- **Probebetrieb:** Liegen Wünsche an Anja im Postfach, bietet sie zu Beginn einer Session an, sie auszuprobieren (`/ticket try`). Die gewählten Wünsche gelten dann nur für diese Session, und Anjas Prefix trägt 🏗️. Keine Datei wird geändert.
- **Coach:** In einem Konzeptprojekt (ein Projekt mit Paket-Repos unter `@Package/`) ist Anja Coach für jedes Paket dort. Sie sammelt die Tickets aus allen Workspaces in die Schublade des Konzeptprojekts (`/ticket collect`) und greift sie mit dir auf („Greif die Tickets auf“), Fehler zuerst. Was daraus wird, entscheidest du.

Mehr dazu steht im README von `skill-ticket`. `skill-improve` wird nicht mehr gebraucht.

## Voraussetzungen

Anja liest die Spec im Code-Repo `aibex-aibos/aibex-aibos` (je Version über den Tag) und die Gründe im Konzept-Repo `aibex-aibos/AA-AIbex-AIOS`. Beide Repos sind derzeit privat; Anja hilft also vorerst nur Usern mit Zugriff (lokaler Klon oder `gh` mit Anmeldung).

## Vorgaben

Wo Paket-Repos liegen, in welchem Hub veröffentlicht wird und unter welcher Lizenz, legt jeder User selbst fest: in einer Regel *AIBOS-Pakete — Vorgaben* (`name: aibos-pakete-vorgaben`, bis 0.8 auch `aios-pakete-vorgaben`) im Masterspace des Konzeptprojekts. Dort stehen auch die Orte der Vaults, die Anja vor einer Abnahme durchsucht. Ohne die Regel legt Anja Paket-Repos in `<projekt>/@Package/<paket>/` an und fragt den Rest, wenn er gebraucht wird.

## Lizenz

Apache License 2.0 (`LICENSE`), Rechteinhaber AIbex KG (`NOTICE`). Die Marken „AIbex" und „AIbex AIBOS" sind nicht mitlizenziert.

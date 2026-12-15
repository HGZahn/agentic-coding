---
name: correct
description: Fehler, die Agenten in diesem Repo wiederholen, unmöglich machen statt sie erneut aufzuschreiben. Für „correct“, „schon wieder derselbe Fehler“ und nach jeder Korrektur von Hannes, die es schon gab.
disable-model-invocation: true
metadata:
  source: pstack by Lauren Tan, MIT
---

# Correct

Jeder Mitwirkende ist ein Agent, der nur seine offenen Dateien sieht, das nächste Beispiel kopiert und den kürzesten Weg nimmt, der kompiliert.

1. **Fehlerklassen finden:** letzte Commits, Reverts, `AGENTS.md`, Kommentare mit Umgehungen, Hannes' Meldungen. Eine Klasse zählt ab dem zweiten Mal.
2. **Auf höchster Ebene beheben, die trägt:**
   - Struktur: ein Besitzer je Zustand, ein Weg je Aufgabe, alte Wege und toter Code weg.
   - Typen und gdlint oder ein Check in `mise run check`, dessen Fehlermeldung die richtige Datei oder Funktion nennt.
   - Ein Test in `mise run test`, der Verhalten prüft, nicht Innereien.
   - Erst zuletzt Text in `AGENTS.md`, nur für Urteilsfragen.
3. **Beweisen:** jeder neue Check schlägt an einem echten früheren Fehler an. Je Klasse ein Commit.
4. **Tabelle** in `AGENTS.md`: Regel und was sie erzwingt. Steht eine Regel schon da und nichts erzwingt sie, ist es eine Wiederholung: in derselben Änderung höher beheben. Regeln streichen, deren Fehler nicht mehr passieren kann.

Antwort: je Klasse Beleg, gewählte Ebene und warum keine höhere ging.

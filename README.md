# Random Picker

Zwei kleine Entscheidungshelfer. Jeder ist eine einzelne HTML-Datei ohne Abhängigkeiten — anklicken, läuft offline.

| | |
|---|---|
| [`index.html`](index.html) | **Zufallsrad** — Optionen eintragen, Rad drehen, Ergebnis. |
| [`kugelbahn/index.html`](kugelbahn/index.html) | **Kugelbahn** — Notizblock ausfüllen, jede Zeile wird zu einer Kugel und rasselt durch ein Neon-Pinfeld nach unten. |

## Zufallsrad

- Beliebig viele Optionen (Enter oder `+`), einzeln oder alle löschen
- Rad zeichnet sich neu, Farben und Prozentanzeige passen sich an
- Klick auf „Drehen" oder aufs Rad: 5–8 Umdrehungen, sanftes Ausrollen

## Kugelbahn

- Bis zu 24 Zeilen, eine Kugel pro Zeile (Strg+Enter startet auch)
- Kugeln prallen an jedem Pin zufällig ab, laufen durch den Trichter und kommen einzeln unten raus
- Erste Kugel gewinnt, darunter die vollständige Platzierung
- Funken an jedem Kontakt, Leuchtspuren, Schockwellen, Screenshake und eine Explosion für den Sieger
- Erste Kugel nach ~1,45 s unten, letzte nach ~2,8 s

## Zufall

Beide ziehen die Entscheidung vor der Animation per `crypto.getRandomValues()`, mit abgeschnittenem
Modulo-Bias — jede Option hat exakt 1/n Chance. Das Rad dreht danach nur noch dorthin, wo das
Ergebnis feststeht; die Kugelbahn visualisiert eine vorher gezogene Fisher-Yates-Permutation.
Die Ankunftszeit einer Kugel hängt allein von ihrem Rang ab, damit die Reihenfolge am Ausgang
immer zur angezeigten Platzierung passt.

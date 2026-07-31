# Zufallsrad

Ein Rad zum Drehen — Optionen eintragen, drehen, Ergebnis. Eine einzelne HTML-Datei, keine Abhängigkeiten, läuft offline.

## Benutzen

`index.html` doppelklicken. Fertig.

## Funktionen

- Beliebig viele Optionen eintragen (Enter oder `+`), einzeln oder alle löschen
- Rad zeichnet sich automatisch neu, Farben und Prozentanzeige passen sich an
- Klick auf „Drehen" oder aufs Rad startet den Dreh (5–8 Umdrehungen, sanftes Ausrollen)

## Zufall

Der Gewinner wird vor der Animation per `crypto.getRandomValues()` gezogen, mit abgeschnittenem
Modulo-Bias — jede Option hat exakt 1/n Chance. Das Rad dreht danach nur noch dorthin, wo das
Ergebnis bereits feststeht.

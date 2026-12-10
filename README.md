# Emils Baustelle

Lernspiel für Kleinkinder (ca. 2–4 Jahre) mit Bagger Bruno. Läuft als installierbare PWA auf Android, komplett offline.

## Ablauf einer Session (5–10 Minuten)
1. Bruno begrüßt das Kind und zeigt, was heute gebaut wird (das Bauwerk erscheint blass als Ziel).
2. 3 Stationen (einstellbar 2–4) mit je einem Mini-Spiel. Nach jeder Station wächst das Bauwerk.
3. Am Ende fährt Bruno in seine Garage und schläft. Das Bauwerk kommt in die Sammlung.
4. Tageslimit (Standard 2 Sessions). Danach schläft Bruno bis morgen.

## Mini-Spiele
| Spiel | Lernziel | Stufen |
|---|---|---|
| Ausgraben | Wischen, Ursache–Wirkung, Wortschatz (16 Fundstücke) | 3 |
| Kipper beladen | Eins-zu-eins-Zuordnung, Zahlwörter 1–5 | 4 |
| Farben sortieren | Rot, Blau, Gelb, Grün | 3 |
| Groß & klein | Größen vergleichen, später mit „mittel“ | 3 |
| Formen-Baugrube | Kreis, Viereck, Dreieck, Stern. Die Farbhilfe fällt später weg | 4 |
| Welches Fahrzeug? | Bagger, Kipper, Walze, Betonmischer, Kran, Radlader | 4 |
| Wo ist Mimi? *(ab 3)* | in, auf, unter, neben | 3 |
| Was kommt zuerst? *(ab 3)* | Reihenfolge, Abläufe | 2 |
| Memory | Merkfähigkeit, Fahrzeugnamen. Auf Stufe 1–2 liegen die Karten erst offen zum Einprägen | 4 |

## Didaktik
- **Jede Aufgabe doppelt:** gesprochen und als Auftragskarte (Bild). Tippen auf die Karte oder 🔊 wiederholt den Satz.
- **Vorzeigen:** Bei neuen Spielen zeigt eine Geister-Hand die erste Aufgabe vor.
- **Fehlerloses Lernen:** kein „Falsch“-Ton. Ein falsches Teil rutscht zurück, nach 2 Versuchen leuchtet das richtige Ziel und die Hand zeigt es.
- **Selbstanpassend:** 3× in Folge auf Anhieb richtig → nächste Stufe. Häufen sich Fehler → eine Stufe zurück.
- **Bedienung:** Ziehen ODER erst das Teil antippen, dann das Ziel. Große Zielflächen, kein Zeitdruck, keine Texte.
- **Nur dezente Geräusche**, keine Musik.

## Elternbereich
Zahnrad auf dem Startbildschirm **2,5 Sekunden halten**. Dort einstellbar:
- Name des Kindes, Anzahl und Länge der Stationen, Höchstdauer, Sessions pro Tag, „+1 Session heute“
- Spiele an/aus, Stufe je Spiel, Statistik (Aufgaben, Anteil auf Anhieb richtig)
- Vorlese-Stimme, Tempo, Tonhöhe, Lautstärke der Geräusche, Vibration
- **Eigene Stimme aufnehmen:** jeden Satz einzeln mit Mamas oder Papas Stimme. Aufnahmen bleiben auf dem Gerät (IndexedDB).

Eine laufende Session beendest du mit dem Haus-Symbol oben links (**1,5 Sekunden halten**) oder mit der Zurück-Taste.

## Installation (Android)
GitHub Pages öffnen → Chrome-Menü ⋮ → „App installieren“. Tipp: Mit „App anpinnen“ in den Android-Einstellungen kann das Kind die App nicht verlassen.

## Technik
- `index.html` – komplette App (Vanilla JS, eigene SVG-Grafiken, Web Audio, Sprachausgabe des Systems)
- `manifest.webmanifest`, `sw.js` (HTML network-first, Rest cache-first), `icons/`
- Bei Updates `VERSION` in `sw.js` hochzählen.
- Test-Parameter: `?test=farben&level=2` startet ein einzelnes Spiel, `?fast` überspringt Wartezeiten.

## Legende
| Abkürzung | Bedeutung |
|---|---|
| PWA | Progressive Web App (installierbare Web-App) |
| SVG | Scalable Vector Graphics (Vektorgrafik) |
| JS | JavaScript |
| HTML | Hypertext Markup Language |
| IndexedDB | Datenbank im Browser, speichert die Aufnahmen lokal |

# Glühwein-Kasse

Mobiler Kassenrechner mit Summe, Gegeben und Rückgeld.

## Dateien

| Datei | Inhalt | Ändern? |
|---|---|---|
| `preisliste.json` | Artikel, Preise und Fußnote | Ja |
| `index.html` | Die Kasse selbst | Für Preise und Artikel nicht nötig |
| `README.md` | Diese Anleitung | Bei Bedarf |

Alle Dateien liegen im Hauptverzeichnis des Repositorys.

## Preisliste bearbeiten

1. Repository auf GitHub öffnen.
2. Die Datei `preisliste.json` anklicken.
3. Auf das **Stift-Symbol** (Bearbeiten) klicken.
4. Änderung vornehmen.
5. Auf **Commit changes** klicken und direkt in den Branch `main` speichern.
6. Ein paar Minuten warten (die Veröffentlichung kann bis zu 10 Minuten dauern), dann die Kasse neu laden.

## Aufbau der Datei

Gekürztes Beispiel:

```json
{
  "hinweis": "* Schuss: Amaretto, Weinbrand oder Rum",
  "artikel": [
    { "name": "Glühwein", "preis": 3.50 },
    { "name": "mit Schuss*", "preis": 1.00 }
  ]
}
```

- `hinweis`: Fußnote unter der Artikelliste. Mit `""` bleibt sie leer.
- `artikel`: Liste aller Artikel. Die Reihenfolge hier ist die Reihenfolge in der Kasse.
- `name`: Bezeichnung des Artikels.
- `preis`: Preis in Euro.

## Preis ändern

Nur die Zahl hinter `"preis":` ändern.

Vorher:

```json
{ "name": "Glühwein", "preis": 3.50 },
```

Nachher:

```json
{ "name": "Glühwein", "preis": 4.00 },
```

## Artikel umbenennen

Nur den Text zwischen den Anführungszeichen hinter `"name":` ändern.

```json
{ "name": "Winzerglühwein", "preis": 3.50 },
```

## Artikel hinzufügen

Eine neue Zeile an der gewünschten Stelle einfügen. `Punsch` ist hier nur ein Beispiel.

```json
{ "name": "Glühwein", "preis": 3.50 },
{ "name": "Punsch", "preis": 2.50 },
{ "name": "Kakao mit Sahne", "preis": 3.00 },
```

## Artikel entfernen

Die komplette Zeile des Artikels löschen. Danach die Kommas prüfen.

## Regeln

| Richtig | Falsch | Grund |
|---|---|---|
| `"preis": 3.50` | `"preis": 3,50` | Dezimalstellen mit Punkt |
| `"preis": 3.50` | `"preis": "3.50"` | Preis ohne Anführungszeichen |
| `"preis": 3.50` | `"preis": 3.50 €` | Kein Euro-Zeichen |
| `"name": "Wasser"` | `"name": Wasser` | Namen in Anführungszeichen |

- Zwischen zwei Artikeln steht ein Komma.
- Nach dem **letzten** Artikel steht **kein** Komma.
- Nur gerade Anführungszeichen `"` verwenden, keine typografischen wie `„ “`.
- Die Klammern `{ }` und `[ ]` nicht löschen.

## Nach jeder Änderung testen

1. Kasse neu laden.
2. Geänderte Namen und Preise prüfen.
3. Eine Testbestellung eingeben und die Summe nachrechnen.

**Wichtig:** Nach einer Änderung der Artikel oder Preise beginnt die Kasse mit einer leeren Bestellung. Deshalb nicht mitten im Kassieren ändern.

## Fehlerbehebung

| Problem | Lösung |
|---|---|
| „Die Preisliste konnte nicht geladen werden“ | Kommas, Anführungszeichen, Klammern und Preise prüfen. Die Meldung nennt meist die fehlerhafte Stelle (auf Englisch) oder den Eintrag. |
| „Datei nicht gefunden (404)“ | Die Datei muss genau `preisliste.json` heißen und neben `index.html` liegen. |
| Alte Preise werden angezeigt | Ein paar Minuten warten und neu laden. |
| Nichts geht mehr | In GitHub bei `preisliste.json` auf **History** gehen, die letzte funktionierende Version öffnen und ihren Inhalt wieder einfügen. |

## Lokal öffnen

Ein Doppelklick auf `index.html` reicht in der Regel nicht, weil Browser das Nachladen der Preisliste dabei meist blockieren. Die Kasse über die Webadresse (z. B. GitHub Pages) öffnen.

# Testfälle

Maschinenlesbare Testfälle im YAML-Format. Wer das Protokoll oder die Fahrtanfrage selbst umsetzt, kann seine Umsetzung daran prüfen.

| Datei | Inhalt | Stand im Prototyp |
|---|---|---|
| [fahrtanfrage-zustaende.yaml](fahrtanfrage-zustaende.yaml) | erlaubte und verbotene Übergänge der Fahrtanfrage | umgesetzt |
| [fahrtanfrage-regeln.yaml](fahrtanfrage-regeln.yaml) | Regeln beim Anlegen, Bestätigen und Freigeben | umgesetzt |
| [protokoll-ablaeufe.yaml](protokoll-ablaeufe.yaml) | Abläufe des Zusageprotokolls über mehrere Abschnitte | spezifiziert, siehe [../docs/umsetzungsstand.md](../docs/umsetzungsstand.md) |

## Aufbau

Zustandsfälle:

```yaml
- von: <Zustand>
  ausloeser: <Aufruf>
  nach: <Zustand>      # bei erlaubt: true
  erlaubt: true | false
```

Ablauffälle:

```yaml
- id: <Kennung>
  titel: <Kurzbeschreibung>
  gegeben: <Ausgangslage>
  wenn: <Ereignisse in Reihenfolge>
  dann: <erwartetes Ergebnis>
```

Zeiten in Ablauffällen sind relativ zur Abfahrt angegeben (`T-30min`). Fristen tragen Namen statt Zahlen (`antwortfrist`), weil Version 0.1 des Protokolls keine Werte festlegt.

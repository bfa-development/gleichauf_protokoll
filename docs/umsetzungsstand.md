# Umsetzungsstand

Diese Seite trennt, was der Prototyp umsetzt, von dem, was bisher nur in [zusageprotokoll.md](zusageprotokoll.md) spezifiziert ist.

## Umgesetzt im Prototyp

| Funktion | Umsetzung |
|---|---|
| Barrierefreie Verbindungssuche | Routing über OpenTripPlanner 2 auf dem Soll-Fahrplan der Region, mit Bedarf des Fahrgasts als Parameter. Gerechnet wird mit dem ungünstigsten Fall, nicht mit dem günstigsten |
| Reisekette in Schritten | Ankunft an der Station, Weg zum Steig, Einstieg, Fahrt, Ausstieg, Umstiegsweg, Weg zum Ausgang, je Schritt mit Hinweisen zu Hindernissen |
| Wege in Stationen | Erhebung vor Ort mit dem Erhebungswerkzeug: Wege, Treppen, Aufzüge, Rampen, Ebenen, Engstellen. Export als GTFS |
| Meldungen der Fahrgäste | Hindernis an Halt, Steig, Weg, Einrichtung oder Verbindung melden; die Meldung wirkt im Routing nach ihrer Verlässlichkeit |
| Fahrtanfrage | Hilfe anfragen für eine gewählte Verbindung, die an einer Hilfestation beginnt, endet oder dort umsteigt. Hilfestation im Prototyp: Bahnhof Mühldorf. Dort wurden Fahrten getestet |
| Bearbeitung im Betrieb | Betriebswerkzeug: Hindernisse abarbeiten, freigeben oder mit Begründung ablehnen, Vermerke zu Verspätung und Änderung, abschließen |
| Bestätigung und Storno | Fahrgast bestätigt die freigegebene Fahrt oder storniert |
| Anonyme Nutzung | kein Konto; zufällige Kennung, im Server nur als gesalzener Hash; die Adresse des Aufrufers erreicht den Server nicht |
| Wiederholbare Aufrufe | Meldung und Fahrtanfrage mit Vorgangskennung des Clients, kein doppelter Datensatz |
| Löschung | Fahrtanfragen samt Bedarf und Reisekette nach 30 Tagen |

## Spezifiziert, im Prototyp noch nicht umgesetzt

| Element des Protokolls | Stand im Prototyp |
|---|---|
| Anfrage und Zusage je Abschnitt und Betreiber | eine Fahrtanfrage je Reise, bearbeitet im Betriebswerkzeug für eine Station |
| Antwortfrist und Zustand `verfallen` | keine Frist; eine unbeantwortete Anfrage bleibt offen |
| Vormerkung mit Haltefrist | nicht umgesetzt |
| Automatische Ersatzkette | nicht umgesetzt; bei Ablehnung sucht der Fahrgast neu |
| Storno mit Quittung des Betriebs | Storno des Fahrgasts wird gespeichert und im Betriebswerkzeug sichtbar, eine Quittung gibt es nicht |
| Kontingent der Rollstuhlplätze je Fahrt | nicht umgesetzt; begrenzt ist nur die Zahl der Anfragen je Fahrgast und Tag |
| Kanäle `bordsystem`, `leitstelle`, `fahrgast_telefon` | umgesetzt ist der Kanal `betriebswerkzeug` |
| Echtzeit (Verspätung, Ausfall, Aufzugsstatus) | nicht angebunden; Verspätung und Änderung trägt der Betrieb als Vermerk ein |
| Frage nach der Fahrt | nicht umgesetzt |
| Auswertung nicht zustande gekommener Fahrten | nicht umgesetzt |

## Zuordnung der Zustände

Die Fahrtanfrage des Prototyps ist die Vorstufe des Protokolls für den Fall einer Station und einer bearbeitenden Stelle.

| Prototyp (Fahrtanfrage) | Protokoll (Abschnitt) |
|---|---|
| `eingereicht`, `inPruefung` | `angefragt` |
| `freigegeben` | `zugesagt` |
| `bestaetigt` | `zugesagt`, vom Fahrgast bestätigt |
| `abgelehnt` | `abgelehnt` |
| `storniert` | `storniert`, ohne Quittung |
| `abgeschlossen` | `erfuellt` |

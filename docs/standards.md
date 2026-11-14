# Datenquellen, Standards, Deutschland-Stack

## 1. Datenquellen

| Quelle | Inhalt | Format | Lizenz |
|---|---|---|---|
| Münchner Verkehrs- und Tarifverbund (MVV), GTFS-Gesamt | Soll-Fahrplan Bahn und Bus der Region, mit amtlichen Haltestellenkennungen | GTFS | CC BY, Namensnennung MVV mit Abrufdatum |
| OpenStreetMap, Auszug Oberbayern | Wege, Straßen, Zugänge | OSM PBF | ODbL 1.0, Namensnennung „© OpenStreetMap-Mitwirkende“ |
| Eigene Erhebung vor Ort | Wege, Ebenen und Einrichtungen in Stationen | GTFS Pathways | nicht veröffentlicht; Abzug als GTFS für den Aufgabenträger |
| Meldungen der Fahrgäste | Hindernisse | eigenes Modell | nicht veröffentlicht, Auswertung nur zusammengefasst |

Schlüssel für Halte und Steige ist die DHID des zentralen Haltestellenverzeichnisses (DELFI). Damit lässt sich jeder Datensatz mit den bundesweiten Fahrplan- und Haltestellendaten verbinden.

## 2. Genutzte Standards

| Standard | Verwendung |
|---|---|
| GTFS | Fahrplan einlesen; Erhebung als `pathways.txt`, `levels.txt`, `stops.txt` ausgeben |
| DHID (zentrales Haltestellenverzeichnis, DELFI) | Kennung aller Halte und Steige |
| NeTEx (CEN/TS 16614) | Vokabular für Bedarf (`UserNeed`) und Barrierefreiheit (`AccessibilityLimitation`, Werte ja, nein, unbekannt, teilweise) |
| Transmodel-Schnittstelle von OpenTripPlanner 2 | Verbindungssuche |
| JSON über HTTPS | alle Schnittstellen |
| JWT mit EdDSA (RFC 7519, RFC 8037) | Token der anonymen Kennung |
| Semver | Versionen aller Komponenten |

## 3. Standards, an die das Zusageprotokoll anschließt

| Standard | Rolle |
|---|---|
| VDV 459 | Muster Auftrag und Auftragsbestätigung im Bedarfsverkehr |
| TRIAS (VDV 431-2), Buchungsteil und Fahrzeugschnittstelle | Vormerkung, Storno, Assistenzbedarf mit Quittung |
| VDV 453 und 454 | Ist-Daten und Prognosen; für die Echtzeit vorgesehen, im Prototyp nicht angebunden |

## 4. Einordnung zum Deutschland-Stack

Der Prototyp nutzt keine Basiskomponente des Deutschland-Stacks. Das folgt aus dem Zuschnitt: Der Fahrgast bleibt anonym, es gibt kein Konto und damit keinen Anwendungsfall für eine staatliche Identität oder ein Postfach.

Zu den Kriterien des Deutschland-Stacks:

| Kriterium | Stand |
|---|---|
| Digitale Souveränität, Wechselfähigkeit | Protokoll, Schnittstellen und Datenmodell sind offen dokumentiert. Die Erhebung lässt sich jederzeit als GTFS abziehen. Ein Aufgabenträger kann den Anbieter wechseln oder das Protokoll selbst umsetzen |
| Interoperabilität | alle Funktionen über dokumentierte Schnittstellen; Kennungen und Vokabular aus den Standards der Branche (DHID, GTFS, NeTEx) |
| Offene Standards | siehe Abschnitt 2 |
| Betrieb | Container, eine Compose-Datei je Umgebung; PostgreSQL mit PostGIS, OpenTripPlanner 2; läuft bei jedem Anbieter, der Container betreibt |
| Vertrauenswürdigkeit | Datensparsamkeit im Entwurf: keine Konten, kein Standortverlauf, Löschfristen im Code |
| Offener Quellcode | offen ist diese Dokumentation; der Quellcode von Fahrgast-App, Server und Erhebungswerkzeug folgt, siehe [lizenzen.md](lizenzen.md) |

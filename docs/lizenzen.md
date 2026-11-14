# Lizenzübersicht je Komponente

## 1. Eigene Komponenten

| Komponente | Inhalt | Lizenz | Ort | Offen |
|---|---|---|---|---|
| Zusageprotokoll | Spezifikation v0.1 | CC BY 4.0 | dieses Repository | ja |
| Schnittstellen und Datenmodell | Dokumentation | CC BY 4.0 | dieses Repository | ja |
| Testfälle | maschinenlesbar, YAML | CC BY 4.0 | dieses Repository | ja |
| Referenzimplementierung der Protokollschicht | Zustände und Prüfregeln des Zusageprotokolls, Läufer für die Testfälle, Testserver zum Ausprobieren der Schnittstelle | EUPL 1.2 | dieses Repository | folgt bis 30.11.2026 |
| Fahrgast-App (iOS, Android) | Verbindung suchen, melden, Hilfe anfragen | EUPL 1.2, für Fahrgäste kostenlos | eigenes Repository | folgt, siehe Abschnitt 2 |
| Server | Halte, Routing, Meldungen, Fahrtanfragen | EUPL 1.2 | eigenes Repository | folgt, siehe Abschnitt 2 |
| Gateway | anonyme Identität, Mengenbegrenzung | proprietär | privates Repository | nein |
| Betriebswerkzeug | Bearbeitung der Fahrtanfragen | proprietär | privates Repository | nein |
| Erhebungswerkzeug | Erfassung der Wege in Stationen | EUPL 1.2 | eigenes Repository | folgt, siehe Abschnitt 2 |
| Datenaufbereitung und Betriebsdefinition | Zuschnitt der Daten, Container-Definitionen | proprietär | privates Repository | nein |

## 2. Was nicht offen ist und warum

Nicht offen sind Gateway, Betriebswerkzeug und Datenaufbereitung. Betrieb und Weiterentwicklung werden über ein Lizenzentgelt des Aufgabenträgers bezahlt, der den Nahverkehr vergibt. Dieses Entgelt setzt voraus, dass diese Teile beim Anbieter bleiben.

Die Fahrgast-App ist für Fahrgäste kostenlos und bleibt es. Der Quellcode von Fahrgast-App, Server und Erhebungswerkzeug wird unter EUPL 1.2 veröffentlicht, am 30.11.2026 oder sobald der Zugang zu openCode.de besteht. Die Software wird in der Erprobungsphase noch angepasst.

Offen ist, was ein anderer zum Anschließen oder zum Nachbauen braucht: das Protokoll, die Schnittstellen, das Datenmodell und die Testfälle, dazu die App, der Server und das Erhebungswerkzeug und, bis 30.11.2026, ein Testserver, gegen den jeder die Schnittstelle ausprobieren kann. Kein Aufgabenträger und kein Betrieb ist damit an einen Anbieter gebunden. Die Erhebung der Stationen lässt sich als GTFS abziehen.

## 3. Fremde Bausteine

| Baustein | Verwendung | Lizenz |
|---|---|---|
| OpenTripPlanner 2 | Verbindungssuche | LGPL 3.0 oder später |
| Serverpod | Server-Rahmenwerk | BSD 3-Clause |
| Flutter und Dart | Fahrgast-App, Dienste | BSD 3-Clause |
| PostgreSQL | Datenbank | PostgreSQL License |
| PostGIS | Geodaten in der Datenbank | GPL 2.0 oder später |
| Caddy | Webserver, TLS | Apache 2.0 |

Alle Bausteine werden unverändert eingesetzt.

## 4. Daten

| Daten | Lizenz |
|---|---|
| Soll-Fahrplan des MVV (GTFS) | CC BY, Namensnennung MVV |
| OpenStreetMap | ODbL 1.0 |

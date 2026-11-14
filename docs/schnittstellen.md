# Schnittstellen des Prototyps

Stand: Version 0.1.0 dieses Repositorys, `apiVersion` 1 des Servers.

## 1. Überblick

```
Fahrgast-App ──HTTPS──> Gateway ──> Server ──> Routing (OpenTripPlanner 2)
                                      │
Betriebswerkzeug ─────────────────────┤
                                      │
Erhebungswerkzeug ──Kopie der Erhebung┘
                    └─ Export als GTFS-Dateien

Datenaufbereitung: GTFS-Fahrplan + OpenStreetMap-Auszug -> Routing-Graph und Halte
```

| Komponente | Aufgabe |
|---|---|
| Fahrgast-App | Verbindung suchen, Reisekette ansehen, Hindernis melden, Hilfe anfragen |
| Gateway | anonyme Identität, Mengenbegrenzung, Weiterleitung an den Server |
| Server | Halte, Routing, Meldungen, Fahrtanfragen |
| Betriebswerkzeug | Fahrtanfragen prüfen, freigeben, ablehnen, abschließen |
| Erhebungswerkzeug | Wege, Einrichtungen und Ebenen in Stationen erfassen |
| Datenaufbereitung | Fahrplan- und Kartendaten zuschneiden, Routing-Graph bauen |

Halte und Steige werden überall über die DHID geführt, die deutschlandweit einheitliche Haltestellenkennung des zentralen Haltestellenverzeichnisses.

## 2. Fahrgast-Schnittstelle

HTTPS, JSON. Einziger Einstieg ist das Gateway. Es gibt kein Konto, kein Passwort und keine E-Mail-Adresse.

### 2.1 Identität

| Aufruf | Antwort | Bedeutung |
|---|---|---|
| `POST /v1/identity` | `{"anonId", "token", "expiresAt"}` | erzeugt eine zufällige Kennung (UUID Version 4, keine Gerätekennung) und ein signiertes Token (JWT, EdDSA), gültig 180 Tage |
| `POST /v1/identity/renew` mit `Authorization: Bearer <token>` | `{"anonId", "token", "expiresAt"}` | neues Token für dieselbe Kennung, damit eigene Meldungen und Fahrtanfragen zugeordnet bleiben |
| `GET /healthz` | Status | Erreichbarkeit |
| `GET /version` | Version des Gateways | ohne Anmeldung |

Die Kennung hat ein Höchstalter. Danach antworten alle geschützten Aufrufe mit `401 identity_expired`, und die App holt eine neue Identität.

### 2.2 Aufrufform

Alle fachlichen Aufrufe gehen als `POST /v1/<endpunkt>` mit `Authorization: Bearer <token>` und einem JSON-Rumpf, der die Methode und ihre Parameter nennt:

```
POST /v1/stops
{"method": "search", "query": "Mühldorf", "limit": 5}
```

Das Gateway reicht vom Aufrufer nur `Authorization`, `Content-Type` und `Accept` weiter. Die Adresse des Aufrufers, Angaben zum Gerät und alle übrigen Kopfzeilen erreichen den Server nicht.

### 2.3 Endpunkte

| Endpunkt | Methode | Eingabe | Ausgabe |
|---|---|---|---|
| `version` | `get` | keine | `VersionInfo` |
| `stops` | `search` | `query`, `limit` | Liste `StopSummary` |
| `stops` | `get` | `dhid` | `StopDetail` |
| `routing` | `plan` | `PlanRequest` | Liste `Journey` |
| `routing` | `planDetailed` | `PlanRequest` | `PlanResult` |
| `reports` | `create` | `BarrierReportInput` | `BarrierReport` |
| `reports` | `forSubject` | Art und Kennung des Gegenstands | Liste `BarrierReport` |
| `reports` | `mine` | keine | eigene Meldungen |
| `reports` | `delete` | `id` | keine |
| `tripRequests` | `create` | `TripRequestInput` | `TripRequestDetail` |
| `tripRequests` | `mine` | keine | eigene Fahrtanfragen |
| `tripRequests` | `confirm` | `id` | `TripRequest` |
| `tripRequests` | `cancel` | `id` | `TripRequest` |

Die Strukturen stehen in [datenmodell.md](datenmodell.md).

### 2.4 Regeln

- **Wiederholbarkeit:** `reports.create` und `tripRequests.create` nehmen eine `clientRequestId`. Kommt derselbe Vorgang ein zweites Mal an, entsteht kein zweiter Datensatz; der erste kommt zurück.
- **Eigentum:** Eigene Meldungen und Fahrtanfragen werden über einen gesalzenen Hash der Kennung zugeordnet. Die Kennung selbst wird nicht gespeichert.
- **Fahrtanfrage:** nur für eine Reise, die an einer Hilfestation beginnt, endet oder dort umsteigt. Der Server rechnet das selbst aus. Eine Verbindung, deren Abfahrt mehr als fünf Minuten zurückliegt, wird nicht mehr angenommen und nicht mehr bestätigt.
- **Mengen:** je Kennung 60 Aufrufe in der Minute, 20 Meldungen und 5 Fahrtanfragen am Tag; je Adresse 120 Aufrufe in der Minute.
- **Routing wird nicht gespeichert.** Eine Verbindungssuche hinterlässt keinen Datensatz mit Bezug zur Kennung.

### 2.5 Fehler

`{"error": "<code>", "message": "<Text>"}`

| Status | Code | Bedeutung |
|---|---|---|
| 401 | `unauthorized` | Token fehlt oder ist ungültig |
| 401 | `identity_expired` | Höchstalter der Kennung erreicht |
| 403 | `forbidden` | Aufruf abgelehnt |
| 429 | `rate_limited`, `report_limit`, `trip_request_limit` | Menge überschritten, mit `Retry-After` |

Fachliche Fehler des Servers: ungültige Eingabe, nicht gefunden, Tagesgrenze erreicht, Routing nicht erreichbar.

### 2.6 Versionen

`version.get` liefert `serverVersion`, `apiVersion`, `minAppVersion` und `minGatewayVersion`. Die App prüft beim Start, ob sie zum Server passt. `apiVersion` ist eine ganze Zahl und steigt nur bei einer brechenden Änderung. Neue Felder sind optional. Ein neuer Wert in einer Aufzählung gilt als brechend, weil ältere Clients ihn nicht kennen.

Texte sind Anzeige, Codes sind Vertrag: Programme werten Codes aus, zum Beispiel `BarrierHint.code`, nie den Text.

## 3. Betriebsschnittstelle

Für das Personal, das Fahrtanfragen bearbeitet. Zugang mit persönlichem Konto über das Betriebswerkzeug, eine Weboberfläche, die sich auf einem Tablet als App installieren lässt.

| Vorgang | Weboberfläche | Endpunkt im Server | Regel |
|---|---|---|---|
| Anfragen auflisten | `GET /api/anfragen` | `betrieb.listRequests` | offene Anfragen immer vollständig |
| Anfrage ansehen | `GET /api/anfragen/<id>` | `betrieb.getRequest` | Reisekette, Hindernisse, Vermerke |
| Hindernis bearbeiten | `POST /api/hindernisse/<id>` | `betrieb.updateObstacle` | Status `offen`, `erledigt`, `nichtLoesbar`; prüft, ob ein anderer Bearbeiter inzwischen geändert hat |
| Freigeben | `POST /api/anfragen/<id>/freigeben` | `betrieb.release` | nur wenn kein Hindernis mehr offen ist; bei einem nicht lösbaren Hindernis ist eine Begründung Pflicht |
| Ablehnen | `POST /api/anfragen/<id>/ablehnen` | `betrieb.reject` | Begründung Pflicht |
| Vermerk setzen | `POST /api/anfragen/<id>/vermerk` | `betrieb.addNote` | Art `verspaetung`, `aenderung`, `info` |
| Abschließen | `POST /api/anfragen/<id>/abschliessen` | `betrieb.complete` | nur aus `bestaetigt` |
| Tagesübersicht | `GET /api/uebersicht` | `betrieb.overview` | freigegebene und bestätigte Fahrten |

Zustände und Übergänge der Fahrtanfrage: [datenmodell.md](datenmodell.md), Abschnitt Fahrtanfrage.

## 4. Erhebungsschnittstelle

Für die Erfassung der Wege in Stationen vor Ort. Zugang mit persönlichem Konto über das Erhebungswerkzeug, eine Kartenoberfläche.

| Vorgang | Aufruf |
|---|---|
| Stationen auflisten, Station ansehen | `GET /api/stations`, `GET /api/stations/<dhid>` |
| Lücken einer Station (fehlende Wege, Ebenen) | `GET /api/stations/<dhid>/gaps` |
| Weg anlegen, ändern, löschen | `POST /api/stations/<dhid>/pathways`, `PUT` und `DELETE /api/pathways/<id>` |
| Einrichtung anlegen, ändern, löschen | `POST /api/stations/<dhid>/facilities`, `PUT` und `DELETE /api/facilities/<id>` |
| Wegpunkt anlegen, ändern, löschen | `POST /api/stations/<dhid>/nodes`, `PUT` und `DELETE /api/nodes/<id>` |
| Lage eines Halts korrigieren | `PUT` und `DELETE /api/stops/<dhid>/correction` |
| Probeweg durch die Station rechnen | `POST /api/stations/<dhid>/testfahrt` |
| Änderungen einsehen | `GET /api/changes` |
| Erhebung an den Server übertragen | `POST /api/republish` |

### Export

Die Erhebung lässt sich als GTFS-Dateien abrufen und damit in jedes System übernehmen, das GTFS liest:

| Aufruf | Inhalt |
|---|---|
| `GET /api/export/pathways.txt` | Wege in Stationen (GTFS Pathways) |
| `GET /api/export/levels.txt` | Ebenen |
| `GET /api/export/stops.txt` | Halte, Steige, Zugänge, Wegpunkte |

Regeln der Erhebung:

- Die Ebene ist eine ganze Zahl je Wegende, 0 ist das Straßenniveau der Station. Eine nicht erhobene Ebene wird nie als 0 ausgegeben, eine geschätzte nicht veröffentlicht.
- Ein Weg ohne Ende in der Station ist nicht speicherbar.
- Die Übertragung an den Server ersetzt je Station nur Daten aus der Erhebung. Daten anderer Herkunft und Meldungen der Fahrgäste bleiben unberührt. Der Aufruf ist wiederholbar.

## 5. Datenlieferungen

| Richtung | Inhalt | Format |
|---|---|---|
| eingehend | Soll-Fahrplan der Region | GTFS |
| eingehend | Wege, Straßen, Zugänge | OpenStreetMap-Auszug |
| eingehend | Halte mit Kennung und Lage | aus dem GTFS, Schlüssel DHID |
| intern | Verbindungssuche | OpenTripPlanner 2, Transmodel-Schnittstelle (GraphQL) |
| ausgehend | Erhebung der Stationen | GTFS: `pathways.txt`, `levels.txt`, `stops.txt` |

Quellen und Lizenzen der Daten: [standards.md](standards.md).

## 6. Sicherheit und Betrieb

- Der Server nimmt fachliche Aufrufe nur vom Gateway an und ist von außen nicht direkt erreichbar.
- Jede Komponente läuft als Container. Eine Umgebung ist ein Rechner mit einer Compose-Datei.
- Versionen folgen Semver. Welche Versionen der Komponenten zusammenpassen, führt eine Kompatibilitätsmatrix; zur Laufzeit gilt `version.get`.

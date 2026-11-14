# Datenmodell

Feldnamen wie in der Schnittstelle. Ein Fragezeichen heißt: optional. Aufzählungen werden als Name übertragen.

## 1. Bestand: Halte, Wege, Einrichtungen

### Stop

| Feld | Typ | Bedeutung |
|---|---|---|
| `dhid` | Zeichenkette | Haltestellenkennung, Schlüssel |
| `evaNumber` | Zahl? | Bahnhofsnummer, wenn vorhanden |
| `ifoptParent` | Zeichenkette? | Kennung der übergeordneten Station |
| `name` | Zeichenkette | Name |
| `lat`, `lon` | Zahl | Lage |
| `kind` | `StopKind` | `station`, `platform`, `busStop`, `entrance`, `node` |
| `level` | Zahl? | Ebene, 0 ist das Straßenniveau |
| `platformCode` | Zeichenkette? | Gleis oder Steig |
| `source` | Zeichenkette | Herkunft |

`StopSummary` (Suche): `dhid`, `name`, `kind`, `lat`, `lon`, `platformCount`.

`StopDetail`: `stop`, `platforms`, `entrances?`, `pathways`, `facilities`, `assessments`, `openReports`, `pathwayEndNames?`.

### Pathway

Weg innerhalb einer Station, angelehnt an GTFS Pathways.

| Feld | Typ | Bedeutung |
|---|---|---|
| `fromDhid`, `toDhid` | Zeichenkette | Enden des Wegs |
| `mode` | `PathwayMode` | `walkway`, `stairs`, `elevator`, `escalator`, `ramp`, `movingWalkway` |
| `lengthM` | Zahl? | Länge in Metern |
| `traversalTimeS` | Zahl? | Gehzeit in Sekunden |
| `stairCount` | Zahl? | Zahl der Stufen |
| `maxSlopePct` | Zahl? | größte Steigung in Prozent |
| `minWidthCm` | Zahl? | engste Stelle in Zentimetern |
| `isBidirectional` | Wahrheitswert | in beide Richtungen nutzbar |
| `isPlatformRun` | Wahrheitswert | Weg entlang des Bahnsteigs |
| `source` | Zeichenkette | Herkunft |

### Facility

| Feld | Typ | Bedeutung |
|---|---|---|
| `stopDhid` | Zeichenkette | Halt, an dem die Einrichtung liegt |
| `type` | `FacilityType` | `elevator`, `ramp`, `toilet`, `accessibleToilet`, `tactileGuidance`, `helpPoint`, `parking`, `ticketMachine`, `shelter`, `bench` |
| `wheelchairAccessible` | `AccessibilityValue` | `yes`, `no`, `unknown`, `partial` |
| `reachableFromAllPlatforms` | Wahrheitswert? | von allen Steigen erreichbar |
| `externalId` | Zeichenkette? | Kennung in einer amtlichen Quelle |
| `source` | Zeichenkette | Herkunft |

### AccessibilityAssessment

Bewertung nach Merkmal statt eines einzelnen Häkchens „barrierefrei“. Vokabular aus NeTEx.

| Feld | Typ | Bedeutung |
|---|---|---|
| `subjectKind`, `subjectId` | Art und Kennung | bewerteter Gegenstand: Halt, Weg, Einrichtung, Fahrt |
| `limitation` | `Limitation` | `wheelchairAccess`, `stepFreeAccess`, `liftFreeAccess`, `rampFreeAccess`, `levelAccessIntoVehicle`, `audibleSignals`, `visualSigns` |
| `status` | `AccessibilityValue` | `yes`, `no`, `unknown`, `partial` |
| `source` | `DataSource` | `official`, `community`, `derived`, `osm` |
| `confidence` | Zahl 0 bis 1 | Verlässlichkeit |
| `validFrom`, `validUntil` | Zeitpunkt? | Geltung |

## 2. Meldungen

### BarrierReportInput

| Feld | Typ | Bedeutung |
|---|---|---|
| `subjectKind` | `ReportSubjectKind` | `stop`, `platform`, `pathway`, `facility`, `connection` |
| `subjectId` | Zeichenkette | Kennung des Gegenstands |
| `category` | `ReportCategory` | `general`, `pathway`, `facility` |
| `rating` | Zahl 1 bis 5? | nur bei `general` |
| `barrierType` | `BarrierType` | `stepAtEntrance`, `gapTooWide`, `elevatorOutOfOrder`, `noRamp`, `noTactile`, `toiletMissing`, `toiletNotAccessible`, `toiletNotReachable`, `platformTooLow`, `stairsOnly`, `other` |
| `description` | Zeichenkette? | freier Text |
| `photoPath` | Zeichenkette? | Verweis auf ein Foto |
| `isTemporary` | Wahrheitswert | vorübergehendes Hindernis |
| `expiresAt` | Zeitpunkt? | Ablauf bei vorübergehendem Hindernis |
| `clientRequestId` | Zeichenkette? | macht den Aufruf wiederholbar |

`BarrierReport` trägt dieselben Felder, dazu `createdAt` und `status` (`reported`, `confirmed`, `rejected`). Der Hash der Kennung des Melders verlässt den Server nie.

Wirkung im Routing: eine Meldung sperrt nie, sie verteuert den Weg nach ihrer Verlässlichkeit. Treppe und Rolltreppe sperren für Rollstuhlnutzende unabhängig von der Herkunft der Angabe.

## 3. Routing

### PlanRequest

| Feld | Typ | Bedeutung |
|---|---|---|
| `fromDhid` oder `fromLatLon` | Kennung oder Lage | Start |
| `toDhid` oder `toLatLon` | Kennung oder Lage | Ziel |
| `departAt` | Zeitpunkt | Abfahrt |
| `fromEntranceDhid`, `toEntranceDhid` | Zeichenkette? | gewählter Zugang |
| `needs` | Liste `UserNeed` | Bedarf |
| `maxJourneys` | Zahl? | Höchstzahl der Verbindungen |
| `preferences` | `RoutingPreferences?` | `mode` (`standard`, `malusMultiplier`), `malusFactor?` |

`UserNeed`: `wheelchair`, `assistedWheelchair`, `motorizedWheelchair`, `mobilityScooter`, `walkingFrame`, `restrictedMobility`, `visualImpairment`, `stroller` (NeTEx).

Das Profil des Fahrgasts bleibt auf dem Gerät. An den Server geht je Anfrage nur der Bedarf.

`PlanResult`: `journeys`, `emptyReason?`, `nextDeparture?`.

### Journey (Reisekette, wird nicht gespeichert)

| Feld | Typ | Bedeutung |
|---|---|---|
| `legs` | Liste `Leg` | Fahrtabschnitte |
| `steps` | Liste `JourneyStep` | Schritte in der Reihenfolge der Reise |
| `departAt`, `arriveAt` | Zeitpunkt | Abfahrt, Ankunft |
| `totalMinutes` | Zahl | Dauer, gerechnet mit dem ungünstigsten Fall |
| `totalMinutesMin?`, `totalMinutesIsUpperBound?` | Zahl, Wahrheitswert | Spanne der Dauer |
| `barrierSummary` | Zeichenkette | Zusammenfassung der Hindernisse |
| `grade?` | Zahl | Note der Verbindung |
| `score?`, `scoreItems?` | Zahl, Liste `ScoreLine` | Bewertung mit Begründung je Zeile (`code?`, `text`, `points`) |
| `assistanceClass?` | Zeichenkette | Einordnung des Hilfebedarfs |
| `isFastest?`, `extraMinutes?` | Wahrheitswert, Zahl | Vergleich zur schnellsten Verbindung |
| `filteredBy?` | Liste | Gründe, aus denen Verbindungen entfallen sind |
| `tripRequestOffered?` | Wahrheitswert | für diese Reise kann Hilfe angefragt werden |

`Leg`: `mode`, `linePublicCode?`, `lineName?`, `serviceJourneyId?`, `fromDhid?`, `fromName`, `toDhid?`, `toName`, `departAt`, `arriveAt`, `durationS`, `distanceM?`, `intermediateStopCount`.

`JourneyStep`:

| Feld | Typ | Bedeutung |
|---|---|---|
| `kind` | `JourneyStepKind` | `arriveStation`, `walkToPlatform`, `board`, `onBoardPosition`, `ride`, `alight`, `transferWalk`, `walkToExit`, `exitStation` |
| `stopDhid?`, `fromDhid?`, `toDhid?` | Zeichenkette | Ort des Schritts |
| `text` | Zeichenkette | Anzeige |
| `durationS?`, `durationMinS?`, `durationIsUpperBound?` | Zahl, Wahrheitswert | Dauer und Spanne |
| `lengthM?`, `lengthMinM?` | Zahl | Länge und Spanne |
| `barriers` | Liste `BarrierHint` | Hinweise an diesem Schritt |
| `assistanceNeeded` | Liste | benötigte Hilfe |
| `helpPoint?` | Zeichenkette | Hilfepunkt an diesem Schritt |

`BarrierHint`: `severity` (`info`, `warn`, `block`), `source` (`official`, `community`, `realtime`), `text`, `subjectKind`, `subjectId`, `code?`, `confirmed?`, `confidence?`.

## 4. Fahrtanfrage

### TripRequestInput

`fromDhid`, `toDhid`, `departAt`, `needs`, `journey` (die gewählte Reisekette als Schnappschuss), `clientRequestId?`.

### TripRequest

| Feld | Typ | Bedeutung |
|---|---|---|
| `fromDhid`, `toDhid` | Zeichenkette | Start, Ziel |
| `departAt` | Zeitpunkt | Abfahrt |
| `needs` | Liste `UserNeed` | Bedarf |
| `journeyJson` | Zeichenkette | Schnappschuss der Reisekette |
| `status` | `TripRequestStatus` | siehe unten |
| `betriebsNote` | Zeichenkette? | Mitteilung des Betriebs an den Fahrgast |
| `createdAt`, `updatedAt`, `decidedAt?`, `confirmedAt?` | Zeitpunkt | Verlauf |
| `clientRequestId` | Zeichenkette? | Vorgangskennung des Clients |

`TripRequestDetail`: `request`, `obstacles`, `notes`, `openObstacleCount?`.

`TripObstacle` (Aufgabe des Betriebs an einem Schritt): `stepIndex`, `code?`, `subject`, `text`, `status` (`offen`, `erledigt`, `nichtLoesbar`), `updatedAt`. Codes der Hilfepunkte: `helpBoard`, `helpAlight`, `helpTransfer`.

`TripNote`: `legIndex?`, `kind` (`verspaetung`, `aenderung`, `info`), `text`, `createdAt`.

### Zustände

| Zustand | Bedeutung | Endzustand |
|---|---|---|
| `eingereicht` | Fahrgast hat angefragt | nein |
| `inPruefung` | Betrieb bearbeitet die Hindernisse | nein |
| `freigegeben` | Betrieb sagt die Hilfe zu | nein |
| `bestaetigt` | Fahrgast hat die freigegebene Fahrt bestätigt | nein |
| `abgelehnt` | Betrieb lehnt ab, mit Begründung | ja |
| `storniert` | Fahrgast hat zurückgenommen | ja |
| `abgeschlossen` | Fahrt ist durchgeführt | ja |

| Von | Nach | Auslöser |
|---|---|---|
| `eingereicht` | `inPruefung` | Betrieb bearbeitet das erste Hindernis |
| `eingereicht`, `inPruefung` | `freigegeben` | `betrieb.release` |
| `eingereicht`, `inPruefung` | `abgelehnt` | `betrieb.reject` |
| `freigegeben` | `bestaetigt` | `tripRequests.confirm` |
| `bestaetigt` | `abgeschlossen` | `betrieb.complete` |
| `eingereicht`, `inPruefung`, `freigegeben`, `bestaetigt` | `storniert` | `tripRequests.cancel` |

Die Testfälle dazu: [../testfaelle/fahrtanfrage-zustaende.yaml](../testfaelle/fahrtanfrage-zustaende.yaml).

## 5. Was nicht gespeichert wird

- die Kennung des Fahrgasts im Klartext, nur ein gesalzener Hash
- die Adresse des Aufrufers
- ein Standortverlauf
- Verbindungssuchen mit Bezug zur Kennung

Löschung: Eine Fahrtanfrage im Endzustand wird 30 Tage nach der letzten Statusänderung gelöscht, jede andere 30 Tage nach der Abfahrt, jeweils samt Bedarf und Reisekette.

## 6. Versionsangaben

`VersionInfo`: `serverVersion`, `apiVersion`, `minAppVersion`, `minGatewayVersion`.

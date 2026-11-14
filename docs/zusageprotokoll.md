# Zusageprotokoll, Spezifikation v0.1 (Entwurf)

## 1. Zweck

Wer Hilfe beim Ein-, Aus- oder Umsteigen braucht, meldet heute jeden Abschnitt einer Fahrt einzeln beim jeweiligen Verkehrsunternehmen an. Das Zusageprotokoll beschreibt, wie aus einer Reiseabsicht Anfragen an alle beteiligten Betriebe werden, wie aus den Antworten eine Zusage über die ganze Reisekette entsteht und was geschieht, wenn eine Antwort ausbleibt.

Das Protokoll ist unabhängig von der gleichauf-Anwendung. Ein Betrieb oder ein anderer Anbieter kann es selbst umsetzen.

Was der Prototyp davon heute umsetzt, steht in [umsetzungsstand.md](umsetzungsstand.md).

## 2. Begriffe

| Begriff | Bedeutung |
|---|---|
| Reiseabsicht | Start, Ziel, Zeit und Bedarf eines Fahrgasts |
| Reisekette | die berechnete Verbindung, bestehend aus Abschnitten |
| Abschnitt | ein Ein-, Aus- oder Umstieg, an dem ein Betrieb Hilfe leistet |
| Bedarf | was am Abschnitt gebraucht wird, zum Beispiel Rampe und ein Rollstuhlplatz. Der Bedarf nennt keine Person und keine Diagnose |
| Anfrage | Nachricht des Vermittlers an einen Betrieb: Bedarf an Ort und Zeit |
| Vormerkung | der Betrieb hält den Platz für eine begrenzte Zeit frei (Haltefrist) |
| Zusage | der Betrieb hat die Anfrage quittiert |
| Kanal | der Weg, auf dem ein Betrieb Anfragen erhält und beantwortet |
| Kontingent | die Zahl der Rollstuhlplätze eines Fahrzeugs, die das System selbst vergeben hat |
| Vermittler | das System, das die Kette rechnet, Anfragen verteilt und Antworten zusammenführt |

## 3. Rollen

- **Fahrgast-Client:** gibt die Reiseabsicht ab, zeigt den Stand der Kette, nimmt Bestätigung und Storno des Fahrgasts entgegen.
- **Vermittler:** rechnet die Kette, erzeugt je Abschnitt eine Anfrage, überwacht Fristen, plant um, storniert Überholtes.
- **Betrieb:** beantwortet Anfragen über seinen Kanal.
- **Leitstelle des Aufgabenträgers:** übernimmt für Betriebe ohne eigenes System die Anfrage per Telefon und trägt die Antwort ein.

## 4. Kanäle

Jeder Betrieb ist über genau einen Kanal angeschlossen. Das Protokoll ist für alle Kanäle dasselbe; sie unterscheiden sich nur in der Antwortfrist.

| Kanal | Weg | Antwort |
|---|---|---|
| `betriebswerkzeug` | Weboberfläche oder Tablet im Betrieb | Eingabe durch das Personal |
| `bordsystem` | Anbindung an das Leitsystem oder ein Gerät im Fahrzeug | Quittung aus dem System |
| `leitstelle` | die Leitstelle ruft den Betrieb an | Eintrag durch die Leitstelle |
| `fahrgast_telefon` | der Fahrgast ruft selbst an, letzte Rückfallebene | Eintrag über einen Rückkanal, sonst gilt der Abschnitt als offen |

Eine Quittung wird nie während der Fahrt vom Fahrpersonal verlangt.

## 5. Zustände eines Abschnitts

| Zustand | Bedeutung | Endzustand |
|---|---|---|
| `angefragt` | Anfrage ist versandt, Antwort steht aus | nein |
| `vorgemerkt` | Platz ist gehalten, die Haltefrist läuft | nein |
| `zugesagt` | Betrieb hat quittiert | nein |
| `abgelehnt` | Betrieb kann den Bedarf nicht erfüllen | ja |
| `verfallen` | Antwortfrist oder Haltefrist ist abgelaufen | ja |
| `storniert` | Vermittler oder Fahrgast hat zurückgenommen, der Betrieb hat das Storno quittiert | ja |
| `widerrufen` | Betrieb hat eine gegebene Zusage zurückgenommen | ja |
| `erfuellt` | Hilfe wurde geleistet | ja |

Übergänge:

```
angefragt  -> vorgemerkt | zugesagt | abgelehnt | verfallen | storniert
vorgemerkt -> zugesagt | verfallen | storniert
zugesagt   -> erfuellt | widerrufen | storniert
```

## 6. Zustände der Reisekette

| Zustand | Bedingung |
|---|---|
| `offen` | mindestens ein Abschnitt ist `angefragt` oder `vorgemerkt` |
| `zugesagt` | alle Abschnitte sind `zugesagt` |
| `in_umplanung` | ein Abschnitt ist `abgelehnt`, `verfallen` oder `widerrufen`, eine Ersatzkette wird gerechnet |
| `gescheitert` | es gibt keine Ersatzkette |
| `storniert` | der Fahrgast hat die Reise zurückgenommen |
| `abgeschlossen` | alle Abschnitte sind `erfuellt` |

Dem Fahrgast wird eine Reise erst dann als zugesagt gezeigt, wenn die ganze Kette `zugesagt` ist. Kommt keine Kette zustande, sagt das System das ausdrücklich.

## 7. Nachrichten

Jede Nachricht trägt diese Kopffelder:

| Feld | Typ | Bedeutung |
|---|---|---|
| `vorgang` | Zeichenkette | Kennung der Reise, vom Vermittler vergeben, verfällt nach der Fahrt |
| `abschnitt` | ganze Zahl | Nummer des Abschnitts in der Kette |
| `fassung` | ganze Zahl | steigt mit jeder Umplanung der Kette |
| `zeit` | Zeitstempel, UTC | Zeitpunkt der Nachricht |

Nachrichten des Vermittlers:

| Nachricht | Zusätzliche Felder | Wirkung |
|---|---|---|
| `anfrage` | `halt` (DHID), `zeitpunkt`, `fahrt` (Linie und Fahrt, wenn bekannt), `art` (`einstieg`, `ausstieg`, `umstieg`), `bedarf` (Liste, Werte aus Abschnitt 8), `plaetze` (Zahl der Rollstuhlplätze), `antwort_bis` | Abschnitt wird `angefragt` |
| `storno` | `grund` (`fahrgast`, `umplanung`, `frist`) | Betrieb soll den Abschnitt freigeben |
| `erinnerung` | keine | wiederholt eine offene Anfrage, ändert keinen Zustand |

Nachrichten des Betriebs:

| Nachricht | Zusätzliche Felder | Wirkung |
|---|---|---|
| `vormerkung` | `gehalten_bis` | Abschnitt wird `vorgemerkt` |
| `zusage` | `hinweis` (frei, optional) | Abschnitt wird `zugesagt` |
| `ablehnung` | `grund` (`kein_platz`, `kein_personal`, `fahrzeug_ungeeignet`, `sonstiges`), `hinweis` | Abschnitt wird `abgelehnt` |
| `widerruf` | `grund`, `hinweis` | Abschnitt wird `widerrufen` |
| `storno_quittung` | keine | Abschnitt wird `storniert` |
| `erfuellt` | keine | Abschnitt wird `erfuellt` |

Die Darstellung ist JSON über HTTPS. Für Betriebe ohne eigenes System trägt das Betriebswerkzeug oder die Leitstelle dieselben Nachrichten ein.

## 8. Bedarf

Der Bedarf nutzt die Werte der NeTEx-Aufzählung für Mobilitätsbedarfe:

`wheelchair`, `assistedWheelchair`, `motorizedWheelchair`, `mobilityScooter`, `walkingFrame`, `restrictedMobility`, `visualImpairment`, `stroller`.

Übertragen wird der Bedarf an einem Ort zu einer Zeit, zum Beispiel: Rampe am Halt X um 14:32, ein Rollstuhlplatz. Name, Kontaktdaten und Diagnose gehören nicht in eine Nachricht.

## 9. Fristen

| Parameter | Bedeutung |
|---|---|
| `antwortfrist` | Zeit, in der ein Betrieb auf eine Anfrage antworten muss. Gilt je Kanal: ein Anruf braucht länger als eine Quittung im System |
| `haltefrist` | Zeit, für die eine Vormerkung den Platz hält |
| `vorlauf` | früheste und späteste Zeit vor der Abfahrt, zu der eine Anfrage noch angenommen wird |

Die Werte legt der Aufgabenträger je Kanal fest. Version 0.1 nennt bewusst keine Zahlen: belastbar sind sie erst, wenn sie an einer Leitstelle gemessen wurden.

Läuft die `antwortfrist` oder die `haltefrist` ab, wird der Abschnitt `verfallen`. Ausbleiben, Ablehnung und Widerruf lösen dieselbe Umplanung aus.

## 10. Kontingent

Ein Fahrzeug hat einen oder zwei Rollstuhlplätze. Der Vermittler führt je Fahrt, wie viele Plätze er vorgemerkt oder zugesagt hat, und vergibt keinen Platz doppelt. Geführt wird nur, was das System selbst vergeben hat; einen Sensor für den belegten Platz gibt es nicht. Ein Betrieb kann deshalb jede Anfrage mit `kein_platz` ablehnen, wenn der Platz anders belegt ist.

## 11. Umplanung

1. Ein Abschnitt wird `abgelehnt`, `verfallen` oder `widerrufen`.
2. Die Kette wird `in_umplanung`. Der Vermittler rechnet ab dem betroffenen Abschnitt neu, nach der Abfahrt ab dem aktuellen Standort.
3. Die `fassung` steigt um eins. Für alle Abschnitte, die in der neuen Kette nicht mehr vorkommen, sendet der Vermittler ein `storno` mit Grund `umplanung`.
4. Für neue Abschnitte gehen neue Anfragen hinaus. Abschnitte, die unverändert bleiben, behalten ihre Zusage.
5. Gibt es keine Ersatzkette, wird die Kette `gescheitert`, und alle offenen Abschnitte werden storniert.

## 12. Storno und späte Antworten

- Eine überholte Zusage wird immer ausdrücklich storniert. Das Storno gilt erst mit der `storno_quittung` als angekommen; bleibt sie aus, wird das Storno wiederholt.
- Jede Antwort wird an `vorgang`, `abschnitt` und `fassung` geprüft. Eine Antwort auf eine ältere Fassung oder auf einen Abschnitt im Endzustand wird verworfen und mit dem aktuellen Stand beantwortet.
- Dieselbe Nachricht darf mehrfach ankommen. Der Empfänger verarbeitet sie einmal und antwortet jedes Mal gleich.

## 13. Auswertung

Jede Anfrage, jede Ablehnung und jeder Verfall ist ein Messpunkt: Ort, Zeit, Grund. Eine Reise, die nicht zustande kommt, hinterlässt damit zum ersten Mal einen Datensatz. Ausgewertet wird ohne Bezug zum einzelnen Fahrgast und erst ab einer Mindestzahl von Fällen, weil ein Einzelfall in einem Landkreis sonst erkennbar wäre.

## 14. Datenschutz

- Der Fahrgast bleibt gegenüber dem Betrieb anonym. Quittungen gehen an das Gerät, nicht an eine Person.
- Die Kennung `vorgang` verfällt nach der Fahrt.
- Der Bedarf ist ein Gesundheitsdatum. Rechtsgrundlage ist die ausdrückliche Einwilligung nach Artikel 9 Absatz 2 Buchstabe a DSGVO, jederzeit widerrufbar.

## 15. Rechtlicher Charakter

Eine Zusage ist eine betriebliche Vormerkung, kein Rechtsanspruch. Die Beförderungspflicht nach § 22 PBefG bleibt unberührt. Verbindlich für den Betrieb wird die Teilnahme über eine Mitwirkungsvereinbarung und später über den Verkehrsvertrag des Aufgabenträgers.

## 16. Bezug zu bestehenden Standards

Für eine Zusage zwischen einem Dritten und einem Verkehrsunternehmen gibt es in Deutschland keinen genutzten Standard. Das Protokoll lehnt sich an zwei bestehende Muster an, damit eine spätere Abbildung möglich bleibt:

| Standard | Was übernommen wird |
|---|---|
| VDV 459 (nachfrageorientierte Verkehre) | Muster Auftrag und Auftragsbestätigung |
| TRIAS (VDV 431-2), Buchungsteil | Vormerkung ohne feste Buchung, Änderung, Storno, Zusatzleistung Rollstuhlplatz |
| TRIAS, Fahrzeugschnittstelle | Haltewunsch mit Einstieg oder Ausstieg, Assistenzbedarf und Quittung |
| NeTEx (CEN/TS 16614) | Vokabular für Bedarf und Barrierefreiheit |

## 17. Offene Punkte

- Werte der Fristen je Kanal, zu messen im Betrieb.
- Rückkanal für den Kanal `fahrgast_telefon`.
- Abbildung der Nachrichten auf die Strukturen des TRIAS-Buchungsteils.
- Mindestfallzahl der Auswertung.

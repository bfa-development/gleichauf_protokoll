# gleichauf: Zusageprotokoll und Schnittstellen

gleichauf rechnet barrierefreie Verbindungen im öffentlichen Nahverkehr, lässt Fahrgäste Hindernisse melden und Hilfe beim Ein-, Aus- und Umsteigen anfragen. Testregion ist der Landkreis Mühldorf am Inn.

gleichauf ist ein Prototyp, kein fertiges Produkt. Dieses Repository enthält die offene Dokumentation des Vorhabens:

| Datei | Inhalt |
|---|---|
| [docs/zusageprotokoll.md](docs/zusageprotokoll.md) | Zusageprotokoll, Spezifikation v0.1: Zustände, Fristen je Kanal, Kontingent, Storno und Quittung |
| [docs/schnittstellen.md](docs/schnittstellen.md) | Schnittstellen des Prototyps: Fahrgast, Betrieb, Erhebung, Datenlieferungen |
| [docs/datenmodell.md](docs/datenmodell.md) | Datenmodell: Halte, Wege, Einrichtungen, Bewertungen, Meldungen, Reisekette, Fahrtanfrage |
| [docs/standards.md](docs/standards.md) | Datenquellen, genutzte Standards, Einordnung zum Deutschland-Stack |
| [docs/umsetzungsstand.md](docs/umsetzungsstand.md) | Was der Prototyp umsetzt und was bisher nur spezifiziert ist |
| [docs/lizenzen.md](docs/lizenzen.md) | Lizenzübersicht je Komponente |
| [testfaelle/](testfaelle/) | Testfälle zum Protokoll und zur Fahrtanfrage, maschinenlesbar |

## Was hier liegt und was nicht

Offen sind das Protokoll, die Schnittstellen, das Datenmodell und die Testfälle. Damit kann ein Verkehrsunternehmen, ein Aufgabenträger oder ein anderer Anbieter anschließen oder das Protokoll selbst umsetzen, ohne nachzufragen.

Bis 30.11.2026 folgt eine Referenzimplementierung der Protokollschicht mit Testserver in diesem Repository. Der Quellcode von Fahrgast-App, Server und Erhebungswerkzeug folgt in eigenen Repositorys unter EUPL 1.2, am 30.11.2026 oder sobald der Zugang zu openCode.de besteht; die Software wird in der Erprobungsphase noch angepasst. Gateway, Betriebswerkzeug und Datenaufbereitung sind nicht offen. Welche Komponente unter welcher Lizenz steht, sagt [docs/lizenzen.md](docs/lizenzen.md).

## Stand

Version 0.1.0, siehe [CHANGELOG.md](CHANGELOG.md). Das Zusageprotokoll ist ein Entwurf. Der Prototyp setzt einen Teil davon um; die Grenze zieht [docs/umsetzungsstand.md](docs/umsetzungsstand.md).

## Mitmachen

Rückmeldungen zum Protokoll sind erwünscht, besonders von Verkehrsunternehmen, Leitstellen und Aufgabenträgern: Fristen je Kanal, Ablauf bei Ausfall, Lesbarkeit einer Meldung im Fahrbetrieb. Bitte als Issue in diesem Repository.

## Lizenz

Die Inhalte dieses Repositorys stehen unter [Creative Commons Namensnennung 4.0 International (CC BY 4.0)](LICENSES/CC-BY-4.0.txt). Namensnennung: „gleichauf, Martin Geidobler Softwareentwicklung“.

## Förderung

gleichauf wird gefördert im Rahmen der Mission „Deutschland, was geht?“ von SPRIND und dem Bundesministerium für Digitales und Staatsmodernisierung.

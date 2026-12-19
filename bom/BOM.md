# Stückliste (BOM)

- Revision: 0.1
- Status: vorläufig / manuell gepflegt
- Stand: 2026-12-19
- Pflege: Änderungen direkt in dieser Datei; keine automatische Altium-Generierung vorgesehen.

## Hinweise zur Pflege

- Eine Zeile pro eindeutiger Bestückungsposition bzw. Bauteilgruppe.
- Referenzkennzeichen und Mengen werden ergänzt, sobald der Schaltplan steht.
- **TBD** bedeutet: noch auszuwählen oder anhand des Datenblatts zu bestätigen.
- Bestellnummern erst als freigegeben behandeln, wenn Herstellerdatenblatt, Gehäuse und Verfügbarkeit geprüft wurden.
- Alternativen und Beschaffungsquellen in der Spalte „Notizen“ dokumentieren.

## Aktuelle Stückliste

| Pos. | Ref. | Menge | Funktion / Beschreibung | Hersteller | Hersteller-Teilenummer | Gehäuse | Status | Notizen |
|---:|---|---:|---|---|---|---|---|---|
| 1 | U1 | 1 | CAN-FD-Controller, SPI | Microchip | MCP2518FD – genaue Variante TBD | TBD | Vorgesehen | Versorgung, Takt, Gehäuse und Bestellvariante anhand Datenblatt festlegen. |
| 2 | U2 | 1 | Galvanisch isolierter CAN-FD-Transceiver | Texas Instruments | ISO1042-Q1 – genaue Variante TBD | TBD | Vorgesehen | Pin-/Gehäusevariante, Versorgung und Datenratenfähigkeit vor Layout bestätigen. |
| 3 | U3 | 1 | Isolierter DC/DC-Treiber | Texas Instruments | SN6501 – genaue Variante TBD | TBD | Vorgesehen | Übertrager und Sekundärbeschaltung sind separate Positionen; vorhandene Auslegung prüfen. |
| 4 | U4 | 1 | 3,3-V-Abwärtsregler | Texas Instruments | TPS54360B-Q1; Bestellnummer TBD/zu verifizieren | SO PowerPAD-8 (laut gewählter Variante prüfen) | Kandidat | Asynchroner Buck; externe Schottky-Diode, Induktivität und Beschaltung erforderlich. |
| 5 | T1 | 1 | Übertrager für isolierte Versorgung | TBD | TBD | TBD | Offen | Passend zu SN6501, Isolation und benötigter Ausgangsleistung auswählen. |
| 6 | D1 | 1 | Sekundär-Gleichrichter für isolierte Versorgung | TBD | TBD | TBD | Offen | Typ und Strom-/Spannungsfestigkeit aus der SN6501-Auslegung übernehmen. |
| 7 | D2 | 1 | Freilauf-/Schottky-Diode für U4 | TBD | TBD | TBD | Offen | Dimensionierung gemäß TPS54360B-Q1-Datenblatt und Schaltfrequenz. |
| 8 | L1 | 1 | Buck-Induktivität für U4 | TBD | TBD | TBD | Offen | Induktivität, Sättigungsstrom, DCR und Baugröße berechnen. |
| 9 | D3 | 1 | CAN-Bus-TVS / ESD-Schutz | TBD | TBD | TBD | Offen | Für CAN/CAN-FD und Fahrzeugumgebung geeignet; nahe Busanschluss platzieren. |
| 10 | RTERM | 1 | CAN-Abschlusswiderstand 120 Ω | TBD | TBD | TBD | Vorgesehen | Über Jumper/DIP zuschaltbar; Standardstellung AUS. |
| 11 | JP1 / SW1 | 1 | Jumper oder DIP-Schalter für Terminierung | TBD | TBD | TBD | Offen | Muss 120-Ω-Terminierung zuverlässig schalten. |
| 12 | U5 | 1 | MAIN/AUX-Prioritätsumschaltung / Power-Mux | TBD | TBD | TBD | Offen | MAIN von OBD-II Pin 16 hat Vorrang vor AUX-Labornetzteil. Schwellwerte/Hysterese offen. |
| 13 | Q1 | 1 | Verpolschutz / Eingangsschalter | TBD | TBD | TBD | Offen | Teil der Automotive-Eingangsschutzstufe; Topologie noch festzulegen. |
| 14 | D4 | 1 | Eingangsschutz-TVS | TBD | TBD | TBD | Offen | Automotive-Transienten und zulässige Regler-Eingangsspannung berücksichtigen. |
| 15 | F1 | 1 | Eingangssicherung / Überstromschutz | TBD | TBD | TBD | Offen | Nennstrom nach Leistungsbilanz und Leitungsquerschnitt festlegen. |
| 16 | C* | TBD | Ein-/Ausgangs- und Abblockkondensatoren | TBD | TBD | TBD | Offen | Werte, Spannungsfestigkeit, ESR und Stückzahlen nach Schaltungsdimensionierung. |
| 17 | R* | TBD | Feedback-, Bias- und Pull-up/Pull-down-Widerstände | TBD | TBD | TBD | Offen | Werte und Referenzen nach Schaltplan ergänzen. |
| 18 | J* | TBD | Anschlüsse / Steckverbinder | TBD | TBD | TBD | Offen | UBIN, AUX, SPI, CAN_H/L und getrennte Massebereiche; konkrete Bauform offen. |

## Noch nicht in der Stückzahl enthalten

- Passives Netzwerk und Abblockkondensatoren des MCP2518FD.
- Taktquelle für den MCP2518FD, falls gemäß finalem Design extern erforderlich.
- Reset-, Interrupt- und Chip-Select-Beschaltung.
- SN6501-Primär- und Sekundärbeschaltung einschließlich Filter-/TVS-Bauteilen.
- Eingangsfilter und gegebenenfalls zusätzliche Schutzbeschaltung.
- Testpunkte, Befestigungsteile und mechanische Komponenten.

## Änderungsverlauf

| Revision | Datum | Änderung |
|---|---|---|
| 0.1 | 2026-12-19 | Erste manuell gepflegte, vorläufige BOM angelegt. |

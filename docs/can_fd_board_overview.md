# CAN-FD Adapter – Board Overview

- Revision: 0.1
- Status: Arbeitsentwurf, nicht für Fertigung freigegeben
- Stand: 2026-12-18

## 1. Ziel

Externer Diagnoseadapter für den OBD-II-Anschluss eines 2026er Ford Transit Diesel-Wohnmobils. Der Adapter soll CAN-FD unterstützen und eine galvanische Trennung zwischen Fahrzeug-Bus und externer Controller-/SPI-Seite besitzen.

Es ist kein dauerhaft integrierter OBD-Stecker oder Host vorgesehen. Die Anschlüsse sollen zugänglich bleiben.

## 2. Architektur

```
OBD-II CAN_H/CAN_L
       |
   CAN-Schutz
       |
ISO1042-Q1  ← isolierte Bus-seitige Versorgung
       |
   SPI/CAN-Controller-Seite
       |
  MCP2518FD
       |
      SPI
       |
 Externer Host

UBIN (10–18 V DC) → Automotive-Eingangsschutz → 3,3-V-Buck
                                            ├→ Logikversorgung
                                            └→ SN6501 → Trafo/Gleichrichtung
                                                        → isolierte Versorgung
```

Die genaue Schnittstellen- und Versorgungsauslegung ist noch zu verifizieren.

## 3. Festgelegte bzw. bevorzugte Eckdaten

| Bereich | Arbeitsstand |
|---|---|
| Fahrzeug | 2026 Ford Transit Diesel-Wohnmobil |
| Fahrzeuganschluss | OBD-II |
| Eingang UBIN | 10–18 V DC Betriebsbereich |
| CAN-Controller | Microchip MCP2518FD |
| Isolierter CAN-FD-Transceiver | TI ISO1042-Q1 |
| Logikversorgung | 3,3 V |
| Isolierte Versorgung | SN6501 mit Übertrager, Gleichrichtung und Filterung |
| Galvanische Trennung | zwingend zwischen Fahrzeug-Bus und externer Controller-/SPI-Seite |
| Hauptregler-Kandidat | TI TPS54360B-Q1, 3,3-V-Buck |
| Terminierung | 120 Ω über Jumper/DIP zuschaltbar, standardmäßig AUS |
| Erstinbetriebnahme | passiver Listen-only-Betrieb |

## 4. CAN- und OBD-II-Schnittstelle

Übliche OBD-II-Belegung:
- Pin 6: CAN_H
- Pin 14: CAN_L
- Pin 4/5: Masse
- Pin 16: Batteriespannung

Diese Belegung ist vor Anschluss am konkreten Fahrzeug zu prüfen. Insbesondere darf nicht vorausgesetzt werden, dass ein internes CAN-FD-Netz des Fahrzeugs am OBD-II-Port als CAN-FD zugänglich ist. Bus-Typ, Bitraten, Gateway-Verhalten und Diagnosefreigaben müssen am Fahrzeug ermittelt werden.

### Terminierung

Ein 120-Ω-Abschlusswiderstand zwischen CAN_H und CAN_L wird über Jumper oder DIP-Schalter zuschaltbar vorgesehen. Standardstellung: AUS. Bei Anschluss an einen bereits korrekt terminierten Fahrzeugbus darf kein zusätzlicher Abschluss ohne Messung zugeschaltet werden.

### Schutz

Eine geeignete CAN-TVS-/ESD-Schutzbeschaltung ist vorzusehen und möglichst nahe am Busanschluss zu platzieren. Bauteiltyp und Dimensionierung sind noch offen.

## 5. Galvanische Trennung

Der ISO1042-Q1 ist als isolierter CAN-FD-Transceiver vorgesehen. Die Logikseite liegt beim MCP2518FD; die Busseite wird aus einer galvanisch getrennten Versorgung gespeist.

Die SN6501-Schaltung einschließlich Übertrager, Sekundärgleichrichtung, Filterung und TVS ist separat nach Datenblatt ausgearbeitet. Spannungsfestigkeit, Isolationsabstände und verfügbare Leistung müssen im Gesamtdesign zusammen geprüft werden.

Vor Layoutfreigabe sind die exakte ISO1042-Q1-Bestellvariante, Pinbelegung, Versorgungsspannungen, CAN-FD-Datenrate, Common-Mode-Bereich und thermischen Randbedingungen anhand des aktuellen Datenblatts zu verifizieren.

## 6. Versorgung

### Eingang

UBIN ist für 10–18 V DC Betriebsversorgung vorgesehen. Dieser Bereich ist nicht mit der maximalen Automotive-Transientenspannung gleichzusetzen.

Vor dem Buck-Regler ist eine Automotive-Eingangsschutzstufe vorzusehen:
- Verpolschutz
- Überspannungs-/Transientenschutz
- Eingangsfilterung
- geeignete Sicherung bzw. Strombegrenzung

### 3,3-V-Regler

Als Kandidat ist der TI TPS54360B-Q1 vorgesehen. Er ist ein asynchroner Buck-Regler; die externe Beschaltung umfasst unter anderem Freilaufdiode, Induktivität sowie Ein- und Ausgangskondensatoren und Feedback-Netzwerk.

Die konkrete Dimensionierung ist noch offen. Zielgröße für die Platine ist eine 3,3-V-Versorgung; die tatsächliche Lastbilanz muss vor Bauteilfestlegung erstellt werden.

### Isolierte Versorgung

Der SN6501 wird von der 3,3-V-Logikseite angesteuert. Übertrager und Sekundärbeschaltung erzeugen die galvanisch getrennte Versorgung für die Busseite des ISO1042-Q1. Die Leistungsreserve ist anhand des realen Lastbedarfs zu prüfen.

### Quellenwahl MAIN/AUX

- MAIN: Versorgung aus OBD-II Pin 16.
- AUX: separate externe 12-V-Labornetzteilversorgung.
- Gewünscht ist eine Prioritätsumschaltung: MAIN hat Vorrang; AUX soll nur übernehmen, wenn MAIN nicht verfügbar ist.

Die konkrete Power-Mux-Schaltung und die Ein-/Ausschaltschwellen einschließlich Hysterese sind noch nicht final festgelegt.

## 7. Vorläufige Bauteilübersicht

| Funktion | Bauteil / Lösung | Status |
|---|---|---|
| CAN-FD-Controller | MCP2518FD | vorgesehen |
| Isolierter CAN-FD-Transceiver | TI ISO1042-Q1 | vorgesehen; Variante/Datenblatt prüfen |
| Isolierter DC/DC-Treiber | TI SN6501 | Schaltung separat ausgearbeitet |
| 3,3-V-Buck | TI TPS54360B-Q1 | Kandidat; Dimensionierung offen |
| CAN-Schutz | CAN-TVS/ESD-Bauteil | offen |
| CAN-Terminierung | 120 Ω + Jumper/DIP | vorgesehen, default AUS |
| MAIN/AUX-Umschaltung | Power-Mux / Prioritätsumschaltung | offen |
| Automotive-Eingangsschutz | Verpol-/Transientenschutz/Filter | offen |

## 8. Anschlüsse und Signale

Vorgesehene bzw. zu prüfende Anschlüsse:
- UBIN
- Logik-GND
- SPI: SCK, MOSI, MISO, CS
- zusätzliche Controller-Signale: INT, RESET (falls benötigt)
- CAN_H und CAN_L
- isolierte Fahrzeug-/Busseite
- optional Standby-/Enable-Steuerung

Die Masseführung muss die galvanische Trennung konsequent einhalten. Logik-GND und Fahrzeug-/Bus-GND dürfen nicht unbeabsichtigt über Stecker, Schirm, Messpunkte oder Montageelemente verbunden werden.

## 9. Layout-Hinweise

- Isolationsbarriere zwischen Logik- und Fahrzeugseite klar definieren.
- Kriech- und Luftstrecken gemäß Bauteildatenblatt und anzuwendenden Normen einhalten.
- Keine Kupferflächen, Vias oder Signale über die Isolationsbarriere führen.
- CAN-Schutz nahe am Busanschluss platzieren.
- CAN-Leitungspaar kurz und differentiell symmetrisch führen.
- Buck-Schaltknoten und Stromschleifen kompakt halten.
- Wärmeabfuhr des TPS54360B-Q1 gemäß Datenblatt und Kupferflächenplanung sicherstellen.
- Mess- und Testpunkte auf beiden galvanisch getrennten Seiten getrennt vorsehen.

## 10. Offene Punkte / nächste Schritte

1. OBD-II-Pinbelegung und tatsächlich verfügbaren Bustyp am Fahrzeug messen.
2. ISO1042-Q1-Variante und Datenblattparameter final bestätigen.
3. 3,3-V-Lastbilanz einschließlich MCP2518FD, Host-Schnittstelle und SN6501 erstellen.
4. TPS54360B-Q1-Schaltung dimensionieren und Bauteile auswählen.
5. Automotive-Eingangsschutz für die realen Transienten festlegen.
6. MAIN/AUX-Power-Mux inklusive Schwellen und Hysterese dimensionieren.
7. CAN-TVS/ESD-Bauteil auswählen.
8. Schaltplan und PCB-Layout erstellen und Review durchführen.
9. Erstinbetriebnahme strombegrenzt und zunächst passiv/listen-only durchführen.

---
**Hinweis:** Dieses Dokument beschreibt den aktuellen Konzeptstand. Es ersetzt weder Datenblattprüfung noch Schaltungsreview, Automotive-Validierung oder Messungen am konkreten Fahrzeug.

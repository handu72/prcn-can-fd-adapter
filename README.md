# PRCN CAN-FD Adapter

Entwicklung eines galvanisch isolierten CAN-FD-Diagnoseadapters für den Einsatz am OBD-II-Anschluss eines 2026er Ford Transit.

## Projektstatus

Früher Hardware-Entwurf. Bauteilauswahl und Versorgungstopologie sind teilweise festgelegt; Schaltungsdetails, Dimensionierung und Fahrzeugtests stehen noch aus. Angaben in den Dokumenten sind daher als Arbeitsstand und nicht als freigegebene Fertigungsdaten zu verstehen.

## Projektstruktur

- `docs/` – Architektur, Entscheidungen und technische Dokumentation
- `hardware/schematics/` – Schaltplan-Dateien
- `hardware/pcb/` – Leiterplatten-Layout und Fertigungsdaten
- `bom/` – Stücklisten
- `firmware/` – Firmware und Host-Beispiele
- `notes/` – Messungen, Tests und offene Punkte

## Einstieg

Siehe [CAN-FD Board Overview](docs/can_fd_board_overview.md).

## Grundprinzip

OBD-II / Fahrzeug-CAN ↔ CAN-FD-Transceiver mit galvanischer Trennung ↔ MCP2518FD (SPI) ↔ externer Host.

Der erste Inbetriebnahmeschritt soll passiv und ohne aktive Buskommunikation erfolgen. Ob am OBD-II-Anschluss des konkreten Fahrzeugs CAN-FD verfügbar ist, muss am Fahrzeug verifiziert werden.

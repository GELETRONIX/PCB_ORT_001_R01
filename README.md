# PCB_ORT_001_R01 – ORT-Trolley Reglerplatine

KiCad-10-Projekt `GTX_PCB_ORT_001_R01` (im Repository ORT_MQTT: `ORT_Trolley_Regler`): eine Platine 154 × 90 mm, 4 Lagen, für den ORT-Trolley.

- ESP32-S3-WROOM-1U mit Kamera-Anschluss (OV5640), USB-C, Qwiic/OLED
- Eingang Akku 10S (XT60) mit LM5060-Hauptschalter, Verpolungsschutz und Ladeeingang
- Wandler 24 V, 5 V, 3,3 V
- zwei Motorregler STSPIN32G4 (M0 Fahren, M1 Wenden) mit Bremswiderstand
- Treffersensor-Eingang (Piezo) am Wendemotor-Regler

## Inhalt

| Datei | Inhalt |
|---|---|
| `GTX_PCB_ORT_001_R01.kicad_pro` | KiCad-Projekt (Schaltplan mit Unterblättern, Platine) |
| `GTX_PCB_ORT_001_R01_Schaltplan.pdf` | Schaltplan als PDF |
| `GTX_PCB_ORT_001_R01_top.png`, `_bottom.png`, `_3d.png`, `_3d_oben.png` | Ansichten |
| `ORT.pretty`, `ORT.kicad_sym`, `3d/` | eigene Footprints, Symbole, 3D-Modelle |
| `erc.json`, `drc.json` | Prüfberichte (ERC 0 Fehler, DRC 0 Fehler, 0 offen) |
| `fertigung/`, `GTX_PCB_ORT_001_R01_fertigung.zip` | Fertigungsdaten: Gerber, Bohrdaten, Stückliste, Bestückungsdatei, Ordner `ansicht` mit STEP der Baugruppe und Bildern |
| `RFQ_PCBA.md`, `RFQ_PCBA.pdf` | Fertigungsanfrage PCBA (englisch, 100 Stück) |
| `Anfrage_PCBA_DE.md`, `Anfrage_PCBA_DE.pdf` | Fertigungsanfrage PCBA (deutsch, 5 Vorabmuster und 100 Stück nach Freigabe) |

![Unterseite](GTX_PCB_ORT_001_R01_bottom.png)
![Oberseite 3D](GTX_PCB_ORT_001_R01_3d_oben.png)

## Stand

Schaltplan und Layout werden von Python-Skripten erzeugt (Repository ORT_MQTT, `ORT-Trolley/cad`, Stand 2f7d05c);
Änderungen dort vornehmen, nicht von Hand in KiCad. Die Fertigungsdaten sind erzeugt, aber noch von keinem Hersteller geprüft (DFM); die Stückliste nennt Hersteller und Herstellernummer je Zeile,
davon ist nur ein Teil bei Distributoren nachgesehen. Die Schaltung ist nicht aufgebaut und nicht gemessen.

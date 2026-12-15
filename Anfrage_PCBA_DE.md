# Anfrage: Leiterplatte und Bestückung GTX_PCB_ORT_001_R01

**Anfragender:** Geletronix GmbH, Campusallee 24a, 51379 Leverkusen (USt-IdNr. DE453357990)
**Ansprechpartner:** Gerhard Lechner, info@geletronix.com, +49 172 2998673
**Datum:** 15.12.2026
**Projekt:** GTX_PCB_ORT_001_R01, Reglerplatine (ESP32-S3 und zwei Motorregler), Revision R01

Sehr geehrte Damen und Herren,

wir bitten um Ihr Angebot für die Fertigung und Bestückung der unten beschriebenen Baugruppe, einschließlich Leiterplatte und Materialbeschaffung. Alle Fertigungsdaten liegen im Anhang `GTX_PCB_ORT_001_R01_fertigung.zip`.

![Unterseite (Bestückungsseite)](GTX_PCB_ORT_001_R01_bottom.png)

*Unterseite mit allen SMD-Bauteilen. Die Ansicht ist von unten, also gespiegelt.*

![Oberseite mit den Steckverbindern](GTX_PCB_ORT_001_R01_3d_oben.png)

*Oberseite: nur die vier bedrahteten Steckverbinder.*

## 1. Mengen und Ablauf

| Los | Menge | Zweck |
|---|---|---|
| 1 – Vorabmuster | 5 Stück | Inbetriebnahme und Prüfung bei uns |
| 2 – Lieferung | 100 Stück | Abruf erst nach unserer schriftlichen Freigabe von Los 1 |

- Los 2 ist an die Freigabe von Los 1 gebunden. Die Baugruppe ist neu und noch nicht aufgebaut worden; nach der Prüfung der Muster können sich Bauteilwerte oder das Layout ändern (dann Revision R02).
- Bitte bieten Sie beide Lose getrennt an und nennen Sie, welche Einmalkosten bei einer Layoutänderung zwischen Los 1 und Los 2 erneut anfallen.
- Bitte nennen Sie, ob Sie das Material für Los 2 schon mit Los 1 beschaffen würden und wer bei einer Änderung das Risiko für bereits gekauftes Material trägt.

## 2. Leiterplatte

| Merkmal | Vorgabe |
|---|---|
| Abmessungen | 154,0 mm × 90,0 mm, rechteckig; Nutzen nach Ihrer Wahl |
| Lagen | 4 |
| Material | FR-4, Tg ≥ 150 °C |
| Enddicke | 1,6 mm |
| Kupfer, alle 4 Lagen | 35 µm Endkupfer. Auch die Innenlagen 35 µm (nicht 18 µm) – sie führen Motorstrom. |
| Lagenaufbau | Ihr Standardaufbau, keine Impedanzkontrolle |
| Kleinste Leiterbahn / Abstand | 0,15 mm / 0,15 mm |
| Durchkontaktierungen | 0,6 mm Pad / 0,3 mm Bohrung (746 Stück) und 0,8 mm / 0,4 mm (256 Stück), mit Lötstopplack abgedeckt |
| Kleinste Bohrung | 0,2 mm (36 Wärme-Vias in Bauteilpads, nicht gefüllt) |
| Durchkontaktierte Langlöcher | 4 (Gehäuse der USB-C-Buchse, 0,6 mm breit) |
| Nicht durchkontaktierte Bohrungen | 13 (darunter 8 Befestigungsbohrungen 3,2 mm) |
| Kupferabstand zum Rand | ≥ 0,4 mm |
| Oberfläche | chemisch Nickel/Gold (ENIG) |
| Lötstopplack | grün, beidseitig |
| Bestückungsdruck | weiß, beidseitig |
| Elektrische Prüfung | 100 % |
| Abnahme | IPC-A-600 Klasse 2, RoHS-konform |

## 3. Bestückung

| Merkmal | Wert |
|---|---|
| SMD-Bauteile | 304, **alle auf der Unterseite** (in den Daten „B“ bzw. „bottom“) |
| SMD-Lötstellen | 1103 |
| Bedrahtete Bauteile | 16 (52 Lötstellen): 12 auf der Unterseite, 4 Steckverbinder auf der Oberseite |
| Stücklistenpositionen | 107 |
| Kleinste Bauform | 0603 |
| Feinraster | 2 × QFN-64, Raster 0,5 mm, 9 × 9 mm, mit Massefläche (STSPIN32G4); 1 × FPC-Buchse Raster 0,5 mm, 24-polig |
| Weitere | 1 × Funkmodul ESP32-S3-WROOM-1U; 15 × Leistungs-MOSFET TDSON-8 (5 × 6 mm) |
| Lot | bleifrei (SAC305), No-Clean |
| Prüfung | AOI für alle Baugruppen; Röntgen der beiden QFN-64 |
| Abnahme | IPC-A-610 Klasse 2 |

Hinweise:

- Auf der Oberseite sitzen nur die 4 bedrahteten Steckverbinder J1, J2, J3 und J4. Ihre Lötstellen liegen auf der Unterseite zwischen SMD-Bauteilen; wir rechnen dort mit Hand- oder Selektivlöten.
- 8 Elektrolytkondensatoren (radial, 10 mm Durchmesser) und ein axialer Drahtwiderstand 5 W sind bedrahtete Bauteile auf der Unterseite.
- J5 wird **nicht bestückt** (in der Stückliste als DNP markiert). Dort löten wir selbst ein Kabel ein.
- Kein Programmieren, kein Funktionstest, keine Schutzlackierung.

## 4. Material

Wir bitten um ein Angebot mit **vollständiger Materialbeschaffung durch Sie**.

- Die Stückliste nennt für jede Position Hersteller und Herstellernummer.
- Halbleiter und Steckverbinder: nur das genannte Originalteil. Die wichtigsten stehen zusätzlich in der Tabelle unten.
- Widerstände und Keramikkondensatoren: Die Herstellernummer in der Stückliste ist unser Vorschlag. Ein anderes Fabrikat ist zulässig, wenn Wert, Toleranz, Spannung, Dielektrikum und Bauform gleich sind.
- Elektrolytkondensatoren 220 µF / 63 V (C123–C126, C223–C226): Rubycon 63ZLJ220M10X16, 10 mm × 16 mm, Raster 5 mm. Bei einem Ersatztyp: **Bauhöhe höchstens 20 mm** über der Leiterplatte, niederohmige Ausführung, 105 °C.
- Bitte senden Sie uns Ihre Beschaffungsliste mit Herstellernummern **vor** dem Einkauf zur Freigabe.
- Ist ein Teil nicht oder nur mit langer Lieferzeit erhältlich, bitten wir um Rückmeldung. Kein Ersatz ohne unsere Freigabe.
- Bitte nennen Sie, ob wir einzelne Teile beistellen können, falls sie bei Ihnen nicht kurzfristig verfügbar sind.

| Menge | Referenz | Bauteil | Hersteller |
|---|---|---|---|
| 2 | U101, U201 | STSPIN32G4 | STMicroelectronics |
| 1 | U6 | ESP32-S3-WROOM-1U-N16R8 | Espressif |
| 13 | Q101 … Q207 | BSC030N08NS5 | Infineon |
| 2 | Q1, Q4 | BSC040N10NS5 | Infineon |
| 1 | U1 | LM5060 | Texas Instruments |
| 1 | U2 | TPS54360DDA | Texas Instruments |
| 1 | U3 | LM5164DDA | Texas Instruments |
| 2 | U10, U11 | TLV75528PDBV, TLV75515PDBV | Texas Instruments |
| 1 | U7 | AP7361C-33E | Diodes Inc. |
| 1 | U102 | MCP1416 | Microchip |
| 1 | U9 | USBLC6-2SC6 | STMicroelectronics |
| 2 | L1, L2 | SRR1260-470M | Bourns |
| 1 | J6 | FH12-24S-0.5SH | Hirose |
| 1 | J7 | USB4105 (USB-C, 16-polig) | GCT |
| 2 | J1, J2 | 1-770182-1 (Mini-Universal MATE-N-LOK, 9-polig) | TE Connectivity |
| 1 | J4 | 1-770870-1 (Mini-Universal MATE-N-LOK, 3-polig) | TE Connectivity |
| 1 | J3 | XT60-M (stehend in der Leiterplatte) | AMASS |

Die Mengen gelten je Baugruppe.

## 5. Daten im Anhang

| Datei | Inhalt |
|---|---|
| `gerber/*.gtl, .g1, .g2, .gbl` | Kupfer: Oberseite, Innenlage 1, Innenlage 2, Unterseite |
| `gerber/*.gts, .gbs` | Lötstopplack oben, unten |
| `gerber/*.gtp, .gbp` | Lotpaste oben, unten |
| `gerber/*.gto, .gbo` | Bestückungsdruck oben, unten |
| `gerber/*.gm1` | Platinenumriss |
| `gerber/*-PTH.drl, *-NPTH.drl` | Bohrdaten (Excellon, mm), dazu Bohrpläne als PDF |
| `bestueckung/GTX_PCB_ORT_001_R01_bom.csv` | Stückliste mit Hersteller und Herstellernummer |
| `bestueckung/GTX_PCB_ORT_001_R01_pos.csv` | Bestückungsdaten (mm, beide Seiten) |
| `ansicht/GTX_PCB_ORT_001_R01.step` | 3D-Modell der bestückten Baugruppe (STEP) |
| `ansicht/*.png` | Bilder: Oberseite, Unterseite, 3D-Ansichten |

Lagenfolge von oben nach unten: F_Cu – In1_Cu – In2_Cu – B_Cu. Das 3D-Modell dient nur der Ansicht; einige Bauteile sind darin vereinfacht dargestellt. Schaltplan (PDF) und KiCad-Projekt senden wir auf Wunsch zu.

## 6. Lieferung

- Lieferanschrift: Geletronix GmbH, Campusallee 24a, 51379 Leverkusen
- Lieferung frei Haus, einzeln in ESD-Beuteln verpackt.
- Bitte nennen Sie die Lieferzeit für Los 1 ab Auftrag und für Los 2 ab Freigabe.

## 7. Bitte im Angebot angeben

1. Preis je Los, getrennt nach Leiterplatte, Material, Bestückung und Einmalkosten (Schablone, Rüsten, Programme).
2. Lieferzeit je Los und Bauteile mit mehr als 2 Wochen Lieferzeit.
3. Ob 35 µm Endkupfer auf den Innenlagen bei 0,15 mm Leiterbahn und Abstand bei Ihnen möglich ist.
4. Ob die 0,2-mm-Bohrungen der Wärme-Vias in den Pads so fertigbar sind oder eine größere Bohrung nötig ist.
5. Ergebnis Ihrer Fertigbarkeitsprüfung (DFM) vor Fertigungsbeginn.
6. Zahlungsbedingungen und Bindefrist des Angebots.
7. Welche Angaben Ihnen noch fehlen.

Für Rückfragen stehen wir gern zur Verfügung.

Mit freundlichen Grüßen

Gerhard Lechner
Geletronix GmbH

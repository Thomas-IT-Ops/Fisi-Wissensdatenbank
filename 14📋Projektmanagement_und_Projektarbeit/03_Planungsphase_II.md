
**Tags:** `#[Projektmanagement]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Diese Lektion behandelt die **Planungsphase II** im Projektmanagement: vom **Projektstrukturplan (PSP)** und der **Vorgangsliste** (Aufwand vs. Dauer) über **Netzplan** (Vorwärts-/Rückwärtsrechnung, Puffer, kritischer Pfad), **Gantt-Diagramm** und **Meilensteine** bis hin zu **Ressourcenplan** (Kapazität, Bedarf, Auslastung), **Kostenplan** (Budgetabgleich, Kürzungen, Reserve) und **Qualitätsplan** (SMART-Ziele, Prüfpunkte, Abschlussprüfung nach FIAusbV) – am Beispiel der **Elbphilharmonie** und des Fallprojekts **„Tischreservierung Bella Napoli“**[cite: 67, 68, 70, 89, 94, 97, 100].

---

## 1. Projektstrukturplan, Vorgangsliste, Aufwand & Dauer

> [!WARNING] **Praxis-Warnung: Unvollständige Planung vor Beauftragung (Beispiel Elbphilharmonie)**
> Für das Konzerthaus Elbphilharmonie waren 2007 ursprünglich rund **77 Mio. €** veranschlagt; bis April 2013 stieg der Kostenstand auf **789 Mio. €** (mehr als das Zehnfache)[cite: 68, 69]. Nach Olaf Scholz hätte man das Gebäude zunächst fertig planen und erst dann die Aufträge erteilen sollen, um realistische Rahmenbedingungen und Kosten von Beginn an zu erkennen[cite: 68, 69].

### Vom Arbeitspaket zum Vorgang
* **Projektstrukturplan (PSP):** Gliedert das Projekt in Arbeitspakete und zeigt, **welche Arbeit anfällt** (z. B. Paket `2 Shop-Modul` mit `2.1 Shop-Modul installieren`, `2.2 Tische und Zeiten einstellen`, `2.3 Personalkonten anlegen`).
* **Vorgang:** Tätigkeit im Zeitplan aus einem oder mehreren Arbeitspaketen, beschrieben durch vier zentrale Angaben:
  * **Dauer** in Arbeitstagen (`AT`)
  * **Vorgänger**, die abgeschlossen sein müssen
  * **Aufwand** in Personenstunden (`Ph`)
  * **Zuständigkeit** (Person, Rolle oder Stelle)

### Aufwand vs. Dauer
* **Aufwand (`Ph`):** Gesamte Arbeitszeit aller Beteiligten für einen Vorgang – bildet die Grundlage für die **Kosten**.
* **Dauer (`AT`):** Zeitspanne vom Beginn bis zum Ende eines Vorgangs – bestimmt den **Termin**.
* **Wichtig:** Ein höherer Aufwand führt nicht zwingend zu einer langen Dauer (z. B. `1.2 Pflichtenheft freigeben lassen`: `12 Ph` verteilt auf `10 AT`, weil Luigi neben dem laufenden Betrieb liest), und umgekehrt bedeutet ein Aufwand von `14 Ph` (`Giulia 10 h`, `Entwicklung 4 h`) bei einer Stunde Test pro Tag neben Ausbildung und Betrieb eine Dauer von **10 Arbeitstagen** (die Entwicklung arbeitet parallel/nebenher)

### Vorgangsliste (Fall „Tischreservierung“)

| Nr. | Vorgang | Dauer | Vorgänger |
| :--- | :--- | :---: | :--- |
| **1.1** | Kick-off durchführen | `1 AT` | keiner |
| **1.2** | Pflichtenheft freigeben lassen | `10 AT` | `1.1` |
| **2.1** | Shop-Modul installieren | `3 AT` | `1.2` |
| **2.2** | Tische, Zeiten und Konten einstellen | `4 AT` | `2.1` |
| **3.1** | Zugangspunkt montieren | `2 AT` | `1.2` |
| **3.2** | Tablet am Tresen einrichten | `2 AT` | `2.1, 3.1` |
| **3.3** | Druck der Tagesliste einrichten | `2 AT` | `2.2` |
| **4.1** | Shop-Datenbank unter Last testen | `5 AT` | `2.2` |
| **4.2** | Reservierung mit Prüffällen testen | `10 AT` | `3.2, 3.3, 4.1` |
| **4.3** | Personal einweisen | `1 AT` | `4.2` |[cite: 73]

*(Hinweis: Vorgang `2.2` umfasst die Pakete `2.2` und `2.3`; nach der Abnahme folgt `1.3`.)

---

## 2. Netzplan, Puffer, kritischer Pfad & Gantt-Diagramm

### Aufbau eines Vorgangsknotens
Jeder Knoten enthält den Vorgang, seine **Dauer** (in `AT`) sowie sechs Zeitwerte:
* **FAZ:** Frühester Anfangszeitpunkt
* **FEZ:** Frühester Endzeitpunkt
* **SAZ:** Spätester Anfangszeitpunkt
* **SEZ:** Spätester Endzeitpunkt
* **GP:** Gesamtpuffer
* **FP:** Freier Puffer

Die Werte kennzeichnen Zeitpunkte am Ende eines Arbeitstags (ohne „plus eins“); `FAZ = 11` bedeutet den Beginn am Morgen des `12.` Arbeitstags.

### Rechenregeln (Vorwärts-, Rückwärtsrechnung & Puffer)
* **Vorwärtsrechnung** (Start beim ersten Vorgang bei `0`):
  $$\text{FEZ} = \text{FAZ} + \text{Dauer}$$
  $$\text{FAZ} = \max(\text{FEZ}_{\text{Vorgänger}})$$
* **Rückwärtsrechnung** (am letzten Vorgang gilt $\text{SEZ} = \text{FEZ}$):
  $$\text{SAZ} = \text{SEZ} - \text{Dauer}$$
  $$\text{SEZ} = \min(\text{SAZ}_{\text{Nachfolger}})$$
* **Puffer und kritischer Pfad**:
  $$\text{GP} = \text{SAZ} - \text{FAZ}$$
  $$\text{FP} = \min(\text{FAZ}_{\text{Nachfolger}}) - \text{FEZ}$$
  * **Gesamtpuffer (`GP`):** Spielraum, um den ein Vorgang verschoben werden kann, ohne das **Projektende** zu verschieben
  * **Freier Puffer (`FP`):** Spielraum, um den ein Vorgang verschoben werden kann, ohne den frühesten Beginn eines **Nachfolgers** zu verschieben
  * **Kritischer Pfad:** Folge aller Vorgänge mit $\text{GP} = 0$; Verzug auf dem kritischen Pfad verschiebt das Projektende

### Gelöster Netzplan (Fall „Tischreservierung“)
* **Projektdauer:** **34 Arbeitstage**
* **Kritischer Pfad:** `1.1` $\rightarrow$ `1.2` $\rightarrow$ `2.1` $\rightarrow$ `2.2` $\rightarrow$ `4.1` $\rightarrow$ `4.2` $\rightarrow$ `4.3` ($1 + 10 + 3 + 4 + 5 + 10 + 1 = 34\text{ AT}$)

| Vorgang | Dauer | FAZ | FEZ | SAZ | SEZ | GP | FP | Kritisch? |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1.1** Kick-off | `1` | `0` | `1` | `0` | `1` | `0` | `0` | Ja |
| **1.2** Pflichtenheft | `10` | `1` | `11` | `1` | `11` | `0` | `0` | Ja |
| **2.1** Shop-Modul | `3` | `11` | `14` | `11` | `14` | `0` | `0` | Ja |
| **2.2** Tische, Konten | `4` | `14` | `18` | `14` | `18` | `0` | `0` | Ja |
| **3.1** Zugangspunkt | `2` | `11` | `13` | `19` | `21` | `8` | `1` | Nein |
| **3.2** Tablet | `2` | `14` | `16` | `21` | `23` | `7` | `7` | Nein |
| **3.3** Druck | `2` | `18` | `20` | `21` | `23` | `3` | `3` | Nein |
| **4.1** Lasttest | `5` | `18` | `23` | `18` | `23` | `0` | `0` | Ja |
| **4.2** Prüffälle | `10` | `23` | `33` | `23` | `33` | `0` | `0` | Ja |
| **4.3** Einweisung | `1` | `33` | `34` | `33` | `34` | `0` | `0` | Ja |[cite: 80, 81]

> [!TIP] **Puffer-Wirkung im Blick behalten**
> Vorgang `3.1` (`GP = 8`, `FP = 1`) kann um `1 AT` verzögert werden, ohne `3.2` (`FAZ = 14`) zu verschieben; verschiebt sich `3.1` um `5 AT`, verbraucht er seinen freien Puffer und nutzt `4 AT` des Gesamtpuffers von `3.2` (`GP = 7`), sodass `4.2` (`FAZ = 23`) weiterhin pünktlich startet[cite: 78, 81, 82, 86, 87].

### Meilensteine, Gantt-Diagramm & Abgrenzung zum Netzplan
* **Meilenstein:** Ereignis ohne Dauer (`0 AT`), an dem ein wichtiges Ergebnis nachprüfbar vorliegt (im Gantt als Raute dargestellt):
  * `Mo 11.01.`: Projektstart (Kick-off)
  * `Mo 25.01.`: **M1** Pflichtenheft freigegeben
  * `Do 11.02.`: **M2** Testbetrieb beginnt (Modul, Tablet, Druck und Lasttest fertig)
  * `Do 25.02.`: **M3** Abnahme (`AK1`–`AK8` bestanden, Luigi unterschreibt)
  * `Fr 26.02.`: Inbetriebnahme; `Fr 19.03.`: späteste Inbetriebnahme laut Projektauftrag
* **Netzplan vs. Gantt-Diagramm:** Der **Netzplan** bildet Abhängigkeiten, Puffer und den kritischen Pfad ab und dient der Steuerung bei Verzug; das **Gantt-Diagramm** zeigt Vorgänge als Balken über Kalenderdaten mit Meilensteinen und vermittelt Terminübersichten.

<details>
<summary><b>Übung: Fünf Arbeitstage Verzug – welcher Vorgang darf das?</b></summary>

* **D (`3.1 Zugangspunkt montieren`)** darf um `5 AT` später fertig werden, ohne dass sich die Abnahme am `25.02.` verschiebt, da `3.1` einen Gesamtpuffer von `8 AT` besitzt (`3.2` hat `7 AT` Gesamtpuffer)[cite: 81, 86, 87].
* Vorgänge auf dem kritischen Pfad (`2.2`, `4.1`) haben `GP = 0` und würden das Ende sofort verschieben[cite: 78, 81, 86].

</details>
---

## 3. Ressourcenplan, Kostenplan, Qualitätsplan & Abschlussprüfung

### Kapazität, Bedarf & Auslastung
* **Kapazität:** Verfügbare Arbeitszeit einer Person/Stelle für das Projekt je Zeitraum (z. B. `Nora Brandt: 6 h/Woche`, `Entwicklung: 20 h/Woche`, `Systemintegration: 8 h/Woche`, `Giulia: 5 h/Woche`, `Hoster: Fenster 04.–10.02.`)
* **Bedarf:** Stunden eines Vorgangs, gleichmäßig auf seine Arbeitstage verteilt und je Woche aufsummiert
* **Auslastung:**
  $$\text{Auslastung} = \frac{\text{Bedarf}}{\text{Kapazität}}$$
  Liegt die Auslastung über `100 %`, besteht eine **Überlast** (z. B. `Systemintegration` in `KW 4`: `9 h` Bedarf bei `8 h` Kapazität = `112,5 %`, gerundet `113 %` durch `3.1` und `3.2`)
* **Kapazitätsausgleich:** Durch Verschieben von `3.2 Tablet` im vorhandenen Gesamtpuffer (z. B. in die Woche ab `08.02.`, `Mo 08.02.` bis `Di 09.02.`) sinkt die Auslastung in `KW 4` auf `6 h` (`75 %`) und in `KW 6` auf `6 h` (`75 %`), ohne den Abnahmetermin zu gefährden.

### Kostenplan & Budgetabgleich
* **Erste Fassung (Summe `10.516 €`):** Personal (`7.125 €` aus `72 h` Vorgängen + `3 h` Abschlussbericht à `95 €`), `F12 Absage durch den Gast` (`8 h` à `95 €` = `760 €`), Lizenz Shop-Modul (`590 €`), Hardware (`540 €` für Tablet `380 €` + Zugangspunkt `160 €`), Hoster (`545 €` für Lasttest `450 €` + tägliche Sicherung `95 €`) sowie Reserve (`10 %` von `9.560 €` = `956 €`).
* **Budgetvergleich (`10.000 €` netto):** Die erste Fassung liegt `516 €` über dem Budget; laufende Betriebskosten (z. B. `22 €/Monat`) gehören nicht zum Projektbudget.
* **Sinnvolle Kürzung (`B: F12 Absage durch den Gast streichen`):** `F12` ist eine **Kann-Anforderung**; durch den Wegfall sinken die Kosten auf `9.680 €` (inkl. `880 €` Reserve), während alle **Muss-Anforderungen** sowie wichtige Sicherheits-/Qualitätsprüfungen erhalten bleiben; Scope-Kürzungen entscheidet der Auftraggeber (Luigi).

### Qualitätsplan & IHK-Abschlussprüfung Teil 2
* **SMART-Qualitätsziele:** Statt vager Vorgaben (wie *„Die Reservierung soll auch samstags laufen“*) werden Lastszenario, messbare Erfolgskriterien, Abstimmung, Realisierbarkeit und Termin festgelegt (z. B. samstags `18–21 Uhr`, alle Testreservierungen bestätigt, kein Abbruch von Testbestellungen, Nachweis bis `Mi 10.02.2027`).
* **Prüfpunkte im Qualitätsplan:** Legen Prüfgegenstand, Grundlage, Verantwortliche und Zeitpunkt fest (z. B. Pflichtenheft-Prüfung bis `M1 Mo 25.01.`, Lasttest `04.–10.02.`, WLAN-Test `Sa 13.02.`, Prüffälle `11.–24.02.`, Wiederherstellung aus Backup im Testbetrieb, Zeitmessung telefonische Reservierung `Do 25.02.`).

> [!STATS] **IHK-Abschlussprüfung Teil 2: Zeitplanung im Projektantrag (FIAusbV)**
> Gesetzliche Obergrenzen (inklusive Dokumentation): **40 Stunden** in der **Systemintegration** (§ 20 Abs. 2 FIAusbV) und **80 Stunden** in der **Anwendungsentwicklung** (§ 12 Abs. 2 FIAusbV) – typischerweise gegliedert in *Analyse*, *Planung und Entwurf*, *Durchführung*, *Test* und *Dokumentation*[cite: 100].

---

##### ⚠️ IHK-Prüfungsstolperfallen
* **Stolperfalle 1:** Aufwand (`Ph`) und Dauer (`AT`) gleichsetzen. $\rightarrow$ *Lösung:* Aufwand bestimmt Kosten und kann parallel oder über mehrere Tage verteilt anfallen; Dauer bestimmt den Termin im Zeitplan.
* **Stolperfalle 2:** Gesamtpuffer (`GP`) und freien Puffer (`FP`) verwechseln. $\rightarrow$ *Lösung:* `GP = SAZ - FAZ` bezieht sich auf das **Projektende**, `FP = min(FAZ_Nachfolger) - FEZ` auf den frühesten Beginn direkter **Nachfolger**.
* **Stolperfalle 3:** Beim Sparen am Budget Muss-Anforderungen oder notwendige Tests/Sicherheit streichen. $\rightarrow$ *Lösung:* Zuerst verzichtbare **Kann-Anforderungen** prüfen und Muss-Anforderungen sowie Abnahme-/Qualitätskriterien wahren.

---


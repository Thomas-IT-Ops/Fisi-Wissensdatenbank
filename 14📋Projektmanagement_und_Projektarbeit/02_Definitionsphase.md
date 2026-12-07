
**Tags:** `#[Projektmanagement]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Diese Lektion behandelt den Ablauf der **Definitionsphase** vom Ausgangsproblem über **Ist-Aufnahme** und **Ursache-Wirkungs-Analyse (Ishikawa)** hin zu **Zielhierarchie**, **Muss-/Kann-Anforderungen**, **Lastenheft und Pflichtenheft (DIN 69901-5)**, **Abnahmekriterien** sowie dem **Lösungskonzept mit Bewertungsmatrix** – durchgehend am Fallbeispiel **„Tischreservierung Bella Napoli“**[cite: 31, 37, 52, 64].

---

## 1. Ist-Aufnahme, Problem & Symptom

Vor der Zieldefinition wird erhoben, wie der aktuelle Ablauf tatsächlich funktioniert und welche Störungen vorliegen.

### Ist-Aufnahme & Befunde (Fall „Bella Napoli“)
* **Aktueller Ablauf:** Gäste rufen an; Personal nimmt nur ab 17 Uhr und nur bei freier Kapazität ab; Eintrag erfolgt ausschließlich in einem Reservierungsbuch am Tresen; daraus entsteht die Tagesliste.
* **Befunde aus Gesprächen:**
  * Samstags zwischen 18:00 und 21:00 Uhr bleiben Anrufe oft unbeantwortet.
  * Im Herbst wurde ein Tisch doppelt vergeben.
  * **Störungen 3 und 11:** Shop-Datenbank fällt unter Bestellspitze aus.
  * **Störung 9:** WLAN in der Küche reißt ab.

### Problem vs. Symptom
* **Problem:** Der Kernzustand, den das Projekt beheben soll – hier: **Gäste können nur per Anruf in das Buch am Tresen reservieren** (bzw. der Gast bekommt keinen sicheren Tisch).
* **Symptome:** Beobachtbare Folgen des Problems (z. B. unbeantwortete Anrufe samstags zwischen 18 und 21 Uhr, doppelte Tischvergabe im Herbst).
* **Technische Störungen:** Ausfälle der Shop-Datenbank unter Bestellspitze und instabiles Küchen-WLAN sind Symptome mit zunächst unbekannter Ursache, die im Projekt als **Risiken** für die neue Lösung berücksichtigt werden müssen.

> [!TIP] **Ursache-Wirkungs-Diagramm (Fischgräte / Ishikawa)**
> Am Kopf steht die Wirkung bzw. das Problem (z. B. *„Gast bekommt keinen sicheren Tisch“*); die Äste gliedern Einflussfaktoren wie **Mensch** (Personal in der Spitze gebunden), **Methode** (nur Telefon, nur ab 17 Uhr), **Material** (ein Buch an einem Ort) und **Technik** (Datenbank und WLAN gestört)[cite: 36, 65].

<details>
<summary><b>Praxistest: Problem oder Symptom?</b></summary>

* **A** (*Reservieren geht nur per Anruf ins Buch am Tresen*) $\rightarrow$ **Problem** (Ausgangszustand, den das Projekt löst)[cite: 35, 36].
* **B** (*Am Samstagabend nimmt oft niemand das Telefon ab*) $\rightarrow$ **Symptom** (Folge aus Methode/Personalbindung)[cite: 35, 36].
* **C** (*Im Herbst wurde ein Tisch an zwei Gäste vergeben*) $\rightarrow$ **Symptom** (Folge der manuellen Buchführung an einem Ort)[cite: 34, 35, 36].
* **D** (*Die Shop-Datenbank fiel unter der Bestellspitze aus*) $\rightarrow$ **Symptom** mit zunächst unbekannter Ursache / Projektrisiko[cite: 34, 35, 36].

</details>

> [!WARNING] **Praxis-Warnung: Unklare Ziele & mangelnde Machbarkeitsprüfung (Beispiel Lidl / eLWIS)**
> 2011 startete Lidl das SAP-basierte Warenwirtschaftsprojekt *eLWIS* und stoppte es im Juli 2018 (geschätzte Kosten: **ca. 500 Mio. €**), da die ursprünglichen Ziele mit vertretbarem Aufwand nicht erreichbar waren und die bestehende Eigenlösung weitergeführt wurde[cite: 32, 33]. Saubere Problem- und Zieldefinition in der Definitionsphase verhindert Fehlallokationen.

---

## 2. Ziele, Zielhierarchie & Anforderungen

### Tischplan & Ausgangslage (Bella Napoli)
* **Gastraum:** Tische `1, 2, 3` (je `2` Plätze), Tische `4, 5, 6, 7` (je `4` Plätze), Tisch `8` (`6` Plätze).
* **Terrasse:** Tische `9, 10` (je `2` Plätze), Tische `11, 12` (je `4` Plätze).
* **Anforderungen aus Luigis Nachricht:** Gäste buchen im Webshop; System sucht freien Tisch mit passendem Platz und bestätigt sofort mit Tischnummer (oder zeigt sofort an, wenn nichts frei ist); Giulia und Servicekraft tragen Telefonate am Tablet in **dieselbe Liste** ein; Tagesliste wird jeden Abend um `16:30 Uhr` gedruckt; Name und Telefonnummer der Gäste sehen nur berechtigte Personen im Betrieb.

### Zielhierarchie & Kategorien (Muss, Kann, Nicht-Ziel)
* **Zielhierarchie:** Gliedert das Oberziel (*Tisch ohne Anruf, eine Liste*) in Teilziele (*Reservierung im Webshop*, *Anrufe am Tablet*, *Tagesliste 16:30 Uhr*) und prüfbare Anforderungen.
* **Muss-Anforderungen:** Ausdrücklich vom Auftraggeber gefordert oder gesetzlich vorgeschrieben; fehlen sie, **scheitert die Abnahme.
* **Kann-Anforderungen:** Bringen zusätzlichen Nutzen, auf den verzichtet werden kann; **fallen bei Zeit- oder Budgetdruck zuerst weg.
* **Nicht-Ziele:** Ausdrücklich ausgeschlossene Leistungen zur Scope-Abgrenzung (z. B. *Napoli-App*, *Anzahlung*, *Bestellvorgang*) – fehlt ein Nicht-Ziel bei der Abnahme, ist das **kein Mangel**.

| Anforderung (A1–A8) | Einordnung | Begründung / Konsequenz |
| :--- | :--- | :--- |
| **A1** Webshop-Reservierung zeigt sofort Tischnummer | **Muss** | Kernfunktion aus Luigis Vorgabe |
| **A2** SMS-Erinnerung am Vortag | **Kann** | Zusatzkomfort; fällt bei Termin-/Datenschutzkonflikt zuerst weg |
| **A3** Reservierung in der Napoli-App | **Nicht-Ziel** | Ausdrücklich ausgeschlossen; kein Mangel bei Abnahme |
| **A4** Personal erfasst Anrufe am Tablet | **Muss** | Zentrale Voraussetzung für eine einheitliche Liste |
| **A5** Auswertung der Belegung je Wochentag | **Kann** | Auswertungswunsch; verzichtbar bei Zeitdruck |
| **A6** Gästedaten sieht nur das Personal | **Muss** | Von Luigi verlangt; schützt personenbezogene Daten |
| **A7** Anzahlung beim Reservieren | **Nicht-Ziel** | Ausdrücklich ausgeschlossen |
| **A8** Tagesliste wird um 16:30 Uhr gedruckt | **Muss** | Festgelegter täglicher Prozesspunkt |

### Zielkonflikte
* **A2 (SMS-Erinnerung) vs. A6 (Gästedaten):** Weitergabe von Telefonnummern an einen externen SMS-Dienst steht im Konflikt zum Schutz der Gästedaten; da A2 *Kann* und A6 *Muss* ist, hat A6 Vorrang[.
* **A8 (Tagesliste) vs. A6 (Gästedaten):** Die gedruckte Liste muss so abgelegt werden (außer Sicht der Gäste), dass Unbefugte keine Gästedaten einsehen können.
* **A1 (Tischnummer sofort) vs. Last am Samstagabend:** Gleichzeitige Bestellungen und Reservierungen im Webshop belasten das System zur Spitzenzeit.

---

## 3. Lastenheft, Pflichtenheft & Abnahmekriterien

### Abgrenzung nach DIN 69901-5
* **Lastenheft:** Vom **Auftraggeber** festgelegte Gesamtheit der Forderungen an Lieferungen und Leistungen des Auftragnehmers – beschreibt **was und wofür**.
* **Pflichtenheft:** Vom **Dienstleister (Auftragnehmer)** als Antwort auf das Lastenheft erstellt – beschreibt **wie und womit** und wird vor Beginn der Umsetzung (z. B. durch Luigi) freigegeben.

### Aufbau des Lastenhefts
1. **Ausgangssituation und Problem:** Aktueller Ablauf (nur Anruf ins Buch am Tresen).
2. **Ziele und Nicht-Ziele:** Zielkatalog sowie Abgrenzung von Nicht-Zielen.
3. **Funktionale Anforderungen:** Was das System tun soll (z. B. Webshop-Reservierung, Anrufe am Tablet erfassen, sortierte Tagesliste drucken, Nachvollziehbarkeit wer eingetragen hat).
4. **Nichtfunktionale Anforderungen:** Wie gut oder unter welchen Bedingungen das System arbeitet (z. B. ungestörter Betrieb am Samstagabend, stabiles WLAN in der Küche/am Tresen, Zugriffsbeschränkung auf Gästedaten, Wiederherstellung aus Tages-Backup).
5. **Rahmenbedingungen:** Termin (`19.03.2027`), Budget (`10.000 € netto`), bestehende Infrastruktur/Hoster.
6. **Lieferumfang:** Software, Tablet, Zugangspunkt, Einweisung.
7. **Abnahmekriterien:** Eindeutig mit **Ja** oder **Nein** prüfbare Prüffälle.

### Funktionale vs. Nichtfunktionale Anforderungen
* **Funktional:** Beschreibt konkrete Systemfunktionen und Fachregeln (z. B. Tisch für 2 Stunden sperren; Reservierungen maximal 4 Wochen im Voraus annehmen; Hinweis bei Gruppen $> 6$ Personen).
* **Nichtfunktional:** Beschreibt Qualitäts-, Zeit-, Sicherheits- oder Betriebsmerkmale (z. B. Antwortzeit $\le 2\text{ s}$; Einweisungsdauer von 30 Minuten bis selbstständiger Bedienung; Wiederanlaufzeit $\le 1\text{ Stunde}$ nach Ausfall).

<details>
<summary><b>Zuordnungstest: Funktional (F) oder Nichtfunktional (NF)?</b></summary>

* **1** (Webshop sperrt reservierten Tisch für 2 Stunden) $\rightarrow$ **F** (Fachregel des Systems)[cite: 48, 49].
* **2** (Reservierungsseite antwortet in höchstens 2 Sekunden) $\rightarrow$ **NF** (Performance / Antwortzeit)[cite: 48, 49].
* **3** (Giulia bedient Tablet-Liste nach 30 Min. Einweisung allein) $\rightarrow$ **NF** (Benutzbarkeit / Erlernbarkeit)[cite: 48, 49].
* **4** (Reservierungen höchstens 4 Wochen im Voraus) $\rightarrow$ **F** (Geschäfts-/Buchungsregel)[cite: 48, 49].
* **5** (Nach Ausfall läuft Reservierung binnen 1 Stunde wieder) $\rightarrow$ **NF** (Verfügbarkeit / Wiederanlaufzeit)[cite: 48, 49].
* **6** (Gruppen über 6 Personen erhalten Hinweis zum Anrufen) $\rightarrow$ **F** (Systemverhalten / Regel)[cite: 48, 49].

</details>

### Abnahmekriterien & Prüffälle
Ein Abnahmekriterium muss bei der Abnahme **eindeutig mit Ja oder Nein** beantwortbar sein.
* **Beispiel Prüffall (D):** (1) Als Gast im Webshop reservieren $\rightarrow$ (2) Nach einer Minute Tablet-Liste öffnen $\rightarrow$ (3) Reservierung sichtbar? **Ja** = bestanden, **Nein** = Mangel.
* **Abgrenzung zu späteren Kennzahlen:** Kennzahlen wie *50 Webshop-Reservierungen im ersten Monat* oder *halb so viele Anrufe samstags* lassen sich erst im laufenden Betrieb nach Wochen/Monaten messen und eignen sich nicht als unmittelbarer Ja/Nein-Prüffall bei der Abnahme.

---

## 4. Lösungskonzept, Ausschluss & Bewertungsmatrix

### Bestandteile eines Lösungskonzepts
1. **Varianten:** Meist 2–3 ernsthafte Lösungswege (z. B. *A: Mietdienst*, *B: Shop-Modul*, *C: Eigenentwicklung*).
2. **Kriterien & Gewichte:** Aus Lastenheft, Budget, Termin und Störungen abgeleitet; **Gewichte werden zwingend vor der Punktevergabe festgelegt** (sonst lässt sich durch nachträgliches Gewichten jede Variante schönrechnen).
3. **Punkteskala & Bewertungsmatrix:** Nachvollziehbare Skala (z. B. `1` = schlecht bis `5` = sehr gut) und Berechnung der gewichteten Summe.
4. **Empfehlung & Entscheidung:** Begründete Empfehlung (ggf. mit Auflagen wie einem Lasttest) und finale Entscheidung durch den Auftraggeber.

### Ausschlusskriterien (K.-o.-Kriterium vor der Matrix)
Erfüllt eine Variante **nicht alle Muss-Anforderungen**, scheidet sie **vor der Bewertungsmatrix aus** – fehlende Muss-Kriterien lassen sich nicht durch hohe Punkte in anderen Kriterien ausgleichen.

> [!NOTE] **Beispiel Variante D (Tagesliste fehlt)**
> Selbst wenn Variante D rechnerisch auf `4,10` Punkte käme, scheidet sie aus, weil die Tagesliste (Muss-Anforderung **A8**) fehlt[cite: 60, 61].

### Bewertungsmatrix & Rechenbeispiele (Fall „Bella Napoli“)

#### Ausgangsgewichte und Punkte (Skala `1`–`5`)
| Kriterium | Gewicht | Variante A (Mietdienst) | Variante B (Shop-Modul) | Variante C (Eigenentwicklung) |
| :--- | :---: | :---: | :---: | :---: |
| Abdeckung der Anforderungen | `30 %` | `3` | `4` | `5` |
| Kosten im Budget | `25 %` | `3` | `4` | `2` |
| Inbetriebnahme bis 19.03.2027 | `20 %` | `5` | `4` | `2` |
| Betrieb und Ausfallsicherheit | `15 %` | `4` | `2` | `2` |
| Datenschutz der Gästedaten | `10 %` | `2` | `4` | `4` |



#### Berechnung der gewichteten Summen (Ausgangslage)
$$\text{Gewichtete Summe} = \sum_{i} w_i \cdot p_i$$

* **Variante A (Mietdienst):**
  $$0{,}30 \cdot 3 + 0{,}25 \cdot 3 + 0{,}20 \cdot 5 + 0{,}15 \cdot 4 + 0{,}10 \cdot 2 = 0{,}90 + 0{,}75 + 1{,}00 + 0{,}60 + 0{,}20 = \mathbf{3{,}45}$$
* **Variante B (Shop-Modul):**
  $$0{,}30 \cdot 4 + 0{,}25 \cdot 4 + 0{,}20 \cdot 4 + 0{,}15 \cdot 2 + 0{,}10 \cdot 4 = 1{,}20 + 1{,}00 + 0{,}80 + 0{,}30 + 0{,}40 = \mathbf{3{,}70}$$
* **Variante C (Eigenentwicklung):**
  $$0{,}30 \cdot 5 + 0{,}25 \cdot 2 + 0{,}20 \cdot 2 + 0{,}15 \cdot 2 + 0{,}10 \cdot 4 = 1{,}50 + 0{,}50 + 0{,}40 + 0{,}30 + 0{,}40 = \mathbf{3{,}10}$$


> [!SUCCESS] **Empfehlung & Sensitivitäts-Check**
> * **Ausgangslage:** Variante **B** führt mit `3,70` vor **A** (`3,45`) um `0,25` Punkte; der Dienstleister empfiehlt **B** unter der Bedingung eines vorherigen Lasttests der Shop-Datenbank
> * **Nach bestandenem Lasttest für B (`Betrieb` steigt von `2` auf `3` Punkte):**
>   * **Bei `Kosten 25 % / Betrieb 15 %`:**
>     * Variante **B** steigt um $0{,}15 \cdot (3 - 2) = +0{,}15$ auf **$\mathbf{3{,}85}$** Punkte (gegenüber `3,45` bei **A**).
>   * **Bei `Kosten 15 % / Betrieb 25 %`:**
>     * Variante **A** verschiebt sich von `3,45` auf **$\mathbf{3{,}55}$** Punkte (mit den Folienwerten: $3{,}45 + 0{,}10$ durch Anpassung der Gewichte).
>     * Variante **B** erreicht **$\mathbf{3{,}75}$** Punkte ($3{,}70 - 0{,}10 \cdot 4 + 0{,}10 \cdot 3$, bzw. im Sensitivitätscheck der Folie `3,75`) und liegt damit auch bei dieser Gewichtung vorn (`3,75` zu `3,55`).

---

##### ⚠️ IHK-Prüfungsstolperfallen
* **Stolperfalle 1:** Verwechslung von Problem und Symptom. $\rightarrow$ *Lösung:* Das Problem ist der zu behebende Zustand/Engpass; Symptome sind beobachtbare Auswirkungen oder Risiken.
* **Stolperfalle 2:** Lastenheft und Pflichtenheft vertauschen. $\rightarrow$ *Lösung:* **Lastenheft** = Auftraggeber (*was & wofür*); **Pflichtenheft** = Auftragnehmer (*wie & womit*).
* **Stolperfalle 3:** Gewichte nach der Punktevergabe festlegen oder fehlende Muss-Kriterien ausgleichen. $\rightarrow$ *Lösung:* Gewichte immer **vorher** festlegen; fehlende **Muss-Anforderungen** führen zum **Ausschluss vor der Matrix**.

---
# 01_Einführung_Projektmanagement

**Tags:** `#[Projektmanagement]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Diese Lektion vermittelt die Grundlagen des Projektmanagements entlang der Normen **DIN 69901-5** und **DIN 69901-2**, des **Magischen Dreiecks**, der Abgrenzung zwischen **Projekt und Daueraufgabe**, **Phasenmodellen**, **Vorgehensmodellen** (Wasserfall, V-Modell XT, Scrum, Kanban), **SMART-Zielen** sowie der **Abschlussprüfung Teil 2 (FIAusbV)**. Als durchgängiges Fallbeispiel dient das Projekt **„Tischreservierung Bella Napoli“**.

---

## 1. Projektbegriff, Merkmale & Abgrenzung

> [!IMPORTANT] **Definition nach DIN 69901-5 (Prüfungsrelevant)**
> Ein **Projekt** ist ein Vorhaben, dessen Bedingungen in ihrer Gesamtheit **einmalig** sind.

### Zentrale Merkmale eines Projekts
* **Zielvorgabe:** Ein festgelegtes Ergebnis bzw. ein klar definierter Zielzustand.
* **Begrenzungen:** Feste Grenzen für **Zeit**, **Geld** (Budget) und **Personal** (Ressourcen).
* **Abgrenzung:** Klare Trennung von anderen Vorhaben sowie vom regulären Linienbetrieb.
* **Eigene Organisation:** Projektspezifische Rollen und Verantwortlichkeiten nur für dieses Vorhaben.

### Projekt vs. Daueraufgabe (Linie)
Die Abgrenzung erfolgt primär über die **Einmaligkeit des Ziels** und die **zeitliche Befristung (festes Ende)**.

| Kriterium | Projekt | Daueraufgabe (Linie) |
| :--- | :--- | :--- |
| **Ziel** | Einmalig, klar definiert | Wiederkehrend, fortlaufend |
| **Zeitraum** | Befristet (festes Ende / Projektende) | Unbefristet (offenes Ende, kein Endtermin) |
| **Organisation** | Projektorganisation / eigenes Team | Linienorganisation / Tagesgeschäft nebenher |
| **Beispiel** | Tischreservierung einführen; einmalige Server-OS-Migration | Kassenjournal pflegen; monatliche Sicherheitsupdates; Hotline |

> [!TIP] **Grenzfall in Prüfungen beachten**
> Spielt ein Rechenzentrum *jeden Monat* Sicherheitsupdates ein, ist das eine **Daueraufgabe**. Stellt das Rechenzentrum hingegen *einmalig* alle Server auf ein neues Betriebssystem um, handelt es sich um ein **Projekt**.

### Projektarten
Projekte lassen sich nach **Gegenstand** sowie nach **internem oder externem Auftraggeber** (aus Sicht des durchführenden Unternehmens / Auftragnehmers) einteilen:

| Gegenstand | Interner Auftraggeber | Externer Auftraggeber |
| :--- | :--- | :--- |
| **IT** | Eigenes Ticketsystem einführen | Tischreservierung für Bella Napoli umsetzen |
| **Organisation** | Umzug ins neue Büro | Einführung eines Schichtmodells beim Kunden |
| **Investition** | Eigene Lagerhalle bauen | Lagerhalle für einen Kunden errichten |
| **Forschung & Entwicklung** | Eigenes Gerät entwickeln | Forschung im Kundenauftrag durchführen |

<details>
<summary><b>Praxisfall & Übung: Vier Vorhaben einordnen</b></summary>

* **A (Stadtbücherei):** Führt bis Juni die Ausleihe per App ein $\rightarrow$ **Projekt** (einmaliges Ziel, festes Ende).
* **B (Stromversorger):** Hotline beantwortet Kundenanfragen $\rightarrow$ **Daueraufgabe** (wiederkehrend, zeitlich offen).
* **C (Rechenzentrum):** Spielt jeden Monat Sicherheitsupdates ein $\rightarrow$ **Daueraufgabe** (wiederkehrend, zeitlich offen).
* **D (Schule):** Tauscht in den Sommerferien alle Switches $\rightarrow$ **Projekt** (einmaliges Ziel, festes Ende).

</details>

---

## 2. Das Magische Dreieck & Projektmanagement nach DIN

### Das Magische Dreieck der Projektziele
Jedes Projekt bewegt sich im Spannungsfeld von **Leistung (Scope/Qualität)**, **Termin (Zeit)** und **Kosten (Budget)**. Diese drei Größen stehen in direkter Wechselwirkung:

$$\text{Leistung} \longleftrightarrow \text{Termin} \longleftrightarrow \text{Kosten}$$

* Wird im laufenden Projekt **mehr Leistung** gefordert (z. B. zusätzliche Funktionen im Webshop), steigen in der Regel **Kosten** und/oder der **Termin** verschiebt sich nach hinten.
* Im Fallbeispiel *Bella Napoli* sind Eckpunkte wie **Leistung** (Buchung im Webshop, Anzeige am Tresen), **Termin** (`19.03.2027`) und **Kosten** (`10.000 € netto`) fixiert bzw. gegenstandsbezogen definiert.

> [!WARNING] **Praxis-Warnung: Schlechtes Projektmanagement (Beispiel BER)**
> Verschiebungen von Terminen, fehlende Gesamtverantwortung (z. B. kein Generalunternehmer), ständige Umplanungen und Nachbesserungen (etwa beim Brandschutz) führen zu massiven Verzögerungen und Kostensteigerungen – beim Flughafen BER verzögerte sich die Eröffnung um **9 Jahre** (geplant Oktober 2011, eröffnet am 31.10.2020 nach sechsmaliger Verschiebung).

### Projektmanagement & Phasenmodelle
Nach **DIN 69901-5** umfasst Projektmanagement die Gesamtheit von Führungsaufgaben, -organisation, -techniken und -mitteln für Initiierung, Definition, Planung, Steuerung und Abschluss von Projekten:
* **Führung:** z. B. Verteilung von Arbeitspaketen durch die Projektleitung.
* **Organisation:** z. B. Festlegen, wer testet und wer abnimmt.
* **Techniken:** z. B. Netzplan, Statusbericht, Soll-Ist-Vergleich.
* **Mittel:** z. B. Projektsteckbrief, Tabellenkalkulations-Zeitplan.

#### Vier-Phasen-Modell vs. DIN 69901-2
| Vier-Phasen-Modell | Typische Inhalte / Ergebnisse | Zuordnung nach DIN 69901-2 |
| :--- | :--- | :--- |
| **1. Definition** | Was soll entstehen? Lastenheft, Projektauftrag | **Initialisierung** & **Definition** |
| **2. Planung** | Wer macht was bis wann? Projektstrukturplan (PSP), Netzplan | **Planung** |
| **3. Realisierung** | Umsetzung, Soll-Ist-Vergleich, Statusbericht | **Steuerung** (umfasst Durchführung/Steuerung) |
| **4. Abschluss** | Übergabe, Abnahmeprotokoll, Abschlussbericht | **Abschluss** *(Hinweis: Abnahme gehört nach DIN 69901-2 zur Steuerung, im Vier-Phasen-Modell zum Abschluss)* |

<details>
<summary><b>Zuordnungstest: Tätigkeiten aus dem Fall Tischreservierung</b></summary>

* **A** (Zugangspunkt in der Küche montieren) $\rightarrow$ **Realisierung**
* **B** (Festhalten, was beim nächsten Projekt anders laufen soll) $\rightarrow$ **Abschluss**
* **C** (Mit Luigi festlegen, was die Buchung können muss) $\rightarrow$ **Definition**
* **D** (Luigi bestätigt schriftlich, dass die Buchung funktioniert) $\rightarrow$ **Abschluss**
* **E** (Schätzen, wie lange Giulias Test dauert) $\rightarrow$ **Planung**
* **F** (Jeden Freitag prüfen, welche Arbeitspakete fertig sind) $\rightarrow$ **Realisierung**

</details>

---

## 3. Vorgehensmodelle & Fallentscheidung

Vorgehensmodelle unterscheiden sich vor allem darin, **wann Anforderungen feststehen müssen** und wie stark sie mit Änderungen umgehen:

* **Sequenziell (Wasserfall, V-Modell):** Phasen laufen nacheinander ab; Anforderungen stehen möglichst zu Beginn fest.
  * *Wasserfallmodell:* Anforderungen $\rightarrow$ Entwurf $\rightarrow$ Umsetzung $\rightarrow$ Test $\rightarrow$ Betrieb. Schwächen im Entwurf fallen oft erst spät im Test auf (bereits W. W. Royce, 1970, wies auf Risiken einer rein strikten Top-Down-Abfolge ohne Rückkopplung hin).
  * *V-Modell XT (Bund):* *XT* steht für **Extreme Tailoring** (anpassbar über Vorgehensbausteine, Produkte und Entscheidungspunkte). Jedem Entwurfsschritt auf der linken Seite (Anforderungen, Systementwurf, Feinentwurf) steht rechts eine Prüfstufe gegenüber (Abnahme, Integrationstest, Modultest), verbunden durch die Umsetzung unten.
* **Iterativ & Inkrementell:** Anforderungen reifen über mehrere Durchläufe; jeder Durchlauf liefert ein nutzbares Ergebnis (Inkrement).
* **Agil (Scrum, Kanban):** Kurze Zyklen, Anpassungsfähigkeit an sich ändernde Anforderungen.
  * *Scrum (Scrum Guide):* Rollen (**Product Owner**, **Scrum Master**, **Developers**); Teamgröße meist $\le 10$ Personen; **Sprint** maximal $1$ Monat; **Daily Scrum** maximal $15$ Minuten; zentrale Events u. a. Sprint Planning, Sprint Review, Retrospektive.
  * *Kanban (Kanban Guide):* Visualisierung des Arbeitsflusses auf einem Board (z. B. *Offen*, *In Arbeit*, *Test*, *Erledigt*), Begrenzung laufender Arbeit durch **WIP-Limits** (*Work in Progress*, z. B. WIP-Limit `2`) und kontinuierliche Verbesserung des Flusses.

> [!SUCCESS] **Fallentscheidung für „Bella Napoli“: Phasenplan mit zwei Iterationen**
> Da **Termin** (`19.03.2027`) und **Budget** (`10.000 € netto`) feststehen, Hardware (Tablet, Zugangspunkt) vorab bestellt wird und Luigi wenig Zeit für häufige Abstimmungen hat, empfiehlt sich ein **Phasenplan** – kombiniert mit **zwei Iterationen in der Realisierung**:
> 1. **Definition und Planung**
> 2. **Realisierung:** *Iteration 1: Webshop* $\rightarrow$ *Test mit Giulia* $\rightarrow$ *Iteration 2: Tresen-Tablet* (Befunde aus dem Test fließen in Iteration 2 ein, etwa zu offenen Details wie Gruppengrößen $> 6$ Personen)
> 3. **Abschluss**

---

## 4. SMART-Ziele & IHK-Abschlussprüfung Teil 2

### SMART-Kriterien
Ziele müssen eindeutig und prüfbar formuliert sein:

| Buchstabe | Original (Doran, 1981) | Deutsche Auflösung | Prüfungs-Check |
| :--- | :--- | :--- | :--- |
| **S** | **S**pecific | **s**pezifisch | Eindeutig benanntes Was/Wer |
| **M** | **M**easurable | **m**essbar | Objektiv überprüfbares Kriterium / Zeitpunkt |
| **A** | **A**ssignable | **a**kzeptiert *(auch: attraktiv)* | Zuständigkeit & Akzeptanz geklärt |
| **R** | **R**ealistic | **r**ealistisch | Mit Budget, Zeit und Ressourcen machbar |
| **T** | **T**ime-related | **t**erminiert | Konkreter Termin / Zeitraum genannt |

<details>
<summary><b>Zielanalyse am Beispiel „Bella Napoli“ (Zielsätze A, B, C)</b></summary>

* **Ziel B ist prüfbar:** *„Ab 19.03.2027 buchen Gäste ihren Tisch im Webshop, und die Tagesliste liegt jeden Abend um 16:30 Uhr gedruckt vor.“* $\rightarrow$ **T:** Ab `19.03.2027`, **S:** Gäste buchen Tisch im Webshop, **M:** Tagesliste jeden Abend um `16:30 Uhr` (gedruckt).
* **Ziel A ist unzureichend:** *„deutlich bequemer“* ist subjektiv und nicht sauber messbar.
* **Ziel C ist unzureichend:** *„möglichst viele“*, *„bald“* und *„kaum noch“* sind vage und nicht objektiv nachprüfbar.

</details>

### Projektsteckbrief „Tischreservierung“
* **Beteiligte:** Luigi (Auftraggeber), Nora Brandt (Projektleitung), Giulia (Test)
* **Ziel:** Gäste buchen im Webshop; Tagesliste liegt jeden Abend um `16:30 Uhr` vor
* **Rahmen:** `11.01.2027` bis `19.03.2027`, Budget `10.000 € netto`
* **Nicht-Ziele:** Keine Buchung per App, keine Anzahlung durch Gäste

> [!STATS] **IHK-Abschlussprüfung Teil 2 (FIAusbV § 12 Abs. 2 & § 20 Abs. 2)**
> * **Fachinformatiker/-in Anwendungsentwicklung (FIAE):** höchstens **80 Stunden** für Projekt und Dokumentation.
> * **Fachinformatiker/-in Systemintegration (FISI):** höchstens **40 Stunden** für Projekt und Dokumentation.
> * **Genehmigung:** Der Prüfungsausschuss genehmigt vorab die **Projektbeschreibung** (mit Ausgangssituation, Projektziel und Zeitplanung).

---

##### ⚠️ IHK-Prüfungsstolperfallen
* **Stolperfalle 1:** Verwechslung von Daueraufgabe und Projekt bei regelmäßigen IT-Tätigkeiten. $\rightarrow$ *Lösung:* Monatliche Updates sind eine **Daueraufgabe**, eine einmalige Server-OS-Umstellung mit festem Ende ist ein **Projekt** (DIN 69901-5).
* **Stolperfalle 2:** Einordnung der Abnahme in den Phasenmodellen. $\rightarrow$ *Lösung:* Im **Vier-Phasen-Modell** gehört die Abnahme zum **Abschluss**, nach **DIN 69901-2** zur **Steuerung**.
* **Stolperfalle 3:** Unprüfbare Projektziele ohne messbare Kriterien oder festen Termin. $\rightarrow$ *Lösung:* Ziele stets nach **SMART** formulieren (konkrete Ergebnisse, Zeiten und messbare Zustände statt Formulierungen wie *„bald“*, *„möglichst viele“* oder *„deutlich bequemer“*).

---

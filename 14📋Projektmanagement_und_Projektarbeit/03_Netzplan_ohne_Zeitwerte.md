
**Tags:** `#[Projektmanagement]` `#[Netzplan]` `#[IHK-Prüfung]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Dieses Übungs- und Lösungsblatt löst den Vorgangsknoten-Netzplan aus dem Fallprojekt **„Tischreservierung“** vollständig durch: von der **Vorwärts- und Rückwärtsrechnung** über **Gesamtpuffer (`GP`)** und **freien Puffer (`FP`)** bis hin zur Bestimmung des **kritischen Pfads** und der **Gesamtdauer in Arbeitstagen (`AT`)**[cite: 137].

---

## 1. Rechenregeln & Zeitwerte im Vorgangsknoten

### Bedeutung der Felder
Jeder Vorgangsknoten enthält den Vorgang, seine **Dauer** (in `AT`) sowie sechs Zeitwerte:
* **FAZ:** Frühester Anfangszeitpunkt
* **FEZ:** Frühester Endzeitpunkt
* **SAZ:** Spätester Anfangszeitpunkt
* **SEZ:** Spätester Endzeitpunkt
* **GP:** Gesamtpuffer
* **FP:** Freier Puffer

Alle Zeitpunkte beziehen sich auf das Ende des jeweiligen Arbeitstags (ohne „plus eins“); so entspricht beispielsweise `FAZ = 11` dem Beginn am Morgen des `12.` Arbeitstags.

### Formeln für Netzplan & Puffer
* **Vorwärtsrechnung** (Start beim ersten Vorgang mit `FAZ = 0`):
  $$\text{FEZ} = \text{FAZ} + \text{Dauer}$$
  $$\text{FAZ} = \max(\text{FEZ}_{\text{Vorgänger}})$$
* **Rückwärtsrechnung** (am letzten Vorgang gilt $\text{SEZ} = \text{FEZ}$):
  $$\text{SAZ} = \text{SEZ} - \text{Dauer}$$
  $$\text{SEZ} = \min(\text{SAZ}_{\text{Nachfolger}})$$
* **Puffer und kritischer Pfad**:
  $$\text{GP} = \text{SAZ} - \text{FAZ}$$
  $$\text{FP} = \min(\text{FAZ}_{\text{Nachfolger}}) - \text{FEZ}$$
  * **Gesamtpuffer (`GP`):** Maximaler Spielraum, um den ein Vorgang verschoben werden kann, ohne das **Projektende** zu verzögern.
  * **Freier Puffer (`FP`):** Maximaler Spielraum, um den ein Vorgang verschoben werden kann, ohne den frühesten Beginn eines direkten **Nachfolgers** zu verschieben.
  * **Kritischer Pfad:** Durchgehende Kette aller Vorgänge mit $\text{GP} = 0$.

---

## 2. Vollständige Berechnungstabelle (Fall „Tischreservierung“)

### Vorgangsabhängigkeiten im Netzplan
* `1.1 Kick-off` (`1 AT`) $\rightarrow$ `1.2 Pflichtenheft` (`10 AT`)
* `1.2 Pflichtenheft` verzweigt zu `2.1 Shop-Modul` (`3 AT`) und `3.1 Zugangspunkt` (`2 AT`)
* `2.1 Shop-Modul` führt zu `2.2 Tische, Konten` (`4 AT`) sowie zu `3.2 Tablet` (`2 AT`)
* `3.1 Zugangspunkt` führt ebenfalls zu `3.2 Tablet` (`2 AT`)
* `2.2 Tische, Konten` führt zu `3.3 Druck` (`2 AT`) sowie zu `4.1 Lasttest` (`5 AT`)
* `4.2 Prüffälle` (`10 AT`) hat als Vorgänger `3.2 Tablet`, `3.3 Druck` und `4.1 Lasttest`
* `4.2 Prüffälle` führt abschließend zu `4.3 Einweisung` (`1 AT`)

### Gelöste Zeitwerte je Vorgang

| Vorgang                | Dauer | FAZ  | FEZ  | SAZ  | SEZ  | GP  | FP  | Kritisch? |
| :--------------------- | :---: | :--: | :--: | :--: | :--: | :-: | :-: | :-------: |
| **1.1** Kick-off       |  `1`  | `0`  | `1`  | `0`  | `1`  | `0` | `0` |    Ja     |
| **1.2** Pflichtenheft  | `10`  | `1`  | `11` | `1`  | `11` | `0` | `0` |    Ja     |
| **2.1** Shop-Modul     |  `3`  | `11` | `14` | `11` | `14` | `0` | `0` |    Ja     |
| **2.2** Tische, Konten |  `4`  | `14` | `18` | `14` | `18` | `0` | `0` |    Ja     |
| **3.1** Zugangspunkt   |  `2`  | `11` | `13` | `19` | `21` | `8` | `1` |   Nein    |
| **3.2** Tablet         |  `2`  | `14` | `16` | `21` | `23` | `7` | `7` |   Nein    |
| **3.3** Druck          |  `2`  | `18` | `20` | `21` | `23` | `3` | `3` |   Nein    |
| **4.1** Lasttest       |  `5`  | `18` | `23` | `18` | `23` | `0` | `0` |    Ja     |
| **4.2** Prüffälle      | `10`  | `23` | `33` | `23` | `33` | `0` | `0` |    Ja     |
| **4.3** Einweisung     |  `1`  | `33` | `34` | `33` | `34` | `0` | `0` |    Ja     |
---

## 3. Ergebnis: Kritischer Pfad, Projektdauer & Puffer-Analyse

> [!SUCCESS] **Endergebnis**
> * **Kritischer Pfad:** `1.1 Kick-off` $\rightarrow$ `1.2 Pflichtenheft` $\rightarrow$ `2.1 Shop-Modul` $\rightarrow$ `2.2 Tische, Konten` $\rightarrow$ `4.1 Lasttest` $\rightarrow$ `4.2 Prüffälle` $\rightarrow$ `4.3 Einweisung`[cite: 137]
> * **Projektdauer:** **34 Arbeitstage** ($1 + 10 + 3 + 4 + 5 + 10 + 1 = 34\text{ AT}$)[cite: 137]

<details>
<summary><b>Rechenbeispiele für die Pufferwerte (3.1, 3.2, 3.3)</b></summary>

* **3.1 Zugangspunkt (`Dauer = 2`, `FAZ = 11`, `FEZ = 13`, `SAZ = 19`, `SEZ = 21`):**
  * $\text{GP} = 19 - 11 = \mathbf{8\text{ AT}}$[cite: 137]
  * $\text{FP} = \min(\text{FAZ}_{3.2}) - \text{FEZ}_{3.1} = 14 - 13 = \mathbf{1\text{ AT}}$[cite: 137]
* **3.2 Tablet (`Dauer = 2`, `FAZ = 14`, `FEZ = 16`, `SAZ = 21`, `SEZ = 23`):**
  * $\text{GP} = 21 - 14 = \mathbf{7\text{ AT}}$[cite: 137]
  * $\text{FP} = \text{FAZ}_{4.2} - \text{FEZ}_{3.2} = 23 - 16 = \mathbf{7\text{ AT}}$[cite: 137]
* **3.3 Druck (`Dauer = 2`, `FAZ = 18`, `FEZ = 20`, `SAZ = 21`, `SEZ = 23`):**
  * $\text{GP} = 21 - 18 = \mathbf{3\text{ AT}}$[cite: 137]
  * $\text{FP} = \text{FAZ}_{4.2} - \text{FEZ}_{3.3} = 23 - 20 = \mathbf{3\text{ AT}}$[cite: 137]

</details>

---

##### ⚠️ IHK-Prüfungsstolperfallen
* **Stolperfalle 1:** Bei mehreren Vorgängern mit dem **Minimum** statt dem **Maximum** vorwärts rechnen. $\rightarrow$ *Lösung:* Bei der Vorwärtsrechnung gilt $\text{FAZ} = \max(\text{FEZ}_{\text{Vorgänger}})$, weil ein Vorgang erst starten kann, wenn **alle** Vorgänger abgeschlossen sind.
* **Stolperfalle 2:** Bei mehreren Nachfolgern mit dem **Maximum** statt dem **Minimum** rückwärts rechnen. $\rightarrow$ *Lösung:* Bei der Rückwärtsrechnung gilt $\text{SEZ} = \min(\text{SAZ}_{\text{Nachfolger}})$, damit der früheste spätere Start aller Nachfolger nicht gerissen wird.
* **Stolperfalle 3:** Gesamtpuffer (`GP`) und freien Puffer (`FP`) bei Vorgängen mit mehreren Nachfolgern gleichsetzen. $\rightarrow$ *Lösung:* `GP` nutzt $\text{SAZ} - \text{FAZ}$ (Projektende), `FP` nutzt $\min(\text{FAZ}_{\text{Nachfolger}}) - \text{FEZ}$ (direkte Nachfolger).

---

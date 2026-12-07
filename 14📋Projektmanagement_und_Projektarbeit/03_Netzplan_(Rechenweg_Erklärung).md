# 03_Netzplan_mit_Rechenweg

**Tags:** `#[Projektmanagement]` `#[Netzplan]` `#[IHK-Prüfung]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Dieses Lernsheet dokumentiert den vollständig gelösten Vorgangsknoten-Netzplan aus dem Fallprojekt **„Tischreservierung“** inklusive aller **Rechenwege** für **Vorwärts- und Rückwärtsrechnung**, **Gesamtpuffer (`GP`)**, **freien Puffer (`FP`)**, **kritischen Pfad** sowie **Gesamtdauer in Arbeitstagen (`AT`)**[cite: 138].

---

## 1. Knotenaufbau & Rechenregeln (Vorwärts, Rückwärts, Puffer)

### Legende eines Vorgangsknotens
Jeder Vorgangsknoten enthält oben die **Nummer und Bezeichnung des Vorgangs** sowie zwei Zeilen mit Zeitwerten und Dauer:
* **Obere Zeile (Frühe Lage & Dauer):** `FAZ` (Frühester Anfang) | `D` (Dauer in Arbeitstagen) | `FEZ` (Frühestes Ende)
* **Untere Zeile (Späte Lage & Puffer):** `SAZ` (Spätester Anfang) | `GP` (Gesamtpuffer) | `FP` (Freier Puffer) | `SEZ` (Spätestes Ende)


![[03_netzplan_mit_Rechenweg.jpg]]

### Formeln und Rechenwege
* **Vorwärtsrechnung (links $\rightarrow$ rechts, Start bei `0`):**
  $$\text{FEZ} = \text{FAZ} + D$$
  Bei mehreren Vorgängern gilt für den Anfang des Nachfolgers:
  $$\text{FAZ} = \max(\text{FEZ}_{\text{Vorgänger}})$$
* **Rückwärtsrechnung (rechts $\rightarrow$ links, am Ende gilt $\text{SEZ} = \text{FEZ}_{\text{letzter Vorgang}}$):**
  $$\text{SAZ} = \text{SEZ} - D$$
  Bei mehreren Nachfolgern gilt für das Ende des Vorgängers:
  $$\text{SEZ} = \min(\text{SAZ}_{\text{Nachfolger}})$$
* **Pufferwerte:**
  $$\text{GP} = \text{SAZ} - \text{FAZ}$$
  $$\text{FP} = \min(\text{FAZ}_{\text{Nachfolger}}) - \text{FEZ}$$
---

## 2. Schrittweise Rechenwege am Fall „Tischreservierung“

### Kritischer Pfad (`GP = 0`)
* **1.1 Kick-off (`D = 1`):** $\text{Start} = 0 \rightarrow \text{FAZ} = 0$, $\text{FEZ} = 0 + 1 = 1$; $\text{SEZ} = 1$, $\text{SAZ} = 1 - 1 = 0$, $\text{GP} = 0 - 0 = 0$, $\text{FP} = 1 - 1 = 0$
* **1.2 Pflichtenheft (`D = 10`):** $\text{FAZ} = 1$, $\text{FEZ} = 1 + 10 = 11$; $\text{SEZ} = 11$, $\text{SAZ} = 11 - 10 = 1$, $\text{GP} = 1 - 1 = 0$, $\text{FP} = 11 - 11 = 0$
* **2.1 Shop-Modul (`D = 3`):** $\text{FAZ} = 11$, $\text{FEZ} = 11 + 3 = 14$; $\text{SEZ} = 14$, $\text{SAZ} = 14 - 3 = 11$, $\text{GP} = 11 - 11 = 0$, $\text{FP} = 14 - 14 = 0$
* **2.2 Tische, Konten (`D = 4`):** $\text{FAZ} = 14$, $\text{FEZ} = 14 + 4 = 18$; $\text{SEZ} = 18$, $\text{SAZ} = 18 - 4 = 14$, $\text{GP} = 14 - 14 = 0$, $\text{FP} = 18 - 18 = 0$
* **4.1 Lasttest (`D = 5`):** $\text{FAZ} = 18$, $\text{FEZ} = 18 + 5 = 23$; $\text{SEZ} = 23$, $\text{SAZ} = 23 - 5 = 18$, $\text{GP} = 18 - 18 = 0$, $\text{FP} = 23 - 23 = 0$
* **4.2 Prüffälle (`D = 10`):** $\text{FAZ} = \max(16, 20, 23) = 23$, $\text{FEZ} = 23 + 10 = 33$; $\text{SEZ} = 33$, $\text{SAZ} = 33 - 10 = 23$, $\text{GP} = 23 - 23 = 0$, $\text{FP} = 33 - 33 = 0$
* **4.3 Einweisung (`D = 1`):** $\text{FAZ} = 33$, $\text{FEZ} = 33 + 1 = 34$; $\text{SEZ} = 34$, $\text{SAZ} = 34 - 1 = 33$, $\text{GP} = 34 - 34 = 0$

### Vorgänge mit Puffer (`GP > 0`)
* **3.1 Zugangspunkt (`D = 2`):**
  * Vorwärts: $\text{FAZ} = 11$, $\text{FEZ} = 11 + 2 = 13$
  * Rückwärts (Nachfolger `3.2` hat $\text{SAZ} = 21$): $\text{SEZ} = 21$, $\text{SAZ} = 21 - 2 = 19$
  * Puffer: $\text{GP} = 19 - 11 = 8$; $\text{FP} = 14 - 13 = 1$
* **3.2 Tablet (`D = 2`):**
  * Vorwärts (Vorgänger `2.1` mit $\text{FEZ} = 14$ und `3.1` mit $\text{FEZ} = 13$): $\text{FAZ} = \max(14, 13) = 14$, $\text{FEZ} = 14 + 2 = 16$
  * Rückwärts (Nachfolger `4.2` hat $\text{SAZ} = 23$): $\text{SEZ} = 23$, $\text{SAZ} = 23 - 2 = 21$
  * Puffer: $\text{GP} = 21 - 14 = 7$; $\text{FP} = 23 - 16 = 7$
* **3.3 Druck (`D = 2`):**
  * Vorwärts: $\text{FAZ} = 18$, $\text{FEZ} = 18 + 2 = 20$
  * Rückwärts (Nachfolger `4.2` hat $\text{SAZ} = 23$): $\text{SEZ} = 23$, $\text{SAZ} = 23 - 2 = 21$
  * Puffer: $\text{GP} = 21 - 18 = 3$; $\text{FP} = 23 - 20 = 3$
---

## 3. Zusammenfassungstabelle & Endergebnis

| Vorgang | Dauer ($D$) | FAZ | FEZ | SAZ | SEZ | GP | FP | Kritisch? |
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
| **4.3** Einweisung | `1` | `33` | `34` | `33` | `34` | `0` | `0` | Ja |[cite: 138]

> [!SUCCESS] **Endergebnis**
> * **Projektdauer:** **34 Arbeitstage**[cite: 138]
> * **Kritischer Pfad:** `1.1` $\rightarrow$ `1.2` $\rightarrow$ `2.1` $\rightarrow$ `2.2` $\rightarrow$ `4.1` $\rightarrow$ `4.2` $\rightarrow$ `4.3`[cite: 138]

<details>
<summary><b>Prüfungs-Check: Warum hat 3.1 GP = 8, aber FP = 1?</b></summary>

* Der direkte Nachfolger `3.2 Tablet` beginnt frühestens bei $\text{FAZ}_{3.2} = 14$. Da `3.1` bei $\text{FEZ}_{3.1} = 13$ endet, bleibt bis zum frühesten Start von `3.2` nur **1 Arbeitstag** freier Puffer ($\text{FP} = 14 - 13 = 1$).
* Verschiebt sich `3.2` jedoch innerhalb seines eigenen Spielraums bis $\text{SAZ}_{3.2} = 21$, kann `3.1` bis $\text{SEZ}_{3.1} = 21$ ($\text{SAZ}_{3.1} = 19$) geschoben werden, ohne das Projektende zu gefährden ($\text{GP} = 19 - 11 = 8$)[cite: 138].

</details>

---

##### ⚠️ IHK-Prüfungsstolperfallen
* **Stolperfalle 1:** Bei mehreren Vorgängern den kleineren statt des größten `FEZ` wählen. $\rightarrow$ *Lösung:* Immer $\text{FAZ} = \max(\text{FEZ}_{\text{Vorgänger}})$ nutzen (z. B. bei `4.2`: $\max(16, 20, 23) = 23$).
* **Stolperfalle 2:** Bei mehreren Nachfolgern den größeren statt des kleinsten `SAZ` wählen. $\rightarrow$ *Lösung:* Immer $\text{SEZ} = \min(\text{SAZ}_{\text{Nachfolger}})$ nutzen.
* **Stolperfalle 3:** `GP` und `FP` verwechseln. $\rightarrow$ *Lösung:* `GP` schützt das **Projektende**, `FP` schützt den frühesten Beginn direkter **Nachfolger**.

---

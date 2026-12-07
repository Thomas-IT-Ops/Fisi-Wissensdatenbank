
**Tags:** `#[CloudComputing]` `#[Datenbanken]` `#[SQL]` `#[NoSQL]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Diese Lektion behandelt den Bereich **Datenbanken** im Stil unserer IHK-Prüfungsvorbereitung (AP1/AP2 für FIAE und FISI). Im Mittelpunkt stehen die Abgrenzung zwischen relationalen Datenbanken und NoSQL- bzw. spezialisierten Datenmodellen, verwaltete Datenbankdienste, In-Memory-Caching und -Datenbanken sowie Graph-, Dokument-, Wide-Column- und Zeitreihendatenbanken.

---

## 1. Datenbankmodelle im Überblick: Relational vs. NoSQL

### Auswahlkriterien nach Datenstruktur & Zugriffsmuster
* **Relational:** Geeignet für strukturierte Daten mit festen Schemata, Transaktionen und klassischen Anwendungen (z. B. ERP, CRM, E-Commerce) über Standard-SQL.
* **Schlüssel-Wert (Key-Value):** Schneller Zugriff über eindeutige Schlüssel mit Leistung im einstelligen Millisekundenbereich für hochskalierende Web-, E-Commerce-, Gaming- oder IoT-Workloads.
* **Dokument:** Speicherung und Skalierung JSON-ähnlicher Dokumente (z. B. Kataloge, Benutzerprofile, Inhaltsverwaltung).
* **In-Memory & Caching:** Extrem niedrige Latenzen (Mikrosekunden- bis einstelliger Millisekundenbereich) für Caching, Sitzungsverwaltung, Bestenlisten oder schnelle Microservice-Zugriffe.
* **Wide-Column:** Skalierbare Speicherung für große Datenmengen und hohe Schreib-/Leseanforderungen (z. B. industrielle Anlagenwartung, Flottenmanagement, Routenoptimierung).
* **Graph:** Modellierung und Abfrage stark vernetzter Datensätze und Beziehungen (z. B. soziale Netzwerke, Betrugserkennung, Empfehlungssysteme, Wissensgraphen).
* **Zeitreihen (Time-Series):** Optimiert für zeitlich geordnete Mess- und Ereignisdaten über Zeitintervalle (z. B. IoT-Sensoren, DevOps-Protokolle, industrielle Telemetrie).

<details>
<summary><b>Praxisfall & Übung: Welches Datenbankmodell passt zu welchem Szenario?</b></summary>

* **Ausgangslage:** Ein Unternehmen betreibt ein klassisches Warenwirtschaftssystem, einen Warenkorb/Sitzungsspeicher mit extrem niedriger Latenz sowie die Telemetrie-Erfassung von tausenden Sensoren.
* **Zuordnung:**
  * **Warenwirtschaft & Rechnungsdaten:** **Relationale Datenbank** mit klarem Schema und SQL-Abfragen.
  * **Sitzungsdaten & häufig gelesene Zwischenergebnisse:** **In-Memory-Cache / -Datenbank** bzw. **Schlüssel-Wert-Speicher** für minimalste Antwortzeiten.
  * **Zeitgestempelte Sensordaten:** **Zeitreihendatenbank**, da Daten laufend anfallen und typischerweise über Zeitintervalle ausgewertet werden.

</details>

---

## 2. Relationale, Schlüssel-Wert-, Dokument- & In-Memory-Datenbanken

### Relationale Datenbanken
* **Amazon RDS (Relational Database Service):** Verwalteter Dienst zum Einrichten, Betreiben und Skalieren relationaler Datenbanken mit automatisierten Aufgaben wie Bereitstellung, Backups und Patches. Unterstützt bekannte Engines wie MySQL, MariaDB, PostgreSQL, Oracle Database, Microsoft SQL Server sowie Varianten für *Db2*, *VMware* und lokale Hybrid-Umgebungen (*Outposts*).
* **Amazon Aurora:** MySQL- und PostgreSQL-kompatible relationale Datenbank-Engine mit verteiltem, fehlertolerantem Speicher, automatischer Speicherskalierung, Read Replicas, Point-in-Time-Recovery sowie Replikation über mehrere Availability Zones hinweg. Unterstützt u. a. I/O-optimierte Konfigurationen und direkte Zero-ETL-Anbindung an Data-Warehouse-Analysen.
* **Verwaltete Datenbanken in einfachen Paketen:** *Von Lightsail verwaltete Datenbanken* trennen Datenbanken (MySQL, PostgreSQL) von Compute-Instanzen und bündeln Rechenleistung, Speicher und Datenübertragung zu einem festen Monatspreis.

### Schlüssel-Wert, Dokument & In-Memory
* **Amazon DynamoDB:** Verwaltete Schlüssel-Wert- und Dokumentdatenbank mit Leistung im einstelligen Millisekundenbereich, hoher Skalierbarkeit für Millionen Anfragen pro Sekunde, integrierter Sicherheit und Sicherung.
* **Amazon DocumentDB:** Verwalteter Dokumentendatenbankdienst mit MongoDB-Kompatibilität für skalierbare JSON-Workloads.
* **Amazon ElastiCache:** Verwalteter In-Memory-Cache auf Basis von *Redis OSS* und *Memcached* (inklusive serverloser Variante) zur Entlastung langsamerer Datenbanken und Senkung der Latenz.
* **Amazon MemoryDB:** Redis-kompatible, dauerhafte In-Memory-Datenbank mit Lesezugriffen im Mikrosekundenbereich, Schreibvorgängen im einstelligen Millisekundenbereich und Multi-AZ-Beständigkeit für Microservices.

---

## 3. Spezialisierte Datenbanken & IHK-Prüfungslogik

### Wide-Column, Graph & Zeitreihen
* **Amazon Keyspaces:** Verwalteter, serverloser und Apache-Cassandra-kompatibler Datenbankdienst mit automatischer Skalierung, Verschlüsselung und Point-in-Time-Recovery.
* **Amazon Neptune:** Verwalteter Graphdatenbankdienst für Milliarden von Beziehungen mit Unterstützung gängiger Graphmodelle und -abfragesprachen (Property Graph / Gremlin sowie RDF / SPARQL) – ergänzt durch Analysefunktionen für große Graphdatenmengen.
* **Amazon Timestream:** Verwaltete, serverlose Zeitreihendatenbank, die zeitintervallbasierte Daten speichert, Aufbewahrung und Tiering automatisiert und für IoT-, DevOps- und Telemetriedaten ausgelegt ist.

### Vergleichsübersicht der wichtigsten Datenbankdienste

| Dienst | Datenmodell / Kategorie | Kernstärke | Typischer Einsatzfall |
| :--- | :--- | :--- | :--- |
| **Amazon RDS** | Relational (diverse Engines) | Automatisierte Wartung, Backups & Patches | Klassische relationale Anwendungen, Standard-Engines |
| **Amazon Aurora** | Relational (MySQL/PostgreSQL-kompatibel) | Verteilter Speicher, Replicas, hohe Verfügbarkeit | Performante Transaktionssysteme & Analysen |
| **Amazon DynamoDB** | Schlüssel-Wert & Dokument | Einstellige Millisekunden, extreme Skalierung | High-Traffic-Webapps, Gaming, E-Commerce, IoT |
| **Amazon DocumentDB** | Dokument (MongoDB-kompatibel) | Skalierbare JSON-Dokumente | Kataloge, Profile, Content-Management |
| **Amazon ElastiCache** | In-Memory-Caching (Redis / Memcached) | Mikrosekunden-Zugriff, Entlastung der DB | Caching, Session-Store, Bestenlisten |
| **Amazon MemoryDB** | Langlebige In-Memory-DB (Redis-kompatibel) | In-Memory-Geschwindigkeit + Multi-AZ-Persistenz | Primärdatenbank für latenzkritische Microservices |
| **Amazon Keyspaces** | Wide-Column (Cassandra-kompatibel) | Serverlos, elastische Skalierung | Hoher Schreib-/Lesedurchsatz, industrielle/Flotten-Apps |
| **Amazon Neptune** | Graph | Abfragen stark vernetzter Beziehungen | Empfehlungen, Betrugserkennung, Wissensgraphen |
| **Amazon Timestream** | Zeitreihen (serverlos) | Zeitintervall-Optimierung & automatisches Tiering | IoT-Sensoren, DevOps-Metriken, Telemetrie |

---

> [!WARNING] **IHK-Prüfungsstolperfallen**
> * **Stolperfalle 1 (Jede Aufgabe mit einer relationalen Datenbank lösen):** Relationale Datenbanken sind für strukturierte Daten und Transaktionen stark, stoßen aber bei stark vernetzten Graphabfragen, reinen Zeitreihen-Massendaten oder extrem hochskalierenden Schlüssel-Wert-Zugriffen mit einstelliger Millisekundenlatenz oft an Grenzen bzw. werden unnötig komplex/teuer.
> * **Stolperfalle 2 (Caching mit dauerhafter Primärdatenbank verwechseln):** Ein reiner Cache (*ElastiCache*) beschleunigt Lesezugriffe vor einer Datenbank, während eine dauerhafte In-Memory-Datenbank (*MemoryDB*) In-Memory-Geschwindigkeit mit langlebiger Multi-AZ-Speicherung verbindet.
> * **Stolperfalle 3 (Dokumentdatenbank vs. Schlüssel-Wert-Datenbank):** *DocumentDB* zielt auf JSON-Dokumenten-Workloads mit MongoDB-Kompatibilität, während *DynamoDB* als Schlüssel-Wert- und Dokumentdatenbank für hochskalierende, latenzarme Zugriffe ausgelegt ist.

---

> [!TIP] **Prüfungstipp für AP01 & AP02**
> Begründet die Datenbankauswahl in Prüfungsaufgaben immer anhand von **Datenstruktur** (tabellarisch/relational, JSON-Dokument, Key-Value, Graph, Zeitreihe), **Zugriffsmuster** (komplexe Joins/Transaktionen vs. Punktabfragen/Streams/Zeitfenster) und **Latenz-/Betriebsanforderungen** (Caching, Serverlosigkeit, Multi-AZ).

---

<details>
<summary><b>Lernkontrolle: Drei Prüfungsfragen zu Datenbanken</b></summary>

* **Frage 1 (FIAE & FISI / AP02):** Wann ist eine relationale Datenbank einer NoSQL-Datenbank vorzuziehen, und wann lohnt sich umgekehrt ein Schlüssel-Wert- oder Dokumentmodell?
  * *Antwort:* Relationale Datenbanken eignen sich besonders für strukturierte Daten mit klaren Schemata, Beziehungen und transaktionaler Konsistenz. Schlüssel-Wert- bzw. Dokumentmodelle bieten Vorteile bei flexibleren Strukturen, hohen Skalierungsanforderungen und schnellen, schlüssel- oder dokumentbasierten Zugriffen.
* **Frage 2 (FISI / AP02):** Welchen Vorteil bietet ein In-Memory-Caching-Dienst vor einer relationalen Datenbank?
  * *Antwort:* Häufig benötigte Daten können im Arbeitsspeicher mit sehr geringer Latenz bereitgestellt werden, wodurch die Hintergrunddatenbank entlastet wird und Antwortzeiten sinken.
* **Frage 3 (FIAE / AP02):** Welcher Datenbanktyp passt besonders gut für die Analyse von Beziehungen zwischen vielen Entitäten (z. B. Empfehlungen oder Betrugserkennung) und welcher für Sensor-Zeitreihen?
  * *Antwort:* Für stark vernetzte Beziehungen passt eine **Graphdatenbank** (z. B. *Amazon Neptune*), für zeitlich geordnete Messdaten über Zeitintervalle eine **Zeitreihendatenbank** (z. B. *Amazon Timestream*).

</details>

---

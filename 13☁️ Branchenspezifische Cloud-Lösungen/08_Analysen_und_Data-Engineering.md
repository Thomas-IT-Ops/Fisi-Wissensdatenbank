
**Tags:** `#[CloudComputing]` `#[DataEngineering]` `#[Analytics]` `#[DataWarehouse]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Diese Lektion behandelt den Bereich **Analysen (Analytics)** im Stil unserer IHK-Prüfungsvorbereitung (AP1/AP2 für FIAE und FISI). Im Mittelpunkt stehen interaktive SQL-Abfragen auf Objektspeichern, Data Warehousing, Big-Data-Cluster, ETL- und Data-Lake-Verwaltung, Echtzeit-Streaming sowie Such- und Business-Intelligence-Dienste.

---

## 1. Interaktive Abfragen, Data Warehousing & Big Data

### SQL-Abfragen & Data Warehousing
* **Amazon Athena:** Serverloser, interaktiver Abfrageservice, um Daten direkt im Objektspeicher mithilfe von Standard-SQL zu analysieren. Es muss keine Infrastruktur verwaltet werden, komplexe ETL-Jobs vorab sind nicht zwingend nötig und abgerechnet wird nach ausgeführten Abfragen. Integriert sich mit dem Metadaten-/Schema-Katalog (*Glue Data Catalog*).
* **Amazon Redshift & Redshift Serverless:** Cloud-Data-Warehouse für komplexe analytische Abfragen über strukturierte und halbstrukturierte Daten im Terabyte- bis Petabyte-Bereich mit spaltenweiser Speicherung und paralleler Verarbeitung. Die serverlose Variante (*Redshift Serverless*) skaliert Kapazität automatisch ohne Infrastrukturverwaltung und rechnet nutzungsabhängig ab.

### Big Data, Suche & Business Intelligence
* **Amazon EMR:** Verwaltete Big-Data-Plattform für große Datenmengen mit Open-Source-Frameworks wie *Apache Spark*, *Apache Hive*, *Apache Flink*, *Apache HBase*, *Apache Hudi* und *Presto*. Automatisierung von Cluster-Bereitstellung und -Optimierung; Ausführung u. a. auf virtuellen Instanzen, Kubernetes-Clustern oder lokal möglich.
* **Amazon CloudSearch:** Verwalteter Suchdienst für Websites und Anwendungen mit Funktionen wie Hervorhebung, automatischer Vervollständigung, Geodatensuche und Unterstützung für zahlreiche Sprachen.
* **Amazon OpenSearch Service & OpenSearch Serverless:** Such-, Analyse- und Visualisierungsdienst (u. a. für Protokollanalysen, Volltextsuche, Anwendungsüberwachung und Clickstream-Analysen) mit Integrationen wie *OpenSearch Dashboards* und *Logstash*. *OpenSearch Serverless* nimmt das Cluster-Management ab und bietet eine Vektor-Engine für Vektorsuche, KI- und Empfehlungsszenarien.
* **Business Intelligence (QuickSight / Quick):** Cloudgestützter BI-Dienst zum Erstellen, Veröffentlichen und Einbetten interaktiver Dashboards und Self-Service-Analysen für viele Nutzer ohne eigene Serververwaltung.

<details>
<summary><b>Praxisfall & Übung: Data Lake mit SQL abfragen vs. Data Warehouse für BI-Berichte</b></summary>

* **Ausgangslage:** Ein Unternehmen legt Rohdaten und formatierte Datensätze in einem zentralen Objektspeicher ab, möchte gelegentlich Ad-hoc-SQL-Analysen durchführen und gleichzeitig regelmäßige Berichte und Dashboards auf aggregierten Daten bereitstellen.
* **Architekturansatz:**
  * **Ad-hoc-SQL direkt auf Daten im Objektspeicher:** Ein serverloser Abfragedienst (*Athena*) erlaubt schnelle SQL-Abfragen ohne vorab aufgebaute Datenbankserver.
  * **Strukturierte Auswertungen & Dashboards:** Ein Data Warehouse (*Redshift* / *Redshift Serverless*) in Kombination mit einem BI-Dienst (*QuickSight*) unterstützt komplexe analytische Abfragen und interaktive Dashboards.

</details>

---

## 2. ETL, Data Lakes, Datenaustausch & Streaming

### Datenintegration, Katalogisierung & Data Lakes
* **AWS Glue:** Verwalteter ETL-Dienst (*Extract, Transform, Load*) zur Vorbereitung und Bereitstellung von Daten für Analysen. Entdeckt Daten, pflegt Schemata und Metadaten im *Glue Data Catalog*, unterstützt Engines wie *Apache Spark*, *PySpark* und *Ray* sowie automatisierte Datenqualitätsprüfungen (*Glue Data Quality*).
* **AWS Lake Formation:** Vereinfacht den Aufbau und Betrieb eines sicheren, zentralen Data Lakes (typischerweise auf Basis von Objektspeicher) inklusive Katalogisierung, Bereinigung/Klassifizierung, zentraler Zugriffskontrolle und Richtlinien.
* **AWS Data Pipeline:** Webdienst zur intervallgesteuerten Verarbeitung und Verschiebung von Daten zwischen Rechen-, Speicher- und lokalen Quellen mit automatischer Abhängigkeits-, Wiederholungs- und Fehlerbehandlung.
* **AWS Entity Resolution:** Gleicht verknüpfte Datensätze über verschiedene Anwendungen, Kanäle und Datenspeicher mithilfe regelbasierter und ML-gestützter Verfahren ab (z. B. Deduplizierung oder Zusammenführen von Kundeninteraktionen).
* **AWS Data Exchange & AWS Clean Rooms:** *Data Exchange* ermöglicht das Finden, Abonnieren und Bereitstellen von Datenprodukten von Drittanbietern; *Clean Rooms* erlauben die gemeinsame, sichere Analyse von Datensätzen mit Partnern, ohne zugrunde liegende Rohdaten auszutauschen oder zu kopieren.
* **Amazon DataZone:** Datenverwaltungsdienst zum Veröffentlichen und Bereitstellen von Daten über einen geschäftsorientierten Datenkatalog mit zentraler Governance über Cloud-, lokale und SaaS-Quellen hinweg.
* **Amazon FinSpace:** Datenverwaltungs- und Analysedienst speziell für die Finanzdienstleistungsbranche (FSI) zur Katalogisierung, Zugriffssteuerung, Prüfprotokollierung und Aufbereitung von Finanzdaten.

### Echtzeit-Streaming (Kinesis & MSK)
* **Amazon Kinesis:** Plattform für Echtzeit-Streaming-Daten (z. B. Protokolle, Clickstreams, IoT-Telemetrie, Audio/Video):
  * *Kinesis Data Streams:* Skalierbarer Echtzeit-Stream für hohe Datenmengen mit geringer Latenz im Millisekundenbereich.
  * *Amazon Data Firehose:* Verwalteter Stream-Zustelldienst zum Laden, Transformieren, Komprimieren und Formatkonvertieren (z. B. Spaltenformate) von Streaming-Daten in Zielspeicher und Analysewerkzeuge.
  * *Managed Service für Apache Flink:* Verwaltete Echtzeit-Stream-Verarbeitung und -Analyse (u. a. mit SQL oder Java).
  * *Kinesis Video Streams:* Sicheres Streamen, Indizieren und Verarbeiten von Videodaten vernetzter Geräte für Wiedergabe, Analysen und Computer Vision.
* **Amazon Managed Streaming for Apache Kafka (Amazon MSK):** Verwalteter Dienst für *Apache Kafka*-Cluster zur Echtzeit-Streaming-Pipeline ohne manuellen Cluster-, Patch- und Ausfallbetrieb.

---

## 3. Vergleichsübersicht & IHK-Prüfungslogik

### Kompakte Übersicht der Analyse- & Data-Engineering-Dienste

| Dienst / Bereich | Hauptaufgabe | Typischer Einsatzfall |
| :--- | :--- | :--- |
| **Athena** | Serverlose SQL-Abfragen auf Objektspeicher | Ad-hoc-Analysen ohne Infrastrukturbetrieb |
| **Redshift / Serverless** | Cloud-Data-Warehouse | Komplexe OLAP-/BI-Abfragen auf großen Datenmengen |
| **EMR** | Verwaltetes Big-Data-Framework (Spark, Hadoop/Hive, Presto) | Verteilte Verarbeitung großer Datenmengen |
| **Glue & Lake Formation** | ETL, Metadatenkatalog & Data-Lake-Governance | Datenaufbereitung, Schema-Katalog & zentrale Zugriffsregeln |
| **Kinesis & MSK** | Echtzeit-Datenstreaming (Kinesis / Apache Kafka) | Clickstreams, IoT-Telemetrie, Log-Streams, Live-Auswertung |
| **OpenSearch / CloudSearch** | Suche, Log- & Vektoranalyse | Volltext-/Vektorsuche, Monitoring & Protokollanalyse |
| **QuickSight / Quick** | Business Intelligence & Dashboards | Interaktive Berichte und Visualisierungen |

---

> [!WARNING] **IHK-Prüfungsstolperfallen**
> * **Stolperfalle 1 (Data Lake vs. Data Warehouse vs. Transaktionsdatenbank):** Ein *Data Lake* speichert Roh- und aufbereitete Daten oft zentral im Objektspeicher für flexible Analysen und KI/ML; ein *Data Warehouse* ist auf strukturierte, analytische Auswertungen optimiert; relationale Datenbanken sind auf laufende Transaktionen (*OLTP*) ausgelegt.
> * **Stolperfalle 2 (Streaming vs. Batch-Verarbeitung):** *Streaming* (z. B. Kinesis, MSK) verarbeitet fortlaufend eintreffende Ereignisse zeitnah, während *Batch*- oder intervallgesteuerte Pipelines (z. B. Glue-Jobs, Data Pipeline) größere Datenpakete gebündelt oder zeitgesteuert verarbeiten.
> * **Stolperfalle 3 (Rohdaten teilen vs. Clean Rooms):** Sollen Daten gemeinsam mit Partnern ausgewertet werden, ohne Rohdaten direkt preiszugeben oder zu kopieren, sind *Clean Rooms* das passende Konzept.

---

> [!TIP] **Prüfungstipp für AP01 & AP02**
> Unterscheide bei Daten- und Analyseaufgaben nach **Zeitverhalten** (Echtzeit-Stream vs. Batch/Intervall), **Datenstruktur** (roh/unstrukturiert im Data Lake vs. strukturiert/aggregiert im Data Warehouse) und **Betriebsaufwand** (serverlos vs. verwalteter Cluster).

---

<details>
<summary><b>Lernkontrolle: Drei Prüfungsfragen zu Analysen & Data Engineering</b></summary>

* **Frage 1 (FIAE & FISI / AP02):** Wann eignet sich ein serverloser SQL-Abfragedienst wie *Amazon Athena* besonders gut?
  * *Antwort:* Wenn Daten bereits im Objektspeicher liegen und mit Standard-SQL analysiert werden sollen, ohne vorab ein Data Warehouse oder einen Cluster dauerhaft zu betreiben und zu verwalten.
* **Frage 2 (FISI / AP02):** Welchen Unterschied gibt es zwischen *Kinesis Data Streams* und einem verwalteten Zustelldienst wie *Data Firehose*?
  * *Antwort:* *Kinesis Data Streams* dient als skalierbarer Echtzeit-Datenstrom für eigene Consumer und Echtzeit-Anwendungen mit geringer Latenz, während *Data Firehose* eingehende Streaming-Daten automatisiert (inkl. Transformation/Komprimierung/Formatierung) in Zielspeicher und Analyseziele überträgt.
* **Frage 3 (FIAE / AP02):** Welche Aufgaben übernehmen *AWS Glue* und *AWS Lake Formation* in einer Data-Lake-Architektur?
  * *Antwort:* *AWS Glue* übernimmt ETL-Aufgaben sowie Katalogisierung und Datenqualitätsprüfungen, während *AWS Lake Formation* den Aufbau und die zentrale Sicherheits-/Zugriffsverwaltung des Data Lakes vereinfacht.

</details>

---

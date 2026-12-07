
**Tags:** `#[CloudComputing]` `#[Speicher]` `#[Backup]` `#[DisasterRecovery]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Diese Lektion behandelt den Bereich **Speicher** im Stil unserer IHK-Prüfungsvorbereitung (AP1/AP2 für FIAE und FISI). Im Mittelpunkt stehen die drei Speicherklassen **Block**, **File** und **Object Storage**, spezialisierte Dateisysteme, hybride Speicher- und Cache-Lösungen sowie automatisiertes Backup und Disaster Recovery.

---

## 1. Speicherarten im Überblick: Block, File & Object

### Grundprinzipien der Speicherarchitektur
* **Block-Storage (Amazon EBS):** Stellt persistente Block-Speicher-Volumes für virtuelle Server bereit. Jedes Volume wird innerhalb seiner Availability Zone automatisch repliziert, um Ausfallsicherheit und niedrige Latenz zu bieten; die Kapazität lässt sich bei Bedarf anpassen.
* **File-Storage (Amazon EFS & Amazon FSx):** Gemeinsame Dateisysteme über Netzwerkprotokolle für parallele Zugriffe mehrerer Instanzen, Container oder lokaler Systeme.
* **Object-Storage (Amazon S3):** Skalierbarer Objektspeicher für beliebige Datenmengen und -formate – Grundlage für Data Lakes, Backups, statische Inhalte, Analysen und KI/ML-Workflows.

### Gemeinsame Dateisysteme im Vergleich
* **Amazon EFS (Elastic File System):** Verwaltetes, elastisches Dateisystem (primär für Linux-Workloads) mit automatischer Kapazitätsskalierung bis in den Petabyte-Bereich ohne Unterbrechung. Als regionaler Dienst über mehrere Availability Zones hinweg verfügbar, unterstützt massiv parallelen Zugriff vieler Instanzen und lässt sich auch mit lokalen Servern (z. B. über Direct Connect oder Site-to-Site VPN) nutzen.
* **Amazon FSx für Lustre:** Hochleistungsfähiges Dateisystem für rechenintensive Workloads wie High Performance Computing (HPC), Machine Learning, Videoverarbeitung oder Finanzsimulationen.
* **Amazon FSx für Windows File Server:** Verwaltetes Dateisystem auf Basis von Windows-Server-Technologie für unternehmensweite Windows-Dateifreigaben und klassische Anwendungen.
* **Amazon FSx für ONTAP / OpenZFS:** Verwaltete Dateisysteme auf Basis etablierter Storage- bzw. ZFS-Technologien für komplexe Speicherfunktionen, Snapshots, Klone und Migrationen.

<details>
<summary><b>Praxisfall & Übung: Block vs. File vs. Object richtig zuordnen</b></summary>

* **Ausgangslage:** Ein Unternehmen betreibt einen Datenbank-/Applikationsserver, ein geteiltes Verzeichnis für mehrere Linux-Dienste sowie ein Archiv für Millionen von Dokumenten und Rohdaten.
* **Zuordnung:**
  * **Betriebssystem-/Applikationslaufwerk einer einzelnen VM:** **Block-Storage (EBS)** in derselben Availability Zone wie die Instanz.
  * **Gemeinsames Verzeichnis für mehrere parallele Linux-Instanzen:** **File-Storage (EFS)** mit automatischer Skalierung.
  * **Zentrales Archiv, Data Lake und Backup-Ablage:** **Object-Storage (S3)**.

</details>

---

## 2. Hybride Speicherlösungen & Caching

* **AWS Storage Gateway:** Verbindet lokale Umgebungen nahtlos mit Cloud-Speicher, um hybride Speicher-Szenarien (z. B. Cloud-gestütztes Backup/Archiv oder lokalen Zugriff auf Cloud-Daten) ohne Bruch in bestehenden Workflows umzusetzen.
* **Amazon File Cache:** Beschleunigt den Zugriff auf verteilte Daten (auch über Standorte oder Speicherquellen hinweg) durch schnelles Caching, damit rechenintensive Workloads nicht auf langsame Datenquellen warten müssen.
* **Datenbewegung & -integration (*Data in Motion*):** In Speicherarchitekturen greifen Speicher- und Transferdienste (wie *DataSync*, *Transfer Family* und *Snow Family* aus dem Migrationsbereich) ineinander, um Daten zwischen On-Premises, Edge und Cloud zu bewegen.

---

## 3. Backup & Disaster Recovery

* **AWS Backup:** Zentralisiert und automatisiert den Datenschutz (Backups) dienst- und kontenübergreifend richtliniengesteuert. Unterstützt u. a. virtuelle Maschinen, Block-Volumes, relationale und NoSQL-Datenbanken, Dateisysteme sowie Storage-Gateway-Volumes und hilft bei der Einhaltung von Aufbewahrungs- und Datenschutzrichtlinien.
* **Amazon Elastic Disaster Recovery (DRS):** Minimiert Ausfallzeiten und Datenverlust durch kontinuierliche, kostengünstige Replikation lokaler oder cloudbasierter Server in ein Staging-Subnetz der Zielregion. Ermöglicht unterbrechungsfreie Recovery- und Failback-Tests sowie schnelle Wiederherstellung im Ernstfall.

---

## 4. Vergleichsübersicht & IHK-Prüfungslogik

### Kompakte Übersicht der Speicher- & Recovery-Dienste

| Dienst / Kategorie | Speichertyp / Rolle | Kernmerkmal / Vorteil | Typischer Einsatzfall |
| :--- | :--- | :--- | :--- |
| **Amazon EBS** | Block-Storage | Automatische Replikation in der AZ, niedrige Latenz, anpassbare Größe | System- und Datenvolumes für einzelne VMs |
| **Amazon EFS** | File-Storage (regional) | Elastische Kapazität bis Petabyte, paralleler Zugriff, Multi-AZ | Gemeinsame Dateisysteme für Linux-Workloads & Hybrid |
| **Amazon FSx (Lustre / Windows / ONTAP / OpenZFS)** | Spezialisierter File-Storage | Optimiert für Durchsatz/HPC, Windows-Freigaben oder Storage-Features | HPC/ML, Windows-Shares, komplexe Dateisystem-Workloads |
| **Amazon S3** | Object-Storage | Hohe Skalierbarkeit & Flexibilität für unstrukturierte/große Datenmengen | Data Lakes, statische Inhalte, Analysen, KI/ML, Archiv |
| **Storage Gateway & File Cache** | Hybrid & Caching | Anbindung lokaler Infrastruktur & schnelles Caching verteilter Daten | Hybride Speicherarchitekturen, Beschleunigung von Workloads |
| **AWS Backup** | Zentrales Backup-Management | Richtlinienbasierte, automatisierte Sicherung über viele Dienste | Einheitliche Backup-Strategie & Compliance-Aufbewahrung |
| **Elastic Disaster Recovery** | Disaster Recovery | Kontinuierliche Replikation & schnelle Wiederherstellung/Failback-Tests | Ausfallsicherung & Notfallwiederherstellung von Servern |

---

> [!WARNING] **IHK-Prüfungsstolperfallen**
> * **Stolperfalle 1 (Block-Storage an andere Availability Zone anhängen):** Ein *EBS-Volume* ist an seine *Availability Zone* gebunden und lässt sich nicht direkt an eine Instanz in einer anderen AZ hängen. Für Multi-AZ-Zugriff eignen sich je nach Szenario regionale Dateisysteme (*EFS*) oder replizierte Datenbank-/Anwendungsschichten.
> * **Stolperfalle 2 (Replikation/Snapshot mit einem vollständigen Backup gleichsetzen):** Replikation und Snapshots erhöhen zwar die Verfügbarkeit bzw. sichern einen Zustand, ersetzen aber keine durchdachte, unabhängige Datensicherung nach klaren Wiederherstellungszielen (RPO/RTO).
> * **Stolperfalle 3 (Falsches Dateisystem für Windows vs. Linux/HPC):** Für klassische Windows-Dateifreigaben ist *FSx für Windows File Server* vorgesehen, für paralleles Linux-Sharing *EFS* und für hochdurchsatzstarke HPC-/ML-Berechnungen *FSx für Lustre*.

---

> [!TIP] **Prüfungstipp für AP01 & AP02**
> Unterscheide bei Speicheraufgaben strikt nach **Zugriffsart**:
> * **Block** $\rightarrow$ einzelnes Laufwerk für eine VM (*EBS*)
> * **File** $\rightarrow$ geteiltes Verzeichnis über Netzwerkprotokolle (*EFS*, *FSx*)
> * **Object** $\rightarrow$ skalierbare Objekte/Dateien mit Metadaten und API-Zugriff (*S3*)

---

<details>
<summary><b>Lernkontrolle: Drei Prüfungsfragen zu Speicher & Backup</b></summary>

* **Frage 1 (FISI / AP02):** Welcher Speichertyp eignet sich für ein gemeinsames Verzeichnis, auf das mehrere Linux-Instanzen gleichzeitig zugreifen und das automatisch mit dem Datenbestand mitwachsen soll?
  * *Antwort:* Ein verwaltetes, elastisches Netzwerk-Dateisystem wie **Amazon EFS** (File-Storage), da es automatisch skaliert und parallelen Zugriff mehrerer Instanzen über Availability Zones hinweg unterstützt.
* **Frage 2 (FISI & FIAE / AP02):** Wofür wird *Amazon S3* im Zusammenspiel mit Analyse- und KI-Diensten typischerweise eingesetzt?
  * *Antwort:* Als zentraler, hochskalierbarer **Object-Storage** (z. B. als Data Lake oder Datengrundlage), aus dem Analyse-, Streaming-, Visualisierungs- und Machine-Learning-Dienste Daten lesen und schreiben können.
* **Frage 3 (FISI / AP02):** Welchen Vorteil bietet *AWS Backup* gegenüber isolierten Einzel-Skripten für verschiedene Dienste?
  * *Antwort:* Es zentralisiert und automatisiert Datensicherungen über verschiedene Dienste und Konten hinweg anhand einheitlicher Richtlinien und erleichtert so die Verwaltung und Compliance-Prüfung.

</details>

---

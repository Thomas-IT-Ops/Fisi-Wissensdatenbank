
**Tags:** `#[CloudComputing]` `#[Migration]` `#[DataTransfer]` `#[IoT]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Diese Lektion behandelt die Bereiche **Migration und Transfer** sowie **Internet der Dinge (IoT)** im Stil unserer IHK-Prüfungsvorbereitung (AP1/AP2 für FIAE und FISI). Im Mittelpunkt stehen Bestandsaufnahme, Rehosting/Modernisierung, Datenbankmigration, physische Datentransporte und automatisierte Datei-/Datensynchronisation sowie das Verbinden, Verwalten und lokale Verarbeiten von IoT-Geräten.

---

## 1. Migration, Datenbanken & Datentransfer

### Bestandsaufnahme, Planung & Migration von Workloads
* **Bestandsaufnahme & Planung (Application Discovery Service & Migration Hub):** Erfasst lokale Server, Abhängigkeiten und Nutzungsdaten, um Migrationswellen zu planen und den Fortschritt von Migrationsprojekten zentral zu verfolgen.
* **Server-Migration & Modernisierung (AWS Transform / Application Migration Service & Mainframe Modernization):** Überführt bestehende Server-Workloads (z. B. Lift-and-Shift) sowie Mainframe-Anwendungen kontrolliert in die Cloud oder modernisiert sie schrittweise.
* **Datenbankmigration (AWS Database Migration Service / DMS):** Migriert relationale Datenbanken, Data Warehouses und andere Datenspeicher zuverlässig und mit minimaler Ausfallzeit – auch zwischen unterschiedlichen Datenbank-Engines (heterogene Migration).

### Physischer Transport & Netzwerk-Datentransfer
* **Physischer Datentransport (AWS Snow Family):** Robuste, tragbare bzw. transportable Geräte (z. B. Snowcone, Snowball Edge) zum sicheren Übertragen großer Datenmengen (Terabyte- bis Petabyte-/Exabyte-Bereich) sowie für Edge-Verarbeitung in Umgebungen mit geringer oder fehlender Netzwerkbandbreite.
* **Automatisierte Datensynchronisation (AWS DataSync):** Beschleunigt und automatisiert das Kopieren und Synchronisieren großer Datenmengen zwischen lokalen Speichern/Dateisystemen/Objektspeichern und Cloud-Speichern über Netzwerkverbindungen (inkl. Integritätsprüfungen und Bandbreitensteuerung).
* **Verwalteter Dateitransfer (AWS Transfer Family):** Stellt vollständig verwaltete Endpunkte für gängige Dateiübertragungsprotokolle (wie SFTP, FTPS und FTP) bereit, um bestehende externe Partner- oder Automatisierungsprozesse nahtlos an den Cloud-Objektspeicher anzubinden.

<details>
<summary><b>Praxisfall & Übung: 50 TB Daten bei langsamer Leitung vs. laufender Dateiabgleich</b></summary>

* **Ausgangslage:** Ein Standort hat 50 TB historische Daten mit stark begrenzter Internetbandbreite und betreibt zusätzlich einen aktiven Fileserver, dessen Verzeichnisse täglich synchronisiert werden müssen.
* **Lösungsansatz:**
  * Für die große Erstmenge bei schwacher Leitung eignet sich ein physisches Transportgerät (*Snow Family*) mit anschließendem Datenabgleich.
  * Für den laufenden, inkrementellen Abgleich aktiver Verzeichnisse ist ein automatisierter Synchronisierungsdienst (*DataSync*) ideal.

</details>

---

## 2. Internet der Dinge (IoT) & Edge-Steuerung

### Geräteanbindung, Regeln & Flottenmanagement
* **Zentrale IoT-Plattform (AWS IoT Core):** Verbindet Milliarden von IoT-Geräten sicher und bidirektional über Protokolle wie MQTT und HTTPS mit Cloud-Diensten. Leitet Gerätenachrichten anhand von Regeln an andere Dienste weiter und pflegt den virtuellen Zustand (*Device Shadow*) von Geräten.
* **Geräte- & Flottenverwaltung (AWS IoT Device Management & IoT Device Defender):** Registriert, organisiert, überwacht und aktualisiert Geräteflotten (*Over-the-Air-Updates*) und prüft Gerätekonfigurationen sowie -verhalten fortlaufend auf Sicherheitsabweichungen.

### Lokale Edge-Verarbeitung & Echtzeit-Betriebssysteme
* **Lokale Intelligenz am Edge (AWS IoT Greengrass):** Erweitert Cloud-Funktionen auf lokale Edge-Geräte, damit diese Daten vor Ort filtern, verarbeiten, auf lokale Ereignisse reagieren und auch bei zeitweise unterbrochener Internetverbindung zuverlässig weiterarbeiten können.
* **Mikrocontroller-Betriebssystem (FreeRTOS):** Open-Source-Echtzeitbetriebssystem (*RTOS*) für kleine Mikrocontroller mit begrenztem Speicher, inklusive Bibliotheken für sichere Cloud-Anbindung und lokale Konnektivität.

---

## 3. Vergleichsübersicht der Migrations-, Transfer- & IoT-Dienste

| Dienst / Bereich | Hauptaufgabe | Typischer Einsatzfall |
| :--- | :--- | :--- |
| **Application Discovery & Migration Hub** | Inventarisierung, Abhängigkeiten & Migrations-Tracking | Vorbereitung und Steuerung von Cloud-Migrationen |
| **Application Migration Service / Mainframe Modernization** | Server- & Mainframe-Migration / Modernisierung | Überführung bestehender Workloads & Altsysteme |
| **Database Migration Service (DMS)** | Datenbankmigration (homogen & heterogen) | Umzug von Datenbanken mit geringer Ausfallzeit |
| **Snow Family** | Physischer Datentransport & Edge-Compute | Große Datenmengen bei begrenzter Bandbreite / Edge |
| **DataSync & Transfer Family** | Automatisierte Synchronisation & SFTP/FTPS/FTP | Laufender Datenabgleich & Dateiübertragung mit Partnern |
| **IoT Core, Device Management & Defender** | Geräteanbindung, Regeln, Flotten- & Sicherheitschecks | Vernetzte Sensoren, Maschinen und Geräteflotten |
| **IoT Greengrass & FreeRTOS** | Edge-Ausführung & Mikrocontroller-RTOS | Lokale Vorverarbeitung, Offline-Fähigkeit & Embedded-Geräte |
---

## 4. IHK-Prüfungslogik & Stolperfallen

> [!WARNING] **IHK-Prüfungsstolperfallen**
> * **Stolperfalle 1 (Physischer Transport vs. Netzwerk-Transfer):** *Snow Family* löst das Problem großer Datenmengen bei langsamer oder unzuverlässiger Leitung durch physischen Transport; *DataSync* und *Transfer Family* nutzen bestehende Netzwerkverbindungen für automatisierte Synchronisation bzw. Protokoll-Transfers (SFTP/FTPS/FTP).
> * **Stolperfalle 2 (Jede IoT-Nachricht sofort in die Cloud schicken):** Bei hohen Datenraten, strengen Latenzen oder instabilen Verbindungen vor Ort ist die Verarbeitung direkt am Edge (*IoT Greengrass*) oft deutlich robuster und effizienter als der ausschließliche Roundtrip in die Cloud.
> * **Stolperfalle 3 (Migration ohne Bestandsaufnahme):** Ohne vorherige Erfassung von Abhängigkeiten (*Application Discovery*) drohen bei einer Migration unerwartete Ausfälle, weil Kommunikationswege zwischen Anwendungen und Datenbanken übersehen werden.

---

> [!TIP] **Prüfungstipp für AP01 & AP02**
> Unterscheide bei Migrations- und IoT-Aufgaben immer nach **Engpassfaktor** (Netzwerkbandbreite vs. Ausfallzeit vs. Abhängigkeiten) bzw. **Ausführungsort** (Cloud-Zentrale vs. lokales Edge-Gerät vs. ressourcenarmer Mikrocontroller).

---

<details>
<summary><b>Lernkontrolle: Drei Prüfungsfragen zu Migration, Transfer & IoT</b></summary>

* **Frage 1 (FISI / AP02):** Wann ist ein physischer Datentransport (z. B. über die *Snow Family*) einer reinen Netzwerkübertragung vorzuziehen?
  * *Antwort:* Wenn sehr große Datenmengen übertragen werden müssen und die verfügbare Netzwerkbandbreite zu gering oder unzuverlässig ist, sodass eine reine Übertragung über das Netz zu lange dauern oder scheitern würde.
* **Frage 2 (FIAE & FISI / AP02):** Welchen Vorteil bietet der Einsatz von *IoT Greengrass* auf lokalen Edge-Gateways?
  * *Antwort:* Edge-Geräte können Daten lokal verarbeiten und auf Ereignisse reagieren, wodurch Latenz sinkt, Bandbreite gespart wird und der Betrieb auch bei vorübergehender Trennung von der Cloud fortgesetzt werden kann.
* **Frage 3 (FISI / AP02):** Welche Rolle spielt der *Database Migration Service (DMS)* bei einem Datenbankumzug?
  * *Antwort:* Er unterstützt die Migration von Datenbanken mit geringer Ausfallzeit und ermöglicht auch den Wechsel zwischen unterschiedlichen Datenbank-Engines.

</details>

---

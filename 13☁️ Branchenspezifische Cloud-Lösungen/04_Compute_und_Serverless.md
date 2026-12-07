
**Tags:** `#[CloudComputing]` `#[Compute]` `#[Serverless]` `#[Skalierung]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Diese Lektion behandelt den Bereich **Compute und Serverless** im Stil unserer IHK-Prüfungsvorbereitung (AP1/AP2 für FIAE und FISI). Im Mittelpunkt stehen virtuelle Server (EC2) samt Instanztypen und Preismodellen, automatische Skalierung (Auto Scaling), einfache Komplett-Bereitstellungen (Lightsail), ereignisgesteuerte Serverless-Funktionen (Lambda), Stapelverarbeitung (Batch), Platform-as-a-Service (Elastic Beanstalk) sowie hybride bzw. lokale Edge-Compute-Erweiterungen (Outposts, Local Zones, Wavelength).

---

## 1. Virtuelle Server (EC2) & Instanzkategorien

### Grundprinzip von Amazon EC2 (Elastic Compute Cloud)
* **Skalierbare Rechenkapazität:** Stellt virtuelle Maschinen (Instanzen) mit frei wählbarem Betriebssystem (Linux, Windows), CPU-, Arbeitsspeicher-, Speicher- und Netzwerkkonfiguration innerhalb von Minuten bereit.
* **Sicherheit & Netzwerk:** Instanzen laufen in logisch isolierten virtuellen Netzen (VPC) und werden über Sicherheitsgruppen (*Security Groups*), Schlüsselpaare (SSH/RDP) sowie Zugriffsrollen (IAM) abgesichert.
* **Elastizität:** Rechenkapazität lässt sich bedarfsgerecht hoch- oder herunterskalieren – man bezahlt nur für die tatsächlich genutzte Kapazität.

### Wichtige Instanzfamilien nach Einsatzzweck

| Kategorie | Schwerpunkt | Typische Anwendungsfälle |
| :--- | :--- | :--- |
| **Universell einsetzbar (General Purpose)** | Ausgewogenes Verhältnis von Rechenleistung, Arbeitsspeicher und Netzwerk | Webserver, Code-Repositories, Mikroservices, kleinere bis mittlere Datenbanken |
| **Rechenoptimiert (Compute Optimized)** | Hohes Verhältnis von vCPUs zu Arbeitsspeicher | Batch-Verarbeitung, Medien-Transkodierung, Hochleistungs-Webserver, wissenschaftliche Modellierung, Gaming-Server |
| **Arbeitsspeicheroptimiert (Memory Optimized)** | Schnelle Verarbeitung großer Datenmengen direkt im RAM | In-Memory-Datenbanken, Echtzeit-Big-Data-Analysen, hochperformante Caches |
| **Speicheroptimiert (Storage Optimized)** | Hoher sequenzieller Lese-/Schreibdurchsatz und extrem hohe IOPS auf lokalem Speicher | NoSQL-Datenbanken, Data Warehousing, verteilte Dateisysteme, Suchmaschinen |
| **Beschleunigtes Computing (Accelerated Computing)** | Hardware-Beschleuniger (GPUs, FPGAs, spezialisierte KI-Chips) | Machine Learning (Training & Inferenz), Grafik-Rendering, Video-Streaming, Simulationen |

### EC2-Kauf- und Preismodelle im Vergleich
* **On-Demand-Instanzen:** Abrechnung pro Sekunde oder Stunde ohne langfristige Bindung oder Vorabzahlung; ideal für unvorhersehbare Lasten, Tests und Kurzzeit-Workloads.
* **Savings Plans & Reserved Instances:** Deutliche Rabatte gegenüber On-Demand bei Verpflichtung zu einer konstanten Nutzung über 1 oder 3 Jahre; geeignet für planbare Grundlasten.
* **Spot-Instanzen:** Nutzung ungenutzter Rechenkapazitäten zu stark reduzierten Preisen, allerdings mit möglicher kurzfristiger Unterbrechung durch den Anbieter; ideal für zustandslose, fehlertolerante Batch- oder Analyse-Jobs.
* **Dedizierte Hosts / Dedizierte Instanzen:** Physische Server, die ausschließlich für einen einzelnen Kunden reserviert sind – wichtig bei strengen Compliance-Vorgaben oder servergebundenen Softwarelizenzen (BYOL).

<details>
<summary><b>Praxisfall & Übung: Preismodelle sinnvoll kombinieren</b></summary>

* **Ausgangslage:** Ein Online-Shop benötigt dauerhaft 4 Webserver als Grundlast, tagsüber zusätzlich 2 bis 6 Server für Lastspitzen und nachts Rechenleistung für eine unterbrechbare Bildoptimierung von Produktfotos.
* **Architekturentscheidung:**
  * **Grundlast (4 Instanzen):** *Savings Plans* oder *Reserved Instances* für maximale Kostenersparnis im Dauerbetrieb.
  * **Tagesspitzen (2–6 Instanzen):** *On-Demand-Instanzen* über *Auto Scaling*, da Dauer und Höhe schwanken und keine Unterbrechung erlaubt ist.
  * **Nächtliche Bildoptimierung:** *Spot-Instanzen* kombiniert mit einer Warteschlange (z. B. SQS), sodass unterbrochene Jobs problemlos neu gestartet werden können.

</details>

---

## 2. Skalierung, Serverless & Platform-as-a-Service (PaaS)

### Auto Scaling
* **Prinzip:** Überwacht laufende Anwendungen und passt die Kapazität automatisch an, um gleichbleibende Leistung zu möglichst geringen Kosten sicherzustellen.
* **Skalierungsarten:**
  * *Dynamische Skalierung:* Reagiert in Echtzeit auf Metriken wie CPU-Auslastung oder Anfrageanzahl.
  * *Vorausschauende Skalierung (Predictive Scaling):* Nutzt maschinelles Lernen, um wiederkehrende Lastmuster vorherzusagen und Instanzen rechtzeitig vor der Spitze bereitzustellen.
  * *Zeitgesteuerte Skalierung (Scheduled Scaling):* Skaliert zu fest bekannten Zeiten (z. B. montags um 08:00 Uhr).
* **Selbstheilung:** Erkennt fehlerhafte Instanzen über Zustandsprüfungen, beendet sie automatisch und startet Ersatzinstanzen.

### Serverless Computing mit AWS Lambda
* **Serverless-Prinzip:** Ausführung von Programmcode (Funktionen) als Reaktion auf Ereignisse (z. B. HTTP-Anfragen über API Gateway, Datei-Uploads in einen Objektspeicher, Nachrichten in einer Warteschlange), ohne eigene Server oder Betriebssysteme zu verwalten.
* **Abrechnung & Skalierung:** Skaliert automatisch von null auf tausende parallele Ausführungen; abgerechnet wird nach Anzahl der Aufrufe und exakter Ausführungsdauer (millisekundengenau) – im Leerlauf fallen keine Rechenkosten an.
* **Einsatzgrenzen:** Ideal für kurzlebige, ereignisgesteuerte Aufgaben und Microservices; weniger geeignet für dauerhaft laufende Monolithen oder langlaufende Prozesse mit festem lokalen Zustand.

### Weitere wichtige Compute-Dienste im Überblick
* **AWS Elastic Beanstalk (PaaS):** Entwickler laden nur ihren Anwendungscode (z. B. Java, Python, Node.js, .NET, PHP, Go, Docker) hoch; der Dienst übernimmt automatisch Kapazitätsbereitstellung, Load Balancing, Auto Scaling und Anwendungsüberwachung – bei weiterhin vollem Zugriff auf die zugrundeliegenden Ressourcen.
* **Amazon Lightsail:** Vereinfachter Einstieg mit vorkonfigurierten virtuellen Private Servern (VPS), Speicher, DNS und fester monatlicher Preisstruktur – geeignet für einfache Webseiten, Blogs oder kleine Testumgebungen.
* **AWS Batch:** Plant, verwaltet und führt hunderttausende Stapelverarbeitungs-Jobs (Batch-Jobs) effizient aus, indem benötigte Compute-Ressourcen dynamisch bereitgestellt und nach Abschluss wieder abgebaut werden.
* **Serverless-Alternativen für Web-Apps:** *AWS App Runner* stellt Webanwendungen und APIs direkt aus Quellcode oder Container-Images vollautomatisch inklusive Load Balancing und Skalierung bereit.

---

## 3. Hybride & Edge-Compute-Erweiterungen

* **AWS Outposts:** Bringt dieselbe Cloud-Hardware, Infrastruktur und APIs direkt in das lokale Rechenzentrum des Kunden – wichtig bei extrem niedriger Latenz zu lokalen Maschinen oder lokalen Datenresidenz-Pflichten.
* **AWS Local Zones:** Platzieren Compute-, Speicher- und Datenbankdienste in unmittelbarer geografischer Nähe großer Ballungsräume für latenzkritische Anwendungen (z. B. Echtzeit-Gaming, Live-Videoproduktion).
* **AWS Wavelength:** Integriert Cloud-Rechen- und Speicherkapazitäten direkt in die 5G-Netze von Telekommunikationsanbietern, um extrem geringe Latenzen für mobile Edge-Anwendungen (z. B. vernetzte Fahrzeuge, AR/VR, Industrie-IoT) zu erreichen.

---

## 4. Entscheidungsmatrix & IHK-Prüfungslogik

### Vergleich der wichtigsten Compute-Optionen

| Dienst / Modell | Servicemodell | Verwaltungsaufwand Kunde | Typischer Einsatzfall |
| :--- | :--- | :--- | :--- |
| **EC2** | IaaS | Hoch (OS, Patches, Laufzeitumgebung, Anwendung) | Volle Kontrolle über OS/Kernel, individuelle Software, Legacy-Workloads |
| **Lightsail** | Vereinfachtes IaaS/VPS | Mittel (einfache Verwaltung, feste Pakete) | Kleine Webseiten, einfache Einzelserver, kalkulierbare Monatspauschale |
| **Elastic Beanstalk** | PaaS | Gering (Fokus auf Code & Konfiguration) | Webanwendungen mit automatisiertem Deployment, Scaling und Load Balancing |
| **Lambda** | FaaS / Serverless | Minimal (nur Funktionscode & Trigger) | Ereignisgesteuerte Verarbeitung, APIs, Webhooks, kurze Automatisierungen |
| **Batch** | Verwaltete Batch-Orchestrierung | Gering (Job-Definition & Container/Skript) | Rechenintensive Stapelverarbeitung, Simulationen, Daten-Pipelines |
| **Outposts / Local Zones / Wavelength** | Hybrid / Edge IaaS | Hoch bis Mittel (je nach genutztem Dienst) | Lokale Datenresidenz, extrem niedrige Latenz vor Ort oder im 5G-Netz |

---

> [!WARNING] **IHK-Prüfungsstolperfallen**
> * **Stolperfalle 1 (IaaS vs. PaaS vs. Serverless beim Patch-Management):** Bei **EC2 (IaaS)** ist der Kunde selbst für Betriebssystem-Updates und Sicherheitspatches verantwortlich. Bei **Elastic Beanstalk (PaaS)** und **Lambda (Serverless)** verwaltet der Anbieter das zugrundeliegende Betriebssystem bzw. die Laufzeitinfrastruktur.
> * **Stolperfalle 2 (Spot-Instanzen für kritische Echtzeit-Datenbanken):** Spot-Instanzen bieten zwar bis zu sehr hohe Rabatte gegenüber On-Demand, können aber bei Kapazitätsengpässen kurzfristig beendet werden. Sie dürfen daher **niemals** allein für unternehmenskritische, zustandsbehaftete Einzelinstanzen eingesetzt werden.
> * **Stolperfalle 3 (Lambda für Dauerläufer):** Serverless-Funktionen sind auf ereignisgesteuerte, begrenzte Ausführungszeiten ausgelegt. Für dauerhaft laufende Prozesse oder langlebige Verbindungen sind EC2 oder Container-Dienste (ECS/EKS/Fargate) die richtige Wahl.

---

> [!TIP] **Prüfungstipp für AP01 & AP02**
> Prüfe bei Compute-Szenarien in der Prüfung immer drei Leitfragen:
> 1. **Kontrolle vs. Komfort:** Braucht der Kunde vollen OS-Zugriff (*EC2*) oder möchte er nur Code bereitstellen (*Elastic Beanstalk / Lambda*)?
> 2. **Lastprofil:** Ist die Last konstant (*Savings Plans / Reserved*), schwankend (*On-Demand + Auto Scaling*), sporadisch/ereignisgesteuert (*Lambda*) oder unterbrechbar (*Spot / Batch*)?
> 3. **Standort & Latenz:** Reicht eine Standard-Region oder verlangen Latenz/Datenschutz *Outposts*, *Local Zones* oder *Wavelength*?

---

<details>
<summary><b>Lernkontrolle: Drei Prüfungsfragen zu Compute & Serverless</b></summary>

* **Frage 1 (FISI / AP02):** Ein Unternehmen betreibt eine Webanwendung mit stark schwankender Besucherzahl tagsüber und fast keiner Nutzung nachts. Welche Kombination aus Compute- und Skalierungsmechanismus ist wirtschaftlich und technisch sinnvoll?
  * *Antwort:* **Auto Scaling** mit **On-Demand-Instanzen** (ggf. kombiniert mit einer kleinen reservierten Grundlast) oder bei ereignisgesteuerter Architektur **Serverless-Funktionen (Lambda)**, da Ressourcen bei geringer Last automatisch heruntergefahren bzw. nur bei Aufrufen abgerechnet werden.
* **Frage 2 (FIAE & FISI / AP02):** Worin liegt der Unterschied zwischen *Elastic Beanstalk* und *AWS Lambda*?
  * *Antwort:* **Elastic Beanstalk** ist ein PaaS-Dienst für komplette Anwendungen, bei dem der Anbieter Server, Load Balancer und Skalierung im Hintergrund bereitstellt, der Entwickler aber weiterhin Zugriff auf die zugrundeliegenden EC2-Ressourcen hat. **Lambda** führt reinen Funktionscode ereignisgesteuert ohne sichtbare Serververwaltung und mit millisekundengenauer Abrechnung pro Aufruf aus.
* **Frage 3 (FISI / AP02):** Warum eignet sich *AWS Outposts* für Produktionsanlagen mit strikten Vorgaben zur lokalen Datenhaltung und extrem geringer Latenz?
  * *Antwort:* Weil *Outposts* vollständig verwaltete Cloud-Infrastruktur physisch direkt im lokalen Rechenzentrum des Unternehmens bereitstellt, sodass Daten vor Ort verarbeitet werden und dennoch dieselben APIs und Werkzeuge wie in der Cloud genutzt werden können.

</details>

---

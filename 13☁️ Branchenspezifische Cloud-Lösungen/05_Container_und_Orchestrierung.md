
**Tags:** `#[CloudComputing]` `#[Container]` `#[Docker]` `#[Kubernetes]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Diese Lektion behandelt den Bereich **Container und Orchestrierung** im Stil unserer IHK-Prüfungsvorbereitung (AP1/AP2 für FIAE und FISI). Im Mittelpunkt stehen Container-Repositories, Orchestrierungsdienste, serverlose Container-Ausführung, Modernisierung bestehender Anwendungen sowie verwaltete Kubernetes- und OpenShift-Plattformen.

---

## 1. Container-Grundlagen, Registries & Orchestrierung

### Warum Container in modernen Architekturen eingesetzt werden
* **Portabilität & Konsistenz:** Container bündeln Anwendung, Laufzeitumgebung und Abhängigkeiten in einem standardisierten Image, sodass Workloads zwischen Entwicklerrechner, Test- und Produktionsumgebung konsistent laufen.
* **Effizienz & Dichte:** Im Gegensatz zu vollständigen virtuellen Maschinen teilen sich Container den Kernel des Host-Betriebssystems, starten schnell und lassen sich hochdicht betreiben.
* **Entkopplung & Skalierung:** Ideal für Microservices, CI/CD-Pipelines und elastische Bereitstellungen.

### Zentrale Container-Dienste
* **Container-Image-Registry (Amazon ECR):** Verwaltete Registry zum Speichern, Verwalten und Bereitstellen von Docker-Container-Images in einer hochverfügbaren Umgebung. Feinere Zugriffskontrolle über Richtlinien auf Repository-Ebene; nutzungsabhängige Abrechnung (Speichervolumen und Datenübertragung) ohne Vorabgebühren.
* **Verwaltete Container-Orchestrierung (Amazon ECS):** Hochskalierbarer Orchestrierungsdienst für Docker-Container. Übernimmt Planung, Starten, Stoppen und Überwachen von Containern, ohne dass eine eigene Orchestrierungssoftware installiert oder betrieben werden muss. Integriert sich u. a. mit IAM-Rollen, Sicherheitsgruppen, Load Balancern, Metriken/Protokollen und Infrastructure-as-Code-Vorlagen.
* **Verwaltetes Kubernetes (Amazon EKS):** Führt die Kubernetes-Verwaltungsinfrastruktur über mehrere Availability Zones hinweg aus, um einen Single Point of Failure zu vermeiden. Kubernetes-konform, sodass bestehende Community-Tools, Plugins und Standard-Kubernetes-Workloads problemlos übernommen werden können.

<details>
<summary><b>Praxisfall & Übung: Wann passt ECS und wann EKS?</b></summary>

* **Ausgangslage:** Ein Entwicklungsteam möchte containerisierte Microservices in der Cloud betreiben.
* **Szenario A (Schneller Cloud-Betrieb ohne eigenes Kubernetes-Know-how):** Ein verwalteter Dienst mit enger Integration in die übrigen Cloud-Dienste und minimaler Orchestrierungs-Komplexität (**ECS**, optional serverlos) reduziert den Betriebsaufwand deutlich.
* **Szenario B (Bestehende Kubernetes-Expertise & Multi-Cluster-Standard):** Besteht bereits tiefes Kubernetes-Know-how, werden standardisierte Kubernetes-Manifeste/Helm-Charts genutzt oder soll Portabilität zwischen Standard-Kubernetes-Umgebungen erhalten bleiben, ist ein verwalteter Kubernetes-Dienst (**EKS**) die passende Wahl.

</details>

---

## 2. Serverlose Container, Modernisierung & OpenShift

### Serverlose Container-Ausführung & Webanwendungen
* **Serverlose Container-Engine (AWS Fargate):** Führt Container aus, ohne dass Server oder Cluster verwaltet, bereitgestellt oder skaliert werden müssen. Im Zusammenspiel mit der Orchestrierung (z. B. ECS) werden nur Container-Ressourcen (wie CPU und Speicher), Netzwerk- und Zugriffsrichtlinien definiert – Cluster-Packing und Host-Wartung entfallen.
* **Abgrenzung Fargate vs. EC2-Starttyp:** Beim *EC2-Starttyp* verwalten Teams den zugrundeliegenden Servercluster selbst (mehr Anpassungs- und Kontrollmöglichkeiten, z. B. für spezielle Compliance- oder Hardwareanforderungen); *Fargate* nimmt den Serverbetrieb ab.
* **Vollständig verwaltete Container-Webapps (AWS App Runner):** Erstellt und betreibt containerisierte Webanwendungen und APIs direkt aus Quellcode oder Container-Image – inklusive automatischem Build/Deployment, Lastenausgleich und Skalierung ohne Infrastrukturkenntnisse.

### Modernisierung & Enterprise-Plattformen
* **Anwendungs-Modernisierung (AWS App2Container):** Befehlszeilentool zum Containerisieren bestehender `.NET`- und `Java`-Anwendungen (lokal oder in der Cloud). Analysiert laufende Anwendungen, erfasst Abhängigkeiten, erstellt Container-Images, konfiguriert Netzwerkports sowie Task-/Pod-Definitionen und generiert Deployment- bzw. CI/CD-Vorlagen.
* **Verwaltetes OpenShift (Red Hat OpenShift Service in AWS / ROSA):** Verbindet Red Hat OpenShift (bekannte APIs, Tools und Entwickler-Workflows) mit den Cloud-Diensten (Compute, Datenbanken, Analysen, KI/ML, Netzwerk, Sicherheit). Bietet stündliche oder jährliche nutzungsabhängige Abrechnung, ein Verfügbarkeits-SLA von `99,95 %` sowie gemeinsamen Support und Lebenszyklus-Unterstützung.

---

## 3. Überblick der Container-Optionen nach Verantwortungsgrad

| Dienst / Option | Schwerpunkt | Typischer Einsatzfall |
| :--- | :--- | :--- |
| **ECR** | Container-Image-Registry | Sichere Speicherung, Versionierung & Bereitstellung von Docker-Images |
| **ECS** | Verwaltete Container-Orchestrierung | Betrieb und Skalierung von Docker-Containern mit tiefer Cloud-Integration |
| **EKS** | Verwaltetes Kubernetes | Standardkonformer Kubernetes-Betrieb über mehrere Availability Zones |
| **Fargate** | Serverless Compute für Container | Container ausführen ohne Verwaltung von Clustern oder Host-VMs |
| **App Runner** | Verwaltete Container-Webapps/APIs | Schneller Betrieb containerisierter Webdienste direkt aus Code oder Image |
| **App2Container** | Legacy-Containerisierung (`.NET` / `Java`) | Überführung bestehender Anwendungen in Container samt Deployment-Artefakten |
| **ROSA** | Verwaltetes Red Hat OpenShift | Teams mit bestehendem OpenShift-Workflow und gemeinsamem Support |

## 4. IHK-Prüfungslogik & Stolperfallen

> [!WARNING] **IHK-Prüfungsstolperfallen**
> * **Stolperfalle 1 (Container-Orchestrierung vs. Image-Registry):** Eine *Registry (ECR)* speichert und verwaltet Container-Images – sie führt Container nicht selbst als laufende Workloads aus. Dafür sind Orchestrierungs- bzw. Laufzeitdienste (*ECS*, *EKS*, *Fargate*, *App Runner*) zuständig.
> * **Stolperfalle 2 (Serverless für Container vs. klassische VM):** *Fargate* nimmt die Verwaltung von Servern und Clustern für Container ab; bei einer rein serverbasierten Ausführung (z. B. *EC2-Starttyp*) verantwortet das Team Cluster-Kapazität, Patching und Skalierung der Host-Instanzen selbst.
> * **Stolperfalle 3 (Migration vs. Neuentwicklung):** Bestehende `.NET`- oder `Java`-Anwendungen müssen nicht zwingend komplett neu geschrieben werden, wenn Werkzeuge wie *App2Container* den Anwendungszustand analysieren und in Container-Images sowie Deployment-Konfigurationen überführen können.

---

> [!TIP] **Prüfungstipp für AP01 & AP02**
> Achte bei Aufgaben zu Containern auf drei Schlüsselwörter:
> * **„Image speichern / bereitstellen“** $\rightarrow$ Container-Registry (*ECR*)
> * **„Kubernetes / OpenShift / bestehender Standard“** $\rightarrow$ *EKS* bzw. *ROSA*
> * **„keine Server/Cluster verwalten“** $\rightarrow$ *Fargate* bzw. *App Runner*

---

<details>
<summary><b>Lernkontrolle: Drei Prüfungsfragen zu Container & Orchestrierung</b></summary>

* **Frage 1 (FISI & FIAE / AP02):** Welcher Vorteil entsteht, wenn Container über eine serverlose Compute-Engine (*Fargate*) statt über selbst verwaltete Host-Instanzen betrieben werden?
  * *Antwort:* Es müssen keine Server oder Cluster bereitgestellt, gepatcht, skaliert oder nach Auslastung optimiert werden; es werden lediglich Container-Ressourcen (CPU/Speicher), Netzwerk und Berechtigungen festgelegt.
* **Frage 2 (FISI / AP02):** Wie stellt *Amazon EKS* die Ausfallsicherheit der Kubernetes-Steuerungsebene sicher?
  * *Antwort:* *EKS* führt die Kubernetes-Verwaltungsinfrastruktur über mehrere Availability Zones hinweg aus, um einen einzelnen Ausfallpunkt (*Single Point of Failure*) zu vermeiden.
* **Frage 3 (FIAE / AP02):** Welches Werkzeug unterstützt bei der Überführung bestehender `.NET`- oder `Java`-Anwendungen in Container inklusive Deployment-Vorlagen?
  * *Antwort:* *AWS App2Container* analysiert die Anwendung und ihre Abhängigkeiten, erzeugt Container-Images sowie Netzwerk-/Task-/Pod-Definitionen und erstellt Deployment- bzw. CI/CD-Artefakte.

</details>

---

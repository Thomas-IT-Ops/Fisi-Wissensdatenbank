
**Tags:** `#[CloudComputing]` `#[Integration]` `#[Messaging]` `#[EventDriven]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Diese Lektion behandelt den Bereich **Anwendungsintegration (Application Integration)** im Stil unserer IHK-Prüfungsvorbereitung (AP1/AP2 für FIAE und FISI). Im Mittelpunkt stehen lose Kopplung, asynchrones Messaging mit Warteschlangen und Publish/Subscribe, ereignisgesteuerte Architekturen (Event-Driven), Workflow-Orchestrierung, klassische Message Broker, SaaS-Datenintegration sowie verwaltete Workflow-Dienste.

---

## 1. Lose Kopplung, Warteschlangen & Publish/Subscribe

### Warum lose Kopplung in verteilten Systemen entscheidend ist
* **Entkopplung statt direkter Abhängigkeiten:** Statt dass Dienste synchron und direkt voneinander abhängen, kommunizieren Komponenten über Nachrichten oder Ereignisse. Fällt ein Empfänger kurzzeitig aus oder verarbeitet langsamer, gehen Anfragen nicht verloren und andere Systemteile werden nicht blockiert.
* **Lastspitzen glätten:** Stark schwankende Anfragezahlen lassen sich puffern und schrittweise verarbeiten, ohne dass nachgelagerte Dienste überlastet werden.

### Zentrale Integrationsdienste im Überblick
* **Amazon SQS (Simple Queue Service):** Verwalteter Warteschlangendienst zum Entkoppeln und Skalieren von Microservices, verteilten Systemen und Serverless-Anwendungen. Ermöglicht das Senden, Speichern und Empfangen von Nachrichten beliebiger Größe über Anwendungen hinweg, ohne dass andere Dienste verfügbar sein müssen oder Nachrichten verloren gehen.
  * *Standard-Warteschlangen:* Hoher Durchsatz und Best-Effort-Reihenfolge.
  * *FIFO-Warteschlangen:* Strikte Reihenfolge (*First-In, First-Out*) und einmalige Verarbeitung (*Exactly-Once-Processing* im Rahmen der FIFO-Garantien).
* **Amazon SNS (Simple Notification Service):** Verwalteter Publish/Subscribe-Dienst (Pub/Sub) zum Verteilen von Nachrichten an viele Abonnenten oder Endpunkte gleichzeitig (z. B. Anwendungsdienste, Warteschlangen, Funktionen, E-Mail/SMS/Push-Benachrichtigungen je nach Konfiguration).

<details>
<summary><b>Praxisfall & Übung: Bestellungseingang entkoppeln (SQS + SNS)</b></summary>

* **Ausgangslage:** Nach dem Checkout in einem Online-Shop müssen Zahlungsprüfung, Lagerbuchung, Versandvorbereitung und Kundenbenachrichtigung angestoßen werden.
* **Lösungsansatz:**
  * Ein *Pub/Sub-Dienst (SNS)* veröffentlicht das Ereignis „Bestellung eingegangen“ an verschiedene Abonnenten.
  * *Warteschlangen (SQS)* puffern die Arbeitspakete für einzelne Worker-Dienste (z. B. Rechnungserstellung oder Versand), sodass Lastspitzen abgefedert werden und einzelne Worker unabhängig skalieren können.

</details>

---

## 2. Ereignisgesteuerte Architekturen, Workflows & Broker

### Ereignisgesteuerte Integration & Workflow-Steuerung
* **Amazon EventBridge:** Serverloser Ereignisbus (*Event Bus*), der Ereignisse aus eigenen Anwendungen, anderen Cloud-Diensten und unterstützten SaaS-Anwendungen aufnimmt und anhand von Regeln an passende Ziele (z. B. Funktionen, Warteschlangen, Workflows, Streams) weiterleitet. Ideal für ereignisgesteuerte Architekturen (*Event-Driven Architectures*).
* **AWS Step Functions:** Verwalteter Dienst zur visuellen und zustandsbehafteten Orchestrierung verteilter Anwendungen und Microservices als Workflows (*State Machines*). Koordiniert Abläufe, Wiederholungen (*Retries*), Fehlerpfade, parallele Schritte und Wartezeiten über mehrere Dienste hinweg, ohne dass diese Logik im Einzelcode verstreut werden muss.

### Message Broker, SaaS-Flows & Managed Workflows
* **Amazon MQ:** Verwalteter Message-Broker-Dienst für etablierte Branchenprotokolle und -standards (wie *Apache ActiveMQ* und *RabbitMQ*). Erleichtert die Migration bestehender Anwendungen, die bereits Standard-Messaging-Protokolle nutzen, in die Cloud, ohne den Messaging-Code komplett neu zu schreiben.
* **Amazon AppFlow:** Verwalteter Integrationsdienst zum sicheren Übertragen, Transformieren und Synchronisieren von Daten zwischen SaaS-Anwendungen (z. B. CRM-, Support- oder Kollaborationsplattformen) und Cloud-Speicher bzw. -Analysediensten – bidirektional und weitgehend ohne eigenen Code.
* **Amazon MWAA (Managed Workflows for Apache Airflow):** Verwalteter Dienst für *Apache Airflow* zur Erstellung, Planung und Überwachung komplexer Daten- und Aufgaben-Workflows (*DAGs*) in einer skalierbaren Umgebung ohne eigenen Betrieb der Airflow-Steuerungsebene.

---

## 3. Vergleichsübersicht der Integrationsdienste

| Dienst | Kernprinzip | Typischer Einsatzfall |
| :--- | :--- | :--- |
| **Amazon SQS** | Nachrichtenwarteschlange (Standard / FIFO) | Entkopplung, Pufferung & Lastausgleich zwischen Diensten |
| **Amazon SNS** | Publish / Subscribe (1-zu-viele-Verteilung) | Fan-out von Nachrichten an mehrere Empfänger/Dienste |
| **Amazon EventBridge** | Regelbasierter Ereignisbus (Event-Driven) | Verteilte Reaktionsketten auf System-, App- oder SaaS-Ereignisse |
| **AWS Step Functions** | Workflow-Orchestrierung (Zustandsautomaten) | Mehrstufige Geschäftsprozesse, Fehlerbehandlung & Koordination |
| **Amazon MQ** | Verwalteter Message Broker (ActiveMQ / RabbitMQ) | Übernahme bestehender Standard-Messaging-Protokolle |
| **Amazon AppFlow** | SaaS-zu-Cloud-Datenintegration | Regelmäßiger oder ereignisgesteuerter Datenaustausch mit SaaS-Tools |
| **Amazon MWAA** | Verwaltetes Apache Airflow | Orchestrierung von Daten-, ETL- und Batch-Pipelines |
---

## 4. IHK-Prüfungslogik & Stolperfallen

> [!WARNING] **IHK-Prüfungsstolperfallen**
> * **Stolperfalle 1 (SQS vs. SNS verwechseln):** **SQS** speichert Nachrichten in einer Warteschlange, bis ein Consumer sie abholt und verarbeitet (Punkt-zu-Punkt / Pufferung). **SNS** verteilt Nachrichten nach dem Publish/Subscribe-Prinzip an abonnierte Ziele (*Fan-out*). In der Praxis werden beide oft kombiniert (SNS stößt mehrere SQS-Warteschlangen an).
> * **Stolperfalle 2 (EventBridge vs. Step Functions):** **EventBridge** leitet einzelne Ereignisse anhand von Filterregeln an Ziele weiter (ereignisgesteuerte Kopplung). **Step Functions** orchestrieren konkrete, mehrstufige Ablaufketten mit Zuständen, Verzweigungen, Schleifen und Fehlerbehandlungen.
> * **Stolperfalle 3 (Neuentwicklung erzwingen statt Amazon MQ nutzen):** Wenn eine Bestandsanwendung bereits fest auf Standard-Broker-Protokolle wie *ActiveMQ* oder *RabbitMQ* ausgelegt ist, bietet ein verwalteter Message Broker (*Amazon MQ*) oft einen direkteren Migrationspfad als ein sofortiger Umbau auf ein anderes Messaging-Modell.

---

> [!TIP] **Prüfungstipp für AP01 & AP02**
> Unterscheide bei Integrationsaufgaben sauber nach dem Muster:
> * **Puffern & entkoppeln** $\rightarrow$ Warteschlange (*SQS*)
> * **An viele Empfänger verteilen** $\rightarrow$ Pub/Sub (*SNS*)
> * **Auf Ereignisse regelbasiert reagieren** $\rightarrow$ Event Bus (*EventBridge*)
> * **Ablauf mit Schritten & Fehlerpfaden steuern** $\rightarrow$ Workflow-Orchestrierung (*Step Functions*)

---

<details>
<summary><b>Lernkontrolle: Drei Prüfungsfragen zu Anwendungsintegration & Messaging</b></summary>

* **Frage 1 (FIAE & FISI / AP02):** Welches Problem löst der Einsatz einer Nachrichtenwarteschlange (*SQS*) zwischen einem Web-Frontend und einem nachgelagerten Verarbeitungsdienst?
  * *Antwort:* Er entkoppelt beide Dienste zeitlich und technisch: Aufträge gehen nicht verloren, wenn der Verarbeitungsdienst ausgelastet oder kurzzeitig nicht erreichbar ist, und Lastspitzen lassen sich geordnet abbauen.
* **Frage 2 (FIAE / AP02):** Wann sind *Step Functions* einer einfachen Ereignisweiterleitung über *EventBridge* vorzuziehen?
  * *Antwort:* Wenn ein fachlicher oder technischer Ablauf aus mehreren koordinierten Schritten mit Zustand, Verzweigungen, Wiederholungen (*Retries*) und definierter Fehlerbehandlung besteht.
* **Frage 3 (FISI & FIAE / AP02):** Wofür eignet sich *Amazon AppFlow* im Unternehmensalltag?
  * *Antwort:* Zum sicheren Übertragen, Filtern/Transformieren und Synchronisieren von Daten zwischen SaaS-Anwendungen und Cloud-Speicher- oder Analysediensten ohne aufwendige Eigenentwicklung.

</details>

---

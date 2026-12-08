
**Tags:** `#[CloudComputing]` `#[Monitoring]` `#[Governance]` `#[FinOps]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Diese Lektion behandelt die Bereiche **Verwaltung und Governance** sowie **Kostenmanagement und Finanzen** im Stil unserer IHK-Prüfungsvorbereitung (AP1/AP2 für FIAE und FISI). Im Mittelpunkt stehen Monitoring, Audit-Protokollierung, Konfigurationsprüfung, Infrastructure as Code (IaC), Systemverwaltung, Multi-Account-Governance sowie Kostenanalyse, Budgets, Preisempfehlungen und Finanzplanung.

---

## 1. Monitoring, Audit, Konfiguration & Infrastructure as Code

### Überwachung, Protokollierung & Konfigurations-Compliance
* **Metriken, Alarme & Logs (CloudWatch):** Überwacht Ressourcen und Anwendungen in Echtzeit mithilfe von Metriken, Alarmauslösungen, Protokollen (Logs) und Ereignissen, um Auslastung, Verfügbarkeit und Systemzustand nachvollziehbar zu machen.
* **API- & Aktivitätsprotokollierung (CloudTrail):** Zeichnet Kontoaktivitäten und API-Aufrufe nachvollziehbar auf und unterstützt damit Sicherheitsanalysen, Revisionssicherheit (Audits) und Compliance-Nachweise.
* **Ressourcenkonfiguration & Compliance (Config):** Bewertet, prüft und protokolliert Konfigurationen von Ressourcen sowie deren Änderungen über die Zeit gegen definierte Regeln oder gewünschte Soll-Zustände.
* **Zentrale Systemverwaltung (Systems Manager):** Bietet einen einheitlichen Überblick über Infrastruktur und Anwendungen sowie Funktionen für Betrieb, Wartung, Patch-Management, Inventarisierung und sichere Befehlsausführung auf verwalteten Knoten.

### Automatisierte Bereitstellung (Infrastructure as Code)
* **Deklarative Infrastruktur (CloudFormation):** Ermöglicht das Modellieren, Bereitstellen und Aktualisieren von Cloud- und Drittanbieter-Ressourcen über strukturierte Vorlagen (*Templates*) als Code (*Infrastructure as Code*). Umgebungen lassen sich wiederholbar, versioniert und konsistent über Entwicklungs-, Test- und Produktionsstufen hinweg aufbauen.

<details>
<summary><b>Praxisfall & Übung: Wer hat wann welche Änderung durchgeführt und wie sieht die Auslastung aus?</b></summary>

* **Ausgangslage:** Ein Systemadministrator möchte nachvollziehen, ob ein Server dauerhaft hoch ausgelastet ist, wer eine sicherheitsrelevante Änderung per API vorgenommen hat und ob eine Ressource noch den konfigurierten Soll-Regeln entspricht.
* **Zuordnung:**
  * **Auslastungsmetriken & Schwellenwert-Alarme:** Monitoring-Dienst (*CloudWatch*).
  * **Wer hat welchen API-Aufruf wann getätigt:** Aktivitäts- und API-Protokollierung (*CloudTrail*).
  * **Konfigurationshistorie & Regelprüfung:** Konfigurations- und Compliance-Prüfung (*Config*).

</details>

---

## 2. Multi-Account-Governance & Kostenmanagement (FinOps)

### Kontenstruktur & Governance über mehrere Konten
* **Verwaltung mehrerer Konten (Organizations):** Gruppiert Konten zentral in einer hierarchischen Struktur mit Organisationseinheiten und ermöglicht zentrale Richtlinien (z. B. Service Control Policies zur Begrenzung erlaubter Aktionen oder Dienste) sowie konsolidierte Abrechnung.
* **Landing Zone & Governance-Grundlage (Control Tower):** Richtet eine auf Best Practices basierende Multi-Account-Umgebung (*Landing Zone*) automatisiert ein, verwaltet Leitplanken (*Guardrails*) für Sicherheit, Betrieb und Compliance und überwacht deren Einhaltung kontinuierlich.
* **Verwaltung von Kontingenten (Service Quotas):** Zeigt standardmäßige Dienst- und Ressourcenkontingente an, überwacht deren Auslastung und erlaubt das Beantragen von Kontingenterhöhungen.

### Kostenanalyse, Budgets, Preismodelle & Lizenzierung
* **Kostenanalyse & Visualisierung (Cost Explorer):** Hilft beim Visualisieren, Filtern und Analysieren von Ausgaben- und Nutzungsdaten über Zeiträume, Dienste, Konten oder Tags hinweg, um Kostentreiber zu erkennen.
* **Kosten- & Nutzungsbudgets (Budgets):** Legt benutzerdefinierte Budgets für Kosten, Nutzung, Reservierungen oder Savings Plans fest und benachrichtigt bei Erreichen oder Überschreiten definierter Schwellenwerte.
* **Nutzungsbasierte Preisempfehlungen (Cost Optimization Hub & Trusted Advisor):** *Cost Optimization Hub* bündelt und priorisiert Einsparpotenziale (z. B. ungenutzte Ressourcen, Rightsizing, Zusagen); *Trusted Advisor* prüft Umgebungen anhand von Best-Practice-Checks u. a. in den Bereichen Kostenoptimierung, Leistung, Sicherheit, Fehlertoleranz und Servicegrenzen.
* **Langfristige Preisnachlässe (Savings Plans):** Bieten deutliche Preisnachlässe gegenüber On-Demand-Preisen im Austausch für die Verpflichtung zu einem konstanten stündlichen Nutzungsbetrag (z. B. über 1 oder 3 Jahre) – flexibel über Compute- oder ausgewählte Dienstnutzung hinweg.
* **Lizenzverwaltung & TCO-/Migrationskalkulation (License Manager & Pricing Calculator):** *License Manager* hilft bei der Verwaltung, Nachverfolgung und Einhaltung von Softwarelizenzen (inkl. BYOL); der *Pricing Calculator* unterstützt die Schätzung voraussichtlicher monatlicher/jährlicher Kosten für geplante Architekturen.

---

## 3. Vergleichsübersicht der Management- & FinOps-Dienste

| Dienst / Bereich | Hauptaufgabe | Typischer Einsatzfall |
| :--- | :--- | :--- |
| **CloudWatch** | Metriken, Alarme, Logs & Systemüberwachung | Betriebsüberwachung, Schwellenwert-Alarme & Log-Analyse |
| **CloudTrail** | API- & Kontoaktivitätsprotokollierung | Audit-Nachweise, Sicherheitsforensik & Nachvollziehbarkeit |
| **Config** | Konfigurationsverlauf & Regelkonformität | Drift-Erkennung, Änderungsnachweis & Compliance-Checks |
| **CloudFormation** | Infrastructure as Code (Vorlagen) | Reproduzierbarer Auf- und Abbau kompletter Umgebungen |
| **Systems Manager** | Zentrale Betriebs- & Patch-Verwaltung | Patching, Inventar, Konfiguration & Wartung von Knoten |
| **Organizations & Control Tower** | Multi-Account-Struktur, Leitplanken & Abrechnung | Zentrale Governance über viele Konten & Teams |
| **Cost Explorer, Budgets & Pricing Calculator** | Kostenanalyse, Budgets & Kostenschätzung | Transparenz, Budgetwarnungen & Kalkulation vorab |
| **Savings Plans & License Manager** | Preisnachlässe & Lizenz-Governance | Kostenreduktion bei Grundlast & Einhaltung von Lizenzen |
---

## 4. IHK-Prüfungslogik & Stolperfallen

> [!WARNING] **IHK-Prüfungsstolperfallen**
> * **Stolperfalle 1 (CloudWatch vs. CloudTrail):** **CloudWatch** überwacht Leistungsmetriken, Logs und Zustände von Ressourcen/Anwendungen; **CloudTrail** protokolliert API-Aufrufe und Benutzer-/Dienstaktionen im Konto für Audits und Sicherheitsanalysen.
> * **Stolperfalle 2 (Reproduzierbarkeit durch manuelles Klicken):** Manuelle Änderungen über eine Weboberfläche sind fehleranfällig und schwer reproduzierbar. Für wiederholbare Umgebungen und saubere Versionierung ist **Infrastructure as Code (CloudFormation)** der fachlich saubere Standard.
> * **Stolperfalle 3 (Budget-Alarm mit automatischer Abschaltung verwechseln):** Ein **Budget** informiert bzw. löst definierte Aktionen/Benachrichtigungen aus, wenn Schwellenwerte erreicht werden – es ersetzt aber keine saubere Architektur- und Kontingentplanung (*Service Quotas*) sowie das gezielte Abschalten nicht benötigter Testressourcen.

---

> [!TIP] **Prüfungstipp für AP01 & AP02**
> In IHK-Aufgaben zu Betrieb und Wirtschaftlichkeit greifen **Governance**, **Automatisierung** und **Kostenkontrolle** ineinander:
> * Saubere Trennung von Konten/Umgebungen (*Organizations / Control Tower*)
> * Nachvollziehbare Änderungen und Konfigurationen (*CloudTrail / Config / CloudFormation*)
> * Laufende Kostenkontrolle durch Budgets, passende Preismodelle (*On-Demand*, *Savings Plans*, *Spot*) und Abschaltung ungenutzter Ressourcen

---

<details>
<summary><b>Lernkontrolle: Drei Prüfungsfragen zu Management, Governance & Finanzen</b></summary>

* **Frage 1 (FISI & FIAE / AP02):** Wofür nutzt man *CloudTrail* und *Config* im Rahmen von Sicherheit und Compliance?
  * *Antwort:* *CloudTrail* protokolliert API-Aufrufe und Kontoaktivitäten (wer hat wann welche Aktion ausgeführt), während *Config* Konfigurationszustände und -änderungen von Ressourcen erfasst und gegen definierte Regeln prüft.
* **Frage 2 (FIAE & FISI / AP02):** Welchen Vorteil bietet *Infrastructure as Code* (z. B. *CloudFormation*) gegenüber einer manuellen Einrichtung von Ressourcen?
  * *Antwort:* Infrastruktur wird als deklarativer Code versioniert, überprüfbar und automatisiert ausgerollt – dadurch lassen sich Umgebungen konsistent und reproduzierbar erstellen, ändern und wieder abbauen.
* **Frage 3 (FISI & AP01/AP02):** Wie lassen sich laufende Cloud-Kosten in der Praxis wirksam steuern und überwachen?
  * *Antwort:* Durch Kombination aus passendem Preismodell (z. B. *On-Demand* für variable Lasten, *Savings Plans* für planbare Grundlast), Abschaltung ungenutzter Ressourcen, *Cost Explorer* zur Analyse, *Budgets* mit Schwellenwertwarnungen sowie *Service Quotas* und *Trusted Advisor*/*Cost Optimization Hub*.

</details>

---

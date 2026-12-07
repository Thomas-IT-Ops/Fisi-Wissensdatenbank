
**Tags:** `#[CloudComputing]` `#[Infrastruktur]` `#[SharedResponsibility]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

### 🗺️ Navigation & Zusammenfassung
* **Vorheriges Thema:** [[02_Netzwerkkonzepte_nach_Anwendungsgebiet]]
* **Nächstes Thema:** [[02_Netzwerk_und_Content-Delivery]]
* **Verwandte Bausteine:** [[02_Cloud_Computing_Modelle_und_Betriebswirtschaft]], [[02_Sicherheitskonzepte_und_Datenschutz]]

---

### 🎓 IHK-Prüfungsrelevanz: AP01 & AP02

> [!IMPORTANT] **🟢 IHK Prüfungsrelevanz: AP01 (Teil 1 der gestreckten Abschlussprüfung)**
> **Relevanz:** Hoch (Grundlagen, Betriebsarten & Kostenstruktur)
> **Fokus:** In der AP01 werden grundlegende Cloud-Begriffe, Bereitstellungsmodelle (Cloud, On-Premises/Private Cloud, Hybrid), Skalierbarkeit vs. Elastizität sowie der Wechsel von Fixkosten (CAPEX) zu variablen Kosten (OPEX) abgeprüft.

> [!INFO] **🔵 IHK Prüfungsrelevanz: AP02 (Teil 2 der gestreckten Abschlussprüfung)**
> **Relevanz:** Kernkompetenz in Systemintegration & Architekturkonzeption
> **Fokus:** Du musst Infrastruktur-Ebenen (Regionen, Availability Zones, Edge), das Modell der geteilten Verantwortung (Shared Responsibility), Compliance-Anforderungen sowie Zugriffsmöglichkeiten (Konsole, CLI, SDK) präzise abgrenzen und anwendungsbezogen bewerten können.

---

### 📖 Einfache Erklärung & Praxisbeispiele

#### 💡 Das Konzept einfach erklärt
Stell dir vor, du betreibst eine IT-Infrastruktur nicht mehr im eigenen Keller, sondern nutzt bedarfsgerecht bereitgestellte Ressourcen über das Internet:
* **Cloud Computing:** Bereitstellung von Rechenleistung, Datenbanken, Speicher, Anwendungen und weiteren IT-Ressourcen auf Abruf über das Internet mit nutzungsabhängiger Abrechnung (*Pay-as-you-go*).
* **Bereitstellungsmodelle:**
  * **Cloud:** Anwendungen und Ressourcen laufen vollständig in der Cloud.
  * **Private Cloud (vor Ort):** Lokale Bereitstellung von Ressourcen mit Virtualisierungs- und Management-Tools, typischerweise auf eigener Infrastruktur ohne viele Cloud-Vorteile wie elastische externe Skalierung.
  * **Hybrid:** Verbindung von Cloud-Ressourcen mit bestehender lokaler (On-Premises-)Infrastruktur, um Kapazitäten zu erweitern oder Systeme zu integrieren.
* **Sechs zentrale Cloud-Vorteile:**
  1. *Fixkosten gegen variable Kosten tauschen:* Zahlung nur für tatsächlich verbrauchte Ressourcen statt hoher Vorabinvestitionen.
  2. *Skaleneffekte (Economies of Scale):* Große Anbieter bündeln die Nutzung vieler Kunden und erzielen dadurch niedrigere Stückkosten.
  3. *Kein Kapazitätsraten mehr:* Ressourcen lassen sich bedarfsgerecht hoch- oder herunterskalieren, statt vorab zu erraten.
  4. *Höhere Geschwindigkeit und Agilität:* Neue IT-Ressourcen stehen in Minuten statt Wochen bereit.
  5. *Kein eigener Rechenzentrumsbetrieb:* Fokus auf eigene Anwendungen und Kunden statt auf Rack-, Strom- und Hardwarewartung.
  6. *Weltweite Bereitstellung in Minuten:* Anwendungen lassen sich in mehreren Regionen weltweit mit geringer Latenz bereitstellen.
* **Skalierbarkeit vs. Elastizität:** *Skalierbarkeit* beschreibt die Fähigkeit, mit wachsender Last zu wachsen (vertikal durch größere Instanzen oder horizontal durch zusätzliche Instanzen). *Elastizität* bezeichnet das *automatische* Anpassen der Ressourcenkapazität an den aktuellen Bedarf.
* **Weltweite Infrastruktur:** Eine *Region* ist ein geografischer Standort mit mehreren *Availability Zones (AZs)*. Eine AZ besteht aus mindestens einem eigenständigen Rechenzentrum mit redundanter Strom-, Netzwerk- und Konnektivitätsversorgung in getrennten Einrichtungen, um hohe Verfügbarkeit und Fehlertoleranz zu ermöglichen.
* **Shared Responsibility (Geteilte Verantwortung):** Der Anbieter verantwortet die *Sicherheit der Cloud* (physische Infrastruktur, Rechenzentren, Netzwerk und zugrundeliegende Systeme), während der Kunde für die *Sicherheit in der Cloud* zuständig ist (eigene Daten, Zugriffsrechte, Konfigurationen, Betriebssysteme/Anwendungen je nach Servicemodell).
* **Zugriff auf Dienste:** Über die *Managementkonsole* (Weboberfläche/App), das *Command Line Interface (CLI)* (inkl. browserbasierter Shell mit vorab authentifizierten Konsolenanmeldedaten) oder *Software Development Kits (SDKs)* für Programmiersprachen.

#### 💻 Praxisbeispiel & Technische Umsetzung
Ein Unternehmen plant eine Web- und Datenanwendung mit schwankendem Traffic über den Tag und möchte ein eigenes Rechenzentrum vermeiden:
* **Ausfallsicherheit in der Region:** Die Anwendung wird auf mindestens zwei *Availability Zones* derselben *Region* verteilt. Fällt ein Rechenzentrum (eine AZ) aus, übernehmen die Instanzen in der zweiten AZ innerhalb derselben Region mit sehr geringer Latenz.
* **Kosten- und Laststeuerung:** Statt Server dauerhaft für Spitzenlasten vorzuhalten, skaliert die Umgebung bei Lastspitzen automatisch hoch und bei geringer Last wieder herunter – abgerechnet wird nur die tatsächliche Nutzung (`Pay-as-you-go`).
* **Automatisierung & Entwicklung:** Administratoren nutzen das *CLI* für wiederkehrende Skripte und die *Managementkonsole* für schnelle Sichtprüfungen, während Entwickler *SDKs* einsetzen, um Cloud-Dienste direkt aus dem Anwendungscode anzusprechen.

<details>
<summary>🔍 Praxis-Check: Warum reicht eine einzelne Availability Zone für produktive Hochverfügbarkeit nicht aus?</summary>

Eine einzelne Availability Zone stellt zwar ein eigenständiges Rechenzentrum bzw. eine Gruppe mit redundanter Strom- und Netzversorgung dar, bleibt aber ein lokaler Risikobereich. Erst durch die Verteilung über **mehrere Availability Zones** innerhalb einer Region wird eine Anwendung fehlertolerant gegenüber dem Ausfall einer gesamten Zone – bei gleichzeitig niedriger Latenz zwischen den Zonen.

</details>

---

### 📊 Visualisierung & Logik (Mermaid)
```mermaid
graph TD
    A["Cloud-Grundlagen"] --> B["Bereitstellungsmodelle"]
    A --> C["Globale Infrastruktur"]
    A --> D["Sicherheit & Compliance"]
    A --> E["Zugriffsmöglichkeiten"]

    B --> B1["Cloud"]
    B --> B2["Private Cloud vor Ort"]
    B --> B3["Hybrid"]

    C --> C1["Region"]
    C1 --> C2["Mehrere Availability Zones"]

    D --> D1["Sicherheit der Cloud: Anbieter"]
    D --> D2["Sicherheit in der Cloud: Kunde"]

    E --> E1["Managementkonsole"]
    E --> E2["CLI & Browser-Shell"]
    E --> E3["SDKs"]
´´´

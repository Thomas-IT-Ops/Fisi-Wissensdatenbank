
**Tags:** `#[CloudComputing]` `#[IT-Sicherheit]` `#[IAM]` `#[Compliance]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

### 🗺️ Navigation & Zusammenfassung
* **Vorheriges Thema:** [[01_Cloud_Grundlagen_und_Infrastruktur]]
* **Nächstes Thema:** [[03_Netzwerk_und_Content-Delivery]]
* **Verwandte Bausteine:** [[02_Sicherheitskonzepte_und_Datenschutz]], [[02_Verfügbarkeit_und_Wartung]]

---

### 🎓 IHK-Prüfungsrelevanz: AP01 & AP02

> [!IMPORTANT] **🟢 IHK Prüfungsrelevanz: AP01 (Teil 1 der gestreckten Abschlussprüfung)**
> **Relevanz:** Basiswissen für Informationssicherheit und Zugriffssteuerung
> **Fokus:** In der AP1 musst du grundlegende Sicherheitsziele (Vertraulichkeit, Integrität, Verfügbarkeit), den Grundsatz der minimalen Rechtevergabe (*Least Privilege*) sowie das Modell der geteilten Verantwortung (*Shared Responsibility*) korrekt einordnen können.

> [!INFO] **🔵 IHK Prüfungsrelevanz: AP02 (Teil 2 der gestreckten Abschlussprüfung)**
> **Relevanz:** Kernkompetenz in Sicherheitsarchitektur, IAM & Compliance
> **Fokus:** Du musst Identitäts- und Zugriffsverwaltung (IAM, SSO / IAM Identity Center, feingranulare Autorisierung), Verschlüsselung und Schlüsselverwaltung (KMS, CloudHSM, ACM, Secrets Manager), Bedrohungserkennung und -untersuchung (GuardDuty, Inspector, Detective, Macie, Security Hub CSPM, Security Lake) sowie Netzwerk-/Webschutz (Network Firewall, Firewall Manager, WAF, Shield) anwendungsbezogen abgrenzen und Compliance-Nachweise (SOC, ISO, PCI DSS, Audit Manager, Artifact) bewerten können.

---

### 📖 Einfache Erklärung & Praxisbeispiele

#### 💡 Das Konzept einfach erklärt
Stell dir ein modernes Hochsicherheits-Unternehmen mit vielen Abteilungen, Partnern und Anwendungen vor: Niemand bekommt pauschal den Generalschlüssel für alles, jeder Zutritt wird protokolliert, Schlüssel und Geheimnisse liegen in Tresoren, und Kameras sowie Alarmanlagen melden Auffälligkeiten sofort.

* **Shared Responsibility & Compliance:** Sicherheit und Compliance sind in der Cloud geteilte Aufgaben. Der Anbieter verantwortet die **Sicherheit der Cloud** (physische Infrastruktur, Rechenzentren, Netzwerk und zugrundeliegende Systeme) sowie bestimmte Compliance-Grundlagen der Infrastruktur. Der Kunde verantwortet die **Sicherheit in der Cloud** (eigene Daten, Verschlüsselung, Identitäten und Berechtigungen, Netzwerk- und Anwendungskonfiguration) sowie die Einhaltung der eigenen regulatorischen Anforderungen.
* **Identität, Authentifizierung & Autorisierung:**
  * **IAM:** Steuert zentral, welche Benutzer, Gruppen, Rollen oder Dienste unter welchen Bedingungen auf welche Ressourcen zugreifen dürfen. Über Rollen lassen sich temporäre Anmeldedaten ohne dauerhaft geteilte Zugangsdaten vergeben.
  * **IAM Identity Center:** Zentralisiert Single Sign-On (SSO) und Zugriffsrechte über mehrere Konten und Geschäftsanwendungen (z. B. über SAML 2.0).
  * **Cognito:** Ergänzt Benutzerregistrierung, Anmeldung, Zugriffskontrolle und Synchronisierung für Web- und Mobile-Apps.
  * **Verified Permissions:** Externalisiert und zentralisiert feingranulare Anwendungsautorisierung auf Basis von Richtlinien (z. B. mit der Richtliniensprache Cedar) inklusive Prüfprotokoll.
  * **Directory Service & RAM:** *AWS Managed Microsoft AD* bindet verzeichnissensitive Workloads an Active Directory an; *RAM* teilt unterstützte Ressourcen (wie Subnetze, Transit Gateways oder Lizenzkonfigurationen) sicher über Konten oder Organisationseinheiten hinweg.
* **Kryptografie & Geheimnisschutz:**
  * **KMS:** Erstellt, verwaltet und kontrolliert kryptografische Schlüssel (HSM-geschützt, FIPS 140-2 validiert) mit Protokollierung von Schlüsselnutzungen.
  * **CloudHSM:** Stellt dedizierte, cloudbasierte Hardware-Sicherheitsmodule (HSM, FIPS 140-3 Level 3) bereit, bei denen der Kunde eigene Schlüssel eigenständig verwaltet.
  * **Certificate Manager (ACM):** Stellt TLS/SSL-Zertifikate bereit, verwaltet sie und übernimmt die automatische Verlängerung (ergänzbar durch eine private Zertifizierungsstelle).
  * **Secrets Manager:** Speichert, ruft ab und rotiert Geheimnisse (z. B. Datenbankzugangsdaten, API-Schlüssel, Token) über ihren gesamten Lebenszyklus, damit keine Klartext-Geheimnisse im Code landen.
* **Erkennung, Untersuchung & Datensicherheit:**
  * **GuardDuty:** Kontinuierliche Bedrohungserkennung über Anomalien und Threat-Intelligence-Feeds für Konten, Workloads, Container und Objektspeicher.
  * **Detective:** Analysiert Protokolle und Ereignisse (z. B. VPC Flow Logs, API-Verlauf, Bedrohungsfunde) mithilfe von ML, Statistik und Graphentheorie, um Ursachen und Zusammenhänge visuell zu untersuchen.
  * **Inspector:** Automatisiertes Schwachstellenmanagement für laufende virtuelle Maschinen und Container-Images mit kontextbezogener Risikopriorisierung.
  * **Macie:** Erkennt sensible Daten (wie PII, PHI oder Finanzdaten) und Sicherheits-/Zugriffsrisiken in Objektspeichern.
  * **Security Hub CSPM:** Bündelt Sicherheitsergebnisse aus verschiedenen Diensten und Partnertools in einem standardisierten Format und prüft kontinuierlich gegen Sicherheits-Best-Practices.
  * **Security Lake:** Zentralisiert Sicherheitsdaten aus Cloud-, SaaS-, lokalen und Drittanbieterquellen in einem eigenen Data Lake im einheitlichen OCSF-Schema und Parquet-Format.
* **Netzwerk-, Web- & DDoS-Schutz:**
  * **Network Firewall & Firewall Manager:** *Network Firewall* schützt virtuelle Netzwerke mit flexiblen Regeln, Stateful-Inspektion, Intrusion Prevention und Webfilterung; *Firewall Manager* verwaltet Firewall-Regeln und Sicherheitsrichtlinien zentral über mehrere Konten hinweg.
  * **WAF & WAF Captcha:** Schützt Webanwendungen und APIs vor Web-Exploits (wie SQL-Injection oder Cross-Site-Scripting) sowie unerwünschtem Bot-Verkehr (inkl. Captcha-Herausforderungen).
  * **Shield:** Bietet Schutz vor verteilten Denial-of-Service-Angriffen (DDoS) – automatisch auf Basisniveau (*Standard*) sowie mit erweiterter Erkennung, Abwehr und Reaktionsteam-Unterstützung (*Advanced*).
* **Compliance & Nachweisführung:**
  * **Artifact:** Bietet On-Demand-Zugriff auf Sicherheits-/Compliance-Berichte, Zertifizierungen (z. B. SOC 1/2/3, ISO 27001/27017/27018, PCI DSS Stufe 1, FISMA/FedRAMP) sowie Vereinbarungen.
  * **Audit Manager:** Automatisiert die Beweiserhebung und -zuordnung zu Frameworks/Standards (z. B. CIS, DSGVO/GDPR, PCI DSS) zur Vorbereitung von Prüfungen.

#### 💻 Praxisbeispiel & Technische Umsetzung
Ein Unternehmen betreibt eine Web- und API-Plattform mit mehreren Konten und schützt sowohl Zugriffe als auch Daten und Endpunkte mehrstufig:
* **Identität & Zugriff:** Mitarbeiter melden sich zentral über das *IAM Identity Center* an; Dienste und Anwendungen erhalten über *IAM-Rollen* nur kurzlebige, zweckgebundene Berechtigungen. Datenbank-Passwörter und API-Schlüssel werden automatisch über den *Secrets Manager* rotiert, TLS-Zertifikate über den *Certificate Manager* erneuert.
* **Netzwerk & Anwendungsschutz:** Vor Webanwendungen und APIs filtern *WAF* (inkl. *WAF Captcha*) und *Shield* schädlichen Web- und Bot-/DDoS-Verkehr, während die *Network Firewall* den Netzwerkverkehr in den virtuellen Netzen reglementiert.
* **Überwachung & Nachweis:** *GuardDuty* und *Inspector* melden Auffälligkeiten bzw. Schwachstellen an den *Security Hub CSPM*; *Detective* hilft bei der Ursachenanalyse, und *Audit Manager* sowie *Artifact* unterstützen die Compliance-Dokumentation.

<details>
<summary>🔍 Praxis-Check: Warum ersetzt der Secrets Manager fest codierte Zugangsdaten und wann lohnt sich CloudHSM statt KMS?</summary>

* **Secrets Manager vs. Klartext im Code:** Werden Zugangsdaten fest im Quellcode oder in Konfigurationsdateien abgelegt, entstehen hohe Risiken bei Lecks oder Schlüsselwechseln. Der *Secrets Manager* ermöglicht zentralen Abruf und automatische Rotation ohne Code-Änderung.
* **KMS vs. CloudHSM:** *KMS* ist der Standard-Schlüsseldienst mit verwalteter HSM-Unterstützung und tiefer Dienstintegration. *CloudHSM* kommt zum Einsatz, wenn strenge Compliance- oder Kontrollanforderungen dedizierte, vom Kunden verwaltete Hardware-Sicherheitsmodule verlangen.

</details>

---

### 📊 Visualisierung & Logik (Mermaid)
```mermaid
graph TD
    A["Sicherheit, Identität & Compliance"] --> B["Identität & Zugriff"]
    A --> C["Kryptografie & Geheimnisse"]
    A --> D["Erkennung, Analyse & Audit"]
    A --> E["Netzwerk- & Webschutz"]

    B --> B1["IAM & IAM Identity Center"]
    B --> B2["Cognito, Verified Permissions, AD, RAM"]

    C --> C1["KMS & CloudHSM"]
    C --> C2["Certificate Manager & Secrets Manager"]

    D --> D1["GuardDuty, Inspector, Macie"]
    D --> D2["Detective, Security Hub CSPM, Security Lake"]
    D --> D3["Artifact & Audit Manager"]

    E --> E1["Network Firewall & Firewall Manager"]
    E --> E2["WAF, WAF Captcha & Shield"]
    ```

```
| Kategorie / Merkmal | Kernprinzip & Kennzahlen | Typischer Einsatz / Vorteil | Prüfungsrelevante Abgrenzung (AP01 / AP02) |
| :--- | :--- | :--- | :--- |
| **Cloud Computing** | Bereitstellung von Rechenleistung, DBs, Speicher & Diensten auf Abruf über das Internet (*Pay-as-you-go*) | Schnelle Agilität, variable Kosten statt hoher Vorabinvestitionen | Keine eigene physische Rechenzentrums-Infrastruktur erforderlich |
| **Bereitstellungsmodell: Cloud** | Ressourcen und Anwendungen laufen vollständig in der Cloud | Skalierbarkeit, weltweite Reichweite, schnelle Bereitstellung | Kein eigener RZ-Betrieb notwendig |
| **Bereitstellungsmodell: Private Cloud (vor Ort)** | Lokale Bereitstellung mit Virtualisierungs- und Management-Tools | Dedizierte lokale Ressourcen, Nutzung bestehender lokaler Infrastruktur | Meist weniger elastische Cloud-Vorteile als Public/Cloud-Modelle |
| **Bereitstellungsmodell: Hybrid** | Verbindung von Cloud-Ressourcen mit bestehender lokaler Infrastruktur | Erweiterung lokaler Kapazitäten, Anbindung interner Systeme | Kombination aus On-Premises und Cloud |
| **Kosten & Wirtschaftlichkeit** | Wechsel von Fixkosten (*CAPEX*) zu variablen Kosten (*OPEX*), Skaleneffekte, kein Kapazitätsraten | Kosten an tatsächliche Nutzung anpassen, niedrigere Stückkosten | *Variable Kosten* = verbrauchsabhängig; *Skaleneffekte* = gebündelte Nutzung vieler Kunden |
| **Skalierbarkeit vs. Elastizität** | *Skalierbarkeit*: Wachstum bei steigender Last (vertikal/horizontal); *Elastizität*: automatisches Anpassen an den Bedarf | Lastspitzen abfedern, Ressourcen bei geringer Last freigeben | *Elastizität* meint gezielt das *automatische* Hoch- und Herunterskalieren |
| **Region** | Geografischer Standort mit **mehreren Availability Zones** | Datenschutz/Compliance, geringe Latenz, regionale Verteilung | Enthält mehrere voneinander getrennte Availability Zones |
| **Availability Zone (AZ)** | Eigenständige(s) Rechenzentrum / getrennte Einrichtungen mit redundanter Strom-, Netzwerk- und Konnektivitätsversorgung | Hochverfügbarkeit und Fehlertoleranz innerhalb einer Region | Eine einzelne AZ reicht nicht für Hochverfügbarkeit ($\ge 2$ AZs nutzen) |
| **Shared Responsibility** | Geteilte Sicherheits- und Compliance-Verantwortung zwischen Anbieter und Kunde | Klare Abgrenzung der Pflichten im Betrieb | Anbieter: Sicherheit *der* Cloud; Kunde: Sicherheit *in* der Cloud (Daten, Zugriffe, Konfigurationen) |
| **Zugriffsmöglichkeiten** | Managementkonsole (Web/App), CLI (inkl. browserbasierter Shell mit vorab authentifizierten Konsolen-Credentials), SDKs | Visuelle Verwaltung, Skript-Automatisierung, Integration im Anwendungscode | Konsole = UI; CLI = Befehlszeile/Skripte; SDK = Programmiersprachen-APIs |

### ⚠️ IHK-Prüfungsstolperfallen & Praxistipps

> [!WARNING] **Stolperfalle 1: GuardDuty, Inspector, Macie und Security Hub CSPM verwechseln**
> 
> - **Fehler:** Alle Sicherheits-Erkennungsdienste pauschal als „Firewall“ oder „Virenscanner für alles“ beschreiben.
>     
> - **Korrektur:** _GuardDuty_ erkennt verdächtige Aktivitäten/Bedrohungen, _Inspector_ bewertet Software-Schwachstellen (CVEs) und Netzwerkexposition, _Macie_ sucht nach sensiblen Daten (wie PII/PHI) und _Security Hub CSPM_ führt Ergebnisse sowie Best-Practice-Prüfungen zentral zusammen.
>     

> [!WARNING] **Stolperfalle 2: DDoS-Schutz (Shield) mit Web-Anwendungs-Firewall (WAF) gleichsetzen**
> 
> - **Fehler:** Annehmen, eine _WAF_ decke automatisch kompletten DDoS-Schutz auf Netzwerk-/Transportebene ab oder umgekehrt.
>     
> - **Korrektur:** _Shield_ zielt auf den Schutz vor verteilten Denial-of-Service-Angriffen (DDoS), während die _WAF_ gezielt HTTP/HTTPS-Anfragen auf Web-Exploits (z. B. SQL-Injection, XSS) und Bots untersucht.
>     

> [!TIP] **Prüfungstipp für AP01 & AP02** Trenne in Prüfungsszenarien sauber zwischen **Authentifizierung/Autorisierung** (Wer darf was wo?), **Verschlüsselung/Geheimnissen** (Wie werden Schlüssel, Zertifikate und Zugangsdaten geschützt?) und **Detection/Response/Compliance** (Wie werden Angriffe erkannt, untersucht und nachgewiesen?).

### 🧠 Lernkontrolle & Prüfungsfragen
- **Antwort:** IAM-Rollen stellen temporäre Sicherheitsnachweise bereit, anstatt dauerhafte Anmeldeinformationen zu teilen. Dadurch sinkt das Risiko bei Kompromittierung, und Zugriffe lassen sich gezielt an Identitäten, Dienste und Bedingungen knüpfen.
    
- **Antwort:** _GuardDuty_ erkennt kontinuierlich ungewöhnliche oder potenziell böswillige Aktivitäten und erzeugt Ergebnisse. _Security Hub CSPM_ bündelt Sicherheitsergebnisse aus verschiedenen Quellen in einem einheitlichen Format und bewertet den Sicherheitsstatus. _Detective_ hilft anschließend dabei, die Ursachen und Zusammenhänge der Funde anhand verknüpfter Protokoll- und Ereignisdaten zu untersuchen.
    
- **Antwort:** _AWS Artifact_ dient dem Abruf von Compliance-Berichten, Zertifizierungen und Vereinbarungen. _AWS Audit Manager_ automatisiert das Sammeln und Zuordnen von Nachweisen zu ausgewählten Frameworks oder Standards, um Prüfungen und Audits zu unterstützen.
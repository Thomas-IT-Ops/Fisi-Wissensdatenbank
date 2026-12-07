
**Tags:** `#[CloudComputing]` `#[Netzwerktechnik]` `#[Routing]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Diese Lektion behandelt den Bereich **Netzwerk und Bereitstellung von Inhalten** aus dem AWS-Whitepaper (`Überblick über Amazon Web Services`, Stand Juni 2026) im Stil unserer IHK-Prüfungsvorbereitung (AP1/AP2 für FIAE und FISI)[cite: 1, 8, 11]. Im Mittelpunkt stehen logisch isolierte virtuelle Netzwerke (VPC), Routing und DNS, Lastverteilung (Load Balancing), Content Delivery & globale Beschleunigung, hybride bzw. private Verbindungen sowie Netzwerk- und Zugriffsabsicherung[cite: 8, 9, 134, 135].

---

## 1. Virtuelle Netzwerke, Routing & DNS

### Virtuelle private Cloud (VPC) & Verkehrslenkung
* **Isoliertes virtuelles Netz (VPC):** Logisch isolierter Bereich in der Cloud, in dem Ressourcen innerhalb eines selbst definierten virtuellen Netzwerks gestartet werden.
* **Adressierung & Segmentierung:** Eigener IP-Adressbereich (IPv4 und IPv6), Aufteilung in Subnetze (z. B. öffentliche Subnetze für Webserver mit Internetzugang sowie private Subnetze ohne direkten Internetzugang für Datenbanken oder Anwendungsserver), dazu Routing-Tabellen und Netzwerk-Gateways.
* **Schutzebenen im Netz:** Mehrere Sicherheitsebenen wie Sicherheitsgruppen (*Security Groups*) und Netzwerkzugriffskontrolllisten (*Network ACLs*) steuern den Zugriff auf Instanzen in den Subnetzen.
* **Zentrales Hub-and-Spoke-Gateway (Transit Gateway):** Verbindet mehrere virtuelle Netzwerke (VPCs), lokale Rechenzentren und Remote-Standorte über ein zentrales Gateway statt vieler einzelner Punkt-zu-Punkt-Verbindungen oder separater VPN-Tunnel zu jedem einzelnen Netz.
* **Service-zu-Service-Konnektivität (VPC Lattice):** Verwaltete Konnektivität und Kommunikation von Service zu Service über Instanzen, Container und serverlose Anwendungen hinweg mittels Richtlinien für Verwaltung, Zugriff und Überwachung.
* **Service Discovery (Cloud Map):** Registriert Anwendungsressourcen (wie Datenbanken, Warteschlangen, Objektspeicher und Microservices) unter benutzerdefinierten Namen, prüft fortlaufend deren Zustand und hält aktuelle Speicherorte für dynamisch skalierende Dienste bereit.

### DNS & Verkehrssteuerung (Route 53)
* **Domain Name System (DNS):** Übersetzt menschenlesbare Namen (wie `www.example.com`) in numerische IP-Adressen (IPv4/IPv6), um Nutzeranfragen mit Cloud-Ressourcen (z. B. EC2-Instanzen, Load Balancern, Objektspeichern) oder externer Infrastruktur zu verbinden.
* **Zustandsprüfungen & Routing-Strategien:** Unterstützt DNS-Zustandsprüfungen zur Weiterleitung an fehlerfreie Endpunkte, Domain-Registrierung sowie Routing-Verfahren wie latenzbasiertes Routing, Geo-DNS, Weighted Round Robin und DNS-Failover.

<details>
<summary><b>Praxisfall & Übung: Warum ein Transit Gateway bei vielen VPCs sinnvoll wird</b></summary>

* **Ausgangslage:** Ein Unternehmen betreibt zahlreiche getrennte virtuelle Netze (VPCs) über mehrere Konten und möchte zusätzlich lokale Standorte anbinden[cite: 141].
* **Problem ohne Hub:** Viele Punkt-zu-Punkt-Verbindungen oder separate VPN-Verbindungen zu jedem einzelnen Netz werden bei wachsender Anzahl unübersichtlich, wartungsintensiv und kostspielig[cite: 141].
* **Lösung:** Ein zentrales Hub-and-Spoke-Gateway bündelt die Anbindungen; jedes neue Netz wird einmal an das Gateway angebunden und steht für verbundene Netze zentral gesteuert zur Verfügung[cite: 141].

</details>

---

## 2. Lastverteilung, Content Delivery & Globale Beschleunigung

### Elastic Load Balancing (ELB)
Verteilt eingehenden Anwendungsdatenverkehr automatisch auf mehrere Ziele (wie Instanzen, Container und IP-Adressen) in einer oder mehreren Availability Zones.

| Load-Balancer-Typ | Schicht / Protokoll | Typischer Einsatzzweck & Besonderheiten |
| :--- | :--- | :--- |
| **Application Load Balancer** | HTTP / HTTPS (Layer 7) | Inhaltsbasierte Anfrageweiterleitung auf Anforderungsebene für moderne Architekturen mit Microservices und Containern[cite: 138] |
| **Network Load Balancer** | TCP (Layer 4) | Hoher Durchsatz (Millionen Anfragen/Sekunde), extrem niedrige Latenz sowie geeignet für plötzliche, stark schwankende Verkehrsmuster[cite: 138] |
| **Gateway Load Balancer** | Transparent für Quelle/Ziel | Bereitstellung, Skalierung und Betrieb virtueller Netzwerk-Appliances von Drittanbietern (z. B. Sicherheit oder Netzwerkanalyse)[cite: 138] |
| **Classic Load Balancer** | Anforderungs- & Verbindungsebene | Grundlegender Lastausgleich für ältere Netzwerke; der zugrundeliegende Betriebsbereich wurde am 15. August 2022 eingestellt[cite: 138] |

### Content Delivery Network & Global Accelerator
* **Content Delivery Network (CloudFront):** Liefert Daten, Videos, Anwendungen und APIs weltweit mit geringer Latenz und hohen Übertragungsgeschwindigkeiten aus; lässt sich u. a. mit DDoS-Schutz, Ursprungsspeichern/Instanzen, Load Balancern und Edge-Funktionen kombinieren.
* **Globale Verkehrsbeschleunigung (Global Accelerator):** Nutzt das eigene globale Netzwerk statt überlasteter öffentlicher Internet-Pfade, überwacht Endpunkt-Zustände, leitet an den nächstgelegenen funktionsfähigen Endpunkt und stellt feste statische IP-Adressen als Einstiegspunkt bereit.

---

## 3. Hybride Anbindung, Private Netze & Microservices

### Hybride & Private Konnektivität
* **Dedizierte Direktverbindung (Direct Connect):** Stellt eine dedizierte Netzwerkverbindung zwischen einem lokalen Rechenzentrum, Büro oder einer Co-Location-Umgebung und der Cloud her. Über VLANs (`802.1Q`) lassen sich virtuelle Schnittstellen für öffentliche und private Ressourcen bei getrennter Netzführung nutzen; kann Kosten senken, Durchsatz erhöhen und das Netzwerkverhalten stabilisieren.
* **VPN-Verbindungen (Site-to-Site VPN & Client VPN):**
  * *Site-to-Site VPN:* Erstellt verschlüsselte Tunnel zwischen lokalen Netzwerken bzw. Remote-Standorten und virtuellen Netzen oder dem Transit Gateway.
  * *Client VPN:* Verbindet einzelne Benutzer über einen VPN-Software-Client für den verwalteten Fernzugriff mit Ressourcen.
* **Private Dienstverknüpfung (PrivateLink):** Ermöglicht private Konnektivität zwischen virtuellen Netzen, Cloud-Diensten und lokalen Anwendungen im Anbieter-Netzwerk, ohne Daten über das öffentliche Internet zu führen.
* **Private Mobilfunk- & WLAN-Angebote:** *AWS Private 5G* stellt mit vorintegrierter Hardware (inkl. SIM-Karten) und Software ein privates 5G-Netz bereit (z. B. für Fabrikautomatisierung, Robotik oder AR/VR); *Integriertes privates WLAN* bündelt validierte private 5G-/4G-LTE-Angebote von Kommunikationsdienstleistern mit Cloud- und Edge-Standorten.

### API-Zugang & Microservice-Steuerung
* **API Gateway:** Verwalteter Einstiegspunkt zum Erstellen, Veröffentlichen, Verwalten, Überwachen und Sichern von APIs (inkl. Autorisierung, Zugriffskontrolle und Versionsverwaltung) für Backends wie virtuelle Maschinen, serverlosen Code oder Webanwendungen.
* **App Mesh:** Standardisiert die Kommunikation von Microservices (u. a. auf Basis des Open-Source-Proxys *Envoy* und nutzbar mit Container-Orchestrierung), um Netzwerkverkehr zu steuern, Ausfälle umzuleiten und Überwachungsdaten konsistent zu erfassen, ohne den Anwendungscode für jede Änderung anzupassen.
---

## 4. Zero-Trust-Zugriff & Prüfungslogik

### Zero-Trust-Anwendungszugriff (Verified Access)
* **Prinzip:** Bewertet jede Anwendungsanfrage in Echtzeit anhand von Zero-Trust-Prinzipien, bevor Zugriff auf Anwendungen gewährt wird – ohne zwingend ein klassisches VPN zu nutzen.
* **Kriterien:** Zugriffsrichtlinien lassen sich anwendungsbezogen oder gruppiert auf Basis von **Benutzeridentität** und **Gerätestatus** definieren.

---

> [!WARNING] **IHK-Prüfungsstolperfallen**
> * **Stolperfalle 1 (Layer 7 vs. Layer 4 Load Balancing):** Für inhaltsbasiertes HTTP/HTTPS-Routing mit Microservices/Containern passt der **Application Load Balancer** (Layer 7), während für hohen TCP-Durchsatz und geringe Latenz der **Network Load Balancer** (Layer 4) vorgesehen ist[cite: 138].
> * **Stolperfalle 2 (CDN vs. Global Accelerator):** Ein **CDN** cached und liefert Inhalte (wie statische Assets, Videos, APIs) nahe am Nutzer aus, während ein **Global Accelerator** TCP/UDP-Internetverkehr über ein eigenes globales Netzwerk routet, statische IP-Adressen bereitstellt und schnell auf den nächsten gesunden Endpunkt umschaltet[cite: 136, 138, 139].
> * **Stolperfalle 3 (Public Internet vs. PrivateLink / Direct Connect):** Soll Datenverkehr zwischen VPCs, Diensten oder On-Premises-Netzen nicht über das öffentliche Internet laufen oder eine dedizierte Leitung genutzt werden, sind **PrivateLink**, **Direct Connect** bzw. **Site-to-Site VPN** die passenden Bausteine[cite: 137, 139, 143].

---

> [!TIP] **Prüfungstipp für AP01 & AP02**
> Unterscheide in Netzwerkszenarien systematisch: **Segmentierung** (öffentliche vs. private Subnetze, Security Groups/NACLs)[cite: 142], **Namensauflösung & Routing** (DNS, Zustandsprüfungen, Load Balancing, Transit Gateway)[cite: 137, 138, 141], **Übertragungspfad** (CDN, Global Accelerator, PrivateLink, Direct Connect, VPN)[cite: 136, 137, 138, 139, 143] sowie **Zugriffs- & Service-Steuerung** (API Gateway, App Mesh, Zero-Trust-Zugriff)[cite: 135, 142].

---

<details>
<summary><b>Lernkontrolle: Drei Prüfungsfragen zu Netzwerk & Content Delivery</b></summary>

* **Frage 1 (FISI / AP02):** Welcher Load-Balancer-Typ eignet sich für HTTP/HTTPS-Anfragen mit pfad-/inhaltsbasierter Weiterleitung an Container und Microservices, und welcher für hohen TCP-Durchsatz?
  * *Antwort:* **Application Load Balancer** für HTTP/HTTPS auf Anforderungsebene (Layer 7); **Network Load Balancer** für TCP auf Verbindungsebene (Layer 4)[cite: 138].
* **Frage 2 (FISI & FIAE / AP02):** Wie lässt sich der Zugriff auf interne oder geschäftliche Anwendungen absichern, wenn jede Anfrage in Echtzeit gegen Identität und Gerätestatus geprüft werden soll, ohne auf ein klassisches VPN angewiesen zu sein?
  * *Antwort:* Über einen **Zero-Trust-Zugriffsdienst** (im Whitepaper: *AWS Verified Access*), der jede Anfrage anhand von Benutzeridentität und Gerätestatus bewertet[cite: 142].
* **Frage 3 (FISI / AP02):** Wodurch unterscheidet sich eine dedizierte Direktverbindung von einem Site-to-Site-VPN?
  * *Antwort:* Eine dedizierte Direktverbindung (*Direct Connect*) stellt eine physisch dedizierte Netzwerkverbindung zwischen lokalem Standort und Cloud her (mit VLAN-Trennung und oft niedrigeren Kosten/höherem Durchsatz als Internet-Verbindungen), während ein *Site-to-Site-VPN* verschlüsselte Tunnel über bestehende Verbindungen aufbaut[cite: 137, 143].

</details>

---


**Tags:** `#[CloudComputing]` `#[DevOps]` `#[CI-CD]` `#[Frontend]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Diese Lektion behandelt den Bereich **Entwicklertools** (sowie angrenzende Frontend-, API- und Cloud-Desktop-Dienste) im Stil unserer IHK-Prüfungsvorbereitung (AP1/AP2 für FIAE und FISI). Im Mittelpunkt stehen automatisierte CI/CD-Pipelines, Build- und Deployment-Dienste, Artefakt-Repositories, verteiltes Tracing, browserbasierte Kommandozeilen, Web-/Mobile-Frontend-Hosting, GraphQL-APIs sowie virtuelle Desktops.

---

## 1. CI/CD, Build, Deployment & Artefakte

### Automatisierte Lieferketten (CI/CD)
* **Kontinuierliche Integration & Bereitstellung (CodePipeline):** Automatisiert Build-, Test- und Bereitstellungsphasen bei Codeänderungen, um Software schnell, reproduzierbar und nach definierten Qualitäts- und Freigabeschritten auszuliefern.
* **Automatisierter Build-Dienst (CodeBuild):** Kompiliert Quellcode, führt automatisierte Tests aus und erzeugt fertige Deployment-Pakete oder Container-Images in verwalteten Build-Umgebungen ohne eigenen Build-Server-Betrieb.
* **Automatisierte Bereitstellung (CodeDeploy):** Rollt Code- und Konfigurationsänderungen automatisiert auf Compute-Ziele (z. B. virtuelle Instanzen, Container-Dienste, serverlose Funktionen oder lokale Server) aus – inklusive Strategien zur Minimierung von Ausfallzeiten und Rollback-Unterstützung.
* **Artefakt-Repository (CodeArtifact):** Verwalteter Dienst zum sicheren Speichern, Teilen und Verwalten von Softwarepaketen und Abhängigkeiten (z. B. npm-, PyPI-, Maven-, NuGet- oder ähnliche Pakete) für Entwicklungsteams.

<details>
<summary><b>Praxisfall & Übung: Zusammenspiel von CodePipeline, CodeBuild und CodeDeploy</b></summary>

* **Ausgangslage:** Ein Entwicklungsteam pflegt eine Anwendung im Repository und möchte nach jedem Commit automatisiert bauen, testen und auf Test- bzw. Produktivsysteme ausrollen.
* **Ablauf:**
  1. Eine Codeänderung löst die **Pipeline** aus.
  2. Der **Build-Dienst** lädt den Code, führt Kompilierung und Unit-/Integrationstests aus und erstellt das Artefakt.
  3. Der **Deployment-Dienst** verteilt die neue Version kontrolliert auf die Zielumgebung und überwacht den Rollout.

</details>

---

## 2. Tracing, Browser-Shell, Frontend, APIs & Cloud-Desktops

### Analyse, Fehlersuche & Kommandozeile
* **Verteiltes Tracing & Fehleranalyse (X-Ray):** Erfasst und visualisiert Anfragen über verteilte Dienste, Microservices und APIs hinweg, um Engpässe, hohe Latenzen und Fehlerursachen in komplexen Architekturen gezielt zu finden.
* **Browserbasierte Shell (CloudShell):** Stellt eine direkt im Browser nutzbare Linux-Kommandozeilenumgebung bereit, die bereits mit den Anmeldedaten des angemeldeten Kontos authentifiziert ist und Zugriff auf gängige CLI- und Entwicklungswerkzeuge bietet – ohne lokale Installation oder Schlüsselverwaltung auf dem Client.

### Frontend, GraphQL-APIs & Virtuelle Desktops
* **Web- & Mobile-App-Plattform (Amplify):** Unterstützt Entwickler beim schnellen Erstellen, Bereitstellen und Hosten moderner Web- und Mobile-Frontends (inkl. Hosting, Authentifizierung, Datenzugriff und CI/CD-Anbindung für Frontend-Code).
* **Verwaltete GraphQL-APIs (AppSync):** Erstellt und betreibt skalierbare GraphQL-APIs (inkl. Echtzeit-Updates und Offline-Synchronisation für mobile/Web-Clients) angebunden an Datenbanken, Funktionen oder HTTP-Endpunkte.
* **Virtuelle Cloud-Desktops (WorkSpaces):** Stellt persistent nutzbare virtuelle Desktops (Windows oder Linux) über das Netzwerk für Mitarbeitende bereit, um ortsunabhängiges Arbeiten und zentrale Verwaltung zu ermöglichen.

---

## 3. Vergleichsübersicht der Entwickler- & Frontend-Dienste

| Dienst / Bereich | Hauptaufgabe | Typischer Einsatzfall |
| :--- | :--- | :--- |
| **CodePipeline** | Orchestrierung von CI/CD-Phasen | Automatisierter Weg vom Commit bis zum Release |
| **CodeBuild** | Kompilieren, Testen & Paketieren | Skalierbare Builds und automatisierte Testläufe |
| **CodeDeploy** | Automatisierter Rollout auf Zielsysteme | Geregelte Bereitstellung auf Instanzen, Container, Lambda oder On-Premises |
| **CodeArtifact** | Paket- & Artefakt-Management | Sichere Bereitstellung von Bibliotheken/Abhängigkeiten im Team |
| **X-Ray** | Verteiltes Tracing & Latenz-/Fehleranalyse | Engpasssuche in Microservice- und Serverless-Ketten |
| **CloudShell** | Browserbasierte CLI-Umgebung | Schnelle Administration & Skripting direkt im Browser |
| **Amplify & AppSync** | Frontend-Hosting/Fullstack & GraphQL-APIs | Moderne Web-/Mobile-Frontends sowie flexible GraphQL-Schnittstellen |
| **WorkSpaces** | Virtuelle Desktop-Infrastruktur (VDI) | Ortsunabhängige Arbeitsplatzrechner aus der Cloud |
---

## 4. IHK-Prüfungslogik & Stolperfallen

> [!WARNING] **IHK-Prüfungsstolperfallen**
> * **Stolperfalle 1 (CodeBuild vs. CodeDeploy vs. CodePipeline):** *CodePipeline* steuert den gesamten Ablauf über Phasen hinweg; *CodeBuild* baut und testet den Code; *CodeDeploy* bringt das fertige Artefakt auf die Zielumgebungen.
> * **Stolperfalle 2 (Protokolle/Logs vs. verteiltes Tracing):** Klassische System-/Anwendungsprotokolle zeigen lokale Ereignisse eines Dienstes, während **verteiltes Tracing (X-Ray)** den Weg einer Anfrage über mehrere Dienste hinweg nachverfolgt und zeigt, welcher Schritt die Gesamtlaufzeit verzögert oder einen Fehler verursacht.
> * **Stolperfalle 3 (REST vs. GraphQL):** *GraphQL (AppSync)* erlaubt Clients, genau die benötigten Datenstrukturen gezielt abzufragen und reduziert Über- oder Unterversorgung mit Feldern – besonders nützlich bei mobilen Clients und wechselnden UI-Anforderungen.

---

> [!TIP] **Prüfungstipp für AP01 & AP02**
> Verbinde in Anwendungsentwicklungs- und DevOps-Aufgaben immer **Automatisierung**, **Nachvollziehbarkeit** und **Sicherheit**:
> * Schnelle, fehlerarme Releases durch *CI/CD* und automatisierte Tests
> * Gezielte Fehlersuche durch *Tracing* und Metriken/Logs
> * Saubere Trennung von Quellcode, Paketquellen (*Artefakt-Repository*) und Geheimnissen

---

<details>
<summary><b>Lernkontrolle: Drei Prüfungsfragen zu Entwickler-Tools & Frontend</b></summary>

* **Frage 1 (FIAE / AP02):** Welchen Vorteil bietet ein verteiltes Tracing-Werkzeug wie *X-Ray* in einer Microservice- oder Serverless-Architektur?
  * *Antwort:* Es macht sichtbar, wie Anfragen durch einzelne Dienste fließen, wo Latenzen entstehen und in welchem Dienst Fehler auftreten – deutlich schneller als die manuelle Suche in isolierten Einzelprotokollen.
* **Frage 2 (FIAE & FISI / AP02):** Wozu dient ein verwaltetes Artefakt-Repository wie *CodeArtifact* in einem Entwicklungsteam?
  * *Antwort:* Es speichert, verwaltet und stellt Softwarepakete und Abhängigkeiten zentral und kontrolliert bereit, sodass Builds zuverlässig und sicher auf geprüfte Pakete zugreifen können.
* **Frage 3 (FISI / AP02):** Wann ist eine browserbasierte Shell wie *CloudShell* besonders praktisch?
  * *Antwort:* Wenn Administratoren oder Entwickler schnell CLI-Befehle oder Skripte gegen das Cloud-Konto ausführen möchten, ohne zuvor eine lokale Entwicklungsumgebung oder Zugangsdaten auf dem Client-Gerät einrichten zu müssen.

</details>

---


**Tags:** `#[CloudComputing]` `#[KI]` `#[MachineLearning]` `#[Spezialdienste]` `#[IHK-Prüfung]` `#[AP1]` `#[AP2]` `#[FIAE]` `#[FISI]`

---

> [!ABSTRACT] **Überblick & Lernziele**
> Dieses Abschlussmodul behandelt die Bereiche **Künstliche Intelligenz & Machine Learning**, **Branchenspezifische & Spezialdienste** (inkl. Medien, Quantentechnologie, Satellitenanbindung und Glossar-/Konzept-Einordnung) im Stil unserer IHK-Prüfungsvorbereitung (AP1/AP2 für FIAE und FISI). Im Mittelpunkt stehen Foundation Models & Generative KI, ML-Entwicklungsplattformen, vorgefertigte KI-APIs für Bilder, Sprache, Text und Dokumente sowie spezialisierte Fach- und Infrastrukturdienste.

---

## 1. Künstliche Intelligenz & Machine Learning

### Generative KI, Foundation Models & ML-Plattformen
* **Foundation Models & Generative KI (Amazon Bedrock):** Ermöglicht den Zugriff auf leistungsstarke Foundation Models (FMs) verschiedener Anbieter über eine einheitliche API, um generative KI-Anwendungen (z. B. Textgenerierung, Zusammenfassungen, Suche/RAG, Agenten, Bild- oder Medien-Workflows) aufzubauen, anzupassen und bereitzustellen – ohne eigene Modell-Infrastruktur zu verwalten.
* **End-to-End-Machine-Learning (Amazon SageMaker):** Vollständige Plattform zum Vorbereiten von Daten, Trainieren, Optimieren, Bereitstellen und Überwachen eigener Machine-Learning- und KI-Modelle über den gesamten Lebenszyklus hinweg (inkl. Notebooks, Pipelines, Hosting und MLOps-Funktionen).

### Vorgefertigte KI-Dienste (ohne eigenes Modelltraining zwingend erforderlich)
* **Bild- & Videoanalyse (Amazon Rekognition):** Erkennt Objekte, Szenen, Gesichter, Text in Bildern/Videos sowie sicherheitsrelevante Inhalte über APIs.
* **Text- & Sprachanalyse (Amazon Comprehend):** Analysiert unstrukturierte Texte auf Stimmungen (*Sentiment*), Schlüsselbegriffe, Entitäten, Sprache und Themen.
* **Konversations-Bots / Dialogsysteme (Amazon Lex):** Baut Dialog- und Chat-/Sprachschnittstellen mit automatischer Spracherkennung (*ASR*) und natürlichem Sprachverständnis (*NLU*).
* **Sprachsynthese / Text-to-Speech (Amazon Polly):** Wandelt geschriebenen Text in natürlich klingende Sprachausgabe in vielen Sprachen und Stimmen um.
* **Intelligente Dokumentenextraktion (Amazon Textract):** Extrahiert automatisch Text, Handschrift, Tabellenstrukturen und Formularfelder aus gescannten Dokumenten oder PDFs (weit über einfaches OCR hinaus).
* **Weitere spezialisierte KI-Bausteine:** Dienste für Übersetzung, Transkription, Empfehlungen, Prognosen, Suche/RAG oder Code-Unterstützung ergänzen das Portfolio je nach Anwendungsfall.

<details>
<summary><b>Praxisfall & Übung: Eingangsrechnungen automatisiert auslesen & Chat-Assistent bereitstellen</b></summary>

* **Ausgangslage:** Ein Unternehmen möchte eingehende PDF-Rechnungen automatisiert auslesen (Tabellen und Felder) und Kundenanfragen über einen Dialog-Bot beantworten.
* **Zuordnung:**
  * **Strukturierte Daten & Tabellen aus PDFs/Dokumenten extrahieren:** Dokumentenanalyse-Dienst (*Textract*).
  * **Dialogführung mit Sprach-/Textverständnis:** Konversations-Bot-Dienst (*Lex*), ggf. kombiniert mit Foundation Models (*Bedrock*) für flexible Antworten und Zusammenfassungen.

</details>

---

## 2. Medien, Branchenlösungen & Spezialdienste

### Medienverarbeitung & -auslieferung
* **Medien-Workflows (AWS Elemental / Media Services):** Dienste zum Aufbereiten, Transkodieren, Verpacken, Bereitstellen und Überwachen von Video- und Audioinhalten für Live-Streams und Video-on-Demand (VOD) auf unterschiedlichen Endgeräten.

### Branchenspezifische & Spezialisierte Dienste
* **Branchenlösungen:** Speziell auf Regulierungen, Datenstandards und Prozesse bestimmter Branchen zugeschnittene Dienste und Workflows (z. B. Gesundheitswesen/Biowissenschaften, Finanzwesen, Industrie/Fertigung, Automobil, Luft- und Raumfahrt).
* **Quantencomputing (Amazon Braket):** Verwalteter Dienst zum Experimentieren, Entwickeln und Testen von Quantenalgorithmen auf Simulatoren sowie unterschiedlicher Quantenhardware.
* **Satellitenkommunikation (AWS Ground Station):** Ermöglicht das Steuern von Satellitenkontakten sowie das Herunterladen und Verarbeiten von Satellitendaten über Bodenstationen mit direkter Anbindung an Cloud-Speicher und -Analysen.

---

## 3. Vergleichsübersicht der KI-, Medien- & Spezialdienste

| Dienst / Bereich | Hauptaufgabe | Typischer Einsatzfall |
| :--- | :--- | :--- |
| **Bedrock** | Zugriff auf Foundation Models & GenAI-Workflows | Text-/Inhaltsgenerierung, RAG, Assistenten & Agenten |
| **SageMaker** | End-to-End-ML-Entwicklung, Training & MLOps | Eigene ML-/KI-Modelle von Daten bis Produktion |
| **Rekognition, Comprehend, Lex, Polly, Textract** | Vorgefertigte KI-APIs (Vision, NLP, Dialog, TTS, Dokumente) | Schnelle Integration von KI ohne eigenes Modelltraining |
| **Media / Elemental Services** | Video-/Audio-Transkodierung, Packaging & Streaming | Live-Übertragungen, Mediatheken & Video-on-Demand |
| **Braket & Ground Station** | Quantencomputing & Satellitenbodenstationen | Forschung/Experimente sowie Satellitendaten-Verarbeitung |
---

## 4. IHK-Prüfungslogik, Stolperfallen & Abschluss-Check

> [!WARNING] **IHK-Prüfungsstolperfallen**
> * **Stolperfalle 1 (Vorgefertigte KI-API vs. eigenes ML-Training):** Für Standardaufgaben wie Dokumentenextraktion, Textanalyse, Sprachausgabe oder Bilderkennung muss nicht zwingend ein eigenes Modell von Grund auf trainiert werden – vorgefertigte KI-Dienste verkürzen die Entwicklungszeit deutlich.
> * **Stolperfalle 2 (Foundation Models vs. klassisches ML):** Generative KI / Foundation Models eignen sich besonders für Sprach-, Inhalts-, Code- und multimodale Generierungs-/Suchaufgaben, während klassisches Machine Learning auf historischen Tabellen-/Sensor-/Strukturdaten oft präziser, deterministischer und kostengünstiger für Prognosen oder Klassifikationen ist.
> * **Stolperfalle 3 (Spezialdienste als Standardlösung verkaufen):** Quantencomputing, Satellitenanbindung oder spezielle Branchen-APIs sind hochspezialisierte Werkzeuge für passende Nischen-/Forschungsszenarien und keine Standardbausteine für klassische Geschäftsanwendungen.

---

> [!TIP] **Prüfungstipp für AP01 & AP02**
> In IHK-Prüfungen zu KI & Digitalisierung zählen **Datenschutz/Compliance** (keine sensiblen personenbezogenen Daten unkontrolliert in externe Modelle geben), **Passgenauigkeit** (reicht ein API-Aufruf, braucht es ein Foundation Model oder ein eigenes ML-Modell?) und **Wirtschaftlichkeit** (Inferenzkosten, Latenz und Wartbarkeit).

---

<details>
<summary><b>Lernkontrolle: Drei Prüfungsfragen zu KI/ML & Spezialdiensten</b></summary>

* **Frage 1 (FIAE & FISI / AP02):** Wann sind vorgefertigte KI-Dienste (z. B. für Dokumentenextraktion, Sprache oder Bilderkennung) dem Aufbau eines komplett eigenen ML-Modells vorzuziehen?
  * *Antwort:* Wenn ein standardisierter KI-Anwendungsfall vorliegt, kaum Zeit oder ML-Spezialwissen für eigenes Training/Tuning vorhanden ist und eine schnelle, zuverlässige Integration über APIs gewünscht wird.
* **Frage 2 (FIAE / AP02):** Welche Rolle spielt eine Plattform wie *SageMaker* im Lebenszyklus eines eigenen Machine-Learning-Modells?
  * *Antwort:* Sie unterstützt Datenaufbereitung, Modelltraining, Bewertung, Bereitstellung (*Deployment*) und laufende Überwachung (*MLOps*) in einer integrierten Umgebung.
* **Frage 3 (FISI & FIAE / AP02):** Welcher Punkt ist bei der Einführung von KI-Diensten im Unternehmensumfeld zwingend mitzudenken?
  * *Antwort:* Datenschutz, Zugriffs- und Sicherheitsrichtlinien (z. B. Umgang mit sensiblen/personenbezogenen Daten, Protokollierung und Kostenkontrolle bei Inferenzaufrufen).

</details>

---

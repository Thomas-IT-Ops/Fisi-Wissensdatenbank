```dataviewjs
(() => {
    const container = dv.container;
    container.empty();

    const input = container.createEl("input", {
        type: "text",
        placeholder: "Suchbegriff eingeben (z.B. Hardware, http, Netzwerk)..."
    });
    input.style.width = "100%";
    input.style.padding = "8px 12px";
    input.style.marginBottom = "15px";
    input.style.borderRadius = "6px";
    input.style.border = "1px solid var(--background-modifier-border)";
    input.style.backgroundColor = "var(--background-secondary)";
    input.style.color = "var(--text-normal)";

    const tableWrapper = container.createEl("div");
    tableWrapper.style.overflowX = "auto";

    async function init() {
        try {
            const file = app.workspace.getActiveFile();
            if (!file) return;

            const content = await app.vault.read(file);
            const lines = content.split("\n");
            const tableRows = lines.filter(line => line.trim().startsWith("|") && line.trim().endsWith("|"));

            if (tableRows.length < 3) {
                tableWrapper.setText("⚠️ Keine gültige Tabelle in dieser Notiz gefunden.");
                return;
            }

            const headers = tableRows[0].split("|").slice(1, -1).map(c => c.trim());
            const rows = tableRows.slice(2).map(row =>
                row.split("|").slice(1, -1).map(cell => cell.trim())
            );

            function renderTable(filter = "") {
                tableWrapper.innerHTML = "";
                const term = filter.toLowerCase().trim();

                const filteredRows = rows.filter(row =>
                    row.some(cell => cell.toLowerCase().includes(term))
                );

                if (filteredRows.length === 0) {
                    const noResult = tableWrapper.createEl("div");
                    noResult.style.padding = "10px";
                    noResult.style.color = "var(--text-muted)";
                    noResult.setText("Keine Treffer für: " + filter);
                    return;
                }

                const table = tableWrapper.createEl("table");
                table.className = "dataview table-view-table";
                table.style.width = "100%";
                table.style.borderCollapse = "collapse";

                const thead = table.createEl("thead");
                const headerTr = thead.createEl("tr");
                headers.forEach(h => {
                    const th = headerTr.createEl("th");
                    th.textContent = h.replace(/\*\*/g, '');
                    th.style.textAlign = "left";
                    th.style.padding = "8px 12px";
                    th.style.borderBottom = "2px solid var(--background-modifier-border)";
                });

                const tbody = table.createEl("tbody");
                filteredRows.forEach(r => {
                    const tr = tbody.createEl("tr");
                    r.forEach(cellText => {
                        const td = tr.createEl("td");
                        td.textContent = cellText.replace(/\*\*/g, '');
                        td.style.padding = "8px 12px";
                        td.style.borderBottom = "1px solid var(--background-modifier-border)";
                    });
                });
            }

            renderTable();
            input.addEventListener("input", (e) => renderTable(e.target.value));
        } catch (err) {
            tableWrapper.setText("Fehler beim Laden: " + err.message);
        }
    }

    init();
})();
```
| Fachbegriff | Kategorie | Einfache Erklärung für Einsteiger (AP1-relevant) |
| :--- | :--- | :--- |
| **Hardware** | Grundlagen | Alle anfassbaren, physischen Teile eines Computers (Prozessor, Kabel, Monitor, Tastatur). |
| **Software** | Grundlagen | Alle Programme, Apps und Daten, die auf einem Computer laufen und die man nicht anfassen kann. |
| **Betriebssystem** | Software | Die Grund-Software (z. B. Windows, Linux), die den Computer bedienbar macht und die Hardware für andere Programme verwaltet. |
| **Filesystem / Dateisystem** | Betriebssysteme | Regelt, wie Daten auf einer Festplatte gespeichert, benannt und wiedergefunden werden (z. B. NTFS, FAT32, ext4). |
| **Partitionierung** | Betriebssysteme | Das Aufteilen einer Festplatte in mehrere logische Bereiche (z. B. Laufwerk C: und D:). |
| **Host** | Netzwerk / Grundlagen | Jedes Gerät, das eine eigene IP-Adresse hat und aktiv im Netzwerk kommuniziert (z. B. dein PC, ein Drucker oder ein Server). |
| **Client** | Netzwerk / Grundlagen | Ein Computer oder Programm, das einen Dienst anfordert (z. B. dein Browser, der eine Webseite von einem Server anfordert). |
| **Server** | Netzwerk / Grundlagen | Ein leistungsstarker Computer, der im Netzwerk bereitsteht und Daten oder Dienste für andere (Clients) zur Verfügung stellt. |
| **CPU (Prozessor)** | Hardware | Der Hauptrechenbaustein ("das Gehirn") des Computers. Er führt alle Befehle aus und steuert die Rechenoperationen. |
| **RAM (Arbeitsspeicher)** | Hardware | Der flüchtige Kurzzeitspeicher des Computers. Hier liegen Daten, während Programme laufen. Beim Ausschalten wird er gelöscht. |
| **SSD / HDD** | Hardware | Der dauerhafte Datenspeicher. **SSD**: Sehr schnell, elektronisch ohne bewegliche Teile. **HDD**: Langsamer, hat mechanische Magnet-Scheiben, aber günstig. |
| **Cache** | Hardware | Ein winziger, extrem schneller Zwischenspeicher direkt auf dem Prozessor für Daten, die im Sekundentakt wiedergebraucht werden. |
| **Schnittstelle (Interface)** | Hardware / Software | Ein Übergangspunkt oder Anschluss zwischen zwei Systemen (z. B. USB-Anschluss für Hardware oder API für Software). |
| **BIOS / UEFI** | Hardware | Ein fest eingebautes Mini-Programm auf der Hauptplatine. Es prüft beim Einschalten die Hardware und startet danach das Betriebssystem. |
| **PAN (Personal Area Network)** | Netzwerk | Ein persönliches Netzwerk im engsten Umkreis (wenige Meter, z. B. Smartphone verbunden mit Bluetooth-Kopfhörern). |
| **LAN (Local Area Network)** | Netzwerk | Ein lokales Netzwerk auf begrenztem Raum (z. B. in einem Zimmer, einer Wohnung oder einem Bürogebäude). |
| **WLAN (Wireless LAN)** | Netzwerk | Ein lokales Netzwerk, das Daten kabellos über Funkwellen überträgt (Standard IEEE 802.11). |
| **MAN (Metropolitan Area Network)** | Netzwerk | Ein stadtweites Netzwerk, das mehrere Gebäude oder Stadtteile miteinander verbindet (größer als LAN, kleiner als WAN). |
| **WAN (Wide Area Network)** | Netzwerk | Ein weitreichendes Netzwerk über Länder oder Kontinente hinweg (das bekannteste WAN ist das Internet). |
| **DAN (Desk Area Network)** | Netzwerk | Ein Mini-Netzwerk direkt am Schreibtisch (z. B. PC, Maus, Tastatur und Drucker miteinander verbunden). |
| **CAN (Campus Area Network)** | Netzwerk | Ein Netzwerk, das mehrere Gebäude auf einem geschlossenen Gelände verbindet (z. B. ein Firmen- oder Uni-Gelände). |
| **VLAN (Virtual LAN)** | Netzwerk | Ein logisch unterteiltes Netzwerk. Ein echtes Kabelnetzwerk wird per Software in mehrere getrennte Bereiche aufgeteilt (z. B. für Gäste und Mitarbeiter). |
| **VPN (Virtual Private Network)** | Netzwerk | Ein verschlüsselter Tunnel durch das unsichere Internet, damit man von außen sicher auf das Firmennetzwerk zugreifen kann. |
| **Router** | Netzwerk | Verbindet Netzwerke bzw. Geräte mit dem Internet. Arbeitet auf Schicht 3 und nutzt IP-Adressen. |
| **Switch** | Netzwerk | Verbindet Geräte in einem lokalen Netzwerk. Arbeitet auf Schicht 2 und nutzt MAC-Adressen. |
| **Access Point** | Netzwerk | Ein Sendegerät, das drahtlose Geräte (WLAN) mit einem kabelgebundenen Netzwerk verbindet. |
| **IP-Adresse** | Netzwerk | Die eindeutige "Postadresse" eines Geräts im Netzwerk, damit Datenpakete den Weg dorthin finden (z. B. `192.168.1.1`). |
| **IPv4 vs. IPv6** | Netzwerk | Das Format von IP-Adressen. **IPv4**: 32 Bit (4 Zahlenblöcke à 8 Bit, Werte 0–255). **IPv6**: 128 Bit mit gigantisch größerem Adressraum. |
| **Subnetzmaske** | Netzwerk | Eine Zahlenkette (z. B. `255.255.255.0`), die der IP-Adresse hilft zu erkennen, welcher Teil das Netzwerk und welcher das Endgerät beschreibt. |
| **Broadcast-Adresse** | Netzwerk | Rundmeldung an alle Geräte im selben Subnetz gleichzeitig; immer die letzte Adresse eines IPv4-Subnetzes (z. B. `.255` bei `/24`). |
| **Standard-Gateway (Default-Gateway)** | Netzwerk | Die "Tür nach draußen" im Netzwerk (meist die IP des Routers). Dorthin schickt ein PC Daten, wenn das Ziel außerhalb des eigenen Netzwerks liegt. |
| **MAC-Adresse** | Netzwerk | Die weltweit einmalige, fest in die Netzwerkkarte eingebrannte Hardware-Adresse (48 Bit, Schicht 2). |
| **Domain** | Netzwerk | Der lesbare Name einer Website oder eines Servers im Internet (z. B. `example.com`), den sich Menschen leicht merken können. |
| **DNS (Domain Name System)** | Netzwerk | Das "Telefonbuch" des Internets. Übersetzt lesbare Domain-Namen (z. B. `google.de`) in die zugehörigen IP-Adressen. |
| **DHCP** | Netzwerk | Ein automatischer Dienst im Netzwerk, der angeschlossenen Geräten eigenständig eine freie IP-Adresse samt Netzwerkkonfiguration zuweist. |
| **OSI-Schichtenmodell** | Netzwerk | Ein standardisiertes Schichtenmodell mit 7 Ebenen, das beschreibt, wie Datenübertragung in Netzwerken theoretisch abläuft. |
| **TCP** | Netzwerk | Verbindungsorientiertes Übertragungsprotokoll (Schicht 4): Garantiert, dass Daten fehlerfrei, vollständig und in richtiger Reihenfolge ankommen. |
| **UDP** | Netzwerk | Verbindungsloses Übertragungsprotokoll (Schicht 4): Sendet Daten extrem schnell ohne Rückmeldung raus (ideal für Livestreams oder Online-Spiele). |
| **HTTP / HTTPS** | Netzwerk | Protokolle zum Laden von Webseiten. **HTTP**: Unverschlüsselt. **HTTPS**: Sicher und verschlüsselt (mit TLS/SSL abgesichert). |
| **FTP / SFTP** | Netzwerk | Protokolle zur Übertragung von Dateien über ein Netzwerk (SFTP ist die sichere, verschlüsselte Variante). |
| **SMTP / IMAP / POP3** | Netzwerk | E-Mail-Protokolle: SMTP sendet E-Mails ab; IMAP verwaltet sie auf dem Server; POP3 lädt sie vom Server herunter. |
| **Protokoll** | Netzwerk | Eine feste Vereinbarung oder "Regelsprache", nach der sich zwei Systeme unterhalten, damit sie einander verstehen. |
| **Ping / Traceroute** | Netzwerk / Diagnose | Diagnose-Befehle: `ping` prüft Erreichbarkeit (per ICMP); `traceroute` zeigt den Weg der Datenpakete über Router hinweg. |
| **Firewall** | IT-Sicherheit | Ein digitaler Filter am Netzwerkeingang. Prüft ein- und ausgehenden Datenverkehr anhand von Regeln und blockiert unerwünschte Zugriffe. |
| **TOM (Technisch-Organisatorische Maßnahmen)** | IT-Sicherheit / Datenschutz | Konkrete Vorschriften und Vorkehrungen (z. B. Passwörter, Zutrittskontrolle, Rechtevergabe), um Daten nach DSGVO zu schützen. |
| **Backup / Datensicherung** | IT-Sicherheit | Das Erstellen von Sicherheitskopien wichtiger Daten zur Wiederherstellung nach Verlust (z. B. Großvater-Vater-Sohn-Prinzip). |
| **Symmetrische Verschlüsselung** | IT-Sicherheit | Ein Verfahren, bei dem Sender und Empfänger denselben geheimen Schlüssel zum Ver- und Entschlüsseln nutzen. |
| **Asymmetrische Verschlüsselung** | IT-Sicherheit | Ein Verfahren mit Schlüsselpaar: Ein öffentlicher Schlüssel (Public Key) verschlüsselt, nur der private Schlüssel (Private Key) entschlüsselt. |
| **Hybride Verschlüsselung** | IT-Sicherheit | Kombination aus symmetrischer und asymmetrischer Verschlüsselung (z. B. bei HTTPS genutzt, da schnell und sicher). |
| **Hash-Verfahren (Hashing)** | IT-Sicherheit | Mathematische Einweg-Funktion, die Daten in eine feste Zeichenkette (Hashwert) umwandelt, um Manipulationen zu erkennen. |
| **Digitale Signatur** | IT-Sicherheit | Eine elektronische Unterschrift, die Echtheit (Authentizität) und Unversehrtheit (Integrität) einer Nachricht oder Software garantiert. |
| **Schutzziele (CIA-Dreieck)** | IT-Sicherheit | Die 3 Grundpfeiler: **C**onfidentiality (Vertraulichkeit), **I**ntegrity (Integrität/Unversehrtheit), **A**vailability (Verfügbarkeit). |
| **Virtuelle Maschine (VM)** | Betriebssysteme | Ein "Computer im Computer". Eine Software simuliert einen eigenständigen Rechner mit eigenem Betriebssystem. |
| **Container (z. B. Docker)** | Betriebssysteme | Leichtgewichtige Virtualisierung: Teilt sich den Kernel des Host-Betriebssystems, läuft aber isoliert und startet sehr schnell. |
| **Hypervisor** | Betriebssysteme | Steuerungs-Software, die VMs verwaltet und Hardware-Ressourcen aufteilt (Typ 1 direkt auf Hardware, Typ 2 auf Betriebssystem). |
| **Prozess** | Betriebssysteme | Ein aktiv laufendes Programm auf dem Computer mitsamt eigenem Speicherbereich. |
| **Thread** | Betriebssysteme | Ein Ausführungsstrang innerhalb eines Prozesses; mehrere Threads teilen sich den Speicherbereich des Prozesses. |
| **Datenbank** | Datenbanken | Ein strukturiertes elektronisches System zur geordneten, dauerhaften und sicheren Speicherung großer Datenmengen. |
| **Redundanz** | Datenbanken / IT | Mehrfaches Vorhandensein derselben Information. In Datenbanken unerwünscht (Normalisierung); in Hardware gewollt für Ausfallsicherheit. |
| **ERM (Entity-Relationship-Modell)** | Datenbanken | Grafischer Entwurf für eine Datenbank, der zeigt, welche Entitäten (Tabellen) existieren und wie sie miteinander verknüpft sind. |
| **Normalisierung** | Datenbanken | Schrittweises Aufteilen und Bereinigen von Tabellen nach festen Regeln, um Redundanzen zu vermeiden (1., 2., 3. Normalform). |
| **Primärschlüssel (Primary Key)** | Datenbanken | Eindeutiges Erkennungsmerkmal für genau eine Zeile in einer Tabelle (z. B. Kundennummer, darf nicht doppelt oder leer sein). |
| **Fremdschlüssel (Foreign Key)** | Datenbanken | Ein Verweis auf den Primärschlüssel einer anderen Tabelle, um Beziehungen zwischen Tabellen herzustellen. |
| **SQL** | Datenbanken | Standardisierte Abfragesprache (Structured Query Language), mit der relationale Datenbanken gesteuert und abgefragt werden. |
| **UML (Unified Modeling Language)** | Softwareentwicklung | Standardisierte grafische Modellierungssprache für Software-Systeme (z. B. Klassendiagramm, Aktivitätsdiagramm, Use-Case-Diagramm). |
| **Struktogramm / Nassi-Shneiderman** | Softwareentwicklung | Flussdiagramm in Kastenform zur grafischen Darstellung der Programmlogik (Schleifen, Verzweigungen). |
| **Verifikation** | Qualitätssicherung | *"Haben wir das System richtig gebaut?"* – Prüft, ob das Produkt exakt nach den technischen Spezifikationen umgesetzt wurde. |
| **Validierung** | Qualitätssicherung | *"Haben wir das richtige System gebaut?"* – Prüft, ob das Produkt im Alltag den echten Nutzen für den Anwender erfüllt. |
| **Statische Prüfverfahren** | Qualitätssicherung | Prüfung von Dokumenten oder Code ohne Programmausführung (z. B. Review, Walkthrough, Inspektion, statische Codeanalyse). |
| **Dynamische Prüfverfahren** | Qualitätssicherung | Prüfung des Systems während es läuft und in einer Testumgebung ausgeführt wird (z. B. Funktionstest, Lasttest). |
| **Reviews / Walkthroughs / Inspektionen** | Qualitätssicherung | Statische Prüfmethoden: Vom gemeinsamen Durchlesen (Review) über Autorendurchgänge (Walkthrough) bis zur formellen Prüfung (Inspektion). |
| **Statische Codeanalyse** | Qualitätssicherung | Ein automatisiertes Software-Tool scannt den Quellcode nach Fehlern oder schlechtem Stil, ohne den Code zu starten. |
| **Funktionstest** | Qualitätssicherung | Ein Test, der prüft, ob eine konkrete Funktion (z. B. ein Login-Button) fehlerfrei das tut, was sie soll. |
| **Last- & Performancetest** | Qualitätssicherung | Prüft die Reaktionsgeschwindigkeit und Stabilität eines Systems, wenn viele Nutzer gleichzeitig darauf zugreifen. |
| **Sicherheitstest** | Qualitätssicherung | Gezieltes Suchen nach Schwachstellen, um zu testen, ob das System gegen Angriffe geschützt ist. |
| **Schreibtischtest** | Qualitätssicherung | Manueller "Trockenlauf" eines Algorithmus oder Codes mit Stift und Papier, um Logikfehler nachzuvollziehen. |
| **Framework** | Projekt / Software | Ein vorgefertigtes, strukturiertes Gerüst aus Werkzeugen und Regeln, auf dem man aufbauen kann, statt alles neu zu erfinden. |
| **Algorithmus** | Softwareentwicklung | Schritt-für-Schritt-Anleitung zur Problemlösung oder Datenverarbeitung in Mathematik und Informatik. |
| **Abbildung** | Mathematik | Mathematische Funktion, die Elementen einer Definitionsmenge Elemente einer Wertemenge zuordnet. |
| **Active Directory** | Betriebssysteme / Server | LDAP-basierter Verzeichnisdienst von Microsoft (Windows Server) zur zentralen Verwaltung von Nutzern, Gruppen und Ressourcen. |
| **ADSL** | Netzwerk | Asymmetric Digital Subscriber Line – DSL-Variante mit höherer Download- als Upload-Rate. |
| **Adware** | IT-Sicherheit | Kostenlose Software, die durch Einblenden von Werbebannern finanziert wird (teilweise mit Spyware-Funktionen). |
| **AGP** | Hardware | Accelerated Graphics Port – älterer Grafik-Steckplatz auf dem Mainboard, heute durch PCI Express ersetzt. |
| **Akzessor** | Softwareentwicklung | Methode, die gesteuerten Lese- oder Schreibzugriff auf Attribute eines Objekts ermöglicht. |
| **ALU** | Hardware | Arithmetic-Logical Unit – Recheneinheit eines Mikroprozessors für arithmetische und logische Operationen. |
| **Android** | Betriebssysteme | Linux-basiertes Betriebssystem von Google für Smartphones, Tablets und andere Mobilgeräte. |
| **ANSI** | Grundlagen / Standards | American National Standards Institute – US-Normungsorganisation (entspricht in etwa dem DIN). |
| **APFS** | Betriebssysteme | Apple File System – Standard-Dateisystem für aktuelle macOS-Versionen. |
| **API** | Softwareentwicklung | Application Programming Interface – Programmierschnittstelle, über die Software Funktionen eines Systems nutzt. |
| **App** | Software | Kurzform für Application / Anwendungsprogramm, vor allem für Mobilgeräte, zunehmend auch für Desktop-Programme genutzt. |
| **Application Server** | Server / Architektur | Anwendungsserver: Serversoftware, die eine Laufzeit- und Ausführungsumgebung für verteilte Anwendungen bereitstellt. |
| **ARP** | Netzwerk | Address Resolution Protocol – löst im lokalen Netzwerk bekannte IP-Adressen in die zugehörigen MAC-Adressen auf. |
| **ARPA / ARPANET** | Netzwerk | Agentur des US-Verteidigungsministeriums bzw. das 1969 gestartete Vorgängernetzwerk des heutigen Internets. |
| **Array** | Programmierung | Datenstruktur / Variable, die mehrere über einen Index ansprechbare Werte speichert (auch assoziatives Array / Hash). |
| **ASCII** | Grundlagen / Datenformate | Früher weitverbreiteter 7-Bit-Zeichensatz (128 Zeichen) für Buchstaben, Ziffern, Satzzeichen und Steuerzeichen. |
| **ASCII-/Binärmodus** | Netzwerk / Protokolle | Übertragungsmodi (z. B. bei FTP): ASCII wandelt Zeilenumbrüche zielsystemabhängig um, Binärmodus überträgt Daten unverändert. |
| **ASP.NET** | Webentwicklung | Microsoft-Technologie für dynamische Webseiten und Webanwendungen auf Basis des .NET-Frameworks. |
| **Assembler** | Programmierung | Menschenlesbare Kürzelsprache (Mnemonics) für Maschinensprache sowie das Programm, das daraus Maschinencode erzeugt. |
| **Ausdruck** | Programmierung / Mathematik | Verknüpfung aus Konstanten, Variablen, Operatoren und Funktionsaufrufen, die zu einem Wert ausgewertet wird. |
| **Aussage** | Mathematik / Logik | Logischer Satz (oder Gleichung/Ungleichung), der eindeutig wahr oder eindeutig falsch ist. |
| **Autonomes System (AS)** | Netzwerk | Zusammenhängendes Netzwerk / Teilnetzwerk unter einheitlicher Routing-Verwaltung (internes vs. externes Routing). |
| **Backdoor** | IT-Sicherheit | Hintertür, über die ein Angreifer heimlich auf ein System zugreifen kann (oft über Trojaner installiert). |
| **Baum** | Algorithmen & Datenstrukturen | Hierarchische Datenstruktur aus Knoten mit höchstens einem Vorgänger (Wurzel hat keinen) und beliebig vielen Nachfolgern. |
| **Bedingungserfüllungsproblem** | Algorithmen & Datenstrukturen | Such-/Optimierungsproblem, bei dem Variablen Werte so zugewiesen werden, dass alle Bedingungen erfüllt sind (z. B. Sudoku). |
| **Berechenbarkeit** | Theoretische Informatik | Legt fest, ob für ein Problem überhaupt ein Algorithmus existiert, der in endlicher Zeit eine Lösung liefert. |
| **Berkeley Socket API** | Netzwerk / Programmierung | Programmierschnittstelle (ursprünglich aus BSD-Unix) für TCP/IP-Netzwerkkommunikation. |
| **Bezeichner** | Programmierung | Name für eine Variable, Funktion, Klasse oder Methode im Quellcode. |
| **BGP** | Netzwerk | Border Gateway Protocol – wichtiges Routing-Protokoll für den Datenaustausch zwischen autonomen Systemen im Internet. |
| **Big-Endian-Architektur** | Hardware / Architektur | Speicherreihenfolge, bei der das höchstwertige Byte (MSB) an der niedrigsten Speicheradresse liegt (Gegenteil: Little-Endian). |
| **Binärbaum** | Algorithmen & Datenstrukturen | Baumstruktur, bei der jeder Knoten höchstens zwei Kindknoten (Nachfolger) besitzt. |
| **Binäre Suche** | Algorithmen & Datenstrukturen | Schnelles Suchverfahren auf sortierten Datenmengen durch wiederholtes Halbieren des Suchbereichs. |
| **Binary Coded Decimals (BCD)** | Grundlagen / Datenformate | Codierung von Dezimalziffern, bei der jede einzelne Ziffer (0–9) in 4 Bit binär dargestellt wird. |
| **Blue Book** | Hardware / Medien | Standard für Mixed-Mode-CDs (Audio- und Datentracks). |
| **Bluetooth** | Netzwerk / Hardware | Funkstandard für Verbindungen über kurze Distanzen zwischen Geräten wie Smartphones, Headsets oder Tastaturen. |
| **Boolesche Algebra** | Mathematik / Logik | Von George Boole entwickelte Algebra der Wahrheitswerte (wahr/falsch bzw. 1/0) und logischen Verknüpfungen. |
| **BPMN** | Geschäftsprozessanalyse | Business Process Model and Notation – Standard zur grafischen Modellierung von Geschäftsprozessen. |
| **Breitensuche** | Algorithmen & Datenstrukturen | Suchverfahren in Graphen/Bäumen, das Knoten schichtweise bzw. nach wachsender Entfernung vom Startknoten untersucht. |
| **Bridge** | Netzwerk | Netzwerkgerät zur Verbindung von Segmenten auf Schicht 2 (früher oft als Erweiterung von Hubs genutzt). |
| **Brute-Force-Attacke** | IT-Sicherheit | Angriffsmethode, bei der Passwörter oder Schlüssel durch systematisches Ausprobieren aller Kombinationen ermittelt werden. |
| **BSD** | Betriebssysteme | Berkeley Software Distribution – eine der beiden Hauptlinien von Unix (entwickelt an der UC Berkeley). |
| **Bus Mastering** | Hardware | Technik, bei der Bus-Teilnehmer direkt Daten mit dem Arbeitsspeicher austauschen können, ohne die CPU dauerhaft zu belasten. |
| **C / C++ / C#** | Programmierung | Verbreitete Programmiersprachen: C (imperativ, Unix-Basis), C++ (objektorientierte Erweiterung), C# (Microsoft/.NET). |
| **C-Standardbibliothek** | Programmierung | Plattformübergreifende Standardbibliothek von Funktionen für in C geschriebene Programme. |
| **Callback-Methode** | Programmierung | Methode/Funktion, die einem anderen Programm oder Modul übergeben wird, um bei einem Ereignis zurückgerufen zu werden. |
| **CAPTCHA** | IT-Sicherheit / Web | Test zur Unterscheidung von Menschen und automatisierten Bots (z. B. verzerrte Zeichen oder Bildauswahl). |
| **CGI** | Webentwicklung | Common Gateway Interface – älterer Standard zur dynamischen Generierung von Webinhalten durch externe Programme. |
| **Child-Prozess** | Betriebssysteme | Prozess, der von einem anderen Prozess (Parent-Prozess) erzeugt wurde. |
| **CIDR-Adressierung** | Netzwerk | Classless Inter-Domain Routing – flexible IP-Adressierung mit variabler Netz-/Host-Trennung über Präfixlänge (z. B. `/24`). |
| **Cloud Computing** | Netzwerk / Infrastruktur | Bedarfsabhängige Bereitstellung von IT-Ressourcen (Rechenleistung, Speicher, Dienste) über ein Netzwerk/Internet. |
| **Clustering** | Datenanalyse / ML | Verfahren des unüberwachten Lernens, das ähnliche Datensätze zu Gruppen (Clustern) zusammenfasst. |
| **Cocoa** | Programmierung / macOS | API für die Entwicklung grafischer Anwendungen unter macOS. |
| **Cookies** | Web / IT-Sicherheit | Kleine Datenpakete, die der Browser im Auftrag eines Webservers speichert und bei weiteren Anfragen mitsendet. |
| **CSMA/CA** | Netzwerk | Carrier Sense Multiple Access / Collision Avoidance – Zugangsverfahren (u. a. bei WLAN) zur Kollisionsvermeidung. |
| **CSMA/CD** | Netzwerk | Carrier Sense Multiple Access / Collision Detection – Zugangsverfahren (klassisch bei Ethernet) zur Kollisionserkennung. |
| **CSS** | Webentwicklung | Cascading Style Sheets – Stylesheet-Sprache zur Gestaltung und Layout-Definition von HTML-/Webdokumenten. |
| **CUPS** | Betriebssysteme | Common Unix Printing System – Drucksystem für Unix- und Linux-Systeme. |
| **Daemon** | Betriebssysteme | Hintergrundprozess unter Unix/Linux, der dauerhaft Dienste bereitstellt (entspricht grob einem Windows-Dienst). |
| **Datagramm** | Netzwerk | Datenpaket eines verbindungslosen Übertragungsprotokolls (z. B. IP oder UDP). |
| **Datenstruktur** | Algorithmen & Datenstrukturen | Strukturierte Art der Organisation und Speicherung von Daten (z. B. Liste, Baum, Graph) für effiziente Algorithmen. |
| **Deadlock** | Betriebssysteme / Programmierung | Verklemmung: Zwei oder mehr Prozesse blockieren sich gegenseitig, weil jeder auf Ressourcen wartet, die der andere hält. |
| **Deklaration** | Programmierung | Bekanntmachung einer Variable, Funktion oder Klasse mit Name und Typ gegenüber dem Compiler/Interpreter. |
| **De-Morgan-Theorem** | Mathematik / Logik | Rechenregeln zur Umformung negierter UND-/ODER-Verknüpfungen: `¬(A ∧ B) ≡ ¬A ∨ ¬B` und `¬(A ∨ B) ≡ ¬A ∧ ¬B`. |
| **Deep Learning** | Datenanalyse / ML | Teilbereich des Machine Learning mit mehrschichtigen künstlichen neuronalen Netzen. |
| **Denial-of-Service-Angriff** | IT-Sicherheit | Angriff mit dem Ziel, einen Dienst oder ein System durch Überlastung oder gezielte Fehler unzugänglich zu machen. |
| **Deployment** | Software-Engineering / Betrieb | Bereitstellung und Einrichtung einer Software oder eines Dienstes in einer Ziel- bzw. Produktivumgebung. |
| **DHTML** | Webentwicklung | Dynamic HTML – Kombination aus HTML, CSS und JavaScript zur dynamischen Veränderung von Webseiten im Browser. |
| **DIN** | Grundlagen / Standards | Deutsches Institut für Normung – erstellt Normen und Standards in Deutschland (z. B. DIN-Papierformate). |
| **Disc-at-once** | Hardware / Medien | Brennverfahren, bei dem eine Audio-CD ohne Unterbrechung in einem Zug geschrieben wird. |
| **DMA-Kanal** | Hardware | Direct Memory Access – direkter Datenzugriff zwischen Hardwarekomponenten und Arbeitsspeicher ohne ständige CPU-Beteiligung. |
| **DOM** | Webentwicklung / XML | Document Object Model – standardisierte Baumstruktur für HTML- und XML-Dokumente, die per Skript verändert werden kann. |
| **DoubleWord (DWord)** | Grundlagen / Hardware | Einheit bzw. Datenbreite von 32 Bit (4 Byte bzw. 2 Words). |
| **DSL** | Netzwerk | Digital Subscriber Line – Technik zur schnellen Datenübertragung über bestehende Telefon-Kupferleitungen. |
| **DTD** | XML / Datenformate | Document Type Definition – älteres Schema zur Festlegung der Struktur und erlaubten Elemente von SGML-/XML-Dokumenten. |
| **Eclipse** | Softwareentwicklung | Verbreitete, durch Plugins erweiterbare integrierte Entwicklungsumgebung (IDE), ursprünglich für Java entwickelt. |
| **Ecma** | Grundlagen / Standards | Standardisierungsorganisation (u. a. bekannt für ECMA-262 / ECMAScript als Basis von JavaScript). |
| **EIDE** | Hardware | Enhanced Integrated Drive Electronics – älterer Standard für interne Laufwerke (heute weitgehend durch SATA abgelöst). |
| **Eingabeaufforderung** | Betriebssysteme | Textbasierte Kommandozeile (Prompt), in der Befehle eingegeben und ausgeführt werden. |
| **Endlicher Automat** | Theoretische Informatik | Einfaches Zustandsmodell mit endlicher Anzahl an Zuständen und Übergängen (weniger mächtig als eine Turingmaschine). |
| **Enterprise-Anwendung** | Software-Engineering | Umfangreiche, oft verteilte Unternehmensanwendung zur Unterstützung von Geschäftsprozessen. |
| **Entwicklungsumgebung (IDE)** | Softwareentwicklung | Integrated Development Environment – Softwarepaket mit Editor, Compiler/Debugger und Hilfswerkzeugen für Programmierer. |
| **Escape-Sequenz** | Programmierung | Zeichenfolge mit Escape-Zeichen (meist `\`), um Sonder- oder Steuerzeichen wie Zeilenumbrüche (`\n`) darzustellen. |
| **Ethernet** | Netzwerk | Wichtigster Standard für lokale Netzwerke (LAN), meist mit CSMA/CD bzw. Switched Ethernet und Twisted-Pair- oder Glasfaserkabeln. |
| **ext4** | Betriebssysteme | Häufig genutztes Standard-Dateisystem unter Linux (Nachfolger von ext3). |
| **Ereignisgesteuerte Prozessketten (EPK)** | Geschäftsprozessanalyse | Diagrammnotation zur Darstellung und Modellierung von Geschäftsprozessen anhand von Ereignissen und Funktionen. |
| **Extreme Programming (XP)** | Software-Engineering | Agiles Vorgehensmodell mit Fokus auf Programmierpraktiken wie Pair Programming, Tests und kurzen Release-Zyklen. |
| **FAT** | Betriebssysteme | File Allocation Table – älteres Dateisystem (z. B. FAT32), häufig noch auf USB-Sticks oder Speicherkarten anzutreffen. |
| **FIFO** | Algorithmen & Datenstrukturen | First In, First Out – Prinzip einer Warteschlange (Queue): Was zuerst hineinkommt, wird zuerst entnommen. |
| **FireWire** | Hardware | Serieller Schnittstellenstandard (IEEE 1394), früher u. a. für Video- und externe Speicherhardware genutzt. |
| **Fließkommazahl** | Grundlagen / Mathematik | Gleitkommazahl – Zahlendarstellung mit Mantisse und Exponent, geeignet für sehr große oder sehr kleine Werte mit Nachkommastellen. |
| **Funktion** | Programmierung / Mathematik | Mathematische Zuordnungsvorschrift bzw. in der Programmierung ein benannter, wiederverwendbarer Codeblock. |
| **GAN** | Netzwerk | Global Area Network – weltumspannendes Netzwerk (das bekannteste Beispiel ist das Internet). |
| **Geschäftsprozess** | Geschäftsprozessanalyse | Wiederkehrende Abfolge von Aktivitäten/Aufgaben in einem Unternehmen, die ein Ergebnis bzw. eine Leistung erzeugt. |
| **Grafische Benutzeroberfläche (GUI)** | Betriebssysteme / UI | Graphical User Interface – Bedienung eines Systems über Fenster, Symbole, Menüs und Zeigegeräte wie Maus oder Touchscreen. |
| **Graph** | Algorithmen & Datenstrukturen | Datenstruktur aus Knoten und Kanten zur Modellierung von Netzwerken, Beziehungen oder Wegen. |
| **Green Book** | Hardware / Medien | Standard für CD-i (Compact Disc Interactive). |
| **Halteproblem** | Theoretische Informatik | Von Alan Turing bewiesenes Problem, dass kein allgemeiner Algorithmus für jedes beliebige Programm vorhersagen kann, ob es anhält. |
| **Hybrid-CD** | Hardware / Medien | Datenträger mit unterschiedlichen Dateisystem-Partitionen (z. B. ISO 9660 für Windows und HFS für macOS). |
| **Hypertext** | Web | Text mit Verweisen (Hyperlinks), über die direkt zu anderen Stellen oder Dokumenten gesprungen werden kann. |
| **I/O-Basisadresse** | Hardware | Speicher- bzw. Adressressource, über die die CPU mit einem bestimmten Hardwaregerät kommuniziert. |
| **IANA** | Netzwerk | Internet Assigned Numbers Authority – zentrale Stelle zur Koordination von IP-Adressen, Ports und Protokollparametern. |
| **ICMP** | Netzwerk | Internet Control Message Protocol – Protokoll für Steuer- und Fehlermeldungen im IP-Netzwerk (bekannt durch `ping`). |
| **IEEE** | Grundlagen / Standards | Institute of Electrical and Electronics Engineers – internationale Organisation für Technikstandards (z. B. IEEE 802 für Netzwerke/WLAN). |
| **Industrie 4.0** | Geschäftsprozessanalyse / IT | Starke Vernetzung, Automatisierung und Digitalisierung industrieller Produktions- und Logistikprozesse. |
| **Informierte Suche** | Algorithmen & Datenstrukturen | Suchverfahren, das mithilfe einer Heuristik (Zusatzwissen über das Ziel) gezielter sucht als eine uninformierte Suche. |
| **Integer** | Programmierung | Datentyp für ganze Zahlen (positiv, negativ, null). |
| **Intrusion Detection System (IDS)** | IT-Sicherheit | System, das Netzwerk- oder Systemaktivitäten auf verdächtige Muster und Angriffe überwacht und Alarm schlägt. |
| **iOS** | Betriebssysteme | Betriebssystem von Apple für iPhone und iPad. |
| **IrDA** | Hardware / Netzwerk | Standard für drahtlose Datenübertragung über Infrarotlicht auf kurze Distanz. |
| **IRQ** | Hardware | Interrupt Request – Signalweg/Ressource, über die ein Gerät die CPU unterbricht, um Aufmerksamkeit anzufordern. |
| **ISDN** | Netzwerk | Integrated Services Digital Network – älterer digitaler Telefon- und Datenübertragungsstandard (u. a. mit 64-kbit/s-B-Kanälen). |
| **ISO** | Grundlagen / Standards | International Organization for Standardization – internationale Normungsorganisation (z. B. ISO 9660 für CD-ROMs). |
| **Java** | Programmierung | Objektorientierte, weitgehend plattformunabhängige Programmiersprache, deren Bytecode in der Java Virtual Machine (JVM) läuft. |
| **JavaScript** | Webentwicklung / Programmierung | Skriptsprache, die vor allem im Browser für interaktive und dynamische Webseiten eingesetzt wird (auch serverseitig möglich). |
| **JDBC** | Datenbanken / Programmierung | Java Database Connectivity – standardisierte API für den Datenbankzugriff aus Java-Programmen. |
| **Joliet** | Hardware / Medien | Erweiterung des ISO-9660-Dateisystems für längere Dateinamen unter Windows. |
| **JSON** | Datenformate / Web | JavaScript Object Notation – leichtgewichtiges, textbasiertes Format zum strukturierten Datenaustausch (häufig bei Web-APIs). |
| **JUnit** | Softwareentwicklung | Framework zum Schreiben und Ausführen automatisierter Unit-Tests in Java. |
| **KDE** | Betriebssysteme | Desktop-Umgebung für Unix- und Linux-Systeme. |
| **Koaxialkabel** | Netzwerk / Hardware | Kabeltyp mit Innenleiter, Isolierung, Abschirmung und Außenmantel. |
| **Kommandozeile / Konsole** | Betriebssysteme | Textbasierte Benutzerschnittstelle (Terminal), über die Befehle eingetippt und ausgeführt werden. |
| **Komplexität** | Algorithmen & Datenstrukturen | Maß für den Ressourcenbedarf (insbesondere Laufzeit bzw. Speicher) eines Algorithmus in Abhängigkeit von der Eingabegröße. |
| **Kostenfunktion (Verlustfunktion)** | Datenanalyse / ML | Loss Function, die im Machine Learning misst, wie stark Vorhersagen vom tatsächlichen Zielwert abweichen. |
| **Künstliche Intelligenz (KI)** | Datenanalyse / ML | Teilgebiet der Informatik, das Systeme entwickelt, die Aufgaben lösen, für die typischerweise menschliche Intelligenz nötig wäre. |
| **Künstliches neuronales Netz** | Datenanalyse / ML | Netzwerk aus vernetzten künstlichen Neuronen in Schichten, das Muster lernt und für Klassifikation oder Regression genutzt wird. |
| **LAMP-System** | Webentwicklung / Server | Software-Stack aus Linux, Apache, MySQL/MariaDB und PHP/Perl/Python für Webanwendungen. |
| **LaTeX** | Datenformate / Text | Textsatzsystem auf Basis von TeX, besonders verbreitet für wissenschaftliche Texte und komplexe Formeln. |
| **LCD** | Hardware | Liquid Crystal Display – Anzeigetechnik mit Flüssigkristallen (z. B. für Monitore und Displays). |
| **LDAP** | Netzwerk / Server | Lightweight Directory Access Protocol – Protokoll für den Zugriff auf Verzeichnisdienste (z. B. Nutzer- und Gruppenverzeichnisse). |
| **LED-Drucker** | Hardware | Druckervariante ähnlich dem Laserdrucker, bei der die Belichtung der Trommel über eine LED-Leiste erfolgt. |
| **LIFO** | Algorithmen & Datenstrukturen | Last In, First Out – Prinzip eines Stapelspeichers (Stack): Das zuletzt abgelegte Element wird zuerst entnommen. |
| **Lineare Suche** | Algorithmen & Datenstrukturen | Einfache Suche, bei der Elemente einer Liste nacheinander bis zum Treffer oder Ende geprüft werden. |
| **Literal** | Programmierung | Direkt im Quellcode notierter fester Wert (z. B. eine Zahl oder Zeichenkette). |
| **Little-Endian-Architektur** | Hardware / Architektur | Speicherreihenfolge, bei der das niederwertigste Byte (LSB) an der niedrigsten Adresse liegt (Gegenteil: Big-Endian). |
| **Log-in** | Betriebssysteme / IT-Sicherheit | Anmeldung eines Benutzers an einem System oder Dienst. |
| **Machine Learning** | Datenanalyse / ML | Maschinelles Lernen – Verfahren, bei denen Modelle aus Trainingsdaten Muster lernen statt jede Regel explizit auszuprogrammieren. |
| **MIDI** | Hardware / Medien | Standardprotokoll für den Austausch von Steuerdaten zwischen elektronischen Musikinstrumenten und Computern. |
| **MIME** | Netzwerk / Datenformate | Standard zur Kennzeichnung von Inhaltstypen (z. B. bei E-Mails und HTTP-Antworten wie `text/html` oder `application/json`). |
| **MMU** | Hardware | Memory Management Unit – Einheit für Speicherverwaltung und Adressübersetzung (virtueller zu physischem Speicher). |
| **Mounten** | Betriebssysteme | Einbinden eines Dateisystems bzw. Datenträgers in den Verzeichnisbaum des Betriebssystems. |
| **MP3** | Medien / Datenformate | Verbreitetes verlustbehaftetes Audiokompressionsverfahren, das psychoakustische Eigenschaften des Gehörs nutzt. |
| **MPEG** | Medien / Datenformate | Standards und Formate (z. B. MPEG-2, MPEG-4) zur Komprimierung und Speicherung von Video- und Multimediadaten. |
| **MTU** | Netzwerk | Maximum Transmission Unit – maximale Nutzdatengröße eines Pakets, das über eine Verbindung ohne Fragmentierung übertragen werden kann. |
| **Multiparadigmensprache** | Programmierung | Programmiersprache, die mehrere Programmierparadigmen unterstützt (z. B. objektorientiert, funktional und imperativ). |
| **NAT** | Netzwerk | Network Address Translation – Übersetzung von IP-Adressen (häufig privater LAN-Adressen in eine öffentliche WAN-Adresse) durch Router. |
| **.NET** | Programmierung | Software-Framework von Microsoft mit Laufzeitumgebung (CLR) und Klassenbibliotheken für verschiedene Sprachen (wie C#). |
| **Netbeans** | Softwareentwicklung | Freie integrierte Entwicklungsumgebung (IDE), unter anderem für Java. |
| **NFS** | Netzwerk / Betriebssysteme | Network File System – Protokoll zum Einbinden entfernter Verzeichnisse über das Netzwerk (vor allem unter Unix/Linux). |
| **NNTP** | Netzwerk | Network News Transfer Protocol – Protokoll zur Verteilung und zum Abruf von Usenet-/Newsgroup-Artikeln. |
| **NoSQL-Datenbank** | Datenbanken | Nicht-relationale Datenbank (z. B. dokumenten-, key-value- oder graphbasiert), oft ohne starres Tabellenschema wie CouchDB. |
| **NTFS** | Betriebssysteme | New Technology File System – Standard-Dateisystem für Windows-Systeme mit Berechtigungen, Journaling und Komprimierung. |
| **Nyquist-Theorem (Shannon-Theorem)** | Grundlagen / Medien | Abtasttheorem: Zur verlustfreien Rekonstruktion eines Signals muss die Sampling-Rate mindestens doppelt so hoch sein wie die höchste Frequenz. |
| **O-Notation** | Algorithmen & Datenstrukturen | Big-O-Notation zur Beschreibung des asymptotischen Wachstums (z. B. Laufzeit) eines Algorithmus für große Eingaben `N`. |
| **Objektorientierung** | Programmierung | Programmierparadigma, das Daten und darauf operierende Methoden in Objekten bzw. Klassen kapselt. |
| **ODBC** | Datenbanken / Programmierung | Open Database Connectivity – Schnittstellenstandard zum einheitlichen Zugriff auf Datenbanken. |
| **Orange Book** | Hardware / Medien | Standard für wiederbeschreibbare bzw. beschreibbare CD-Formate (CD-R / CD-RW). |
| **OSPF** | Netzwerk | Open Shortest Path First – Link-State-Routing-Protokoll für interne Netzwerke (IGP). |
| **Parent-Prozess** | Betriebssysteme | Elternprozess, der einen anderen (Child-)Prozess gestartet hat. |
| **PCI / PCI Express (PCIe)** | Hardware | Erweiterungsbus für Steckkarten auf dem Mainboard (PCI parallel/älter; PCIe moderner serieller Punkt-zu-Punkt-Standard). |
| **PDF** | Datenformate | Portable Document Format – plattformunabhängiges Dokumentformat für layouttreue Darstellung und Druck. |
| **Perl** | Programmierung | Skriptsprache, besonders bekannt für Textverarbeitung, reguläre Ausdrücke und Systemadministration. |
| **PGP** | IT-Sicherheit | Pretty Good Privacy – Verfahren und Software zur Verschlüsselung und digitalen Signatur (u. a. für E-Mails). |
| **Phishing** | IT-Sicherheit | Sozialer Täuschungsversuch (oft per gefälschter E-Mail oder Website), um Zugangsdaten oder sensible Informationen abzugreifen. |
| **PHP / PHPUnit** | Webentwicklung / Programmierung | PHP ist eine weit verbreitete serverseitige Web-Skriptsprache; PHPUnit ist das zugehörige Framework für Unit-Tests. |
| **Pipe** | Betriebssysteme / Shell | Weiterleitung der Ausgabe eines Programms als Eingabe an ein anderes Programm. |
| **Plug-and-play** | Hardware / Betriebssysteme | Automatische Erkennung und Konfiguration angeschlossener Hardware durch das Betriebssystem. |
| **POSIX** | Betriebssysteme | Standardfamilie für Schnittstellen und Verhalten von Unix-ähnlichen Betriebssystemen. |
| **PostScript** | Datenformate / Druck | Seitenbeschreibungssprache (u. a. von Adobe) für Drucker und Ausgabesysteme. |
| **PPP** | Netzwerk | Point-to-Point Protocol – Protokoll für Punkt-zu-Punkt-Verbindungen, häufig über Wähl- oder serielle Leitungen. |
| **Prädikatenlogik** | Mathematik / Logik | Erweiterung der Aussagenlogik um Prädikate, Variablen und Quantoren (All- und Existenzquantor). |
| **Prompt** | Betriebssysteme | Eingabeaufforderung in einer Shell/Konsole, die signalisiert, dass Befehle entgegengenommen werden. |
| **Punkt (pt)** | Grundlagen / Layout | Typografische Maßeinheit für Schriftgrößen (`1 pt = 1/72 Inch` im DTP). |
| **Python** | Programmierung | Vielseitige, gut lesbare Skript- und Multiparadigmensprache mit umfangreicher Standardbibliothek. |
| **Queue** | Algorithmen & Datenstrukturen | Warteschlange nach dem FIFO-Prinzip (First In, First Out). |
| **QuickSort** | Algorithmen & Datenstrukturen | Schneller, meist rekursiv arbeitender Sortieralgorithmus nach dem Teile-und-herrsche-Prinzip. |
| **Race Condition** | Betriebssysteme / Programmierung | Wettlaufsituation: Das Ergebnis nebenläufiger Zugriffe hängt unvorhersehbar von der genauen Ausführungsreihenfolge ab. |
| **RAID** | Hardware / Speicher | Redundant Array of Independent Disks – Verbund mehrerer Laufwerke für Ausfallsicherheit (Redundanz) und/oder höhere Performance. |
| **Rainbow Books** | Hardware / Medien | Farbig benannte Standard-Spezifikationen für optische Datenträger (z. B. CD/DVD). |
| **RDBMS** | Datenbanken | Relational Database Management System – Software zur Verwaltung relationaler Datenbanken. |
| **Register** | Hardware | Sehr schneller, direkt im Prozessor liegender Speicherplatz für Operanden, Adressen oder Statusinformationen. |
| **Registermaschine** | Theoretische Informatik | Abstraktes Rechnermodell mit Registern und Speicher (verwandt mit der Von-Neumann-Architektur). |
| **Regression** | Datenanalyse / ML | Verfahren zur Vorhersage stetiger numerischer Zielwerte anhand von Eingabemerkmalen. |
| **Reguläre Ausdrücke (Regex)** | Programmierung | Such- und Musterbeschreibungen zum Finden, Prüfen und Ersetzen von Zeichenketten. |
| **Reinforcement Learning** | Datenanalyse / ML | Bestärkendes Lernen: Ein Agent lernt durch Ausprobieren in einer Umgebung anhand von Belohnungen und Strafen. |
| **Rekursion** | Algorithmen & Datenstrukturen | Technik, bei der sich eine Funktion oder ein Algorithmus selbst aufruft, um ein Problem auf kleinere Teilprobleme zurückzuführen. |
| **Relationale Datenbank** | Datenbanken | Datenbankmodell, das Daten in Tabellen (Relationen) organisiert und über Schlüsselbeziehungen verknüpft. |
| **REST** | Webentwicklung / Architektur | Representational State Transfer – Architekturstil für Webservices, der HTTP-Methoden (GET, POST, PUT, DELETE) ressourcenorientiert nutzt. |
| **RFC** | Netzwerk / Standards | Request for Comments – dokumentierte technische Spezifikationen und Standards (insbesondere für Internet-Protokolle). |
| **RIP** | Netzwerk | Routing Information Protocol – klassisches Distance-Vector-Routing-Protokoll für kleinere IP-Netzwerke. |
| **RISC** | Hardware / Architektur | Reduced Instruction Set Computer – Prozessorarchitektur mit reduziertem, vereinfachtem Befehlssatz für schnelle Ausführung. |
| **RMI** | Programmierung / Java | Remote Method Invocation – Mechanismus zum Aufrufen von Methoden auf Objekten in einem anderen Prozess oder Rechner. |
| **SATA** | Hardware | Serial ATA – serielle Schnittstelle für interne Laufwerke wie SSDs und Festplatten. |
| **Samba** | Netzwerk / Betriebssysteme | Open-Source-Software, die SMB/CIFS-Dateifreigaben und Druckdienste unter Unix/Linux (auch für Windows-Clients) bereitstellt. |
| **Sampling** | Grundlagen / Medien | Abtastung eines analogen Signals in regelmäßigen Zeitabständen zur Digitalisierung. |
| **SAS** | Hardware | Serial Attached SCSI – serielle Schnittstelle für leistungsfähige Laufwerke vor allem im Server- und Storage-Umfeld. |
| **SAX** | XML / Programmierung | Simple API for XML – ereignisgesteuerter Parser für XML-Dokumente, der das Dokument sequenziell durchläuft. |
| **Schaltalgebra** | Technische Informatik / Logik | Technische Umsetzung der booleschen Algebra durch logische Schaltungen und Gatter. |
| **Schichtenmodell** | Netzwerk | Strukturierungsmodell (wie OSI oder TCP/IP), das Kommunikationsaufgaben in aufeinander aufbauende Ebenen zerlegt. |
| **SCSI** | Hardware | Small Computer System Interface – Schnittstellenstandard für interne und externe Peripherie (früher oft im Serverbereich). |
| **Scrum** | Software-Engineering / Projekt | Agiles Framework für Projektmanagement und Softwareentwicklung mit iterativen Sprints und selbstorganisierten Teams. |
| **SDSL** | Netzwerk | Symmetric Digital Subscriber Line – DSL-Variante mit gleicher Upload- und Download-Geschwindigkeit. |
| **SGML** | Datenformate / XML | Standard Generalized Markup Language – Metasprache zur Definition von Auszeichnungssprachen (Vorgänger/Basis für HTML und XML). |
| **Shell** | Betriebssysteme | Kommandozeileninterpreter (z. B. `bash`, PowerShell) zur interaktiven Steuerung und Skript-Automatisierung. |
| **Signal** | Betriebssysteme | Benachrichtigungsmechanismus unter Unix/Linux zur asynchronen Signalübermittlung an Prozesse. |
| **SOAP** | Webentwicklung / Protokolle | XML-basiertes Protokoll für den Austausch strukturierter Nachrichten bei Webservices. |
| **Socket** | Netzwerk / Programmierung | Endpunkt einer Netzwerkverbindung (Kombination aus IP-Adresse/Host und Port) für den Datenaustausch. |
| **Solaris** | Betriebssysteme | Unix-Betriebssystem (ursprünglich von Sun Microsystems, später Oracle). |
| **Spyware** | IT-Sicherheit | Spionagesoftware, die heimlich Informationen über Nutzer oder Systeme sammelt und überträgt. |
| **SSH** | Netzwerk / IT-Sicherheit | Secure Shell – Protokoll für verschlüsselte Netzwerkverbindungen (z. B. Remote-Shell und sichere Dateiübertragung). |
| **Stack** | Algorithmen & Datenstrukturen / Hardware | Stapelspeicher nach dem LIFO-Prinzip (Last In, First Out), genutzt für Daten sowie Rücksprungadressen bei Aufrufen. |
| **Stack Overflow** | Programmierung / IT-Sicherheit | Überlauf des Stacks (z. B. durch zu tiefe Rekursion oder zu große lokale Daten), kann zu Abstürzen oder Sicherheitslücken führen. |
| **String** | Programmierung | Zeichenkette (Textfolge) als Datentyp oder Wert in einem Programm. |
| **Suche** | Algorithmen & Datenstrukturen | Oberbegriff für Algorithmen zum Auffinden bestimmter Elemente oder Pfade in Datenstrukturen. |
| **Subnetting / Supernetting** | Netzwerk | Subnetting unterteilt ein IP-Netz in kleinere Teilnetze; Supernetting fasst mehrere zusammenhängende IP-Netze zusammen. |
| **SVG** | Datenformate / Web | Scalable Vector Graphics – XML-basiertes Format für zweidimensionale Vektorgrafiken im Web. |
| **Symbolische Konstante** | Programmierung | Benannter Platzhalter im Quellcode für einen festen Wert (erhöht Lesbarkeit und Wartbarkeit). |
| **Syslog** | Betriebssysteme / Netzwerk | Standardprotokoll und Dienst zur zentralen Protokollierung von System- und Ereignismeldungen. |
| **System V** | Betriebssysteme | Klassische Unix-Entwicklungslinie (ursprünglich von AT&T). |
| **Systemaufruf (Syscall)** | Betriebssysteme | Schnittstelle, über die ein Programm Dienste des Betriebssystem-Kernels anfordert. |
| **Systemvariable** | Betriebssysteme | Umgebungsvariable mit systemweiter Gültigkeit für Konfiguration und Laufzeitumgebung. |
| **Task Scheduler** | Betriebssysteme | Komponente, die Prozesse/Aufgaben plant und den Rechenzeit- oder Ausführungsablauf steuert. |
| **TCP/IP** | Netzwerk | Wichtigste Protokollfamilie des Internets und moderner Netzwerke (benannt nach den Kernprotokollen TCP und IP). |
| **Telnet** | Netzwerk | Älteres, unverschlüsseltes Protokoll und Terminalprogramm für textbasierte Remote-Verbindungen über TCP/IP. |
| **Terminal** | Hardware / Betriebssysteme | Ein-/Ausgabegerät (früher oft Textbildschirm mit Tastatur), heute meist als Terminalemulation/Konsolenfenster. |
| **Terminator** | Hardware / Netzwerk | Abschlusswiderstand an den Enden bestimmter Bus-/Kabelleitungen (z. B. älteres Koax-Ethernet oder SCSI) gegen Reflexionen. |
| **Test-driven Development (TDD)** | Software-Engineering | Testgetriebene Entwicklung: Zuerst wird ein automatisierter Test geschrieben, dann der Code umgesetzt, bis der Test besteht. |
| **TFT** | Hardware | Thin Film Transistor – Ansteuertechnik für Flüssigkristallanzeigen (LCDs), bei der jedes Pixel einen eigenen Transistor besitzt. |
| **Tiefensuche** | Algorithmen & Datenstrukturen | Suchverfahren in Graphen/Bäumen, das einen Pfad so weit wie möglich in die Tiefe verfolgt, bevor es zurückgeht. |
| **Timesharing** | Betriebssysteme | Zeitscheibenverfahren, bei dem mehrere Nutzer oder Prozesse scheinbar gleichzeitig auf einem System arbeiten. |
| **Top-Level-Domain (TLD)** | Netzwerk / DNS | Höchste Ebene in der Domain-Hierarchie (z. B. `.de`, `.uk` als ccTLD oder `.com`, `.org` als gTLD). |
| **Track-at-once** | Hardware / Medien | Brennverfahren, bei dem einzelne Tracks (z. B. einer Audio-CD) nacheinander geschrieben werden (Gegenteil: Disc-at-once). |
| **Trojaner** | IT-Sicherheit | Schadprogramm, das als nützliche Software getarnt ist und im Hintergrund unerwünschte Aktionen (wie Backdoors) ausführt. |
| **TrueType** | Datenformate / Typografie | Vektorbasiertes Schriftformat (entwickelt von Apple und Microsoft) für skalierbare Darstellung auf Bildschirm und Drucker. |
| **TTL (Time to Live)** | Netzwerk | Zähler im IP-Paket (bzw. Hop-Limit bei IPv6), der bei jedem Router dekrementiert wird und Endlosschleifen verhindert. |
| **Turingmaschine** | Theoretische Informatik | Von Alan Turing entwickeltes abstraktes Automatenmodell mit Band, Schreib-/Lesekopf und Zustandsübergängen für Berechenbarkeit. |
| **Turing-Test** | Theoretische Informatik / KI | Von Alan Turing vorgeschlagener Test, ob ein System im Dialog von einem Menschen nicht als Maschine unterschieden werden kann. |
| **Turing-Vollständigkeit** | Theoretische Informatik / Programmierung | Eigenschaft eines Systems oder einer Sprache, jedes turingberechenbare Problem lösen zu können. |
| **Überwachtes Machine Learning** | Datenanalyse / ML | Supervised Learning: Lernen anhand gelabelter Trainingsdaten (bekannte Ein- und Ausgabewerte). |
| **Unüberwachtes Machine Learning** | Datenanalyse / ML | Unsupervised Learning: Auffinden von Strukturen oder Gruppen in ungelabelten Daten (z. B. Clustering). |
| **Unicode** | Grundlagen / Datenformate | Internationaler Zeichensatzstandard mit dem Ziel, Zeichen fast aller Schriftsysteme und Sonderzeichen eindeutig abzubilden. |
| **Unified Process** | Software-Engineering | Iteratives und inkrementelles Vorgehensmodell für Softwareprojekte, oft im Zusammenspiel mit UML und Use Cases genutzt. |
| **Unit-Test** | Software-Engineering | Automatisierter Test einzelner, isolierter Softwareeinheiten (z. B. Funktionen oder Methoden). |
| **URL** | Netzwerk / Web | Uniform Resource Locator – eindeutige Adresse einer Ressource im Netz (mit Protokoll, Host/Domain, ggf. Port und Pfad). |
| **USB** | Hardware | Universal Serial Bus – verbreitete serielle Schnittstelle zum Anschließen von Peripheriegeräten und zur Stromversorgung. |
| **Usenet** | Netzwerk / Internet | Historisches, dezentrales Netzwerk für diskussionsbasierte Newsgroups. |
| **UTF-8** | Datenformate / Zeichensätze | Variable Zeichencodierung für Unicode (1 bis 4 Byte pro Zeichen), abwärtskompatibel zu ASCII. |
| **Vererbung** | Programmierung | Mechanismus der Objektorientierung, bei dem eine Klasse Eigenschaften und Methoden an Unterklassen weitergibt. |
| **Verteilte Anwendung** | Software-Engineering / Architektur | Softwareanwendung, deren Komponenten auf mehreren Rechnern bzw. Knoten über ein Netzwerk zusammenarbeiten. |
| **Verzeichnisdienst** | Netzwerk / Server | Dienst zur zentralen Speicherung und Verwaltung von Objekten (Benutzer, Gruppen, Geräte) und Rechten (z. B. Active Directory). |
| **Virus** | IT-Sicherheit | Schadprogrammcode, der sich in andere Dateien oder Programme einnistet und sich bei deren Ausführung verbreitet. |
| **VLSM** | Netzwerk | Variable Length Subnet Mask – Verwendung unterschiedlich langer Subnetzmasken in einem Netz zur passgenauen Teilnetzbildung. |
| **Von-Neumann-Rechner** | Hardware / Architektur | Rechnerarchitekturmodell mit gemeinsamem Speicher für Programm und Daten, Steuerwerk, Rechenwerk sowie Ein-/Ausgabe. |
| **W3C** | Web / Standards | World Wide Web Consortium – Gremium zur Entwicklung von Webstandards (wie HTML und CSS). |
| **Webservice** | Webentwicklung / Architektur | Über Webtechnologien (häufig HTTP, REST, XML oder JSON) bereitgestellter Dienst für die Maschine-zu-Maschine-Kommunikation. |
| **White Book** | Hardware / Medien | Standard für Video-CDs. |
| **Win32** | Betriebssysteme / Programmierung | Sammelbezeichnung für 32-Bit-Windows-Systeme sowie deren klassische Programmierschnittstelle (Win32 API). |
| **Wohlgeformtheit** | XML / Datenformate | Grundlegende syntaktische Korrektheit eines XML-Dokuments (z. B. korrekte Verschachtelung und geschlossene Tags). |
| **Word** | Grundlagen / Hardware | Datenbreite von 16 Bit (2 Byte). |
| **Wortbreite** | Hardware | Anzahl der Bits, die ein Prozessorregister oder Datenbus parallel verarbeiten bzw. transportieren kann. |
| **Wurm** | IT-Sicherheit | Schadprogramm, das sich selbstständig über Netzwerke verbreitet, ohne zwingend auf ein Wirtsprogramm angewiesen zu sein. |
| **WYSIWYG** | Software / UI | What You See Is What You Get – Bearbeitungsansicht, bei der das Ergebnis am Bildschirm dem späteren Dokument/Druck entspricht. |
| **X Window** | Betriebssysteme / UI | Netzwerktaugliches Fenstersystem als Grundlage für grafische Benutzeroberflächen unter Unix/Linux. |
| **XHTML** | Webentwicklung / XML | XML-basierte Neuformulierung von HTML mit strengeren Syntaxregeln. |
| **XML** | Datenformate | eXtensible Markup Language – Metasprache zur Definition strukturierter, hierarchischer Dokumente und Datenformate. |
| **XML Schema** | XML / Datenformate | XML-basierte Sprache zur Definition von Struktur und Datentypen von XML-Dokumenten (mächtiger als DTDs). |
| **XPath** | XML / Datenformate | Abfragesprache zur Navigation und Auswahl von Knoten/Elementen in XML-Dokumenten (z. B. für XSLT). |
| **XSL-FO** | XML / Datenformate | eXtensible Stylesheet Language Formatting Objects – Spezifikation für Layout- und Formatierungsanweisungen (u. a. für Druck/PDF). |
| **XSLT** | XML / Datenformate | eXtensible Stylesheet Language Transformations – Sprache zur Umwandlung von XML-Dokumenten in andere Formate (z. B. HTML). |
| **Zeiger (Pointer)** | Programmierung | Variable oder Wert, der auf eine Speicheradresse verweist. |

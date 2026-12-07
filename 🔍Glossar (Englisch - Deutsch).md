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
| Deutsch | Englisch | Bereich |
| :--- | :--- | :--- |
| Betrag | absolute value | Englisch – Deutsch |
| Akzessor | accessor | Englisch – Deutsch |
| arithmetisches Mittel | arithmetic mean | Englisch – Deutsch |
| künstliche Intelligenz (KI) | artificial intelligence (AI) | Englisch – Deutsch |
| starke KI | artificial general intelligence | Englisch – Deutsch |
| künstliches neuronales Netzwerk (KNN) | artificial neural network (ANN) | Englisch – Deutsch |
| Attribut | attribute | Englisch – Deutsch |
| Stapelverarbeitung | batch processing | Englisch – Deutsch |
| binäre Suche | binary search | Englisch – Deutsch |
| Binärbaum | binary tree | Englisch – Deutsch |
| beschränkt | bounded | Englisch – Deutsch |
| Breitensuche | breadth-first search | Englisch – Deutsch |
| Puffer | buffer | Englisch – Deutsch |
| Geschäftsprozess | business process | Englisch – Deutsch |
| Zwischenspeicher | cache | Englisch – Deutsch |
| Klasse | class | Englisch – Deutsch |
| Klassenvariable | class variable | Englisch – Deutsch |
| Wertemenge | codomain | Wortliste (EN–DE) |
| Farbtiefe | color depth | Wortliste (EN–DE) |
| Spaltenvektor | column vector | Wortliste (EN–DE) |
| Schreib-/Lesekopf | combined head | Wortliste (EN–DE) |
| Differenzmenge | complement (set) | Wortliste (EN–DE) |
| Komplexität | complexity | Wortliste (EN–DE) |
| Berechenbarkeit | computability | Wortliste (EN–DE) |
| Nebenläufigkeit | concurrency | Wortliste (EN–DE) |
| Bedingungserfüllungsproblem | constraint satisfaction problem | Wortliste (EN–DE) |
| Konstante | constant | Wortliste (EN–DE) |
| stetig | continuous | Wortliste (EN–DE) |
| Hauptspeicherauszug | coredump | Wortliste (EN–DE) |
| Kostenfunktion | cost function | Wortliste (EN–DE) |
| abzählbar | countable | Wortliste (EN–DE) |
| Prozessor, auch Hauptprozessor | CPU (central processing unit) | Wortliste (EN–DE) |
| Daten | data | Wortliste (EN–DE) |
| Datenpaket | data packet | Wortliste (EN–DE) |
| Datenbank | database | Wortliste (EN–DE) |
| Tiefensuche | depth-first search | Wortliste (EN–DE) |
| Ableitung | derivative | Wortliste (EN–DE) |
| Entwurfsmuster | design pattern | Wortliste (EN–DE) |
| disjunkt | disjoint | Wortliste (EN–DE) |
| Definitionsmenge | domain (set) | Wortliste (EN–DE) |
| Kante | edge | Wortliste (EN–DE) |
| leere Menge | empty set | Wortliste (EN–DE) |
| Gleichung | equation | Wortliste (EN–DE) |
| ereignisgesteuerte Prozessketten | event-driven process chains | Englisch – Deutsch |
| Ausdruck | expression | Englisch – Deutsch |
| Datenfeld | field | Englisch – Deutsch |
| Körper | field (algebra) | Englisch – Deutsch |
| Prädikatenlogik | first-order logic | Englisch – Deutsch |
| Diskette | floppy disk | Englisch – Deutsch |
| Diskettenlaufwerk | floppy disk drive | Englisch – Deutsch |
| Gatter | gate | Englisch – Deutsch |
| geometrisches Mittel | geometric mean | Englisch – Deutsch |
| Gradientenabstieg | gradient descent | Englisch – Deutsch |
| Halteproblem | halting problem | Englisch – Deutsch |
| Festplatte | hard disk | Englisch – Deutsch |
| Bild | image | Englisch – Deutsch |
| Ungleichung | inequation | Englisch – Deutsch |
| Vererbung | inheritance | Englisch – Deutsch |
| Tintenstrahldrucker | inkjet printer | Englisch – Deutsch |
| Eingabe | input | Englisch – Deutsch |
| Instanz | instance | Englisch – Deutsch |
| Instanzvariable | instance variable | Englisch – Deutsch |
| Befehl | instruction | Englisch – Deutsch |
| Schnittstelle | interface | Englisch – Deutsch |
| Arbeitsspeicher | internal memory | Englisch – Deutsch |
| Schnittmenge | intersection | Englisch – Deutsch |
| Systemkern | kernel | Englisch – Deutsch |
| Literal (wörtliche Konstante) | literal | Englisch – Deutsch |
| Grenzwert | limit | Englisch – Deutsch |
| Verlustfunktion | loss function | Englisch – Deutsch |
| untere Schranke | lower bound | Englisch – Deutsch |
| Viele-zu-viele-Beziehung | many-to-many relationship | Englisch – Deutsch |
| Abbildung | map | Englisch – Deutsch |
| Hochpunkt | maximum turning point | Englisch – Deutsch |
| Speicher | memory | Englisch – Deutsch |
| Methode | method | Englisch – Deutsch |
| Tiefpunkt | minimum turning point | Englisch – Deutsch |
| neuronales Netzwerk | neural network | Englisch – Deutsch |
| Knoten | node | Englisch – Deutsch |
| Objekt | object | Englisch – Deutsch |
| Eins-zu-viele-Beziehung | one-to-many relationship | Englisch – Deutsch |
| Eins-zu-eins-Beziehung | one-to-one relationship | Englisch – Deutsch |
| Betriebssystem | operating system | Englisch – Deutsch |
| Operation | operation | Englisch – Deutsch |
| Ausreißer | outlier | Englisch – Deutsch |
| Ausgabe | output | Englisch – Deutsch |
| Paketvermittlung | packet switching | Englisch – Deutsch |
| Wendepunkt | point of inflection | Englisch – Deutsch |
| Potenzmenge | power set | Englisch – Deutsch |
| Prädikatenlogik | predicate logic | Englisch – Deutsch |
| Urbild | preimage | Englisch – Deutsch |
| Arbeitsspeicher | primary storage | Englisch – Deutsch |
| Drucker | printer | Englisch – Deutsch |
| Wahrscheinlichkeit | probability | Englisch – Deutsch |
| Beweis | proof | Englisch – Deutsch |
| Eigenschaft | property | Englisch – Deutsch |
| Aussagenlogik | propositional logic | Englisch – Deutsch |
| Protokoll | protocol | Englisch – Deutsch |
| Warteschlange | queue | Englisch – Deutsch |
| Wettkampfsituation | race condition | Englisch – Deutsch |
| Speicher mit wahlfreiem Zugriff | random access memory (RAM) | Englisch – Deutsch |
| Datensatz | record | Englisch – Deutsch |
| normierte Zeilenstufenform / Treppennormalform | reduced row echelon form | Englisch – Deutsch |
| Vergleichsoperator | relational operator | Englisch – Deutsch |
| Auflösung | resolution | Englisch – Deutsch |
| Zeilenstufenform | row echelon form | Englisch – Deutsch |
| Zeilenvektor | row vector | Englisch – Deutsch |
| Dreisatz | rule of three | Englisch – Deutsch |
| Suche | search | Englisch – Deutsch |
| (Zahlen-)Folge | sequence | Englisch – Deutsch |
| Reihe | series | Englisch – Deutsch |
| Menge | set | Englisch – Deutsch |
| Steigung | slope | Englisch – Deutsch |
| Stapel | stack | Englisch – Deutsch |
| Stapelüberlauf | stack overflow | Englisch – Deutsch |
| Standardabweichung | standard deviation | Englisch – Deutsch |
| Standardeingabe | standard input | Englisch – Deutsch |
| Standardausgabe | standard output | Englisch – Deutsch |
| Anweisung | statement | Englisch – Deutsch |
| statische Variable | static variable | Englisch – Deutsch |
| starke KI | strong AI | Englisch – Deutsch |
| überwachtes Machine Learning | supervised machine learning | Englisch – Deutsch |
| Baum | tree | Englisch – Deutsch |
| überabzählbar | uncountable | Englisch – Deutsch |
| unüberwachtes Machine Learning | unsupervised machine learning | Englisch – Deutsch |
| Vereinigungsmenge | union | Englisch – Deutsch |
| obere Schranke | upper bound | Englisch – Deutsch |
| Varianz | variance | Englisch – Deutsch |
| Vektorraum | vector space | Englisch – Deutsch |
| Knoten (Graph) | vertex | Englisch – Deutsch |
| schwache KI | weak AI | Englisch – Deutsch |
| WLAN | WiFi | Englisch – Deutsch |
| drahtlos | wireless | Englisch – Deutsch |
| Wortbreite | word length | Englisch – Deutsch |
| Schreib-/Lesekopf | write-read head | Englisch – Deutsch |
| Nullstelle | zero (function) | Englisch – Deutsch |
| Abbildung (Mengen) | map | Deutsch – Englisch |
| Ableitung | derivative | Deutsch – Englisch |
| abzählbar | countable | Deutsch – Englisch |
| Akzessor | accessor | Deutsch – Englisch |
| Anweisung | statement | Deutsch – Englisch |
| Arbeitsspeicher | internal memory / primary storage | Deutsch – Englisch |
| Ausreißer | outlier | Deutsch – Englisch |
| Aussagenlogik | propositional logic | Deutsch – Englisch |
| Attribut | attribute | Deutsch – Englisch |
| Auflösung | resolution | Deutsch – Englisch |
| Ausdruck | expression | Deutsch – Englisch |
| Ausgabe | output | Deutsch – Englisch |
| Baum | tree | Deutsch – Englisch |
| Bedingungserfüllungsproblem | constraint satisfaction problem | Deutsch – Englisch |
| Befehl | instruction | Deutsch – Englisch |
| Berechenbarkeit | computability | Deutsch – Englisch |
| beschränkt | bounded | Deutsch – Englisch |
| Betrag | absolute value | Deutsch – Englisch |
| Betriebssystem | operating system | Deutsch – Englisch |
| Bild | image | Deutsch – Englisch |
| Binärbaum | binary tree | Deutsch – Englisch |
| binäre Suche | binary search | Deutsch – Englisch |
| Breitensuche | breadth-first search | Deutsch – Englisch |
| Daten | data | Deutsch – Englisch |
| Datenbank | database | Deutsch – Englisch |
| Datenfeld | field | Deutsch – Englisch |
| Datenpaket | data packet | Deutsch – Englisch |
| Datensatz | record | Deutsch – Englisch |
| Definitionsmenge | domain | Deutsch – Englisch |
| Differenzmenge | complement (set) | Deutsch – Englisch |
| disjunkt | disjoint | Deutsch – Englisch |
| Diskette | floppy disk | Deutsch – Englisch |
| Diskettenlaufwerk | floppy disk drive | Deutsch – Englisch |
| drahtlos | wireless | Deutsch – Englisch |
| Dreisatz | rule of three | Deutsch – Englisch |
| Drucker | printer | Deutsch – Englisch |
| Eigenschaft | property | Deutsch – Englisch |
| Eingabe | input | Deutsch – Englisch |
| Eins-zu-eins-Beziehung | one-to-one relationship | Deutsch – Englisch |
| Eins-zu-viele-Beziehung | one-to-many relationship | Deutsch – Englisch |
| Entwurfsmuster | design pattern | Deutsch – Englisch |
| ereignisgesteuerte Prozessketten | event-driven process chains | Deutsch – Englisch |
| Farbtiefe | color depth | Deutsch – Englisch |
| Festplatte | hard disk | Deutsch – Englisch |
| Folge (v. a. Zahlen-) | sequence | Deutsch – Englisch |
| Gatter | gate | Deutsch – Englisch |
| geometrisches Mittel | geometric mean | Deutsch – Englisch |
| Geschäftsprozess | business process | Deutsch – Englisch |
| Gleichung | equation | Deutsch – Englisch |
| Gradientenabstieg | gradient descent | Deutsch – Englisch |
| Grenzwert | limit | Deutsch – Englisch |
| Halteproblem | halting problem | Deutsch – Englisch |
| Hauptprozessor | CPU (central processing unit) | Deutsch – Englisch |
| Hauptspeicherauszug | coredump | Deutsch – Englisch |
| Hochpunkt | maximum turning point | Deutsch – Englisch |
| Instanz | instance | Deutsch – Englisch |
| Instanzvariable | instance variable | Deutsch – Englisch |
| Interface | interface | Deutsch – Englisch |
| Kante | edge | Deutsch – Englisch |
| Klasse | class | Deutsch – Englisch |
| Klassenvariable | class variable | Deutsch – Englisch |
| Knoten | node / vertex (graph) | Deutsch – Englisch |
| Komplexität | complexity | Deutsch – Englisch |
| Konstante | constant | Deutsch – Englisch |
| Kostenfunktion | cost function | Deutsch – Englisch |
| künstliche Intelligenz (KI) | artificial intelligence (AI) | Deutsch – Englisch |
| künstliches neuronales Netzwerk (KNN) | artificial neural network (ANN) | Deutsch – Englisch |
| leere Menge | empty set | Deutsch – Englisch |
| Literal | literal | Deutsch – Englisch |
| Menge | set | Deutsch – Englisch |
| Methode | method | Deutsch – Englisch |
| Nebenläufigkeit | concurrency | Deutsch – Englisch |
| neuronales Netzwerk | neural network | Deutsch – Englisch |
| normierte Zeilenstufenform | reduced row echelon form | Deutsch – Englisch |
| Nullstelle | zero | Deutsch – Englisch |
| obere Schranke | upper bound | Deutsch – Englisch |
| Objekt | object | Deutsch – Englisch |
| Operation | operation | Deutsch – Englisch |
| Paketvermittlung | packet switching | Deutsch – Englisch |
| Potenzmenge | power set | Deutsch – Englisch |
| Prädikatenlogik | first-order logic / predicate logic | Deutsch – Englisch |
| Protokoll | protocol | Deutsch – Englisch |
| Prozessor | CPU (central processing unit) | Deutsch – Englisch |
| Puffer | buffer | Deutsch – Englisch |
| Reihe | series | Deutsch – Englisch |
| Schnittmenge | intersection | Deutsch – Englisch |
| Schnittstelle | interface | Deutsch – Englisch |
| Schreib-/Lesekopf | combined head / write-read head | Deutsch – Englisch |
| schwache KI | weak AI | Deutsch – Englisch |
| Spaltenvektor | column vector | Deutsch – Englisch |
| Speicher | memory | Deutsch – Englisch |
| Standardabweichung | standard deviation | Deutsch – Englisch |
| Standardausgabe | standard output | Deutsch – Englisch |
| Standardeingabe | standard input | Deutsch – Englisch |
| Stapel | stack | Deutsch – Englisch |
| Stapelüberlauf | stack overflow | Deutsch – Englisch |
| Stapelverarbeitung | batch processing | Deutsch – Englisch |
| starke KI | artificial general intelligence / strong AI | Deutsch – Englisch |
| statische Variable | static variable | Deutsch – Englisch |
| Steigung | slope | Deutsch – Englisch |
| stetig | continuous | Deutsch – Englisch |
| Suche | search | Deutsch – Englisch |
| Systemkern | kernel | Deutsch – Englisch |
| Tiefensuche | depth-first search | Deutsch – Englisch |
| Tiefpunkt | minimum turning point | Deutsch – Englisch |
| Tintenstrahldrucker | inkjet printer | Deutsch – Englisch |
| Treppennormalform | reduced row echelon form | Deutsch – Englisch |
| überabzählbar | uncountable | Deutsch – Englisch |
| überwachtes Machine Learning | supervised machine learning | Deutsch – Englisch |
| Ungleichung | inequation | Deutsch – Englisch |
| unüberwachtes Machine Learning | unsupervised machine learning | Deutsch – Englisch |
| Urbild | preimage | Deutsch – Englisch |
| Varianz | variance | Deutsch – Englisch |
| Vektorraum | vector space | Deutsch – Englisch |
| Vereinigungsmenge | union | Deutsch – Englisch |
| Vererbung | inheritance | Deutsch – Englisch |
| Vergleichsoperator | relational operator | Deutsch – Englisch |
| Verlustfunktion | loss function | Deutsch – Englisch |
| Viele-zu-viele-Beziehung | many-to-many relationship | Deutsch – Englisch |
| Wahrscheinlichkeit | probability | Deutsch – Englisch |
| Warteschlange | queue | Deutsch – Englisch |
| Wendepunkt | point of inflection | Deutsch – Englisch |
| Wertemenge | codomain | Deutsch – Englisch |
| Wettkampfsituation | race condition | Deutsch – Englisch |
| WLAN | WiFi | Deutsch – Englisch |
| Wortbreite | word length | Deutsch – Englisch |
| Zahlenfolge | sequence | Deutsch – Englisch |
| Zeilenvektor | row vector | Deutsch – Englisch |
| Zeilenstufenform | row echelon form | Deutsch – Englisch |
| Zwischenspeicher | cache | Deutsch – Englisch |
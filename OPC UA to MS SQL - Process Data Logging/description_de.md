# OPC UA zu MS SQL - Prozessdatenaufzeichnung

Zeichnet geänderte Prozesswerte einer Abfüllmaschine mit einem MultiDataChange Trigger und einer SQL Log Table auf.

## Voraussetzungen

- Erreichbarer OPC UA Server mit Benutzername/Passwort und gegebenenfalls vertrauenswürdigen Zertifikaten.
- Vorhandene SQL-Datenbank und Benutzer mit Schreibrechten sowie bei Bedarf Berechtigung zur Tabellenerstellung.
- Zwei Passwort-Secrets im internen Secret Store.

## Konfiguration

Verbindungsname, OPC-UA-Endpunkt, Zugangsdaten, Browse Path und SQL-Einstellungen angeben. Die Verbindung wird im Ordner Log Process Values angelegt. Das Routing zur Konfiguration ist deaktiviert. Browse Path im Zielserver prüfen. Numerische Prozesswerte verwenden, die zur Double-Spalte passen.

## Ergebnis

Die Log Table schreibt Wert, Quality-String, Item-Pfad und Anzeigename in Value, OPCQuality, ItemPath und NodeName. ID ist ein automatisch inkrementierter Primärschlüssel. Ein Zeitstempel wird in diesem Beispiel nicht zugeordnet. Neue Tabelle verwenden oder vorhandenes Schema vor Veröffentlichung prüfen.

Nach dem Import beide Plug-in-Verbindungen testen, den Datenfluss prüfen, veröffentlichen und bei Wertänderungen neue SQL-Zeilen kontrollieren.

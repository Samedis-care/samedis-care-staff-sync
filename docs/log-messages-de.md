# Log-Meldungen — samedis-care-staff-sync

Diese Seite listet alle `ERROR`- und `WARN`-Meldungen des Mitarbeiter-Syncs sowie die
`INFO`-Meldungen, bei denen ein Datensatz aus der Quelle übersprungen wurde. Zu jeder
Meldung steht, was passiert ist, was zu prüfen ist und wo korrigiert wird. Meist gehört die
Korrektur in die **Quelldaten** (HR-Export, Excel/CSV-Datei, SQL-View, Active Directory),
nicht in Samedis.care: Der nächste Lauf übernimmt den korrigierten Datensatz.

Die Meldungstexte stehen im englischen Original, damit man im Log danach suchen kann.

English version: [log-messages-en.md](log-messages-en.md)

## Log lesen

- Datei: `log/Logfile_<yyyy-MM-dd>.log` neben dem Programm (bei `logging.mode` `2` oder `3`).
- Zeilenformat: `<yyyy-MM-dd HH:mm:ss> <LEVEL> <Meldung>`, `LEVEL` ist `INFO`, `WARN`, `ERROR` oder `DEBUG`.
- `logging.level: 1` zeigt `INFO`, `WARN` und `ERROR`. `logging.level: 2` zusätzlich `DEBUG`
  (komplette Payloads und HTTP-Status jedes Mitarbeiter-Anlegens/-Änderns). `0` schreibt
  nichts — im Produktivbetrieb nie `0` verwenden.
- Im Log zuerst nach `ERROR`, `WARN` und `SKIP:` suchen. Werte in spitzen Klammern
  (`<Nachname>`) sind Platzhalter für das, was im Log steht.
- Ein regulär beendeter Lauf schreibt `Sync finished. Created: …, Updated: …, Unchanged: …`.
  Fehlt diese Zeile, wurde der Lauf vorzeitig beendet — nach dem letzten `ERROR` suchen.

Spalte **Wo korrigieren**:

| Wert | Bedeutung |
| --- | --- |
| Quelle | Datensatz im Quellsystem korrigieren (HR/SAP, Excel/CSV, SQL, Active Directory). |
| config.yml | Konfiguration dieser Installation korrigieren. |
| Samedis | Daten oder Rechte in Samedis.care korrigieren (Mandant, Sync-Konto). |
| Betrieb | Server, Netzwerk, Dateisystem, Aufgabenplanung. |

## 1. Start und Konfiguration

Diese Meldungen beenden den Lauf. Es wird nichts importiert und `lastrun.txt` nicht
fortgeschrieben, der nächste Lauf wiederholt also dasselbe Zeitfenster.

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| ERROR | `The file config.yml does not exists. Stopping Import.` | Keine `config.yml` im Arbeitsverzeichnis. Lauf abgebrochen. | Arbeitsverzeichnis der geplanten Aufgabe/des Cron-Jobs prüfen; `config.yml.example` nach `config.yml` kopieren und ausfüllen. | Betrieb, config.yml |
| ERROR | `Authentication configuration invalid, please check config.yml.` | `auth.uri`, `auth.client_id` oder `auth.client_secret` ist leer. Lauf abgebrochen. | Alle drei `auth`-Werte ausfüllen. | config.yml |
| ERROR | `Authenticate threw an exception: <Grund>` (aus der Bibliothek) | Login-Anfrage konnte nicht gesendet werden (DNS, Proxy, TLS, Timeout). Danach folgt die nächste Meldung. | `auth.uri`, Netzwerk/Proxy (`http.proxy*`), Firewall, Zertifikat (`http.valid_certificate`) prüfen. | Betrieb, config.yml |
| ERROR | `Authentication failed: Bearer token is null or empty. Stopping Import.` | Login ohne Token beantwortet: falsche Zugangsdaten, gesperrtes/gelöschtes Sync-Konto oder die Login-Anfrage ist gescheitert (siehe Zeile davor). Die `INFO`-Zeile `Credential checkup Status: …` darüber zeigt den HTTP-Status. | `client_id`/`client_secret` prüfen; in Samedis.care/Identity Management prüfen, ob das Sync-Konto existiert, aktiv ist und das Passwort aktuell ist. | config.yml, Samedis |
| ERROR | `Samedis.Uri is not configured. Stopping Import.` | `samedis.uri` ist leer. | `samedis.uri` (API-Basis-URL) setzen. | config.yml |
| ERROR | `Tenant settings could not be read. Stopping. Lookup on '<Ressource>' failed with status <Code> …` | Der Mandant aus `samedis.tenant_id` ist mit diesem Konto nicht lesbar (falsche ID, Konto nicht Mitglied des Mandanten, API nicht erreichbar). | `samedis.tenant_id` prüfen; prüfen, ob das Sync-Konto Mitglied dieses Mandanten ist. Status `5xx`: später erneut versuchen, bei Wiederholung Samedis-Support kontaktieren. | config.yml, Samedis |
| ERROR | `Sync stopped. <Status> <Meldung>` | Das Sync-Konto darf im Mandanten keine Mitarbeiter (`staffs`) lesen/schreiben. | Dem Sync-Konto im Mandanten eine Rolle mit Mitarbeiter-Rechten geben. `401`: Token ungültig, siehe Authentifizierung. | Samedis |
| ERROR | `The file <import_file> does not exist. Stopping Import.` / `… does not exists. Stopping Import.` | Modi `csv`, `excel`, `sap`: Importdatei fehlt. | `import_file` prüfen und ob der Export aus dem Quellsystem geliefert wurde (Pfad, Dateiname, Rechte des Dienstkontos). | Betrieb, config.yml |
| ERROR | `Invalid Column mapping, stopping import.` | In der Quelle fehlt mindestens eine Pflichtspalte: `Vorname`, `Nachname`, `Mitarbeiternr.`, `Beitritt am`, `Austritt am`. | CSV/Excel: Kopfzeile prüfen (exakte Schreibweise, Trennzeichen `csv_delimiter`). SQL: Spalten-Aliasse der Abfrage. LDAP: alle fünf Schlüssel in `import_ldap.mapping`. SAP: Spalten-Aliasse laut README. | Quelle, config.yml |

> Eine ungültige `config.yml` (YAML-Syntaxfehler, unbekannter Schlüssel) beendet das
> Programm mit einer Exception auf der Konsole, *bevor* das Log konfiguriert ist. Zeigt das
> Log gar keine neuen Zeilen, das Programm einmal von Hand starten und die Konsolenausgabe lesen.

## 2. Quelle lesen

### LDAP / Active Directory

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| ERROR | `LDAP Exception: <Grund>` | Verbindung, Anmeldung (Bind) oder Suche im Verzeichnis gescheitert (Server nicht erreichbar, falscher Benutzer/Passwort, SSL passt nicht, ungültige Suchbasis oder Filter). Lauf abgebrochen. | `import_ldap.server`, `ssl`, `username`, `password`, `path`, `filter` prüfen; Bind mit einem LDAP-Tool vom selben Server testen. | config.yml, Betrieb |
| ERROR | `General Exception: <Grund>` | Sonstiger Fehler beim Lesen des Verzeichnisses, häufig ein ungültiges `import_ldap.mapping` (kein gültiges JSON). Lauf abgebrochen. | `mapping` als JSON prüfen (escapte Anführungszeichen!); Grundtext lesen. | config.yml |
| WARN | `LDAP server referred the search for '<path>' to <url>; referrals are not followed. Point 'server' at a DC of that domain.` | Die Suchbasis gehört zu einer anderen Domäne als der Server in `server`. Die Suche liefert **keine** Benutzer. | `import_ldap.server` auf einen Domänencontroller der Domäne von `path` setzen oder `path` korrigieren. | config.yml |
| WARN | `LDAP page <n> was full (<Anzahl> entries) but carried no paging control. The result may be incomplete; check the search base '<path>'.` | Der Server hat das seitenweise Lesen abgebrochen; Benutzer nach dieser Seite fehlen möglicherweise. | Suchbasis und Paging-Grenzen des Servers (MaxPageSize) prüfen; `path`/`filter` eingrenzen oder AD-Administration fragen. | config.yml, Betrieb |
| INFO | `Failed to parse whenChanged value: <Wert>` | Der AD-Eintrag hat ein unlesbares `whenChanged`; der Benutzer wird **übersprungen**. | Konto im AD prüfen; meist ein beschädigtes/fremdes Objekt, das der `filter` ausschließen sollte. | Quelle |
| INFO | `Failed to parse userAccountControl value: <Wert>` | Aktiv/deaktiviert nicht lesbar; der Benutzer wird als **aktiv** importiert. | Konto im AD prüfen. | Quelle |

> LDAP arbeitet inkrementell: Gelesen werden nur Konten, deren `whenChanged` nach dem
> letzten Lauf (`lastrun.txt`) liegt. Eine Korrektur im AD ändert `whenChanged` und wird
> beim nächsten Lauf automatisch übernommen.

### Marker des letzten Laufs

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| WARN | `Could not parse lastrun.txt ('<Inhalt>'), treating this as a full run from <Zeitpunkt>.` | `lastrun.txt` ist leer oder beschädigt. Der Lauf startet das Zeitfenster mit der **aktuellen Uhrzeit** — bei LDAP werden in diesem Lauf also keine vorher geänderten Konten gelesen. | Gültigen ISO-Zeitpunkt in `lastrun.txt` schreiben (z. B. `2000-01-01T00:00:00` für einen vollständigen LDAP-Lauf) und erneut starten. Ursache prüfen (Platte voll, parallele Läufe). | Betrieb |
| WARN | `TEST MODE - lastrun.txt not updated (stays at <Zeitpunkt>).` | `testing.active: true`: Nichts wurde nach Samedis.care geschrieben, Ergebnis steht in `test_output.csv`. | Im Testmodus erwartet. Für den Produktivbetrieb `testing.active: false` setzen. | config.yml |

## 3. Positionen und Abteilungen

Nur relevant, wenn die Quelle die Spalten `Positionen` / `Abteilungen` liefert. Diese
Meldungen kommen aus der gemeinsamen Bibliothek und brechen den Lauf nicht ab.

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| ERROR | `Failed to create position '<Titel>': status <Code>. <Grund>` | `create_positions: true`, die Position konnte aber nicht angelegt werden. Mitarbeiter mit dieser Position werden **ohne** Position importiert. | Grund lesen: `403` → Sync-Konto darf keine Positionen verwalten; `422` → ungültiger Titel (zu lang, leer). Titel in der Quelle korrigieren oder Position in Samedis.care von Hand anlegen. | Quelle, Samedis |
| ERROR | `Failed to create department '<Titel>': status <Code>. <Grund>` | Dasselbe für Abteilungen (`create_departments: true`). Mitarbeiter werden **ohne** Abteilung importiert. | Wie oben; zusätzlich Kürzel/Kostenstelle in der Quelle auf ungültige Werte prüfen. | Quelle, Samedis |
| ERROR | `Failed to create <position/department> '<Titel>': the request was accepted but the response carried no id.` | Auffälligkeit auf Serverseite; der Datensatz existiert eventuell trotzdem. | In Samedis.care prüfen, ob der Datensatz existiert; der nächste Lauf findet ihn über den Titel. Bei Wiederholung Samedis-Support kontaktieren. | Samedis |
| WARN | `Failed to update department '<Titel>' (id='<ID>'): status <Code>. <Grund>` | Eine vorhandene Abteilung konnte nicht aktualisiert werden (Aktiv-Kennzeichen, Kostenstelle). Sie wird trotzdem zugeordnet. | Rechte und den Wert für Kostenstelle/Kürzel in der Quelle prüfen. | Quelle, Samedis |
| INFO | `Test mode: would create position '<Titel>'.` / `… department …` | Nur im Testmodus: würde im echten Lauf angelegt. | Schreibweise prüfen. Ein Tippfehler in der Quelle erzeugt eine Dublette. | Quelle |

> Steht `create_positions` / `create_departments` auf `false`, wird ein Titel, den es in
> Samedis.care nicht gibt, **ohne Log-Zeile** weggelassen. Fehlt Mitarbeitern die Position
> oder Abteilung, die Schreibweise in der Quelle mit Samedis.care vergleichen (bei
> Abteilungen auch das Kürzel).

## 4. Übersprungene Mitarbeiter (INFO, `SKIP:`)

Reine Datenfehler der Quelle. Der Datensatz wird weder angelegt noch geändert; alle anderen
Datensätze laufen normal durch. Datensatz in der Quelle korrigieren, der nächste Lauf importiert ihn.

| Level | Meldung | Bedeutung / Folge | Prüfen und korrigieren | Wo korrigieren |
| --- | --- | --- | --- | --- |
| INFO | `SKIP: Missing EmployeeNo for "<Nachname>".` | Spalte `Mitarbeiternr.` ist leer. Die Personalnummer ist der Schlüssel in Samedis.care, deshalb wird der Datensatz übersprungen. | Personalnummer pflegen. LDAP: prüfen, ob das gemappte Attribut (z. B. `employeeID`) am Konto gesetzt ist; oder Dienst-/Testkonten per `filter` ausschließen. | Quelle |
| INFO | `SKIP: No or invalid join date for "<Nachname>": <Wert>` | `Beitritt am` ist leer oder kein Datum. | Gültiges Datum eintragen, am besten `dd.MM.yyyy` oder ISO `yyyy-MM-dd`. Excel: Zelle als Datum formatieren, nicht als Text. LDAP: Rückfall auf `whenCreated`; gemapptes Attribut prüfen. | Quelle |
| INFO | `SKIP: Invalid left date for "<Nachname>": <Wert>` | `Austritt am` ist gefüllt, aber kein Datum (z. B. `-`, `n/a`, `unbefristet`). | Bei aktiven Mitarbeitern das Feld **leer** lassen, sonst ein gültiges Datum eintragen. | Quelle |
| INFO | `SKIP: Left date <Austritt> is before join date <Eintritt> for "<Nachname>".` | Austritt liegt vor dem Eintritt — typisch bei Wiedereintritt, wenn nur das Eintrittsdatum geändert wurde. | Daten korrigieren; bei Wiedereintritt das alte Austrittsdatum leeren. SAP: Konsolidierung prüfen (jüngster Eintrag je Personalnummer). | Quelle |
| INFO | `SKIP: Left date <Austritt>, please leave this field blank instead of using dates far in the future for "<Nachname>".` | Austrittsdatum mehr als 10 Jahre in der Zukunft (Platzhalter wie `31.12.9999`). | Feld leer lassen statt Platzhalterdatum. | Quelle |

Verwandte `INFO`-Zeilen, die **keine** Fehler sind, aber wichtig:

- `Reactivation detected for EmployeeNo <Nr>: clearing left, …` — LDAP-Konto wieder aktiviert; das Austrittsdatum in Samedis.care wird geleert.
- `Empty left for EmployeeNo <Nr>: clearing remote left='<Datum>'.` — die Quelle hat kein Austrittsdatum mehr; Samedis.care zieht nach. Ist das falsch, fehlt das Austrittsdatum in der Quelle.

## 5. Was das Log nicht zeigt

- **Gescheitertes Anlegen/Ändern eines Mitarbeiters.** Ein abgelehntes `POST`/`PUT` wird nur
  auf `DEBUG` protokolliert (`Status Code: 4xx …`) und zählt in der Abschlusszeile trotzdem
  als angelegt/geändert. Fehlen Mitarbeiter in Samedis.care, einmal mit `logging.level: 2`
  laufen lassen und nach `Status Code: 4` / `Status Code: 5` suchen. Die gesendete Payload
  steht direkt davor auf `DEBUG`; deren Werte (E-Mail, Handynummer, Daten) in der Quelle prüfen.
- **Doppelte Personalnummern in der Quelle.** Zwei Zeilen mit derselben `Mitarbeiternr.`
  ändern nacheinander denselben Datensatz in Samedis.care; die letzte Zeile gewinnt. Quelle
  auf Dubletten prüfen.

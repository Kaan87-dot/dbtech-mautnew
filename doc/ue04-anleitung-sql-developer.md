# Anleitung für Oracle SQL Developer - Übung 4

Diese Anleitung beschreibt Schritt für Schritt, wie Sie die PL/SQL-Implementierung der Mautberechnung in Oracle SQL Developer einrichten, testen und überprüfen.

## Voraussetzungen

- Oracle SQL Developer installiert
- Zugriff auf eine Oracle-Datenbank (lokal oder remote)
- Die Dateien aus diesem Repository verfügbar

## 1. Datenbank-Schema einrichten

### 1.1 Neue Verbindung anlegen

1. Öffnen Sie Oracle SQL Developer
2. Klicken Sie auf das **grüne Plus-Symbol** (+) in der linken Seitenleiste "Connections"
3. Geben Sie die Verbindungsinformationen ein:
   - **Name:** `Maut_Übung` (oder ein beliebiger Name)
   - **Username:** Ihr Datenbankbenutzer (z.B. `STUDENT` oder `MAUT_USER`)
   - **Password:** Ihr Passwort
   - **Hostname:** `localhost` (oder die IP Ihres DB-Servers)
   - **Port:** `1521` (Standard-Oracle-Port)
   - **Service Name/SID:** Ihr Oracle-Service-Name
4. Klicken Sie auf **"Test"**, um die Verbindung zu testen
5. Wenn erfolgreich, klicken Sie auf **"Connect"**

### 1.2 Schema und Testdaten laden

1. Klicken Sie mit der rechten Maustaste auf Ihre neue Verbindung und wählen Sie **"Open SQL Worksheet"**
2. Ein neues SQL-Worksheet-Fenster öffnet sich
3. Laden Sie das Setup-Skript:
   - **Option A (Empfohlen):** Klicken Sie auf **Datei → Öffnen** und navigieren Sie zu:
     ```
     <ihr-repository-pfad>/db/maut/setup_complete.sql
     ```
   - **Option B:** Führen Sie im Worksheet aus:
     ```sql
     @<absoluter-pfad>/db/maut/setup_complete.sql
     ```
     Beispiel:
     ```sql
     @C:/Projekte/dbtech-mautnew/db/maut/setup_complete.sql
     ```

4. Klicken Sie auf den **grünen "Run Script" Button** (F5) oder drücken Sie **F5**
5. Warten Sie, bis das Skript vollständig durchgelaufen ist
6. Überprüfen Sie im "Script Output"-Bereich unten, ob Fehler aufgetreten sind

### 1.3 Prüfung der Tabellenstruktur

Führen Sie folgende Queries aus, um zu prüfen, ob die Tabellen korrekt angelegt wurden:

```sql
-- Anzahl der Tabellen prüfen
SELECT COUNT(*) AS anzahl_tabellen 
FROM user_tables;

-- Alle Tabellen anzeigen
SELECT table_name 
FROM user_tables 
ORDER BY table_name;

-- Beispieldaten prüfen
SELECT COUNT(*) FROM fahrzeug;
SELECT COUNT(*) FROM mautabschnitt;
SELECT COUNT(*) FROM buchung;
```

## 2. Package installieren

### 2.1 Package-Spezifikation erstellen

1. Öffnen Sie ein neues SQL-Worksheet (falls noch nicht geöffnet)
2. Öffnen Sie die Datei `db/aufgaben/ue04/pkg.txt` in einem Texteditor
3. Kopieren Sie den **gesamten Inhalt** der Datei
4. Fügen Sie den Inhalt in das SQL-Worksheet ein
5. Führen Sie das Skript aus: **F5** oder klicken Sie auf "Run Script"
6. Überprüfen Sie die Ausgabe auf Fehler

**Inhalt von `pkg.txt`:**
```sql
create or replace package maut_service as

  unkown_vehicle exception;
  pragma exception_init(unkown_vehicle, -20001);
  invalid_vehicle_data exception;
  pragma exception_init(invalid_vehicle_data, -20002);
  already_cruised exception;
  pragma exception_init(already_cruised, -20003);

  procedure berechnemaut(
    p_mautabschnitt mautabschnitt.abschnitts_id%type,
    p_achszahl fahrzeug.achsen%type,
    p_kennzeichen fahrzeug.kennzeichen%type);
end maut_service;
```

### 2.2 Package-Body erstellen

1. Löschen Sie den Inhalt im Worksheet (Strg+A, dann Entf)
2. Öffnen Sie die Datei `db/aufgaben/ue04/pkg-body.txt` in einem Texteditor
3. Kopieren Sie den **gesamten Inhalt** der Datei
4. Fügen Sie den Inhalt in das SQL-Worksheet ein
5. Führen Sie das Skript aus: **F5**
6. Überprüfen Sie die Ausgabe auf Fehler

### 2.3 Kompilierungsfehler beheben

Falls Kompilierungsfehler auftreten:

1. Sehen Sie sich die Fehlermeldung im "Script Output" an
2. Typische Fehler:
   - **"Table or view does not exist"**: Schema nicht korrekt geladen
   - **"Invalid identifier"**: Tippfehler in Spaltennamen
   - **Syntaxfehler**: Fehlende Semikolons oder ungültige SQL-Syntax

3. Um detaillierte Fehler zu sehen, führen Sie aus:
   ```sql
   SELECT * FROM user_errors
   WHERE name = 'MAUT_SERVICE'
   ORDER BY sequence;
   ```

4. Nachdem Sie Fehler behoben haben, führen Sie das Package-Body-Skript erneut aus

### 2.4 Package-Status prüfen

```sql
-- Prüfen, ob Package existiert und gültig ist
SELECT object_name, object_type, status
FROM user_objects
WHERE object_name = 'MAUT_SERVICE'
ORDER BY object_type;
```

Erwartete Ausgabe:
- `MAUT_SERVICE | PACKAGE | VALID`
- `MAUT_SERVICE | PACKAGE BODY | VALID`

## 3. DBMS_OUTPUT aktivieren

Um Debug-Ausgaben der Prozedur zu sehen:

1. Im SQL-Worksheet: Klicken Sie auf **"View"** → **"Dbms Output"**
2. Ein neuer Bereich "Dbms Output" erscheint unten
3. Klicken Sie auf das **grüne Plus-Symbol** (+) im Dbms Output-Bereich
4. Wählen Sie Ihre Verbindung aus
5. Klicken Sie auf "OK"
6. Der Dbms Output ist nun aktiv und zeigt alle `DBMS_OUTPUT.PUT_LINE`-Ausgaben an

**Alternativ:** Aktivieren Sie DBMS_OUTPUT im Skript:
```sql
SET SERVEROUTPUT ON SIZE 1000000;
```

## 4. Manuelle Tests durchführen

### 4.1 Test 1: Unbekanntes Fahrzeug (erwartet: unkown_vehicle Exception)

```sql
-- Fahrzeug LDS 677 ist nicht registriert
BEGIN
  maut_service.berechnemaut(
    p_mautabschnitt => 1200,
    p_achszahl => 4,
    p_kennzeichen => 'LDS 677'
  );
  DBMS_OUTPUT.PUT_LINE('FEHLER: Keine Exception ausgelöst!');
EXCEPTION
  WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('Exception gefangen: ' || SQLCODE || ' - ' || SQLERRM);
END;
/
```

**Erwartete Ausgabe:** Exception mit SQLCODE `-20001` (unkown_vehicle)

### 4.2 Test 2: Falsche Achszahl (erwartet: invalid_vehicle_data Exception)

```sql
-- Fahrzeug HH 8499 hat 3 Achsen, aber 4 werden übermittelt
BEGIN
  maut_service.berechnemaut(
    p_mautabschnitt => 1200,
    p_achszahl => 4,
    p_kennzeichen => 'HH 8499'
  );
  DBMS_OUTPUT.PUT_LINE('FEHLER: Keine Exception ausgelöst!');
EXCEPTION
  WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('Exception gefangen: ' || SQLCODE || ' - ' || SQLERRM);
END;
/
```

**Erwartete Ausgabe:** Exception mit SQLCODE `-20002` (invalid_vehicle_data)

### 4.3 Test 3: Manuelles Verfahren - falsche Achszahl (erwartet: invalid_vehicle_data)

```sql
-- Fahrzeug B CV 8890 ist im manuellen Verfahren mit falscher Kategorie gebucht
BEGIN
  maut_service.berechnemaut(
    p_mautabschnitt => 1200,
    p_achszahl => 3,
    p_kennzeichen => 'B CV 8890'
  );
  DBMS_OUTPUT.PUT_LINE('FEHLER: Keine Exception ausgelöst!');
EXCEPTION
  WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('Exception gefangen: ' || SQLCODE || ' - ' || SQLERRM);
END;
/
```

**Erwartete Ausgabe:** Exception mit SQLCODE `-20002` (invalid_vehicle_data)

### 4.4 Test 4: Doppelbefahrung (erwartet: already_cruised Exception)

```sql
-- Fahrzeug DV 9413 NJ hat bereits Abschnitt 4174 befahren
BEGIN
  maut_service.berechnemaut(
    p_mautabschnitt => 4174,
    p_achszahl => 10,
    p_kennzeichen => 'DV 9413 NJ'
  );
  DBMS_OUTPUT.PUT_LINE('FEHLER: Keine Exception ausgelöst!');
EXCEPTION
  WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('Exception gefangen: ' || SQLCODE || ' - ' || SQLERRM);
END;
/
```

**Erwartete Ausgabe:** Exception mit SQLCODE `-20003` (already_cruised)

### 4.5 Test 5: Manuelles Verfahren - Erfolg

```sql
-- Fahrzeug B CV 8890 im manuellen Verfahren, korrekte Daten
SELECT * FROM buchung WHERE kennzeichen LIKE '%B CV 8890%' AND b_id = 1;

BEGIN
  maut_service.berechnemaut(
    p_mautabschnitt => 1200,
    p_achszahl => 4,
    p_kennzeichen => 'B CV 8890'
  );
  DBMS_OUTPUT.PUT_LINE('Erfolg: Manuelles Verfahren abgeschlossen');
END;
/

-- Prüfen: Buchung sollte jetzt Status 3 (abgeschlossen) haben
SELECT buchung_id, b_id, befahrungsdatum 
FROM buchung 
WHERE kennzeichen LIKE '%B CV 8890%' 
  AND abschnitts_id = 1200
ORDER BY buchung_id DESC;
```

**Erwartete Ausgabe:** 
- Keine Exception
- Buchung mit Status `B_ID = 3` (abgeschlossen)
- `BEFAHRUNGSDATUM` ist gesetzt

### 4.6 Test 6: Automatikverfahren - Erfolg

```sql
-- Fahrzeug M 6569 im Automatikverfahren, 5 Achsen
SELECT COUNT(*) AS anzahl_vor_test FROM mauterhebung;

BEGIN
  maut_service.berechnemaut(
    p_mautabschnitt => 1433,
    p_achszahl => 5,
    p_kennzeichen => 'M 6569'
  );
  DBMS_OUTPUT.PUT_LINE('Erfolg: Mauterhebung gespeichert');
END;
/

-- Prüfen: Neue Mauterhebung sollte existieren
SELECT COUNT(*) AS anzahl_nach_test FROM mauterhebung;

-- Letzte Mauterhebung anzeigen
SELECT * 
FROM mauterhebung 
WHERE maut_id = (SELECT MAX(maut_id) FROM mauterhebung);
```

**Erwartete Ausgabe:**
- Keine Exception
- Eine neue Zeile in `MAUTERHEBUNG`
- Kosten sollten ca. `0.68` EUR sein (Abschnitt 1433: 4100m, Mautsatz 16.7 Cent/km)

## 5. Ergebnisse überprüfen

### 5.1 Mauterhebung (Automatikverfahren) prüfen

```sql
-- Alle Mauterhebungen anzeigen
SELECT 
  me.maut_id,
  me.abschnitts_id,
  ma.name AS abschnitts_name,
  me.fzg_id,
  me.kosten,
  me.befahrungsdatum,
  mk.achszahl,
  mk.mautsatz_je_km
FROM mauterhebung me
JOIN mautabschnitt ma ON me.abschnitts_id = ma.abschnitts_id
JOIN mautkategorie mk ON me.kategorie_id = mk.kategorie_id
ORDER BY me.maut_id DESC;

-- Berechnungsprüfung für eine spezifische Mauterhebung
SELECT 
  me.maut_id,
  ma.laenge AS laenge_meter,
  mk.mautsatz_je_km AS mautsatz_cent_pro_km,
  ROUND((ma.laenge / 1000.0) * (mk.mautsatz_je_km / 100.0), 2) AS berechnet_eur,
  me.kosten AS gespeichert_eur
FROM mauterhebung me
JOIN mautabschnitt ma ON me.abschnitts_id = ma.abschnitts_id
JOIN mautkategorie mk ON me.kategorie_id = mk.kategorie_id
WHERE me.maut_id = (SELECT MAX(maut_id) FROM mauterhebung);
```

### 5.2 Buchungsstatus (Manuelles Verfahren) prüfen

```sql
-- Alle Buchungen mit Status anzeigen
SELECT 
  b.buchung_id,
  b.kennzeichen,
  bs.status AS buchungsstatus,
  b.abschnitts_id,
  ma.name AS abschnitts_name,
  b.buchungsdatum,
  b.befahrungsdatum,
  mk.achszahl AS gebuchte_achszahl
FROM buchung b
JOIN buchungstatus bs ON b.b_id = bs.b_id
JOIN mautabschnitt ma ON b.abschnitts_id = ma.abschnitts_id
JOIN mautkategorie mk ON b.kategorie_id = mk.kategorie_id
ORDER BY b.buchung_id DESC;

-- Statuswechsel prüfen (vor/nach Test)
SELECT 
  b_id,
  status,
  COUNT(*) AS anzahl
FROM buchung b
JOIN buchungstatus bs ON b.b_id = bs.b_id
GROUP BY b_id, status
ORDER BY b_id;
```

### 5.3 Fahrzeuge im Automatikverfahren

```sql
-- Alle Fahrzeuge mit aktivem Gerät
SELECT 
  f.kennzeichen,
  f.achsen,
  f.gewicht,
  s.mautschadstoffklasse,
  fg.status AS geraet_status,
  fg.typ AS geraet_typ
FROM fahrzeug f
JOIN fahrzeuggerat fg ON f.fz_id = fg.fz_id
JOIN schadstoffklasse s ON f.sskl_id = s.sskl_id
WHERE f.abmeldedatum IS NULL
  AND fg.status = 'active'
ORDER BY f.kennzeichen;
```

### 5.4 Fahrzeuge im Manuellen Verfahren

```sql
-- Alle offenen Buchungen
SELECT 
  b.kennzeichen,
  b.abschnitts_id,
  ma.name AS abschnitt,
  mk.achszahl,
  b.buchungsdatum,
  b.kosten
FROM buchung b
JOIN buchungstatus bs ON b.b_id = bs.b_id
JOIN mautabschnitt ma ON b.abschnitts_id = ma.abschnitts_id
JOIN mautkategorie mk ON b.kategorie_id = mk.kategorie_id
WHERE bs.status = 'offen'
ORDER BY b.kennzeichen, b.buchungsdatum DESC;
```

## 6. Fehlerbehandlung und Debugging

### 6.1 Package neu kompilieren

Falls Sie Änderungen am Package-Body vornehmen:

```sql
-- Package-Body löschen (optional)
DROP PACKAGE BODY maut_service;

-- Package komplett löschen (Spec + Body)
DROP PACKAGE maut_service;

-- Dann erneut pkg.txt und pkg-body.txt ausführen
```

### 6.2 Typische Fehler und Lösungen

| Fehlermeldung | Ursache | Lösung |
|---------------|---------|--------|
| `ORA-04043: object MAUT_SERVICE does not exist` | Package nicht installiert | Package-Spec und Body ausführen |
| `ORA-06550: PLS-00201: identifier must be declared` | Tabellenname falsch | Tabellennamen im Code prüfen |
| `ORA-01403: no data found` | Testdaten fehlen | setup_complete.sql erneut ausführen |
| `ORA-20001: Fahrzeug unbekannt` | Kennzeichen falsch | Kennzeichen in Testdaten prüfen |
| `ORA-00001: unique constraint violated` | Primärschlüssel-Konflikt | Sequence oder MAX+1 für IDs verwenden |

### 6.3 Debug-Ausgaben nutzen

Die Prozedur enthält umfangreiche Debug-Ausgaben. Aktivieren Sie DBMS_OUTPUT (siehe Abschnitt 3) und führen Sie Tests aus:

```sql
SET SERVEROUTPUT ON SIZE 1000000;

BEGIN
  maut_service.berechnemaut(1433, 5, 'M 6569');
END;
/
```

Die Ausgabe zeigt Ihnen:
- Welcher Verfahrenstyp erkannt wurde (Automatik/Manuell)
- Welche Achsprüfungen durchgeführt wurden
- Welche Berechnungen stattfanden
- Ob und welche Exceptions ausgelöst wurden

## 7. Aufräumen und Zurücksetzen

### 7.1 Testdaten zurücksetzen

```sql
-- Alle Mauterhebungen löschen
DELETE FROM mauterhebung;

-- Buchungsstatus zurücksetzen
UPDATE buchung SET b_id = 1, befahrungsdatum = NULL
WHERE b_id = 3;

COMMIT;

-- Dann erneut Testdaten laden
@<pfad>/db/maut/setup_complete.sql
```

### 7.2 Package deinstallieren

```sql
DROP PACKAGE maut_service;
```

## 8. Tipps und Best Practices

1. **Immer COMMIT ausführen:** Nach erfolgreichen Tests `COMMIT;` nicht vergessen
2. **Bei Fehlern ROLLBACK:** Bei unerwarteten Fehlern `ROLLBACK;` ausführen
3. **DBMS_OUTPUT nutzen:** Aktivieren Sie die Ausgabe für besseres Debugging
4. **Script Output prüfen:** Nach jedem Run Script die Ausgabe auf Fehler prüfen
5. **Verbindung trennen/neu verbinden:** Bei Problemen Verbindung neu aufbauen
6. **Backup der Testdaten:** Vor größeren Änderungen Testdaten sichern

## 9. Weiterführende Informationen

- **Oracle PL/SQL Dokumentation:** [Oracle Docs](https://docs.oracle.com/en/database/oracle/oracle-database/)
- **SQL Developer Benutzerhandbuch:** In SQL Developer unter "Help" → "SQL Developer Help"
- **Repository README:** Siehe `README.md` im Hauptverzeichnis für weitere Übungen

---

**Viel Erfolg bei der Bearbeitung von Übung 4!**

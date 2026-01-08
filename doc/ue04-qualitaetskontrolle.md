# Qualitätskontrolle und Review-Checkliste - Übung 4

Diese Checkliste hilft Ihnen zu überprüfen, ob Ihre PL/SQL-Implementierung der Mautberechnung korrekt und von ausreichender Qualität ist.

## 1. Fachliche Checkliste - Testfälle

### 1.1 Automatikverfahren - Erfolgsfall

**Testfall:** Fahrzeug M 6569, Abschnitt 1433, 5 Achsen

**Vorbedingungen:**
- Fahrzeug M 6569 ist in der DB registriert
- Fahrzeug hat ABMELDEDATUM = NULL (aktiv)
- Fahrzeug hat Schadstoffklasse 4 (C)
- Fahrzeug hat 5 Achsen in der DB
- Ein Fahrzeuggerät mit Status 'active' ist zugeordnet
- Abschnitt 1433 hat Länge 4100 Meter
- Mautkategorie für Schadstoffklasse 4, >= 5 Achsen: 16.7 Cent/km

**Erwartetes Verhalten:**
- ✅ Keine Exception wird ausgelöst
- ✅ Ein neuer Eintrag in MAUTERHEBUNG wird erstellt
- ✅ Kosten = (4100m / 1000) * (16.7 Cent / 100) = 0.6847 ≈ **0.68 EUR** (auf 2 Stellen gerundet)
- ✅ BEFAHRUNGSDATUM wird auf aktuellen Zeitstempel gesetzt
- ✅ FZG_ID des Fahrzeuggeräts wird gespeichert (nicht FZ_ID!)

**Test-SQL:**
```sql
BEGIN
  maut_service.berechnemaut(1433, 5, 'M 6569');
END;
/

SELECT * FROM mauterhebung 
WHERE maut_id = (SELECT MAX(maut_id) FROM mauterhebung);
-- Erwartete Kosten: 0.68
```

---

### 1.2 Manuelles Verfahren - Erfolgsfall

**Testfall:** Fahrzeug B CV 8890, Abschnitt 1200, 4 Achsen

**Vorbedingungen:**
- Fahrzeug B CV 8890 hat eine offene Buchung (B_ID = 1)
- Buchung hat ABSCHNITTS_ID = 1200
- Gebuchte Kategorie hat ACHSZAHL = "= 4"
- BEFAHRUNGSDATUM der Buchung ist NULL

**Erwartetes Verhalten:**
- ✅ Keine Exception wird ausgelöst
- ✅ Die Buchung wird auf Status B_ID = 3 (abgeschlossen) gesetzt
- ✅ BEFAHRUNGSDATUM wird auf aktuellen Zeitstempel gesetzt
- ✅ Kein neuer Eintrag in MAUTERHEBUNG (nur im Automatikverfahren)

**Test-SQL:**
```sql
-- Vorher prüfen
SELECT buchung_id, b_id, befahrungsdatum FROM buchung 
WHERE kennzeichen LIKE '%B CV 8890%' AND abschnitts_id = 1200;

BEGIN
  maut_service.berechnemaut(1200, 4, 'B CV 8890');
END;
/

-- Nachher prüfen
SELECT buchung_id, b_id, befahrungsdatum FROM buchung 
WHERE kennzeichen LIKE '%B CV 8890%' AND abschnitts_id = 1200;
-- Erwartung: B_ID = 3, BEFAHRUNGSDATUM gesetzt
```

---

### 1.3 Fehlerfall: Unbekanntes Fahrzeug

**Testfall:** Fahrzeug LDS 677, Abschnitt 1200, 4 Achsen

**Vorbedingungen:**
- Fahrzeug LDS 677 existiert nicht in der DB oder ist nicht aktiv
- Keine offene Buchung für dieses Kennzeichen

**Erwartetes Verhalten:**
- ✅ Exception `unkown_vehicle` wird ausgelöst (SQLCODE = -20001)
- ✅ Keine Änderungen in MAUTERHEBUNG oder BUCHUNG
- ✅ Fehlermeldung: "Fahrzeug unbekannt oder nicht registriert"

**Test-SQL:**
```sql
BEGIN
  maut_service.berechnemaut(1200, 4, 'LDS 677');
  DBMS_OUTPUT.PUT_LINE('FEHLER: Keine Exception!');
EXCEPTION
  WHEN OTHERS THEN
    IF SQLCODE = -20001 THEN
      DBMS_OUTPUT.PUT_LINE('✓ Korrekt: unkown_vehicle Exception');
    ELSE
      DBMS_OUTPUT.PUT_LINE('✗ Falsch: ' || SQLCODE || ' - ' || SQLERRM);
    END IF;
END;
/
```

---

### 1.4 Fehlerfall: Falsche Achszahl (Automatikverfahren)

**Testfall:** Fahrzeug HH 8499, Abschnitt 1200, übermittelt 4 Achsen

**Vorbedingungen:**
- Fahrzeug HH 8499 ist im Automatikverfahren (aktiv, mit Gerät)
- Fahrzeug hat in DB 3 Achsen gespeichert
- Übermittelte Achszahl: 4

**Erwartetes Verhalten:**
- ✅ Exception `invalid_vehicle_data` wird ausgelöst (SQLCODE = -20002)
- ✅ Keine Änderungen in MAUTERHEBUNG
- ✅ Fehlermeldung bezieht sich auf Achszahl-Inkonsistenz

**Test-SQL:**
```sql
BEGIN
  maut_service.berechnemaut(1200, 4, 'HH 8499');
  DBMS_OUTPUT.PUT_LINE('FEHLER: Keine Exception!');
EXCEPTION
  WHEN OTHERS THEN
    IF SQLCODE = -20002 THEN
      DBMS_OUTPUT.PUT_LINE('✓ Korrekt: invalid_vehicle_data Exception');
    ELSE
      DBMS_OUTPUT.PUT_LINE('✗ Falsch: ' || SQLCODE || ' - ' || SQLERRM);
    END IF;
END;
/
```

---

### 1.5 Fehlerfall: Falsche Achszahl (Manuelles Verfahren)

**Testfall:** Fahrzeug B CV 8890, Abschnitt 1200, übermittelt 3 Achsen

**Vorbedingungen:**
- Fahrzeug B CV 8890 hat eine offene Buchung
- Gebuchte Kategorie hat ACHSZAHL = "= 4"
- Übermittelte Achszahl: 3 (falsch!)

**Erwartetes Verhalten:**
- ✅ Exception `invalid_vehicle_data` wird ausgelöst (SQLCODE = -20002)
- ✅ Buchungsstatus bleibt unverändert (B_ID = 1)
- ✅ BEFAHRUNGSDATUM bleibt NULL

**Test-SQL:**
```sql
BEGIN
  maut_service.berechnemaut(1200, 3, 'B CV 8890');
  DBMS_OUTPUT.PUT_LINE('FEHLER: Keine Exception!');
EXCEPTION
  WHEN OTHERS THEN
    IF SQLCODE = -20002 THEN
      DBMS_OUTPUT.PUT_LINE('✓ Korrekt: invalid_vehicle_data Exception');
    ELSE
      DBMS_OUTPUT.PUT_LINE('✗ Falsch: ' || SQLCODE || ' - ' || SQLERRM);
    END IF;
END;
/
```

---

### 1.6 Fehlerfall: Doppelbefahrung

**Testfall:** Fahrzeug DV 9413 NJ, Abschnitt 4174, 10 Achsen

**Vorbedingungen:**
- Fahrzeug DV 9413 NJ hat eine Buchung für Abschnitt 4174
- Diese Buchung ist bereits abgeschlossen (B_ID = 3, BEFAHRUNGSDATUM gesetzt)
- Es gibt auch noch eine offene Buchung für dieses Fahrzeug

**Erwartetes Verhalten:**
- ✅ Exception `already_cruised` wird ausgelöst (SQLCODE = -20003)
- ✅ Keine Änderungen an bestehenden Buchungen
- ✅ Fehlermeldung bezieht sich auf Doppelbefahrung

**Test-SQL:**
```sql
BEGIN
  maut_service.berechnemaut(4174, 10, 'DV 9413 NJ');
  DBMS_OUTPUT.PUT_LINE('FEHLER: Keine Exception!');
EXCEPTION
  WHEN OTHERS THEN
    IF SQLCODE = -20003 THEN
      DBMS_OUTPUT.PUT_LINE('✓ Korrekt: already_cruised Exception');
    ELSE
      DBMS_OUTPUT.PUT_LINE('✗ Falsch: ' || SQLCODE || ' - ' || SQLERRM);
    END IF;
END;
/
```

---

### 1.7 Spezialfall: >= 5 Achsen (Automatikverfahren)

**Testfall:** Fahrzeug mit 5+ Achsen, verschiedene übermittelte Werte

**Vorbedingungen:**
- Fahrzeug hat 7 Achsen in der DB
- Mautkategorie hat ACHSZAHL = ">= 5"

**Erwartetes Verhalten:**
- ✅ Übermittlung von 5 Achsen: **Erfolg**
- ✅ Übermittlung von 6 Achsen: **Erfolg**
- ✅ Übermittlung von 7 Achsen: **Erfolg** (exakte Übereinstimmung)
- ✅ Übermittlung von 8+ Achsen: **Erfolg**
- ✅ Übermittlung von 4 Achsen: **invalid_vehicle_data Exception**

**Test-SQL:**
```sql
-- Fahrzeug mit 7 Achsen suchen
SELECT kennzeichen, achsen FROM fahrzeug 
WHERE achsen >= 5 AND abmeldedatum IS NULL
AND EXISTS (SELECT 1 FROM fahrzeuggerat WHERE fz_id = fahrzeug.fz_id AND status = 'active')
FETCH FIRST 1 ROWS ONLY;

-- Verschiedene Achszahlen testen
-- (Fahrzeug und Abschnitt entsprechend anpassen)
```

---

### 1.8 Spezialfall: >= 5 Achsen (Manuelles Verfahren)

**Testfall:** Buchung mit Kategorie ">= 5"

**Vorbedingungen:**
- Offene Buchung mit Kategorie ACHSZAHL = ">= 5"

**Erwartetes Verhalten:**
- ✅ Übermittlung von 5, 6, 7, 8+ Achsen: **Erfolg**
- ✅ Übermittlung von 4 oder weniger: **invalid_vehicle_data Exception**

---

## 2. Technische Checkliste

### 2.1 Code-Qualität und Lesbarkeit

- [ ] **Einrückung konsistent:** PL/SQL-Code ist sauber eingerückt (2 oder 4 Spaces)
- [ ] **Sprechende Variablennamen:** Variablen haben Präfixe (v_ für Variablen, p_ für Parameter)
- [ ] **Kommentare vorhanden:** Wichtige Abschnitte sind kommentiert (z.B. "Automatikverfahren", "Achsprüfung")
- [ ] **Keine Magic Numbers:** Zahlen wie 1, 3, 5 sind durch Kommentare erklärt (z.B. B_ID = 1 bedeutet "offen")
- [ ] **Logische Struktur:** Code ist in klar erkennbare Blöcke unterteilt

### 2.2 Exception Handling

- [ ] **Korrekte Exception-Nummern:**
  - `unkown_vehicle`: -20001 ✓
  - `invalid_vehicle_data`: -20002 ✓
  - `already_cruised`: -20003 ✓
- [ ] **raise_application_error verwendet:** Exceptions werden mit korrekter Syntax ausgelöst
- [ ] **Aussagekräftige Fehlermeldungen:** Jede Exception hat eine verständliche Nachricht
- [ ] **Exception-Reihenfolge korrekt:** Prüfungen erfolgen in der richtigen Reihenfolge (erst Achsen, dann Doppelbefahrung)

### 2.3 Datenbankoperationen

- [ ] **SELECT mit WHERE-Klauseln:** Queries filtern korrekt nach Kennzeichen, Status, etc.
- [ ] **TRIM auf Kennzeichen:** Leerzeichen in Kennzeichen werden berücksichtigt (`TRIM(kennzeichen)`)
- [ ] **NULL-Checks:** `ABMELDEDATUM IS NULL` wird geprüft
- [ ] **JOIN korrekt:** Fahrzeug und Fahrzeuggerät werden über FZ_ID verknüpft
- [ ] **ROWNUM = 1 bei Bedarf:** Bei mehreren möglichen Ergebnissen wird eindeutiges Ergebnis geholt

### 2.4 Berechnungen (Automatikverfahren)

- [ ] **Einheiten korrekt umgerechnet:**
  - Länge: Meter → Kilometer (/ 1000)
  - Mautsatz: Cent → Euro (/ 100)
- [ ] **Formel korrekt:** `(Länge_m / 1000) * (Mautsatz_Cent / 100)`
- [ ] **Runden auf 2 Stellen:** `ROUND(..., 2)` wird verwendet
- [ ] **Datentyp korrekt:** Kosten als `NUMBER(8,2)` gespeichert

### 2.5 Achsprüfung

- [ ] **Direkter Vergleich für 2-4 Achsen:** `!=` oder `<>` Operator verwendet
- [ ] **>= 5 Achsen Logik korrekt:**
  - Im Automatikverfahren: Wenn DB-Achsen >= 5, dann prüfe ob übermittelt >= 5
  - Im manuellen Verfahren: Wenn Kategorie ">= 5", dann prüfe ob übermittelt >= 5
- [ ] **String-Parsing korrekt:** Bei Kategorie wird "= 3" oder ">= 5" korrekt geparst

### 2.6 Datenbank-Integrität

- [ ] **Primary Key Generation:** MAUT_ID wird mit `MAX(maut_id) + 1` oder Sequence erzeugt
- [ ] **COMMIT ausgeführt:** Nach erfolgreichen INSERT/UPDATE wird committed
- [ ] **Keine redundanten Updates:** Es werden nur notwendige Felder aktualisiert
- [ ] **Foreign Keys gültig:** FZG_ID, KATEGORIE_ID, ABSCHNITTS_ID existieren in Referenztabellen

### 2.7 Verfahrensunterscheidung

- [ ] **Automatikverfahren korrekt erkannt:**
  - Fahrzeug über Kennzeichen gefunden
  - ABMELDEDATUM IS NULL
  - Fahrzeuggerät STATUS = 'active'
- [ ] **Manuelles Verfahren korrekt erkannt:**
  - Buchung mit Kennzeichen existiert
  - B_ID = 1 (Status "offen")
- [ ] **Priorisierung klar:** Automatikverfahren wird zuerst geprüft
- [ ] **Fallback auf Exception:** Wenn weder Automatik noch Manuell → unkown_vehicle

### 2.8 Update-Logik (Manuelles Verfahren)

- [ ] **Richtiger Status gesetzt:** B_ID wird von 1 auf 3 geändert
- [ ] **BEFAHRUNGSDATUM gesetzt:** `SYSTIMESTAMP` wird verwendet
- [ ] **WHERE-Klausel korrekt:** Nur die richtige Buchung wird aktualisiert (via BUCHUNG_ID)
- [ ] **Keine Race Conditions:** Update bezieht sich auf eindeutige BUCHUNG_ID

### 2.9 Insert-Logik (Automatikverfahren)

- [ ] **Alle Pflichtfelder gesetzt:**
  - MAUT_ID ✓
  - ABSCHNITTS_ID ✓
  - FZG_ID (nicht FZ_ID!) ✓
  - KATEGORIE_ID ✓
  - BEFAHRUNGSDATUM ✓
  - KOSTEN ✓
- [ ] **Zeitstempel korrekt:** SYSTIMESTAMP (nicht SYSDATE für Timestamps)

### 2.10 Debug-Ausgaben (optional, aber empfohlen)

- [ ] **DBMS_OUTPUT verwendet:** Für Debugging-Zwecke
- [ ] **Aussagekräftige Ausgaben:** "Automatikverfahren gefunden", "Achsprüfung erfolgreich", etc.
- [ ] **Fehler dokumentiert:** Bei Exceptions wird der Grund ausgegeben

---

## 3. Test-Execution Checkliste

### 3.1 Alle JUnit-Tests ausführen (optional)

Falls das Java-Projekt konfiguriert ist:

```bash
# In der IDE oder via Kommandozeile
mvn test -Dtest=MautProzedurImplTest
```

**Erwartung:** Alle 6 Tests (`testMauterhebung_1` bis `testMauterhebung_6`) bestehen.

**Hinweis:** Die JUnit-Tests verwenden DBUnit, um Testdaten aus `test-data/ue03-04/` zu laden. Die Tests rufen die PL/SQL-Prozedur über `MautProzedurImpl.java` auf, welche intern `CallableStatement` verwendet.

**Ablauf der Tests:**
1. `@BeforeClass`: Testdaten werden geladen (CSV → DB)
2. Test ausgeführt: `maut.berechneMaut(...)` → PL/SQL-Prozedur wird aufgerufen
3. Assertions: Ergebnis in DB wird geprüft (z.B. neue Zeile in MAUTERHEBUNG, Status-Update in BUCHUNG)
4. `@AfterClass`: Verbindung geschlossen

**Falls Tests fehlschlagen:**
- Prüfen Sie die Logs auf SQL-Fehler
- Verifizieren Sie, dass Package korrekt installiert ist
- Stellen Sie sicher, dass Testdaten korrekt geladen sind

### 3.2 Manuelle SQL-Tests durchführen

Führen Sie alle Tests aus Abschnitt 1 (Fachliche Checkliste) manuell in SQL Developer aus:

- [ ] Test 1.1: Automatikverfahren Erfolg
- [ ] Test 1.2: Manuelles Verfahren Erfolg
- [ ] Test 1.3: Unbekanntes Fahrzeug
- [ ] Test 1.4: Falsche Achszahl (Automatik)
- [ ] Test 1.5: Falsche Achszahl (Manuell)
- [ ] Test 1.6: Doppelbefahrung
- [ ] Test 1.7: >= 5 Achsen (Automatik)
- [ ] Test 1.8: >= 5 Achsen (Manuell)

### 3.3 Edge Cases testen

- [ ] **Leerzeichen in Kennzeichen:** `'  HH 8499  '` sollte funktionieren (wegen TRIM)
- [ ] **Groß-/Kleinschreibung:** `'hh 8499'` vs. `'HH 8499'` (DB ist case-insensitive für VARCHAR2)
- [ ] **Sehr lange Abschnitte:** Teste mit Abschnitt > 10 km
- [ ] **Kosten = 0:** Teste mit sehr kurzen Abschnitten (sollte trotzdem funktionieren)
- [ ] **Mehrere aktive Geräte:** Fahrzeug mit 2 Geräten (ROWNUM = 1 sollte das Problem lösen)

---

## 4. Performance und Best Practices

### 4.1 Query-Performance

- [ ] **Indizes vorhanden:** Tabellen haben Indizes auf Kennzeichen, FZ_ID, FZG_ID (siehe create.sql)
- [ ] **Keine Full Table Scans:** WHERE-Klauseln nutzen indizierte Spalten
- [ ] **ROWNUM statt FETCH FIRST:** Bei Oracle < 12c verwenden Sie `ROWNUM = 1` statt `FETCH FIRST 1 ROWS ONLY`

### 4.2 Transaktionsverhalten

- [ ] **Atomarität:** Jeder Aufruf von `berechnemaut` ist eine atomare Transaktion
- [ ] **COMMIT nur bei Erfolg:** COMMIT wird nur ausgeführt, wenn keine Exception auftritt
- [ ] **ROLLBACK bei Exception:** Bei Fehlern wird automatisch gerollt back (PL/SQL-Default)
- [ ] **Keine langen Transaktionen:** Prozedur terminiert schnell (< 1 Sekunde)

### 4.3 Sicherheit

- [ ] **SQL Injection vermieden:** Da %TYPE verwendet wird, keine String-Konkatenation in SQL
- [ ] **Exception Handling vollständig:** Alle möglichen Fehler werden abgefangen
- [ ] **Keine sensiblen Daten in Exceptions:** Fehlermeldungen enthalten keine Passwörter/Secrets

---

## 5. Dokumentation

- [ ] **Code-Kommentare:** Wichtige Abschnitte sind kommentiert
- [ ] **README-Update:** Falls erforderlich, README.md aktualisieren
- [ ] **Anleitung vorhanden:** `ue04-anleitung-sql-developer.md` ist verfügbar
- [ ] **Testdokumentation:** Diese Checkliste ist ausgefüllt

---

## 6. Zusammenfassung - Abnahmekriterien

Die Implementierung ist **akzeptabel**, wenn:

✅ **Alle 6 Testfälle** aus der fachlichen Checkliste erfolgreich sind  
✅ **Alle 3 Exceptions** korrekt ausgelöst werden (richtiger SQLCODE)  
✅ **Automatikverfahren** erstellt Mauterhebung mit korrekten Kosten (auf 2 Stellen gerundet)  
✅ **Manuelles Verfahren** aktualisiert Buchungsstatus und Befahrungsdatum  
✅ **Achsprüfung** funktioniert für 2-4 Achsen (exakt) und >= 5 Achsen  
✅ **Code ist lesbar** und strukturiert  
✅ **Keine SQL-Fehler** beim Kompilieren oder Ausführen  
✅ **Testdaten korrekt geladen** (setup_complete.sql erfolgreich)

---

**Hinweis:** Diese Checkliste dient als Orientierung. Eine erfolgreiche Ausführung aller Tests garantiert nicht die Abwesenheit von Fehlern, aber erhöht die Wahrscheinlichkeit einer korrekten Implementierung erheblich.

**Viel Erfolg bei der Qualitätskontrolle!**

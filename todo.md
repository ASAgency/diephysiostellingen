# Die Physiotherapeuten Stellingen - Projekt TODO

## Phase 1: Datenbankschema & Backend-Struktur
- [x] Datenbankschema entwerfen (Patienten, Therapeuten, Termine, Rezepte, Rollen)
- [x] Drizzle-Migrationen generieren und anwenden
- [x] Backend-Router für Termine, Patienten, Therapeuten strukturieren
- [x] Authentifizierung und Rollen-System implementieren

## Phase 2: Öffentliche Website
- [x] Responsive Startseite mit Praxisbeschreibung
- [ ] Team-Vorstellung mit Therapeuten-Profilen (ENTFERNT)
- [x] Leistungsübersicht (Physiotherapie, Manuelle Therapie, Krankengymnastik)
- [ ] Kontaktseite mit Google Maps (Olloweg 22, Hamburg)
- [x] Öffnungszeiten und Telefon prominent darstellen
- [x] Impressum und Datenschutzerklärung
- [ ] Cookie-Banner implementieren
- [ ] Google Business Schema Markup
- [x] BUGFIX: Markennamen ändern (DiPhysio → Die Physiotherapeuten Stellingen)

## Phase 3: Online-Terminbuchung (öffentlich)
- [x] BUGFIX: Terminbuchungsseite komplett reparieren
- [x] BUGFIX: Nur Behandlungsart-Auswahl (keine Therapeuten-Auswahl)
- [x] Kalenderansicht mit Echtzeit-Verfügbarkeit (Basis)
- [x] FEATURE: Ausgebuchte Zeiten deaktivieren/grau anzeigen
- [ ] Rezept-Upload für GKV-Patienten
- [x] Patientendaten-Erfassung bei Buchung
- [ ] Bestätigungs-E-Mail nach Buchung
- [ ] Wartelisten-Management bei vollen Slots
- [x] BUGFIX: Nested anchor tags beheben

## Phase 4: Patientenportal (ABGESCHLOSSEN)
- [x] Sichere Authentifizierung (OAuth)
- [x] Digitale Anamnese vor Erstbesuch (Basis)
- [x] Übersicht vergangener und kommender Termine
- [ ] Dokumenten-Upload (Rezepte, Arztbriefe) - AUSSTEHEND
- [ ] Dokumenten-Download - AUSSTEHEND
- [x] Absage- und Umbuchungsfunktion

## Phase 5: Therapeuten-Login & Patientenverwaltung (IN ARBEIT)
- [ ] Therapeuten-Login mit Rollenbasiertem Zugang
- [ ] Patientenverwaltung mit Stammdaten
- [ ] Patientenhistorie und Notizen
- [ ] Terminbestätigung, -absage, -umbuchung
- [ ] Kalenderansicht (Tages-, Wochen-, Monatsansicht)
- [ ] Auslastungsreporting

## Phase 6: E-Mail-Benachrichtigungen & Erinnerungen (TEILWEISE ABGESCHLOSSEN)
- [x] E-Mail-Bestätigung nach Buchung
- [ ] E-Mail-Erinnerung 24h vor Termin (AUSSTEHEND - benötigt Cron-Job)
- [ ] E-Mail-Erinnerung 2h vor Termin (AUSSTEHEND - benötigt Cron-Job)
- [ ] E-Mail-Benachrichtigung bei Absage/Umbuchung (AUSSTEHEND)
- [ ] Automatisierte Kommunikation konfigurierbar

## Phase 7b: Therapeuten-Login (ABGESCHLOSSEN)
- [x] Therapeuten-Login mit OAuth
- [x] Therapeuten-Login mit Passwort
- [x] Erzwungene Passwortänderung beim ersten Login
- [x] Passwort-Hashing mit PBKDF2
- [x] Standard-Therapeuten-Account erstellt (therapeut@physiotherapeuten-stellingen.de / DEMO1234)
- [x] Therapeuten-Dashboard mit Kalender (bereits vorhanden)
- [x] Patientenverwaltung (bereits vorhanden)
- [x] Terminbestätigung und -absage (bereits vorhanden)
- [x] Patientennotizen (bereits vorhanden)

## Phase 7: Rezept-Upload & Wartelisten (NICHT BENÖTIGT)
- [ ] Rezept-Upload für GKV-Patienten - NICHT BENÖTIGT
- [ ] Wartelisten-System für ausgebuchte Zeiten - NICHT BENÖTIGT
- [ ] Benachrichtigung bei Verfügbarkeit - NICHT BENÖTIGT

## Phase 8: DSGVO-Compliance & Sicherheit
- [ ] DSGVO-Konformität überprüfen
- [ ] Verschlüsselte Datenübertragung (HTTPS/TLS)
- [ ] Datenschutzerklärung DSGVO-konform
- [ ] Recht auf Auskunft implementieren
- [ ] Recht auf Löschung implementieren
- [ ] Recht auf Datenportabilität
- [ ] Security-Tests durchführen
- [ ] Penetrationstests vor Launch

## Phase 9: Testing & Optimierung
- [ ] Vitest Unit-Tests für kritische Funktionen
- [ ] Responsive Design testen (Mobile, Tablet, Desktop)
- [ ] Cross-Browser-Tests (Chrome, Firefox, Safari, Edge)
- [ ] Barrierefreiheit WCAG 2.1 AA prüfen
- [ ] Ladezeit-Optimierung (Ziel: < 2 Sekunden)
- [ ] Core Web Vitals optimieren
- [ ] E-Mail-Vorlagen testen
- [ ] Fehlerbehandlung und Edge Cases

## Phase 10: Finalisierung & Launch
- [ ] Alle Features integriert und getestet
- [ ] Dokumentation erstellen
- [ ] Deployment vorbereiten
- [ ] Checkpoint erstellen
- [ ] Ergebnis an Nutzer liefern

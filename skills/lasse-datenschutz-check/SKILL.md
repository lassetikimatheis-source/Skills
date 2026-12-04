---
name: lasse-datenschutz-check
description: "Prüft ein Vorhaben von VYRA oder eines Kundenprojekts (Tool, Anbieter, App, Prozess) auf DSGVO; liefert Ampel, To-dos und Fragen für Kunde oder Datenschutzbeauftragten. Bei \"Datenschutz prüfen\" ohne Menges-Bezug, \"ist meine App DSGVO-konform\". Für Menges-Vorhaben stattdessen datenschutz-vorhaben-pruefen."
---

# Datenschutz-Check (neutral)

Prüft EIN Vorhaben gegen DSGVO, BDSG und TDDDG. Ergebnis: Ampel, To-dos und Fragenliste. Erstellt keine Datenschutz-Dokumente selbst (DSE, AVV, TOM, DSFA), sondern nennt sie als To-do. Immer mit dem Hinweis: keine Rechtsberatung.

```
- [ ] 1. Fragen stellen
- [ ] 2. Anbieter recherchieren
- [ ] 3. DSGVO-Prüfung nach Themen
- [ ] 4. Ergebnis liefern
```

### 1. Fragen stellen
Eine Runde mit dem Frage-Tool, nur was fehlt:
- Wer ist verantwortlich: VYRA selbst, oder VYRA baut für einen Kunden (dann ist VYRA meist Auftragsverarbeiter)?
- Welche Daten von wem (Kunden, Endnutzer, Mitarbeiter, Gesundheits- oder Fitnessdaten)?
- Wohin fließen die Daten: Anbieter, Serverstandort, KI-Dienst, Analytics, Zahlungsanbieter?
- Wer hat Zugriff, wie lange wird gespeichert? Gibt es schon Datenschutzerklärung und AVVs? (falls ja: hochladen lassen)

### 2. Anbieter recherchieren
Per Websuche, mit Quelle und Datum: Sitz und Konzernmutter, Verarbeitungsregion, AVV/DPA verfügbar, Training mit Kundendaten, Speicherdauer, Zertifizierung im EU-US Data Privacy Framework und dessen aktueller Stand, bei KI die Pflichten aus dem EU AI Act.

### 3. DSGVO-Prüfung nach Themen
Bewertung: 🟢 erfüllt · 🟡 lösbar, To-do · 🔴 Blocker · ⚪ nicht prüfbar (Dokument fehlt). Nur Punkte, die das Vorhaben berührt:
1. Rollen und Verträge (Art. 4, 24, 26, 28): AVV mit jedem Dienstleister, Unterauftragsverarbeiter.
2. Rechtsgrundlage je Zweck (Art. 6), besondere Kategorien (Art. 9, z. B. Gesundheits- und Fitnessdaten → Einwilligung).
3. Datenminimierung und Privacy by Default (Art. 5, 25).
4. Drittland (Art. 44 ff.): US-Anbieter, auch bei EU-Servern mit US-Mutter. Übermittlungsinstrument und Fallback nennen.
5. Transparenz (Art. 13/14): Datenschutzerklärung in App und Website, Impressum.
6. Cookies und Tracking (§ 25 TDDDG): Einwilligung vor nicht notwendigen Cookies und SDKs.
7. KI (Art. 22, AI Act): Mensch entscheidet, Kennzeichnung.
8. Sicherheit (Art. 32): Row Level Security, 2FA, Verschlüsselung, Logs, keine Echtdaten in Tests.
9. Dokumentation: Verarbeitungsverzeichnis (Art. 30), DSFA nötig? (Art. 35).
10. Betroffenenrechte und Löschung (Art. 15–21): Konto löschen, Export, Fristen, Backups.
11. Datenpannen (Art. 33): 72-Stunden-Prozess.

### 4. Ergebnis liefern
Als Dokument über `lasse-dokument` oder im Chat, wenn kurz: Gesamtampel oben, Tabelle Thema · Ampel · Begründung · Rechtsgrundlage · To-do · zuständig, 🔴 zuerst. Danach die Fragen an Kunde oder DSB, je als konkrete Frage. Unten Quellen mit Datum und der Hinweis „keine Rechtsberatung“. Im Chat nur Gesamtampel + Blocker in 2–3 Sätzen.

## Selbstverbesserung
Korrigiert der Nutzer oder ein DSB eine Bewertung: Regel in Schritt 3 anpassen. Löschtest nach jeder Ergänzung.

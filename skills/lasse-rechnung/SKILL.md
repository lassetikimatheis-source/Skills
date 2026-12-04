---
name: lasse-rechnung
description: "Erstellt eine Rechnung für VYRA (z. B. Projektrechnung an einen Kunden) als PDF/Word mit allen Pflichtangaben nach § 14 UStG. Bei \"erstelle eine Rechnung\", \"Rechnung an …\", \"Projekt abrechnen\"."
---

# Rechnung erstellen

Baut eine korrekte Rechnung als .pdf (und .docx). Ein Job: eine Rechnung pro Lauf. Layout über `lasse-dokument`.

```
- [ ] 1. Daten sammeln
- [ ] 2. Positionen abstimmen
- [ ] 3. Rechnung bauen
- [ ] 4. Pflichtangaben prüfen
- [ ] 5. Liefern
```

### 1. Daten sammeln
Eine Fragerunde, nur was fehlt:
- Kunde mit vollständiger Adresse
- Leistung und Leistungszeitraum (z. B. „01.02.–30.04.2027“)
- Bezug: Angebot oder Vertrag (Nummer, Datum)
- Umsatzsteuer: 19 % oder Kleinunternehmer (§ 19 UStG)
- Rechnungsnummer: nächste fortlaufende Nummer (Format `RE-JJJJ-NNN`); bei Unklarheit nachfragen, nie raten

Absenderdaten (Name, Anschrift, Steuernummer oder USt-IdNr., Bankverbindung) gibt der Nutzer einmal an; danach liegen sie im Skill als feste Werte, die der Nutzer selbst einträgt. Bankdaten nie erfinden.

### 2. Positionen abstimmen
Tabelle zeigen (Pos. | Leistung | Menge | Einheit | Einzelpreis | Gesamt) und auf Freigabe warten. Abschläge und Anzahlungen aus früheren Rechnungen abziehen.

### 3. Rechnung bauen
Briefkopf mit Absender und Empfänger, rechts Rechnungsnummer, Rechnungsdatum, Leistungszeitraum, ggf. Kundennummer. Betreff „Rechnung <Nummer>“. Positionstabelle, netto, USt 19 % mit Betrag (oder Hinweis „Gemäß § 19 UStG wird keine Umsatzsteuer berechnet.“), Gesamtbetrag. Zahlungsziel (Standard 14 Tage, mit Datum) und Bankverbindung. Fußzeile mit Steuernummer bzw. USt-IdNr.

### 4. Pflichtangaben prüfen (§ 14 Abs. 4 UStG)
Vollständiger Name und Anschrift von Absender und Empfänger · Steuernummer oder USt-IdNr. · Rechnungsdatum · fortlaufende Rechnungsnummer · Menge und Art der Leistung · Leistungszeitpunkt bzw. -zeitraum · Entgelt nach Steuersätzen · Steuersatz und Steuerbetrag oder Hinweis auf die Befreiung. Summen nachrechnen. Fehlt etwas: nicht liefern, sondern nachfragen.

### 5. Liefern
`JJJJ-MM-TT_Rechnung_<Nummer>_<Kunde>.pdf` senden. Im Chat: Betrag, Fälligkeitsdatum. Hinweis: Ab 2027/2028 kann im B2B-Bereich je nach Umsatz eine E-Rechnung (XRechnung/ZUGFeRD) Pflicht sein. Wenn das zutrifft, ein passendes Rechnungsprogramm nutzen.

## Hinweis
Keine Steuerberatung, Sonderfälle mit dem Steuerberater klären.

## Selbstverbesserung
Feste Absenderdaten und Standards nach Bestätigung in Schritt 1 eintragen. Löschtest nach jeder Ergänzung.

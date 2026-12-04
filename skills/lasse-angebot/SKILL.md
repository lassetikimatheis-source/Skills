---
name: lasse-angebot
description: "Erstellt ein Angebot für VYRA an einen Kunden (Software, App, Beratung, Projektarbeit) als Word/PDF: Leistungsbeschreibung, Positionen, Preise, Zahlungs- und Gültigkeitsbedingungen. Bei \"erstelle ein Angebot\", \"Angebot für …\", \"was biete ich an für …\"."
---

# Angebot erstellen

Baut ein kundenfertiges Angebot als .docx und .pdf. Ein Job: ein Angebot pro Lauf. Layout über `lasse-dokument`.

```
- [ ] 1. Eckdaten klären
- [ ] 2. Leistungen und Preise abstimmen
- [ ] 3. Angebot bauen
- [ ] 4. Prüfen
- [ ] 5. Liefern
```

### 1. Eckdaten klären
Eine Fragerunde mit dem Frage-Tool, nur was fehlt:
- Kunde: Firma, Ansprechpartner, Adresse
- Projekt und Ziel des Kunden in einem Satz
- Preismodell: Festpreis · Stundensatz/Aufwand · Pauschale pro Monat · Mischform
- Umsatzsteuer: 19 % ausweisen oder Kleinunternehmer (§ 19 UStG, dann ohne USt mit Hinweis)

Feste Regel: Ist der Leistungsumfang unklar, zuerst den Umfang erfragen und nie Preise raten. Stundensätze und Preise kommen vom Nutzer. Liegt eine Kalkulation aus `lasse-kostenkalkulation` vor, deren Zahlen übernehmen.

### 2. Leistungen und Preise abstimmen
Positionstabelle zeigen (Pos. | Leistung | Menge | Einheit | Einzelpreis | Gesamt) und auf Freigabe warten. Leistungen konkret formulieren: was geliefert wird, was ausdrücklich nicht enthalten ist und wie viele Korrekturschleifen es gibt.

### 3. Angebot bauen
Aufbau:
1. Briefkopf: Absender VYRA mit Adresse und Kontakt, Empfänger, Ort und Datum oben rechts, Angebotsnummer (`ANG-JJJJ-NNN`), Gültig bis (Standard 30 Tage).
2. Betreff „Angebot: <Projekt>“, kurze persönliche Einleitung (2–3 Sätze: Bezug zum Gespräch, Ziel des Kunden).
3. Ausgangslage und Ziel (kurz).
4. Leistungsumfang je Paket bzw. Phase, mit Ergebnis.
5. Nicht enthalten / Annahmen.
6. Preistabelle: Positionen, Zwischensumme netto, USt 19 % oder Kleinunternehmer-Hinweis, Gesamtbetrag. Zahlen rechtsbündig, in € mit 2 Nachkommastellen.
7. Zeitplan (Meilensteine).
8. Konditionen: Zahlungsziel (Standard 14 Tage), Abschlag bei Projekten (z. B. 30 % bei Auftrag), Nutzungsrechte, Hinweis auf weitere Arbeit nach Aufwand zum Stundensatz.
9. Nächster Schritt: wie der Kunde annimmt (Unterschrift oder Antwortmail), Unterschriftsfeld.

### 4. Prüfen
Summen nachrechnen (Positionen → netto → USt → brutto), Gültigkeitsdatum, Angebotsnummer, Kundenname überall gleich geschrieben. Keine erfundenen Preise oder Leistungen. Seitenbilder ansehen.

### 5. Liefern
`JJJJ-MM-TT_Angebot_<Kunde>.docx` + .pdf senden. Im Chat: Gesamtbetrag, Gültigkeit, offene Punkte. Auf Wunsch eine Begleitmail über `lasse-mail`.

## Hinweis
Keine Rechts- oder Steuerberatung: AGB und steuerliche Fragen mit Steuerberater klären.

## Selbstverbesserung
Bestätigte Standardwerte (Stundensatz, Zahlungsziel, Textbausteine) in Schritt 1 und 3 aufnehmen. Löschtest nach jeder Ergänzung.

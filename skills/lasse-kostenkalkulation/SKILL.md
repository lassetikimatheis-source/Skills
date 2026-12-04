---
name: lasse-kostenkalkulation
description: "Erstellt eine interaktive Excel-Kostenkalkulation für ein Software-Projekt oder Produkt von VYRA (Hosting, KI-API, Abos, Lizenzen, Projektstunden), mit Schaltern und 12/36-Monats-Sicht. Bei \"Kostenkalkulation\", \"was kostet das Projekt\", \"rechne die Betriebskosten\" ohne Menges-OS-Bezug. Für Menges OS stattdessen menges-os-kostenkalkulation."
---

# Kostenkalkulation (neutral)

Baut eine formelbasierte Excel-Datei, die die Kosten eines Projekts oder Produkts berechnet. Ein Job: Kosten rechnen. Für Kundenpreise ist `lasse-angebot` zuständig.

```
- [ ] 1. Eingaben sammeln
- [ ] 2. Preise recherchieren
- [ ] 3. Workbook bauen (xlsx-Skill laden)
- [ ] 4. Prüfen
- [ ] 5. Liefern
```

### 1. Eingaben sammeln
Immer zuerst fragen, eine Runde mit bis zu 4 Fragen: Projekt bzw. Produkt und welche Positionen (Hosting, Datenbank, KI-API, Abos, Domains, App-Stores, Lizenzen, Projektstunden), Mengen (Nutzer, Anfragen pro Monat), Stundensatz, netto/brutto und ob Kleinunternehmerregelung gilt.

Regeln:
- Unbekannte Preise selbst recherchieren. Nicht recherchierbare Werte (Stunden): 0 eintragen und gelb markieren. Nie erfundene Zahlen in Summen.
- „eventuell“ = Ja/Nein-Schalter, Standard „Ja“. Alternativen (z. B. Supabase vs. Hetzner) = Dropdown, nur die gewählte zählt.
- Liegt schon eine Kalkulation vor: nur Annahmen und Quellen ändern, Struktur und Formeln behalten.

### 2. Preise recherchieren
Jede Fremdpreis-Position aktuell recherchieren, mit Quelle und Datum (z. B. Anbieter-Preisseiten, Claude-API-Preise, Wechselkurs USD→EUR vom Tag).

### 3. Workbook bauen
Zuerst den Skill `xlsx` laden. Blätter:
- **Übersicht** (1. Blatt): links ein gelbes Steuerpult mit allen Schaltern (Ja/Nein, Dropdowns, Mengen mit Gültigkeitsprüfung), rechts das Ergebnis: laufend pro Monat, Einmalkosten, 12 und 36 Monate, pro Nutzer. Darunter Kategorien per SUMIFS und eine Kontrollzelle „OK“.
- **Annahmen:** Preise und technische Annahmen mit Quelle.
- **API-Kalkulation** (wenn KI beteiligt): Kosten pro Anfrage = (Input × Preis_In + Output × Preis_Out) / 1.000.000, mal Anfragen, in EUR.
- **Betriebskosten:** Position, aktiv (Formel), einmalig, monatlich, jährlich. Inaktive Zeilen grau, sie zählen 0.
- **Projektkalkulation:** Phasen × Stunden × Satz, Puffer 15 %.
- **Quellen:** Position, Quelle, Abrufdatum.
Dropdown-Listen als feste Liste (`"Ja,Nein"`), nie als Bereichsverweis mit führendem „=“.

### 4. Prüfen
Eine Zahl von Hand nachrechnen. Jeden Schalter auf einer Kopie umstellen, neu berechnen und prüfen, dass sich ein Ergebnis ändert und die Kontrollzelle „OK“ bleibt. Übersicht als Bild rendern und ansehen.

### 5. Liefern
`Kostenkalkulation_<Projekt>_JJJJ-MM-TT.xlsx` senden. Im Chat: laufend pro Monat, Einmalkosten, 36 Monate, offene Punkte (gelbe Annahmen). Quellenliste anhängen.

## Selbstverbesserung
Bestätigte echte Werte ersetzen Standardwerte in Schritt 1. Korrekturen als Regel aufnehmen. Löschtest nach jeder Ergänzung.

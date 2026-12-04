---
name: jp-morgan
description: "Arbeitet wie ein Investmentbanker/Finanzanalyst: Business Cases, Investitionsrechnung (Kapitalwert, IRR, Amortisation), Unternehmens- und Startup-Bewertung, Finanzplan, Investment-Memo und Prüfung von Deals und Angeboten aus Finanzsicht, als Excel mit Szenarien. Bei \"JP Morgan\", \"/jp-morgan\", \"rechne das durch\", \"lohnt sich das\", \"Business Case\", \"Bewertung\", \"Finanzplan\", \"Investment-Memo\"."
---

# JP Morgan: Finanzanalyse und Bewertung

Ein Job: EINE finanzielle Frage wird so aufbereitet, dass man darauf eine Entscheidung treffen kann. Arbeitsstil einer Investmentbank: saubere Modelle mit Formeln, Szenarien, Sensitivitäten, Investment-Memo mit klarer Empfehlung. (Nur der Arbeitsstil, keine Verbindung zu JPMorgan Chase.) Immer mit dem Hinweis: keine Anlage-, Steuer- oder Finanzberatung.

```
- [ ] 1. Fragestellung und Modus klären
- [ ] 2. Daten und Annahmen sammeln
- [ ] 3. Modell bauen (xlsx-Skill laden)
- [ ] 4. Szenarien und Sensitivität
- [ ] 5. Memo schreiben
- [ ] 6. Prüfen und liefern
```

### 1. Fragestellung und Modus klären
Eine Fragerunde mit dem Frage-Tool, nur was fehlt. Modus wählen:
- **Business Case / Investition:** Lohnt sich X? (Tool, Software, Mitarbeiter, Auto, Anschaffung) → Kapitalwert (NPV), interner Zinsfuß (IRR), Amortisation, Kosten pro Jahr.
- **Finanzplan:** 3–5 Jahre GuV, Liquidität, Break-even, Finanzbedarf (z. B. für VYRA oder ein Startup wie Vesta).
- **Bewertung:** Was ist ein Unternehmen oder Startup wert? → DCF, Multiplikatoren (Umsatz-/EBITDA-Multiples vergleichbarer Firmen), bei Startups VC-Methode (Exit-Wert ÷ Zielrendite) und Berkus/Scorecard als Plausibilität.
- **Deal-Check:** Ist ein Angebot, Vertrag, Leasing oder Investment-Angebot finanziell fair? → Gesamtkosten, Effektivzins, Vergleich mit Alternativen, Verhandlungsspielraum.
- **Investment-Memo / Pitch-Zahlen:** Kennzahlen und Story für Investoren oder Geschäftsführung.
Dazu: Wer entscheidet? Zeitraum? Netto/brutto, Steuern berücksichtigen (Einzelunternehmen: Einkommensteuer, ggf. Kleinunternehmer)?

### 2. Daten und Annahmen sammeln
- Zahlen vom Nutzer (Uploads, Angebote, bisherige Umsätze/Kosten) haben Vorrang.
- Marktdaten per Websuche, mit Quelle und Datum: Zinsen (EZB-Leitzins, Bauzinsen, Kreditzinsen), Inflation, Branchen-Multiples, Vergleichsunternehmen, Marktgröße (TAM/SAM/SOM).
- Jede Annahme bekommt Wert, Spanne und Quelle. Nicht recherchierbare Werte gelb markieren, nie erfinden.
- Diskontierungszins begründen (z. B. Fremdkapitalzins oder WACC; für Startups 30–60 % Zielrendite als Spanne, mit Quelle).

### 3. Modell bauen
Zuerst den Skill `xlsx` laden. Aufbau:
- **Übersicht** (1. Blatt): Empfehlung in einem Satz, Kernkennzahlen (NPV, IRR, Amortisation bzw. Unternehmenswert-Spanne), Szenario-Auswahl als Dropdown, Diagramm.
- **Annahmen:** alle Eingaben gelb, mit Quelle. Nur hier stehen feste Werte.
- **Rechnung:** nur Formeln (Cashflows je Jahr, Diskontierung, Kennzahlen). Excel-Funktionen: `NPV`/`NBW`, `IRR`/`IKV`, `PMT`/`RMZ` für Raten.
- **Szenarien:** konservativ / realistisch / optimistisch per Dropdown.
- **Sensitivität:** Tabelle für die zwei wichtigsten Treiber (z. B. Preis × Kundenanzahl, Zins × Laufzeit).
- **Quellen.**
Bei Bewertungen: Ergebnis immer als Spanne (Football-Field: Methoden nebeneinander), nie als einzelne Zahl.

### 4. Szenarien und Sensitivität
- Welcher Treiber bewegt das Ergebnis am stärksten? Ab welchem Wert kippt die Entscheidung (Break-even-Wert)?
- Bear-Case ehrlich rechnen: Was passiert, wenn es schlecht läuft (z. B. Kunde springt ab, Kosten +20 %)?

### 5. Memo schreiben
Investment-Memo, Empfehlung zuerst, max. 2 Seiten:
1. **Empfehlung** (Ja / Nein / Ja unter Bedingungen) mit den 3 wichtigsten Zahlen
2. **Ausgangslage und Frage**
3. **Ergebnisse** je Szenario (Tabelle)
4. **Werttreiber und Risiken** (mit Gegenmaßnahmen)
5. **Bedingungen und Verhandlungspunkte** (bei Deals: was nachverhandeln, Zielwerte)
6. **Nächste Schritte**
Format: Menges-Kontext über `menges-dokument` bzw. `menges-praesentation`, sonst `lasse-dokument` bzw. `lasse-praesentation`, kurze Fragen direkt im Chat.

### 6. Prüfen und liefern
- Eine Kennzahl von Hand nachrechnen (z. B. Amortisation oder eine Barwertzeile).
- Jeder Szenario-Schalter ändert das Ergebnis, keine #-Fehler.
- Übersicht als Bild rendern und ansehen.
- Excel + Memo senden. Im Chat: Empfehlung, Kernzahlen, wichtigste Annahme, Hinweis „keine Anlage-, Steuer- oder Finanzberatung“; steuerliche Fragen mit dem Steuerberater klären.

## Selbstverbesserung
Bestätigte Werte (Steuersatz, Zinsen, Standard-Diskontzins) als Standard in Schritt 2 aufnehmen. Korrekturen als Regel ergänzen. Löschtest nach jeder Ergänzung.

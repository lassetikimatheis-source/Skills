---
name: lasse-praesentation
description: "Erstellt Präsentationen für VYRA oder privat (Pitch, Kundenpräsentation, Projektvorstellung, Investorendeck) mit klarer Story, einer Aussage pro Folie und neutralem Design. Bei \"erstelle eine Präsentation\", \"Pitch Deck\", \"Folien für …\"."
---

# Präsentation erstellen

Baut eine Präsentation mit klarer Story. Ein Job: ein Deck pro Lauf. Standard: das Slides-Format von Claude (als PowerPoint oder PDF exportierbar). Wünscht der Nutzer ausdrücklich PowerPoint, den Skill `pptx` laden.

```
- [ ] 1. Ziel klären
- [ ] 2. Storyline abstimmen
- [ ] 3. Folien bauen
- [ ] 4. Prüfen
- [ ] 5. Liefern
```

### 1. Ziel klären
Eine Fragerunde, nur was fehlt:
- Art: Pitch / Investoren · Kundenpräsentation · Projektvorstellung intern · Vortrag
- Publikum und was es danach tun oder entscheiden soll (ein Satz)
- Länge: Minuten oder Folienzahl (Standard: 10–12 Folien)
- Design: neutral (Standard), VYRA-Design oder Kunden-CI. Nie das Menges-Design, außer es geht um Menges.

### 2. Storyline abstimmen
Zuerst die Folienliste zeigen: je Folie ein Titel als ganze Aussage („Hausverwaltungen verlieren 6 Stunden pro Woche mit Schadensmeldungen“, nicht „Problem“). Erst nach Freigabe bauen.
Standard-Storylines:
- **Pitch:** Problem → Folgen/Kosten → Lösung → Demo/Screenshots → Markt → Geschäftsmodell → Wettbewerb → Traction/Status → Team → Plan & Finanzbedarf → Ask.
- **Kunde:** Ausgangslage des Kunden → Ziel → Lösung → Ablauf/Zeitplan → Investition → nächster Schritt.
- **Projekt intern:** Status → Erreicht → Probleme/Risiken → Entscheidungen nötig → nächste Schritte.

### 3. Folien bauen
Gestaltung nach Keynote-/HIG-Prinzipien (Klarheit, Zurückhaltung, Hierarchie) und ruhiger Fintech-Typografie, ohne fremde Markenelemente:
- Eine Aussage pro Folie, Titel als ganze Aussage, höchstens ~30 Wörter Text.
- Weißraum ist Gestaltung: großzügige Ränder, ein Blickfang pro Folie.
- Haarlinien statt Kästen und Füllflächen; Hervorhebung über eine dickere Linie in der Akzentfarbe.
- Hierarchie über Größe: kleine farbige Dachzeile → Titel 32 pt → Text 16–20 pt → Kennzahlen 64–96 pt.
- Zahlen als Helden: große Kennzahl, kleine graue Beschriftung. Diagramme ohne Gitter und Werteachse, Werte direkt am Balken, ein Element hervorgehoben, Rest grau.
- Rhythmus: Kapitelfolien und große Einzel-Aussagen zwischen Inhaltsfolien; nie mehr als zwei gleiche Layouts hintereinander.
- Eine Akzentfarbe, sonst Neutraltöne. Schrift: Arial oder die Schrift der gewählten CI.
- Screenshots und Mockups statt Beschreibungen, wo möglich. Sprechernotizen mit 2–4 Sätzen pro Folie.
- Quellen klein auf der Folie oder auf einer Quellenfolie am Ende.
- Nichts erfinden: fehlende Zahlen als [Platzhalter] markieren und im Chat nennen.
- Wer eine fertige Vorlage mit genau diesem Stil will: `menges-praesentation` hat ein Bau-Skript (`scripts/build.js`), dessen Farben und Firmendaten sich für VYRA anpassen lassen.

### 4. Prüfen
Jede Folie ansehen: Text passt, nichts überlappt, jede Zahl belegt, die Storyline ist ohne Sprecher verständlich.

### 5. Liefern
Deck übergeben, dazu eine Zeile mit Folienzahl, Storyline in einem Satz und offenen Platzhaltern.

## Selbstverbesserung
Korrigiert der Nutzer Aufbau oder Design: Regel in Schritt 2 oder 3 aufnehmen. Gelobte Storylines als Beispiel ergänzen. Löschtest nach jeder Ergänzung.

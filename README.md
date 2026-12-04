# Skills-Bibliothek

Übersicht über Claude-Skills und Agents für Entwicklung, Design und Büroarbeit, plus eigene Skills.

- **`index.html`**: die Übersichtsseite mit zwei Reitern, „Lasses Skills“ und „Menges Skills“. Sie wird über Vercel ausgeliefert.
- **`skills/`**: eigene Skills im neutralen Design (nicht Menges), je ein Ordner mit `SKILL.md`.
- **`downloads/`**: dieselben Skills als ZIP zum Hochladen in Claude.

## Eigene Skills

| Skill | Wofür |
|---|---|
| `lasse-dokument` | Word/PDF im neutralen Design, Datum oben, Tabellen max. 2 Seiten, Quellenseite |
| `lasse-angebot` | Kundenangebote mit Leistungsumfang, Preisen, Konditionen |
| `lasse-rechnung` | Rechnungen mit Pflichtangaben nach § 14 UStG |
| `lasse-praesentation` | Pitch-, Kunden- und Projektdecks |
| `lasse-mail` | Geschäftliche Mails im eigenen Stil |
| `lasse-meeting` | Agenda und Meeting-Mappe |
| `lasse-kostenkalkulation` | Interaktive Excel-Kostenkalkulation |
| `lasse-datenschutz-check` | DSGVO-Ampel für Produkte und Projekte |
| `mckinsey` | Optimierungen finden, Vorschlag mit Business Case (Arbeitsstil einer Strategieberatung) |
| `jp-morgan` | Business Case, Bewertung, Finanzplan, Investment-Memo (Arbeitsstil einer Investmentbank) |
| `caveman` | Token sparen, unverändert aus [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) (Apache 2.0) |

`mckinsey` und `jp-morgan` übernehmen nur den Arbeitsstil, es besteht keine Verbindung zu den Unternehmen.

## Kanzlei (Suits)

Anwalts-Skills aus [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins/tree/main/legal) (Apache 2.0), umbenannt und mit deutscher Vorbemerkung; Änderungen stehen jeweils in `NOTICE`. Keine Rechtsberatung.

| Skill | Original | Wofür |
|---|---|---|
| `mike-ross` | review-contract | Vertragsprüfung mit Redlines |
| `rachel-zane` | triage-nda | NDA-Triage Grün/Gelb/Rot |
| `jessica-pearson` | legal-risk-assessment | Risikobewertung |
| `louis-litt` | compliance-check | Compliance-Check |
| `donna-paulsen` | legal-response | Antworten auf rechtliche Anfragen |
| `katrina-bennett` | meeting-briefing | Briefing für Verhandlungen |
| `alex-williams` | brief | Rechtliches Lagebild |
| `samantha-wheeler` | vendor-check | Verträge je Dienstleister |
| `gretchen-bodinski` | signature-request | Unterschriftsvorbereitung |

## Installieren

**Claude-App:** die ZIP aus `downloads/` unter Einstellungen → Skills hochladen.

**Claude Code (Windows):**

```powershell
git clone https://github.com/lassetikimatheis-source/Skills.git
Copy-Item -Recurse Skills\skills\* "$env:USERPROFILE\.claude\skills\"
```

Die Menges-Skills sind nicht in diesem Repo, weil es öffentlich ist. Sie liegen im Claude-Konto.

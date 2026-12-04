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

## Installieren

**Claude-App:** die ZIP aus `downloads/` unter Einstellungen → Skills hochladen.

**Claude Code (Windows):**

```powershell
git clone https://github.com/lassetikimatheis-source/Skills.git
Copy-Item -Recurse Skills\skills\* "$env:USERPROFILE\.claude\skills\"
```

Die Menges-Skills sind nicht in diesem Repo, weil es öffentlich ist. Sie liegen im Claude-Konto.

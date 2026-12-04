---
name: lasse-dokument
description: "Erstellt fertig formatierte Word- und PDF-Dokumente im neutralen Design (nicht Menges): Datum oben, Tabellen nie über zwei Seiten, Quellen gesammelt auf einer Seite. Für Berichte, Konzepte, Protokolle, Anschreiben für VYRA oder privat. Bei \"erstelle ein Dokument\", \"neutrales Dokument\", \"VYRA-Dokument\". Für Menges-Dokumente stattdessen menges-dokument."
---

# Dokument (neutral)

Baut aus Inhalt ein .docx und ein .pdf in einem schlichten, professionellen Design. Ein Job: ein Dokument pro Lauf. Für alles mit Menges-Bezug gilt der Skill `menges-dokument`.

```
- [ ] 1. Inhalt klären
- [ ] 2. Gliederung abstimmen
- [ ] 3. Bauen (docx-Skill laden)
- [ ] 4. Prüfen
- [ ] 5. Liefern
```

### 1. Inhalt klären
Inhalt kommt aus dem Chat, aus Anhängen oder aus der Recherche. Eine Fragerunde mit dem Frage-Tool, nur was fehlt:
- Dokumentart: Bericht, Konzept, Protokoll, Anschreiben, Übersicht, Sonstiges
- Absender: VYRA (Einzelunternehmen) oder privat
- Empfänger und Zweck in einem Satz
- Format: Word + PDF (Standard), nur PDF oder bearbeitbares Doc in Claude

### 2. Gliederung abstimmen
Bei mehr als 2 Seiten: zuerst die Gliederung zeigen (Überschriften + je ein Satz) und auf Freigabe warten. Bei kurzen Dokumenten direkt bauen.

### 3. Bauen
Zuerst den Skill `docx` laden, dann nach diesen festen Layoutregeln bauen:
- Seite A4, Ränder 2,5 cm, Schrift Arial 11 pt, Zeilenabstand 1,15, Überschriften fett in Dunkelgrau (#1F2937), Akzentfarbe sparsam (#2563EB).
- Seite 1 oben rechts: Ort und Datum ausgeschrieben („Gießen, 4. Dezember 2026“). Darunter Titel (20 pt) und optional Untertitel.
- Absender klein oben links: bei VYRA „VYRA · vyra.solutions“, privat nur der Name. Kein Menges-Logo, keine Menges-Farben.
- Ab Seite 2 Kopfzeile mit Titel und Datum, Fußzeile „Seite x von y“.
- Tabellen: Kopfzeile grau hinterlegt und auf jeder Seite wiederholt, Zeilen nicht teilbar, Zahlen rechtsbündig, jede Tabelle mit Beschriftung „Tabelle n: …“. Eine Tabelle darf höchstens über zwei Seiten laufen, eine längere wird in Teiltabellen geteilt. Passt eine Tabelle knapp nicht mehr auf die Seite, beginnt sie auf der nächsten.
- Überschriften mit „keep with next“, damit keine Überschrift allein unten auf der Seite steht.
- Quellen: im Text als [1], [2] und gesammelt auf einer eigenen letzten Seite „Quellen“ (Titel, URL, Abrufdatum).
- Dateiname: `JJJJ-MM-TT_Titel-kurz.docx`. Das PDF wird per LibreOffice aus dem docx erzeugt.

### 4. Prüfen
PDF in Seitenbilder umwandeln und jede Seite ansehen. Prüfen: Datum oben auf Seite 1, keine Tabelle über mehr als zwei Seiten, keine verwaiste Überschrift, keine fast leere Seite, die Quellenseite ist vorhanden (wenn es Quellen gibt), und jede Zahl stammt aus Chat, Anhang oder Quelle. Bei Mängeln korrigieren und neu prüfen.

### 5. Liefern
.docx und .pdf mit SendUserFile senden, dazu eine Zeile mit Seitenzahl und Inhalt.

## Regeln
- Nichts erfinden: fehlende Fakten als [Platzhalter] markieren.
- Keine Menges-Inhalte, -Logos oder internen Menges-Daten in VYRA-Dokumenten.

## Selbstverbesserung
Korrigiert der Nutzer Layout oder Aufbau: Regel in Schritt 3 ergänzen. Nach jeder Ergänzung Löschtest: Was das Verhalten nicht ändert, fliegt raus.

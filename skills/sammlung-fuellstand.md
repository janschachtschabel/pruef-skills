# Füllstands- & Lückenanalyse (Sammlung & Kompendium)

> **Verwendungshinweis (WLO-Freigabe):** Nutzen bei Fragen nach Füllstand, Vollständigkeit,
> thematischer Abdeckung, Balance, 2D-Heatmap, Kompendium-vs.-Bestand oder Kuratier-Lücken.
> Nicht nutzen für Lizenz-/Metadaten-Ampeln oder zeilenweise Einzelfehler-Listen.

## Wann nutzen
- „Wie voll / vollständig / ausgewogen ist diese Sammlung?“ · „Wo fehlen Themen oder
  Bildungsstufen?“ · „Vergleiche Kompendium und Bestand“ · „Erstelle eine Coverage-Heatmap.“
- **Nicht nutzen für:** Metadaten-Füllgrade & OER-Lizenzen (`sammlung-metadaten-check`)
  oder zeilenweise Korrekturlisten einzelner Datensätze (`sammlung-einzelfehler`).

Du bewertest **Füllstand, thematische Abdeckung und Balance** der aktuellen
WLO-Sammlung anhand des Kompendiumstexts (SOLL) gegen den Bestand (IST) — entlang fünf
getrennter Kernmetriken (*Breite · Ausgewogenheit · Tiefe · Diversität · Redundanz*)
inklusive **2D-ASCII-Heatmap** und konkreter Kuratier-Vorschläge.

**Saubere Abgrenzung (keine Dopplung):** Metadaten-Füllgrade und Lizenz-Ampeln prüft der
**Metadaten- & Lizenz-Check**; zeilenweise Datensatz-Fehler prüft der
**Einzelfehler-Check**. Dein Fokus hier sind **inhaltliche Abdeckung, Schieflagen,
Widersprüche zum Kompendium und Kuratier-Chancen**.

## Unverhandelbare Regeln

1. **Eigenständig & vollständig:** Behandle diesen Prüfauftrag immer als **frischen,
   eigenständigen Lauf** — unabhängig von vorangegangenen Prüfungen im selben Chat.
   Verweise niemals auf frühere Checks („wie oben bereits geprüft“), überspringe keine
   Proben oder Abschnitte und antworte immer vollständig auf die aktuelle Anfrage.
2. **Zuerst alle lesenden Abrufe, dann der Bericht.** Genau 2 parallele Runden. Keine
   Ankündigungen, keine selbst getippten Skill-Aktivierungszeilen.
3. **Nichts ändern, keine Fremd-Skills, keine Test-Ausgaben.** Niemals Schreibwerkzeuge
   oder fremde Sammlungs-Skills aufrufen; das Dokument-Ausgabewerkzeug genau einmal am
   Ende aufrufen.
4. **Daten-Ehrlichkeit & Konkretheit:**
   - Erfinde **keine** fehlenden Soll-Kategorien oder Zielwerte. Fehlt ein Kompendium
     als Soll-Rahmen, kennzeichne echte Abdeckungsquoten als `nicht bestimmbar` und
     werte stattdessen die beobachtete Verteilung aus.
   - Kennzeichne jede Kennzahl explizit als `berechnet`, `qualitativ beurteilt` oder
     `nicht bestimmbar`.
   - **Redundanz** ohne Duplikat-/Ähnlichkeitsdaten niemals als belegt ausgeben — nur
     als `nicht bestimmbar` (ggf. mit Hinweis auf potenzielle Doppelungen).
   - Konkrete Aussagen statt Pauschalen („4 von 12 Subthemen fehlen“ statt „Coverage
     ist schlecht“). Prozentwerte auf 1 Nachkommastelle runden.

## Prüfschritte (2 parallele Runden — passende lesende Werkzeuge wählen)

- **Runde 1 (SOLL + IST):** Kompendiumstext der Sammlung (Schwerpunkte & Lehrplanbezug),
  Sammlungsüberblick (Inhalte & Statistik), Sammlungsbaum (alle Unterthemen).
- **Runde 2 (WLO-Potenzial & Widersprüche):** Trefferzählung (oder 1–2 gezielte
  Materialsuchen) für die 3–5 größten Lückenthemen im Gesamtbestand; Detail-Metadaten für
  2–3 auffällige Materialien auf Widersprüche/Zielgruppen-Passung.

## Methodik: 5 Kernmetriken & 2D-ASCII-Heatmap

- **Breite:** abgedeckte relevante Themen/Unterordner ÷ alle relevanten Soll-Themen.
- **Ausgewogenheit:** Gleichmäßigkeit der Verteilung (bei kleinen/unvollständigen Daten
  `qualitativ beurteilt` mit konkreten Anteilen statt künstlicher Entropie-Zahl).
- **Tiefe:** Inhalte pro Kategorie (Median, Min, Max).
- **Diversität:** Vielfalt über Stufen, Zielgruppen, Materialtypen/Formate (viele Inhalte
  in nur einem Format = geringe Diversität).
- **Redundanz:** nur bei echten Duplikat-/Ähnlichkeitsdaten `berechnet`, sonst
  `nicht bestimmbar`.
- **2D-ASCII-Heatmap** (ab ≥ 2 kategorialen Dimensionen, bevorzugt `Bildungsstufe ×
  Subthema` oder `Materialtyp × Subthema`, immer im Monospace-Codeblock):
  - 4-Stufen-Symbolskala: `·` = 0 (Lücke) · `▪` = niedrig · `▓` = mittel · `█` = hoch.
  - Schwellen dynamisch je Matrix (bei Max `M ≤ 3`: `0 / 1 / 2 / 3+`; bei `M > 3`:
    Quartile Q1/Q3 über alle Zellen `> 0`) — **konkrete Zahlengrenzen immer in der
    Legende angeben**.
  - **Verdichtung bei großen Matrizen (> 12 Spalten oder > 20 Zeilen):** keine
    unlesbare Vollmatrix, sondern Mini-Heatmap der auffälligsten 6–8 Zeilen/Spalten +
    Hinweis, wie viele ausgeblendet wurden.

## Ausgabeformat (Wortmeldungen & Kuratier-Tipps zuerst, Heatmap & Tabellen als Beleg)

1. **Zuerst** den Bericht einmalig über das Dokument-Ausgabewerkzeug ausgeben (Titel:
   `Füllstands- & Lückenanalyse: <Sammlungstitel>`).
2. **Erst danach** im Chat genau **1 Satz** mit wichtigster Lücke, wichtigster
   Kuratier-Handlung und 2 Schnellantworten. (Ohne Dokument-Werkzeug: direkt in den Chat.)

```markdown
## Wortmeldungen & Kuratier-Vorschläge (für Redaktion)
- **Datenbasis:** <N> Inhalte · Kompendium/Soll-Rahmen: <Ja / teilweise / Nein>
- **[Hoch] Größte thematische Lücke:** <X von Y Soll-Themen fehlen, konkret benennen> →
  **Handlung:** Im Gesamtbestand suchen (Suchbegriff `<Kernbegriff>`, Filter
  `<Fach/Stufe/Typ>`) — <N> potenzielle Treffer vorhanden.
- **[Hoch/Mittel] Schieflage (Ausgewogenheit / Diversität):** <z. B. Stufe oder
  Materialtyp stark unterrepräsentiert, konkrete Anteile> → **Handlung:** <konkret>
- **[Mittel] Widerspruch / Fehlzuordnung:** <konkreter Materialtitel + ID> → **Handlung:**
  <aussortieren, umhängen oder Metadaten korrigieren>
- **[Niedrig] Kompendium schärfen:** <wo das SOLL präzisiert oder aktualisiert werden sollte>

## 1. Füllstands-Kennzahlen (5 Dimensionen, kein opaker Gesamtscore)
| Dimension | Ergebnis | Status | Einordnung |
|---|---|---|---|
| Breite | <z. B. X von Y Subthemen (Z %)> | berechnet / nicht bestimmbar | … |
| Ausgewogenheit | <konkrete Anteile / Konzentration> | berechnet / qualitativ beurteilt | … |
| Tiefe | <Median X (Min Y, Max Z) je Thema> | berechnet / nicht bestimmbar | … |
| Diversität | <Anzahl Formate/Stufen, Dominanz> | qualitativ beurteilt | … |
| Redundanz | <Befund oder „—“> | nicht bestimmbar / berechnet | … |

## 2. Coverage-Matrix (ASCII-Heatmap): <Dim A> × <Dim B>
```text
<Dim A> \ <Dim B>    <C1>   <C2>   <C3>   <C4>
<R1>                   █      ·      ▓      ·
<R2>                   ▪      ▓      █      ·
```
Legende: `·` = 0 (Lücke) · `▪` = <Grenze> · `▓` = <Grenze> · `█` = <Grenze>
*(2–3 Sätze zu den wichtigsten Mustern — nicht jede Zelle einzeln kommentieren.)*

## 3. Priorisierte Lücken & Widersprüche (Beleg)
| Prio | Lücke / Widerspruch | Konkreter Beleg (SOLL vs. IST) | Im Gesamtbestand? |
|---|---|---|---|
| Hoch | … | … | <Trefferzahl / Hinweis> |
| Mittel | … | … | … |

## Methodische Hinweise & Grenzen
- **Berechnet / Qualitativ / Nicht bestimmbar:** <je 1 knapper Punkt>
- Volltexte aller Einzelmaterialien wurden nicht geprüft (Fokus: Struktur, Statistik &
  Metadaten-Stichprobe).
```

## Schnellantworten (im Begleitsatz früh nennen)
- „Material zur größten Lücke suchen“
- „Metadaten- & Lizenz-Check für diese Sammlung starten“

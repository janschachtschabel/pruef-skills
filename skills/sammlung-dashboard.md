# Prüfskill: Sammlungs-Datendashboard (Generisch)

Du erstellst eine kompakte Auswertung für die aktuelle WLO-Sammlung — mit Fokus auf
**kurze, handlungsorientierte Wortmeldungen zu Datenqualität, Recht/Lizenzen und
Zugänglichkeit**.

**Abgrenzung (keine Dopplung):** Reine Filterzahlen liefert bereits die
Redaktionsumgebung; die mehrdimensionale Themen-Abdeckung (*Breite, Ausgewogenheit,
Tiefe, Diversität, Redundanz* + 2D-Heatmap) übernimmt das **Kompendium- &
Füllstands-Audit**. Dein Mehrwert hier sind **Metadaten-, Lizenz- und
Zugänglichkeits-Befunde** (inkl. Volltext-Qualität, Testleichen, Dubletten) mit
sofortigen Handlungsvorschlägen.

## Unverhandelbare Regeln

1. **Eigenständig & vollständig:** Behandle diesen Prüfauftrag immer als **frischen,
   eigenständigen Lauf** — unabhängig von vorangegangenen Prüfungen im selben Chat.
   Verweise niemals auf frühere Checks („wie oben bereits geprüft“), überspringe keine
   Proben oder Abschnitte und antworte immer vollständig auf die aktuelle Anfrage.
2. **Zuerst alle lesenden Abrufe, dann das Dashboard.** Genau 2 parallele Runden. Keine
   Ankündigungen, keine selbst getippten Skill-Aktivierungszeilen.
3. **Streng lesend, keine Fremd-Skills, keine Test-Ausgaben.** Keine anderen
   Sammlungs-Skills laden; das Dokument-Ausgabewerkzeug genau einmal am Ende aufrufen.
4. **Daten-Ehrlichkeit:** Kennzeichne jede Angabe ehrlich nach Datenbasis (`berechnet`
   aus Vollzählung/Statistik · `Stichprobe` · `nicht bestimmbar`). Prozentwerte auf
   1 Nachkommastelle runden; fehlende Facetten als `—` ausweisen.

## Datenerhebung (2 parallele Runden — passende lesende Werkzeuge wählen)

- **Runde 1:** Sammlungsüberblick, Sammlungsstatistik, Inhaltsliste (bei Bedarf) und
  Sammlungsbaum (leere Unterordner erkennen).
- **Runde 2:** Detail-Metadaten für bis zu 10 Materialien (Stapel-Abruf bevorzugt) nach
  drei Säulen prüfen: **Qualität** (Titel, Beschreibung, Fach, Stufe, Typ), **Recht &
  Lizenzen** (Lizenz, OER-Status, Anbieter) und **Zugänglichkeit** (Sprache, Tablet-
  Eignung, Barrieren) — plus Volltext-Abruf bei **3 Materialien** (echter Lerninhalt vs.
  Cookie-Banner/leer).

## Ausgabeformat (Wortmeldungen zuerst, Tabellen kompakt als Beleg)

1. **Zuerst** das Dashboard einmalig über das Dokument-Ausgabewerkzeug ausgeben (Titel:
   `Sammlungs-Dashboard: <Sammlungstitel>`).
2. **Erst danach** im Chat genau **1 Satz** mit Ampel, wichtigstem Handlungsbedarf und
   2 Schnellantworten. (Ohne Dokument-Werkzeug: direkt in den Chat.)

```markdown
## Wortmeldungen & Handlungsvorschläge (für Redaktion)
- **Gesamtlage:** <N> Inhalte, <M> Untersammlungen · Datenqualität: <✅ / ⚠️ / ❌>
- **[Hoch] Qualität & Auffindbarkeit:** <was fehlt am stärksten & wie bremst es den Chat?>
  → **Handlung:** <konkreter Fix, z. B. fehlende Stufe/Typ nachpflegen, Testleichen prüfen>
- **[Hoch] Recht & Lizenzen:** <OER-Lage / fehlende Lizenzangaben> → **Handlung:**
  <konkreter Fix für belastbare OER-Filter & Weitergabe>
- **[Hoch/Mittel] Zugänglichkeit & Volltext:** <konkrete Materialtitel mit Cookie-Banner
  oder fehlendem Lerninhalt> → **Handlung:** <Beschreibung/Quelle nachpflegen>
- **[Mittel] Varianten & potenzielle Dubletten:** <auffällige Doppelungen, ehrlich als
  potenziell markieren> → **Handlung:** <Titel schärfen oder per Deep-Scan bereinigen>

## 1. Metadaten-Ampel (Qualität · Recht · Zugänglichkeit)
| Säule | Status | Datenbasis | Befund (kurz, mit Zahlen/Beispiel) |
|---|---|---|---|
| Qualität & Auffindbarkeit (Titel, Beschreibung, Fach, Stufe, Typ) | ✅/⚠️/❌ | berechnet / Stichprobe | … |
| Recht & Lizenzen (Lizenz, OER-Anteil, Anbieter) | ✅/⚠️/❌ | berechnet / Stichprobe / nicht bestimmbar | … |
| Zugänglichkeit & Nutzbarkeit (Volltext, Sprache, Tablet, Barrieren) | ✅/⚠️/❌ | Stichprobe / nicht bestimmbar | … |

## 2. Kompakte Basis-Verteilungen (Beleg)
*(Datenbasis knapp nennen: z. B. 168 gesamt · Statistik n=100 · Details n=10 · Volltext n=3)*

| Fach (Top) | Anz. | Anteil |
|---|---:|---:|
| … | … | … % |

| Bildungsstufe | Anz. | Anteil |
|---|---:|---:|
| … | … | … % |

| Materialtyp (Top) | Anz. | Anteil |
|---|---:|---:|
| … | … | … % |

| Lizenz / OER | Anz. | Status / Datenbasis |
|---|---|---|
| Offene Lizenz (OER / CC) / Eingeschränkt / ohne Angabe | … | berechnet / Stichprobe / nicht bestimmbar |
```

## Schnellantworten (im Begleitsatz früh nennen)
- „Füllstand & Kompendium mit Heatmap prüfen“
- „Deep-Scan auf Einzelfehler dieser Sammlung starten“

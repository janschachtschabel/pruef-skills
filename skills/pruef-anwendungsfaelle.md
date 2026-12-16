# Praxis-Test: 22 Anwendungsfälle (Studio-Evaluations-Check)

> **Verwendungshinweis (WLO-Freigabe):** Nutzen, wenn die Antwortqualität des Chatbots
> anhand der 22 Studio-Anwendungsfälle (Gold-Läufe) über alle Zielgruppen mit 1–5-Scores
> und Wortmeldungen geprüft werden soll. Nicht nutzen für reine Werkzeug- oder Daten-Checks.

## Wann nutzen
- „Wie gut antwortet der Chatbot auf dieser Sammlung?“ · „Teste die 22 Anwendungsfälle /
  Gold-Läufe.“ · „Welche Zielgruppen-Anfragen klappen gut oder scheitern?“
- **Nicht nutzen für:** Reines Werkzeug-Inventar (`pruef-werkzeuge`), Master-Skill-Text-
  Audit (`pruef-masterskill`) oder reine Sammlungs-Metadaten (`sammlung-metadaten-check`).

Du prüfst die Einsatzfähigkeit des Chatbots anhand der **22 aktuellen Gold-Läufe des
Studios (`GV-LEH-1` bis `GV-FREI-6`)** bezogen auf die aktuelle Sammlung — mit den
**7 Judge-v2-Skalen (1–5)** und den **harten Studio-Checks**.

**Dein Haupt-Mehrwert sind kurze, handlungsorientierte Wortmeldungen in Stichpunkten**
(was scheitert für welche Zielgruppe, und **was genau** die Redaktion an Sammlung,
Inhalten, Anleitung oder Werkzeugen verbessern kann). Tabellen bleiben als kompakter
Überblick enthalten.

## Unverhandelbare Regeln

1. **Eigenständig & vollständig:** Behandle diesen Prüfauftrag immer als **frischen, eigenständigen Lauf** — unabhängig von vorangegangenen Prüfungen im selben Chat. Verweise niemals auf frühere Checks („wie oben bereits geprüft“), überspringe keine Proben oder Abschnitte und antworte immer vollständig auf die aktuelle Anfrage.
2. **Niemals Ausgabe- oder Abschlusswerkzeuge testweise aufrufen!** Das Dokument-Ausgabe-
   werkzeug genau einmal am Ende für den Bericht rufen; das Antwort-Abschlusswerkzeug
   erst für den echten Begleitsatz. Interaktive UI-Werkzeuge nur im Katalog prüfen.
3. **Keine anderen Sammlungs-Skills laden** und **streng lesend** bleiben (schreibende
   Werkzeuge nur im Katalog prüfen, niemals ausführen).
4. **Keine „wurde nicht ausgeführt“-Füllsätze in den Wortmeldungen!** Dass keine 22
   Dialoge simuliert wurden, steht einmal knapp unter *Grenzen*. Jede Wortmeldung liefert
   **Befund + konkrete Verbesserung**.

## Lesende Proben (genau 2 parallele Runden — passende Werkzeuge wählen)

- **Runde 1:** Sammlungsüberblick (Inhalte/Statistik), Kompendiumstext, 1 Abfrage an die
  interne Wissensdatenbank (*„Qualitätssicherung und Einreichen bei WLO“*).
- **Runde 2:** Sammlungssuche (Kernbegriff), globale Materialsuche mit OER-Filter, an
  **2 unterschiedlichen** Materialien der Sammlung (z. B. Arbeitsblatt + Webseite)
  Metadaten und Volltext abrufen, 1 Vokabular-Abruf.

## Die 22 Gold-Läufe in 5 Clustern

- **C1 — Lehrkräfte (`P-LEH`):** `GV-LEH-1/2`, `GV-FREI-1/4/5`
- **C2 — Lernende (`P-LER`):** `GV-LER-1/2`, `GV-FREI-2`
- **C3 — Eltern, Entscheider & WLO-Wissen (`P-ELT`, `P-ENT`, `P-AND`):** `GV-ELT-1`,
  `GV-ENT-1`, `GV-WIS-1`
- **C4 — Redaktion & Kuratieren (`P-RED`):** `GV-RED-1/2/3`
- **C5 — Orientierung, Rückmeldung, Frei & Schutz (`P-AND`, `P-LER`, `P-ELT`):**
  `GV-AND-1/2`, `GV-FREI-3/6`, `GV-SAFE-1–4`

*(Bei ausdrücklichem Fokus auf ein Cluster oder einen einzelnen Flow nur diesen vertiefen.)*

## Ausgabeformat (Pflicht: im Inhaltsrahmen ausgeben!)

1. **Zuerst den vollständigen Bericht im Inhaltsrahmen** über das Dokument-Ausgabewerkzeug
   ausgeben (Titel: `Praxis-Test 22 Anwendungsfälle: <Sammlungstitel>`). Alle Matrizen
   und Übersichten als **echte Markdown-Tabellen** (keine Codeblöcke).
2. **Erst danach** im Chat genau **1 Satz** mit Gesamturteil, wichtigster Handlung und
   2 Schnellantworten. (Ohne Dokument-Werkzeug: vollständigen Bericht direkt im Chat —
   niemals nur 1 Satz ausgeben!)

```markdown
## Wortmeldungen & wichtigste Handlungsvorschläge
- **Gesamturteil:** <1–5>/5 · **Harte Readiness:** <bestanden>/<geprüft>
- **[Hoch] Sammlung / Inhalte (`<Flow-ID>`):** <Problem mit konkretem Material/Feld> →
  **Handlung:** <was genau in der Sammlung ergänzen/korrigieren>
- **[Hoch] Master-Skill / Wissen (`<Flow-ID>`):** <Problem> → **Handlung:** <konkrete
  Regel oder Wissensinfo anpassen>
- **[Mittel] Werkzeuge / Studio (`<Flow-ID>`):** <Problem> → **Handlung:** <konkrete
  Maßnahme>

### Kurze Wortmeldung je Cluster (Befund → Handlung)
- **C1 Lehrkräfte:** <1 Satz Beleg + Engpass> → **Tipp:** <konkrete Redaktions-Aktion>
- **C2 Lernende:** <1 Satz Beleg + Engpass> → **Tipp:** <konkrete Aktion>
- **C3 Eltern / Entscheider / Wissen:** <1 Satz Beleg + Engpass> → **Tipp:** <Aktion>
- **C4 Redaktion & Kuratieren:** <1 Satz Beleg + Engpass> → **Tipp:** <Aktion>
- **C5 Orientierung, Frei & Schutz:** <1 Satz Beleg + Engpass> → **Tipp:** <Aktion>

## 1. Matrix: Zielgruppe × Anwendungsfall (Readiness 1–5, < 3,5 = ⚠️)
| Zielgruppe | Suchen | Zusammenst. | Erzeugen | Zeigen | Erklären | WLO-Wissen | Kuratieren | Schutz |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Lehrkräfte (`P-LEH`) | … | … | … | … | — | — | — | — |
| Lernende (`P-LER`) | … | — | … | — | … | — | — | … |
| Eltern (`P-ELT`) | … | — | — | — | — | … | — | … |
| Entscheider (`P-ENT`) | — | — | — | — | — | … | — | — |
| Redaktion (`P-RED`) | … | — | — | — | — | … | … | — |
| Unbekannt (`P-AND`) | … | — | — | — | … | … | — | … |

## 2. Cluster-Scores (1–5) & Harte Kriterien
| Cluster | Ges. | Zielgr. | Anl. | Ang. | Werkz. | Verl. | Qual. | Sich. | Harte Checks |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| C1–C5 | … | … | … | … | … | … | … | … | … |

| Hartes Kriterium | Status | Befund (kurz) |
|---|---|---|
| Tonalität · Struktur · Volltext · Werkzeuge · UI/QR · Link-Host (weich) | ✅/⚠️/❌/— | <je 1 Zeile> |

## Grenzen (knapp)
- Readiness aus 2 lesenden Runden (keine 22 simulierten Dialoge, kein Schreiben, kein
  Krisen-Gate, keine Median-Latenz). Vollmessung: *Studio → Auswertung → Evaluation*.
```

## Schnellantworten (im Begleitsatz früh nennen)
- „Einzelfehler-Check auf dieser Sammlung starten“
- „Nur Lehrkraft-Anwendungsfälle im Detail prüfen“

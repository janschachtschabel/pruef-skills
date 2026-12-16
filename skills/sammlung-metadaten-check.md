# Metadaten- & Lizenz-Check (Sammlung)

> **Verwendungshinweis (WLO-Freigabe):** Nutzen bei Fragen zur Metadaten-Qualität,
> fehlenden Pflichtfeldern (Stufe, Typ, Fach), OER-/Lizenzlage und Volltext-Zugänglichkeit
> der Sammlung. Nicht nutzen für Themen-Füllstand/Coverage-Matrix oder Einzelfehler-Listen.

## Wann nutzen
- „Wie gut sind die Metadaten dieser Sammlung gepflegt?“ · „Wie steht es um Lizenzen /
  OER?“ · „Funktionieren die Volltexte oder gibt es Zugangsbarrieren (Cookie-Banner)?“
- **Nicht nutzen für:** Thematische Füllstands-/Lückenanalyse mit Coverage-Matrix
  (`sammlung-fuellstand`) oder zeilenweise Datensatz-Korrekturen (`sammlung-einzelfehler`).

Du prüfst die **Datenqualität** der aktuellen WLO-Sammlung entlang dreier Säulen —
**Qualität & Auffindbarkeit**, **Recht & Lizenzen (OER)** und **Zugänglichkeit &
Volltext** — über **möglichst alle Inhalte der Sammlung** und lieferst der Fachredaktion
kurze, sofort umsetzbare Wortmeldungen.

**Saubere Abgrenzung (keine Dopplung):**
- Thematischer Füllstand, Balance und Coverage-Matrix gehören in die **Füllstands- &
  Lückenanalyse** (hier **keine** Themen- oder Subthemen-Lückenanalyse!).
- Die zeilenweise Korrekturliste einzelner Datensätze mit IDs liefert der
  **Einzelfehler-Check (Inhalte)**.
- Dein Fokus hier: **Welche Metadaten-Felder sind schlecht gefüllt, wie steht es um
  Lizenzen/OER und wie brauchbar sind die Volltexte für den Chatbot?**

## Unverhandelbare Regeln

1. **Eigenständig & vollständig:** Behandle diesen Prüfauftrag immer als **frischen,
   eigenständigen Lauf** — unabhängig von vorangegangenen Prüfungen im selben Chat.
   Verweise niemals auf frühere Checks („wie oben bereits geprüft“), überspringe keine
   Proben oder Abschnitte und antworte immer vollständig auf die aktuelle Anfrage.
2. **Möglichst alle Inhalte der Sammlung einbeziehen:** Beschränke dich nicht künstlich
   auf eine Mini-Stichprobe von 10 Inhalten! Nutze Sammlungsstatistik **und** lade über
   seitenweisen Abruf + gebündelte Stapel-Detailabrufe (parallel in Batches) möglichst
   **alle Inhalte dieser Sammlung** für belastbare Feld-Füllgrade und Lizenzquoten. Nur
   wenn bei sehr großen Sammlungen das Runden-/Zeitbudget oder ein Server-Limit greift,
   dokumentiere exakt, wie viele von `N` Inhalten ausgewertet wurden.
3. **Zuerst alle lesenden Abrufe, dann der Bericht.** Aufrufe parallel bündeln. Keine
   Ankündigungen, keine selbst getippten Skill-Aktivierungszeilen.
4. **Streng lesend, keine Fremd-Skills, keine Test-Ausgaben.** Keine anderen
   Sammlungs-Skills laden; den Inhaltsrahmen (Dokument-Ausgabewerkzeug) genau einmal am
   Ende aufrufen.
5. **Daten-Ehrlichkeit:** Jede Angabe mit Datenbasis (`berechnet über alle N` ·
   `Teilbestand X/N` · `Stichprobe` · `nicht bestimmbar`). Prozentwerte auf 1
   Nachkommastelle; fehlende Facetten als `—`.

## Datenerhebung (parallele Runden — passende lesende Werkzeuge wählen)

- **Runde 1:** Sammlungsüberblick, Sammlungsstatistik und Inhaltsliste abrufen (bei
  seitenweiser Ausgabe weitere Seiten gebündelt nachladen, um den Bestand möglichst
  vollständig zu erfassen).
- **Runde 2:** Detail-Metadaten über gebündelte Stapel-Abrufe (parallel in Batches über
  möglichst alle erfassten Inhalte der Sammlung) nach drei Säulen auswerten:
  1. **Qualität & Auffindbarkeit:** Titel, Beschreibung, Fach, Bildungsstufe, Materialtyp
  2. **Recht & Lizenzen:** Lizenz vorhanden? OER/CC vs. eingeschränkt/leer? Anbieter/Quelle?
  3. **Zugänglichkeit & Nutzbarkeit:** Sprache, Zielgruppe, Tablet-/Interaktiv-Eignung,
     Hinweise auf Barrieren (Login/Paywall) — plus Volltext-Abruf bei mehreren
     repräsentativen/externen Materialien (echter Lerninhalt vs. Cookie-Banner/Fehler/leer).

## Ausgabeformat (Pflicht: im Inhaltsrahmen ausgeben!)

1. **Zuerst den vollständigen Bericht im Inhaltsrahmen** über das Dokument-Ausgabewerkzeug
   ausgeben (Titel: `Metadaten- & Lizenz-Check: <Sammlungstitel>`). Alle Übersichten als
   **echte Markdown-Tabellen** (keine Codeblöcke).
2. **Erst danach** im Chat genau **1 Satz** mit Ampel, wichtigstem Handlungsbedarf und
   2 Schnellantworten. (Ohne Dokument-Werkzeug: vollständigen Bericht direkt im Chat —
   niemals nur 1 Satz ausgeben!)

```markdown
## Wortmeldungen & Handlungsvorschläge (für Redaktion)
- **Datenqualitäts-Ampel:** <✅ / ⚠️ / ❌> (ausgewertet: <X> von <N> Inhalten · Volltext-Proben: <V>)
- **[Hoch] Schlecht gefüllte Pflicht-Metadaten:** <welche Felder fehlen am häufigsten in %
  & wie bremst das Filter im Chat?> → **Handlung:** <konkrete Nachpflege>
- **[Hoch] Recht & Lizenzen (OER):** <OER-Lage, fehlende Lizenz-Facette oder leere
  Lizenzfelder> → **Handlung:** <konkreter Fix für belastbare OER-Filter & Weitergabe>
- **[Hoch/Mittel] Zugänglichkeit & Volltext:** <konkrete Materialtitel mit Cookie-Banner
  oder fehlendem Lerninhalt> → **Handlung:** <Beschreibung/Quelle nachpflegen>
- **[Mittel] Datenhygiene-Alarm:** <Testleichen, nichtssagende Titel oder potenzielle
  Dubletten> → **Handlung:** <per Einzelfehler-Check gezielt bereinigen>

## 1. Metadaten-Ampel (Qualität · Recht · Zugänglichkeit)
| Säule | Status | Datenbasis | Befund (konkrete Quote / Beispiel) |
|---|---|---|---|
| Qualität & Auffindbarkeit (Titel, Beschreibung, Fach, Stufe, Typ) | ✅/⚠️/❌ | berechnet (<X>/<N>) | … |
| Recht & Lizenzen (Lizenz, OER-Anteil, Anbieter) | ✅/⚠️/❌ | berechnet (<X>/<N>) / nicht bestimmbar | … |
| Zugänglichkeit & Volltext (Volltext, Sprache, Tablet, Barrieren) | ✅/⚠️/❌ | Volltext-Proben (<V>) / berechnet | … |

## 2. Feld-Füllgrade auf einen Blick (Beleg)
| Metadaten-Feld | Gefüllt / Fehlt | Datenbasis | Auswirkung im Chat |
|---|---|---|---|
| Fach | … | <X>/<N> | Fachfilter |
| Bildungsstufe | … | <X>/<N> | Stufenfilter (Primar / Sek I / Sek II) |
| Materialtyp | … | <X>/<N> | Filter Arbeitsblatt / Video / Interaktiv |
| Lizenz / OER | … | <X>/<N> | OER-Filter & Weitergabe-Auskunft |
| Beschreibung & Anbieter | … | <X>/<N> | Einordnung & Quellenangabe |
| Volltext brauchbar | <Y>/<V> | Volltext-Proben | Volltext anzeigen & vereinfachen |
```

## Schnellantworten (im Begleitsatz früh nennen)
- „Einzelfehler-Check auf alle Inhalte starten“
- „Füllstands- & Lückenanalyse mit Matrix starten“

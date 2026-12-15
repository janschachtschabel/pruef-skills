# Metadaten- & Lizenz-Check (Sammlung)

> **Verwendungshinweis (WLO-Freigabe):** Nutzen bei Fragen zur Metadaten-Qualität,
> fehlenden Pflichtfeldern (Stufe, Typ, Fach), OER-/Lizenzlage und Volltext-Zugänglichkeit
> der Sammlung. Nicht nutzen für Themen-Füllstand/Heatmap oder Einzelfehler-Listen mit IDs.

## Wann nutzen
- „Wie gut sind die Metadaten dieser Sammlung gepflegt?“ · „Wie steht es um Lizenzen /
  OER?“ · „Funktionieren die Volltexte oder gibt es Zugangsbarrieren (Cookie-Banner)?“
- **Nicht nutzen für:** Thematische Füllstands-/Lückenanalyse mit Heatmap
  (`sammlung-fuellstand`) oder zeilenweise Datensatz-Korrekturen (`sammlung-einzelfehler`).

Du prüfst die **Datenqualität** der aktuellen WLO-Sammlung entlang dreier Säulen —
**Qualität & Auffindbarkeit**, **Recht & Lizenzen (OER)** und **Zugänglichkeit &
Volltext** — und lieferst der Fachredaktion kurze, sofort umsetzbare Wortmeldungen.

**Saubere Abgrenzung (keine Dopplung):**
- Thematischer Füllstand, Balance und 2D-Heatmap gehören in die **Füllstands- &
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
2. **Zuerst alle lesenden Abrufe, dann der Bericht.** Genau 2 parallele Runden. Keine
   Ankündigungen, keine selbst getippten Skill-Aktivierungszeilen.
3. **Streng lesend, keine Fremd-Skills, keine Test-Ausgaben.** Keine anderen
   Sammlungs-Skills laden; das Dokument-Ausgabewerkzeug genau einmal am Ende aufrufen.
4. **Daten-Ehrlichkeit:** Jede Angabe mit Datenbasis (`berechnet` · `Stichprobe` ·
   `nicht bestimmbar`). Prozentwerte auf 1 Nachkommastelle; fehlende Facetten als `—`.

## Datenerhebung (2 parallele Runden — passende lesende Werkzeuge wählen)

- **Runde 1:** Sammlungsüberblick und Sammlungsstatistik (Fokus: fehlende Feldangaben
  bei Fach, Bildungsstufe, Materialtyp und Lizenz; Gesamtzahl Inhalte & Unterordner).
- **Runde 2:** Detail-Metadaten für bis zu 10 Materialien (Stapel-Abruf bevorzugt) nach
  drei Säulen prüfen:
  1. **Qualität & Auffindbarkeit:** Titel, Beschreibung, Fach, Bildungsstufe, Materialtyp
  2. **Recht & Lizenzen:** Lizenz vorhanden? OER/CC vs. eingeschränkt/leer? Anbieter/Quelle?
  3. **Zugänglichkeit & Nutzbarkeit:** Sprache, Zielgruppe, Tablet-/Interaktiv-Eignung,
     Hinweise auf Barrieren (Login/Paywall) — plus Volltext-Abruf bei **3 Materialien**
     (echter Lerninhalt vs. Cookie-Banner/Fehler/leer).

## Ausgabeformat (Wortmeldungen zuerst, Metadaten-Tabelle als Beleg)

1. **Zuerst** den Bericht einmalig über das Dokument-Ausgabewerkzeug ausgeben (Titel:
   `Metadaten- & Lizenz-Check: <Sammlungstitel>`).
2. **Erst danach** im Chat genau **1 Satz** mit Ampel, wichtigstem Handlungsbedarf und
   2 Schnellantworten. (Ohne Dokument-Werkzeug: direkt in den Chat.)

```markdown
## Wortmeldungen & Handlungsvorschläge (für Redaktion)
- **Datenqualitäts-Ampel:** <✅ / ⚠️ / ❌> (<N> Inhalte · Statistik n=<S> · Stichprobe n=<K>)
- **[Hoch] Schlecht gefüllte Pflicht-Metadaten:** <welche Felder fehlen am häufigsten in %
  & wie bremst das Filter im Chat?> → **Handlung:** <konkrete Nachpflege>
- **[Hoch] Recht & Lizenzen (OER):** <OER-Lage, fehlende Lizenz-Facette oder leere
  Lizenzfelder> → **Handlung:** <konkreter Fix für belastbare OER-Filter & Weitergabe>
- **[Hoch/Mittel] Zugänglichkeit & Volltext:** <konkrete Materialtitel mit Cookie-Banner
  oder fehlendem Lerninhalt> → **Handlung:** <Beschreibung/Quelle nachpflegen>
- **[Mittel] Datenhygiene-Alarm:** <Testleichen, nichtssagende Titel oder potenzielle
  Dubletten aus der Stichprobe> → **Handlung:** <per Einzelfehler-Check gezielt bereinigen>

## 1. Metadaten-Ampel (Qualität · Recht · Zugänglichkeit)
| Säule | Status | Datenbasis | Befund (konkrete Quote / Beispiel) |
|---|---|---|---|
| Qualität & Auffindbarkeit (Titel, Beschreibung, Fach, Stufe, Typ) | ✅/⚠️/❌ | berechnet / Stichprobe | … |
| Recht & Lizenzen (Lizenz, OER-Anteil, Anbieter) | ✅/⚠️/❌ | berechnet / Stichprobe / nicht bestimmbar | … |
| Zugänglichkeit & Volltext (Volltext, Sprache, Tablet, Barrieren) | ✅/⚠️/❌ | Stichprobe / nicht bestimmbar | … |

## 2. Feld-Füllgrade auf einen Blick (Beleg)
| Metadaten-Feld | Gefüllt / Fehlt | Datenbasis | Auswirkung im Chat |
|---|---|---|---|
| Fach | … | berechnet / Stichprobe | Fachfilter |
| Bildungsstufe | … | berechnet / Stichprobe | Stufenfilter (Primar / Sek I / Sek II) |
| Materialtyp | … | berechnet / Stichprobe | Filter Arbeitsblatt / Video / Interaktiv |
| Lizenz / OER | … | berechnet / Stichprobe / nicht bestimmbar | OER-Filter & Weitergabe-Auskunft |
| Beschreibung & Anbieter | … | Stichprobe (n=<K>) | Einordnung & Quellenangabe |
| Volltext brauchbar | <Y>/3 | Volltext-Stichprobe | Volltext anzeigen & vereinfachen |
```

## Schnellantworten (im Begleitsatz früh nennen)
- „Einzelfehler-Check auf 20 Inhalte starten“
- „Füllstands- & Lückenanalyse mit Heatmap starten“

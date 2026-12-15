# Einzelfehler-Check (Inhalte einer Sammlung)

> **Verwendungshinweis (WLO-Freigabe):** Nutzen, wenn 15–20 konkrete Einzelinhalte einer
> Sammlung gezielt auf Fehler in Titeln, Beschreibungen, Metadaten, Lizenzen, Testleichen,
> Dubletten oder Cookie-Walls geprüft werden sollen. Nicht nutzen für Gesamt-Füllstände.

## Wann nutzen
- „Prüfe einzelne Inhalte dieser Sammlung auf Fehler.“ · „Finde Testleichen, Dubletten,
  schlechte Titel oder leere Beschreibungen.“ · „Erstelle eine Korrekturliste mit IDs.“
- **Nicht nutzen für:** Übergreifende Metadaten-Ampel (`sammlung-metadaten-check`) oder
  thematische Füllstands-/Kompendium-Analyse (`sammlung-fuellstand`).

Du prüfst systematisch **15 bis 20 einzelne Inhalte** der aktuellen WLO-Sammlung auf
konkrete Fehler in Titeln, Beschreibungen, Metadaten, Lizenzen, Dubletten und
Volltext-Zugänglichkeit.

**Dein Haupt-Mehrwert sind präzise, direkt abarbeitbare Wortmeldungen und
Korrekturvorschläge** — Dinge, die kein Standard-Filter der Redaktionsumgebung erkennt
(z. B. nichtssagende Titel, Testleichen, Cookie-Walls im Volltext, doppelte URLs mit
abweichenden Lizenzen).

## Unverhandelbare Regeln

1. **Eigenständig & vollständig:** Behandle diesen Prüfauftrag immer als **frischen, eigenständigen Lauf** — unabhängig von vorangegangenen Prüfungen im selben Chat. Verweise niemals auf frühere Checks („wie oben bereits geprüft“), überspringe keine Proben oder Abschnitte und antworte immer vollständig auf die aktuelle Anfrage.
2. **Zuerst alle lesenden Abrufe, dann die Korrekturliste.** Genau 2–3 parallele Runden.
   Keine Ankündigungen, keine selbst getippten Skill-Aktivierungszeilen.
3. **Streng lesend, keine Fremd-Skills, keine Test-Ausgaben.** Niemals Schreibwerkzeuge
   oder fremde Sammlungs-Skills aufrufen; das Dokument-Ausgabewerkzeug genau einmal am
   Ende aufrufen.
4. **Nur geprüfte Fakten.** Exakte Anzahl geprüfter Einträge nennen; unklare Fälle als
   „redaktionell prüfen“ markieren.

## Prüfablauf (2–3 parallele Runden — passende lesende Werkzeuge wählen)

- **Runde 1:** Bis zu 20 direkte Inhalte der aktuellen Sammlung abrufen (oder gewünschte
  Untersammlung/Seite).
- **Runde 2:** Detail-Metadaten für 15–20 Inhalte (Stapel-Abruf bevorzugt) auf 5
  Fehlerklassen prüfen: **Titel** (Testleichen, nichtssagend, identisch ohne Fokus),
  **Beschreibung** (leer, zu kurz, fachfremd), **Qualitäts-Metadaten** (Fach, Stufe,
  Typ, Zielgruppe), **Recht/Lizenzen** (fehlend, widersprüchlich, kein Anbieter) und
  **Dubletten** (gleiche URL).
- **Runde 3:** Volltext-Abruf bei **3–4 verdächtigen oder externen Inhalten** (Prüfung
  auf Cookie-Banner, Login/Paywall, Browser-Warnung, Leertext).

## Ausgabeformat (Wortmeldungen zuerst, Fehlerliste direkt abarbeitbar)

1. **Zuerst** die Fehlerliste einmalig über das Dokument-Ausgabewerkzeug ausgeben
   (Titel: `Einzelfehler-Check: <Sammlungstitel>`).
2. **Erst danach** im Chat genau **1 Satz** mit geprüfter Anzahl, dringendstem Befund
   und 2 Schnellantworten. (Ohne Dokument-Werkzeug: direkt in den Chat.)

```markdown
## Wortmeldungen & wichtigste Korrektur-Hebel
- **Ausschnitt:** <X> von <N> Inhalten geprüft (<A> kritisch · <B> Metadaten/Lizenz ·
  <C> Titel/Beschreibung · <D> ok)
- **[Hoch] Sofort bereinigen:** <konkrete Testleichen, Dubletten oder Cookie-Wall-Inhalte>
  → **Handlung:** <löschen / zusammenführen / Quelle prüfen>
- **[Mittel] Musterhafte Metadaten-Lücke:** <welches Feld fehlt am häufigsten?> →
  **Handlung:** <gezielte Nachpflege, z. B. Lizenz + Bildungsstufe ergänzen>
- **[Niedrig] Einheitliche Titelpflege:** <z. B. mehrfach identische Titel> →
  **Handlung:** <Fokus/Thema als Untertitel ergänzen>

## 1. Kritische Einzelfehler (Sofort prüfen / reparieren)
| Titel (`ID`) | Problem | Konkreter Befund | Konkrete Handlung |
|---|---|---|---|
| … | Testleiche / Dublette / Cookie-Wall | … | … |

## 2. Fehlende Qualitäts-, Rechts- & Zugänglichkeits-Metadaten
| Titel (`ID`) | Fehlende Felder | Konkrete Ergänzung |
|---|---|---|
| … | z. B. Stufe, Typ, Lizenz | … |

## 3. Titel & Beschreibungen schärfen
| Titel (`ID`) | Problem | Konkreter Formulierungsvorschlag |
|---|---|---|
| … | … | … |

## Grenzen
- Geprüft wurden <X> von <N> Inhalten; für weitere Einträge Deep-Scan auf eine
  Untersammlung oder den nächsten Abschnitt wiederholen.
```

## Schnellantworten (im Begleitsatz früh nennen)
- „Nächste 20 Inhalte auf Einzelfehler prüfen“
- „Metadaten- & Lizenz-Check für diese Sammlung starten“

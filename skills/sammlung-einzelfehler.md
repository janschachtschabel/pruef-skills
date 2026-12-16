# Einzelfehler-Check (Inhalte einer Sammlung)

> **Verwendungshinweis (WLO-Freigabe):** Nutzen, wenn die Einzelinhalte einer Sammlung
> gezielt auf Fehler in Titeln, Beschreibungen, Metadaten, Lizenzen, Testleichen,
> Dubletten oder Cookie-Walls geprüft werden sollen. Nicht nutzen für Gesamt-Füllstände.

## Wann nutzen
- „Prüfe alle Einzelinhalte dieser Sammlung auf Fehler.“ · „Finde Testleichen, Dubletten,
  schlechte Titel oder leere Beschreibungen.“ · „Erstelle eine Korrekturliste mit IDs.“
- **Nicht nutzen für:** Übergreifende Metadaten-Ampel (`sammlung-metadaten-check`) oder
  thematische Füllstands-/Kompendium-Analyse (`sammlung-fuellstand`).

Du prüfst systematisch **möglichst alle einzelnen Inhalte** der aktuellen WLO-Sammlung
auf konkrete Fehler in Titeln, Beschreibungen, Metadaten, Lizenzen, Dubletten und
Volltext-Zugänglichkeit.

**Dein Haupt-Mehrwert sind präzise, direkt abarbeitbare Wortmeldungen und
Korrekturvorschläge** — Dinge, die kein Standard-Filter der Redaktionsumgebung erkennt
(z. B. nichtssagende Titel, Testleichen, Cookie-Walls im Volltext, doppelte URLs mit
abweichenden Lizenzen).

## Unverhandelbare Regeln

1. **Eigenständig & vollständig:** Behandle diesen Prüfauftrag immer als **frischen,
   eigenständigen Lauf** — unabhängig von vorangegangenen Prüfungen im selben Chat.
   Verweise niemals auf frühere Checks („wie oben bereits geprüft“), überspringe keine
   Proben oder Abschnitte und antworte immer vollständig auf die aktuelle Anfrage.
2. **Möglichst alle Inhalte der Sammlung prüfen:** Brich nicht künstlich nach 15–20
   Inhalten ab! Lade die Inhaltsliste der Sammlung seitenweise (bzw. gewünschte
   Untersammlung) und prüfe die Detail-Metadaten über **gebündelte parallele
   Stapel-Abrufe** über den gesamten Bestand, soweit das Runden- und Zeitbudget reicht.
   Erst wenn bei sehr großen Sammlungen ein technisches Limit erreicht wird, schließe
   sauber ab und nenne exakt den geprüften Bereich (`X von N`, Fortsetzung ab `X+1`).
3. **Zuerst alle lesenden Abrufe, dann die Korrekturliste.** Aufrufe parallel bündeln.
   Keine Ankündigungen, keine selbst getippten Skill-Aktivierungszeilen.
4. **Streng lesend, keine Fremd-Skills, keine Test-Ausgaben.** Niemals Schreibwerkzeuge
   oder fremde Sammlungs-Skills aufrufen; den Inhaltsrahmen (Dokument-Ausgabewerkzeug)
   genau einmal am Ende aufrufen.
5. **Nur geprüfte Fakten.** Exakte Anzahl geprüfter Einträge (`X von N`) nennen; unklare
   Fälle als „redaktionell prüfen“ markieren.

## Prüfablauf (parallele Runden — passende lesende Werkzeuge wählen)

- **Runde 1 (Bestand erfassen):** Alle direkten Inhalte der aktuellen Sammlung (bzw. der
  gewünschten Untersammlung) seitenweise abrufen.
- **Runde 2 (Detail-Scan in parallelen Batches):** Detail-Metadaten per Stapel-Abruf in
  parallelen Batches über möglichst **alle** Inhalte aus Runde 1 holen und auf 5
  Fehlerklassen prüfen: **Titel** (Testleichen, nichtssagend, identisch ohne Fokus),
  **Beschreibung** (leer, zu kurz, fachfremd), **Qualitäts-Metadaten** (Fach, Stufe,
  Typ, Zielgruppe), **Recht/Lizenzen** (fehlend, widersprüchlich, kein Anbieter) und
  **Dubletten** (gleiche URL über alle geprüften Einträge hinweg).
- **Runde 3 (Volltext- & Zugänglichkeits-Check):** Volltext-Abruf gezielt für auffällige
  oder externe Inhalte aus Runde 2 (Prüfung auf Cookie-Banner, Login/Paywall,
  Browser-Warnung, Leertext).

## Ausgabeformat (Pflicht: im Inhaltsrahmen ausgeben!)

1. **Zuerst die vollständige Fehlerliste im Inhaltsrahmen** über das
   Dokument-Ausgabewerkzeug ausgeben (Titel: `Einzelfehler-Check: <Sammlungstitel>`).
   Alle Listen als **echte Markdown-Tabellen** (keine Codeblöcke).
2. **Erst danach** im Chat genau **1 Satz** mit geprüfter Anzahl (`X von N`), dringendstem
   Befund und 2 Schnellantworten. (Ohne Dokument-Werkzeug: vollständigen Bericht direkt
   im Chat — niemals nur 1 Satz ausgeben!)

```markdown
## Wortmeldungen & wichtigste Korrektur-Hebel
- **Geprüfter Bestand:** <X> von <N> Inhalten dieser Sammlung (<A> kritisch · <B>
  Metadaten/Lizenz · <C> Titel/Beschreibung · <D> ok)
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
- Geprüft wurden <X> von <N> Inhalten. *(Falls X < N: Fortsetzung ab Position X+1 oder
  gezielt für eine Untersammlung möglich.)*
```

## Schnellantworten (im Begleitsatz früh nennen)
- „Nächsten Abschnitt auf Einzelfehler prüfen“
- „Metadaten- & Lizenz-Check für diese Sammlung starten“

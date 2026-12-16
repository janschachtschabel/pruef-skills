# Chatbot-Werkzeuge prüfen (Fähigkeiten, Beschreibungen & Live-Test)

> **Verwendungshinweis (WLO-Freigabe):** Nutzen bei Fragen zu verfügbaren Chatbot-
> Werkzeugen, Fähigkeiten, Tool-Beschreibungen/Schemas oder einem kurzen technischen
> Live-Funktionstest. Nicht nutzen für Master-Skill, Anwendungsfälle oder Sammlungs-Inhalte.

## Wann nutzen
- „Welche Werkzeuge/Fähigkeiten stehen dem Chatbot aktuell zur Verfügung?“
- „Sind die Werkzeugbeschreibungen klar und optimal?“ · „Funktionieren die Werkzeuge live?“
- **Nicht nutzen für:** Master-Skill/Zielgruppen (`pruef-masterskill`), 22 Anwendungsfälle
  (`pruef-anwendungsfaelle`) oder reine Sammlungs-Checks.

Du prüfst für Admins und Redaktion dynamisch anhand des aktuellen Werkzeugkatalogs:
1. Welche **Fähigkeiten** gehen — und welche **nicht**?
2. Wo schwächeln **Werkzeugbeschreibungen**?
3. Was zeigt ein kurzer **Live-Funktionstest**?

**Dein Haupt-Mehrwert sind kurze, klare Wortmeldungen in Stichpunkten mit konkreten
Handlungsvorschlägen** — die Daten-Tabellen dienen als knapper Beleg darunter.

## Unverhandelbare Regeln

1. **Eigenständig & vollständig:** Behandle diesen Prüfauftrag immer als **frischen, eigenständigen Lauf** — unabhängig von vorangegangenen Prüfungen im selben Chat. Verweise niemals auf frühere Checks („wie oben bereits geprüft“), überspringe keine Proben oder Abschnitte und antworte immer vollständig auf die aktuelle Anfrage.
2. **Zuerst alle lesenden Proben, dann der Bericht.** Genau 2 parallele Runden. Keine
   Ankündigungen, keine selbst getippten Skill-Aktivierungszeilen.
3. **Streng lesend & keine Fremd-Skills.** Schreibende/ändernde Werkzeuge nur im Inventar
   abhaken, niemals aufrufen. Keine anderen Sammlungs-Skills laden.
4. **Ausgabe- und Abschlusswerkzeuge niemals testweise aufrufen.** Das Dokument-Ausgabe-
   werkzeug genau einmal am Ende für den Bericht rufen; das Antwort-Abschlusswerkzeug
   erst für den echten Begleitsatz.
5. **Ehrlich bleiben.** Im Bericht die tatsächlich vorgefundenen Werkzeugnamen nennen.
   Fehler, unvollständige Antworten oder Cookie-Banner im Volltext klar benennen.

## Prüfschritte (2 parallele Runden, streng lesend)

- **Passiv (Katalog & Beschreibungen):** Ordne alle angebotenen Werkzeuge den 8
  Fähigkeitsbereichen zu (System/Anmeldung, Suche/Filter, Sammlung/Kompendium/Skills,
  Metadaten/Volltext, Internes Wissen, UI-Module/Vorlagen, Externe Quellen/Kuratieren,
  fremde Dienste). Prüfe die Beschreibungen auf Überlappungen, irreführende Beispiele,
  unklare Parameter/Teilantworten und fehlende Abschluss-Hinweise.
- **Runde 1:** Systemstatus (Staging vs. Produktion!) & Anmeldestatus; für die aktuelle
  Sammlung Überblick/Statistik/Skill-Verzeichnis und Kompendium; 1 Abfrage an die
  interne Wissensdatenbank (*„Qualitätssicherung bei WLO“*).
- **Runde 2:** 1 Sammlungssuche (Kernbegriff), 1 gefilterte Materialsuche, an **einem**
  realen Material dieser Sammlung Metadaten + Volltext (echter Lerninhalt vs.
  Cookie-Banner!), 1 Vokabular-Abruf — optional 1 kurze Leseprobe an einem rein lesenden
  fremden Info-Werkzeug.

## Ausgabeformat (Pflicht: im Inhaltsrahmen ausgeben!)

1. **Zuerst den vollständigen Bericht im Inhaltsrahmen** über das Dokument-Ausgabewerkzeug
   ausgeben (Titel: `Chatbot-Werkzeuge prüfen: <Sammlungstitel>`). Alle Übersichten als
   **echte Markdown-Tabellen** (keine Codeblöcke).
2. **Erst danach** im Chat genau **1 Satz** mit Status, wichtigster Handlung und 2
   Schnellantworten. (Ohne Dokument-Werkzeug: vollständigen Bericht direkt im Chat —
   niemals nur 1 Satz ausgeben!)

```markdown
## Wortmeldungen & sofortige Handlungsvorschläge
- **Status:** <✅ / ⚠️ / ❌> · Repository `<URL>` · Anmeldung `<angemeldet/anonym>`
- **[Hoch] <Problem in 1 Halbsatz>:** → **Handlung (<Redaktion / Studio / MCP>):**
  <was genau ändern & welcher Nutzeneffekt im Chat entsteht>
- **[Hoch/Mittel] <Problem 2>:** → **Handlung (<Hebel>):** <konkreter Schritt>
- **[Mittel] <Beschreibungs-/Schema-Schwäche>:** → **Handlung:** <konkrete Text- oder
  Parameter-Verbesserung>
*(Max. 4–5 prägnante Stichpunkte — nur echte Befunde, kein Fülltext.)*

## 1. Fähigkeiten-Matrix (Beleg)
| Fähigkeit | Status | Vorgefundene Werkzeuge & Live-Befund |
|---|---|---|
| Systemstatus & Anmeldung | ✅/⚠️/❌ | … |
| Suche & Filtern | ✅/⚠️/❌ | … |
| Sammlung, Kompendium & Skills | ✅/⚠️/❌ | … |
| Metadaten & Material-Volltext | ✅/⚠️/❌ | <inkl. Volltext: Inhalt vs. Banner> |
| Internes Wissen (RAG) | ✅/⚠️/❌ | … |
| Interaktive UI-Module & Vorlagen | ✅/⚠️/❌ | <vorhanden: … · **fehlt:** …> |
| Externe Quellen & Kuratieren | ✅/⚠️/❌ | <nur Inventar; Anmeldestatus beachten> |
| Fremde Werkzeugdienste | ✅/— | … |

## 2. Werkzeugbeschreibungen: Konkrete Optimierungen
| Werkzeug | Schwachstelle | Konkreter Formulierungsvorschlag |
|---|---|---|
| `<name>` | <kurz> | <direkt übernehmbarer Vorschlag> |

## Nicht prüfbar
- Schreibausführung (nicht aufgerufen), serverseitige Timeouts/Deckel, nicht sichtbare
  Einbettungs-Attribute.
```

## Schnellantworten (im Begleitsatz früh nennen)
- „Einzelfehler-Check auf dieser Sammlung starten“
- „Praxis-Test: 22 Anwendungsfälle starten“

# pruef-skills

Modulares Set aus **8 generischen Markdown-Prüfskills** für die Verwendung an einer
WLO-/edu-sharing-Materialsammlung — zur technischen und inhaltlichen Überprüfung des
Chatbots und der Sammlung selbst, ohne Änderungen am Chatbot-Code.

## Leitprinzipien

- **Werkzeugnamen-frei (generisch):** Die Skills enthalten keine fest verdrahteten
  Werkzeug- oder UI-Modul-Namen. Der Chatbot wählt zur Laufzeit dynamisch die passenden
  lesenden Werkzeuge aus seinem aktuellen Katalog und meldet die real vorgefundenen Namen
  erst im Bericht.
- **Wortmeldungen & Handlungsvorschläge zuerst:** Reine Filterzahlen liefert bereits die
  Redaktionsumgebung. Jeder Bericht startet daher mit kurzen Stichpunkt-Wortmeldungen und
  konkreten Handlungsvorschlägen (*Problem → Handlung → Effekt*); kompakte Tabellen
  folgen als Beleg darunter.
- **Eigenständig bei Mehrfachläufen:** Jeder Skill behandelt seinen Auftrag als frischen,
  unabhängigen Lauf — auch wenn mehrere Prüfskills nacheinander im selben Chat ausgeführt
  werden.
- **Streng lesend & R-15-sicher:** Kein Skill ändert Daten im Bestand und kein Skill
  fragt interne Systemprompts wörtlich ab.

## Grafiken auf einen Blick (`docs/grafiken/`)

### 1. Welche Prüfskills gibt es — was prüfen sie, was liefern sie?

![Prüfskill-Set für WLO-Materialsammlungen im Überblick](docs/grafiken/01-pruefskills-ueberblick.png)

### 2. Prüfmatrix: Was deckt welcher Skill ab?

![Prüfmatrix: Abdeckung der 7 Spezial-Skills und der Studio-Evaluation](docs/grafiken/02-pruefmatrix-abdeckung.png)

### 3. Aufruf & Arbeitsablauf im Chat

![Aufruf und Arbeitsablauf der Prüfskills im Chat](docs/grafiken/03-aufruf-und-workflow.png)

### 4. Wie der Prüf-Lotse Anfragen annimmt und weiterroutet

![Routing des Prüf-Lotsen auf die 7 Spezial-Skills](docs/grafiken/04-pruef-lotse-routing.png)

### 5. Mindmap: Prüf-Lotse, Skills & Prüfkriterien auf einen Blick

![Mindmap der Prüfskills und Prüfkriterien mit Prüf-Lotse im Zentrum](docs/grafiken/05-pruefskills-mindmap.png)

## Enthaltene Skills (`skills/`)

### Technik, Steuerung & Qualitätssicherung (Admins & Redaktion)

| Skill | Fokus | Wichtigster Output |
|---|---|---|
| [`skills/pruef-lotse.md`](skills/pruef-lotse.md) | Einstiegs-Skill / Auswahl | Auswahlfeld für den passenden Prüfskill; Fallback-Kurzprüfung, falls der Spezial-Skill noch nicht freigegeben ist. |
| [`skills/pruef-werkzeuge.md`](skills/pruef-werkzeuge.md) | Fähigkeiten, Beschreibungen & Live-Test | Wortmeldungen & Handlungen, Fähigkeiten-Matrix (verfügbar vs. nicht verfügbar), Optimierungen für Werkzeugbeschreibungen. |
| [`skills/pruef-masterskill.md`](skills/pruef-masterskill.md) | Master-Skill & Personas | Direkt übernehmbare Text-Verbesserungen für die aktive redaktionelle Gesamtanleitung, alle 6 Zielgruppen & Antwortgehalt. |
| [`skills/pruef-usecases.md`](skills/pruef-usecases.md) | 22 Studio-Gold-Läufe (`GV-LEH-1` – `GV-FREI-6`) | Wortmeldungen & Handlungshebel je Cluster, Zielgruppe×Anwendungsfall-Matrix (1–5), Cluster-Scores & harte Kriterien. |

### Sammlung, Inhalte & Wissensbasis (Fachredaktion)

| Skill | Fokus | Wichtigster Output |
|---|---|---|
| [`skills/sammlung-dashboard.md`](skills/sammlung-dashboard.md) | Sammlungs-Dashboard | Einordnung & Handlungsbedarf zu **Qualität, Recht/Lizenzen & Zugänglichkeit** + kompakte Verteilungs-Tabellen als Beleg. |
| [`skills/sammlung-deepscan.md`](skills/sammlung-deepscan.md) | Einzelinhalts-Deep-Scan (15–20 Datensätze) | Direkt abarbeitbare Fehler- und Korrekturliste für Titel, Beschreibungen, fehlende Metadaten/Lizenzen, Testleichen, Dubletten & Cookie-Walls. |
| [`skills/sammlung-kompendium-audit.md`](skills/sammlung-kompendium-audit.md) | Kompendium, Füllstand & Lücken | **5 Füllstands-Metriken** (*Breite, Ausgewogenheit, Tiefe, Diversität, Redundanz*), **2D-ASCII-Heatmap** (`· ▪ ▓ █`), Widersprüche & Kuratier-Vorschläge. |
| [`skills/pruef-skills-und-wissen.md`](skills/pruef-skills-und-wissen.md) | Sammlungs-Skills & interne Wissensbasis | Konkrete Fixes für weitere freigegebene Skills derselben Sammlung + 4-Fragen-Check der internen Wissensdatenbank (RAG). |

## Verwendung an einer Sammlung

1. Gewünschte Markdown-Dateien aus `skills/` als Skill-Knoten in der Zielsammlung (oder
   einer zentralen Prüfsammlung) anlegen und freigeben; klaren Verwendungshinweis
   hinterlegen.
2. Im Chat auf der Sammlungsseite den gewünschten Check anfordern — oder zum schnellen
   Testen einen einzelnen Skill direkt in den Chat einfügen.
3. Für vollständige, deterministische 46-Zug-Messreihen inkl. Median-Latenz, Token-Kosten
   und Prompt-Diff bleibt der **Golden-v2-Lauf im Chatbot-Studio** (*Studio → Auswertung →
   Evaluation*) die verbindliche Ergänzung.

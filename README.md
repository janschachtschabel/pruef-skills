# pruef-skills

Modulares Set aus **8 generischen Markdown-Prüfskills** für die Verwendung an einer
WLO-/edu-sharing-Materialsammlung — zur technischen und inhaltlichen Überprüfung des
Chatbots und der Sammlung selbst, ohne Änderungen am Chatbot-Code.

## Leitprinzipien

- **Niederschwellig & trennscharf:** Jeder Skill beantwortet genau eine klare Frage —
  ohne Dopplungen zwischen *Füllstands- & Lückenanalyse*, *Metadaten- & Lizenz-Check*
  und *Einzelfehler-Check*.
- **Werkzeugnamen-frei (generisch):** Die Skills enthalten keine fest verdrahteten
  Werkzeug- oder UI-Modul-Namen. Der Chatbot wählt zur Laufzeit dynamisch die passenden
  lesenden Werkzeuge aus seinem aktuellen Katalog und meldet die real vorgefundenen Namen
  erst im Bericht.
- **Wortmeldungen & Handlungsvorschläge zuerst:** Reine Filterzahlen liefert bereits die
  Redaktionsumgebung. Jeder Bericht startet daher mit kurzen Stichpunkt-Wortmeldungen und
  konkreten Handlungsvorschlägen (*Problem → Handlung → Effekt*); kompakte Tabellen
  und Heatmaps folgen als Beleg darunter.
- **Eigenständig bei Mehrfachläufen:** Jeder Skill behandelt seinen Auftrag als frischen,
  unabhängigen Lauf — auch wenn mehrere Prüfskills nacheinander im selben Chat ausgeführt
  werden.
- **Sicheres Triggering:** Jeder Skill trägt ganz oben einen fertigen
  `Verwendungshinweis (WLO-Freigabe)` sowie eine klare `Wann nutzen / Nicht nutzen`-
  Abgrenzung, damit der Chatbot bei mehreren Skills zuverlässig den richtigen auswählt.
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

### Sammlung, Inhalte & WLO-Wissen (Fachredaktion)

| Skill | Die eine Frage | Wichtigster Output |
|---|---|---|
| [`skills/sammlung-fuellstand.md`](skills/sammlung-fuellstand.md) **Füllstands- & Lückenanalyse** | *Wie voll & ausgewogen ist die Sammlung — und wo fehlen Themen?* | **5 Füllstands-Metriken** (*Breite, Ausgewogenheit, Tiefe, Diversität, Redundanz*), **farbige Ampel-Coverage-Matrix** (`⬜ 🟨 🟩 🟦`), Kompendium-Widersprüche & Kuratier-Suchen. |
| [`skills/sammlung-metadaten-check.md`](skills/sammlung-metadaten-check.md) **Metadaten- & Lizenz-Check** | *Wie gut sind Metadaten, Lizenzen (OER) und Volltexte gepflegt?* | **Metadaten-Ampel** (*Qualität · Recht/Lizenzen · Zugänglichkeit/Volltext*), Feld-Füllgrade mit Datenbasis & Datenhygiene-Alarm. |
| [`skills/sammlung-einzelfehler.md`](skills/sammlung-einzelfehler.md) **Einzelfehler-Check (Inhalte)** | *Welche konkreten Datensätze haben Fehler?* | Direkt abarbeitbare Korrekturliste über möglichst **alle Inhalte** der Sammlung (Titel, Beschreibungen, fehlende Lizenzen, Testleichen, Dubletten & Cookie-Walls). |
| [`skills/pruef-skills-und-wissen.md`](skills/pruef-skills-und-wissen.md) **Sammlungs-Skills & WLO-Wissen** | *Sind die Skills der Sammlung widerspruchsfrei und ist das WLO-Wissen aktuell?* | Konkrete Fixes für weitere freigegebene Skills derselben Sammlung + 4-Fragen-Check der internen Wissensdatenbank (RAG). |

### Technik, Steuerung & Qualitätssicherung (Admins & Redaktion)

| Skill | Die eine Frage | Wichtigster Output |
|---|---|---|
| [`skills/pruef-lotse.md`](skills/pruef-lotse.md) **Prüf-Lotse (Auswahl)** | *Welche Prüfung passt zu meinem Anliegen?* | Direkt-Routing oder 7-Punkte-Auswahlfeld; sicherer 5-Punkt-Fallback, falls ein Spezial-Skill noch fehlt. |
| [`skills/pruef-werkzeuge.md`](skills/pruef-werkzeuge.md) **Chatbot-Werkzeuge prüfen** | *Welche Werkzeuge sind aktiv, gut beschrieben und funktionsfähig?* | Wortmeldungen & Handlungen, Fähigkeiten-Matrix (verfügbar vs. nicht verfügbar), Optimierungen für Tool-Beschreibungen. |
| [`skills/pruef-masterskill.md`](skills/pruef-masterskill.md) **Master-Skill & Zielgruppen** | *Steuert die Anleitung alle 6 Zielgruppen, Anrede und Antworttiefe sauber?* | Direkt übernehmbare Text-Verbesserungen für die aktive Gesamtanleitung, alle 6 Zielgruppen & Antwortgehalt. |
| [`skills/pruef-anwendungsfaelle.md`](skills/pruef-anwendungsfaelle.md) **Praxis-Test: 22 Anwendungsfälle** | *Wie gut meistert der Chatbot typische Nutzeranfragen auf dieser Sammlung?* | Wortmeldungen & Handlungshebel je Cluster, Zielgruppe×Anwendungsfall-Matrix (1–5), Cluster-Scores & harte Kriterien. |

## Verwendung an einer Sammlung

1. Gewünschte Markdown-Dateien aus `skills/` als Skill-Knoten in der Zielsammlung (oder
   einer zentralen Prüfsammlung) anlegen und freigeben. Den fertigen
   **`Verwendungshinweis (WLO-Freigabe)`** ganz oben aus der jeweiligen Datei direkt in
   das Beschreibungsfeld übernehmen — so erkennt der Chatbot sicher, wann welcher Skill
   greift.
2. Im Chat auf der Sammlungsseite den gewünschten Check anfordern — oder zum schnellen
   Testen einen einzelnen Skill direkt in den Chat einfügen.
3. Für vollständige, deterministische 46-Zug-Messreihen inkl. Median-Latenz, Token-Kosten
   und Prompt-Diff bleibt der **Golden-v2-Lauf im Chatbot-Studio** (*Studio → Auswertung →
   Evaluation*) die verbindliche Ergänzung.

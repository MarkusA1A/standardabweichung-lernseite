# Die Standardabweichung — Lernseite für Investoren

Eine interaktive, deutschsprachige Lernseite, die die **Standardabweichung (σ)** als
zentrales Risikomaß in der Investmentanalyse erklärt. Von der Grundlagenformel über
Visualisierungen bis hin zu Praxisbeispielen und einem Quiz — alles in einer einzigen,
abhängigkeitsfreien HTML-Datei.

**🔗 Live-Seite:** https://markusa1a.github.io/standardabweichung-lernseite/

---

## Inhalt der Seite

Die Seite ist als didaktisches Modul aufgebaut und führt Schritt für Schritt durch das Thema:

| Abschnitt | Beschreibung |
|-----------|--------------|
| **Hero-Vergleich** | Zwei Wertpapiere mit gleicher Durchschnittsrendite, aber unterschiedlicher Volatilität — interaktiv über einen σ-Regler steuerbar. |
| **Grundlagen** | Erklärung der Standardabweichung samt Formel und einem **interaktiven Rechner**, der Mittelwert, Varianz und σ Schritt für Schritt herleitet. |
| **Visualisierung** | Eine dynamische **Glockenkurve** mit der 68-95-99,7-Regel (±1σ, ±2σ, ±3σ) sowie ein Block zu **einfacher, zweifacher und dreifacher Standardabweichung** mit live berechneten Renditebändern, die sich mit dem σ-Regler mitbewegen. |
| **Praxisbeispiele** | Synthetische Kursverläufe eines defensiven und eines zyklischen Wertpapiers, inkl. **Sharpe-Ratio-Rechner** und Makrodaten-Vergleich. |
| **Anwendung** | Checkliste für den Investmentalltag und ein Akkordeon mit häufigen Fehleinschätzungen. |
| **Quiz** | Fünf Fragen zur Selbstüberprüfung mit direktem Feedback und Auswertung. |

Zusätzlich zeigt ein schwebendes **Sigma-Messgerät** (Gauge-Widget) die aktuell
eingestellte Volatilität an, sobald man mit den Reglern interagiert.

---

## Technik

- **Reines HTML/CSS/JavaScript** — kein Build-Schritt, keine Frameworks, keine externen JS-Bibliotheken.
- Alle Diagramme (Kursverläufe, Glockenkurve, Balken, Gauge) werden per **Canvas** und **SVG** direkt im Browser gerendert.
- Zufallsdaten werden mit einem **deterministischen Seed** (`mulberry32`) erzeugt, damit die Beispiele reproduzierbar sind.
- Einzige externe Ressource: die Schriftarten **Fraunces**, **IBM Plex Sans** und **IBM Plex Mono** von Google Fonts.
- Responsives Layout für Desktop und Mobilgeräte.

---

## Projektstruktur

```
.
├── index.html                  # Die komplette Lernseite (Markup, Styles, Skripte)
├── .github/
│   └── workflows/
│       └── pages.yml           # GitHub-Actions-Workflow für das automatische Deployment
└── README.md
```

---

## Lokal ausführen

Da es sich um eine statische Seite handelt, genügt es, `index.html` im Browser zu öffnen:

```bash
# Einfach die Datei öffnen …
open index.html          # macOS
xdg-open index.html      # Linux

# … oder über einen lokalen Webserver (empfohlen)
python3 -m http.server 8000
# danach http://localhost:8000 aufrufen
```

---

## Deployment (GitHub Pages)

Die Seite wird automatisch über **GitHub Actions** veröffentlicht.

- Der Workflow [`.github/workflows/pages.yml`](.github/workflows/pages.yml) wird bei jedem
  Push auf den Branch `claude/app-standardabweichung-jqvvd5` sowie manuell
  (`workflow_dispatch`) ausgelöst.
- Er lädt den Inhalt des Repositories als Pages-Artefakt hoch und deployt ihn.
- **Quelle:** In den Repository-Einstellungen unter *Settings → Pages* ist als Source
  **„GitHub Actions"** ausgewählt.

Jede Änderung, die auf den Branch gepusht wird, aktualisiert somit die Live-Seite von selbst.

---

## Hinweis

Diese Seite dient ausschließlich der Wissensvermittlung zu statistischen Konzepten und
stellt **keine Anlageberatung** dar. Alle Kurs- und Kennzahlenbeispiele sind synthetisch
erzeugt und nicht repräsentativ für reale Wertpapiere.

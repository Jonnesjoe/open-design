---
name: jonas-machts-wieder
description: Design-System für "Jonas macht's wieder" — Handwerksbetrieb für Reparatur und Instandsetzung in Bergisch Gladbach mit warmer, erdiger Handwerkerästhetik
user-invocable: true
---

# Jonas macht's wieder — Design System Skill

Wiederverwendbares Design-System für den Handwerksbetrieb "Jonas macht's wieder" aus Bergisch Gladbach.

## Was ist enthalten

Ein vollständiges, produktionsreifes Design-System mit:

- **Farbpalette:** Warme, erdige Handwerkerfarben (Warmes Leinen, Holzkohle, Werkstattgrün, Holzton)
- **Typografie:** Space Grotesk (Display), Inter (Body), JetBrains Mono (Code/Preise)
- **Layout-Posture:** Werkzeugkiste-Ästhetik mit 12px Cornerradius, 2px Borders, großzügigen Touch-Targets
- **Komponenten:** Button, Card, Form, Navigation, Service List, Pricing Table, Testimonial Card
- **Artifacts:** Landing Page, Pitch Deck, Poster, Email, Newsletter, Form
- **Voice & Tone:** Bodenständig, ehrlich, nahbar — ohne Fachjargon

## Quellkontext

Extrahiert aus dem Gründungskonzept von Jonas Förster (Stand: 26. Juli 2026).

**Geschäftsmodell:** Ein-Personen-Betrieb für die Reparatur und Instandsetzung der vielen kleinen Dinge in privaten Haushalten — handwerklich und technisch. Motto: "Dinge sollen ein Leben lang halten."

**Kernprinzip:** Instandsetzen vor Ersetzen — vereint traditionelles Zimmerhandwerk mit Informationstechnik.

**Zielgruppe:**
- Ältere Menschen mit eigenem Haus
- Berufstätige Paare und Familien
- Erben mit Haushaltsauflösungen
- Kleine Läden, Praxen, Cafés

**Standort:** Bergisch Gladbach und Umgebung (111.361 Einwohner im direkten Einzugsgebiet)

**Quelldatei:** `assets/Gruendungskonzept_Jonas_Foerster.pdf`

## Wann dieses Skill verwenden

Nutze dieses Design-System when:

- Du eine Website, Landingpage oder Marketing-Material für "Jonas macht's wieder" erstellst
- Du ein Handwerker-Brand mit warmer, vertrauenswürdiger Ästhetik benötigst
- Du eine Referenz für bodenständige, ehrliche Designsprache suchst
- Du Reparatur-, Instandsetzungs- oder Nachhaltigkeits-Projekte gestaltest

**Trigger-Phrasen:**
- "Jonas macht's wieder Design"
- "Handwerker Brand System"
- "Reparatur Design Style"
- "Werkstattgrün Palette"

## Wie zu verwenden

### 1. Quick Start — Tokens laden

```html
<!doctype html>
<html lang="de">
<head>
  <link rel="stylesheet" href="colors_and_type.css">
</head>
<body style="background: var(--bg); color: var(--fg);">
  <h1 style="font-family: var(--font-display);">Jonas macht's wieder</h1>
  <p style="font-family: var(--font-body);">
    Reparatur und Instandsetzung für Haushalt und Technik
  </p>
  <button style="background: var(--accent); color: white; 
                 border-radius: var(--radius); padding: var(--size-md);">
    Jetzt anfragen
  </button>
</body>
</html>
```

### 2. Design-System-Highlights

**Farbpalette:**
- `--bg`: `#faf8f5` (Warmes Leinen) — Haupthintergrund
- `--fg`: `#2a2621` (Holzkohle) — Fließtext, Überschriften
- `--accent`: `#4a7c4e` (Werkstattgrün) — Primäre Aktionen
- `--accent-secondary`: `#a16940` (Holzton) — Sekundäre Aktionen, Hover
- `--surface`: `#ffffff` (Reinweiß) — Karten, Panels
- `--muted`: `#6b6760` (Warmes Grau) — Sekundärtext
- `--border`: `#d9d5cf` (Sandlinie) — Rahmen, Trennlinien

**Typografie:**
- Display: Space Grotesk (500, 700) + Fallbacks
- Body: Inter (400, 500, 600) + Fallbacks
- Mono: JetBrains Mono (400) + Fallbacks

**Layout:**
- Radius: 12px (wie abgerundete Werkzeuggriffe)
- Borders: 2px (sichtbare, solide Strukturierung)
- Spacing: 8px Baseline Grid
- Touch-Targets: ≥ 48px (für ältere Zielgruppe)

### 3. Komponenten-Referenzen

**Buttons:**
```html
<!-- Primary: Werkstattgrün -->
<button class="btn-primary">Jetzt anfragen</button>

<!-- Secondary: Holzton -->
<button class="btn-secondary">Mehr erfahren</button>
```

**Cards:**
```html
<div class="card">
  <h3>Haushalt und Reparatur</h3>
  <p>Die Liste abarbeiten — Montage, Aufbau, Justieren...</p>
</div>
```

**Service List:**
```html
<ul class="service-list">
  <li>
    <span class="icon">🔧</span>
    <div>
      <h4>Haushalt und Reparatur</h4>
      <p>Halbtag 270 €, Ganztag 510 €</p>
    </div>
  </li>
</ul>
```

### 4. Dateistruktur

```
.
├── README.md                          # Package-Übersicht
├── DESIGN.md                          # Kanonische Designsystem-Spezifikation
├── SKILL.md                           # Diese Datei
├── brand.json                         # Strukturierte Brand-Definition
├── colors_and_type.css                # Wiederverwendbare Tokens
├── guide.md                           # Brand Guide Kurzfassung
├── assets/
│   └── Gruendungskonzept_Jonas_Foerster.pdf
├── context/
│   ├── input-DESIGN.md               # Original-Input
│   └── source-context.md             # Extraktionskontext
├── preview/
│   ├── typography.html               # Type Scale Preview
│   ├── colors.html                   # Farbpalette Preview
│   ├── spacing.html                  # Spacing Preview
│   └── components.html               # Komponenten Preview
├── system/
│   ├── index.html                    # Brand Gallery
│   ├── kit.html                      # Component Showcase (Light)
│   ├── kit.dark.html                 # Component Showcase (Dark)
│   ├── variables.css                 # Generated Tokens (Light)
│   ├── variables.dark.css            # Generated Tokens (Dark)
│   ├── tokens.*.json                 # JSON Token Files
│   ├── theme.json                    # antd Theme
│   └── artifacts/
│       ├── landing.html              # Landing Page Beispiel
│       ├── deck.html                 # Pitch Deck Beispiel
│       ├── poster.html               # Poster Beispiel
│       ├── email.html                # Email Beispiel
│       ├── newsletter.html           # Newsletter Beispiel
│       └── form.html                 # Form Beispiel
└── ui_kits/app/
    ├── index.html                     # UI-Kit Entry
    ├── components/                    # Wiederverwendbare Komponenten
    └── README.md                      # UI-Kit Dokumentation
```

### 5. Voice & Tone Guidelines

**Verwende:**
- Reparatur, Instandsetzung
- Halbtag / Ganztag / Einzeltermin
- handwerklich und technisch
- Rechnung und Haftpflicht
- abarbeiten, verlässlich, dokumentiert

**Vermeide:**
- schnell und günstig
- Flatrate
- alle Gewerke
- Notdienst 24/7
- Marketing-Floskeln
- übertriebene Versprechen

**Tone:** Bodenständig, ehrlich und nahbar. Spricht die Sprache des Kunden ohne Fachjargon. Vermittelt Zuverlässigkeit durch klare Ansagen.

### 6. Imagery Guidelines

**Style:** Authentische Arbeitsfotografie, reale Werkstatt und Einsatzorte, dokumentarischer Charakter ohne Inszenierung

**Subjects:**
- Werkzeug in Aktion (Holz- und Technikarbeiten)
- Vorher-Nachher-Fotos von Reparaturen
- Arbeitshände an Möbeln und Geräten
- Werkstattumgebung in Bergisch Gladbach
- Smart-Home-Installationen im privaten Haushalt

**Treatment:** Natürliches Licht, ehrliche Darstellung, keine Filter oder Hochglanzästhetik. Zeigt echte abgeschlossene Arbeiten, nicht gestellte Stock-Szenen.

**Avoid:**
- Generische Handwerker-Stockfotos
- Künstliche Studio-Settings
- Übertrieben inszenierte Perfektion
- Gesichtslose Modelle in sauberer Arbeitskleidung
- Symbolbilder statt echter Projekte

## Design-System Highlights

### Werkzeugkiste-Ästhetik

Das Design folgt dem Prinzip der **Werkzeugkiste-Ästhetik:**

1. **Große, freundliche Cornerradien (12px)** — wie abgerundete Werkzeuggriffe, keine scharfen Kanten
2. **Sichtbare Struktur (2px Rahmen)** — Solidität und Vertrauenswürdigkeit durch klare Abgrenzung
3. **Großzügige Hierarchie** — Display 56–72px, Body 18–20px (für ältere Zielgruppe)
4. **Handwerkliche Materialität** — keine Gradients, nur dezente Elevations, ehrliche Flächen
5. **Warme Haptik** — Buttons mit sattem Grün und subtiler Textur, Hover mit Holzton-Akzent
6. **Mobile-First** — Touch-Targets ≥ 48px
7. **Typografische Details** — Monospace für Preise als Vertrauenssignal

### Messaging Pillars

1. **Instandsetzen vor Ersetzen** – wirtschaftlich reparabel statt Neukauf
2. **Doppelqualifikation Holz + Technik** – eine Hand für beide Bereiche
3. **Verlässlich beim Kunden** – feste Termine, Rechnung, Haftpflicht, dokumentierte Arbeit
4. **Breites Spektrum ohne Spezialisierung** – die kombinierte Kleinliste wird abgearbeitet

## Nächste Schritte nach Verwendung

1. Passe Inhalte an spezifische Projektanforderungen an
2. Ersetze Platzhalter durch echte Werkstatt-Fotografie
3. Entwickle Logo-Design (derzeit nicht vorhanden)
4. Erweitere Komponenten-Kit nach Bedarf

## Kontakt und Support

Für Fragen zum Design-System oder zur Marke:

**Jonas Förster**  
Graseggerstr. 92 · 50737 Köln  
foerster.jonas@outlook.de

**Standort:** Bergisch Gladbach und Umgebung

## Provenance

Formalized by Open Design from candidate b31f490f-0610-4fdd-bcc7-27e394820177.

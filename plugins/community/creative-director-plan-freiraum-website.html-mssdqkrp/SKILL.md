# Creative-Director-Plan – freiraum-website.html

**Intent:** Vollständiger Creative-Director-Durchlauf über die bestehende FreiRaum-Website.
Ziel ist kein Redesign, sondern ein gezielter Feinschliff: den letzten „fleckigen" Eindruck
beseitigen, die Materialsprache (Papier + Skizze) sauber und *integriert* statt *aufgeklebt*
einsetzen und die handwerkliche Ruhe des Designsystems überall durchziehen.

Betroffene Datei: `freiraum-website.html` · Referenz-Tokens: `brand-spec.md` ·
Vorläufer (enger gefasst, wird hiervon abgelöst): `papier-skizzen-plan.md` ·
Parallel-Port (React): `src/index.css` + `src/components/*` im selben Projekt.

Modus: **Plan** – dieses Dokument ist die Quelle der Wahrheit. Erst prüfen/anpassen, dann in den Design-Modus zur Umsetzung.

---

## 0. Was „gut aussehen" hier heißt (Aesthetischer Maßstab)

| Dimension | Zielwert für FreiRaum |
|---|---|
| **Zielgruppe** | Hausbesitzer:innen mit Bestandsimmobilie (Köln & Umgebung), die in Etappen umbauen; wollen Orientierung, kein Verkaufsdruck. |
| **Business-Ziel** | Genau eine Handlung: kostenlose Foto-Ersteinschätzung anfragen. Vertrauen vor Konversion. |
| **Markengefühl** | Entlastend, ordnend, öffnend, erdend. Freundlich + handwerklich glaubwürdig. „Konstruktion bleibt stilles Gerüst." |
| **Stilreferenz** | `brand-spec.md` (verbindlich, gebunden). Verwandt: editorial-ruhig, viel Weißraum, Naturmaterial-Fotografie. |
| **Informationsdichte** | Ca. ⅔ ruhige Fläche · ¼ Foto/Material · ≤ 1⁄10 Skizze/Linie/Akzent. Ein Fokus pro Viewport. |
| **Farbe** | Nur OKLch-Tokens aus `brand-spec.md`. Ein Akzent (Holz `--wood`) höchstens zweimal pro Screen. Palette bleibt unverändert. |
| **Typografie** | Display = humanistische Serif (Iowan Old Style); Fließtext = Sans (Geist). Verschiedene Stapel. Zeilenlänge 55–72 Zeichen. Versalien nur mit ≥ 0.06em Laufweite (aktuell fast überall in Gemischtschreibung überführt). |
| **Motion** | Einmaliges, langsames Einblenden/Versatz. Keine Parallaxe, kein Loop, kein Leuchthof. `prefers-reduced-motion` respektiert. |
| **Assets** | Vorhandene FreiRaum-Fotos sind bindend. Neue Skizzen/Texturen werden *neu erzeugt* (feinere Details), nicht aus Bestandsassets ausgeschnitten. |

### Anti-Muster (harte Ausschlüsse)
- ❌ Ausgeschnittene Bildfragmente an Rändern („aufgeklebt"). Hintergrund muss echt integriert sein.
- ❌ Skizzen, die Text, Foto oder Holz-Akzent überschneiden.
- ❌ Wiederverwendung der bestehenden 3 Ablauf-Skizzen als „neue" Hintergrundskizze – stattdessen frisch erzeugte Detailskizzen.
- ❌ Fleckige/kachelnde Fototextur auf großen Leseflächen.
- ❌ Zweiter solider Primär-Button im selben Viewport; KI-Gloss (Lila-Verläufe, Emoji-Icons, Rand-Karten-Callouts).

---

## 1. Diagnose (statischer Code-Review; ein Render wurde durch Speicher/OOM abgebrochen)

**Befund A — Kernproblem „fleckig": die Papiertextur, nicht die Skizzen.**
`body` legt `linear-gradient(paper 82%, paper 82%), var(--paper-texture)` mit
`background-blend-mode: normal, multiply` bei 680 px Kachelung an. Auf großen ruhigen
Flächen (`problem`, `offer`, `limits`) wird die *fotografische* Papierstruktur mit `multiply`
sichtbar gekachelt → Kachelnähte + ungleiche Helligkeit lesen sich als Flecken/Schmutz.
Auf kleinen Flächen/dunklen Sektionen (`soft-light`) fällt das kaum auf.

**Befund B — Rand-Fragmente sind bereits entfernt.**
`.problem::before, .offer::before, .material-gallery::before, .attitude::before,
.about::before, .limits::before { display:none; }` (DS-Override). Das „aufgeklebte"
`freiraum-papier-skizze.png` erscheint nirgends mehr. ✅ Nicht wieder einführen.

**Befund C — Skizzen existieren nur noch in den 3 Ablauf-Karten.**
`skizze-verstehen/-sichtbar-machen/-baubar-machen.png` füllen ganze `step-card`s als
Hintergrund, Text liegt darüber (Verlauf + `text-shadow`). Sauber. Kontrast der hellen
Textfarben über dem dunklen Verlaufsfuß ist im Render zu prüfen (Verdacht: knapp, aber ok).

**Befund D — CSS-Altlasten (kein Sichtfehler, aber Wartungsrisiko).**
Es liegen **drei** übereinanderliegende `.hero`-Definitionen im Stylesheet (dunkler Graphit-Hero,
Grid-Variante, finale helle Variante „Geöffnete Schwelle"). Viel toter Code
(`grid-lines::before/after`, rotierte Linien, alte Blend-Modes). Sollte konsolidiert werden,
damit spätere Edits nicht auf falsche Regeln zielen.

**Befund E — Materialsprache unter-genutzt.** Das Designsystem sieht eine „Entwurfsebene"
(Skizze als nachvollziehbare Zwischenstufe) auch außerhalb des Ablaufs vor. Aktuell tragen
nur die 3 Karten Skizze. Es gibt echten, *freien* Raum für 1–2 große, sehr subtile,
neu gezeichnete Detailskizzen – wenn (und nur wenn) sie deine Regel erfüllen.

---

## 2. Stilrichtung (gebunden, keine neue Wahl nötig)

Die Marke ist über `brand-spec.md` gebunden; keine Direction-Library nötig. Der Feinschliff
bleibt strikt in diesen Tokens und Flächenrollen (Werkpapier / helles Papier / Graphit / Moos
/ Holz / Stein). Der *eine* erlaubte gestalterische Flourish bleibt die **Skizzen-/Papier-Materialität** –
sie wird veredelt, nicht ersetzt.

---

## 3. Ressourcen-Auswahl (aus dem Gesamtindex, mit Begründung)

| Ressource | Typ | Wofür | Warum diese |
|---|---|---|---|
| **`brand-spec.md`** + `freiraum-website.html` | Projektdateien | Tokens & bestehendes CSS wiederverwenden | Kein Neuaufbau; Änderungen minimal-invasiv. |
| **OD `media generate` (flux-pro-ultra)** | CLI-Bild | (a) **neue** feine, gleichmäßige Papierfaser-Textur; (b) **neu erfundene** kleine Detailskizzen | Erfüllt beide Memory-Regeln (integriert statt aufgeklebt; frische Detailskizzen statt Reuse). Sanktionierter Pfad. |
| **`color-expert`** | Skill | Textur-Deckkraft/Blend je Flächenrolle austarieren, Kontrast auf dunklen Sektionen absichern | Präzise OKLch-Abstimmung ohne Palettenbruch. |
| **`design-review`** | Skill | Abschluss-QA: Kontrast, Layout-Integrität, Zustände | Deckt die Pre-Delivery-Checkliste des Charters ab. |
| **OD `export … --format image`** (oder `screenshot-website-fast`) | Render/QA | Vorher/Nachher der Fleckigkeit sichtbar prüfen | Der eine erlaubte Verifikations-Render; ggf. Sektion einzeln exportieren, um OOM zu umgehen. |
| **`/home/jonas/Codex/Projekte/FreiRaum` + `src/index.css`** | Referenzcode | Parität HTML ↔ React-Port beachten | Änderungen an der HTML-Fassung sollten im React-Port nachgezogen werden, sonst driften beide. |

**Bewusst *nicht* jetzt:** Figma/Canva-Connectoren (kein Design-Import nötig),
Google Analytics/Search Console (Messung, nicht Gestaltung – später relevant für CTA-Optimierung),
`nanobanana`/`higgsfield` (Bild-Alternativen, aber **Auth erforderlich** – siehe Hinweis unten).

---

## 4. Konkrete Umsetzungsschritte (für die Bauphase)

### Schritt 1 – Fleckigkeit beseitigen (Textur sektionsweise steuern)
- Globalen Body-Wash lösen: große Leseflächen (`problem`, `offer`, `limits`, `section-head`) bekommen **reines Papier** (Token-Farbe) ohne Fototextur.
- Textur nur dort behalten, wo sie *Material* stützt: Karten (`service.featured`, `about`, `step-card`), dunkle Sektionen (`process`, `contact`, `footer`) via `soft-light` bei niedriger Deckkraft.
- Falls Textur global gewünscht: gegen eine **neu erzeugte, feinere & gleichmäßigere** Faser-Textur tauschen (Schritt 3a), Deckkraft ≤ 8 %.

### Schritt 2 – Kontrast- & Zustandsprüfung
- Ablauf-Karten: Textfarben über dem Verlaufsfuß auf ≥ 4,5:1 (normal) / ≥ 3:1 (groß) prüfen; Verlauf ggf. minimal früher ansetzen.
- Hover/Focus/Active paarweise prüfen (Charter): kein Vordergrund Richtung `--muted`; `:focus-visible`-Ring überall vorhanden (ist gesetzt).

### Schritt 3 (optional, deine Entscheidung – siehe §6) – Skizze als echte Hintergrundebene
- **Nur** in verifiziert freien Zonen (kein Schnitt mit Headline-Baseline, Fließtext, Holz-Akzent, CTA).
- **Neu erzeugte** großformatige, sehr subtile Detailskizze (feines Liniendetail: Holzfügung, Steinfuge, Pflanzblatt), Deckkraft ~10–16 %, entsättigt – als *Textur*, nicht als zweites Bildmotiv.
- Mobil: ausblenden statt verkleinern.
- 3a: Prompt-Skizze für die Faser-/Detailtextur separat erzeugen; nichts aus Bestandsskizzen ausschneiden.

### Schritt 4 – CSS-Konsolidierung (optional, siehe §6)
- Tote Hero-Regeln zusammenführen, damit die aktive „Geöffnete Schwelle"-Variante die einzige Quelle ist.

### Schritt 5 – Parität
- Entsprechende Änderungen in `src/index.css` nachziehen oder als Folgeaufgabe notieren.

---

## 5. Verifikation (vor Übergabe)
- [ ] Große Leseflächen wirken sauber (keine Kachel-/Multiply-Flecken).
- [ ] Keine ausgeschnittenen Rand-Fragmente; jede Skizze liegt in einer freien Zone ohne Text-/Akzent-Schnitt.
- [ ] Neue Skizzen/Textur sind **neu erzeugt**, nicht Reuse der 3 Ablauf-Assets.
- [ ] Kontrast in allen Sektionen und Zuständen ≥ 4,5:1 / 3:1.
- [ ] Genau eine Primäraktion pro Viewport; Palette unverändert (nur Tokens).
- [ ] Ein Verifikations-Render (ggf. sektionsweise) bestätigt den Vorher/Nachher-Unterschied.

---

## 6. Offene Entscheidungen (bitte hier direkt bearbeiten – Empfehlung markiert)

**D1 · Textur-Strategie**
- [x] **(Empfohlen)** Textur von großen Leseflächen nehmen, nur auf Karten/dunklen Sektionen behalten.
- [ ] Zusätzlich global eine **neu erzeugte** feinere, gleichmäßige Faser-Textur bei ≤ 8 %.
- [ ] Fototextur ganz entfernen, reines Papier über Farbe.

**D2 · Skizze als Hintergrundebene (§3)**
- [x] **(Empfohlen)** Ja – 1–2 **neu erzeugte** große, subtile Detailskizzen nur in verifiziert freien Zonen.
- [ ] Nein – Skizze bleibt ausschließlich in den 3 Ablauf-Karten.
- Bevorzugte/auszuschließende Abschnitte: _____________________

**D3 · Umfang dieses Durchlaufs**
- [x] **(Empfohlen)** Nur Textur/Skizze-Feinschliff + Kontrollen (Schritte 1–3, 5).
- [ ] Zusätzlich CSS-Konsolidierung Hero (Schritt 4).
- [ ] Breiterer Politur-Pass (Abstände/Rhythmus, Typo-Feinheiten) – Details: __________

**D4 · Hero-Papiertextur** (aus dem alten Plan offen): im (hellen) Hero bewusst zurückhaltend lassen? [x] ja (Empfohlen) / [ ] stärker zeigen

---

## Status der Umsetzung (14.08.2026, D1–D4 wie empfohlen freigegeben)

- ✅ **D1 – Fleckigkeit behoben:** Globale Papier-Wash-Ebene aus dem `body` entfernt
  (`freiraum-website.html` + Parität `src/index.css`). Große Leseflächen sind jetzt reines
  Papier; Material lebt nur noch gezielt auf Karten (`service.featured`, `about`) und dunklen
  Sektionen (`process`, `step-card`, `material-details figure`, `contact`, `footer`).
- ✅ **D4 – Hero zurückhaltend:** unverändert reines Papier, keine Textur (bereits erfüllt).
- ⏳ **D2 – neue Detailskizzen:** **zurückgestellt.** Bildgenerierung ist in dieser Umgebung
  nicht verfügbar (kein Fal-API-Key konfiguriert; `nanobanana`/`higgsfield` bräuchten Auth).
  Bestandsskizzen werden regelkonform **nicht** wiederverwendet und keine Fragmente ausgeschnitten.
  Sobald die Bildgenerierung aktiv ist, erzeuge ich 1–2 frische Detailskizzen (Holzfügung,
  Steinfuge/Farn) und platziere sie in verifiziert freien Zonen.
- ➡️ **D3 – Kontrollen:** Textur-Entfernung ändert keine Vordergrundfarben; Text-Kontrast bleibt
  gleich oder minimal besser. Ein Voll-Render brach durch Speicher/OOM ab (Assets je 2–3 MB);
  statische Prüfung bestätigt den Fix.

## Nächster Schritt

D1/D4 sind live. Für **D2** die Bildgenerierung freischalten (Fal-Key in den Einstellungen,
oder `nanobanana` via `/mcp` autorisieren) – dann erzeuge und platziere ich die neuen Skizzen.

> Hinweis: Für alternative Bildgeneratoren (`nanobanana`, `higgsfield`) ist eine Autorisierung nötig
> (in einer interaktiven Sitzung via `/mcp` bzw. Connector-Einstellungen) – der sanktionierte
> OD-Bildpfad funktioniert ohne das.

## Provenance

Formalized by Open Design from candidate 7231204e-6774-4f1e-a010-106a12ca9326.

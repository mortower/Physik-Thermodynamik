# 📚 Implementierungsleitfaden - Zustandsänderungen mit Experimentaufbauten

## 🎯 Überblick

Diese Verbesserung transformiert die Zustandsänderungs-Seiten von einfachen Diagrammen zu vollständig interaktiven Lernumgebungen mit:

1. **Authentischen experimentellen Aufbauten** (SVG-basiert)
2. **Echtzeitanimationen** (Kolben, Manometer, Thermometer)
3. **Live-Datenvisualisierung** (Diagramme mit aktuellen Messpunkten)
4. **Historischem Kontext** (Einführung mit Wissenschaftler-Hintergrund)

---

## 🔧 Technische Implementierung

### 1. Vorschaubilder-Verbesserungen

**Datei:** `index.html` (Artwork-Objekt)

**Änderung:** Y-Achsen zentriert (anstatt oben/unten verschoben)

```javascript
// VORHER (Problematisch)
boyle: `<svg viewBox="0 0 360 210">
  <path d="M60 165V31" ... />  // Von 165 bis 31 = oben
</svg>`

// NACHHER (Korrekt)
boyle: `<svg viewBox="0 0 360 210">
  <path d="M60 100V30" ... />  // Von 100 bis 30 = zentriert
</svg>`
```

**Auswirkung:** Alle Vorschaubilder haben jetzt konsistente, symmetrische Achsenausrichtungen.

---

### 2. Experimentelle Aufbauten - SVG-Visualisierungen

**Funktion:** `experimentMarkup(page)` (ab Zeile ~615)

#### Boyle-Mariotte Experiment (Zylinder-Aufbau)

```html
<svg viewBox="0 0 320 280">
  <!-- Zylinder: fester Behälter -->
  <rect x="40" y="80" width="160" height="120" ... />
  
  <!-- Kolben: animiertes Element -->
  <rect id="piston" x="200" y="80" ... />
  
  <!-- Skaleneinteilung (links) -->
  <line x1="30" y1="80" ... /><text>V₀</text>
  <line x1="30" y1="110" ... /><text>0.75V₀</text>
  ...
  
  <!-- U-Rohr Manometer (rechts) -->
  <rect x="260" y="100" width="40" height="80" ... />
  <line x1="270" y1="100" x2="270" y2="130" stroke="#6b9fb5" ... />
  <line x1="290" y1="100" x2="290" y2="160" stroke="#6b9fb5" ... />
</svg>
```

**Authentizität:** Historisch genaue Nachbildung mit:
- U-Rohr Manometer (Originalmethode von Boyle)
- Skaleneinteilung für Volumen
- Beweglicher Kolben für Kompression

#### Amontons/Charles Experiment (Starrer Behälter)

```html
<svg viewBox="0 0 320 280">
  <!-- Starrer Behälter (Volumen konstant) -->
  <rect x="50" y="60" width="140" height="140" ... />
  
  <!-- Thermometer (rechts) -->
  <rect x="210" y="80" width="30" height="120" ... />
  <circle cx="225" cy="210" r="12" fill="#ff6b6b" ... />
  <line ... /><text>500 K</text>
  <line ... /><text>400 K</text>
  <line ... /><text>300 K</text>
  <line ... /><text>200 K</text>
  
  <!-- Manometer (unten) -->
  <circle cx="120" cy="220" r="30" ... />
  <line id="pressure-needle" ... />
</svg>
```

---

### 3. Interaktive Animationen

**Funktion:** `initExperiment(page)` (ab Zeile ~1120)

#### Kolben-Animation (Boyle)

```javascript
if (piston) {
  const volumeRange = 20 - 5;  // Volumen von 5-20 Litern
  const volumePercent = (value - 5) / volumeRange;  // 0 bis 1
  const minX = 200;    // Kolben bei V_max
  const maxX = 60;     // Kolben bei V_min
  const newX = maxX + (minX - maxX) * volumePercent;
  piston.setAttribute("x", newX);  // Kolben bewegt sich
}
```

**Ergebnis:** 
- V = 5 l  → Kolben bei x=60 (komprimiert)
- V = 10 l → Kolben bei x=130 (mittig)
- V = 20 l → Kolben bei x=200 (expandiert)

#### Manometer-Nadel Animation (Druck-basiert)

```javascript
if (pressureNeedle && (isBoyle || isPressure)) {
  // Druck normalisieren (0 bis 1)
  const pressurePercent = (y - (isPressure ? 70 : 0)) / (isPressure ? 110 : 220);
  
  // Nadel dreht sich von -90° bis +90°
  const angle = -90 + (pressurePercent * 180);
  const radian = angle * Math.PI / 180;
  
  // Kartesische Koordinaten für Nadel-Ende
  const length = 15;
  const x2 = 120 + length * Math.cos(radian);
  const y2 = 220 + length * Math.sin(radian);
  
  pressureNeedle.setAttribute("x2", x2);
  pressureNeedle.setAttribute("y2", y2);
}
```

**Ergebnis:**
- p = 0 kPa   → Nadel zeigt nach links (-90°)
- p = 100 kPa → Nadel zeigt nach oben (0°)
- p = 220 kPa → Nadel zeigt nach rechts (+90°)

---

### 4. Live-Diagramm mit Messpunkt

**Diagramm-Rendering:** Dynamische SVG-Generierung in `initExperiment()`

```javascript
// Kurve für alle möglichen Zustände
const points = Array.from({ length: 61 }, (_, i) => {
  const x = xMin + (xMax - xMin) * i / 60;
  const yValue = isBoyle ? 1000 / x : isPressure ? x / 3 : x / 30;
  return `${i ? "L" : "M"}${px(x).toFixed(1)} ${py(yValue).toFixed(1)}`;
}).join(" ");

// Messpunkt (roter Kreis) am aktuellen Zustand
chart.innerHTML = `
  ...
  <path class="curve" d="${points}"/>
  <circle class="marker" cx="${px(value)}" cy="${py(y)}" r="8"/>
  ...`;
```

**Interaktiv:**
- Beim Verschieben des Reglers
- Wird `update()` aufgerufen
- Neue `px` und `py` Werte berechnet
- Messpunkt bewegt sich auf der Kurve
- Digitale Anzeigen aktualisieren sich

---

### 5. Struktur der Detail-Seite

**Reihenfolge der Inhalte:**

1. **Back-Button und Intro** (Titel, Lead, Tag)
2. **Experimenteller Aufbau** (SVG-Visualisierung)
3. **Interaktiver Regler** (Volumen/Temperatur)
4. **Live-Diagramm** (mit Messpunkt)
5. **Digitale Anzeigen** (aktuelle Werte)
6. **Info-Cards (rechts):**
   - Historischer Kontext
   - Aufbau und Durchführung
   - Gasgesetz mit Formel

**HTML-Struktur:**

```html
<section class="detail-layout">
  <div class="panel">
    <!-- Experimenteller Aufbau -->
    <h2>Experimenteller Aufbau</h2>
    ${cylinderSvg}
    
    <!-- Regler -->
    <div class="lab-controls">...</div>
    
    <!-- Diagramm -->
    <h2>Interaktives Diagramm</h2>
    <svg id="experiment-chart">...</svg>
    
    <!-- Anzeigen -->
    <div class="readouts">...</div>
  </div>
  
  <aside>
    <!-- Info Cards -->
    <div class="info-card">Historischer Kontext...</div>
    <div class="info-card">Aufbau und Durchführung...</div>
    <div class="info-card">Das Gasgesetz...</div>
  </aside>
</section>
```

---

## 🎨 CSS-Updates

### Neue Klassen

```css
/* Für Sortierübungen: Mittlere Spalte */
.center-column {
  border: 2px solid var(--muted);
  border-radius: 8px;
  padding: 15px;
  min-height: 300px;
  background: var(--surface);
}

/* Drag-over Effekt */
.center-column.drag-over {
  background: rgba(162, 162, 162, 0.1);
  border-color: var(--muted);
}
```

### Dark-Mode Unterstützung

Alle neuen Elemente nutzen CSS-Variablen:
- `--paper` (Hintergrund)
- `--surface` (Oberflächen)
- `--ink` (Text)
- `--green` (Akzentfarben)

---

## 📊 Datenfluss

```
Benutzer bewegt Regler
    ↓
Input-Event auf Range-Element
    ↓
update() Funktion aufgerufen
    ↓
Neue Werte berechnet:
  - Kolben-Position
  - Manometer-Winkel
  - Diagramm-Daten
  - Digitale Anzeigen
    ↓
SVG-Attribute aktualisiert
    ↓
DOM re-rendert (smooth animation)
```

---

## 🧪 Testing-Checkliste

- [ ] Y-Achsen auf Vorschaubildern zentriert
- [ ] Kolben bewegt sich beim Volumen-Regler
- [ ] Manometer-Nadel dreht sich bei Druckänderung
- [ ] Diagramm-Messpunkt folgt Regler in Echtzeit
- [ ] Digitale Anzeigen aktualisieren sich
- [ ] Dark-Mode: Alle Elemente sichtbar
- [ ] Mobile: Aufbauten skalieren richtig
- [ ] Keine Konsolenfehler

---

## 🔄 Erweiterungsmöglichkeiten

### Zukünftige Verbesserungen

1. **Adiabatische Prozesse:**
   - Zusätzliches Experiment (n-Wert veränderbar)
   - Wärmeisolation im Aufbau zeigen

2. **Reale Gas-Effekte:**
   - Toggle zwischen idealem und realem Gas
   - Van-der-Waals-Gleichung zeigen

3. **Mehrfach-Experimente:**
   - Vergleich mehrerer Zustände gleichzeitig
   - Overlay von Kurven

4. **Datenexport:**
   - CSV-Download der Messwerte
   - Screenshot der Diagramme

5. **Messpraktikum-Modus:**
   - Schüler tragen Werte manuell ein
   - Automatische Berechnung und Validierung

---

## 📚 Referenzen

**Physikalische Gesetze:**
- Boyle-Mariotte: p · V = konstant (bei T = const)
- Gay-Lussac (Amontons): p / T = konstant (bei V = const)
- Charles: V / T = konstant (bei p = const)

**Allgemeine Gasgleichung:**
- p · V / T = k (für feste Gasmenge)
- pV = nRT (molare Form)

**Historische Quellen:**
- Robert Boyle (1662): "New Experiments"
- Guillaume Amontons (1700): "Remarques"
- Jacques Charles (1787): Unpublished; Gay-Lussac (1802)

---

## 🎓 Lernziele

Die Schüler sollen:
1. **Verstehen**, wie frühe Wissenschaftler Gase experimenti erten
2. **Visualisieren**, wie Zustände sich in Echtzeit ändern
3. **Erkennen**, die mathematischen Muster (Proportionalitäten)
4. **Anwenden**, die Gasgesetze auf neue Situationen
5. **Kritisieren**, die Idealgas-Annahmen


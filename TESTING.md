# 🧪 Test-Anleitung - Zustandsänderungen mit Experimentaufbauten

## 📋 Überblick

Diese Anleitung beschreibt, wie die neuen Features getestet werden können.

---

## 🌐 Server starten

```bash
cd /workspaces/Physik-Thermodynamik
python3 -m http.server 8000
```

Dann im Browser öffnen: **http://localhost:8000**

---

## ✅ Test-Checkliste

### 1. **Startseite (Homepage)**

- [ ] Klicke auf "Das ideale Gas"
- [ ] Klicke auf "Isotherme Zustandsänderung" (Boyle)
- [ ] Klicke auf "Isochore Zustandsänderung" (Amontons)
- [ ] Klicke auf "Isobare Zustandsänderung" (Charles)

**Erwartet:** Alle Karten sichtbar, Vorschaubilder mit zentrierten Y-Achsen

---

### 2. **Boyle-Mariotte Experiment (Isotherme)**

**URL:** `#boyle`

#### Visuelle Überprüfung
- [ ] Zylinder mit rotem Kolben sichtbar
- [ ] Skaleneinteilung links: V₀, 0.75V₀, 0.5V₀, 0.25V₀, 0
- [ ] U-Rohr Manometer rechts vom Zylinder
- [ ] Regler für "Volumen einstellen" vorhanden
- [ ] Diagramm mit Kurve darunter sichtbar

#### Interaktive Funktionalität
- [ ] **Regler bewegen:** Kolben bewegt sich mit dem Regler
  - Beim Schieben nach rechts: Kolben komprimiert (x kleiner)
  - Beim Schieben nach links: Kolben expandiert (x größer)
- [ ] **Diagramm:** Roter Messpunkt folgt auf der Kurve
- [ ] **Digitale Anzeigen:** 
  - Volumen ändert sich (z.B. 10 l → 15 l)
  - Druck ändert sich umgekehrt (p · V = 1000 kPa·l)
- [ ] **Info-Cards (rechts):**
  - Historischer Kontext mit Robert Boyle
  - Aufbau und Durchführung
  - Boyle-Mariotte Gesetz

---

### 3. **Amontons Experiment (Isochor - Druck/Temperatur)**

**URL:** `#amontons`

#### Visuelle Überprüfung
- [ ] Starrer Behälter mit Thermometer (rechts) sichtbar
- [ ] Thermometer-Skala: 500K, 400K, 300K, 200K
- [ ] Thermometerkugel unten (rot)
- [ ] Manometer (Druckmesser) mit Nadel sichtbar
- [ ] Regler für "Temperatur einstellen" vorhanden

#### Interaktive Funktionalität
- [ ] **Regler bewegen:** 
  - Thermometer-Säule wird länger/kürzer
  - Manometer-Nadel dreht sich
- [ ] **Diagramm:** Messpunkt folgt auf gerader Linie (p/T = konstant)
- [ ] **Digitale Anzeigen:**
  - Temperatur ändert sich (z.B. 300 K → 400 K)
  - Druck ändert sich proportional (p / T = 100/300)
- [ ] **Info-Cards:** Amontons, Aufbau, Gasgesetz

---

### 4. **Charles/Gay-Lussac Experiment (Isobar - Volumen/Temperatur)**

**URL:** `#charles`

#### Visuelle Überprüfung
- [ ] Starrer Behälter mit Thermometer sichtbar
- [ ] Manometer zeigt konstanten Druck
- [ ] Regler für "Temperatur einstellen" vorhanden
- [ ] Diagramm mit Kurve darunter

#### Interaktive Funktionalität
- [ ] **Regler bewegen:** 
  - Thermometer-Säule wird länger/kürzer
  - Messpunkt folgt auf gerader Linie (V/T = konstant)
- [ ] **Digitale Anzeigen:**
  - Temperatur ändert sich
  - Volumen ändert sich proportional (V = 10 · T/300)
  - Druck bleibt konstant (100 kPa)

---

### 5. **Responsive Design & Dark-Mode**

#### Mobile (< 768px)
- [ ] Layout passt auf Smartphone-Bildschirm
- [ ] Experimenteller Aufbau skaliert richtig
- [ ] Regler funktioniert mit Touch
- [ ] Diagramm bleibt lesbar

#### Dark-Mode (Browser-Einstellung: prefers-color-scheme)
- [ ] Dark-Theme aktiviert (macOS: System > Einstellungen > Design)
- [ ] Alle Text-Elemente lesbar
- [ ] Diagramme unterscheidbar
- [ ] Farbkontrast ausreichend

---

### 6. **Browser-Kompatibilität**

Teste in verschiedenen Browsern:
- [ ] Google Chrome (neueste Version)
- [ ] Mozilla Firefox (neueste Version)
- [ ] Safari (auf macOS/iOS)
- [ ] Microsoft Edge (neueste Version)

**Erwartet:** Keine visuellen oder funktionalen Unterschiede

---

### 7. **Konsolenfehler überprüfen**

Öffne die Browser-Developer-Console:
- Chrome/Edge: `F12` → Console-Tab
- Firefox: `F12` → Console-Tab
- Safari: `Cmd+Option+I` → Console-Tab

- [ ] Keine roten Fehler-Meldungen
- [ ] Keine JavaScript-Exceptions
- [ ] Keine Warnungen zu fehlenden Ressourcen

---

## 🔧 Debug-Tipps

### Animation ruckelt oder funktioniert nicht

1. **JavaScript-Fehler überprüfen** (Browser Console)
2. **CSS überprüfen:** `initExperiment()` sollte DOM-Elemente mit ID `piston` und `pressure-needle` finden
3. **Cache leeren:** Ctrl+Shift+Delete (Chrome)

### Regler funktioniert nicht

1. **Element vorhanden?** Überprüfe `#experiment-range` im Inspector
2. **Event-Listener:** Überprüfe, ob `addEventListener("input", update)` auf Zeile ~1131 registriert ist
3. **Wert-Bereich:** Min/Max korrekt für isBoyle/isPressure?

### Diagramm zeigt keine Kurve

1. **SVG vorhanden?** `#experiment-chart` sollte SVG-Element sein
2. **Mathematik-Funktion:** Überprüfe `isBoyle ? 1000 / x : ...`
3. **Skalierung:** `px()` und `py()` Funktionen müssen Werte in Canvas-Bereich mappen

---

## 📊 Expected Behavior (Detailliert)

### Boyle-Experiment: p · V = 1000 kPa·l

| V (l) | Erw. p (kPa) | Kolben x | Manometer ° |
|-------|------------|----------|------------|
| 5     | 200        | 60       | +90°       |
| 10    | 100        | 130      | 0°         |
| 15    | 66.7       | 170      | -60°       |
| 20    | 50         | 200      | -90°       |

### Amontons-Experiment: p / T = const ≈ 0.333 kPa/K

| T (K) | Erw. p (kPa) | Thermo mm | Manometer ° |
|-------|------------|----------|------------|
| 250   | 83         | 20       | -60°       |
| 300   | 100        | 60       | 0°         |
| 400   | 133        | 140      | +45°       |
| 500   | 167        | 220      | +80°       |

### Charles-Experiment: V / T = const ≈ 0.0333 l/K

| T (K) | Erw. V (l) | Messpunkt Y |
|-------|------------|------------|
| 250   | 8.3        | unten      |
| 300   | 10         | mittig     |
| 400   | 13.3       | oben       |
| 500   | 16.7       | ganz oben  |

---

## 🎯 Akzeptanzkriterien

**Die Implementierung ist erfolgreich, wenn:**

✅ Alle Y-Achsen auf Vorschaubildern zentriert sind
✅ Experimentelle Aufbauten korrekt visualisiert werden
✅ Kolben bewegt sich proportional zum Volumen
✅ Manometer-Nadel dreht sich proportional zum Druck
✅ Thermometer reagiert auf Temperatur-Änderungen
✅ Diagramme zeigen korrekte Kurven
✅ Messpunkte folgen der Kurve in Echtzeit
✅ Keine Konsolenfehler
✅ Dark-Mode funktioniert
✅ Responsive Design funktioniert
✅ Alle Browser unterstützen die Features

---

## 📸 Screenshots für Dokumentation

Empfohlene Screenshots:

1. Boyle-Experiment mit komprimiertem Kolben (V = 5 l)
2. Boyle-Experiment mit expandiertem Kolben (V = 20 l)
3. Amontons-Experiment mit hochem Druck (T = 500 K)
4. Charles-Experiment mit Diagramm-Messpunkt
5. Dark-Mode Ansicht
6. Mobile-Ansicht (Smartphone)

---

## 🐛 Bekannte Probleme & Workarounds

**Problem:** Kolben bewegt sich ruckelig
**Workaround:** Browser-Cache leeren, Seite neu laden

**Problem:** Manometer-Nadel nicht sichtbar
**Workaround:** Überprüfe, dass `id="pressure-needle"` im SVG vorhanden ist

**Problem:** Diagramm-Messpunkt verschwindet
**Workaround:** Überprüfe, dass `id="experiment-chart"` aktualisiert wird

---

## ✨ Zusätzliche Tests (Optional)

### Performance
- [ ] Keine lag beim Regler-Bewegen
- [ ] Smooth 60fps Animation
- [ ] Kein Speicher-Leak nach längerer Nutzung

### Accessibility
- [ ] Regler hat `aria-label`
- [ ] SVG hat `aria-label`
- [ ] Keyboard-Navigation möglich (Tab, Pfeiltasten)

### Edge Cases
- [ ] Regler an Minimum (z.B. 5 l): Funktioniert korrekt
- [ ] Regler an Maximum (z.B. 20 l): Funktioniert korrekt
- [ ] Extreme Werte (z.B. 500 K): Keine Fehler

---

**Vielen Dank für das Testen! 🙏**

Wenn Probleme auftreten, bitte folgende Informationen sammeln:
1. Browser und Version
2. Betriebssystem
3. Screenshots der Fehler
4. Browser Console Errors (Ctrl+Shift+K)
5. Schritt-für-Schritt Reproduzierung


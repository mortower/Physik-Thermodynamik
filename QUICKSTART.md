# 🚀 Quick Start - Zustandsänderungen testen

## 1️⃣ Website starten (lokal)

```bash
cd /workspaces/Physik-Thermodynamik
python3 -m http.server 8000
# Oder: npx http-server -p 8000
```

Dann öffnen: **http://localhost:8000**

---

## 2️⃣ Die drei Experimente erkunden

### **Isotherme Zustandsänderung (Boyle)**
- 🔗 Link: "Isotherme Zustandsänderung"
- 🔧 Regler: Volumen (5-20 L)
- 📊 Effekt: Druck erhöht sich, wenn Volumen sinkt
- 📈 Formel: **p · V = const**

**Was du sehen wirst:**
1. Zylinder mit rotem Kolben
2. Kolben bewegt sich mit Regler
3. U-Rohr Manometer zeigt Druck
4. Rote Markierung im p-V Diagramm folgt der Kurve

---

### **Isochore Zustandsänderung (Amontons)**
- 🔗 Link: "Isochore Zustandsänderung"
- 🔧 Regler: Temperatur (250-500 K)
- 📊 Effekt: Druck erhöht sich mit Temperatur
- 📈 Formel: **p / T = const**

**Was du sehen wirst:**
1. Starrer Behälter (Volumen konstant)
2. Thermometer mit roter Flüssigkeit (animiert)
3. Manometer-Nadel dreht sich
4. Rote Markierung im p-T Diagramm

---

### **Isobare Zustandsänderung (Charles)**
- 🔗 Link: "Isobare Zustandsänderung"
- 🔧 Regler: Temperatur (250-500 K)
- 📊 Effekt: Volumen erhöht sich mit Temperatur
- 📈 Formel: **V / T = const**

**Was du sehen wirst:**
1. Starrer Behälter mit Kolben
2. Kolben bewegt sich nach oben/unten
3. Thermometer ändert sich
4. Rote Markierung im V-T Diagramm

---

## 3️⃣ Interaktive Kontrollen

### 🎚️ Der Regler
```
← Weniger                  Mehr →
[━━━━━━●━━━━━━]
```
- Langsam bewegen für präzise Messungen
- Schnell bewegen für Effektdemonstration

### 📊 Das Diagramm
- **Schwarze Kurve:** Theoretisch errechnet
- **Roter Punkt:** Deine aktuelle Messung
- **Gitter:** Für leichtere Ablesung
- **Achsen:** Mit Einheiten gekennzeichnet

### 🔢 Die Anzeigen
```
p = 1.00 bar    ← Druck (bar)
V = 10.0 L      ← Volumen (Liter)
T = 300 K       ← Temperatur (Kelvin)
```

---

## 4️⃣ Experimenteller Lernpfad

### Für Schüler (10-20 Minuten pro Experiment)

```
📚 LESEN
   ↓
   Historischer Kontext
   (Wer? Wann? Warum?)
   ↓
👁️ BEOBACHTEN
   ↓
   Experimenteller Aufbau
   (Was ist das? Wie funktioniert es?)
   ↓
🎮 SPIELEN
   ↓
   Regler bewegen & Effekte sehen
   (Was ändert sich? Warum?)
   ↓
📈 VERSTEHEN
   ↓
   Diagramme & Formeln
   (Welche mathematische Beziehung?)
```

### Konkrete Fragen zum Erkunden

**Boyle (Isotherme):**
- "Wenn ich das Volumen auf die Hälfte reduziere, verdoppelt sich der Druck?"
- "Passt das zu p · V = const?"

**Amontons (Isochore):**
- "Wenn ich die Temperatur verdoppele, verdoppelt sich der Druck?"
- "Warum ist das Volumen hier immer gleich?"

**Charles (Isobare):**
- "Wenn ich die Temperatur verdoppele, verdoppelt sich das Volumen?"
- "Warum bleibt der Druck gleich, obwohl sich alles ändert?"

---

## 5️⃣ Häufig gestellte Fragen

### ❓ "Der Kolben bewegt sich nicht!"
- Browser-Console öffnen (F12)
- Prüfe auf Fehler (rote Einträge)
- Regler in eine andere Position ziehen
- Seite neuladen (Ctrl+R oder Cmd+R)

### ❓ "Die Zahlen stimmen nicht!"
- Das Experiment zeigt *ideale* Gase
- Reale Gase verhalten sich etwas anders
- Bei sehr hohen Drücken gibt es Abweichungen

### ❓ "Kann ich die Daten exportieren?"
- Aktuell: Screenshot mit Print-Screen
- Zukünftig: CSV-Export geplant

### ❓ "Warum unterscheidet sich die Kurve vom Lehrplan?"
- Alle Kurven sind mathematisch korrekt
- Format: p-V, p-T, V-T nach Lehrplan
- Rückfragen an: [Instructor Email]

---

## 6️⃣ Didaktische Tipps für Lehrer

### Einstiegsphase (5-10 Min)
```
1. Website auf Beamer zeigen
2. "Schaut euch den Kolben an - was passiert, wenn ich den Regler bewege?"
3. Regler langsam bewegen, Schüler beobachten lassen
4. "Wer sieht einen Zusammenhang zwischen Druck und Volumen?"
```

### Erarbeitungsphase (20-30 Min)
```
1. Schüler arbeiten in Gruppen oder einzeln
2. "Versucht, die Formel zu 'erraten', indem ihr den Regler bewegt"
3. Regelmäßig: "Was ist euch aufgefallen?"
4. Dann: Formel zeigen und vergleichen
```

### Vertiefungsphase (10-15 Min)
```
1. Schüler machen Messungen (z.B. 5-10 Messpunkte)
2. Trägt die in ein echtes p-V Diagramm ein
3. Vergleicht mit dem Simulationsdiagramm
4. "Wo unterscheiden sich die Messungen?"
```

### Abschlussphase (5 Min)
```
1. Quiz: "Bei welchem Experiment..."
2. Kurzfilm über reale Gaseffekte
3. Hausaufgabe: Weitere Messpunkte sammeln
```

---

## 7️⃣ Browser-Support

| Browser | Desktop | Mobile | Dark Mode |
|---------|---------|--------|-----------|
| Chrome  | ✅      | ✅     | ✅        |
| Firefox | ✅      | ✅     | ✅        |
| Safari  | ✅      | ✅     | ✅        |
| Edge    | ✅      | ✅     | ✅        |

---

## 8️⃣ Weitere Ressourcen

📖 **Dokumentation im Repo:**
- [FEATURES.md](FEATURES.md) - Alle neuen Features
- [IMPLEMENTATION_GUIDE.md](IMPLEMENTATION_GUIDE.md) - Technisches Handbuch
- [TESTING.md](TESTING.md) - Test-Checkliste
- [CHANGES_SUMMARY.md](CHANGES_SUMMARY.md) - Was hat sich geändert?

🔧 **Code anpassen:**
1. `index.html` öffnen
2. Die Experiment-Daten sind in `const experiments = { ... }`
3. Zahlen (p, V, T, Konstanten) können angepasst werden
4. SVG-Grafiken können in `experimentMarkup()` bearbeitet werden

📧 **Support:**
- Bugs: GitHub Issues
- Fragen: Discussion Forum
- Features: GitHub Discussions

---

## 🎓 Lernziele checklist

Nach dem Experiment sollten Schüler verstehen:

- [ ] **Historisch:** Wer (Boyle/Amontons/Charles) und wann (1662/1702/1787)?
- [ ] **Experimentell:** Welcher Parameter ist konstant? (T/V/p)
- [ ] **Visuell:** Wie sieht die Kurve aus? (Hyperbel/Linear/Linear)
- [ ] **Mathematisch:** Welche Formel passt? (p·V / p/T / V/T)
- [ ] **Praktisch:** Wie würde ich das im Labor machen?
- [ ] **Kritisch:** Warum ist "ideales Gas" eine Vereinfachung?

---

**Viel Erfolg beim Unterrichten! 🚀✨**

Bei Fragen oder Problemen: Öffne diese Markdown-Datei wieder oder schau ins [TESTING.md](TESTING.md).


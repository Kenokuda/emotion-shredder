# 🗑️ Emotion Shredder (Mülleimer für Emotionen)

[🇯🇵 日本語で読む (Japanese)](README.md)

Eine einfache Webanwendung zum Aufschreiben, Zerknüllen und Wegwerfen von Alltagsstress, unangenehmen Erlebnissen und negativen Emotionen. Alles, was Sie aufschreiben, wird nirgendwo gespeichert. Sobald Sie auf den Button klicken, wird es mit einer erfrischenden Animation vollständig aus dem Speicher des Browsers gelöscht.

🌍 **[Live Demo ausprobieren](https://Kenokuda.github.io/emotion-shredder/)**

## ✨ Funktionen (Features)

- **Intuitive Benutzeroberfläche**: Ein Eingabefeld, das wie ein weißes Blatt Papier aussieht, und ein auffälliger roter Button, der sofort verdeutlicht, dass man etwas "wegwirft".
- **Erfrischende Animationen**: Sobald der Button gedrückt wird, wird der geschriebene Text auf dem Bildschirm zusammengeknüllt und auf einer zufälligen Flugbahn nach unten weggeworfen.
- **Prozedurales Audio (Web Audio API)**:
  - Das befriedigende Rascheln von zusammengeknülltem Papier.
  - Ein sanftes, befreiendes Glockenspiel (Chime), nachdem das Papier weggeworfen wurde.
  - Alles wird in Echtzeit über die Standardfunktionen des Browsers synthetisiert – es werden keine externen Audiodateien verwendet.
- **Absolute Privatsphäre**: Es findet keine Datenübertragung statt, und alle Variablen werden sofort geleert. Ihre Emotionen bleiben streng geheim.
- **Für Mobilgeräte optimiert**: Der Button ist groß und leicht auf dem Smartphone zu tippen. Alles läuft flüssig.

## 🚀 Lokale Entwicklung

Wenn Sie die Anwendung lokal ausführen oder anpassen möchten, führen Sie folgende Befehle aus:

```bash
# Repository klonen
git clone https://github.com/Kenokuda/emotion-shredder.git
cd emotion-shredder

# Abhängigkeiten installieren
npm install

# Entwicklungsserver starten
npm run dev
```

Öffnen Sie anschließend `http://localhost:5173/` in Ihrem Browser.

## 🛠️ Verwendete Technologien

- [Svelte](https://svelte.dev/) - Zustandsverwaltung und reaktive UI
- [Vite](https://vitejs.dev/) - Superschneller lokaler Server und Build-Tool
- **Pure CSS Animations** - Leichtgewichtige und hochwertige Animationen
- **Web Audio API** - Prozedurale Generierung von Soundeffekten
- **GitHub Actions & GitHub Pages** - Automatisches Deployment und Hosting

---

*Atmen Sie tief durch, werfen Sie die Negativität weg und fühlen Sie sich erfrischt.*

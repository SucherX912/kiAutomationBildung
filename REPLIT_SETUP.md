# EduFlow Automation – Replit Deployment

Die **einfachste** Methode, um Ihre Website in 2 Minuten online zu bringen!

## 🚀 Warum Replit?

- ✅ **Kein Git/GitHub nötig**
- ✅ **Drag & Drop** – Einfach Dateien hochladen
- ✅ **Sofort online** – In 2 Minuten live
- ✅ **Kostenlos** – Keine Kreditkarte erforderlich
- ✅ **Bearbeitung im Browser** – Keine Software-Installation

## 📋 Schritt-für-Schritt Anleitung

### Schritt 1: Replit-Konto erstellen

1. Gehen Sie zu https://replit.com
2. Klicken Sie auf "Sign up"
3. Registrieren Sie sich mit:
   - Google-Konto
   - GitHub-Konto
   - Oder E-Mail

**Kosten:** Kostenlos!

---

### Schritt 2: Neues Repl erstellen

1. Klicken Sie auf "+ Create Repl"
2. **Template:** Wählen Sie "HTML, CSS, JS"
3. **Title:** `EduFlow Automation`
4. Klicken Sie auf "Create Repl"

---

### Schritt 3: Dateien hochladen

#### Option A: Drag & Drop (Empfohlen)

1. Öffnen Sie den `eduflow-website` Ordner auf Ihrem Computer
2. Wählen Sie **alle Dateien** aus:
   - `index.html`
   - `styles.css`
   - `script.js`
   - `images/` Ordner
3. **Ziehen Sie sie** in das Replit-Fenster (linke Seitenleiste)
4. Fertig!

#### Option B: Manuell hochladen

1. Klicken Sie auf das **Ordner-Symbol** (Files)
2. Klicken Sie auf die **drei Punkte** (⋮)
3. Wählen Sie "Upload file" oder "Upload folder"
4. Laden Sie alle Dateien hoch

---

### Schritt 4: Website starten

1. Klicken Sie auf den **grünen "Run" Button** oben
2. Ihre Website öffnet sich im **Webview** (rechts)
3. **Fertig!** Ihre Website ist live! 🎉

---

### Schritt 5: Öffentliche URL erhalten

1. Klicken Sie auf das **"Open in new tab"** Symbol (↗) im Webview
2. Kopieren Sie die URL:
   - Format: `https://eduflow-automation.USERNAME.repl.co`
3. **Diese URL können Sie teilen!**

---

## 🎨 Website bearbeiten

### Texte ändern

1. Klicken Sie auf `index.html` in der Dateiliste
2. Bearbeiten Sie den Text direkt im Browser
3. Klicken Sie auf "Run" um die Änderungen zu sehen

### Farben ändern

1. Klicken Sie auf `styles.css`
2. Suchen Sie nach `:root {`
3. Ändern Sie die Farben:
   ```css
   --primary-color: #0891b2;
   --secondary-color: #10b981;
   ```
4. Klicken Sie auf "Run"

### Bilder ersetzen

1. Löschen Sie das alte Bild im `images/` Ordner
2. Laden Sie Ihr neues Bild hoch
3. Benennen Sie es gleich wie das alte Bild

---

## 🌐 Custom Domain (Optional)

Replit unterstützt **keine kostenlosen Custom Domains** mehr. Alternativen:

### Option 1: Replit Core (Kostenpflichtig)
- **Kosten:** $7/Monat
- **Vorteil:** Custom Domain + mehr Ressourcen

### Option 2: Zu GitHub Pages wechseln
- **Kostenlos** + Custom Domain
- Siehe `DEPLOYMENT.md`

---

## ⚙️ Replit-Konfiguration (.replit Datei)

Replit erstellt automatisch eine `.replit` Datei. Falls nicht, erstellen Sie sie:

```toml
run = "python3 -m http.server 8000"

[nix]
channel = "stable-22_11"

[deployment]
run = ["sh", "-c", "python3 -m http.server 8000"]
```

---

## 🔧 Troubleshooting

### Problem: Website lädt nicht

**Lösung:**
1. Überprüfen Sie, ob `index.html` im Root-Verzeichnis liegt
2. Klicken Sie auf "Stop" und dann "Run"
3. Löschen Sie Browser-Cache

### Problem: Bilder werden nicht angezeigt

**Lösung:**
1. Überprüfen Sie, ob der `images/` Ordner hochgeladen wurde
2. Überprüfen Sie Groß-/Kleinschreibung der Dateinamen
3. Klicken Sie auf "Run"

### Problem: CSS wird nicht geladen

**Lösung:**
1. Überprüfen Sie, ob `styles.css` im Root liegt
2. Löschen Sie Browser-Cache
3. Klicken Sie auf "Run"

---

## 📱 Mobile Vorschau

1. Klicken Sie auf das **"Open in new tab"** Symbol
2. Öffnen Sie die URL auf Ihrem Smartphone
3. Testen Sie die mobile Ansicht

---

## 💾 Backup erstellen

### Option 1: Download als ZIP

1. Klicken Sie auf die **drei Punkte** (⋮) neben "Files"
2. Wählen Sie "Download as zip"
3. Speichern Sie die ZIP-Datei

### Option 2: Mit GitHub verbinden

1. Klicken Sie auf "Version control" (Git-Symbol)
2. Klicken Sie auf "Connect to GitHub"
3. Folgen Sie den Anweisungen

---

## 🎯 Vor- und Nachteile

### ✅ Vorteile
- Sehr einfach
- Kein Git/GitHub nötig
- Sofort online
- Bearbeitung im Browser

### ❌ Nachteile
- Keine kostenlose Custom Domain
- Repl "schläft" nach Inaktivität (kostenloser Plan)
- URL ist lang: `https://eduflow-automation.USERNAME.repl.co`

---

## 🚀 Empfehlung

**Für den Start:** Replit ist perfekt!  
**Langfristig:** Wechseln Sie zu GitHub Pages oder Netlify für:
- Custom Domain
- Bessere Performance
- Professionellere URL

---

## 📞 Support

Bei Problemen:
- **E-Mail:** carsten.smartflow@gmail.com
- **Replit Docs:** https://docs.replit.com

---

## 🎉 Fertig!

Ihre EduFlow Automation Website ist jetzt auf Replit live! 🚀

**Nächste Schritte:**
1. ✅ Website testen
2. ✅ URL teilen
3. ✅ Feedback sammeln
4. ✅ Bei Bedarf zu GitHub Pages wechseln

Viel Erfolg! 🎓


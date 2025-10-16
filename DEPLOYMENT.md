# EduFlow Automation – Deployment-Anleitung

Diese Anleitung zeigt Ihnen, wie Sie Ihre EduFlow Automation Website online bringen.

## 🎯 Übersicht der Deployment-Optionen

| Option | Kosten | Schwierigkeit | Custom Domain | Empfehlung |
|--------|--------|---------------|---------------|------------|
| **GitHub Pages** | Kostenlos | ⭐⭐ | ✅ | Beste Option für Anfänger |
| **Netlify** | Kostenlos | ⭐ | ✅ | Einfachste Option |
| **Vercel** | Kostenlos | ⭐ | ✅ | Sehr schnell |
| **Cloudflare Pages** | Kostenlos | ⭐⭐ | ✅ | Beste Performance |
| **Replit** | Kostenlos | ⭐ | ❌ | Schnellster Start |

---

## 1️⃣ GitHub Pages (Empfohlen)

### Vorteile
- ✅ Kostenlos
- ✅ Zuverlässig
- ✅ Custom Domain möglich
- ✅ HTTPS automatisch

### Schritt-für-Schritt

#### A. GitHub Repository erstellen

1. Gehen Sie zu https://github.com und melden Sie sich an
2. Klicken Sie auf "New Repository"
3. **Repository Name:** `eduflow-automation` (oder ein anderer Name)
4. **Visibility:** Public
5. Klicken Sie auf "Create repository"

#### B. Code hochladen

```bash
# Im Terminal/Command Prompt
cd /pfad/zu/eduflow-website

# Git initialisieren (falls noch nicht geschehen)
git init

# Alle Dateien hinzufügen
git add .

# Commit erstellen
git commit -m "Initial commit: EduFlow Automation Website"

# Branch zu main umbenennen
git branch -M main

# Remote hinzufügen (ersetzen Sie USERNAME mit Ihrem GitHub-Benutzernamen)
git remote add origin https://github.com/USERNAME/eduflow-automation.git

# Code hochladen
git push -u origin main
```

#### C. GitHub Pages aktivieren

1. Gehen Sie zu Ihrem Repository auf GitHub
2. Klicken Sie auf "Settings"
3. Scrollen Sie zu "Pages" (linke Seitenleiste)
4. Unter "Source" wählen Sie:
   - **Branch:** main
   - **Folder:** / (root)
5. Klicken Sie auf "Save"

**Ihre Website ist jetzt live unter:**  
`https://USERNAME.github.io/eduflow-automation/`

#### D. Custom Domain einrichten (optional)

1. Kaufen Sie eine Domain (z.B. bei Namecheap, GoDaddy, IONOS)
2. In GitHub Pages Settings:
   - Geben Sie Ihre Domain ein (z.B. `eduflow-automation.de`)
   - Klicken Sie auf "Save"
3. Bei Ihrem Domain-Anbieter:
   - Erstellen Sie einen **CNAME Record**:
     - **Name:** www
     - **Value:** USERNAME.github.io
   - Erstellen Sie **A Records**:
     - **Name:** @
     - **Value:** 
       - 185.199.108.153
       - 185.199.109.153
       - 185.199.110.153
       - 185.199.111.153

**Warten Sie 24-48 Stunden** für DNS-Propagation.

---

## 2️⃣ Netlify (Einfachste Option)

### Vorteile
- ✅ Drag & Drop Deployment
- ✅ Automatische HTTPS
- ✅ Kostenlose Custom Domain
- ✅ Continuous Deployment

### Schritt-für-Schritt

1. Gehen Sie zu https://www.netlify.com
2. Klicken Sie auf "Sign up" (kostenlos)
3. Wählen Sie "Deploy manually"
4. **Ziehen Sie den gesamten `eduflow-website` Ordner** in das Fenster
5. Fertig! Ihre Website ist live.

**URL:** `https://random-name.netlify.app`

### Custom Domain einrichten

1. In Netlify Dashboard → "Domain settings"
2. Klicken Sie auf "Add custom domain"
3. Geben Sie Ihre Domain ein
4. Folgen Sie den DNS-Anweisungen

---

## 3️⃣ Vercel

### Vorteile
- ✅ Sehr schnell
- ✅ Einfaches Deployment
- ✅ Automatische HTTPS

### Schritt-für-Schritt

1. Gehen Sie zu https://vercel.com
2. Klicken Sie auf "Sign up" (kostenlos)
3. Verbinden Sie Ihr GitHub-Konto
4. Klicken Sie auf "Import Project"
5. Wählen Sie Ihr GitHub Repository
6. Klicken Sie auf "Deploy"

**Fertig!** Ihre Website ist live unter `https://eduflow-automation.vercel.app`

---

## 4️⃣ Cloudflare Pages

### Vorteile
- ✅ Beste Performance
- ✅ Globales CDN
- ✅ Kostenlos

### Schritt-für-Schritt

1. Gehen Sie zu https://pages.cloudflare.com
2. Melden Sie sich an (kostenlos)
3. Klicken Sie auf "Create a project"
4. Verbinden Sie Ihr GitHub-Konto
5. Wählen Sie Ihr Repository
6. **Build Settings:**
   - **Build command:** (leer lassen)
   - **Build output directory:** `/`
7. Klicken Sie auf "Save and Deploy"

---

## 5️⃣ Replit (Schnellster Start)

### Vorteile
- ✅ Kein Git/GitHub nötig
- ✅ In 2 Minuten online
- ✅ Kostenlos

### Schritt-für-Schritt

Siehe `REPLIT_SETUP.md` für detaillierte Anleitung.

---

## 6️⃣ Eigener Server (Fortgeschritten)

### Voraussetzungen
- Webserver (Apache, Nginx)
- FTP/SFTP Zugang
- Domain

### Schritt-für-Schritt

1. Verbinden Sie sich via FTP zu Ihrem Server
2. Laden Sie alle Dateien in den `public_html` oder `www` Ordner hoch
3. Stellen Sie sicher, dass `index.html` im Root-Verzeichnis liegt
4. Fertig!

---

## 🔧 Nach dem Deployment

### 1. Website testen

Überprüfen Sie:
- ✅ Alle Seiten laden korrekt
- ✅ Bilder werden angezeigt
- ✅ Navigation funktioniert
- ✅ Kontaktformular öffnet E-Mail-Programm
- ✅ Mobile Ansicht funktioniert

### 2. SEO optimieren

- **Google Search Console** einrichten
- **Sitemap** erstellen (optional)
- **robots.txt** erstellen (optional)

### 3. Analytics einrichten (optional)

- Google Analytics
- Plausible Analytics (DSGVO-konform)
- Matomo (selbst gehostet)

### 4. Performance testen

- https://pagespeed.web.dev
- https://gtmetrix.com

---

## 🆘 Troubleshooting

### Problem: Bilder werden nicht angezeigt

**Lösung:** Überprüfen Sie, ob der `images/` Ordner korrekt hochgeladen wurde.

### Problem: CSS wird nicht geladen

**Lösung:** Überprüfen Sie, ob `styles.css` im gleichen Verzeichnis wie `index.html` liegt.

### Problem: GitHub Pages zeigt 404

**Lösung:** 
1. Überprüfen Sie, ob `index.html` im Root-Verzeichnis liegt
2. Warten Sie 5-10 Minuten nach dem ersten Deployment

### Problem: Custom Domain funktioniert nicht

**Lösung:**
1. Überprüfen Sie DNS-Einstellungen
2. Warten Sie 24-48 Stunden
3. Löschen Sie Browser-Cache

---

## 📞 Support

Bei Problemen:
- **E-Mail:** carsten.smartflow@gmail.com
- **GitHub Issues:** (falls Repository öffentlich)

---

## 🎉 Geschafft!

Ihre EduFlow Automation Website ist jetzt online! 🚀

**Nächste Schritte:**
1. ✅ Domain registrieren
2. ✅ Google My Business Profil erstellen
3. ✅ LinkedIn aktualisieren
4. ✅ Marketing starten

Viel Erfolg! 🎓


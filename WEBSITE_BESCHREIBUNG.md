# Kaffeehaus Riquet - Website Übersicht & Funktionsbeschreibung

## 🏰 Über die Website

Die Website des **Kaffeehaus Riquet** in Leipzig ist eine elegante Single-Page-Application, die die 280-jährige Geschichte und das moderne Angebot des historischen Kaffeehauses präsentiert. Die Website kombiniert interaktive Story-Telling-Elemente mit umfangreichen Funktionen für Besucher.

---

## 📍 Standort & Kontakt

**Kaffeehaus Riquet**
- **Adresse**: Schuhmachergäßchen 1, 04109 Leipzig
- **Öffnungszeiten**: Täglich 08:00 – 20:00 Uhr
- **Telefon**: +49 (341) 123-456
- **E-Mail**: info@riquethaus.de
- **Social Media**: Instagram & Facebook (@riquethaus)

---

## 🎨 Haupt-Funktionen & Sections

### 1️⃣ **Navigation & Menü**

#### Desktop Navigation
- **Sticky Navbar** oben auf der Seite mit:
  - Kaffeehaus-Logo (anklickbar → scrollt zu Home)
  - Navigation Links: Timeline, Podcast, Social Kanäle, Angebote
  - **"Reservieren"-Button** (prominent rot hervorgehoben)
- Scrollnarrenbindung für einfache Navigation

#### Mobile Navigation
- **Hamburger-Menü** für kleinere Geräte
- Ausklappbares Mobile-Menü mit allen Links
- Responsive Design (Tablet, Smartphone, Smartwatch)

---

### 2️⃣ **Hero Section / Header**

**Visuell beeindruckender Einstieg:**
- Großes Hintergrundbild (Kaffeehaus Fassade)
- **Headline**: "Kaffeehaus Riquet"
- **Logo** zentriert dargestellt
- **Tagline**: "Entdecken Sie 280 Jahre Geschichte"
- **Call-to-Action Button**: "Die Geschichte erkunden" → scrollt zur Timeline
- **Animated Scroll Indicator**: Zeigt Benutzern, dass mehr Inhalt verfügbar ist

---

### 3️⃣ **Timeline Section** 📅

**Interaktive Geschichtserzählung mit Scrollytelling:**

#### Features
- **7 historische Zeitpunkte**, beginnend mit 1745 bis heute
- **Interaktive Trigger Boxes**: Zeigen Inhalte beim Scrollen auf dieser Seite an
- **Progress Indicators** (Punkte): Visualisieren den Fortschritt

#### Zeitliche Meilensteine
1. **1745** - "Ein Duft liegt in der Luft" - Gründung durch Jean George Riquet
2. **1850** - "Die Idee wächst weiter" - Expansion der Familie
3. **1890** - "Der Moment des Aufbruchs" - Eigene Kakaoproduktion beginnt
4. **1909** - "Ein Haus wird zum Symbol" - Das berühmte Riquet-Haus entsteht
5. **1947** - "Ein Bruch in der Geschichte" - Kriegsfolgen
6. **1996** - "Die Rückkehr des Lichts" - Wiederaufbau nach Wende
7. **Heute** - "Ein Ort zum Verweilen" - Modernes Café mit Geschichte

#### Accordion-Funktionalität
- Zuklappbare/Aufklappbare Timeline-Beschreibungen
- Laden Sie mehr Details über eine gesamte Periode

---

### 4️⃣ **Podcast Section** 🎙️

**"Geschichte zum Anhören" - interaktive Podcast-Episoden**

#### Features
- **Podcast Header**: "Zwischen Elefanten und Espresso"
- **Episode-Beschreibungen** mit historischen Inhalten
- **Custom Audio Player** für jede Episode mit:
  - Play/Pause-Button
  - Progress Bar
  - Zeitanzeige

#### Verfügbare Episoden
1. **Episode 1**: "Der Anfang eines Traums" - Gründungsgeschichte (verfügbar)
2. **Episode 2**: "Vertrauen als Geschäftsmodell" - Unternehmensgeschichte (verfügbar)
3. **Episode 3**: "Die Fabrik und die Maschinen" - (in Arbeit)

#### Design
- Podcaster-Bild/Galerie
- Premium-Audio-Wiedergabe
- Responsive Layout (Podcast-Info links, Episodenliste rechts)

---

### 5️⃣ **Social Media Section** 📸

**Instagram & Facebook Integration - "@riquethaus"**

#### Features
- **Social Media Links**: Instagram & Facebook Follow-Buttons
- **Galerie mit alternierenden Inhalten**:
  - Fotos aus dem Café
  - Embedded Instagram Posts
  - **Video-Galerieelemente** mit Custom Play-Buttons
  
#### Medientypen
- Statische Bilder
- Video-Einbettungen (Team, Macarons, Events)
- Responsive Grid-Layout

#### Videos
- Video 1: Team-Portrait
- Video 2: Macarons Showcase

---

### 6️⃣ **Angebote Section** ☕

**"Angebote für Sie" - Produkt & Erlebnis-Showcase**

#### Design
- **Chess-Board Layout** (abwechselnd Bilder & Text)
- **Horizontally Scrollable Galerie**

#### Präsentierte Inhalte
1. **Tortenklassiker** - Traditionelle Rezepturen
2. **Perfekte Begleitung** - Kaffee & Torte Pairing
3. **Vitrinen-Überblick** - Produktauswahl
4. **Gemeinsam genießen** - Community-Aspekt

#### Bilder
- Ganze Torten
- Kaffee & Torten-Kombinationen
- Vitrinen-Details
- Cappuccino-Aufnahmen

---

### 7️⃣ **Footer - Umfangreiches Info & Kontakt-Hub**

#### A) About & Location Section
- **Über Kaffeehaus Riquet**
- Öffnungszeiten (8:00-20:00)
- Adresse, Telefon, Email
- **"Tisch Reservieren"-Button** (einfachen Zugriff)
- **Galerie mit 4 Fotos**:
  - Außenseite mit Elefanten
  - Innenraum (2 Varianten)
  - Eingang

#### B) Footer Content (3 Spalten)
1. **Links Spalte**:
   - Navigation zu allen Sections
   - External Links (Impressum, Datenschutz)

2. **Kontakt Spalte**:
   - **Kontaktformular** mit Validierung
   - Felder: Name, Email, Nachricht
   - Echtzeit-Fehlerprüfung
   - Submit Button → Bestätigungsmodal

3. **Social Spalte**:
   - Instagram Logo
   - Facebook Logo
   - "Folgen Sie uns" Heading

#### C) Copyright/Footer Bottom
- © 2026 Kaffeehaus Riquet
- Entwicklerkredit: Elena Lehmann

---

## 🔧 **Interaktive Funktionen & Modals**

### 1. **Reservierungsformular Modal**

**Vollständig validiertes Tischreservierungs-System:**

**Formularfelder:**
- 📝 **Nachname** (mindestens 2 Zeichen)
- 📅 **Datum** (nur Zukunft, min-Attribut blockiert Vergangenheit)
- 👥 **Personenzahl** (2-20 Personen)
- ⏰ **Uhrzeit Von** (10:00-23:00 Uhr)
- ⏰ **Uhrzeit Bis** (muss ≥ Von-Zeit sein, mindestens 30 Min)
- ✉️ **Email** (validiertes Format)

**Validierungen:**
- ✓ Echtzeit-Validierung beim Feld-Verlassen (blur-Event)
- ✓ Fehler-Container oben im Formular
- ✓ Deutsche Fehlermeldungen
- ✓ Bestätigungsmodal nach erfolgreicher Reservation

**Fehlermeldungen zeigen:**
1. Erforderliche Felder leer
2. Ungültige Formate
3. Datumsbeschränkungen (Vergangenheit)
4. Zeitbeschränkungen (30 Min Mindestdauer, 10:00-23:00)
5. Personenzahl-Grenzen (2-20)
6. Email-Format

---

### 2. **Kontaktformular Modal (Footer)**

**Einfaches Kontakt-System:**

**Formularfelder:**
- 👤 **Name** (mindestens 2 Zeichen)
- ✉️ **Email** (validiertes Format)
- 💬 **Nachricht** (mindestens 10 Zeichen)

**Validierungen:**
- ✓ Echtzeit-Validierung beim Feld-Verlassen
- ✓ Fehler-Container mit Meldungen
- ✓ Deutsche Fehlermeldungen

**Nach Submit:**
- Bestätigungsmodal: "Danke!"
- Form wird zurückgesetzt

---

### 3. **Video Lightbox**

**Full-Screen Video-Wiedergabe:**
- Klick auf Social-Video öffnet Lightbox
- Native HTML5 Video Controls
- Close-Button zum Schließen

---

### 4. **Timeline Modal**

**Detailansicht für Timeline-Events:**
- Klick auf Trigger-Box öffnet Modal
- Zeigt:
  - **Titel** (z.B. "1745 – Ein Duft liegt in der Luft")
  - **Großes Bild** der Periode
  - **Lange Beschreibung** der historischen Phase
  - **Audio-Button** zum Abspielen narrativer Audiodateien

---

## 📱 **Responsive Design**

Die Website ist vollständig responsiv für:
- **Desktop** (1200px+)
- **Tablet** (768px - 1199px)
- **Mobile** (320px - 767px)
- **Großbildschirme** (1920px+)

---

## 🎯 **User Journey**

```
1. Besucher kommt auf Homepage
   ↓
2. Sieht Hero mit "Entdecken Sie 280 Jahre"
   ↓
3. Scrollt durch Timeline (interaktiv)
   ↓
4. Hört Podcast-Episoden
   ↓
5. Sieht Social Media Galerie
   ↓
6. Entdeckt Angebote (Kaffeespezialitäten)
   ↓
7. Scrollt zu Footer: See About / Contact
   ↓
8. Klickt "Reservieren" oder nutzt Kontaktformular
   ↓
9. Nach erfolgreichem Submit: Bestätigungsmodal
```

---

## 🔐 **Technische Features**

- **Single Page Application (SPA)**
- **HTML5 Form Validation**
- **Custom JavaScript Validierung**
- **Formspree Integration** (Email Versand)
- **Responsive CSS Grid & Flexbox**
- **Font Awesome Icons** (Soziale Medien)
- **Google Fonts** (Playfair Display, Libre Baskerville, Lato)
- **Video & Audio Playback** (HTML5)
- **Modal Windows** (Custom CSS)

---

## ✨ **UX/UI Highlights**

1. **Scroll-Triggered Content** - Inhalte erscheinen beim Scrollen
2. **Echtzeit-Formularvalidierung** - Fehler sofort sichtbar
3. **Minimale Fehlerbehandlung** - Nutzer wissen genau was falsch ist
4. **Geschäftszeiten-Logik** - Verhindert ungültige Reservierungen
5. **Mobile-First Design** - Optimal auf allen Geräten
6. **Barrierefreiheit** - Alt-Texte, ARIA-Labels
7. **Historisches Storytelling** - Kombination aus Text, Bild, Audio, Video

---

## 📊 **Inhalts-Übersicht**

| Section | Inhaltstyp | Anzahl |
|---------|-----------|--------|
| Timeline | Historische Perioden | 7 |
| Podcast | Audio-Episoden | 2 verfügbar + 1 geplant |
| Social Gallery | Fotos/Videos | 6 Items |
| Angebote | Text + Bilder Chess Layout | 8 Blöcke |
| Formularfelder | Reservierung | 6 |
| Formularfelder | Kontakt | 3 |
| Footer Galerie | Bilder | 4 |
| Navigation Links | Haupt + Footer | 8 |

---

## 🚀 **Nächste Entwicklungs-Phasen**

- [ ] Backend-Integration für Reservierungen (Datenbankspeicherung)
- [ ] Kalender-System (verfügbare Zeitslots)
- [ ] Multi-Language Support (EN, FR, DE)
- [ ] Newsletter-Anmeldung
- [ ] Blog/News-Section
- [ ] Photo Gallery Upload
- [ ] Admin-Dashboard für Content-Verwaltung

---

## 📞 **Support & Kontakt**

- **Webmaster**: Elena Lehmann
- **Betrieb**: Kaffeehaus Riquet
- **Email**: info@riquethaus.de
- **Telefon**: +49 (341) 123-456

---

**Letzte Aktualisierung**: April 2026 ☕

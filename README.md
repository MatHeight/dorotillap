# 🐾 Animali per Bambini - App Educativa

App web educativa per bambini con animali animati, suoni e scroll verticale stile TikTok.

## ✨ Caratteristiche

- 🎨 **Colori vivaci e gradienti** per catturare l'attenzione
- 🦁 **10 animali diversi** con emoji animate
- 🔊 **Sintesi vocale** che pronuncia il nome dell'animale + il verso
- 📣 **Versi degli animali** (BAU BAU, MIAO MIAO, MUU MUU, ecc.)
- 📱 **Scroll verticale** tipo TikTok/Instagram Stories
- 💫 **Animazioni fluide** quando si tocca l'animale
- 📲 **PWA installabile** - funziona come app nativa
- 🌐 **Funziona offline** dopo la prima visita

## 🚀 Deploy su Cloudflare Pages

### Metodo 1: Dashboard Cloudflare (più semplice)

1. Vai su [dash.cloudflare.com](https://dash.cloudflare.com)
2. Clicca su "Pages" nel menu laterale
3. Clicca "Create a project" → "Direct Upload"
4. Trascina tutti i file nella cartella:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
5. Clicca "Deploy site"
6. Il tuo sito sarà live su `https://[nome-progetto].pages.dev`

### Metodo 2: Da terminale con Wrangler

```bash
# Installa Wrangler (se non l'hai già)
npm install -g wrangler

# Login a Cloudflare
wrangler login

# Deploy
wrangler pages deploy . --project-name=animali-bambini
```

## 📱 Installazione come App

**Su iPhone/iPad:**
1. Apri il sito in Safari
2. Tocca il pulsante Condividi
3. Scorri e tocca "Aggiungi a Home"
4. L'app apparirà sulla schermata home!

**Su Android:**
1. Apri il sito in Chrome
2. Tocca i tre puntini in alto a destra
3. Tocca "Installa app" o "Aggiungi a Home"
4. L'app apparirà nel drawer delle app!

**Su Desktop (Chrome/Edge):**
1. Clicca sull'icona + nella barra degli indirizzi
2. O vai su Menu → "Installa Animali per Bambini"

## 🎮 Come si usa

1. **Scorri verticalmente** per vedere diversi animali (come TikTok)
2. **Tocca l'animale** per:
   - Vedere l'animazione bounce
   - Ascoltare il nome pronunciato ("CANE")
   - Vedere la parola scritta
   - Ascoltare il verso ("BAU BAU")
   - Vedere il verso scritto

## 🎨 Personalizzazione

### Aggiungere altri animali

Modifica l'array `animals` in `index.html`:

```javascript
const animals = [
    { emoji: '🐶', name: 'CANE', sound: 'cane', verse: 'BAU BAU' },
    { emoji: '🦊', name: 'VOLPE', sound: 'volpe', verse: 'WUF WUF' }, // Aggiungi qui!
    // ... altri animali
];
```

### Cambiare i colori

Modifica gli stili `.slide:nth-child(N)` nel CSS per cambiare i gradienti di sfondo.

### Modificare la voce

Nel codice JavaScript, puoi modificare:
```javascript
utterance.rate = 0.8;  // Velocità (0.1 - 10)
utterance.pitch = 1.2; // Tonalità (0 - 2)
```

## 🔧 File inclusi

- `index.html` - App principale
- `manifest.json` - Configurazione PWA
- `sw.js` - Service Worker per funzionalità offline
- `icon-192.png` - Icona piccola
- `icon-512.png` - Icona grande
- `README.md` - Questo file

## 🎯 Perfetto per

- Bambini 2-5 anni
- Apprendimento nomi animali
- Coordinazione tocco
- Stimolazione visiva

## 📝 Note tecniche

- Nessuna dipendenza esterna
- Funziona su tutti i browser moderni
- Supporto completo iOS, Android, Desktop
- Nessun tracking o analytics
- 100% gratuito e open source

## 🐛 Problemi noti

- La sintesi vocale richiede interazione utente prima di funzionare (limitazione browser)
- Su alcuni dispositivi la voce potrebbe non essere in italiano (dipende dal sistema)

## 💡 Suggerimenti

- Metti il volume al massimo per la bimba
- L'app funziona anche senza internet dopo la prima visita
- Installa come app per un'esperienza migliore
- Lo scroll verticale è molto fluido su dispositivi touch

---

Fatto con ❤️ per la tua bimba! 🎀

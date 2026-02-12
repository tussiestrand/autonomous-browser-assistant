# 🤖 Autonomous Browser Assistant

AI-drevet Chrome extension med Perplexity API for autonom nettleserstyring.

## ✨ Funksjoner

- 🤖 AI-drevet nettleserautomatisering med Perplexity
- 🔍 Intelligent forespørselsforståelse  
- 🎯 DOM-manipulasjon i sanntid
- 📝 Naturlig språk-kommandoer
- 🌐 Fungerer på alle nettsider
- ⚡ Manifest V3 kompatibel

## 📦 Installasjon

### Metode 1: Last ned ferdig pakke

1. Gå til [Releases](https://github.com/tussiestrand/autonomous-browser-assistant/releases)
2. Last ned `autonomous-browser-assistant.zip`  
3. Pakk ut ZIP-filen
4. Åpne Chrome og gå til `chrome://extensions/`
5. Aktiver "Utviklermodus" (øvre høyre hjørne)
6. Klikk "Last inn upakket utvidelse"
7. Velg mappen du pakket ut

### Metode 2: Installer fra kildekode

```bash
git clone https://github.com/tussiestrand/autonomous-browser-assistant.git
cd autonomous-browser-assistant
```

Deretter følg steg 4-7 fra Metode 1.

## 🔑 API-nøkkel Setup

1. Gå til [Perplexity API](https://www.perplexity.ai/settings/api)
2. Generer en ny API-nøkkel
3. Åpne `background.js` i extension-mappen
4. Erstatt `DIN_PERPLEXITY_API_KEY` med din faktiske nøkkel

## 📱 Mobil Support

**Viktig:** Chrome på Android støtter ikke extensions som desktop-versjonen. 

For mobil bruker du i stedet:
- Kiwi Browser (støtter Chrome extensions)
- Firefox for Android (med Firefox add-ons)

## 🚀 Bruk

1. Klikk på extension-ikonet i nettleseren
2. Skriv hva du vil at assistenten skal gjøre
3. Trykk "Utfør kommando" eller Ctrl+Enter

### Eksempler:

- "Søk etter 'Node.js tutorials' på Google"
- "Fyll ut kontaktskjemaet med mitt navn"
- "Scroll ned til bunnen av siden"
- "Klikk på 'Logg inn' knappen"
- "Finn alle lenker på siden"

## 📂 Fil struktur

```
autonomous-browser-assistant/
│── manifest.json          # Extension konfigurasjon
│── background.js          # Service worker med Perplexity API
│── content.js             # DOM-manipulasjon
│── popup.html             # Brukergrensesnitt
│── popup.js               # Popup-logikk
│── icons/                 # Extension-ikoner
│   │── icon16.png
│   │── icon48.png
│   └── icon128.png
└── README.md
```

## ⚙️ Konfigurasjon

### Perplexity API Settings

I `background.js` kan du endre:

```javascript
const PERPLEXITY_API_KEY = 'din-api-nøkkel';
const PERPLEXITY_MODEL = 'sonar-reasoning-pro'; // eller 'sonar-small-online'
```

## 🔒 Sikkerhet

- ⚠️ **Aldri** del din API-nøkkel offentlig
- API-nøkkelen lagres lokalt i extension-filene
- Ingen data sendes til eksterne servere utenom Perplexity API
- Extension krever tilgang til nettsider for å kunne interagere med DOM

## 🐛 Feilsøking

### Extension laster ikke
- Sjekk at alle filer er i riktig mappe
- Kontroller at manifest.json er gyldig JSON
- Se etter feilmeldinger i `chrome://extensions/`

### API-kall feiler  
- Verifiser at API-nøkkelen er korrekt
- Sjekk at du har kreditter igjen på Perplexity-kontoen
- Åpne Developer Tools (F12) og sjekk Console for feilmeldinger

### Kommandoer fungerer ikke
- Sjekk at content script er injisert (se Console)
- Prøv å laste siden på nytt
- Noen sider (som chrome://) blokkerer extensions

## 📚 Ressurser

- [Perplexity API Docs](https://docs.perplexity.ai)
- [Chrome Extension API](https://developer.chrome.com/docs/extensions/)
- [Manifest V3 Guide](https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3)

## 🤝 Bidra

Bidrag er velkomne! 

1. Fork prosjektet
2. Opprett en feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit endringene (`git commit -m 'Add some AmazingFeature'`)
4. Push til branchen (`git push origin feature/AmazingFeature`)
5. Åpne en Pull Request

## 📄 Lisens

MIT License - se [LICENSE](LICENSE) for detaljer

## ⚠️ Disclaimer

Denne extension er for utdannings- og forskningsformål. Bruk ansvarlig og respekter nettsiders terms of service.

## 🔮 Fremtidige Features

- [ ] Multi-step action planning
- [ ] Action history og rollback
- [ ] Custom action templates
- [ ] Screenshot analysis
- [ ] Voice commands
- [ ] PWA versjon for mobil

## 📧 Kontakt

Spørsmål? Åpne en [Issue](https://github.com/tussiestrand/autonomous-browser-assistant/issues)

---

**Made with ❤️ using Perplexity AI**

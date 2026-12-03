# SendSong — sito prodotto

Sito statico (HTML, CSS, JS) per SendSong, pubblicato da [nikuniku74/sendsong-site](https://github.com/nikuniku74/sendsong-site) su GitHub Pages: [nikuniku74.github.io/sendsong-site/](https://nikuniku74.github.io/sendsong-site/).

Nessuna build: apri i file in locale o pubblica la cartella `website/` (o la root del repo Pages).

- **Lingue:** IT / EN (`localStorage` chiave `sendsong-lang`, toggle in header)
- **Tema:** scuro di default, chiaro con `prefers-color-scheme: light` o `?theme=light|dark`
- **Asset brand:** `assets/img/mark.png` (+ `mark-64/128/256.png`, trasparenti, rigenerati da `python3 store/make_mark.py`), `icon.png`, `icon-180.png`
- **Screenshot:** `assets/img/screens/<nome>.{it,en}.png`

## Provenienza dei download

- **Sito:** [indirizzo normale](https://nikuniku74.github.io/sendsong-site/).
- **Instagram:** [indirizzo per bio e messaggi](https://nikuniku74.github.io/sendsong-site/?utm_source=instagram). I pulsanti degli store usano la provenienza del link, anche dopo il cambio lingua. Il sito non salva la provenienza e non aggiunge cookie, richieste di analytics o tracciamento nell’app.
- **Google Play Console:** nei [report di acquisizione](https://support.google.com/googleplay/android-developer/answer/9859173?hl=en) filtra per annunci e referral, poi campagna `sendsong_organico` e sorgente `instagram` o `website`. Confronta visite alla scheda e acquisizioni. Leggi acquisti e ricavi nei report di monetizzazione: il filtro UTM di acquisizione non attribuisce da solo gli acquisti alla sorgente.
- **App Store Connect:** in [Analytics › Acquisizione › Campagne](https://developer.apple.com/help/app-store-connect-analytics/acquisition/campaign-links), cerca `sendsong_instagram` e `sendsong_website`. Il pulsante App Store usa i link generati nel pannello. Confronta primi download, vendite e abbonamenti per campagna quando Apple mette a disposizione i dati.

Per una prima lettura usa la stessa finestra di 28 giorni per entrambe le sorgenti. La prova in app di 14 giorni è locale e non coincide con un’offerta dello store. Per misurare le prime prove sul palco, raccogli un riscontro diretto dai musicisti e ricontrolla gli acquisti dopo che i 14 giorni sono trascorsi.

© RitmoDigitale

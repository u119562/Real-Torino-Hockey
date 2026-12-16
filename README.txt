REAL TORINO – PWA CALENDARIO E TRASFERTE

CONTENUTO
- index.html: applicazione originale, predisposta per l'installazione PWA
- manifest.webmanifest: nome, icone e impostazioni dell'app
- service-worker.js: cache offline e aggiornamento della cache
- icons/: icone per browser, Android e iOS

PUBBLICAZIONE CON GITHUB PAGES
1. Estrai tutti i file dello ZIP.
2. Carica index.html, manifest.webmanifest, service-worker.js e la cartella icons
   nella cartella principale (root) del repository GitHub, sovrascrivendo index.html.
3. In GitHub apri Settings > Pages e verifica:
   - Source: Deploy from a branch
   - Branch: main
   - Folder: /(root)
4. Attendi la pubblicazione e apri il sito tramite HTTPS.

INSTALLAZIONE
- Android/Chrome: apri il sito e scegli "Installa app" dal menu del browser.
- iPhone/iPad/Safari: Condividi > Aggiungi alla schermata Home.
- PC/Chrome o Edge: usa l'icona Installa nella barra degli indirizzi, se disponibile.

USO OFFLINE
Apri l'app online almeno una volta dopo la pubblicazione per consentire il primo
caricamento e la memorizzazione dei file. In seguito la pagina principale sarà
disponibile offline. Le funzioni che aprono Google Maps, Google Calendar o servizi
esterni richiedono comunque una connessione internet.

NOTA
I dati gestiti dall'app restano soggetti al comportamento di salvataggio già
previsto dal file HTML originale. Il service worker memorizza la shell
dell'applicazione e le risorse locali; non sincronizza i dati tra dispositivi.

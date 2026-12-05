REAL TORINO – PWA CALENDARIO E TRASFERTE

CONTENUTO
- index.html: pagina originale con supporto PWA aggiunto
- manifest.webmanifest: nome, icone e impostazioni installazione
- service-worker.js: cache offline della pagina e delle risorse locali
- icons/: icone dell'app

PUBBLICAZIONE SU GITHUB PAGES
1. Estrai questo ZIP.
2. Carica TUTTI i file e la cartella "icons" nella root del repository GitHub
   (la stessa cartella in cui si trova index.html), sovrascrivendo la versione precedente.
3. In Settings > Pages verifica: Deploy from a branch, branch main, folder /(root).
4. Attendi la pubblicazione e apri il sito tramite HTTPS.

INSTALLAZIONE
- Android/Chrome: menu ⋮ > Installa app (o Aggiungi a schermata Home).
- iPhone/iPad: Safari > Condividi > Aggiungi alla schermata Home.
- PC: icona Installa nella barra degli indirizzi, se disponibile.

USO OFFLINE
Apri il sito almeno una volta con connessione per installare la cache. La pagina e le
risorse locali saranno poi disponibili offline. Collegamenti a Google Maps e Google
Calendar e contenuti esterni richiedono comunque una connessione.

AGGIORNAMENTI
Quando sostituisci i file sul repository, il service worker aggiorna la cache alla
successiva visita online. Se in futuro modifichi ancora la PWA, incrementa il valore
CACHE_NAME in service-worker.js (ad esempio v2) per forzare un nuovo aggiornamento.

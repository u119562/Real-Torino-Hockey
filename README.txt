REAL TORINO HOCKEY CLUB – PWA
================================

CONTENUTO
- index.html: pagina originale, con integrazione PWA
- manifest.webmanifest: nome, icone e impostazioni installazione
- service-worker.js: cache offline e aggiornamento della cache
- icons/: icone per Android, browser e iOS

PUBBLICAZIONE SU GITHUB PAGES
1. Estrai questo ZIP.
2. Carica TUTTI i file e le cartelle contenuti nella cartella estratta nella root del repository GitHub.
3. Sovrascrivi index.html e gli eventuali file precedenti.
4. In GitHub verifica Settings > Pages > Deploy from a branch > main > /(root).
5. Apri il sito pubblicato tramite HTTPS.

INSTALLAZIONE
- Android/Chrome: menu del browser > Installa app (o Aggiungi a schermata Home).
- iPhone/iPad: apri il sito in Safari > Condividi > Aggiungi alla schermata Home.
- Desktop: usa l'icona Installa nella barra degli indirizzi, se disponibile.

OFFLINE
Dopo la prima apertura online, la pagina e le risorse locali incluse vengono memorizzate
nella cache. Le funzioni che richiedono servizi esterni (per esempio Google Maps o
Google Calendar) continuano a richiedere una connessione.

AGGIORNAMENTI
Quando pubblichi una nuova versione, sostituisci i file sul repository. Il service worker
usa una nuova cache al successivo aggiornamento della pagina. Se il dispositivo mantiene
temporaneamente la versione precedente, chiudi e riapri l'app o aggiorna la pagina.

# Registro contribuzioni — GitHub Pages

Applicazione web statica installabile (PWA). I movimenti e le impostazioni sono salvati nel browser del singolo dispositivo (`localStorage`): non vengono caricati su GitHub e non si sincronizzano tra dispositivi.

## Pubblicazione gratuita con GitHub Pages

> Con GitHub Free, GitHub Pages richiede un repository pubblico. Il sito pubblicato è pubblico: chiunque abbia l'indirizzo può aprire l'app. I dati inseriti nell'app restano nel browser locale del dispositivo, ma il codice e tutti i file del sito sono pubblici. Non inserire dati personali nei file del repository.

1. Accedi o crea un account su https://github.com.
2. Crea un nuovo repository, ad esempio `registro-contribuzioni`.
3. Seleziona **Public**. Puoi inizializzarlo con README oppure lasciarlo vuoto.
4. Apri il repository e scegli **Add file → Upload files**.
5. Estrai questo ZIP sul computer e carica il CONTENUTO della cartella (non la cartella contenitore): `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll` e la cartella `icons`.
6. Conferma con **Commit changes**.
7. Nel repository vai su **Settings → Pages**.
8. In **Build and deployment**, imposta **Deploy from a branch**.
9. Seleziona branch **main** e cartella **/(root)**, poi **Save**.
10. Attendi la pubblicazione. Nella stessa pagina GitHub Pages apparirà il link del sito, normalmente `https://NOMEUTENTE.github.io/registro-contribuzioni/`.

La documentazione ufficiale è disponibile qui:
https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Installazione su Android

1. Apri il link HTTPS in Chrome.
2. Attendi che l'app si carichi completamente.
3. Apri il menu ⋮ e scegli **Installa app** oppure **Aggiungi a schermata Home**.
4. Conferma.

## Installazione su iPhone/iPad

1. Apri il link HTTPS in Safari.
2. Tocca **Condividi**.
3. Seleziona **Aggiungi alla schermata Home**.
4. Se disponibile, attiva **Apri come app web**, quindi tocca **Aggiungi**.

## Uso offline

Apri l'app almeno una volta con connessione Internet attiva e attendi il caricamento completo. Il service worker memorizza le risorse dell'app per l'uso offline. Dopo l'installazione, puoi avviarla dalla schermata Home.

## Trasferimento dei dati già presenti

La vecchia versione aperta come file locale (`file://`) e questa versione pubblicata su GitHub Pages hanno archivi separati.

Prima di passare alla nuova versione:
1. Apri la vecchia app sul dispositivo dove si trovano le registrazioni.
2. Esporta un backup JSON dalla sezione Backup/Impostazioni.
3. Apri la nuova app pubblicata.
4. Importa il backup JSON.

Ripeti il trasferimento su ogni dispositivo che deve avere una copia delle registrazioni. Le copie restano indipendenti.

## Backup

Esporta periodicamente il backup JSON e conservalo in un luogo sicuro. Cancellare i dati del browser o disinstallare/reimpostare l'app può comportare la perdita dei dati locali.

## Aggiornamenti futuri

Quando aggiorni l'app, carica i file aggiornati nel repository. Per forzare l'aggiornamento della cache offline, incrementa il valore `CACHE_NAME` in `sw.js` prima di pubblicare. In questa versione è `registro-contribuzioni-github-pages-v1`.

## Condivisione PDF

La condivisione diretta del PDF dipende dal supporto del browser e del sistema operativo. Se il menu di condivisione non offre WhatsApp, scarica il PDF e allegalo manualmente alla chat.

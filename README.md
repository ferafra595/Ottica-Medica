# Ottica Medica — sito statico

## Avvio e deploy
Aprire `public/index.html` oppure eseguire `python -m http.server 8000 --directory public` dalla radice. Per GitHub caricare il contenuto del progetto, collegare il repository a Cloudflare Pages, preset None, comando build vuoto, directory output `public`. In alternativa caricare il contenuto di `public` con Direct Upload. Nessun D1, R2, backend, segreto o installazione. Non pubblicare prima dei controlli indicati sotto.

## Stato
Sette pagine, logo originale a bassa risoluzione, illustrazioni SVG originali non fotografiche, CSS responsive, menu mobile JS, link telefono, indicazioni e social. Marchi indicati come testo, non catalogo di stock. Nessuna recensione inventata. Nessun analytics, embed, cookie applicativo o modulo. Header CSP con hash del JSON-LD, no sniff, anti-framing, policy permessi. Verificare header e cookie effettivi su Cloudflare.

## Prima del go-live
- Confermare dati legali, titolare, P.IVA, eventuale registro imprese, contatto privacy, basi giuridiche, conservazione, destinatari e trasferimenti; completare informativa privacy con consulente.
- Confermare numero WhatsApp abilitato; aggiungere link wa.me solo dopo conferma (telefono fisso non implica WhatsApp).
- Verificare orari, indirizzo, servizi, autorizzazione HOYA e marchi; sostituire illustrazioni con fotografie autorizzate se desiderato e logo ad alta risoluzione.
- Collegare dominio, verificare HTTPS, inserire URL canonici assoluti per ciascuna pagina (eccetto 404), og:url, og:image e sitemap XML con URL definitivi. Rimuovere noindex dalle pagine pubbliche e X-Robots-Tag globale da _headers solo dopo approvazione; mantenere noindex su 404. Collegare Search Console.
- Testare telefono, social, indicazioni, menu, tastiera, contrasto, Safari/Firefox/Chrome su dispositivi reali, Lighthouse e risposta HTTP 404. Nessun punteggio dichiarato. Test statico interno di link, frammenti, risorse e H1 passato per tutte 7 pagine. Test navigazione browser bloccato dall'ambiente; test inline non conclusivo. Nessuna pubblicazione effettuata.
- Nessun banner di consenso previsto per il codice attuale senza tracker; rivalutare configurazione hosting e qualsiasi futuro script. Informativa preliminare da approvare.

## Design e posizionamento
Palette petrolio #172e32, avorio #f8f6f0, salvia #c5d8d5; Georgia e Arial locali, spaziature responsive, focus visibile, movimento ridotto. Target ipotizzato: famiglie e adulti dell'area Cropani; obiettivo contatto telefonico e visita. Posizionamento proposto: unire montature e competenza optometrica; analisi competitiva specifica non completata. SEO iniziale: title e description specifici, H1, JSON-LD Optician, link interni e robots. Nessuna ricerca volumi keyword effettuata. Nessun costo software ricorrente previsto con piano compatibile; dominio e condizioni hosting da verificare.

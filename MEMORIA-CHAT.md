# Memoria del progetto — Design — encyclopédie visuelle

Aggiornata al 4 dicembre 2026. Da incollare (o far leggere) all'inizio di una nuova chat per riprendere il lavoro senza perdere sei mesi di contesto.

Questo file è la **mappa d'insieme**. Il diario dettagliato, decisione per decisione, è in [HANDOFF.md](HANDOFF.md) (630 righe, dal giugno 2026): va letto per qualsiasi intervento su layout, zoom, transizioni, correnti, foto o account. Dove i due file non coincidono valgono le decisioni più recenti, e quelle di questo file sono le più recenti.

---

## 1. Che cos'è

Una mappa interattiva di un secolo di design occidentale (1880–1980 circa, con anche figure contemporanee).

- **Asse X:** anno di nascita del designer. È una cronologia rigorosa e non va mai alterata.
- **Asse Y:** posizione verticale calcolata in modo deterministico: co-progettazione, poi movimenti (correnti), poi legami (vedi §5).
- **Designer:** ogni designer è un pallino con il suo ritratto.
- **Prodotti:** pallini con la foto dell'oggetto, che orbitano intorno al proprio designer.
- **Nome pubblico:** **"Design — encyclopédie visuelle"**. "Design Network" non deve mai comparire in nulla di visibile: titoli, meta/OG, pagine SEO, privacy, URL pubblici, README. Prima di pubblicare cercalo nel build (`dist/`), senza distinguere maiuscole: deve dare 0 risultati. Il nome della cartella e del repo `design-network` va bene solo internamente.
- **Sito:** https://design.encyclopedie-visuelle.com, pubblicato da GitHub Pages; dominio su Aruba, `public/CNAME`.
- **Repo:** github.com/MrApozzo/design-network, branch `main`.
- **Titolare:** Jacopo Maletti. Il contatto privacy è `privacy@encyclopedie-visuelle.com`.

### Numeri attuali del catalogo (`src/data/`)

| File | Voci | Campi |
|---|---|---|
| `designers.json` | 205 | nome, nato, morto, bio, bio_en, foto, y, scuole, collettivi |
| `prodotti.json` | 1765 | nome, anno, designer (stringa o array), azienda, categoria, foto |
| `aziende.json` | 142 | nome, paese, fondata, settore, descrizione |
| `correnti.json` | 43 | nome, annoInizio, annoFine, colore, descrizioneBreve(+_en), descrizione(+_en) |
| `relazioni.json` | 63 | legami documentati fra designer (tipo, descrizione) |
| `filtri.json` | 2 | mostre e luoghi (vedi §7) |

Sono file generati da script, da **non modificare a mano**: `immagini_esistenti.json`, `colori_immagini.json`, `atlante.json`.

In `public/immagini` ci sono circa 1566 foto.

---

## 2. Tecnologia e struttura del codice

- **Librerie:** React 19, Vite 8, Sigma.js v3 (patchata con `patch-package`, vedi `patches/`), graphology, Supabase JS. In sviluppo si usano anche sharp (immagini) e Playwright (screenshot di verifica).
- **`src/App.jsx`** (~6500 righe) contiene quasi tutto il disegno e l'interazione della mappa. Sigma disegna i nodi invisibili e serve solo per camera e coordinate. Tutto ciò che si vede è disegnato da **`disegnaTutto()`** su un canvas sovrapposto: griglia, pallini, scritte, archi, barre dei movimenti.
  - Il ridisegno passa da `richiediDisegnoOverlay(frames)`, con un proprio ciclo `requestAnimationFrame` che si ferma da solo quando le animazioni sono assestate.
  - Le animazioni per nodo vivono in `animated[node]` (raggio `r`, opacità `alpha`, `scritta`) e sono interpolate con `lerpOverlay` (velocità `STILE.lerp_velocita` 0.15).
- **Altri file in `src/`:**
  - `zoom-calibration.js`: punti di taratura a 0/50/100% di zoom, per desktop e per mobile (orbite, centri, prodotti, scritte, pallini griglia, linee categorie…), raccordati con curve cubiche. Si legge con `fattoriTaraturaZoom(t, attiva, isMobile)`.
  - `orbit-scale.js`: `dimensioniGalassia`, cioè quanto crescono i simboli dei prodotti (crescita sublineare).
  - `camera-fit.js`: inquadratura dello 0%, basata sulla normalizzazione reale di Sigma (vedi le trappole in §11).
  - `company-layout.js`: proporzioni della vista Aziende.
  - `product-taxonomy.js`: macro-categorie e sotto-categorie dei prodotti.
  - `testi.js`: tutti i testi dell'interfaccia in italiano e inglese.
  - `seo-percorsi.js`, `ListaConScroll.jsx`.
  - `account/`: l'accesso utenti con Supabase (vedi §8).
- **Zoom.** `zoomT()` è la posizione di zoom da 0 a 1 su scala logaritmica, ed è la percentuale mostrata nella barra: 0% è l'intera mappa, 100% l'ingrandimento massimo.
  - `CAMERA_RATIO_100` è diviso per `ZOOM_EXTRA_100`: 1,6 su desktop, 1,25 su mobile.
  - Il parametro URL `?zoomextra=` serve a provare altri valori.
- **Posizione dei prodotti.** `posizioneVisivaNodo()` dà la posizione a schermo di ogni nodo: le orbite dei prodotti sono `(orbita − ancora) × fattoreOrbita()`.
- **Costanti STILE.** Sono nell'oggetto `STILE` in cima ad `App.jsx`. Lo sfondo è `#e8e8e8`, il blu delle categorie `COLORE_CATEGORIE = #173b73`, il rosso-arancio dei tasti `#FF0707`.

### Costanti protette: non toccarle mai senza richiesta esplicita

L'utente l'ha ribadito con molta fermezza, dopo un incidente causato da una modifica non richiesta a `MAX_CAMERA_RATIO`:

- `STILE.zoom_designer_min/max`, `zoom_prodotto_min/max`
- `designer_size`, `prodotto_size`
- `STILE.orbita_*`, `STILE.eta_*`
- `separaPosizioniSovrapposte`
- `STILE.designer_scala_secondario`

Controllo da fare prima di ogni commit:
```
git diff -- src/App.jsx | grep -E "^[-+].*(zoom_designer_min|zoom_designer_max|designer_size|prodotto_size|orbita_|raggioBase|separaPosizioniSovrapposte|designer_scala_secondario)"
```

---

## 3. Le viste e la navigazione

- **Designer** (vista principale): i designer sulla diagonale cronologica, raggruppati in movimenti numerati. A sinistra di ogni gruppo c'è un'etichetta verticale blu (numero in grassetto + nome) con la sua barra. Intorno a ogni designer orbitano i suoi prodotti.
- **Aziende:** gli stessi prodotti ricomposti intorno alle aziende produttrici, con categorie e sottogruppi.
- **Regole comuni a Designer e Aziende:**
  - Condividono **lo stesso spazio di coordinate, la stessa griglia e la stessa camera**: cambiare vista non deve mai deformare, riscalare o ricentrare un layout separatamente.
  - Al cambio di vista c'è uno zoom out verso la panoramica comune (950 ms); i contenuti partono al 72%.
- **Prodotti:** tutti i prodotti su una matrice di 50 colonne, ordinati per categoria, sotto-categoria, designer e anno.
  - Ha una propria inquadratura che comprende tutte le righe.
  - Al 98–100% di zoom i prodotti si possono trascinare (solo per la sessione).
- **Linea del tempo:** pulsante che mostra i prodotti per anno invece che in orbita.
- **Stessa geometria su mobile e desktop.** Le coordinate non dipendono dallo schermo: la proporzione di riferimento è fissa a 1,8. Lo schermo cambia solo inquadratura e zoom. Le tarature mobile sono a parte, in `zoom-calibration.js`; HANDOFF ne ha la lunga cronologia del 16 settembre.
- **Barra dello zoom:** si può trascinare o cliccare, funziona con la rotellina, la percentuale è modificabile e c'è un tasto Home separato. Su mobile c'è il pinch; il rilascio vicino alla panoramica torna in modo fluido a Home.
- **Schermata iniziale:** la domanda "Quale designer ha progettato il mondo in cui vorresti vivere?" con la lista di tutti i designer, ordinati per numero di prodotti.
  - Si apre a ogni nuova navigazione (link, URL digitato, nuova scheda), non al ricaricamento della pagina.
  - Si chiude solo con un'azione esplicita dell'utente.
- **Ricerca:** campo "Cerca…" in alto.
- **Pannelli:** schede designer (bio, prodotti, sezione Legami evidenziata sulla mappa), prodotto (galleria con schermo intero, tipologia, azienda, link alla scheda testuale), azienda, e popup relazione (clic su un arco).
- **Menu e lingua:** pagine Manifesto, Contatti, Credits (fonti di tutte le foto, con link) e Contribuisci. Interfaccia completa in italiano e inglese.
- **Banda a sinistra (desktop):** titolo, sottotitolo e due paragrafi di presentazione. La mappa prosegue sotto la banda.

---

## 4. Comportamento attuale della mappa (decisioni recenti, tutte pubblicate)

### Zoom "a lavagna"
L'utente vuole che la mappa si comporti come **una lavagna gigante**: tutto resta ancorato al piano, senza effetti di parallasse.
- **Prodotti:** restano ancorati alla griglia mentre si zooma. `fattoreOrbita()` passa dalla taratura alle orbite fisse (1,8 su desktop) fra il 20% e il 45% di zoom. `?lavagna=0` disattiva l'effetto e `?orbita=` permette di provare altri valori.
- **Barre blu dei periodi:** sono ancorate alla mappa (margine di 0,4 anni a sinistra del primo designer). Sopra lo 0% diventano sottili: 0,75 px su desktop, 0,6 px su mobile.

### Hover e clic (desktop)
- **Scritte cliccabili:** anche la scritta di un designer o di un prodotto si può hoverare e cliccare, come il pallino. I rettangoli delle scritte sono registrati a ogni frame (`registraEtichetta`, `dentroEtichetta`). Durante l'hover si tiene anche il rettangolo di partenza, così l'hover non tremola quando la scritta si sposta.
- **Scritta ingrandita:** in hover la scritta cresce di **1,6 volte** (`SCALA_SCRITTA_HOVER`).
- **Isolamento in hover (designer o prodotto):** cambiano **solo le etichette dei movimenti**. Resta piena quella del movimento del designer; le altre etichette e le loro barre scendono al 10% di opacità (`ALPHA_FUORI_MOVIMENTO`). **I pallini non cambiano.** L'utente è stato molto netto su questo.
- **Isolamento al clic su un designer:** in più i pallini fuori dal suo movimento si attenuano al 20%.
- **Prodotti cliccabili solo con la foto.** Un prodotto si può cliccare o hoverare solo quando è visibile la sua foto, con la stessa soglia del disegno (`SOGLIA_FOTO_PRODOTTO_PX`: raggio oltre 12 px su desktop, 6 px su mobile). Finché è un pallino col colore segnaposto rispondono solo pallini e scritte dei designer. Nella vista Prodotti i prodotti sono sempre cliccabili.

### Interfaccia
- **Titolo:** nel titolo "Design — encyclopédie visuelle 1880–1980" la sola parola **"Design"** è in `#FF0707`, lo stesso rosso-arancio dei tasti (`COLORE_DESIGN`). Vale su desktop, mobile e nel manifesto.
- **Evidenziatore:** dietro ogni riga del testo della banda sinistra c'è un grigio `#efefef` su sfondo `#e8e8e8` (`stileEvidenziatore`), così i pallini che passano dietro non disturbano la lettura.

---

## 5. Posizionamento verticale e movimenti (correnti)

Tre livelli di priorità, **mai con la stessa forza**:

1. **Co-progettazione** (`gruppiCoprogetto`). Chi ha firmato un prodotto insieme resta sempre contiguo, anche in modo transitivo.
2. **Correnti** (`gruppiCorrenti`). Union-find transitivo sui campi `scuole` e `collettivi`. È una scelta esplicita dell'utente, anche se produce un grande blocco italiano: "poi verranno uniformati".
3. **Legami** (`relazioni.json`). Non riposizionano mai nessuno: stringono solo lo spazio fra designer già vicini. Usarli per riposizionare era stato provato ed era catastrofico.

- Le vecchie "ameba" colorate sono state **sostituite** (settembre 2026) da etichette testuali verticali, nello stesso stile della vista Aziende.
- Allo 0% c'è un'enfasi sui 20 designer principali, con un elenco di principali forzati ed esclusi in HANDOFF.
- I nuovi designer dell'ampliamento di ottobre hanno aree geografiche (Scandinavo, ecc.), che non sono presentate come movimenti storici.

---

## 6. Immagini

- **Pipeline automatica:** prima di `dev` e `build` girano gli script `sync-foto-dettaglio`, `ottimizza-immagini`, `genera-thumbnail`, `genera-atlante` (miniature in fogli WebP), `genera-colori` (colore segnaposto di ogni foto) e `genera-manifest`.
- **Foto in più vista:** una seconda vista dello stesso prodotto si chiama `nomefile2.jpg`.
- **Regole per le foto dei prodotti** (concordate, valgono sempre):
  - fotografie già esistenti, **sfondo bianco** (ombra naturale ammessa), oggetto completo, vista frontale o di tre quarti;
  - verticali dritte e prospettiva naturale, senza grandangolo;
  - mai generare, scontornare, cambiare sfondo o correggere la prospettiva; sono ammessi solo ritagli, ridimensionamento e margini bianchi;
  - controllare sempre l'anteprima nel cerchio, perché piedi e paralumi non devono essere tagliati;
  - verificare l'identità sul sito del produttore, senza fidarsi del nome del file;
  - i casi dubbi vanno all'utente in fogli di validazione (F01, F02, …); i casi difficili si lasciano perdere.
- **Archivio e fonti:** ogni lotto ha il suo archivio in `_pipeline/lotti/<data-nome>/` (originali, fonti, manifest, rimandate). Le fonti finiscono nei Credits.
- **Lotti fatti (ottobre 2026):** pilot, completamento (184 foto su 759 schede), classici, F01–F08 approvati, ampliamento del catalogo (+33 designer, +4 autori, +50 prodotti, +22 aziende, 81 immagini), Royal System.

---

## 7. Filtri "Mostre e luoghi"

- **Dati:** in `src/data/filtri.json`. Si attivano con il link `?filtro=<id>`.
- **Filtri attivi:**
  - `italy-the-new-domestic-landscape` (MoMA 1972, 46 oggetti);
  - `seth-and-mannis-ibiza` (4 oggetti).
- **Resa:** chi è fuori dal filtro diventa trasparente (non grigio). Etichetta del filtro in basso; sezione dedicata nel menu.

---

## 8. Account utenti (Supabase + Resend + Google)

- **Supabase:** progetto `nlmoiynzvbxaijjfutxv`, regione eu-west-1. Lo schema è in `supabase/schema.sql` (rieseguibile).
  - URL e chiave **pubblica** sono in `.env.production`; senza queste variabili il sito funziona senza account.
- **Funzioni:** preferiti (cuore nei pannelli), contributi (con fonte e foto) e punti assegnati solo all'approvazione dell'amministratore.
  - I profili sono privati; dal profilo si può eliminare il proprio account.
  - Jacopo è amministratore e vede la tabella "Iscritti", ordinabile, con ricerca, esportazione CSV ed eliminazione.
- **Email:** via Resend, dal dominio `encyclopedie-visuelle.com`, mittente `accesso@`. I record DNS sono su Aruba: **non sostituire gli MX di Aruba**.
- **Accesso con Google:** attivo e in produzione. Apple è stato escluso per scelta.
- **Privacy:** informativa in italiano e inglese in `public/privacy/`.
- **Regole dell'utente per queste configurazioni:**
  - non scrivere segreti in chat o nei file;
  - fermarsi e chiedere prima di qualsiasi passaggio che richieda pagamenti o verifiche da parte di Google.
- **Sveglia Supabase:** il piano gratuito mette in pausa il progetto dopo 7 giorni senza attività. Per questo `.github/workflows/supabase-sveglia.yml` fa una lettura ogni 3 giorni sulla tabella `regole_punti`, senza segreti. Se fallisce, GitHub manda un'email e il progetto va riattivato a mano dalla dashboard di Supabase.
- **Ancora da fare:** cancellazione dell'account non testata end-to-end (serve un account di prova); `FORMSPREE_ENDPOINT` in `testi.js` è ancora un segnaposto.

---

## 9. SEO, social, Instagram

- **SEO:** `npm run build` esegue anche `scripts/genera-seo.mjs`, che crea pagine statiche per designer, prodotti, aziende e correnti, l'indice "Archivio del design" in `/esplora/`, la sitemap e `robots.txt`. L'immagine OG è `public/og-encyclopedie-visuelle.png` (1200×630).
- **Instagram** (account design.encyclopedievisuelle): ci sono 3 caroselli, Mendini, Sottsass (al centro) e De Lucchi. Ognuno ha la mappa più 2 dettagli ingranditi, formato 4:5, senza didascalie.
  - I file sono in `INSTAGRAM/` e `social/`, non pubblicati nel repo.
  - Perché i caroselli: Instagram riduce le immagini a 1080 px e, con tanto testo, lo zoom col pinch le mostra sgranate. I dettagli ingranditi risolvono il problema.

---

## 10. Come si lavora (preferenze dell'utente)

- **Lingua:** l'utente scrive in italiano, spesso in fretta e con enfasi. Le risposte vanno date in italiano, chiare, senza gergo tecnico.
- **Fare solo quello che chiede, esattamente.**
  - "Solo le etichette" vuol dire solo le etichette.
  - "Lo stesso colore del tasto" vuol dire il valore esatto già usato nel sito.
  - Le soglie vanno legate a stati visivi esistenti (per esempio "quando compare la foto"), non a numeri inventati.
  - Se c'è un dubbio reale, chiedere.
- **Liste di punti:** si affrontano uno alla volta ("punto punto").
- **Scelte piccole e provvisorie su dati non ancora decisi:** decidere e segnalarlo, senza fermarsi a chiedere.
- **Scelte architetturali ampie:** prima mostrare numeri reali, ottenuti con script sui dati veri, poi chiedere.
- **Domande dirette ("perché X?"):** spiegare il meccanismo reale, con numeri verificati sui dati.
- **Nuovi designer e prodotti:** sempre verificati, mai inventati.
- **Flusso di modifica:**
  1. modificare;
  2. verificare nell'**anteprima locale** (`.claude/launch.json`, configurazione "dev", `npx vite --port 5173`);
  3. mandare screenshot;
  4. **pubblicare solo dopo il "Sì, pubblica"** dell'utente.
- **Pubblicare** vuol dire commit su `main` + push + controllo che il workflow "Deploy to GitHub Pages" sia riuscito. Poi dire all'utente di ricaricare la pagina.
- **Messaggi di commit:** in inglese, brevi.

---

## 11. Note tecniche e trappole note

- **Fine riga:** i file usano CRLF. Per patch esatte conviene uno script Node che normalizza a LF, fa una sola sostituzione verificata e rimette CRLF.
- **Lint:** la base attuale è di **21 problemi** (20 errori, 1 avviso) con `npx eslint src/App.jsx`. Dopo una modifica il numero non deve salire.
- **Controlli automatici:**
  - `npm run check:layout` verifica layout in 6 viewport, transizioni di camera e inquadratura della vista Prodotti;
  - `scripts/verifica-*.mjs` contiene gli altri controlli;
  - vanno eseguiti quando cambiano prodotti, aziende, scale o camera.
- **Verifica visiva:** con Playwright funziona (skill `run-design-network`, driver in `.claude/skills/run-design-network/driver.mjs`), e anche con l'anteprima del browser integrato. HANDOFF dice ancora "niente browser automation": **è superato**.
  - Nel pannello del browser lo screenshot è 800×600 per una pagina di 1024×768, quindi le coordinate si moltiplicano per 1,28.
  - Dopo un ricaricamento compare la schermata iniziale: bisogna scegliere un designer.
- **Normalizzazione di Sigma:** Sigma normalizza X e Y sul lato **più lungo** del riquadro dei contenuti. Le formule di centratura scritte a mano sbagliano. Per centrare usare la tecnica a differenze finite (spostare la camera di 0,01 e misurare lo spostamento a schermo), come fanno `centraFn` e `inquadraNodi`.
- **Hit-test:** si fa con geometria pura in JS, non con `isPointInPath`.
- **Due mondi di stato:** il canvas lavora in una chiusura imperativa. Per leggere lo stato React si usa il doppio stato+ref, per esempio `filtroAttivoRef` o `vistaCorrenteRef`.

---

## 12. Storia in breve

| Periodo | Cosa |
|---|---|
| giugno 2026 | Primo grafo, layout diagonale, canvas sovrapposto, pannelli, timeline, ricerca, galleria |
| luglio | Dominio, menu e pagine, italiano/inglese, +67 designer e circa 230 prodotti, correnti ad "ameba", pinch mobile, pipeline immagini, primo HANDOFF |
| agosto–settembre | Vista Aziende, griglia e camera condivise, tarature dello zoom 0/50/100, tassonomia e vista Prodotti, correnti diventate etichette, Playwright |
| ottobre | Grandi lotti di foto con regole rigorose, ampliamento del catalogo (205 designer, 1765 prodotti), inquadratura della vista Prodotti, generatore SEO nel deploy |
| novembre | Prestazioni (cache dello zoom, ciclo che si ferma a riposo, bundle diviso), account Supabase/Google, privacy, nome unico del sito, filtri Mostre e luoghi, atlante WebP, ritratti Mendini/Rossi/De Lucchi |
| dicembre | Instagram a caroselli, sveglia Supabase, zoom "a lavagna", barre ancorate, hover e clic sulle scritte, isolamento dei soli movimenti, "Design" rosso, evidenziatore, prodotti cliccabili solo con la foto |

---

## 13. Rimasto in sospeso

- Didascalie e hashtag per i post Instagram (proposte, mai applicate).
- Modalità immagine per Instagram: colori di sfondo, font e pallini, formati 1080×1080/1350/1920, export PNG. Da decidere se cambia la mappa o solo l'export.
- Formato orizzontale per i post.
- Dove mettere i filtri nell'interfaccia.
- Ritratto di Caccia Dominioni.
- Controllare le viste Aziende e Prodotti dopo le modifiche allo zoom "a lavagna".
- Sei schede dell'ampliamento ancora senza foto: MT49, Bulb, Lightlight, Lockheed Lounge, T1000, Mole.
- Discrepanze di dati da verificare:
  - Quattro Gatti, possibile confusione con 4/4;
  - date di Elettra, Luminator e Monachella;
  - il "Joe" attribuito a Joe Colombo, mentre il Joe della mostra MoMA è il divano di De Pas, D'Urbino, Lomazzi.
- Test end-to-end della cancellazione dell'account. Revoca del token Supabase e della chiave Resend "claude-setup" usati nella configurazione (la chiave di solo invio resta).

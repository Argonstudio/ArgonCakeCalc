# ArgonCakeCalc

[English](README.md) · [Русский](README.ru.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Norsk bokmål](README.nb.md) · [Español](README.es.md) · [Italiano](README.it.md) · [简体中文](README.zh.md) · [日本語](README.ja.md)

**Conosci il costo reale prima di comunicare un prezzo al cliente.**

> **Demo online:** [ArgonCakeCalc](https://argonstudio.github.io/ArgonCakeCalc/)
> **Pagamento della licenza:** [Lava.top](https://app.lava.top/products/fb5da3ad-1643-4d75-94ee-6698831ec056)

ArgonCakeCalc è uno strumento per il calcolo dei costi destinato a pasticceri e professionisti della produzione dolciaria. Crea ricette, gestisci elenchi di ingredienti e materiali, assembla prodotti finiti — comprese torte a più piani con visualizzazione — e calcola costi e profitti. Le ricette e i prodotti possono essere esportati in PDF.

Scegli tu l'importo della licenza. Il prezzo minimo per una licenza perpetua è di **5 USD**. Puoi scaricare e provare gratuitamente l'applicazione completa prima di pagare. Consulta la sezione [Licenza, prova e pagamento](#licenza-prova-e-pagamento).

Non servono registrazione, abbonamento o database cloud. Le tue ricette e i tuoi prezzi rimangono nel browser del tuo dispositivo. L'applicazione funziona localmente, senza installazione e senza connessione Internet.

## Avvio rapido

L'applicazione è composta da un unico file HTML. Non è necessario installare nulla.

1. Apri il [repository ArgonCakeCalc su GitHub](https://github.com/Argonstudio/ArgonCakeCalc) e vai al file [`ArgonCakeCalc.html`](ArgonCakeCalc.html).
2. Nella pagina del file, fai clic sull'icona di download (**Download raw file**) e salva il file in una cartella in cui rimarrà stabilmente.
3. Apri il file salvato con un browser moderno su computer, tablet o smartphone.

Il file contiene l'applicazione, tutte le traduzioni dell'interfaccia, gli stili e i caratteri utilizzati per i PDF. Dopo il download può funzionare senza connessione Internet.

Preferisci non scaricare nulla? Apri il [sito web di ArgonCakeCalc](https://argonstudio.github.io/ArgonCakeCalc/shop/). Con un indirizzo HTTPS stabile, dopo il primo caricamento l'applicazione può anche prepararsi a funzionare offline.

L'interfaccia si apre in inglese. Puoi cambiare lingua direttamente nell'applicazione scegliendo russo, francese, tedesco, norvegese bokmål, spagnolo, italiano, cinese semplificato o giapponese.

Per gli sviluppatori: il programma può essere modificato e ricompilato. Consulta [DEVELOPMENT.md](DEVELOPMENT.md) (solo in inglese). Un assistente di programmazione basato sull'IA può aiutarti a esplorare il codice e apportare modifiche.

> [!WARNING]
> **I dati vengono salvati nel browser, non nel file HTML.** Se sposti o rinomini il file, cambi browser, cancelli i dati del browser o usi la navigazione privata, potresti perdere l'accesso alle ricette e ai prezzi. Conserva il file sempre nello stesso posto, aprilo con lo stesso browser ed esporta regolarmente una copia di sicurezza JSON.

## Funzioni dell'applicazione

- **Materiali.** Gestisci un catalogo di ingredienti, decorazioni, imballaggi e materiali di consumo. Indica prezzo e quantità della confezione, unità, categoria e, se necessario, densità. Sono supportati grammi, chilogrammi, millilitri e litri. La conversione tra massa e volume avviene solo quando la densità è nota; i pezzi non vengono convertiti automaticamente in peso.
- **Ricette e componenti.** Crea ricette con resa, perdite di preparazione, istruzioni e ingredienti. Un componente può essere un materiale o un'altra ricetta. Le ricette nidificate vengono scomposte nei materiali di base e i componenti ripetuti vengono riuniti in una lista della spesa. Ricette e prodotti dipendenti vengono ricalcolati quando cambia il prezzo di un materiale.
- **Costruttore di prodotti.** Assembla prodotti con basi, farciture, creme, bagne, coperture, decorazioni e confezioni. Salva i prodotti, duplicali come modelli e confronta i prezzi di vendita.
- **Costo completo.** Aggiungi manodopera, elettricità, consegna, confezioni, altre spese e una riserva per le perdite. Imposta ricarico, margine obiettivo e, se necessario, profitto minimo. Nel costo viene conteggiata solo la parte della confezione effettivamente utilizzata.
- **Ridimensionamento.** Ricalcola una ricetta per la resa desiderata o per diametro e altezza di una torta rotonda. Ogni ingrediente può essere scalato proporzionalmente, in base alla superficie, mantenuto fisso o arrotondato a pezzi interi. La geometria è una stima ausiliaria, non un calcolo tecnico di resistenza o sicurezza alimentare.
- **PDF, lista della spesa e backup.** Esporta un PDF con ingredienti, materie prime, istruzioni, costo, prezzo consigliato e dimensioni. Scarica una lista della spesa e salva un backup JSON completo.

## Il tuo primo calcolo

Al primo avvio puoi iniziare con uno spazio di lavoro vuoto oppure caricare una demo fittizia. I prezzi della demo sono esempi e non rappresentano i prezzi reali di mercato.

1. Inserisci i prezzi di acquisto che paghi realmente.
2. Crea una ricetta e indica resa e perdite.
3. Assembla un prodotto e imposta le dimensioni o il numero di porzioni.
4. Aggiungi manodopera, elettricità, confezioni e altre spese.
5. Confronta il prezzo di vendita calcolato con il ricarico e con il margine obiettivo.
6. Esporta un PDF e una lista della spesa, quindi salva un backup JSON.

## Come vengono calcolati i prezzi

- Resa dopo le perdite = resa inserita × percentuale rimanente dopo le perdite.
- Prezzo con ricarico = costo completo × (1 + ricarico % ÷ 100).
- Prezzo con margine obiettivo = costo completo ÷ (1 − margine % ÷ 100).
- Il prezzo consigliato viene arrotondato per eccesso in base alla precisione della valuta selezionata.
- I risultati intermedi non vengono arrotondati in anticipo.
- Le ricette nidificate vengono scomposte nelle quantità dei materiali di base.
- Nell'elenco della spesa le confezioni vengono arrotondate per eccesso; nel costo viene conteggiata solo la frazione effettivamente utilizzata.
- La scelta della valuta modifica solo il simbolo e la precisione. Non viene eseguita alcuna conversione al tasso di cambio.

Le formule e le ipotesi sono descritte nelle [regole di calcolo](docs/CALCULATIONS.md).

## I tuoi dati e le copie di sicurezza

Materiali, ricette, prodotti e impostazioni vengono salvati nell'IndexedDB del browser, separatamente per ogni indirizzo del sito o posizione del file. La lingua dell'interfaccia viene salvata in una piccola impostazione locale. Non ci sono account, analisi, sincronizzazione cloud nascosta né database delle ricette su un server. Nulla viene inviato senza una tua azione.

Esporta regolarmente copie JSON e fallo sempre prima di spostare o rinominare il file HTML. La cancellazione dei dati del browser, la navigazione privata, la modifica dell'indirizzo del sito, lo spostamento del file o la perdita del dispositivo possono rendere inaccessibile il database locale. Per l'uso regolare è più affidabile un indirizzo HTTPS stabile. L'archiviazione persistente del browser non sostituisce un backup.

## Limitazioni

I PDF vengono creati sul tuo dispositivo, senza finestra di stampa e senza invio a un server. Sono supportati i caratteri latini, cirillici, cinesi e giapponesi. I caratteri per cinese e giapponese aumentano le dimensioni del file dell'applicazione. Emoji non supportati e caratteri rari possono apparire come `?` nei PDF.

L'applicazione non include gestione del magazzino, modulo fiscale, conversione delle valute, gestione degli ordini, account cloud, sincronizzazione tra dispositivi o calcoli tecnici sulla sicurezza strutturale della torta. Verifica personalmente i risultati prima di utilizzarli nella produzione o di comunicare un prezzo a un cliente.

## Licenza, prova e pagamento

ArgonCakeCalc è distribuito con la **ArgonCakeCalc Commercial Source-Available License, versione 1.1**. Il codice sorgente è accessibile pubblicamente per la consultazione, ma la sua visibilità non concede il diritto di ridistribuire, trasferire o pubblicare versioni modificate per terzi. Puoi modificare il programma per uso personale.

Prima di pagare, puoi scaricare e utilizzare gratuitamente l'applicazione completa per **un (1) mese**, così da valutarne le funzionalità e l'idoneità alle tue esigenze. L'applicazione è disponibile immediatamente; non sono richiesti una chiave di attivazione o la conferma di un account.

Dopo il pagamento andato a buon fine, la licenza non esclusiva si considera concessa immediatamente. Scegli tu l'importo della licenza, a partire da **5 USD**. Il fornitore del pagamento può mostrare l'importo in un'altra valuta: controlla l'importo visualizzato prima di confermare.

L'importo scelto è considerato intenzionale e non viene rimborsato solo perché cambi idea o smetti di utilizzare il programma. Dopo la concessione della licenza, un rimborso viene preso in considerazione solo in caso di addebito duplicato, errore tecnico del sistema di pagamento o altro caso espressamente previsto dalla legge applicabile. Invia la richiesta a `voit.ne@gmail.com`, indicando data del pagamento, importo, e-mail del pagatore e riferimento di pagamento fornito da Lava.top.

Il programma viene fornito **«COSÌ COM'È» (AS IS)**. Lo sviluppatore non garantisce che soddisfi aspettative specifiche, processi aziendali o lo scopo previsto dall'utente e, nella massima misura consentita dalla legge, non è responsabile di danni all'attività, ai ricavi, ai profitti, ai dati, alla reputazione o alle operazioni. L'utente è responsabile della verifica del programma e della decisione sulla sua idoneità.

Leggi [LICENSE](LICENSE), [NOTICE](NOTICE), [ADDITIONAL_TERMS.md](ADDITIONAL_TERMS.md) e le [licenze dei componenti di terze parti](THIRD_PARTY.md).

## Venditore e assistenza

- **Venditore / titolare dei diritti:** Ivan Voitkov
- **Prodotto software:** ArgonCakeCalc
- **Oggetto del pagamento:** concessione del diritto non esclusivo di utilizzare il programma con licenza commerciale
- **Assistenza e richieste:** `voit.ne@gmail.com`
- **Pagina di pagamento:** [Lava.top](https://app.lava.top/products/fb5da3ad-1643-4d75-94ee-6698831ec056)
- **Sito del servizio:** https://argonstudio.github.io/ArgonCakeCalc/shop/

Il pagamento è un corrispettivo per la licenza, non una donazione. La pagina di pagamento è ospitata da Lava.top; le condizioni complete sono riportate in [LICENSE](LICENSE).

## Autore

**Ivan Voitkov** · [sito dell’autore](https://argon-studio.ru/) · [GitHub](https://github.com/Argonstudio) · [repository del progetto](https://github.com/Argonstudio/ArgonCakeCalc)

ChatGPT (OpenAI) è coautore. Ringrazio gli sviluppatori di questo straordinario strumento.

# Livelli vettoriali
<!-- id: stereosat.panel.layers.vectors -->
<!-- origen: 19ab2cf6e5f1974560ec0dd4f6ee47007dfc3c07 -->

StereoSat disegna sulla coppia stereoscopica le geometrie di un GeoPackage (file `.gpkg`). StereoSat
non modifica il file. Nel [pannello «Livelli»](panel-capas.md), ogni file è un nodo di un albero e ogni tabella
di geometrie del file è un livello all'interno di quel nodo. Puoi caricare più file contemporaneamente.

## Caricare un GeoPackage

1. Premi «Aggiungi file…» nel pannello «Livelli».
2. Seleziona il file `.gpkg`. Puoi selezionare contemporaneamente immagini, modelli digitali delle superfici e
   GeoPackage.
3. Premi «Apri» nella finestra di selezione dei file.

StereoSat aggiunge al pannello un nodo chiuso con il nome del file. Per vedere i suoi livelli, premi la freccia del nodo.
StereoSat carica tutti i livelli del file, senza chiedere quali. I primi 20 vengono mostrati e gli altri
rimangono nascosti; per visualizzarli, seleziona la loro casella di controllo o premi «Tutti» (vedi
[Cercare livelli e mostrarli o nasconderli tutti insieme](#cercare-livelli-e-mostrarli-o-nasconderli-tutti-insieme)). Un
file che ha già livelli nel pannello non viene caricato di nuovo. Senza una coppia aperta, i livelli vengono caricati ma non
disegnati.

StereoSat disegna punti, linee e contorni di poligoni. Non disegna il riempimento dei poligoni. Omette le
curve, le superfici curve, i triangoli e le reti irregolari di triangoli.

Ogni livello deve avere un sistema di riferimento delle coordinate (SRC) supportato da StereoSat. StereoSat non carica i
livelli privi di un SRC supportato e mostra la finestra di dialogo «Impossibile caricare i vettori» con il motivo.

## Da dove proviene la quota di ogni punto

Per disegnare un punto in stereo, StereoSat deve conoscerne la quota. La quota proviene dal file (coordinata Z) o
dal terreno.

| Il file | Quota usata da StereoSat |
|---|---|
| Ha Z e dichiara che sono quote ellissoidiche (misurate rispetto all'ellissoide) | La Z del file |
| Ha Z e dichiara che sono quote EGM2008 (riferite al geoide del modello gravitazionale terrestre del 2008) | La Z del file |
| Ha Z e non dichiara il sistema verticale | Quella che scegli nella finestra di dialogo «Quali quote contiene questo file?»: la Z del file o la quota del terreno |
| Non ha Z, oppure non dichiara il sistema verticale e tutte le Z sono 0 | La quota del terreno |
| Dichiara un sistema verticale diverso da quello ellissoidico e da EGM2008 | La quota del terreno; la riga mostra «sistema verticale del file non supportato» |

### File con Z senza sistema verticale

StereoSat mostra una volta per file la finestra di dialogo «Quali quote contiene questo file?». Scegli una risposta e
premi «OK». Se premi «Annulla», StereoSat non carica alcun livello del file.

| Risposta | Quando sceglierla |
|---|---|
| «Quote ellissoidiche» (selezionata all'apertura della finestra di dialogo) | Le Z sono misurate rispetto all'ellissoide, come le quote dei coefficienti polinomiali razionali (RPC) delle immagini o quelle di un ricevitore GNSS (navigazione satellitare) senza correzione del geoide |
| «Quote sul livello del mare (EGM2008)» | Le Z sono quote sul livello del mare, come quelle delle mappe |
| «Ignora le quote del file: usa quelle del terreno» | Non conosci il sistema delle Z, oppure le Z non sono affidabili |

### Cambiare le quote di un livello

1. Fai clic con il pulsante destro sulla riga del livello.
2. Seleziona «Quote».
3. Scegli «Dal file: ellissoidiche», «Dal file: EGM2008» o «Dal terreno». Le prime due opzioni non
   compaiono per un livello senza Z, né per un livello senza sistema verticale con tutte le Z a 0.

Per le quote EGM2008 è necessaria la griglia del geoide (933 MB). Se la griglia non è stata scaricata, StereoSat
mostra la finestra di dialogo «Griglia del geoide EGM2008 non scaricata», che propone di scaricarla. Puoi scaricare la griglia anche
nella sezione [«Geoide»](configuracion/geoide.md) delle impostazioni.

### Quote del terreno

Quando un livello usa le quote del terreno, StereoSat calcola la quota di ogni punto così:

1. Prende la quota dal primo [modello digitale delle superfici](modelos-digitales-de-superficies.md) (DSM, una
   griglia di quote) caricato che dispone di una quota in quel punto.
2. Dove nessun DSM dispone di una quota, la calcola per correlazione, cioè cercando lo stesso dettaglio del
   terreno nelle due immagini.

La correlazione può richiedere diversi minuti. Il livello compare una parte alla volta e la riga mostra un cerchio che si riempie con
l'avanzamento. Se lasci fermo il puntatore sul cerchio, viene mostrata la percentuale.
StereoSat calcola un livello alla volta; quelli in attesa mostrano «in attesa di calcolare le quote…».
Per usare le quote di un DSM senza attendere la correlazione, carica un DSM della zona: StereoSat usa le sue
quote. Dove non riesce a ottenere alcuna quota, la linea rimane interrotta.

All'inizio della correlazione, StereoSat mostra al massimo una volta per file caricato l'avviso «Calcolo
delle quote dei vettori»:

> StereoSat sta calcolando, a partire dalle due immagini, le quote di «nome del file» che nessun DSM caricato fornisce. I vettori appaiono gradualmente. Se carichi un DSM della zona, StereoSat usa le sue quote.

Chiudi l'avviso con «×».

## Cercare livelli e mostrarli o nasconderli tutti insieme

Sopra l'elenco dei livelli ci sono una casella di ricerca e due pulsanti:

| Elemento | Azione |
|---|---|
| «Cerca livelli» | Lascia nell'elenco solo i livelli il cui nome contiene il testo che scrivi, senza distinguere tra maiuscole e minuscole né tra lettere accentate e non accentate, e apre i nodi dei file che contengono quei livelli. Non mostra né nasconde alcun livello nell'immagine |
| «Tutti» | Seleziona le caselle di tutti i livelli presenti nell'elenco, anche quelli dei file con il nodo chiuso, e le caselle dei rispettivi file |
| «Nessuno» | Deseleziona le caselle di tutti i livelli presenti nell'elenco. Non modifica le caselle dei file |

«Tutti» e «Nessuno» non modificano la visibilità dei livelli esclusi dall'elenco dalla ricerca. Ad esempio, per visualizzare
solo le curve di livello:

1. Cancella il testo di «Cerca livelli» e premi «Nessuno».
2. Scrivi in «Cerca livelli» una parte del nome dei livelli delle curve di livello, come `curva`.
3. Premi «Tutti».

Per visualizzare di nuovo l'elenco completo, cancella il testo della casella. Ogni nodo torna aperto o chiuso, come
prima della ricerca.

## Riga di un file

I file compaiono sotto le immagini e sopra i DSM, nell'ordine di caricamento.

| Elemento | Azione |
|---|---|
| Freccia | Apre o chiude il nodo per mostrare o nascondere l'elenco dei suoi livelli |
| Casella di controllo («Mostra o nascondi i livelli spuntati di questo file») | Mostra o nasconde nell'immagine i livelli del file che hanno la casella selezionata. Non modifica le caselle dei livelli |
| Nome | Nome del file. Se lasci fermo il puntatore sul nome, StereoSat mostra il percorso del file |
| Stato | Numero di livelli con la casella selezionata e, se un livello visibile non può essere disegnato, il motivo o il numero di livelli con avvisi |
| Cerchio | Avanzamento del calcolo dei livelli visibili del file. Ruota finché l'avanzamento è allo 0 % e si riempie a partire dall'1 %. Scompare al termine del calcolo |
| «×» («Rimuovi file») | Rimuove il file dal pannello; non lo elimina dal disco |
| Menu contestuale: «Zoom estensioni» | Adatta la vista ai livelli visibili del file che sono stati calcolati e hanno almeno una parte all'interno della coppia |
| Menu contestuale: «Mostra tutti i livelli di questo file» | Seleziona le caselle di tutti i livelli del file e la casella del file |
| Menu contestuale: «Nascondi tutti i livelli di questo file» | Deseleziona le caselle di tutti i livelli del file |
| Menu contestuale: «Rimuovi tutti i livelli di questo file» | Rimuove il file dal pannello, come «×» |
| Menu contestuale: «Proprietà…» | Apre la finestra di dialogo delle proprietà del file (vedi [Proprietà di un file o di un livello](#proprietà-di-un-file-o-di-un-livello)) |
| Doppio clic sulla riga | Esegue «Zoom estensioni» |

## Riga di un livello

Perché StereoSat disegni un livello, devono essere selezionate sia la casella del livello sia quella del file. Il primo livello dell'elenco viene disegnato
sopra gli altri.

| Elemento | Azione |
|---|---|
| Casella di controllo («Mostra o nascondi il livello») | Mostra o nasconde il livello; il livello rimane caricato |
| Riquadro del colore («Colore del livello») | Apre il selettore del colore |
| Nome | Nome della tabella del GeoPackage. Se lasci fermo il puntatore sul nome, StereoSat mostra il percorso del file, l'SRC, il numero di elementi e quello dei vertici senza quota. Se StereoSat ha scelto tra più trasformazioni di datum (sistema geodetico di riferimento), mostra anche quella scelta |
| Stato | Numero di elementi, SRC, tipo di quote e, se il livello non viene disegnato, il motivo |
| Cerchio | Ruota mentre la lettura o il calcolo del livello è in attesa o StereoSat lo legge, e si riempie con l'avanzamento del calcolo. Scompare quando StereoSat termina di calcolare il livello. Un livello con la casella deselezionata la cui lettura o il cui calcolo è in attesa non ha il cerchio |
| «×» («Rimuovi livello») | Rimuove il livello; non elimina il file |
| Menu contestuale: «Zoom al livello» | Adatta la vista al livello; è abilitato quando il livello è stato calcolato e almeno una sua parte si trova all'interno della coppia |
| Menu contestuale: «Vai alla prima geometria di questo livello» | Posiziona il cursore sulla prima geometria del livello, nell'ordine del file, che StereoSat disegna all'interno di entrambe le immagini della coppia. Non modifica la scala |
| Menu contestuale: «Vai all'ultima geometria di questo livello» | Posiziona il cursore sull'ultima geometria del livello, nell'ordine del file, che StereoSat disegna all'interno di entrambe le immagini della coppia. Non modifica la scala |
| Menu contestuale: «Colore…» | Apre il selettore del colore |
| Menu contestuale: «Quote» | Sceglie da dove provengono le quote usate per disegnare il livello |
| Menu contestuale: «Proprietà…» | Apre la finestra di dialogo delle proprietà del livello |
| Doppio clic sulla riga | Esegue «Zoom al livello» |

«Vai alla prima geometria di questo livello» e «Vai all'ultima geometria di questo livello» sono abilitate quando il livello è stato
calcolato, comprese le quote per correlazione se necessarie, e almeno una sua parte si trova all'interno della coppia. StereoSat omette le geometrie che non
hanno quota, perché non le disegna.

Alla chiusura di StereoSat, il programma non salva la visibilità, il colore né l'opzione delle quote scelta per ciascun livello.

## Proprietà di un file o di un livello

1. Fai clic con il pulsante destro sulla riga del file o del livello.
2. Seleziona «Proprietà…».

La finestra di dialogo mostra:

- il percorso del file;
- l'SRC;
- il numero di elementi e quante geometrie sono punti, linee o poligoni;
- il tipo di quote usate da StereoSat;
- le coordinate minime e massime di X, Y e Z delle geometrie del file o del livello. Se l'SRC è geografico, la finestra di dialogo mostra
  la longitudine e la latitudine in gradi.

Per un file, la finestra di dialogo mostra anche il numero di livelli e quanti hanno la casella selezionata. Se i livelli usano più SRC, la finestra di dialogo
mostra le coordinate minime e massime di ogni SRC separatamente.

StereoSat legge l'intero file per calcolare le coordinate minime e massime. Se il file è grande, la finestra di dialogo
mostra «Lettura del file…» finché StereoSat non termina di leggerlo. Puoi chiudere la finestra di dialogo senza attendere.

## Colore e spessore

StereoSat ricava il colore, lo spessore della linea e la dimensione del punto dallo stile predefinito che il GeoPackage
memorizza per il livello (tabella `layer_styles`, in formato SLD, Styled Layer Descriptor). Se il file non indica
un colore, StereoSat ne assegna uno tra cinque colori. Se il file non indica lo spessore o la dimensione in pixel,
StereoSat usa linee di 2 pixel e punti di 7 pixel. Lo spessore della linea va da 1 a 10 pixel e la dimensione
del punto da 3 a 32 pixel, estremi inclusi.

Per cambiare il colore, premi il riquadro del colore della riga e scegline un altro. Lo spessore non può essere modificato in
StereoSat.

Con la disposizione «Anaglifo», StereoSat disegna per l'occhio sinistro le componenti rossa e verde del colore
e per l'occhio destro le componenti verde e blu. Un rosso puro viene disegnato solo per l'occhio sinistro e un
blu puro solo per il destro. Il bianco viene disegnato per entrambi gli occhi.

## Se il livello non è visibile

Controlla che siano selezionate sia la casella del livello sia quella del file e leggi lo stato della riga del livello. Se il
livello non è nell'elenco, apri il nodo del file e cancella il testo di «Cerca livelli».

| Stato della riga | Causa | Soluzione |
|---|---|---|
| «richiede una coppia stereoscopica» | Non è aperta alcuna coppia | Apri una coppia (vedi [Pannello «Livelli»](panel-capas.md)) |
| «in attesa…», «in attesa di calcolare le quote…» o un cerchio di avanzamento | StereoSat non ha terminato di leggere o calcolare il livello | Attendi |
| «fuori dalla coppia» | Il livello non ha geometrie nella zona delle immagini | Apri una coppia della zona del livello, oppure controlla l'SRC del file |
| «nessuna quota: carica un DSM» | Il livello richiede quote del terreno e StereoSat non riesce a ottenerle | Carica un DSM della zona |
| «quote incompatibili con la coppia» | StereoSat non riesce a convertire le quote nel sistema verticale della coppia | Scegli «Dal terreno» in «Quote» |
| «griglia non scaricata» | Il livello usa quote EGM2008 e manca la griglia del geoide | Scarica la griglia in [«Geoide»](configuracion/geoide.md) |
| «impossibile calcolare» | Il calcolo del livello non è riuscito | Lascia fermo il puntatore sulla riga per leggere i dettagli |
| «non disegnato: limite di vettori raggiunto» | I livelli visibili superano il numero massimo di segmenti che StereoSat disegna | Nascondi o rimuovi altri livelli |

La riga può mostrare anche «disegno parziale: limite di vettori raggiunto», «disegno parziale: memoria
grafica insufficiente», «N elementi omessi» (geometrie che StereoSat non riesce a leggere o non supporta) e
«N vertici senza quota».

I problemi del file non compaiono nella riga, ma nella finestra di dialogo «Impossibile caricare i vettori»:

| Motivo nella finestra di dialogo | Soluzione |
|---|---|
| «è bloccato da un altro programma» | Chiudi quel programma o attendi che il programma rilasci il blocco sul file, poi aggiungi di nuovo il file |
| «il sistema di riferimento delle coordinate non è definito» | Assegna un SRC al livello con il programma che ha creato il file |
| «il sistema di riferimento delle coordinate non è supportato» | Converti il livello in un SRC supportato da StereoSat |
| «non è un GeoPackage», «Impossibile aprire … come GeoPackage» o «Impossibile leggere il GeoPackage» | Controlla che il file sia un GeoPackage e che tu abbia l'autorizzazione per leggerlo |
| «non ha livelli vettoriali» | Scegli un file con tabelle di geometrie |

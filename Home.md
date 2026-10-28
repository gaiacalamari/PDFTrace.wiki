<html><body>
<!--StartFragment--><h1 dir="ltr">PDFTrace – sviluppo e funzionalità</h1>

<p dir="ltr">PDFTrace è uno strumento open source sviluppato dal team di Digital Forensic della Defense Tech S.p.A. per supportare l'analisi tecnica e forense di documenti PDF. Il programma è stato progettato con l'obiettivo di fornire all'analista una visione quanto più completa possibile del documento esaminato, prendendo in considerazione non soltanto ciò che è immediatamente visibile durante la normale apertura del file, ma anche la struttura interna, i metadati, le revisioni precedenti, gli elementi grafici e testuali, i contenuti incorporati e le componenti interattive.</p>

<p dir="ltr">Il principio alla base di PDFTrace è quello di trattare il documento come non affidabile. Il file viene quindi aperto in sola lettura e, prima dell'avvio delle attività di analisi, vengono calcolate le relative impronte crittografiche mediante gli algoritmi <strong>MD5</strong>, <strong>SHA-1</strong> e <strong>SHA-256</strong>. PDFTrace non ha lo scopo di stabilire automaticamente se un documento sia autentico o contraffatto. Il suo obiettivo è invece raccogliere e organizzare elementi tecnici osservabili, lasciando all'analista la valutazione del loro significato nel contesto dell'indagine.</p>

<hr>
<h2 dir="ltr">Identificazione e analisi dei metadati</h2>

<p dir="ltr">Una prima fase dell'analisi riguarda l'identificazione del documento e l'acquisizione dei metadati associati al file. PDFTrace esamina sia il tradizionale dizionario <strong>Info</strong> del PDF sia il pacchetto <strong>XMP</strong> (Extensible Metadata Platform), quando presente. Tra le informazioni ricercate rientrano, ad esempio, il titolo del documento, l'autore, l'applicazione utilizzata per la creazione, il software utilizzato per la produzione o modifica, le date di creazione e modifica e gli eventuali campi personalizzati.</p>

<p dir="ltr">Le informazioni provenienti dalle diverse fonti vengono confrontate tra loro. Quando, ad esempio, una determinata informazione risulta diversa nel dizionario Info e nel pacchetto XMP, la discrepanza viene evidenziata all'attenzione dell'analista.</p>

<blockquote dir="ltr">
<p dir="ltr"><strong>Nota:</strong> una differenza tra metadati non deve essere considerata automaticamente una prova di alterazione. I diversi software possono infatti utilizzare modalità differenti per la gestione e l'aggiornamento delle informazioni.</p>

</blockquote>

<hr>
<h2 dir="ltr">Analisi delle revisioni precedenti</h2>

<p dir="ltr">PDFTrace esamina la presenza di revisioni precedenti del documento. Il formato PDF può infatti conservare più versioni dello stesso documento all'interno di un unico file, attraverso meccanismi di aggiornamento incrementale. In questi casi, informazioni presenti nelle versioni precedenti possono non essere più visibili durante la normale apertura del documento, pur rimanendo fisicamente presenti nel file.</p>

<p dir="ltr" style="">PDFTrace ricostruisce le diverse revisioni attraverso l'analisi dei marcatori di fine documento e il troncamento del file nei punti corrispondenti alle versioni precedenti. Per ciascuna revisione vengono quindi analizzate le informazioni disponibili, consentendo il confronto tra lo stato attuale del documento e quelli precedenti. Questa funzionalità può essere particolarmente utile quando si deve comprendere se un documento sia stato sottoposto a successive operazioni di salvataggio o modifica.</p>

<p dir="ltr" style="">L'analisi comprende inoltre:</p>

<ul dir="ltr" style="">
<li>gli identificativi presenti nei trailer del documento;</li>
<li>la versione dichiarata del formato PDF;</li>
<li>lo stato di cifratura;</li>
<li>i permessi associati al documento;</li>
<li>le informazioni presenti nelle diverse revisioni.</li>
</ul>

<p dir="ltr" style="">Questi elementi contribuiscono a definire un quadro complessivo delle caratteristiche tecniche del reperto.</p>

<hr style="">
<h2 dir="ltr" style="">Struttura interna del PDF</h2>

<p dir="ltr" style="">Una delle caratteristiche principali di PDFTrace è la possibilità di analizzare direttamente la struttura binaria del file. L'analisi viene eseguita a livello di byte e, proprio per questo motivo, può fornire informazioni anche quando il documento presenta anomalie, danneggiamenti, informazioni incomplete o strutture non conformi alle modalità normalmente utilizzate dai software di produzione. PDFTrace individua e analizza, tra gli altri elementi:</p>

<ul dir="ltr" style="">
<li>la posizione dell'intestazione del documento;</li>
<li>il numero delle revisioni;</li>
<li>le tabelle e gli stream di cross-reference;</li>
<li>i trailer;</li>
<li>gli oggetti ridefiniti nelle revisioni successive;</li>
<li>i dati presenti oltre la fine dichiarata del documento;</li>
<li>eventuali commenti o informazioni lasciate dai software di produzione.</li>
</ul>

<p dir="ltr" style="">A questa analisi si aggiunge un inventario degli oggetti PDF ottenuto attraverso la libreria <strong>pikepdf</strong>. Gli oggetti e gli stream vengono classificati in funzione della loro tipologia e dei filtri di compressione utilizzati. Particolare attenzione viene riservata anche agli stream che non possono essere correttamente decodificati. La loro presenza viene comunque registrata, poiché l'impossibilità di interpretarli può costituire un elemento utile per successive attività di approfondimento.</p>

<h3 dir="ltr" style="">Contenuti non visibili</h3>

<p dir="ltr" style="">L'analisi strutturale prende in considerazione anche elementi che possono non essere evidenti durante la normale consultazione del documento. Tra questi rientrano:</p>

<ul dir="ltr" style="">
<li>contenuti che possono essere esclusi dalla visualizzazione predefinita;</li>
<li>miniature delle pagine;</li>
<li>dati privati prodotti dai software di editing;</li>
<li>segnalibri;</li>
<li>etichette delle pagine;</li>
<li>informazioni relative agli Output Intent utilizzati, ad esempio, nei documenti PDF/A e PDF/X.</li>
</ul>

<hr style="">
<h2 dir="ltr" style="">Analisi dei caratteri tipografici</h2>

<p dir="ltr" style="">I caratteri tipografici utilizzati all'interno di un documento possono fornire informazioni aggiuntive rispetto a quelle presenti nei normali metadati. Per ogni font individuato PDFTrace registra il tipo, la codifica, lo stato di incorporazione e l'eventuale presenza di un sottoinsieme del carattere. Quando il programma dei caratteri è incorporato nel PDF, vengono inoltre analizzate le informazioni disponibili all'interno del font, tra cui:</p>

<ul dir="ltr" style="">
<li>nome e famiglia del carattere;</li>
<li>versione;</li>
<li>produttore;</li>
<li>informazioni relative a copyright e licenza;</li>
<li>numero di glifi;</li>
<li>copertura Unicode.</li>
</ul>

<p dir="ltr" style="">Quando tali informazioni sono disponibili, vengono estratte anche le date di creazione e modifica registrate dal produttore del font.</p>

<h3 dir="ltr" style="">Info temporali nei font</h3>

<p dir="ltr" style="">Le date associate ai font possono rappresentare una fonte indipendente di informazioni temporali. La data di costruzione più recente rilevata tra i font incorporati può essere utilizzata come <strong>limite temporale inferiore</strong> rispetto alla generazione del documento: un PDF che incorpora un determinato font non può, in linea generale, essere stato generato prima che quel font fosse disponibile nella versione incorporata. Questa informazione viene confrontata con le date dichiarate nei metadati del PDF.</p>

<p dir="ltr" style="">PDFTrace indica inoltre le pagine nelle quali ciascun font viene effettivamente utilizzato e la quantità di testo associata a ciascun utilizzo.</p>

<hr style="">
<h2 dir="ltr" style="">Analisi delle immagini incorporate</h2>

<p dir="ltr" style="">Le immagini contenute nel documento vengono censite individualmente. Per ciascuna immagine PDFTrace registra, quando disponibile:</p>

<ul dir="ltr" style="">
<li>la pagina nella quale compare;</li>
<li>l'oggetto PDF che la contiene;</li>
<li>dimensioni e risoluzione;</li>
<li>info sul colore;</li>
<li>modalità di codifica;</li>
<li>eventuale filtro di compressione.</li>
</ul>

<p dir="ltr" style="">Le immagini possono essere visualizzate in anteprima oppure estratte per ulteriori analisi.</p>

<h3 dir="ltr" style="">Metadati delle immagini</h3>

<p dir="ltr" style="">L'analisi non si limita alle caratteristiche dell'oggetto PDF. Quando presenti, vengono esaminati anche i metadati conservati all'interno dell'immagine. Questi dati possono, in alcuni casi, sopravvivere all'inserimento dell'immagine nel PDF e fornire informazioni aggiuntive sul contenuto originale. Tra le informazioni ricercate rientrano:</p>

<ul dir="ltr" style="">
<li>dati EXIF;</li>
<li>dispositivo utilizzato per l'acquisizione;</li>
<li>software utilizzato per l'elaborazione;</li>
<li>date di acquisizione;</li>
<li>coordinate GPS, quando presenti;</li>
<li>pacchetti XMP;</li>
<li>informazioni IPTC;</li>
<li>info sul colore.</li>
</ul>

<p dir="ltr" style="">Per le immagini JPEG viene inoltre effettuata una stima della qualità di compressione. PDFTrace verifica anche il riutilizzo delle stesse immagini in più pagine e la presenza di dati identici memorizzati all'interno di oggetti PDF distinti. Queste caratteristiche possono essere compatibili con operazioni di copia, duplicazione o riutilizzo di contenuti.</p>

<hr style="">
<h2 dir="ltr" style="">Analisi del testo e della grafica</h2>

<p dir="ltr" style="">PDFTrace analizza il contenuto testuale pagina per pagina, mantenendo le coordinate di posizione dei singoli elementi. Per ciascuna pagina vengono rilevate informazioni quali:</p>

<ul dir="ltr" style="">
<li>numero di caratteri;</li>
<li>numero di parole;</li>
<li>numero di righe;</li>
<li>elementi lineari;</li>
<li>rettangoli;</li>
<li>curve;</li>
<li>immagini;</li>
<li>annotazioni;</li>
<li>dimensioni della pagina;</li>
<li>riquadri che ne definiscono le diverse aree.</li>
</ul>

<p dir="ltr" style="">Una specifica rappresentazione grafica permette di visualizzare la pagina e sovrapporre i riquadri corrispondenti agli elementi individuati dal programma.</p>

<h3 dir="ltr" style="">OCR</h3>

<p dir="ltr" style="">L'implementazione del riconoscimento ottico dei caratteri (OCR) si basa su <strong>Tesseract</strong>. Le pagine composte da sole immagini vengono sottoposte a riconoscimento e quindi rese analizzabili come le altre. PDFTrace divide il testo OCRizzato visibile da quello nascosto all'interno delle pagine analizzate.</p>

<h3 dir="ltr" style="">Contenuti potenzialmente nascosti</h3>

<p dir="ltr" style="">PDFTrace esegue controlli specifici sul livello testuale alla ricerca di contenuti che risultano fisicamente presenti nel file ma che possono non essere immediatamente percepibili dall'utente. Tra i casi ricercati rientrano:</p>

<ul dir="ltr" style="">
<li>testo di colore bianco o con caratteristiche tali da renderlo difficilmente visibile;</li>
<li>testo di dimensioni inferiori a un punto;</li>
<li>testo posizionato al di fuori dell'area normalmente visibile della pagina;</li>
<li>testo sovrapposto ad altro testo nella stessa posizione;</li>
<li>testo coperto da forme grafiche scure;</li>
<li>brevi sequenze di testo caratterizzate da font, dimensioni o altre proprietà differenti rispetto al resto della riga.</li>
</ul>

<p dir="ltr" style="">L'ultimo caso può, ad esempio, evidenziare una variazione di un importo o di un nominativo.</p>

<hr style="">
<h2 dir="ltr" style="">Contenuti interattivi</h2>

<p dir="ltr" style="">PDFTrace esamina anche gli elementi interattivi presenti nel documento <strong>senza eseguirne il contenuto</strong>. Vengono censite le annotazioni e, quando disponibili, le relative informazioni temporali e l'autore. Sono inoltre individuati i collegamenti ipertestuali, le azioni automatiche associate all'apertura del documento e agli eventi relativi a pagine e campi, nonché i campi dei moduli e i relativi valori.</p>

<h3 dir="ltr" style="">Codice nel PDF</h3>

<p dir="ltr" style="">Gli eventuali programmi JavaScript incorporati nel PDF vengono estratti esclusivamente come testo. Il codice non viene interpretato né eseguito. Per ogni elemento individuato viene inoltre calcolato il valore di hash.</p>

<h3 dir="ltr" style="">Allegati incorporati</h3>

<p dir="ltr" style="">Gli allegati presenti all'interno del PDF vengono censiti riportando, quando disponibili:</p>

<ul dir="ltr" style="">
<li>nome;</li>
<li>descrizione;</li>
<li>dimensione;</li>
<li>date dichiarate;</li>
<li>impronta SHA-256.</li>
</ul>

<p dir="ltr" style="">Gli allegati possono essere esportati per una successiva analisi.</p>

<hr style="">
<h2 dir="ltr" style="">Analisi delle firme digitali</h2>

<p dir="ltr" style="">Le firme digitali vengono esaminate principalmente dal punto di vista strutturale. Per ciascuna firma PDFTrace acquisisce, quando disponibile:</p>

<ul dir="ltr" style="">
<li>data dichiarata della firma;</li>
<li>firmatario;</li>
<li>motivazione;</li>
<li>località;</li>
<li>certificati associati.</li>
</ul>

<p dir="ltr" style="">Un elemento particolarmente rilevante è l'analisi dell'<strong>intervallo di byte coperto dalla firma</strong> (ByteRange). PDFTrace verifica, infatti, se la firma copre l'intero contenuto del file oppure se il documento contiene dati aggiunti successivamente alla porzione sottoscritta. Questa informazione permette di individuare la presenza di aggiornamenti successivi alla firma.</p>

<hr style="">
<h2 dir="ltr" style="">Parser indipendenti</h2>

<p dir="ltr" style="">Per ridurre la dipendenza dalle modalità di interpretazione di un singolo software, PDFTrace utilizza più motori di analisi indipendenti. Quando due parser producono risultati differenti, la discrepanza viene registrata come elemento di interesse. Una differenza di questo tipo può essere associata, ad esempio, a:</p>

<ul dir="ltr" style="">
<li>strutture PDF ambigue;</li>
<li>dati danneggiati;</li>
<li>strutture non standard;</li>
<li>modalità differenti di interpretazione del formato;</li>
<li>documenti costruiti in modo tale da produrre risultati differenti a seconda del software utilizzato.</li>
</ul>

<p dir="ltr" style="">Il confronto tra parser costituisce quindi un ulteriore meccanismo di controllo della coerenza del file.</p>

<hr style="">
<h2 dir="ltr" style="">Cronologia degli eventi</h2>

<p dir="ltr" style="">Le informazioni temporali provenienti dalle diverse componenti del documento vengono raccolte in un'unica cronologia. Ogni data viene associata alla relativa fonte, al tipo di evento e alla spiegazione dell'informazione riportata.</p>

<p dir="ltr" style="">Dalla schermata <strong>Timeline</strong> è possibile esportare la cronologia degli eventi in <strong>CSV</strong> o <strong>JSON</strong>, formati che possono essere caricati su piattaforme open source di timeline.</p>

<hr style="">
<h2 dir="ltr" style="">Risultati ed esportazione</h2>

<p dir="ltr" style="">Al termine dell'analisi è possibile visualizzare i risultati direttamente nell'interfaccia del programma.</p>

<p dir="ltr" style="">Il report contenente i risultati delle analisi può essere esportato in diversi formati:</p>

<div dir="ltr" style="">

Formato | Utilizzo
-- | --
JSON | Integrazione con altri sistemi
CSV | Consultazione ed elaborazione tabellare
Markdown | Rappresentazione testuale facilmente riutilizzabile
HTML | Report completo

</div>

<p dir="ltr" style="">Il report HTML non utilizza script né risorse esterne. Tutte le informazioni necessarie alla consultazione vengono quindi mantenute all'interno del documento prodotto.</p><!--EndFragment-->
</body>
</html>
# Novità di Kripta

Ogni versione pubblicata ha qui la sua voce, scritta prima del tag e nello stesso commit. Le più recenti in cima.

## 0.18.0 — 29/12/2026

- **Codici a due fattori** (verifica in due passaggi): nelle voci di accesso e dei siti c'è il campo «Codice a due
  fattori». Lo aggiungi leggendo il codice QR con la fotocamera del telefono (su Android anche da un'immagine),
  incollando l'indirizzo `otpauth://` o scrivendo la chiave che ti mostra il sito; se il valore non va, Kripta ti dice
  perché. Sono gestiti i codici a tempo (TOTP); quelli a contatore (HOTP) e di Steam no.
- Nella scheda della voce vedi il codice di adesso in grande, con i secondi che restano; un tocco lo copia, e gli
  appunti si svuotano da soli come per le password. La chiave resta nascosta: la vedi solo in Modifica, con l'occhio.
- La prima volta che aggiungi un codice, Kripta ti ricorda che chi apre la cassaforte ha sia la password sia il codice.
- I codici a due fattori arrivano anche dai file CSV di Bitwarden, 1Password, KeePassXC, LastPass, Proton Pass e
  Password di Apple, e vanno nel CSV di Kripta (solo se scegli di includere password e codici).
- **Reimportare il CSV di Kripta** non duplica più le voci: se accendi «Sostituisci le voci cambiate» quelle che ci
  sono già si aggiornano con le colonne del file (le altre restano come sono); spento, come parte, si aggiungono come
  voci nuove.
- **Togliere una cassaforte dal dispositivo** non chiede più la password: basta confermare. Se ci sono modifiche non
  ancora sincronizzate, o la cassaforte non si sincronizza, un avviso in rosso ti dice che cosa andrebbe perso per
  sempre.
- **Su Windows** Kripta legge le righe «<<<» dei documenti (carta d'identità, passaporto) anche da una foto o
  un'immagine: il programma di lettura Tesseract è incluso e lavora tutto sul PC.
- Quando aggiungi la **foto di un documento** (dalla fotocamera o da un file), Kripta ne legge anche i dati e
  compila i campi. Mentre legge un'immagine lo vedi scritto, e se non trova niente una finestra ti spiega che cosa sa
  leggere e come fare una foto migliore.
- Le **righe «<<<»** dei documenti si leggono meglio: sul retro della carta d'identità italiana il numero letto con
  lettere e cifre scambiate si corregge, il nome si controlla con il codice fiscale (che viene compilato anche lui), la
  nazionalità letta male si corregge, e sul PC si leggono anche le righe che prima restavano a metà o rovinate dalla
  scritta «ITALIA» che c'è sotto.
- Dal **fronte della carta d'identità italiana** Kripta legge data e luogo di nascita, emissione, scadenza,
  cittadinanza e, se si leggono bene, numero, cognome e nome.
- **Cambia tipo**: in Modifica puoi cambiare il tipo di una voce, per esempio da conto ad accesso. I campi che il
  nuovo tipo non ha diventano campi aggiuntivi, così non perdi niente; tornando al tipo di prima tornano al loro
  posto. I documenti restano documenti.
- **Solo etichette**: cartelle ed etichette facevano quasi lo stesso lavoro, quindi ora ci sono solo le etichette.
  Ogni cartella è diventata un'etichetta con lo stesso nome (senza doppioni) e l'ordine che avevi scelto resta. Anche
  le cartelle e i gruppi che arrivano dai CSV degli altri gestori diventano etichette.
- **Sul PC, più voci insieme**: con «Seleziona voci», accanto alla ricerca, scegli le voci (anche tutte quelle
  trovate con un filtro o una ricerca) e aggiungi o togli un'etichetta, oppure le elimini. Per eliminarle serve la
  password principale, o Windows Hello se è attivo.
- **Sul PC, da una voce all'altra**: nella scheda di una voce «Precedente» e «Prossima» (o i tasti freccia ← →)
  passano fra le voci che vedi nell'elenco, per esempio solo quelle di un'etichetta. La barra dei filtri ha le frecce
  per scorrere quando non ci sta tutta.
- Se arrivano dal cloud voci nuove scritte con una password che hai già cambiato, non si perdono: entrano con
  l'etichetta «Da controllare», così le guardi e, se non le riconosci, le elimini tutte insieme.
- **Date più comode**: le date (documenti, scadenza delle chiavi) si scrivono a mano anche in breve, per esempio
  `1/2/26` o `010226`, e uscendo dal campo diventano `01/02/2026`; accanto c'è l'icona del calendario, che si apre
  sulla data già scritta.
- **Nuovi contatti di DiJo-Soft**: il sito è https://dijo-soft.it/ e nelle condizioni d'uso ci sono
  `info@dijo-soft.it` e `assistenza@dijo-soft.it`, con due righe su come viene trattata la posta.
- Aggiornamenti delle funzionalità e correzioni minori.

## 0.17.1 — 29/12/2026

- Aggiornamenti delle funzionalità.

## 0.17.0 — 28/12/2026

- **Aggiorna Kripta su tutti i tuoi dispositivi.** Dopo un cambio di password o un nuovo foglio di emergenza fatto
  con questa versione, le versioni precedenti non riescono più ad aprire la cassaforte.
- Quando cambi la password, stampi un nuovo foglio di emergenza o completi un recupero, cambia anche la chiave
  interna della cassaforte: chi aveva la password vecchia o un foglio vecchio non legge ciò che scrivi dopo. Gli altri
  tuoi dispositivi ti chiedono la password nuova alla sincronizzazione successiva; lì puoi scrivere anche il codice di
  recupero.
- Prima di questi cambi Kripta prende le modifiche dal cloud; se il cloud non risponde ti avvisa e chiede conferma.
- Se nel cloud c'è una cassaforte che non si apre, «Rimetti la mia» chiede una password nuova e la stampa di un
  nuovo foglio di emergenza. Se qualcuno mette nel cloud una chiave sconosciuta, Kripta te lo dice e non la usa.
- Nelle cassaforti create prima di questa versione, Kripta propone di stampare un nuovo foglio di emergenza.
- Il **Testamento** funziona anche quando i dispositivi non sono sincronizzati alla perfezione; la notifica
  dell'apertura non mostra più il nome dell'erede.
- Gli appunti si svuotano davvero anche con Kripta in secondo piano (Android) e sono segnati come riservati anche
  su Linux.
- Le immagini troppo grandi (oltre 100 megapixel le foto, 50 gli altri formati) vengono rifiutate con un messaggio.
- Su Android, «Aggiorna» aspetta la conferma del sistema; se l'installazione non si può verificare, ti invita a
  scaricare l'aggiornamento a mano.
- Miglioramenti della sicurezza, aggiornamenti delle funzionalità e correzioni minori.

## 0.16.1 — 28/12/2026

- In Informazioni c'è **«Sostieni Kripta»**: se Kripta ti è utile, il pulsante «Dona» apre nel browser la pagina delle
  donazioni di DiJo-Soft (con Ko-fi). È facoltativo e Kripta non registra niente.

## 0.16.0 — 28/12/2026

- **Testamento** (menu → «Testamento»): una cassaforte speciale per le persone che scegli, i tuoi **eredi**. Le voci
  che segni «Nel Testamento» (in Modifica) ci si copiano da sole e restano aggiornate, anche i documenti con le loro
  foto; ci puoi scrivere anche la **lettera per chi resta**, con un modello pronto.
- Gli eredi ricevono subito il Testamento con l'invito, come una cassaforte condivisa, ma possono aprirlo **solo dopo
  un certo numero di giorni senza che tu sblocchi Kripta** (60 di base, da 7 a 365): ogni sblocco fa ripartire il
  conto. Nell'elenco delle cassaforti condivise vedono fra quanti giorni potranno aprirlo.
- Per aprirlo serve internet (Kripta controlla l'ora lì) e **lo saprai**: Kripta ti avvisa con una notifica quando un
  erede lo apre. Ti avvisa anche 14, 7 e 1 giorno prima della scadenza, perché tu possa rimandarla sbloccando l'app.
- **Busta** facoltativa: per aprire il Testamento serve anche il **foglio del Testamento**, da stampare e affidare
  per esempio a un notaio. Il codice del foglio si scrive, si incolla o si legge dal suo QR.
- Nelle impostazioni del Testamento è spiegato chiaramente anche cosa non può garantire.
- Nel foglio di emergenza, accanto alla chiave segreta e al codice di recupero, c'è anche il loro codice QR. Sul
  telefono, nei campi dove vanno scritti, il nuovo pulsante accanto a «Incolla» li legge con la fotocamera: non
  serve più copiarli a mano. Per avere i QR si stampa un foglio nuovo dal menu → «Nuovo foglio di emergenza»
  (il codice di recupero cambia e quello del foglio vecchio non vale più).
- Miglioramenti della sicurezza e aggiornamenti delle funzionalità.

## 0.15.0 — 28/12/2026

- **Cassaforti condivise**: una cassaforte in comune con familiari o colleghi (menu → «Cassaforti condivise»). Chi la
  crea ne è il proprietario e sceglie per ogni persona se **può modificare** o **solo leggere**. Ognuno la apre con
  la propria cassaforte, senza altre password, e la ritrova nel menu.
- Per entrare in una condivisa mostri al proprietario «Il mio codice» (codice QR o testo, senza segreti) e confrontate
  insieme l'**impronta**. Lui ti aggiunge e ti mostra l'**invito**: con «Entra con un invito» scegli la stessa cartella
  condivisa o lo stesso server WebDAV e la cassaforte si apre.
- Il proprietario può cambiare il ruolo di una persona o toglierla: chi viene tolto non legge più niente di nuovo.
  Chi ha solo la lettura vede le voci ma non può aggiungerle, modificarle o eliminarle.
- Le cassaforti condivise si sincronizzano con una cartella condivisa o con un server WebDAV (non con Dropbox e Google
  Drive collegati direttamente).
- Miglioramenti della sicurezza.

## 0.14.0 — 27/12/2026

- Al primo avvio Kripta mostra le **condizioni d'uso**, da leggere e accettare (in italiano o in inglese). Si possono
  rileggere quando si vuole da Informazioni → «Condizioni d'uso». Anche l'installatore per Windows le mostra.

## 0.13.0 — 27/12/2026

- Kripta parla anche **spagnolo, francese, tedesco e portoghese**: si apre nella lingua del dispositivo, altrimenti in
  inglese. Anche l'installatore per Windows è in queste lingue.
- **Accessibilità**: le foto dei documenti e il codice delle carte fedeltà hanno una descrizione per i lettori di
  schermo, e la scelta del colore di una carta dice quale colore è selezionato. Le schermate principali restano
  leggibili anche con il testo ingrandito.
- Le istruzioni per riportare in Kripta un CSV corretto e per ricevere le carte fedeltà ora citano i pulsanti con il
  loro nome esatto.
- Correzioni minori.

## 0.12.1 — 27/12/2026

- **Sincronizzazione con Google Drive** direttamente da Kripta, senza l'app Drive: nella schermata della
  sincronizzazione scegli «Sincronizza con Google Drive», accedi con il tuo account nella pagina di Google che si apre
  nel browser e consenti a Kripta. Kripta non vede la password di Google e vede solo i file che crea lei: nel tuo
  Drive fa una cartella «Kripta», dove va soltanto la cassaforte cifrata.
- Sul telefono, se il browser non torna da solo a Kripta, tocca «Il browser non torna a Kripta? Prova in un altro
  modo».
- Se togli il permesso dalle impostazioni del tuo account Google, Kripta lo dice e ti propone «Ricollega Google
  Drive»; «Smetti di sincronizzare» toglie anche il permesso presso Google.
- Se prima usavi una cartella di Google Drive, passa a Google Drive tutti i tuoi dispositivi e poi cancella tu il file
  vecchio: Kripta non lo vede, e nel Drive potresti vedere due cartelle «Kripta».
- Miglioramenti della sicurezza.

## 0.12.0 — 27/12/2026

- **Sincronizzazione con Dropbox** direttamente da Kripta, senza l'app di Dropbox: nella schermata della
  sincronizzazione scegli «Sincronizza con Dropbox», accedi con il tuo account nella pagina di Dropbox che si apre nel
  browser e consenti a Kripta. Kripta non vede la password di Dropbox e usa solo la sua cartella (App/Kripta), dove
  va soltanto la cassaforte cifrata.
- Se il browser non torna da solo a Kripta, puoi accedere incollando il codice che mostra Dropbox.
- Se togli il permesso dalle impostazioni di Dropbox, Kripta lo dice e ti propone «Ricollega Dropbox»; «Smetti di
  sincronizzare» toglie anche il permesso presso Dropbox.
- Se prima usavi una cartella di Dropbox, passa a Dropbox tutti i tuoi dispositivi e poi cancella tu il file vecchio:
  Kripta non lo vede.
- Miglioramenti della sicurezza.

## 0.11.1 — 24/12/2026

- **Sincronizzazione più affidabile**: se la cartella o il server non rispondono (per esempio la cartella di Dropbox
  sul telefono), Kripta non resta più «in corso» per sempre: avvisa e riprova da sola dopo un paio di minuti.
- Le **voci da controllare** dopo un conflitto si vedono su **tutti** i dispositivi, anche dopo aver bloccato la
  cassaforte o riavviato l'app, e la scelta fatta su uno vale per tutti. Per ogni versione vedi da quale dispositivo
  arriva e quando è stata modificata.
- Se Dropbox, Drive, OneDrive o Syncthing creano una «copia in conflitto» del file della cassaforte, Kripta la unisce
  da sola e poi la toglie: non si perde niente.
- Nella sincronizzazione con una cartella puoi scegliere anche direttamente la cartella «Kripta». Sul telefono la
  schermata dice di quale app è la cartella scelta (per esempio Dropbox).
- Pulsante **«Incolla»** accanto ai campi della chiave segreta e del codice di recupero.
- Miglioramenti della sicurezza.

## 0.11.0 — 22/12/2026

- **Sincronizzazione tra i tuoi dispositivi**: dal menu della cassaforte, «Sincronizzazione», colleghi la cassaforte a
  una **cartella** (anche su Android, o la cartella di Dropbox, Drive, OneDrive o Syncthing del computer, una cartella
  di rete o un disco condiviso dal router) oppure a un **server WebDAV** (Nextcloud, NAS, router). Da questo
  dispositivo esce solo il file cifrato.
- Kripta sincronizza **da sola** quando apri la cassaforte, dopo ogni modifica e appena il collegamento torna; c'è
  anche «Sincronizza ora». Un'icona in alto dice se è tutto aggiornato.
- Le modifiche fatte su più dispositivi **si uniscono voce per voce** senza perdere niente. Se la stessa voce è stata
  cambiata in modo diverso su due dispositivi, Kripta le tiene tutte e due, ti mostra le differenze e ti fa scegliere
  quale tenere. Anche un cambio della password principale arriva sugli altri dispositivi.
- **Collegare un altro dispositivo**: su quello già collegato «Collega un dispositivo» mostra un codice QR; su quello
  nuovo, dalla schermata iniziale, «Collega una cassaforte» lo legge, poi scrivi la password principale. Senza
  fotocamera si sceglie lo stesso luogo e si scrive la chiave segreta dal foglio di emergenza.
- Con un server WebDAV senza cifratura (HTTP) Kripta spiega prima la differenza e il rischio e chiede il tuo consenso.
- Miglioramenti della sicurezza.

## 0.10.5 — 22/12/2026

- **Lettura di tutti i documenti**: «Da un'immagine» c'è per ogni genere di documento, e per la **patente** riconosce
  numero, intestatario, nascita, rilascio, scadenza, ente e categorie. Sul telefono, per la patente e gli altri
  documenti, c'è anche **«Fotografa e leggi»**: scatti una foto, Kripta ne legge i dati e la foto non si conserva.
- **Carte fedeltà e WiFi da un'immagine**: da una foto o da una schermata Kripta legge il codice della carta (per
  esempio quello sotto il codice a barre) oppure il QR o l'etichetta del router.
- Su Linux la lettura delle immagini è più precisa.
- Correzioni minori.

## 0.10.4 — 22/12/2026

- **Lettura da un'immagine**, su tutti i sistemi, anche sui computer: nel modulo di una carta e in quello di un
  documento il pulsante «Da un'immagine» legge una foto già fatta, una scansione o una schermata e compila i campi
  (numero, scadenza e titolare della carta; righe «<<<»; dati stampati della tessera sanitaria). Tutto resta sul
  dispositivo; poi conviene cancellare la foto. Su Linux serve il programma Tesseract (Kripta spiega come installarlo).
- **Le letture non cancellano più quello che hai scritto**: fotocamera, immagine, chip NFC e codici compilano subito
  i campi vuoti; se un campo ha già un valore diverso, Kripta mostra il valore attuale e quello letto e ti fa
  scegliere, campo per campo, se sostituirlo o tenere il vecchio.
- Correzioni minori.

## 0.10.3 — 22/12/2026

- **Nuovo tipo di voce «Chiave o token»**: per i token di accesso (per esempio quelli di GitHub), le chiavi API e le
  chiavi SSH o GPG. La chiave si incolla anche su più righe e resta coperta finché non si tocca l'occhio; ci sono
  anche chiave pubblica, passphrase, impronta, data di scadenza e indirizzo. Funziona anche con il CSV di Kripta.
- Correzioni minori.

## 0.10.2 — 22/12/2026

- **Lettura delle righe «<<<» più affidabile**: prima sulle carte vere non riusciva quasi mai; ora tollera i «<<<»
  letti male e aspetta finché tutte le cifre di controllo tornano. La fotocamera dice dove sono le righe (sul retro
  della carta d'identità).
- **Foto del fronte e del retro**: i pulsanti chiedono prima il fronte e poi il retro, e sotto ogni foto c'è scritto
  quale lato è.
- **Dove si trova il CAN**: le 6 cifre in basso a destra sul fronte della carta d'identità.
- **Tessera sanitaria: lettura dei dati stampati** con la fotocamera (fronte o retro): codice fiscale, intestatario,
  data di nascita, scadenza e numero della tessera.
- **Carte di pagamento: lettura con l'NFC** sui telefoni Android: appoggiando la carta al telefono si compilano
  numero, scadenza e, se la carta lo dice, il titolare. CVV e PIN non sono nel chip e vanno scritti a mano.
- Correzioni minori.

## 0.10.1 — 22/12/2026

- **Esportazione in CSV (non cifrato)**, in Copie di sicurezza: per correggere molte voci insieme in un foglio di
  calcolo. Si scelgono i tipi di voce, la cartella, l'etichetta o una ricerca. Password, PIN, CVV, numeri delle
  carte e codici ci sono solo se si accende l'apposito interruttore. Il file non è cifrato: si esporta a proprio
  rischio e va cancellato appena finito. Rientra con «Importa da CSV».
- **Documenti nel CSV di Kripta**: si possono importare ed esportare anche i documenti (senza le foto); il modello
  di importazione ha una riga di esempio per i documenti.
- Miglioramenti della sicurezza.

## 0.10.0 — 22/12/2026

- **Documenti**: nuovo tipo di voce «Documento» per carta d'identità, patente, passaporto, tessera sanitaria,
  permesso di soggiorno e altri, con i campi giusti per ognuno (numero, intestatario, date, codice fiscale…). Restano
  cifrati dentro la cassaforte, pronti se un documento si perde.
- **Pulsante «Documenti»** in cima alla cassaforte aperta: i documenti a schede grandi, con la prima foto e la
  scadenza (in rosso se è passata).
- **Foto di fronte e retro** dei documenti, cifrate nella cassaforte: sul telefono si scattano con la fotocamera
  dentro Kripta (non finiscono nella galleria), oppure si sceglie un file. Un tocco le apre a tutto schermo.
- **Lettura delle righe «<<<»** di carta d'identità e passaporto con la fotocamera: numero, intestatario, nascita,
  scadenza e nazionalità si compilano da soli (solo se tutte le cifre di controllo tornano).
- **Lettura del chip NFC** di carta d'identità elettronica e passaporto sui telefoni Android, con il numero di
  accesso (CAN) o con i dati delle righe «<<<»: i dati arrivano dal chip, che ne garantisce l'integrità.
- **Codice fiscale** dal codice a barre della tessera sanitaria, con il controllo dell'ultimo carattere.
- **Ordine delle cartelle e delle etichette**: dal menu della cassaforte si trascinano per mettere prima quelle più
  usate; l'ordine si salva nella cassaforte.
- **Licenze delle librerie** in Informazioni.
- Correzioni minori.

## 0.09.1 — 22/12/2026

- **Condivisione delle carte fedeltà** con un'altra Kripta: dal menu di una carta («Condividi questa carta») o da
  «Copie di sicurezza» («Condividi le carte fedeltà», tutte insieme). Kripta mostra un QR da far inquadrare oppure
  salva un file da mandare con qualunque mezzo, più un **codice di lettura** da comunicare a parte: senza il codice
  le carte non si leggono. Passano solo negozio, numero, formato e colore, mai le note.
- **Ricevi carte fedeltà** in «Copie di sicurezza»: si inquadra il QR o si apre il file, si scrive il codice e si
  aggiungono le carte; quelle già presenti non si duplicano.

## 0.09.0 — 21/12/2026

- **Carte fedeltà**: nuovo tipo di voce con il nome del negozio, il numero, il formato del codice (codice a barre o QR)
  e un colore. Il numero si legge con la fotocamera del telefono, oppure si scrive a mano.
- **Carte fedeltà senza sblocco**: dalla schermata iniziale, con «Carte fedeltà», si vedono subito le carte da mostrare
  alla cassa, senza password. Un tocco apre il codice a tutto schermo, con la luminosità al massimo. Le carte si
  aggiungono e si cambiano dentro la cassaforte; se sul dispositivo ci sono più cassaforti si sceglie di chi vedere le
  carte.
- **Reti WiFi**: nuovo tipo di voce con il nome della rete, la password e la sicurezza. Si compila leggendo con la
  fotocamera il QR WiFi condiviso o l'etichetta sotto il router; dalla voce si può mostrare il QR da far inquadrare a
  un ospite.
- **Importazione CSV con il tipo**: nel modello di Kripta, da salvare in «Copie di sicurezza», ogni riga dice il tipo
  di voce (accesso, sito, carta, conto, codice, nota, carta fedeltà, WiFi), così si importano voci di ogni tipo.
- Le voci create con una versione più recente di Kripta si conservano e si vedono, con l'invito ad aggiornare.
- Aggiornamenti delle funzionalità.

## 0.08.1 — 21/12/2026

- **Filtri per tipo** sopra l'elenco delle voci (Accessi, Siti web, Carte…): mostrano tutte le voci di quel tipo, anche
  quelle senza cartella o etichetta. Prima c'erano solo i filtri per cartella ed etichetta.
- Correzioni minori.

## 0.08.0 — 21/12/2026

**Aggiornamenti**: Kripta si aggiorna da sola, senza passare dagli store.

- In **Informazioni** c'è **«Verifica aggiornamenti»**: mostra la versione installata, quella nuova e le sue novità.
  **«Aggiorna»** scarica la versione nuova e la installa: su Android conferma il telefono, su Windows Kripta si chiude
  e si riapre aggiornata, su Linux (AppImage) si riavvia.
- Una volta al giorno, all'avvio, Kripta controlla da sola se c'è una versione nuova e lo dice con un avviso in
  basso. Il controllo si può spegnere.
- Dopo un aggiornamento Kripta mostra le **novità** della versione.
- Kripta si collega a internet **solo** per leggere l'elenco delle versioni e scaricare gli aggiornamenti da GitHub:
  non manda mai i tuoi dati. Ogni versione è firmata da DiJo-Soft e Kripta controlla la firma prima di installarla.
- **Windows**: Kripta ora ha un **installatore**. **Linux**: Kripta è un **AppImage**, un solo file da avviare.
- **Android, una volta sola**: la nuova versione è firmata con la chiave definitiva di DiJo-Soft e si installa solo
  dopo aver tolto quella vecchia, che cancella le cassaforti del telefono. **Prima fai una copia di sicurezza** (menu
  della cassaforte → «Copie e importazione»), poi installa la 0.08.0 e ripristina la copia dalla schermata iniziale.
- Miglioramenti della sicurezza e correzioni minori.

## 0.07.0 — 21/12/2026

**Copie di sicurezza e importazione**: nel menu della cassaforte c'è «Copie e importazione».

- **Fai una copia di sicurezza**: Kripta salva un file cifrato dove scegli tu (chiavetta, altro computer, cloud). Si
  apre solo con la password principale e la chiave segreta del foglio di emergenza.
- **Importa una copia**: scegli tu cosa fare. Si possono aggiungere le voci che mancano (anche quelle cancellate) e
  sostituire le voci cambiate con la versione della copia; se non le sostituisci le tieni entrambe, e la più vecchia
  prende «(copia del …)» nel titolo. Si possono anche eliminare le voci che nella copia non ci sono: prima Kripta
  mostra quali sono e puoi eliminarle, tenerle o annullare. Serve la password di quando la copia è stata fatta,
  oppure il codice di recupero.
- **Ripristina da una copia**, dalla schermata iniziale: crei una nuova cassaforte dalla copia oppure la aggiungi a
  una cassaforte che hai già. Se la cassaforte della copia è già sul dispositivo, la nuova è separata, con nome,
  password e codici suoi (e un foglio di emergenza nuovo da stampare).
- **Importa da un altro gestore di password**: il file CSV di Chrome, Edge, Firefox, Bitwarden, KeePass, KeePassXC,
  1Password, LastPass, Proton Pass o Password di Apple si riconosce da solo; per gli altri CSV scegli tu le colonne.
  Le voci già presenti non si ripetono. Scegli il **tipo** delle voci («Sito web» è già scelto per i file dei
  browser) e un'**etichetta** da dare a tutte, per ritrovarle insieme (proposta: «Import-» con la data del giorno).
  **Dopo l'importazione cancella il file CSV**: contiene le password in chiaro.
- Nuovo tipo di voce **«Sito web (URL)»**, per le password dei siti internet.
- **Svuota la cassaforte**, nel menu: elimina in una volta tutte le voci, oppure solo quelle con un'etichetta o di un
  tipo (per esempio per rifare un'importazione). Si conferma con la password principale.
- Nel menu della cassaforte c'è anche **«Togli questa cassaforte dal dispositivo»**.
- Correzioni minori.

## 0.06.1 — 21/12/2026

- La lettura delle carte con la fotocamera è **più affidabile**: se non è sicura di quello che vede, non compila
  niente invece di scrivere dati sbagliati. Le carte con le cifre in rilievo spesso non si leggono: si scrivono a mano.
- Dopo la lettura compare una finestra con **tutto quello che è stato letto**, numero compreso, da confrontare con la
  carta prima di salvare.
- Nelle carte c'è il campo **IBAN** (per le carte con un conto, come le prepagate con IBAN) e la fotocamera lo legge:
  se l'IBAN è sul retro, basta inquadrare anche quello.
- Nella schermata della fotocamera c'è il pulsante **«Luce»** per accendere la torcia e, se dopo qualche secondo non
  legge niente, un suggerimento su cosa provare.
- Correzioni minori.

## 0.06.0 — 20/12/2026

**Scansione delle carte**: su Android si inquadra la carta con la fotocamera e Kripta compila il modulo.

- Nel modulo di una carta c'è il pulsante **«Scansiona la carta»**: si inquadra il lato con il numero e Kripta legge
  **numero, scadenza e titolare**. Il **CVV e il PIN si scrivono sempre a mano**.
- I dati letti finiscono nel modulo: **controllali prima di salvare**. Niente si salva da solo.
- La lettura avviene **tutta sul telefono**: l'immagine non esce mai dal dispositivo e non si salva. Kripta su
  Android **non ha nemmeno il permesso di andare su Internet**.
- Il permesso della fotocamera si chiede alla prima scansione; se lo neghi, Kripta spiega dove darlo.
- Sui computer le carte si continuano a scrivere a mano. Su iPhone e iPad la scansione arriverà con le versioni
  Apple.

## 0.05.0 — 20/12/2026

**Impronta, volto e Windows Hello**: la cassaforte si apre senza scrivere la password principale.

- **Sblocco con impronta o volto su Android** e con **Windows Hello** su Windows (volto, impronta o PIN di Windows
  Hello). Si attiva dal menu della cassaforte. Su Linux si continua con la password.
- La chiave resta chiusa nell'**hardware sicuro** del dispositivo e si usa solo dopo che il sistema ti ha riconosciuto:
  non è un semplice «sì» davanti alla schermata. Il file della cassaforte non cambia.
- Su Android valgono solo impronta e volto sicuri, non il PIN o la sequenza del telefono.
- Se sul telefono **si aggiunge un'impronta o un volto, lo sblocco si spegne da solo**: si apre con la password e lo
  si riattiva nelle impostazioni (da lì valgono tutte le impronte presenti). Chi preferisce può spegnere questo
  controllo.
- **Ogni 14 giorni Kripta chiede comunque la password principale**, per non dimenticarla. Si può scegliere ogni 7,
  14 o 30 giorni, oppure mai (con un avviso: senza password e senza foglio di emergenza i dati non si recuperano).
- Dopo un recupero con il codice del foglio di emergenza lo sblocco si spegne; togliendo la cassaforte dal
  dispositivo si cancella anche la sua chiave.

## 0.04.0 — 20/12/2026

Le **voci**: da questa versione si salvano davvero password, carte, conti e codici. È ancora una versione di prova:
non ci sono copie di sicurezza (arrivano con la 0.07.0), quindi niente password importanti.

- **Cinque tipi di voce**: accessi a siti e app (utente, password, indirizzo), carte (titolare, numero, scadenza,
  codice di sicurezza, PIN), conti bancari (banca, intestatario, IBAN, BIC), PIN e codici, note riservate.
- Ogni voce ha **note**, una **cartella**, delle **etichette** e **campi aggiuntivi** liberi, che si possono rendere
  nascosti.
- Le voci nuove partono con un **modello di note** da completare (per la carta, per esempio, «Numero per bloccare la
  carta:»); le righe lasciate vuote spariscono quando si salva.
- I campi si **sistemano da soli** mentre si scrive: numero della carta e IBAN a gruppi di 4, scadenza nella forma
  MM/AA con la barra automatica, solo cifre per codice di sicurezza e PIN, maiuscole per IBAN e BIC.
- **Controlli prima di salvare**: cifre di controllo dell'IBAN, mese della scadenza, lunghezza di codice di sicurezza
  e PIN. Se qualcosa non va, il modulo scorre fino al campo da correggere. Un numero di carta insolito (per esempio
  di una carta fedeltà) dà solo un avviso arancione e si può salvare lo stesso.
- **Elenco** in ordine di titolo con **ricerca** (senza badare a maiuscole e accenti) e **filtri** per cartella ed
  etichetta. La ricerca non guarda mai dentro password, PIN e codici; delle carte si vedono solo le ultime 4 cifre.
- **Scheda della voce**: i campi segreti si vedono a puntini, con l'occhio per mostrarli; ogni campo ha il pulsante
  **Copia**. Da qui si modifica o si elimina la voce (con conferma). Uscendo senza salvare, Kripta chiede conferma.
- **Generatore di password**: caratteri casuali (lunghezza, maiuscole, minuscole, cifre, simboli, senza caratteri che
  si confondono) oppure parole inglesi facili da ricordare, con l'indicazione di quanto è robusta. Si apre dal menu e
  dal dado nel campo password.
- **Appunti più protetti**: su Android quello che Kripta copia è segnato come riservato e non compare nell'anteprima
  degli appunti; su Windows non finisce nella cronologia degli appunti né negli appunti sincronizzati nel cloud. Come
  prima, Kripta svuota gli appunti dopo 30 secondi o quando si blocca; se sono occupati da un altro programma lo dice.
- Nei campi «ripeti la password» il bordo resta **rosso finché le due password non coincidono**, poi diventa verde.
- Su Windows la stampa del foglio di emergenza non chiude più l'app (succedeva scegliendo «Microsoft Print to PDF»).

## 0.03.0 — 19/12/2026

Le prime schermate vere: si crea e si apre la propria **cassaforte**. Non si possono ancora salvare password
(arrivano con la 0.04.0).

- **Creazione della cassaforte** con il proprio nome e una **password principale** di almeno 10 caratteri, da
  scrivere due volte; l'occhio la mostra e il contatore dei caratteri aiuta a confrontare i due campi.
- **Foglio di emergenza** da stampare, con la chiave segreta e il codice di recupero: Kripta non fa proseguire finché
  non si conferma di averlo conservato. Il foglio va alla finestra di stampa del sistema, dove si può anche salvare
  come PDF se il sistema lo permette; Kripta da sola non lo salva mai.
- I due codici del foglio si possono **copiare**: Kripta svuota gli appunti dopo 30 secondi o quando si blocca.
- **Apertura** con la password principale; **più cassaforti** sullo stesso dispositivo, ognuna con il suo nome e la
  sua password.
- **Password dimenticata**: con il codice di recupero si sceglie una password nuova senza perdere i dati, e si stampa
  subito un nuovo foglio (il vecchio non vale più).
- **Cambio della password principale** e **nuovo foglio di emergenza** dal menu.
- **Blocco automatico** dopo 5 minuti senza usare l'app. Si può passare a un'altra app e tornare senza doverla
  riaprire; se si torna dopo più di 5 minuti, la cassaforte è bloccata.
- Su Android il contenuto di Kripta non si vede nell'elenco delle app recenti e non finisce nelle copie automatiche
  di Google.
- La chiave segreta di ogni cassaforte è custodita dall'archivio protetto del sistema (Android, Windows, Linux).
- Si può togliere una cassaforte dal dispositivo, confermando con la sua password.

## 0.02.0 — 19/12/2026

Il **motore di cifratura**: la parte che protegge le password. Non ci sono ancora schermate nuove (arrivano con la
0.03.0), **non si possono ancora salvare password** dall'app.

- Le password si custodiranno in un solo file cifrato (la «cassaforte») con algoritmi collaudati: Argon2id per la
  password principale, XChaCha20-Poly1305 per i dati (libreria libsodium).
- Per aprire la cassaforte servono la **password principale** (almeno 10 caratteri) e la **chiave segreta** del
  dispositivo: chi trova il file nel cloud, senza la chiave segreta, non può nemmeno tentare di indovinare la password.
- **Codice di recupero** per il foglio di emergenza, se si dimentica la password. Dopo un recupero si sceglie una
  password nuova e si stampa obbligatoriamente un foglio nuovo: il vecchio codice non vale più.
- Nel file non si legge niente in chiaro, nemmeno il nome dell'utente o quante password contiene; il nome del file
  nel cloud è neutro.
- Un file rovinato, manomesso o sostituito con una copia vecchia viene rifiutato.
- Controllato con valori calcolati da strumenti indipendenti e con molte prove di manomissione.

## 0.01.0 — 19/12/2026

Prima anteprima: le fondamenta dell'app, **non si possono ancora salvare password**.

- Kripta si apre su Windows, Android e Linux (le versioni per iPhone, iPad e Mac arriveranno più avanti).
- Schermata iniziale con il marchio di Kripta, la versione e l'avviso che l'app è ancora in sviluppo.
- Pagina **Informazioni**: cos'è Kripta, versione, licenza (gratuita per uso privato) e logo DiJo-Soft.
- Testi in **inglese** e **italiano**: Kripta usa la lingua del dispositivo, e l'inglese se la lingua non è
  disponibile.
- Tema **chiaro e scuro**, che segue l'impostazione del dispositivo.
- Icona provvisoria, ricavata dal marchio attuale.

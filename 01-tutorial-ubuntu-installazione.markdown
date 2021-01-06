# Installazione e setup di Ubuntu in dual boot con Windows

Se stai leggendo questa guida avrai sentito parlare di Ubuntu e sarai quindi curioso di provarlo sul tuo PC tuttavia probabilmente sei un po' titubante perchè non sai se riuscirai ad installarlo e soprattutto, qualora qualcosa andasse storto, a tornare indietro. Imbattendoti in altre guide ti sei trovato davanti in procedure mai viste e hai paura di scassare il tuo PC o peggio ancora a ricorrere all'assistenza per una stupida infatuazione del sistema operativo Ubuntu.
In questa guida ti guiderò passo passo nell'installazione di Ubuntu 20.10 (ma va bene anche per la 20.04 LTS) e soprattutto ti darò la possibilità di "tornare indietro" alla tua attuale configurazione con Windows come se non fosse successo niente.

- [Installazione e setup di Ubuntu in dual boot con Windows](#installazione-e-setup-di-ubuntu-in-dual-boot-con-windows)
  - [E' facile o difficile installare Ubuntu?](#e-facile-o-difficile-installare-ubuntu)
  - [1. Collegati alla pagina ufficiale](#1-collegati-alla-pagina-ufficiale)
  - [2. Crea un disco di avvio tramite penna USB](#2-crea-un-disco-di-avvio-tramite-penna-usb)
    - [Creazione di un disco di avvio tramite penna USB su Windows](#creazione-di-un-disco-di-avvio-tramite-penna-usb-su-windows)
    - [Creazione di un disco di avvio tramite penna USB su Ubuntu](#creazione-di-un-disco-di-avvio-tramite-penna-usb-su-ubuntu)
  - [3. Riavvia il PC nel bios/uefi menu](#3-riavvia-il-pc-nel-biosuefi-menu)
  - [4. Avvia ubuntu tramite penna USB](#4-avvia-ubuntu-tramite-penna-usb)
  - [5. Prova o installa ubuntu](#5-prova-o-installa-ubuntu)
  - [6. Installa Ubuntu](#6-installa-ubuntu)
    - [Selziona una lingua](#selziona-una-lingua)
    - [Selziona il tipo di tastiera](#selziona-il-tipo-di-tastiera)
    - [Seleziona una rete wifi](#seleziona-una-rete-wifi)
    - [Scegli il tipo di installazione](#scegli-il-tipo-di-installazione)
    - [Dual boot?](#dual-boot)
    - [Scegli la dimensione della partizione Ubuntu](#scegli-la-dimensione-della-partizione-ubuntu)
    - [Imposta la località](#imposta-la-località)
    - [Imposta lu tue informazioni personali](#imposta-lu-tue-informazioni-personali)
    - [Attendi la fine della procedura di installazione](#attendi-la-fine-della-procedura-di-installazione)
    - [Riavvia il pc](#riavvia-il-pc)
    - [Togli la penna USB](#togli-la-penna-usb)
  - [7. GRUB Manager](#7-grub-manager)
  - [Primo avvio](#primo-avvio)

## E' facile o difficile installare Ubuntu?
Se non hai mai installato o ripristinato un sistema operativo sul tuo PC come Windows potresti non essere a conoscenza di certe procedure che potrebbero spaventarti, mi riferisco al punto [3. Riavvia il PC nel bios/uefi menu](#3-riavvia-il-pc-nel-biosuefi-menu). Prima di iniziare questo tutorial dovresti dare un'occhiata a [questa sezione](#3-riavvia-il-pc-nel-biosuefi-menu) e vedere se riesci a muoverti con il tuo PC come descritto. Se trovi difficoltà o trovi un'interfaccia diversa da quella mostrata in figura capisco che tu possa spaventarti, purtroppo ogni computer ha il suo software di gestione del BIOS. In questo caso è richiesta la massima attenzione e per questo ti consiglio di leggere più e più volte [questa sezione](#3-riavvia-il-pc-nel-biosuefi-menu) finchè non sarà tutto chiaro prima di procedere con l'installazione di Ubunutu. Questa è l'unica potenziale difficoltà che troverai.

## 1. Collegati alla pagina ufficiale
[ubuntu.com](https://ubuntu.com/download/desktop/thank-you?version=20.04.1&architecture=amd64#download) e scarica la versione di Ubuntu che preferisci. Consiglio sempre di installare le versioni `LTS` (come la 20.04 LTS) poichè sono quelle più supportate e stabili. In questa guida installerò la versione 20.10 ma la procedura è la stessa anche per la 20.04 LTS

![](./images/download-ubunutu.png)

A fine download verrà scaricato un file con estensione `.iso`, ad esempio nel caso della versione 20.10 sarà `ubuntu-20.10-desktop-amd64.iso`. Il file appena scaricato è detto *file immagine* e deve essere trasferito e scompattato su CD o su penna USB [creando un disco di avvio](#2-crea-un-disco-di-avvio-tramite-penna-usb). Ti consiglio di procurarti una penna USB da almeno 8Gb vuota o con dei file che non ritieni importanti. L'intero contenuto della penna USB verrà sovra-iscritto con il contenuto del file immagine di Ubuntu

## 2. Crea un disco di avvio tramite penna USB
Procurati una penna USB da almeno 8Gb e inseriscila nel PC. Se sei su Windows segui la procedura *Creazione di un disco di avvio tramite penna USB su Windows*, se sei su ubuntu segui invece *Creazione di un disco di avvio tramite penna USB su Ubuntu*

### Creazione di un disco di avvio tramite penna USB su Windows
Scarica ed esegui il software [Rufus](https://rufus.ie/). 
Dovrai selezionare nella scheda `Dispositivo/unità` la penna USB appena inserita, dopodichè tramite il pulsante `SELEZIONA` dovrai scegliere il file immagine di ubuntu `ubuntu-20.10-desktop-amd64.iso`. Delle impostazioni successive ti consiglio di impostare:
- Schema partizione: MBR
- Sistema destinazione: UEFI (non CSM)

![](./images/rufus.PNG)

Premi su `AVVIA` e attendi che abbia finito

**Nota:** Potrebbe comparire un messaggio chiedendo la connessione ad internet per scaricare dalla rete alcuni file importanti per il boot di Ubunut, acconsenti e procedi

### Creazione di un disco di avvio tramite penna USB su Ubuntu
Apri il software "Creatore dischi di avvio" e seleziona, nella scheda superiore, la sorgente che nel nostro caso sarà `ubuntu-20.10-desktop-amd64.iso` e, nella scheda inferiore, il disco da usare ovvero la penna USB appena inserita. Dopodichè clicca su `Crea disco di avvio`. Una volta terminata la procedura sarai pronto per lanciare ubuntu e installarlo

![](./images/crea-disco-davvio.png)

## 3. Riavvia il PC nel bios/uefi menu
Una volta che hai caricato il sistema operativo Ubuntu sulla penna USB dovrai istruire il tuo PC ad accendersi e leggere il contenuto della penna USB anzichè il sistema operativo Windows installato sul tuo hard disk interno. Per far ciò dovrai ravviare il computer in un menù speciale detto `BIOS` e cambiare il cosìdetto `boot order`. Devi sapere infatti che all'accensione del PC, questo software fa una semplice scansione tra tutti i dischi rigidi alla ricerca di un sistema avviabile, nel nostro caso un sistema operativo. Poichè in prima posizione c'è di default la voce `Internal hard drive` o qualcosa del genere significa che all'accensione verrà sempre controllato se c'è un sistema operativo sull'hard disk interno, troverà Windows installato e lo caricherà. Se per qualche assurdo motivo (l'hard disk viene danneggiato o formattato) il BIOS non troverà un sistema avviabile nell'hard disk, passerà alla seconda voce che probabilmente sarà `CD-ROM drive` e quindi cercherà un sistema avviabile all'interno del CD inserito nel lettore CD e così via. Tra queste voci c'è anche la voce `Removable devices` o `USB` o `USB Hard Disk` o `USB HDD` o voci simili che rappresenta proprio la penna USB. Quello che dobbiamo riuscire a fare sarà semplicemente spostare questa voce in prima posizione in modo da poter finalmente istruire il PC a partire tramite il sistema avviabile che sta sulla penna USB, Ubuntu.

Per accedere al BIOS menu' dovrai riavviare il PC e probabilmente dovrai premere ripetutamente il tasto `F2` o `F12` oppure `ESC` o `F10`. Se fai attenzione, appena si avvia il PC in basso compare per un istante una scritta con le indicazioni del tasto da premere per entrare nel BIOS menu. Ecco un esempio in cui per accedere al menu' è necessario premere il tasto `DEL`

![](./images/boot-pc.png)

[Lifewire - Change the Boot Order in BIOS](https://www.lifewire.com/change-the-boot-order-in-bios-2624528)

Se siete riusciti ad entrare nel BIOS menu probabilmente vi apparirà a schermo un'interfaccia del genere:

![](./images/bios-main-menu.png)

[Lifewire - Change the Boot Order in BIOS](https://www.lifewire.com/change-the-boot-order-in-bios-2624528)

Il BIOS è un software essenziale ben lontano dalle attuali app Android. Per muoversi all'interno del menu' è possibile consultare le indicazioni riportate in fondo allo schermo. In genere ci si muove con i tasti freccia, si esce con il tasto `ESC` e si esce salvando le impostazioni con `F10`. Devi raggiungere la scheda `Boot`. A questo punto appariranno le opzioni di boot elencate in ordine di priorità.

![](./images/change-boot-order.jpg)

[Lifewire - Change the Boot Order in BIOS](https://www.lifewire.com/change-the-boot-order-in-bios-2624528)

Devi riuscire a spostare l'opzione relativa al disco USB, `Removable devices` o `USB` o `USB Hard Disk` o `USB HDD` o voci simili alla prima posizione. In molti casi per spostare le voci su utilizzano i tasti `F5/F6` oppure i tasti `+/-`. Quando sarai riuscito a spostarla in prima posizione premi `F10`, salverai le modifiche e al prossimo avvio il PC scansionerà i dischi a partire dalla penna USB che hai inserito con Ubuntu pronto a partire. E' tutto!

## 4. Avvia ubuntu tramite penna USB
Una volta settato l'avvio tramite penna USB, mantieni collegata la penna USB e riavvia il PC. Apparirà una schermata simile alla seguente

![](./images/grub-initial.jpg)
[linux.org](https://www.linux.org/threads/multi-boot-full-install-to-a-usb.23563/#lg=attachment4039&slide=0)

Scegli la prima opzione `Ubuntu` e attendi che la procedura abbia finito.

## 5. Prova o installa ubuntu

Appena avviato, si aprirà la procedura di installazione. Vi chiederà se vorrete provare Ubuntu (Try Ubuntu) o se vorrete installarlo (Install Ubunutu) 

![](./images/groovy2-frist-boot.png)

Se per voi è la prima volta vi consiglio l'opzione `Try Ubuntu`. Potrete navigare tra le applicazioni, nel file manager o nelle impostazioni per prendere familiarità con i settaggi principali. Non abbiate paura di fare pasticci. Ubuntu "vive" nella vostra penna USB. Troverete comunque il link di accesso rapido al setup di installazione sul desktop

![](./images/link-wizard.png)

## 6. Installa Ubuntu

Riporto passo passo la procedura wizard per l'installazione di ubuntu. Se avete scelto `Install Ubuntu` o avete aperto il link rapido alla wizard sul desktop seguite i seguenti passaggi.

### Selziona una lingua

![](./images/1.png)

### Selziona il tipo di tastiera

![](./images/2.png)

### Seleziona una rete wifi

![](./images/wizard-wifi.png)

### Scegli il tipo di installazione

Se è la prima volta che installate Ubuntu, ti consiglio `Installazione normale`. Con questo tipo di installazione verranno aggiunti software e altri pacchetti utili e ti aiuta in fase di post-installazione. Spunta anche le altre opzioni come in figura

![](./images/3.png)

### Dual boot?

Se è la prima volta che installate Ubuntu, ti consiglio di installare ubuntu a fianco di windows, nella cosìdetta modalità *dual-boot*. Ciò ti consentirà di avere sia Windows che Ubuntu sul tuo PC e di poter scegliere quale dei due sistemi operativi lanciare all'accensione del PC. E' fortemente consigliata questa modalità per chi è alle prime armi con Ubuntu perchè per qualsiasi pasticcio tu possa combinare con Ubuntu potrai sempre riavviare il PC e lanciare windows per ripristinare il sistema. Personalmente uso questa modalità.

![](./images/4.png)

### Scegli la dimensione della partizione Ubuntu

E' possibile scegliere quanta dimensione di spazio fisso allocare a Ubuntu e quanta lasciare per Windows. Se sei alla prima installazione di Ubuntu ti consiglio di allocare circa `100Gb` in base anche ai programmi che hai intenzione di installare

![](./images/5.png)

Clicca su `Installa` e accetta i messaggi successivi.

![](./images/6.png)

![](./images/7.png)

### Imposta la località

![](./images/8.png)

### Imposta lu tue informazioni personali

Scegli un nome per l'account e una password di accesso.

![](./images/9.png)

### Attendi la fine della procedura di installazione

![](./images/10.png)

### Riavvia il pc

![](./images/wizard-end.png)

### Togli la penna USB

Quando compare la seguente schermata (o simile), togli la penna USB e premi `Invio`

![](./images/remove-installation-media.jpg)

[SHAILESHJHA.com](https://www.shaileshjha.com/wp-content/uploads/2019/10/virtualbox_ubuntu_desktop_remove_installation_media_1.jpg)

## 7. GRUB Manager
Al riavvio, se hai scelto la modalità dual boot dovrebbe apparire la schermata del software di gestione del dual boot, `GRUB`. Una cosa del genere..

![](./images/GRUB_with_ubuntu_and_windows_vista.png)

Nel tuo caso apparirà la voce `Ubuntu` e `Windows boot manager`. Ogni volta che accenderai il PC avrai la possibilità di scegliere il sistema operativo da lanciare.

**Nota:** normalmente il software ha un timeout di circa 10 secondi. Se non si sceglie nessuna opzione sceglierà la prima che in questo caso è `Ubuntu`

## Primo avvio

Una volta avviato Ubuntu da `grub` ti chiederà di effettuare l'accesso ad un account. 

![](./images/google-account.png)

Se effettuerai l'accesso tramite google, troverai tra i documenti il link rapido a `google drive`, indicato tramite l'email 

![](./images/google-drive-repo.png)

Contemporaneamente si attiverà l'applicazione "Aggiornamenti software" che verificherà la presenza di aggiornamenti

![](./images/aggiornamenti-software-firstboot.png)

Attendi che il processo finisca e riavvia il PC.

![](./images/12.png)


# Post-Installazione

In questa seconda parte imparerai a muovere i primi passi con Ubunutu, scaricare e rimuovere software, configurare l'interfaccia grafica GNOME e utilizzare il terminale per semplici operazioni.

- [Post-Installazione](#post-installazione)
  - [Aggiornamento manuale di sistema](#aggiornamento-manuale-di-sistema)
  - [Applicazioni utili per tutti](#applicazioni-utili-per-tutti)
  - [VLC media player](#vlc-media-player)
  - [Chromium web browser](#chromium-web-browser)
  - [Telegram](#telegram)
  - [Gimp](#gimp)
  - [GNOME tweaks](#gnome-tweaks)
  - [Applicazioni utili per programmatori](#applicazioni-utili-per-programmatori)
  - [git](#git)
  - [Visual studio code](#visual-studio-code)
  - [peek - gif video recorder](#peek---gif-video-recorder)
  - [Qualche configurazione](#qualche-configurazione)
  - [Installazione/rimozione pacchetti e applicazioni.](#installazionerimozione-pacchetti-e-applicazioni)
  - [File manager Nautilus](#file-manager-nautilus)

## Aggiornamento manuale di sistema

Una volta riavviato il PC apri il terminale con il comando `Ctrl + Alt + T` oppure tramite l'applicazione "Terminale" che puoi trovare nella lista delle applicazioni.

![](./images/bash.png)

Per un aggiornamento manuale del sistema digita:

```bash
sudo apt update && sudo apt upgrade -y
```

**Devo utilizzare obbligatoriamente il Terminale? 🤔**<br>
La maggior parte delle cose interessanti con Ubuntu si fanno attraverso il Terminale ma non devi spaventarti, non ha niente a che vedere con il `prompt` dei comandi di Windows. All'inizio ti limiterai a copiare qualche comando dal web senza capire molto (immagino che molti abbiano utilizzato questo approccio, il sottoscritto compreso) e non è raro che tu possa creare dei pasticci assolutamente rimediabili ma non certo da un utente inesperto ecco perchè ti ho consigliato di installare Ubuntu a fianco di Windows, così se avrai dei problemi potrai formattare la partizione di Ubuntu e riprovarci (non nego che l'ho fatto diverse volte) oppure abbandonare se pensi che il gioco non valga la candela..


## Applicazioni utili per tutti

Prima di installare qualche applicazione interessante apri il terminale con il comando `Ctrl + Alt + T` oppure tramite l'applicazione "Terminale" che puoi trovare nella lista delle applicazioni e aggiorna il sistema con il comando:

```bash
sudo apt-get upgrade
```

Ecco una breve lista di applicazioni utili per tutti che ho deciso di riportare:
- [VLC media player](#vlc-media-player)
- [Chromium web browser](#chromium-web-browser)
- [Telegram](#telegram)
- [Gimp](#gimp)
- [GNOME tweaks](#gnome-tweaks)

## VLC media player

VLC media player è un software di riproduzione multimediale gratuito e open source, portatile, multipiattaforma e un server multimediale in streaming sviluppato dal progetto VideoLAN, [VLC - official webpage](https://www.videolan.org/vlc/index.html)

![](./images/vlc.png)


Per installarlo digita da terminale:

```bash
sudo snap install vlc
```

## Chromium web browser

Chromium è un browser per la navigazione web free e open source, [chromium - offical webpage](https://www.chromium.org/)

![](./images/chromium.png)

Per installarlo digita da terminale:

```bash
sudo apt-get install chromium-browser
```
## Telegram

Telegram è un servizio di messaggistica istantanea, videochiamata e VoIP multipiattaforma basato su cloud, [Telegram - offical webpage](https://telegram.org/)

![](./images/telegram.png)

Per installarlo digita da terminale:

```bash
sudo snap install telegram-desktop
```

## Gimp

GIMP è un editor di grafica raster gratuito e open source utilizzato per la manipolazione e l'editing di immagini o  il disegno in forma libera, [gimp - official webpage](https://www.gimp.org/)

![](./images/gimp.png)

Per installarlo digita da terminale:

```bash
sudo snap install gimp
```

## GNOME tweaks

GNOME Tweak Tool è un'estensione della shell GNOME che puoi usare per modificare l'interfaccia GNOME

Cosa puoi fare con Gnome-tweaks?<br>
Puoi cambiare font o l'aspetto della barra superiore, togliere animazioni.. e richiamare altre estensioni che ti permettondo di estendere la personalizzazione dell'interfaccia grafica

![](./images/personalizzazioni-aspetto.png)

E' possibile installarlo dall'applicazione "Ubuntu Software" cercando nella barra di ricerca "Tweaks" o "Personalizzazioni"

![](./images/gnome-tewaks.gif)

Troverete l'applicazione sotto il nome di "Personalizzazioni".



## Applicazioni utili per programmatori

Ecco una breve lista di applicazioni utili per programmatori che ho deciso di riportare:
- [git](#git)
- [Visual studio code](#visual-studio-code)
- [peek - gif video recorder](#peek---gif-video-recorder)

## git

Git è un sistema di controllo di versione distribuito gratuito e open source progettato per gestire qualsiasi progetto software, dai più piccoli ai più grandi vantando velocità ed efficienza, [git - official webpage](https://git-scm.com/)

![](./images/git.png)

Per installarlo digita da terminale:

```bash
sudo apt-get install git
```

## Visual studio code

Visual Studio Code è un editor di test gratuito realizzato da Microsoft per Windows, Linux e macOS, [VS code - offical webpage](https://code.visualstudio.com/)

![](./images/vscode.png)

Per installarlo digita da terminale:

```bash
sudo snap install code --classic
```

Riporto anche alcune estensioni utili:
- Python (ms-python.python)
- Live Server (ritwickdey.liveserver)
- JavaScript (ES6) code snippets (xabikos.javascriptsnippets)
- HTML Snippets (abusaidm.html-snippets)
- Atom One Dark Theme (akamud.vscode-theme-onedark)
- Markdown Preview Github Styling (bierner.markdown-preview-github-styles)

## peek - gif video recorder

peek è un semplice registratore di schermo che consente l'esportazione diretta in formato `.gif`. Il progetto è free e open source, [peek - offical webpage](https://github.com/phw/peek#ubuntu)

![](./images/peek.png)

Per installarlo digita da terminale:

```bash
sudo add-apt-repository ppa:peek-developers/stable
sudo apt update
sudo apt install peek
```

## Qualche configurazione

- [Installazione/rimozione pacchetti e applicazioni](#Installazionerimozione-pacchetti-e-applicazioni)
- [File manager Nautilus](file-manager-nautilus)

## Installazione/rimozione pacchetti e applicazioni.

Ubuntu non ha un software equivalente a windows come `Disinstalla un programma` da `Pannello di controllo`. Molte applicazioni puoi trovarle su **Ubuntu Software** e da questo centro è possibili disinstallarle.

![language](./images/ubuntu-software.png)

Molte altre invece, trovate sul web, è probabile che tu le abbia installate tramite il comando da terminale:

```bash
sudo apt install [package name].
```

In questo caso per disinstallarle devi digitare:

```bash
sudo apt remove [package name].
sudo apt autoremove.
```

## File manager Nautilus

Nautilus è il file manager di ubuntu. Di default la visualizzazione di file e cartelle è disposta orizzontalmente.
E' possibile cambiare la visualizzazione delle cartelle, le opzioni di antemprima dei file ed altre preferenze generali  dai tre tasti in alto a destra.

In alto, centralmente, Nautilus mostra il percorso attuale detto anche `path-address` o semplicemente `path`. Premendo `Ctrl + L`, il path diventa editabile ed è possibile inserire un percorso specifico (utile per raggiungere velocemente una directory). 

![](./images/nautilus-default.png)

Personalmente ho preferito abilitare di default l'opzione del path editabile. Se vuoi farlo pure tu digita da terminale: 
```bash
gsettings set org.gnome.nautilus.preferences always-use-location-entry true
```

Se vuoi tornare all'opzione di default digita:
```bash
gsettings set org.gnome.nautilus.preferences always-use-location-entry false
```

Inoltre ho impostato la visualizzazione di file nascoti e, dal menu' `preferenze/viste/viste a elenco`, l'opzione `Consentire l'espansione delle cartelle`. Il risultato è il seguente.

![](./images/nautilus-custom.png)

Un'altra cosa molto utile è richiamare il file manager da terminale. per far ciò basta digitare da terminale 
```bash
nautilus .
```

In questo modo aprirà tramite il file manager il path attuale a cui punta il terminale

![](./images/nautilus-bash.gif)

**Osservazione:** E' sempre possibile richiamare un'applicazione da terminale digitando il nome di esecuzione (che non coincide in generale con il nome esteso)

sudo apt remove [package name].
sudo apt autoremove






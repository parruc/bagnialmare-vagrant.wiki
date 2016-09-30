# A cosa serve #

Per avere un ambiente di sviluppo il più uguale possibile a quello di produzione (i.e. stesse versioni, stesso DB stesso OS) abbiamo creato questo progetto che, con virtualbox e vagrant installati, crea e lancia in modalità headless una macchina virtuale quasi uguale a quella di produzione.

# Cosa usa #

* [Virtualbox](https://www.virtualbox.org/) Virtual machine
* [Vagrant](http://downloads.vagrantup.com) Configurazione VM
* [Saltstack](http://saltstack.com/community.html) Installazione e configurazione OS e software
* [Salty vagrant](https://github.com/saltstack/salty-vagrant) plugin per usare saltstack con vagrant

# Istruzioni per tutti #

* Scaricare ed installare [Virtualbox](https://www.virtualbox.org)

* Scaricare ed installare [Vagrantup](http://downloads.vagrantup.com)

Su linux:
```
#!bash
vagrant plugin install vagrant-salt
git clone https://<yourusername>@bitbucket.org/parruc/4hm-salty-vagrant.git
cd 4hm-salty-vagrant
vagrant up
```

Su windows:
* Scaricare e decomprimere [Il file in branches->master](https://bitbucket.org/parruc/4hm-salty-vagrant/downloads)
* Andare su start, cercare o aprire 'cmd' e posizionatevi nella cartella appena estratta
```
#!bash
vagrant.bat plugin install vagrant-salt
vagrant up
```

# Istruzioni per gli sviluppatori #
Per montare in locale la directory di sviluppo presente sulla VM e preparare l'ambiente editate lo script 'prepare_development.sh' mettendo i voistri paramentri e poi lanciatelo.

# Il risultato #

In questo modo si ottiene una macchina virtuale locale facilmente ricreabile. Tutte le operazioni che si vogliono fare sull'ammbiente di sviluppo vanno fatte dentro la macchina virtuale. Non serve un checkout locale del codice del progetto perché verrà usato quello dentro la VM.

Per loggarsi con ombrelloni nella nella VM basta fare.

```
#!bash
vagrant ssh
sudo su -l ombrelloni
```

# Spiegazione base di saltstack #

## Pros&Cons ##

### Pros ###

* ambienti esattamente identici di sviluppo tra di noi
* ambienti praticamente uguali tra sviluppo e produzione
* facilità di deploy
* Facilità nel replicare/ricreare l'intero stack se qualcosa si "rompe bbbbrutto"

### Cons ###
* Sovrastruttura e overhead notevole
* Ogni volta che si vuole fare una modifica all'architettura bisogna formalizzarla nel linguaggio di saltstack

## Com'è fatto ##
Tutto ciò che riguarda saltstack stà nella direcory salt. Essa si compone del file minion.conf che esprime il setup di saltstack sulla macchina virtuale su cui sarà installto edi 2 directory: pillar e salt che vediamo nel dettaglio.
Tutto ciò che è esterno alla directory salt riguarda Vagrant

### Pillar ###

La directory pillar contiene i "parametri" dell'installazione. All'interno c'è un file top che richiama:

* django per i parametri dell'installazione di django e la genreazione del settings.py
* git per la configurazione del repository
* nginx per la configurazione del web server
* postgres per la configurazione e gli utenti del DB
* supervisor per la configurazione del process control system
* users per le credenziali degli utenti di sistema
* uwsgi per la configurazione dell'application server
* virtualenv per la lista dei pacchetti da installare nel virtualenv

### Salt ###

La directory salt contiene le configurazioni vere e proprie che usano i parametri pillar. All'interno c'è un file top che richiama:

* django per creare il file di settings, creare la configurazione wsgi, lanciare tutti gli script necessari alla prima creazione del DB, creare documentazione e coverage report
* git setta le chiavi private e pubbliche per il checkout in sola lettura e tiene aggiornato il repository nella VM
* lib installa le dipendenze di sistema
* nginx crea il file di configurazione nginx /etc/nginx/available-sites e lo linka dentro /etc/nginx/enabled-sites, crea e configura le pagine di errore, configura le directory statiche a cui risponde direttamente lui e proxa le altre richieste allo stack wsgi.
* postgres crea il template per DB che supportino il "geo", crea e configura il DB, gli utenti ed i diritti di accesso
* supervisor crea il file di configurazione per supervisor e si assicura che il processo giri correttamente
* users crea gli utenti con le loro belle home, password ed ssh keys e setta .bahrc e .vimrc
* uwsgi crea il file di configurazione per uwsgi
* virtualenv installa il virtualenv e si assicura che i requirements espressi nel suo pillar siano soddisfatti


# La macchina virtuale risultante #
## Gli utenti ##
Gli utenti della macchina virtuale sono:

* root

    * home: /root
    * pass: vagrant (mi pare)
    * uso: utente di root
    * particolrità: è DIO

* vagrant

    * home /home/vagrant
    * pass: vagrant
    * uso: login nella VM
    * particolarità: è un paswordless sudoer

* ombrelloni

    * home: /var/www/ombrelloni
    * pass: impestata scritta in un pillar di saltstack
    * uso: proprietario della codebase e dei file statici.
    * particolarità: utente che fa girare processi. Dovrebbe avere meno diritti possibili

## I processi ##

### Nginx ###
Web server che gestisce le risorse statiche in autonomia e, per la parte dinamica proxa su una soket in cui c'è uwsgi in ascolto.
Solo root può lavorarci.

### uWSGI ###
Gestore wsgi che sta tra nginx e django utile punto di eventuale scalabilità orizzontale. Usa
Solo root può lavorarci.

### django ###
Webapp dei bagni. Per una descrizione più specifica si veda il repository specifico.
Solo ombrelloni dovrebbe lavorare qua dentro

### supervisord ###
Gestore dei processi che permette di avviare, riavviare, fermare e in generale gestire i processi demoni. 
Solo root può usarlo
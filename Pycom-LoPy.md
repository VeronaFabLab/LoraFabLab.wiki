Welcome to the LoraFabLab wiki!

# Preview
Documentazione riguardante le schede embedded Pycom "LoPy" e le modalità di trasmissione dati. In questo manuale verranno utilizzate delle scorciatoie sintattiche: con **_LoPy_** o **_scheda_** si intende la **scheda embedded LoPy**, con **_Board_** si intende l'**Expansion Board**.

![Preview](https://www.mediafire.com/convkey/5a13/fuhu439pxfahgmt6g.jpg)

# Prerequisiti
## Scheda LoPy
* Scheda embedded LoPy
* Antenna
* Expansion Board
* Cavetti
* Cavo USB
* Alimentazione 5V (USB)
* Atom con plugin PyMakr
    ##### (Per sensore temperatura)
* Sensore OneWire DS18B20
* Resistenza 4.7 KOhm

# Configurazione hardware
Per l'utilizzo della scheda embedded LoPy è necessario l'assemblaggio su Expansion Board per riuscire ad alimentare la stessa e a permettere il collegamento di eventuali pin.

Il led della LoPy è rivolto verso la presa USB della Expansion Board (verificabile anche direttamente dal pinout stampato sulle schede) ed **è necessario**, per evitare cortocircuiti, collegare sempre l'antenna segnale nel pin a fianco del led della LoPy prima dell'accensione.

![Antenna](https://www.mediafire.com/convkey/5b6a/976h6l1n4d4jflq6g.jpg)

# Configurazione software
## Plugin Pymakr
La gestione della LoPy può avvenire in diversi modi: ad essa si può accedere alla memoria interna attraverso FTP per la gestione diretta dei file presenti o attraverso l'IDE dedicata.

Attualmente l'IDE è presente come plugin di ATOM e di Visual Studio Code e può essere installata dai rispettivi marketplace cercando `Pymakr`; Il plugin è in continuo sviluppo e pertanto alcune etichette e/o funzioni potrebbero non corrispondere a ciò descritto in questa wiki o funzionare correttamente.

L'IDE permette di scaricare i files attualmente presenti nella memoria interna, sincronizzare nuovi file o verificare la versione firmware della scheda o il nome della rete wireless che crea.
Al primo avvio l'IDE è configurata per collegarsi alla LoPy attraverso un indirizzo IP che corrisponde a quello che ha la scheda quando si è collegati con il pc alla rete wireless che crea, composta da SSID corrispondente all'identificativo (Es: `da2c`) con password `www.pycom.io`.
È possibile cambiare questa opzione sia globalmente che relativamente al progetto dalle impostazioni del plugin con la scelta di una porta seriale fisica o della wifi.

Nella barra superiore del plugin sono presenti varie voci:
 - Upload
 - Download
 - Run
 - Disconnect
 - Settings

`Upload`: Carica nella memoria della LoPy l'intera cartella di lavoro attualmente attiva e riavvia la board. Effettua anche ciò che si può paragonare ad un "`git push`" con ciò già salvato sulla scheda in modo tale da eliminare eventuali file e/o cartelle rimosse e modificare altri file.
È necessario che siano presenti nella root del progetto il file `main.py` e `boot.py`, quest'ultimo eventualmente lasciato vuoto. Per sincronizzare una determinata cartella modificare il parametro nelle opzioni del plugin.
Per impostazione predefinita il limite di upload è di 350kb e vengono sincronizzati solo file con estensione `py, txt, log, json, xml`.

`Download`: Opposto a `Upload`, scarica nella directory di lavoro ciò che è presente nella memoria della scheda.

`Run`: permette di eseguire il codice in tempo reale senza necessità di "upload" direttamente sulla board ma è limitato a librerie integrate nativamente in MicroPython o già caricate in memoria.
È inoltre l'unico modo per leggere `print()` o eventuali errori/exception a terminale. È possibile usarlo anche come REPL, ovvero come console istantanea a tutti gli effetti.
Esempio: La libreria `onewire.py` non è ancora sincronizzata e provo ad eseguire il codice -> restituirà un errore sulla libreria mancante.

`Disconnect`: Disconnette l'attuale sessione attiva sia via cavo sia via wireless

`Settings`: Apre le impostazioni globali o di progetto

## Aggiornamento firmware
Come ogni prodotto tecnologico, il firmware è soggetto a bug e pertanto è costantemente supportato dalla casa madre. Ad oggi, noi tester abbiamo visto e provato molte versioni e non sempre un update risolveva bug, ma magari ne introduceva di più gravi.
In ogni caso consigliamo altamente l'aggiornamento firmware da effettuarsi attraverso lo strumento fornito. Il tool gira su Windows, Mac e Linux ma noi siamo dovuti ricorrere a Windows perché su Linux non trova alcune librerie di Python2. In versione beta
è disponibile sul forum una nuova e riprogettata GUI dedicata per Linux non ancora rilasciata ufficialmente.

### Flash
TODO
Welcome to the LoraFabLab wiki!

# Preview
Documentazione riguardante le schede embedded Pycom "LoPy" e le modalità di trasmissione. In questo manuale verranno utilizzate delle scorciatoie sintattiche: con **_LoPy_** o **_scheda_** si intende la **scheda embedded LoPy**, con **_Board_** si intende l'**Expansion Board**.

# Prerequisiti
* Scheda Embedded LoPy
* Antenna
* Expansion Board
* Cavetti
* Cavo USB
* Alimentazione 5V
* Atom con plugin PyMakr
    ##### (Per sensore temperatura)
* Sensore OneWire DS18B20
* Resistenza 4.7 KOhm

# Montaggio hardware
Per l'utilizzo della scheda embedded LoPy è necessario l'assemblaggio su Expansion Board per riuscire ad alimentare la stessa e a permettere il collegamento di eventuali pin.

Il led della LoPy è rivolto verso la presa USB della Expansion Board (verificabile anche direttamente dal pinout stampato sulle schede) ed **è necessario**, per evitare cortocircuiti, collegare sempre l'antenna segnale nel pin a fianco del led della LoPy prima dell'accensione.

# Configurazione software
La gestione della LoPy può avvenire in diversi modi: ad esse si può accedere alla memoria interna attraverso FTP per la gestione diretta dei file presenti o attraverso l'IDE dedicata.

Attualmente l'IDE è presente solamente per l'editor ATOM ed è in continuo sviluppo; per questo alcune etichette e/o funzioni potrebbero non corrispondere o funzionare correttamente.

L'IDE permette di scaricare i files attualmente presenti nella memoria interna, di caricare nuovi file e di verificare la versione firmware della scheda o il nome della rete Wi-Fi.
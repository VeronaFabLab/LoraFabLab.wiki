Welcome to the LoraFabLab wiki!

# Preview
Documentazione riguardante le schede embedded Pycom "LoPy" e le modalità di trasmissione. In questo manuale verranno utilizzate delle scorciatoie sintattiche: con **_LoPy_** o **_scheda_** si intende la **scheda embedded LoPy**, con **_Board_** si intende l'**Expansion Board**.

# Prerequisiti
## Scheda LoPy
* Scheda Embedded LoPy
* Antenna integrata nel kit
* Expansion Board
* Cavetti
* Cavo USB
* Alimentazione 5V
* Atom con plugin PyMakr
    ##### (Per sensore temperatura)
* Sensore OneWire DS18B20
* Resistenza 4.7 KOhm

## Scheda RN2483
* Arduino (per questo esempio è stato utilizzato Arduino Uno)
* Antenna integrata nel kit
* Scheda RN2483
* Cavetti
* Cavo USB type B
* IDE Arduino 
* Sensore OneWire DS18B20
* Resistenza 4.7 KOhm

# Montaggio hardware
## Scheda LoPy
Per l'utilizzo della scheda embedded LoPy è necessario l'assemblaggio su Expansion Board per riuscire ad alimentare la stessa e a permettere il collegamento di eventuali pin.

Il led della LoPy è rivolto verso la presa USB della Expansion Board (verificabile anche direttamente dal pinout stampato sulle schede) ed **è necessario**, per evitare cortocircuiti, collegare sempre l'antenna segnale nel pin a fianco del led della LoPy prima dell'accensione.

## Scheda RN2483
Per l'utilizzo della scheda RN2483 è necessario utilizzare una scheda Arduino su cui elaborare i dati per poi inviarli successivamente. Con dei cavetti bisogna collegare le seguenti porte sulle due schede in modo da permettere ad Arduino di trasmettere i dati mediante la board RN2483 utilizzando LoRa.

 * RN2xx3 <--> Arduino
 * Uart TX <--> 10
 * Uart RX <--> 11
 * Reset <--> 12
 * Vcc <--> 3.3V
 * Gnd <--> Gnd

# Configurazione software
La gestione della LoPy può avvenire in diversi modi: ad esse si può accedere alla memoria interna attraverso FTP per la gestione diretta dei file presenti o attraverso l'IDE dedicata.

Attualmente l'IDE è presente solamente per l'editor ATOM ed è in continuo sviluppo; per questo alcune etichette e/o funzioni potrebbero non corrispondere o funzionare correttamente.

L'IDE permette di scaricare i files attualmente presenti nella memoria interna, di caricare nuovi file e di verificare la versione firmware della scheda o il nome della rete Wi-Fi.
# **Guida per scheda cheda RN2483**
# Requisiti per la realizzazione
* Arduino (per questo esempio è stato utilizzato Arduino Uno)
* Antenna integrata nel kit
* Scheda RN2483
* Cavetti
* Cavo USB type B
* IDE Arduino 
* Sensore OneWire DS18B20
* Resistenza 4.7 KOhm

# Configurazione hardware
Per l'utilizzo della scheda RN2483 è necessario utilizzare una scheda Arduino su cui elaborare i dati per poi inviarli successivamente. Con dei cavetti bisogna collegare le seguenti porte sulle due schede in modo da permettere ad Arduino di trasmettere i dati mediante la board RN2483 utilizzando LoRa.

 * RN2xx3 <--> Arduino
 * Uart TX <--> 10
 * Uart RX <--> 11
 * MCLR <--> 12
 * Vcc <--> 3.3V
 * Gnd <--> Gnd
 --------------------
 * Sensore OneWire DS18B20 <-> PIN 2 Arduino
![Collegamenti tra i due dispositivi](https://raw.githubusercontent.com/VeronaFabLab/LoraFabLab/master/Microchip_rn2903/Immagini/Collegamento.png)

# Installazzione del firmware
Una volta aver cablato il vostro Arduino al modulo Microchip_rn2903 scaricate la repository e unzippate la cartella Microchip_rn2903.
La cartella è strutturata nel seguente modo:
```
Microchip_rn2903/
├── Immagini
│   └── Collegamento.png
├── Librerie
│   ├── Arduino-Temperature-Control-Library-master.zip
│   ├── OneWire.zip
│   └── RN2483-Arduino-Library-master.zip
└── Lora_Micro
    └── Lora_Micro.ino
```
Recatevi nella cartella Lora_Micro e aprite il file .ino,dopodichè aggiungete mediante zip le seguenti librerie:
* RN2483-Arduino-Library-master
* OneWire
* Arduino-Temperature-Control-Library-master
Se non avete ben chiaro come aggiungere le librerie leggete questa piccola guida: 

[Guida su come aggiungere una libreria ](https://www.arduino.cc/en/Guide/Libraries)

Una volta importate le librerie recatevi sulla console TTN e prendete dal vostro dispositivo i parametri per la connessione,una volta copiati sostituite questa parte di codice con i nuovi valori:

![Sezione da cui copiare i parametri](https://raw.githubusercontent.com/VeronaFabLab/LoraFabLab/master/Microchip_rn2903/Immagini/keys.png)

```
  /*
   * OTAA: initOTAA(String AppEUI, String AppKey);
   * Copiare i codici dati dalla console TTN in fondo alla pagina qui:*/
   const char *appEui = "70B3D57ED000xxxx";
   const char *appKey = "C94BA7258716D9402CC3C8BFE27xxxxx"; 
```
Verificate se il codice non presenta errori sintattici e una volta terminato caricate il firmware.

Per interfacciarvi al dispositivo aprite il monitor seriale e settate il bound Seriale a 57600, vi appariranno stampate a video tutte le informazioni su ciò che sta accadendo e sullo stato del vostro dispositivo.

Ecco ciò che vedrete una volta avviato:

```
Startup
Quando usi OTAA, registra questo DevEUI: 
0004A30B0019xxxx
versione firmware RN2xx3:
RN2483 1.0.1 Dec 15 2015 09:38:09
Connettendomi a TTN...
appEui: 70B3D57ED000xxxx
appKey: C94BA7258716D9402CC3C8BFE27xxxxx
```
**IMPORTANTISSIMO: COPIATE LA STRINGA ALFANUMERICA SOTTO 'Quando usi OTAA, registra questo DevEUI: ' E INCOLLATELA NEL DEVEUI DELLA CONSOLE TTN SENZA QUEL PARAMTRO SETTATO IL DISPOSITIVO NON SI CONNETTERÀ**


Questo è un semplice esempio di cosa dovrebbe apparirvi sul monitor seriale una volta avvenuta la connessione

```
Startup
Quando usi OTAA, registra questo DevEUI: 
0004A30B0019xxxx
versione firmware RN2xx3:
RN2483 1.0.1 Dec 15 2015 09:38:09
Connettendomi a TTN...
appEui: 70B3D57ED000xxxx
appKey: C94BA7258716D9402CC3C8BFE27xxxxx
Connesso a TTN correttamente
 Recupero la temperatura...Temperatura: 22.31--Trasmettendo-->
 Recupero la temperatura...Temperatura: 22.25--Trasmettendo-->
 Recupero la temperatura...Temperatura: 22.25--Trasmettendo-->
 Recupero la temperatura...Temperatura: 22.25--Trasmettendo-->
```
Speriamo di esservi stati utili e vi auguriamo di continuare la strada dei Makers

## Enjoy the firmware and make good things

###                                Riccardo Bussola
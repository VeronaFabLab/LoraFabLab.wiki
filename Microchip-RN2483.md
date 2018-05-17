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
![Collegamenti tra i due dispositivi](https://raw.githubusercontent.com/VeronaFabLab/LoraFabLab/master/Microchip_rn2903/Immagini/Collegamento.png)

# Installazzione del firmware
Una volta aver connesso il vostro Arduino al modulo Microchip_rn2903 recatevi nella sezione a lei dedicata all'interno della repository. SCaricate i 
Aprire l'IDE di Arduino e aggiungere mediante zip le seguenti librerie:
* RN2483-Arduino-Library-master
* OneWire
* Arduino-Temperature-Control-Library-master
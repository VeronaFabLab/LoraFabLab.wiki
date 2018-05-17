Per elaborare i dati inviati a server TTN da schede embedded Lora si può sfruttare la potenza di Node-Red, strumento di sviluppo basato su NodeJS e gestito da blocchi collegabili fra di loro.
# Installazione
Node-Red è disponibile praticamente per ogni piattaforma. Le istruzioni indicate di seguito si applicano a pc desktop e laptop Ubuntu. Per altri OS sono disponibili informazioni sui siti ufficiali dei prodotti.

Per prima cosa è necessario che sia installato NodeJS, verificabile con il comando `node -v`; se non installato procedere con il comando `sudo apt-get install -y build-essential nodejs`.

Successivamente si può procedere con l'installazione di Node-Red con il comando `sudo npm install -g --unsafe-perm node-red`.  
A questo punto è necessario installare il modulo per lavorare su TTN.
Ad oggi, la versione più recente `2.0.4` crea problemi riguardanti la retrocompatibilità dovuta ad una completa riscrittura delle etichette e del funzionamento quindi si consiglia l'utilizzo della versione `2.0.1`.  
Installare quindi `node-red-contrib-ttn` digitando 
```bash
cd $HOME/.node-red
npm install node-red-contrib-ttn@2.0.1
```

# Utilizzo
A questo punto è possibile avviare il server digitando `node-red` nel terminale.  
Navigare nel browser all'indirizzo `http://localhost:1880`

TODO
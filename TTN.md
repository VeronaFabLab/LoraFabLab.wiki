# Confugurazione di TTN
## Aggiungere un' applicazione

I dispositivi possono comunicare solo con le applicazioni a cui sono registrati. Prima di registrare un dispositivo è necessario creare un' applicazione.
Per fare questo, nella console cliccare *** Add Application ***

![Schermada di creazione App](https://www.thethingsnetwork.org/docs/applications/add-application.png) 

* Per l' **Application ID** è necessario scegliere un ID unico ed univoco     composto da lettere minuscole e numeri che non abbia una sequenza di '-' e '_' consecutivi

* Per l' **Add Application**  non sono presenti limitazioni

* Lasciare  il checkbox spuntato per registrare in modo automatico l'applicazione alla tua regione di default

Infine cliccare **Add Application** per completare l'operazione.
Verrai reidirizzato su una nuova pagina dove potrai generare l'**App EUI** e l'**Access Keys**

## Registrazione di un nuovo disposivo 

Prima che un dispositivo possa comunicare via TTN è necessario registrarlo all'interno di un'applicazione 

### Configurazione di OTAA 

Per utilizzare Over The Air Activation bisogna regisrare il dispositivo con il suo Device EUI. Segui le istruzioni relative al tuo dispositivo per sapere la procedura più idonea per ottonere il Device EUI .

![ ](https://www.thethingsnetwork.org/docs/devices/register-device.png  "Configurazione OTAA")

Una volta loggati nella Console TTN  apri l'applicazione che hai precedentemente creato e clicca **register device**.

* Per il **Device ID**  scegliere (solo per l'applicazione) un ID univoco composto da lettere minuscole e numeri che non abbia una sequenza di '-' e '_' consecutivi
* Per il **Device EUI** copia e incolla ciò che hai ottenuto dal tuo dispositivo 
* Lascia che l' **App Key** venga generata
* Per l'**App EUI** seleziona EUI da quelli della lista

Infine clicca **Register** per completare l'operazione


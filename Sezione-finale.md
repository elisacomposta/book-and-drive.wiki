
## **Sezione Finale**

### Diagramma infrastrutturale del deploy

![SystemArchitecture](https://user-images.githubusercontent.com/99673279/172041913-6986fe4f-2852-45fc-8cf4-95b97857751e.png)
<br>

La struttura dell'applicazione è stata organizzata in questo modo:
1. A sinistra nell'immagine (lato client) abbiamo il browser dell'user che utilizza le parti di frontend fornite dal server. Il Browser permette l'invio delle informazioni necessarie per l'utilizzo dei servizi offerti.
2. Centralmente nell'immagine (lato server) abbiamo il backend e il frontend della nostra applicazione rilasciata al pubblico sulla piattaforma di hosting in cloud, Heroku. Il frontend, all'interno della cartella _static_, è composto da pagine statiche e da script di javascript che vengono inviati al Browser del client se richiesti. Il backend contiene la gestione delle richieste e delle risposte HTTP, la parte di gestione del Database e le API, che sincronizzano tutti questi sistemi utilizzati.  
3. La terza parte della webApplication è la parte di storage permanente dei dati. Questo ruolo è vestito dal servizio MongoDB in Cloud di Atlas. Il database e il backend, pur risiedendo in zone diverse del Cloud, vengono considerati comunque come facenti parte del lato server. 

### CI/CD
Per quanto riguarda la CI, ci siamo preoccupati di mantenere sempre aggiornata la nostra Web Application con codice testato e funzionante. In particolare, grazie al servizio Git-Actions fornito da Github, abbiamo indicato che il deploy di nuovo codice su Heroku della nostra applicazione deve prima passare i test gestiti attraverso il framework "jest". Git-Actions si occupa di testare il nuovo codice inserito nel branch "MAIN" e per farlo si avvale di un database di testing diverso dal database su cui vengono fatte le effettive operazioni degli utilizzatori della nostra applicazione.<br>

## Stack tecnologico utilizzato
I linguaggi di programmazione utilizzati per sviluppare il nostro progetto sono stati:<br>
- HTML
- Javascript
- NodeJS

NodeJS in particolare è stato utilizzato in fase di produzione dell'applicazione, con i seguenti framework:
1. Express: per gestire richieste http
2. Body-parser: per gestire il corpo delle richieste HTTP Post
3. Cors: per gestire richieste di domini differenti
4. Jsonwebtoken: per gestire la generazione e la validazione dei token utilizzati in fase di autenticazione e utilizzo delle API
5. Mongoose: per interagire con il database MongoDB in cloud oppure in locale
6. Dotenv: per gestire le variabili d'ambiente dell'applicazione


In fase di sviluppo, invece, ai framework precedenti sono da aggiungere i seguenti framework di NodeJS:
1. Jest: per la gestione dei test 
2. Supertest: per testare le API

<br>

## Conclusioni

Durante lo sviluppo dell’intero progetto, la prova sul campo di molte tecniche ha permesso di assimilarle meglio e di poter capire a pieno il vantaggio che esse portano. Il modello Scrum è stato a nostro avviso essenziale per la corretta riuscita del progetto, in quanto crediamo che la comunicazione e la collaborazione fra i membri del team sia di vitale importanza, tanto quanto la comunicazione con il customer finale. Ogni membro del team ha inoltre appreso ogni parte che compone lo sviluppo di un software, partendo dalla definizione del design, all’implementazione del backend, del frontend fino al deploy, permettendo anche di scoprire la parte che più preferiscono e su cui dedicheranno uno studio futuro più approfondito.<br>
L’applicazione da noi sviluppata si è rivelata al di sopra delle nostre aspettative, considerando che le conoscenze di partenza dei linguaggi di programmazione utilizzati era pressoché nulla. L'impegno nel tempo che avevamo a disposizione e la costanza ci hanno permesso di completarla per tempo, con professionalità e con completezza, raggiungendo il compimento di ogni obbiettivo prefissato nei documenti "Backlog" redatti e nei quotidiani meeting tenuti.
Questa esperienza ci ha permesso di avere una panoramica generale di come lo sviluppo di un software viene organizzato e ha consentito a ciascuno di noi di vivere in prima persona ogni fase di questa progettazione, rendendoci consapevoli e facendoci assaporare quelle che potrebbero essere le attività quotidiane di un team di sviluppatori.
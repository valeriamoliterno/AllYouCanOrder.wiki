# Diagramma infrastrutturale del deploy finale
https://docs.google.com/document/d/1tBERrqxLs8x-CyyZinoVRHQQ6hT3f4W5lQd5saFtWM0/edit?usp=sharing
# CI/CD
Dopo vari tentativi di utilizzo di TravisCI (e varie richieste di inserimento di carte di credito) abbiamo deciso di spostare il nostro testing di continous integration nella sezione "action" di gitHub come spiegato a lezione. 
Nonostante i testing avessero risultato positivo, l'action non veniva mai completata a causa di problemi con funzioni asincrone che non venivano terminate. 
è possibile ritrovare lo script per l'attivazione delle actions al path "AllYouCanOrder/.github/workflows/node.js.yml"
# stack tecnologico utilizzato
* **jest:**
> Utilizzato per i testing
> https://www.npmjs.com/package/jest
* **supertest: **
> Utilizzato per i testing
> https://www.npmjs.com/package/supertest
* **jsonwebtoken:**
> Utilizzato per gestire i tokens, creati nel login e nella registrazione
> https://www.npmjs.com/package/jsonwebtoken
* **mongoose:**
> Utilizzato per accedere a mongodb
> https://www.npmjs.com/package/mongoose
* **express:**
> https://www.npmjs.com/package/express
# Conclusioni 
Ci piacerebbe poter sviluppare e rendere fruibile al pubblico la nostra applicazione. Ai fini dell'esame ci siamo concentrati di più sul backend (apis) ma ci piacerebbe migliorare la parte di front-end per ottenere un'applicazione bella e piacevole oltre che funzionale. Sicuramente sarebbero da implementare numerose altre funzionalità e soprattutto migliorare il livello di sicurezza. 

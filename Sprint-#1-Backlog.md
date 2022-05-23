## Goal 
Il nostro proposito per questo sprint è di creare lo scheletro della nostra applicazione che deve funzionare localmente: ciascun codice non deve per forza interagire con quello di tutti i membri. 
Punteremo alle operazioni di base, con focus sui metodi REST, sulla creazione dello schema del database e sulle queries su questo. 
Ignoreremo per questo sprint la documentazione delle API su APIARY, facendone comunque il design e testando le API con Postman. 
Ci proponiamo di fare almeno un design di base, lasciando facoltativo un migliore sviluppo front-end. Questo verrà infatti migliorato durante il secondo sprint. 
Ignoriamo, inoltre, per questo sprint anche il testing e il deploy. 

## Sprint Planning 
(Commentare aspetti rilevanti del meeting + inserire link allo Sprint Backlog con 
tabella e burndown chart)
In primo luogo, abbiamo effettuato un meeting di due ore (1 per settimana di sprint), in cui sono state decise le seguenti cose: 
* Definizione di done 
> che è stata inserita nella sezione generale
* Stesura del goal
> che è stato inserito qui sopra
* Decisione delle ore 
> Ciascuno di noi ha fatto una stima delle ore che poteva dedicare al progetto durante questo sprint. 
> Il totale è arrivato a 100 ore. 
* Estimate
> Utilizzando la strategia del planning poker, abbiamo stimato le ore previste per ciascun task.
* How to
> Lavorando singolarmente, ognuno ha scritto una parte degli how to, che sono poi stati letti davanti a tutti ed eventualmente modificati. 
* Estimate per task
> Abbiamo suddiviso ciascuna user story in 7 task e assegnato i relativi estimate per ognuno. 
* Divisione del lavoro
> Ognuno ha espresso le proprie preferenze per i task da svolgere e abbiamo cercato di dividerli equamente (fallendo miseramente, vedere ultimo paragrafo). 

### Sprint backlog
In questa tabella sono presenti le stime che abbiamo effettuato durante il primo meeting. 
Nel corso del lavoro abbiamo realizzato che avevamo sottostimato molti tasks e strutturato male alcune user stories. Abbiamo quindi deciso di creare una seconda tabella "aggiornata" più fedele al tempo e alle modalità del lavoro effettivamente svolto. (per maggiori informazioni, invitiamo a guardare la sezione sprint retrospective)

#### Sprint backlog: tabella meeting 
https://docs.google.com/spreadsheets/d/1UeDW9r3nrLbDtdML5IXxRFP1XNv7O4klWC5oLYSWaC4/edit?usp=sharing
#### Sprint backlog: tabella aggiornata con valori effettivi
https://docs.google.com/spreadsheets/d/1tFCUHles7Wc6MoY_qcLK2qiQx2_eJzNddwfWx5i5uX4/edit?usp=sharing

#### Burndown chart:
Dal momento che abbiamo cambiato lo sprint backlog abbastanza presto, abbiamo basato la nostra burndown chart sulla seconda tabella. 
![image](https://user-images.githubusercontent.com/90142421/169824616-024ed344-c9d1-473e-b82f-ac4f7023c7c5.png)

## Test cases 
(Inserire link allo spreadsheet dei test cases per lo sprint)

## Sprint review 

(Commentare aspetti rilevanti del meeting: demo e discussione successiva)
## Product backlog refinement 
(Commentare aspetti rilevanti del meeting e variazioni al product 
backlog)
## Sprint retrospective 
(Commentare conclusioni del meeting, cosa ha funzionato, cosa no, adozione 
di pratiche “agile”, dinamiche di gruppo, spunti per il prossimo sprint, etc.)

Le ore dei task non comprendono tutte le ore per familiarizzare con i tool e i linguaggi che non conoscevamo prima di questo corso. 
Questo ha portato a impiegare molte più ore delle 100 inizialmente previste. 
Inoltre, durante uno dei daily scrum effettuati nella prima parte dello sprint, ci siamo accorti di una criticità: la user story "ordine" sarebbe dovuta essere divisa in cinque user stories più piccole: 
* mostra ordine
* menu
* aggiunta a carrello
* rimozione da carrello
* inviare ordine
Abbiamo deciso di far tenere alla stessa persona tutte e cinque le stories, poiché sono tutte strettamente connesse e sarebbe stato impossibile svolgerne una senza lo sviluppo delle altre. Inoltre, la base del codice era già stata imbastita per tutte. 
Questo ha comportato che un membro del gruppo svolgesse molto più lavoro di quello previsto. La suddivisione della mole di lavoro verrà quindi aggiusta ridimensionandola durante il secondo sprint. 
Infine, abbiamo sottostimato le ore da dedicare a ciascun task.
Abbiamo quindi creato una tabella aggiornata, in cui riportiamo la nuova suddivisione e le effettive ore impiegate per ciascun task. 
Questa è riportata insieme all'originale tabella degli estimate nella sezione "Sprint backlog" di "Sprint planning". 

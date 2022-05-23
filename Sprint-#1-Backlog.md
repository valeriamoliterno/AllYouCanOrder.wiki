## Goal 
Il nostro proposito per questo sprint è creare lo scheletro della nostra applicazione che deve funzionare localmente: ciascun codice non deve per forza interagire con quello di tutti i membri. 
Punteremo alle operazioni di base, con focus sui metodi REST, sulla creazione dello schema del database e sulle queries su quest'ultimo. 
Ignoreremo per questo sprint la documentazione delle API su APIARY, facendone comunque il design e testando le API con Postman. 
Ci proponiamo di fare almeno un design di base, lasciando facoltativo un migliore sviluppo front-end. Questo verrà infatti migliorato durante il secondo sprint. 
Ignoriamo, inoltre, per questo sprint anche il testing e il deploy. 

## Sprint Planning 
In primo luogo, abbiamo effettuato un meeting di due ore (1 per settimana di sprint), in cui sono state decise le seguenti cose: 
* Definizione di done 
> che è stata inserita nella sezione generale
* Stesura del goal
> che è stato inserito qui sopra
* Decisione delle ore 
> Ciascuno di noi ha fatto una stima delle ore che poteva dedicare al progetto durante questo sprint. 
> Il totale è arrivato a 130 ore. 
* Estimate
> Utilizzando la strategia del planning poker, abbiamo stimato le ore previste per ciascun user story.
* How to demo
> Lavorando singolarmente, ognuno ha scritto una parte degli how to demo, che sono poi stati letti davanti a tutti ed eventualmente modificati. 
* Estimate per task
> Abbiamo suddiviso ciascuna user story in 7 tasks e assegnato i relativi estimate per ognuno. 
* Divisione del lavoro
> Ognuno ha espresso le proprie preferenze per i task da svolgere.

### Sprint backlog
Durante il primo meeting ci siamo accorti di una criticità: la user story "ordine", come definita nella milestone 4, sarebbe dovuta essere divisa in cinque user stories più piccole: 
* mostra ordine
* menu
* aggiunta a carrello
* rimozione da carrello
* inviare ordine
Abbiamo inoltre realizzato che avevamo sottostimato molti tasks. Abbiamo quindi deciso di creare una nuova tabella "aggiornata" più fedele al tempo e alle modalità del lavoro. 

#### Sprint backlog: tabella aggiornata 
https://docs.google.com/spreadsheets/d/1tFCUHles7Wc6MoY_qcLK2qiQx2_eJzNddwfWx5i5uX4/edit?usp=sharing

#### Burndown chart: 
![image](https://user-images.githubusercontent.com/90142421/169824616-024ed344-c9d1-473e-b82f-ac4f7023c7c5.png)

Partendo dalle 132 inizialmente assegnate, siamo arrivati a un totale di 34 ore mancanti e abbiamo quindi svolto circa il 75% delle ore previste. 
Ovviamente, tutto il lavoro non è stato svolto negli ultimi giorni, ma abbiamo preferito inserire nelle branches soltanto codice ben commentato e funzionante.

## Test cases 
https://docs.google.com/spreadsheets/d/1--n8j630IW02FAuD_EvpXvB7nzY8n8Pj24ghEyRoTL0/edit?usp=sharing

## Sprint review 
Durante il meeting, abbiamo controllato che tutto funzionasse come descritto nella sezione how to demo. 
Non sono emerse particolari criticità. 

## Product backlog refinement 
A fine sprint, abbiamo nuovamente analizzato il nostro product backlog. Dopo che a lezione abbiamo parlato di login, ci siamo resi conto di aver notevolmente sottostimato la user story "log in" e ne abbiamo aumentato la stima in ore. Similmente, abbiamo eliminato la user story logout, comprendendo che questo sarebbe avvenuto automaticamente una volta scaduto il token. Il link soprastante (in sprint backlog) riporta la tabella con le ore e le stories aggiornate. 

## Sprint retrospective 
In conclusione, ci sentiamo soddisfatti di come è andato questo sprint, dal momento che siamo riusciti a raggiungere il goal prefissato all'inizio. Nonostante ciò, abbiamo dedicato al progetto molto più tempo di quello che ci eravamo prefissati: le ore assegnate ai task non comprendono infatti il numeroso tempo che abbiamo impiegato per familiarizzare con i tool e i linguaggi che non conoscevamo prima di questo corso. 
Inoltre, abbiamo diviso i tasks in base alle ore disponibili, tenendo conto degli impegni lavorativi, personali e universitari di ognuno.
Per il prossimo sprint, ci proponiamo di scrivere il codice in maniera più compatibile con quello degli altri, ad esempio dando nomi uguali alle stesse API e variabili. 

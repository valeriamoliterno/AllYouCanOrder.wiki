## Goal 
Il nostro proposito per questo sprint è implementare lo scheletro della nostra applicazione creato nello sprint precedente.
In particolare, ci proponiamo di terminare la documentazione delle apis su Apiary, testare tutte le user stories e fare il deploy. 
Inoltre, vogliamo migliorare il front-end dell'applicazione per renderla più user friendly. 


## Sprint Planning 
In primo luogo, abbiamo effettuato un meeting di due ore (1 per settimana di sprint), in cui sono state decise le seguenti cose: 
* Stesura del goal
> che è stato inserito qui sopra
* Decisione delle ore disponibili
> Ciascuno di noi ha fatto una stima delle ore che poteva dedicare al progetto durante questo sprint. 
> Il totale è arrivato a poco più di 120 ore. 
* Estimate
> Basandoci sulle stime dell'ultimo sprint, abbiamo stimato nuovamente le ore di cui avevamo bisogno per completare le user stories
* Estimate per task
> Abbiamo ri-assegnato le corrette ore per i precedenti task e li abbiamo suddivisi in maniera più appropriata. In particolare, design Api è diventato "documentazione in Apiary" poiché durante l'ultimo sprint avevamo già progettato le apis, ma ci mancava una documentazione adeguata. 
* Divisione del lavoro
> Ognuno ha espresso le proprie preferenze per i task da svolgere.

### Sprint backlog
Durante il primo meeting, abbiamo notato che avevamo omesso una user story che gestisse la registrazione alla nostra applicazione. Per questo motivo abbiamo aggiunto la User Story "registrazione". Inoltre, abbiamo deciso di eliminare la user story "ricerca", poiché abbiamo preferito dedicare tempo a testing, deploy e alla "registrazione"

#### Sprint backlog: 
**_Sprint#1_**
https://docs.google.com/spreadsheets/d/1tFCUHles7Wc6MoY_qcLK2qiQx2_eJzNddwfWx5i5uX4/edit?usp=sharing
**_Sprint#2_**
https://docs.google.com/spreadsheets/d/15HwkFDyQvf7CDV1oPYXq0ebX5mT4IyqWULxFJzmwuUk/edit?usp=sharing

#### Burndown chart: 
**_Sprint#1_**
![image](https://user-images.githubusercontent.com/90142421/169824616-024ed344-c9d1-473e-b82f-ac4f7023c7c5.png)

**_Sprint#2_**

<img width="450" alt="burndownChart2" src="https://user-images.githubusercontent.com/90142421/172453620-c9857653-fa78-4203-8a6f-57c9e3d524d7.png">


Partendo dalle 120 inizialmente assegnate, siamo arrivati a un totale di 0 ore mancanti e abbiamo quindi svolto il 100% delle ore previste. 

## Test cases 
La tabella dei test cases è stata leggermente modificata rispetto a quella del primo sprint. 
In particolare, 
- abbiamo rimosso il test case del  manager, poiché il controllo della password del manager avviene per ciascuna azione del manager.
- abbiamo rimosso il test case del costo, poiché questo non veniva implementato tramite apis
- abbiamo aggiunto i test cases per la sezione di registrazione
- per ciascuna azione che può essere eseguita solamente dal manager abbiamo aggiunto dei test cases per il controllo delle password
- abbiamo aggiunto test cases per il controllo dei tokens per tutte le azioni del ristorante
- abbiamo aggiunto test cases per il controllo di molti parametri di cui non avevamo inizialmente tenuto conto (esistenza di tavoli, piatti e ristoranti)

Link alla tabella del Secondo Sprint: 
https://docs.google.com/spreadsheets/d/1--n8j630IW02FAuD_EvpXvB7nzY8n8Pj24ghEyRoTL0/edit?usp=sharing

Per reference, aggiungiamo il link alla tabella test cases relativa al primo sprint: https://docs.google.com/spreadsheets/d/1_U0cZNYYhiEnul1EaAURhybXJwkuvUdSVVSdtYMALjU/edit?usp=sharing

## Sprint review 
Durante il meeting, abbiamo controllato che fosse presente la documentazione di tutte le apis e che questa fosse adeguatamente scritta, abbiamo controllato  che tutti i test dessero i risultati attesi e che il codice funzionasse adeguatamente. In un secondo momento ci siamo assicurati che tutta la documentazione fosse presente. Infine, abbiamo fatto il deploy. 
Non sono emerse particolari criticità. 

## Product backlog refinement 
A fine sprint, abbiamo nuovamente analizzato il nostro product backlog e ci siamo chiesti come avremmo potuto migliorarlo in vista di un terzo sprint. 
Sarebbe sicuramente interessante aggiungere le seguenti user stories:

<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}--></style>

NAME | USER STORY
-- | --
cancella ordine | Come cameriere, desidero segnalare che un tavolo è stato lasciato, in modo da poter accogliere nuovi clienti
aggiunta prezzo unico | Come manager, voglio poter impostare il prezzo del menu all you can eat, per semplificare ulteriormente la gestione del conto
suddivisione pietanze | Come cliente, voglio poter vedere le pietanze del menu suddivise per categorie, per rendere più semplice la ricerca nel menu.
pagamento dall'app | Come cliente, voglio poter pagare direttamente dall'applicazione, per non dover fare la coda alla cassa.

<!--EndFragment-->
</body>
</html>


## Sprint retrospective 
In conclusione, ci sentiamo soddisfatti di come è andato questo sprint, dal momento che siamo riusciti a raggiungere il goal prefissato all'inizio.
Siamo riusciti a stimare con più precisione rispetto al primo sprint le ore da dedicare per ciascuna azione. 

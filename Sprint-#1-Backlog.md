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

* Estimate per task
* Divisione del lavoro
### Sprint backlog
In questa tabella sono presenti le stime che abbiamo effettuato durante il primo meeting. 
Nel corso del lavoro abbiamo realizzato che avevamo sottostimato molti tasks e strutturato male alcune user stories. Abbiamo quindi deciso di creare una seconda tabella "aggiornata" più fedele al tempo e alle modalità del lavoro effettivamente svolto. (per maggiori informazioni, invitiamo a guardare la sezione sprint retrospective)

#### Sprint backlog: tabella meeting 
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}--></style>

NAME | USER STORY |   | volontario | estimate | ESTIMATE (tot)
-- | -- | -- | -- | -- | --
log in | Come membro dello staff, voglio poter fare il login con l’account aziendale per poter accedere al sistema. | Design API |   | 2 | 11
Implementazione metodo REST | Valeria | 2
Progettazione e implementazione DB | Valeria | 2
Sviluppo UI | Valeria | 1
Documentazione |   | 2
Testing |   | 1
Deploy |   | 1
ordine | Come cliente, voglio poter ordinare i piatti che voglio ricevere in autonomia per non chiamare ripetutamente i camerieri. | Design API |   | 2 | 20
Implementazione metodo REST | Alice | 10
Progettazione e implementazione DB | Alice | 2
Sviluppo UI | Alice | 2
Documentazione |   | 2
Testing |   | 1
Deploy |   | 1
sicurezza | Come manager, voglio che alcune risorse siano accessibili esclusivamente a me per un maggiore livello di sicurezza. | Design API |   | 2 | 12
Implementazione metodo REST |   | 2
Progettazione e implementazione DB |   | 2
Sviluppo UI |   | 2
Documentazione |   | 2
Testing |   | 1
Deploy |   | 1
aggiunta piatti | Come manager, voglio poter aggiungere nuove pietanze al menù in qualunque momento per poter proporre piatti sempre nuovi. | Design API |   | 2 | 18
Implementazione metodo REST | Valeria | 4
Progettazione e implementazione DB | Valeria | 6
Sviluppo UI | Valeri | 2
Documentazione |   | 2
Testing |   | 1
Deploy |   | 1
consegna | Come cameriere, voglio sapere a che tavolo consegnare i vari piatti in modo da non commettere errori. | Design API |   | 1 | 14
Implementazione metodo REST | Marco | 2
Progettazione e implementazione DB | Marco | 1
Sviluppo UI | Marco | 6
Documentazione |   | 2
Testing |   | 1
Deploy |   | 1
gestione tavoli | Come manager, voglio poter aggiungere e togliere pagine per i tavoli, per poter semplificare il lavoro dei camerieri. | Design API |   | 2 | 15
Implementazione metodo REST | Giulia | 3
Progettazione e implementazione DB | Giulia | 4
Sviluppo UI | Giulia | 2
Documentazione |   | 2
Testing |   | 1
Deploy |   | 1
log out | Come membro dello staff, voglio poter fare il logout per essere sicuro che nessuno acceda al sistema senza permesso. | Design API |   | 1 | 6,5
Implementazione metodo REST |   | 1
Progettazione e implementazione DB |   | 0,5
Sviluppo UI |   | 1
Documentazione |   | 1
Testing |   | 1
Deploy |   | 1
cucina | Come cuoco, voglio avere un’idea chiara di cosa cucinare per poter organizzare il mio lavoro. | Design API |   | 2 | 13
Implementazione metodo REST | Marco | 2
Progettazione e implementazione DB | Marco | 3
Sviluppo UI | Marco | 2
Documentazione |   | 2
Testing |   | 1
Deploy |   | 1
ricerca | Come cliente, voglio poter cercare i piatti per non perdere tempo a scorrere tutto il menù. | Design API |   | 2 | 10
Implementazione metodo REST |   | 2
Progettazione e implementazione DB |   | 0
Sviluppo UI |   | 2
Documentazione |   | 2
Testing |   | 1
Deploy |   | 1
stato ordine | Come cuoco, voglio poter segnalare quando il piatto è pronto, per avvisare i camerieri. | Design API |   | 1 | 7
Implementazione metodo REST | Marco | 2
Progettazione e implementazione DB | Marco | 0
Sviluppo UI | Marco | 1
Documentazione |   | 1
Testing |   | 1
Deploy |   | 1
piatti ordinati | Come cliente, voglio vedere i piatti già ordinati per controllare il loro stato. | Design API |   | 2 | 13
Implementazione metodo REST | Alice | 2
Progettazione e implementazione DB | Alice | 1
Sviluppo UI | Alice | 4
Documentazione |   | 2
Testing |   | 1
Deploy |   | 1
ricezione pietanza | Come cameriere, voglio poter confermare che un piatto è stato portato al tavolo, per evitare che venga consegnato due volte o che non venga consegnato affatto. | Design API |   | 1 | 7
Implementazione metodo REST |   | 2
Progettazione e implementazione DB |   | 0
Sviluppo UI |   | 1
Documentazione |   | 1
Testing |   | 1
Deploy |   | 1
rimozione piatti | Come manager, voglio poter togliere temporaneamente o definitivamente le pietanze dal menù, per impedire al cliente di ordinare piatti che non sono disponibili. | Design API |   | 2 | 10
Implementazione metodo REST | Valeria | 2
Progettazione e implementazione DB | Valeria | 2
Sviluppo UI | Valeria | 1
Documentazione |   | 1
Testing |   | 1
Deploy |   | 1
costo | Come cliente, voglio poter vedere il costo totale dell’ordine in qualunque momento per evitare brutte sorprese. | Design API |   | 1 | 6,5
Implementazione metodo REST |   | 1
Progettazione e implementazione DB |   | 0,5
Sviluppo UI |   | 1
Documentazione |   | 1
Testing |   | 1
Deploy |   | 1
assistenza | Come cliente, voglio poter chiamare il cameriere direttamente dalla piattaforma per avere un servizio più rapido. | Design API |   | 1 | 5,5
Implementazione metodo REST |   | 1
Progettazione e implementazione DB |   | 0
Sviluppo UI |   | 0,5
Documentazione |   | 1
Testing |   | 1
Deploy |   | 1

<!--EndFragment-->
</body>
</html>

#### Sprint backlog: tabella aggiornata con valori effettivi
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}--></style>

NAME | USER STORY |   | volontario | ore effettive | DONE 1st  sprint | ESTIMATE (tot)
-- | -- | -- | -- | -- | -- | --
log in | Come membro dello staff, voglio poter fare il login con l’account aziendale per poter accedere al sistema. | Design API |   | 2 |   | 15
Implementazione metodo REST | Valeria | 5 | WIP
Progettazione e implementazione DB | Valeria | 4 | WIP
Sviluppo UI | Valeria | 1 | DONE
Documentazione | Valeria | 1 | WIP
Testing |   | 1 |  
Deploy |   | 1 |  
aggiunta a carrello | come cliente, voglio poter aggiungere elementi al carrello per non dimenticare nulla di ciò che voglio ordinare | Design API |   | 2 |   | 14
Implementazione metodo REST | Alice | 3 | DONE
Progettazione e implementazione DB | Alice | 4 | DONE
Sviluppo UI | Alice | 2 | WIP
Documentazione | Alice | 1 | DONE
Testing |   | 1 |  
Deploy |   | 1 |  
rimozione da carrello | come cliente, voglio poter eliminare gli elementi dal carrello, per poter cambiare idea in qualsiasi momento prima di ordinare | Design API |   | 2 |   | 13
Implementazione metodo REST | Alice | 4 | DONE
Progettazione e implementazione DB | Alice | 2 | DONE
Sviluppo UI | Alice | 2 | WIP
Documentazione | Alice | 1 | DONE
Testing |   | 1 |  
Deploy |   | 1 |  
inviare ordine | Come cliente, voglio poter ordinare i piatti che voglio ricevere in autonomia per non chiamare ripetutamente i camerieri. | Design API |   | 2 |   | 14
Implementazione metodo REST | Alice | 3 | DONE
Progettazione e implementazione DB | Alice | 4 | DONE
Sviluppo UI | Alice | 2 | WIP
Documentazione | Alice | 1 | DONE
Testing |   | 1 |  
Deploy |   | 1 |  
menu | Come cliente, voglio poter vedere le pietanze, per poter ordinare quello che voglio | Design API |   | 1 |   | 11
Implementazione metodo REST | Alice | 3 | DONE
Progettazione e implementazione DB | Alice | 2 | DONE
Sviluppo UI | Alice | 2 | WIP
Documentazione | Alice | 1 | DONE
Testing |   | 1 |  
Deploy |   | 1 |  
sicurezza | Come manager, voglio che alcune risorse siano accessibili esclusivamente a me per un maggiore livello di sicurezza. | Design API |   | 2 |   | 11
Implementazione metodo REST |   | 2 |  
Progettazione e implementazione DB |   | 2 |  
Sviluppo UI |   | 2 |  
Documentazione |   | 1 |  
Testing |   | 1 |  
Deploy |   | 1 |  
aggiunta piatti | Come manager, voglio poter aggiungere nuove pietanze al menù in qualunque momento per poter proporre piatti sempre nuovi. | Design API |   | 2 |   | 14
Implementazione metodo REST | Valeria | 3 | DONE
Progettazione e implementazione DB | Valeria | 4 | DONE
Sviluppo UI | Valeria | 2 | DONE
Documentazione | Valeria | 1 | DONE
Testing |   | 1 |  
Deploy |   | 1 |  
consegna | Come cameriere, voglio sapere a che tavolo consegnare i vari piatti in modo da non commettere errori. | Design API |   | 1 |   | 15
Implementazione metodo REST | Marco | 4 | DONE
Progettazione e implementazione DB | Marco | 1 | DONE
Sviluppo UI | Marco | 6 | DONE
Documentazione | Marco | 1 | DONE
Testing |   | 1 |  
Deploy |   | 1 |  
aggiungi tavolo | Come manager, voglio poter aggiungere pagine per i tavoli, per poter semplificare il lavoro dei camerieri. | Design API |   | 2 |   | 14
Implementazione metodo REST | Giulia | 3 | DONE
Progettazione e implementazione DB | Giulia | 4 | DONE
Sviluppo UI | Giulia | 2 | DONE
Documentazione | Giulia | 1 | DONE
Testing |   | 1 |  
Deploy |   | 1 |  
rimuovi tavolo | Come manager, voglio poter rimuovere pagine per i tavoli, per poter semplificare il lavoro dei camerieri. | Design API |   | 2 |   | 17
Implementazione metodo REST | Giulia | 4 | WIP
Progettazione e implementazione DB | Giulia | 6 | WIP
Sviluppo UI | Giulia | 2 | DONE
Documentazione | Giulia | 1 | WIP
Testing |   | 1 |  
Deploy |   | 1 |  
cucina | Come cuoco, voglio avere un’idea chiara di cosa cucinare per poter organizzare il mio lavoro. | Design API |   | 2 |   | 12
Implementazione metodo REST | Marco | 2 | DONE
Progettazione e implementazione DB | Marco | 2 | DONE
Sviluppo UI | Marco | 3 | DONE
Documentazione | Marco | 1 | DONE
Testing |   | 1 |  
Deploy |   | 1 |  
ricerca | Come cliente, voglio poter cercare i piatti per non perdere tempo a scorrere tutto il menù. | Design API |   | 2 |   | 9
Implementazione metodo REST |   | 2 |  
Progettazione e implementazione DB |   | 0 |  
Sviluppo UI |   | 2 |  
Documentazione |   | 1 |  
Testing |   | 1 |  
Deploy |   | 1 |  
stato ordine | Come cuoco, voglio poter segnalare quando il piatto è pronto, per avvisare i camerieri. | Design API |   | 1 |   | 8
Implementazione metodo REST | Marco | 2 | WIP
Progettazione e implementazione DB | Marco | 1 | WIP
Sviluppo UI | Marco | 1 | DONE
Documentazione | Marco | 1 | WIP
Testing |   | 1 |  
Deploy |   | 1 |  
mostra ordine | Come cliente, voglio poter vedere le pietanze ordinate, per conoscere il loro stato in qualsiasi momento | Design API |   | 2 |   | 12
Implementazione metodo REST | Alice | 2 | DONE
Progettazione e implementazione DB | Alice | 1 | DONE
Sviluppo UI | Alice | 4 | WIP
Documentazione | Alice | 1 | DONE
Testing |   | 1 |  
Deploy |   | 1 |  
ricezione pietanza | Come cameriere, voglio poter confermare che un piatto è stato portato al tavolo, per evitare che venga consegnato due volte o che non venga consegnato affatto. | Design API |   | 1 |   | 8
Implementazione metodo REST | Marco | 2 | WIP
Progettazione e implementazione DB | Marco | 1 | WIP
Sviluppo UI | Marco | 1 | DONE
Documentazione | Marco | 1 | WIP
Testing |   | 1 |  
Deploy |   | 1 |  
rimozione piatti | Come manager, voglio poter togliere temporaneamente o definitivamente le pietanze dal menù, per impedire al cliente di ordinare piatti che non sono disponibili. | Design API |   | 2 |   | 17
Implementazione metodo REST | Valeria | 4 | WIP
Progettazione e implementazione DB | Valeria | 6 | WIP
Sviluppo UI | Valeria | 2 | DONE
Documentazione | Valeria | 1 | WIP
Testing |   | 1 |  
Deploy |   | 1 |  
costo | Come cliente, voglio poter vedere il costo totale dell’ordine in qualunque momento per evitare brutte sorprese. | Design API |   | 1 |   | 6,5
Implementazione metodo REST |   | 1 |  
Progettazione e implementazione DB |   | 0,5 |  
Sviluppo UI |   | 1 |  
Documentazione |   | 1 |  
Testing |   | 1 |  
Deploy |   | 1 |  
assistenza | Come cliente, voglio poter chiamare il cameriere direttamente dalla piattaforma per avere un servizio più rapido. | Design API |   | 1 |   | 5,5
Implementazione metodo REST |   | 1 |  
Progettazione e implementazione DB |   | 0 |  
Sviluppo UI |   | 0,5 |  
Documentazione |   | 1 |  
Testing |   | 1 |  
Deploy |   | 1 |  

<!--EndFragment-->
</body>
</html>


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

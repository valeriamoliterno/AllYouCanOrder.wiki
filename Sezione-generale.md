# Organizzazione Repository

La cartella principale contiene index.js e il resto del codice è suddiviso nelle seguenti cartelle: 
* static => In questa cartella c'è tutto il front end dell'app (file .html e script)
* app => in questa cartella c'è tutto il backend dell'app, ovvero i metodi REST per le chiamate API divisi per categorie. 
> * models => in questa cartella ci sono gli schemi del database
* img => in questa cartella sono presenti le immagini utilizzate

# Strategia di Branching
La strategia di branching utilizzata è GitHub flow. Questo vuol dire che quando aggiungiamo nuove funzionalità, creiamo una feature branch e poi facciamo il merge. 

# Product backlog
Questo product backlog è basato sulla modifica effettuate all'inizio e alla fine del primo sprint. Maggiori informazioni sono presenti nella sezione del primo sprint. 
<html>
<body>
<!--StartFragment--><google-sheets-html-origin><style type="text/css"><!--td {border: 1px solid #ccc;}br {mso-data-placement:same-cell;}--></style>

  | NAME | USER STORY | IMPORTANCE | ESTIMATE | HOW TO
-- | -- | -- | -- | -- | --
1 | consegna | Come cameriere, voglio sapere a che tavolo consegnare i vari piatti in modo da non commettere errori. | 11 | 15 | Dalla sezione cameriere vedo l'elenco dei tavoli ordinati per evento più recente e per ogni tavolo vedo l'elenco delle pietanze ordinate
2 | cucina | Come cuoco, voglio avere un’idea chiara di cosa cucinare per poter organizzare il mio lavoro. | 8 | 12 | Nella sezione cuoco vedo l'elenco dei tavoli ordinati per ordinazione meno recente e posso premere il pulsante per indicare quando una pietanza è pronta.
3 | mostra ordine | Come cliente, voglio poter vedere le pietanze ordinate, per conoscere il loro stato in qualsiasi momento | 15 | 12 | dalla pagina "ordine" posso vedere le pietanze ordinate e il loro stato
4 | log in | Come membro dello staff, voglio poter fare il login con l’account aziendale per poter accedere al sistema. | 20 | 15 | dalla pagina di login ho la possibilità di inserire le credenziali dell'azienda e se queste sono corrette vengo reindirizzato nella sezione riservata ai dipendenti del sito web
5 | sicurezza | Come manager, voglio che alcune risorse siano accessibili esclusivamente a me per un maggiore livello di sicurezza. | 13 | 11 | Inserisco la password per accedere alla sezione manager in cui le azioni riservate vengono "sbloccate".
6 | assistenza | Come cliente, voglio poter chiamare il cameriere direttamente dalla piattaforma per avere un servizio più rapido. | 1 | 5,5 | Dalla schermata cliente, ho la possibilità di premere il pulsante per chiamare il cameriere.
7 | costo | Come cliente, voglio poter vedere il costo totale dell’ordine in qualunque momento per evitare brutte sorprese. | 2 | 6,5 | Dalla schermata cliente, voglio poter premere l'apposito pulsante e accedere alla sezione "carrello" nella quale è presente l'elenco dei piatti fino ad ora selezionati e il totale provvisorio.
8 | aggiunta piatti | Come manager, voglio poter aggiungere nuove pietanze al menù in qualunque momento per poter proporre piatti sempre nuovi. | 12 | 14 | dalla pagina dedicata al manager clicco gli appositi pulsanti per aggiungere un nuovo piatto, compilando il form e aggiungendo una foto.
9 | rimozione piatti | Come manager, voglio poter togliere temporaneamente o definitivamente le pietanze dal menù, per impedire al cliente di ordinare piatti che non sono disponibili. | 3 | 17 | Il manager deve poter aver accesso alla schermata a lui dedicata attraverso l'apposita password. In questa sezione è possibile rimuovere le pietanze dal menu segnalando quelle non disponibili.
10 | stato ordine | Come cuoco, voglio poter segnalare quando il piatto è pronto, per avvisare i camerieri. | 6 | 8 | Dalla pagina del cuoco i piatti in fase di preparazione che saranno presenti nella lista dei tavoli avranno un pulsante per confermarne la preparazione e quindi spostarli nella fase di consegna. Inoltre i piatti in fase di preparazione saranno incima alla lista.
11 | ricezione pietanza | Come cameriere, voglio poter confermare che un piatto è stato portato al tavolo, per evitare che venga consegnato due volte o che non venga consegnato affatto. | 4 | 8 | Dalla pagina del cameriere i piatti in fase di consegna che saranno presenti nella lista dei tavoli avranno un pulsante per confermarne la consegna e quindi renderli consegnati. inoltre i piatti in fase di consegna saranno incima alla lista.
12 | aggiungi tavolo | Come manager, voglio poter aggiungere pagine per i tavoli, per poter semplificare il lavoro dei camerieri. | 10 | 14 | Dalla sezione manager, posso cliccare sull'apposito pulsante per aggiungere un tavolo. Dopo aver inserito il numero del tavolo clicco sul pulsante salva.
13 | ricerca | Come cliente, voglio poter cercare i piatti per non perdere tempo a scorrere tutto il menù. | 7 | 9 | Dalla pagina del cliente sarà presente un pulsante per la ricerca nella barra delle icone e premendoci sopra mostrerà una schermata con un campo ricerca. Scrivendoci all'interno compariranno una lista di piatti corrispondenti a ciò che è stato scritto
14 | rimuovi tavoli | Come manager, voglio poter rimuovere pagine per i tavoli, per poter semplificare il lavoro dei camerieri. | 5 | 17 | Dalla sezione manager, posso cliccare sull'apposito pulsante per rimuovere un tavolo. Dopo aver inserito il numero del tavolo clicco sul pulsante salva.
15 | menu | Come cliente, voglio poter vedere il menu per conoscere le pietanze disponibili | 17 | 11 | dalla pagina "menu" posso vedere chiaramente i piatti disponibili
16 | aggiunta a carrello | come cliente, voglio poter aggiungere elementi al carrello per non dimenticare nulla di ciò che voglio ordinare | 16 | 14 | dalla pagina "menu" posso agigungere i piatti al carrello premendo l'apposito pulsante
17 | rimozione da carrello | come cliente, voglio poter eliminare gli elementi dal carrello, per poter cambiare idea in qualsiasi momento prima di ordinare | 18 | 13 | dalla pagina "carrello" posso eliminare i piatti inseriti precedentemente premendo sul pulsante "elimina" presente vicino a ogni paitto.
18 | inviare ordine | Come cliente, voglio poter ordinare i piatti che voglio ricevere in autonomia per non chiamare ripetutamente i camerieri. | 19 | 14 | dalla pagina "carrello" posso inviare l'ordine alla cucina premendo l'apposito pulsante

<!--EndFragment-->
</body>
</html>


# Definizione di Done
Definiamo un task come *done* se ha queste caratteristiche
* il codice è adeguatamente commentato
* il codice non da errori
* il codice fa quello che deve fare (primo sprint, in ambito locale)
* il codice è committed

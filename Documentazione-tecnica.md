# Relazione tecnica progetto

1. Introduzione <br>
1.1 Propositi <br>
1.2 Obiettivi <br>
1.3 Riferimenti <br>
1.4 Panoramica <br>
1. Descrizione generale <br>
2.1 Funzionalità del prodotto <br>
2.2 Caratteristiche utente <br>
2.3 Vincoli generali <br>
2.4 Assunzioni e dipendenze <br>
1. Requisiti specifici <br>
3.1 Requisiti di interfaccia esterna <br> 
&nbsp;&nbsp;&nbsp;&nbsp;  3.1.1 Interfaccia utente <br> 
&nbsp;&nbsp;&nbsp;&nbsp; 3.1.2 Interfaccia hardware <br> 
&nbsp;&nbsp;&nbsp;&nbsp;  3.1.3 Interfaccia software <br> 
3.2 Requisiti funzionali <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;3.2.1 Effettuare il login<br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.1 Introduzione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.2 Input <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.3 Elaborazione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.1.4 Output <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;3.2.2 Aggiungere un messaggio <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.1 Introduzione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.2 Input <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.3 Elaborazione <br> 
   &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3.2.2.4 Output <br> 
3.3 Requisiti di prestazione <br> 
3.4 Vincoli di progetto

***
## 1. Introduzione
#### 1.1 Propositi
Il proposito di questo documento è quello di specificare i requisiti della nostra applicazione "GuestMap" per facilitarne la comprensione. Questo documento è redatto seguendo le indicazioni contenute nel documento “IEEE Recommended Practice for Software Requirements Specifications” avente riferimento IEEE Std 830-1993 (Revision of IEEE Std 830-1984).

#### 1.2 Obiettivi
Si desidera fornire un servizio che permetta di visualizzare la mappa con i messaggi e include un sistema di autenticazione.

#### 1.3 Riferimenti 
Nessuno.

#### 1.4 Panoramica 
Il servizio che forniamo deve permettere all'utente di visualizzare la mappa con messaggi, permette di aggiungere nuovi messaggi solo se autenticati, permette di vedere solo i propri messaggi e permetti di registrarsi.

## 2. Descrizione generale
#### 2.1 Funzionalià del prodotto
 L'applicazione "GuestMap" deve :
 -  consentire all'utente di registrarsi
 - consentire all'utente di effettuare il login
 - consentire all'utente di aggiungere un messaggio solo se autenticato
 - consentire all'utente di visualizzare tutti i messaggi sulla mappa
 - consentire all'utente di visualizzare solo i proprio messaggi
 
####  2.2 Caratteristiche utente
L'utente dell'applicazione non deve avere particolari abilità in campo informatico, deve sapersi muovere all interno di una pagina web.

#### 2.3 Vincoli generali
Nessuno.

#### 2.4 Assunzioni e dipendenze
L'applicazione “GuestMap dovrà essere utilizzata su dispostivi dotati di un browser.

## 3. Requisiti specifici
#### 3.1 Requisiti di interfaccia esterna
##### 3.1.1 Interfaccia utente
L'applicazione "GuestMap" èdotata di una friendly user interface, costituita da più pagine, una per il login, una per la registrazione, una per la visualizzazione della mappa, e una per aggiugnere un messaggio dopo essersi autenticato.
##### 3.1.2 Interfaccia hardware
 L'applicazione  "GuestMap”non deve interfacciarsi con nessun sistema hardware.
#####  3.1.3 Interfaccia software
L'applicazone "GuestMap" deve interfacciarsi con due sistemi sofware che si occupano della parte di backend, uno che gestisce l'autenticazionde degli utenti, mentre il secondo gestisce i messaggi

### 3.2 Requisti funzionali
#### 3.2.1 Effettuare il login
##### 3.2.1.1 Introduzione
Consenti al'utente di effetuare il login tramite username e password.
##### 3.2.1.2 Input
Inserire grazie al form l'username e password.
##### 3.2.1.3 Elaborazione
Dopo aver premuto il pulsante "Login" verrà contattato il sofware che si occupa della autenticazione, che effettua diversi controlli, come per esempio se l'utente esiste o se ha inserito correttamente i dati.
##### 3.2.1.4 Output
Se la riposta dal server di autenticazione è positiva verrà mostrato una pagina per aggiungere un messaggio, altrimenti verrà mostrato un messaggio di errore.

#### 3.2.2 Aggiungere un messaggio
##### 3.2.2.1 Introduzione
Consenti al'utente di aggiungere un messaggio dopo essersi autenticato.
##### 3.2.2.2 Input
Inserire grazie al form il messaggio che si vuole inserire e visualizzare sulla mappa.
##### 3.2.2.3 Elaborazione
Dopo aver premuto il pulsante "Add" verrà contattato il server che si occupa di gestire i messaggi, il quale effettua diversi controlli, come se l'utente è fornito di un token di autorizzazione.
##### 3.2.2.4 Output
Come output verrà mostrato un messaggio che che il messaggio è stato inserito o un messaggio di errore.

### Requisiti di prestazione
Sono richiesti tempi di risposta ragionevolmente contenuti per la visualizzazione della mappa con i relativi messaggi.

### Vincolo di progetto
Nessuno.



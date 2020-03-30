# _**FUNZIONAMENTO ESERCIZIO**_
L'esercizio **simula una chat** tra vari _client_ e un _server_ utilizzando il **protocollo TCP**.

## _**Teoria di TCP**_
Il protocollo TCP, a differenza del protocollo UDP visto in precedenza, garantisce il trasporto _**affidabile del pacchetto**_. In particolar modo si dice che esso **garantisca un trasporto**:
* **Orientato alla connessione**, ciò vuol dire che **prima** dell'inizio di una qualsiasi trasmissione, il protocollo **stabilisce** tra i due host una **connessione** grazie all'utilizzo di un **socket**.

`Socket clientSocket = new Socket(address, portNumber);`

Inoltre questa connessione viene sospesa quando non vengono rilevati pacchetti in arrivo o in partenza.
* **Senza errori**, ciò vuol dire che a livello di bit, il pacchetto **non deve subire cambiamenti** o **modifiche** che ne compromettano l'informazione.
* **Senza perdite**, ciò vuol dire che se una singola informazione è distribuita in più pacchetti, essa **non deve subire perdite**. In poche parole, il protocollo deve **assicurare** che **tutti i pacchetti arrivino a destinazione**.
* **In ordine**, ciò vuol dire che i pacchetti devono **partire** ed **arrivare** con un **ordine prestabilito**, affinchè l'informazione non sia "_falsata_" dall'ordine sbagliato.

## _**Client**_
Nel lato _Client_ abbiamo **2** classi:
* _ClientTesto_,
* _Listener_.

La classe _ClientTesto_ contiene il **main** e si occupa di chiedere **l'indirizzo IP** del _**Server**_, il **numero di porta** per comunicare.

`String hostName = "127.0.0.1";`

`int portNumber = 1234;`

Attraverso l'utilizzo dell'indirizzo IP e della porta viene creato un **socket**. Inoltre all'interno del main viene inizializzato un Thread che poi rimarrà in ascolto dei messaggi. Ciò avviene grazie al flusso _**BufferedReader**_ e _**PrintWriter**_ che permettono di gestire i vari messaggi.

La classe _Listener_ permette di **gestire i messaggi** provenienti dal **Server** attraverso il metodo _**run**_. Inoltre in questa classe viene **creato un buffer** contenente i messaggi ricevuti tramite il flusso **_BufferedReader_**.

`BufferedReader stdIn = new BufferedReader(new InputStreamReader(System.in));`

## _**Server**_
Nel lato _Server_ abbiamo **3** classi:
* _ServerTCP_,
* _SocketWorker_,
* _MessageManager_.

La classe _ServerTCP_ è la classe principale e contiene il **main**. In questa classe viene dichiarata la porta del Server per comunicare.

`int portNumber = 1234; //porta a cui il server si metterà in ascolto`

Anche nel Server viene creato un socket per stabilire la connessione.


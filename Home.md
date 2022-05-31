### Progetto
Il progetto consiste nella progettazione UI di un'app che permetta di monitorare il valore delle proprie criptovalute ponendo particolare attenzione alla UX (User Experience) ovvero la relazione tra l'utente e l'applicazione in modo da renderla immediata e facile anche per i meno avvezzi alla tecnologia.
Ho anche iniziato ad implementare l'app vera e propria anche se, purtroppo, a causa delle tante verifiche ed interrogazioni in questo periodo dell'anno non sono riuscito a completare, in ogni caso ho implementato le funzioni di SignIn e SignOut e quelle che permettono la lettura e scrittura da database Firebase in base all'utente che utilizza l'app. In questa spiegazione scritta descriverò le linee su cui il progetto si basa.

## UI
La UI è stata progettata su Figma: un tool apposito che permette di realizzare interfacce grafiche molto utilizzato anche tra i professionisti. La UI è stata studiata anche dal punto di vista del marketing, infatti, il colore primario è il blu, un colore che rappresenta la calma, l’onestà, la fiducia e la stabilità, tutti sentimenti fondamentali che deve suscitare un'app di questo tipo, l'intera palette colori è scelta per avere il giusto contrasto ed una buona visibilità in ogni condizione di luce. Inoltre ho inserito una piccola animazione infografica che ha il compito di accogliere l'utente all'interno dell'applicazione. Per vedere il progetto su figma basta [cliccare qui](https://www.figma.com/file/poY3Itmp8scMtK2FAkKb3I/MyCryptoAPp?node-id=0%3A1)

## Kotlin
Ho scelto di utilizzare interamente Kotlin per lo sviluppo di questa applicazione per diversi motivi, il primo tra tutti il fatto che sia più sicuro nella gestione delle null references o, come descritte da Tony Hoare: The Billion Dollar Mistake. Questo linguaggio per ovviare a questi problemi ha rimosso la possibilità di assegnare null ad una variabile a meno che non venga esplicitamente dichiarata come nullable apponendo un ? al tipo della variabile.
Se si vorranno richiamare dei metodi su di una variabile nullable però sarà possibile solo con l'utilizzo di operatori di safe call come ? che si utilizza quando si decide che, se l'oggetto su cui vengono richiamati i metodi è null allora questi ultimi non verranno eseguiti ed il !! che asserisce che una determinata variabile nullable non sia null per alcun motivo trattandola come una variabile non nullable. Inoltre è un linguaggio molto conciso e moderno essendo anche nato proprio per essere un'evoluzione di java che vedo personalmente come un gran successo.

## Database
Per la gestione dei dati ho utilizzato Google Firebase, una piattaforma che implementa funzioni di registrazione e login dell'account, inoltre permette di salvare i dati in base all'utente rendendo visibili e modificabili all'utente solo i dati legati alla sua utenza, per fare ciò vengono utilizzati dei database non-SQL, più precisamente dei database ad albero così da poter implementare che ogni utente possa accedere solo al suo sottoalbero.

##API
Per monitorare il prezzo delle cryptovalute ho utilizzato l'API di [CoinMarketCap](pro.coinmarketcap.com) la quale permette di ricevere informazioni in tempo reale per quel che riguarda il prezzo e molti altri valori legati ai cryptoassets.


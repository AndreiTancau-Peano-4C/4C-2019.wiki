# **_Esercizi MultiThreading_**

1. ### **Creazione di due Thread in due classi differenti (HiHello):**
Le due classi estendono la classe Thread implementando il metodo "run". La classe Hi nel metodo Run eseguirà 10 volte la stampa di "hi" utilizzando un for. Mentre La classe Hello nel metodo Run eseguirà 10 volte la stampa di "hello". Nel Main verranno istanziati due oggetti (hi e hello) ed eseguito il metodo nomeOgetto.start() .La stampa delle due parole avverrà in modo casuale e non in ordine. Questo perché l'esecuzione dei due thread non avverrà contemporaneamente (non scriverà hi hello hi hello ecc.) . Si potrebbe verificare anche che i Thread vengono eseguiti uno dopo l'altro.

2. ###  **Creazione di Thread nella stessa classe (say):**
La classe Say estende la classe Thread. Avrà come parametro "cosaDire", il costruttore riceverà la frase da stampare e l'assegnerà alla variabile "cosaDire". Nel metodo run verrà stampato 10 volte cosaDire tramite un for e una stampa. Nel main (CiaoHiHello) verranno creati tre oggetti di tipo Say con al loro interno frasi differenti ("say". "hi", "hello"). Verranno eseguiti contemporaneamente i 3 Threads tramite il comando nomeOggetto.start(). Durante l'esecuzione del programma la stampa avverà in maniera casuale.

3. ### **Conflitto tra Thread:**
La classe inc1000 estende la classe thread. Viene dichiara un variabile di tipo statico, ovvero una variabile di classe, essa sarà replicata in ogni oggetto. l'obbiettivo e di incrementare questa variabile (count) fino ad arrivare a 1000 ogni millisecondo. Si avviano i due Thread all'interno del main e viene stampata la variabile count (NomeClasse.nomeVariabile).
Il risultato dovrebbe essere 2000 siccome si incrementa 1000 in ogni Thread, questo non si verifica perché entrano in conflitto. Il main è anch'esso un Thread e stamperà il risultato prima dei 1000 millisecondi cioè 0. Nascerà un conflitto tra i due Thread perché la variabile essendo statica potrebbe essere prelevata dalla memoria nello stesso momento. i due Thread si ostacoleranno a vicenda la scrittura e la lettura del valore.
Per far si che prima vengano eseguiti i due threads dovrà essere utilizzato il comando nomeOggetto.join(). Mentre per evitare il conflitto tra i Thread va inserito Syncronized che permetterà a un solo thread alla volta di essere eseguito.
Facendo queste modifiche il risultato stampato sarà finalmente 2000.




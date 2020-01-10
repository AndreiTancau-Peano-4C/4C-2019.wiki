# **_Esercizi MultiThreading_**

1. ### **Creazione di due Thread in due classi differenti (HiHello):**
Le due classi estendono la classe Thread implementando il metodo "run". La classe Hi nel metodo Run eseguirà 10 volte la stampa di "hi" utilizzando un for. Mentre La classe Hello nel metodo Run eseguirà 10 volte la stampa di "hello". Nel Main verranno istanziati due oggetti (hi e hello) ed eseguito il metodo nomeOgetto.start() .La stampa delle due parole avverrà in modo casuale e non in ordine. Questo perché l'esecuzione dei due thread non avverrà contemporaneamente (non scriverà hi hello hi hello ecc.) . Si potrebbe verificare anche che i Thread vengono eseguiti uno dopo l'altro.

2. ###  **Creazione di Thread nella stessa classe (say):**
La classe Say estende la classe Thread. 


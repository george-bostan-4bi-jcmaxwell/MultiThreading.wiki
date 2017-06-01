# Esercizio 1
## Con questo esercizio ho imparato:
- creare ed utilizzare i THREAD
- creare numeri random compresi tra 2 numeri.
## THREAD
Un thread è una suddivisione di un processo in due o più sottoprogrammi che vengono eseguiti contemporaneamente al programma principale. 
<br>
Per creare un THREAD bisogna implementare una classe runneble e scrivere la sequente riga di codice: 
"Thread nomeThread = new Thread (new classe(parametri));".
## Come utilizzare i THREADs
- Per avviare un THREAD bisogna scrivere "nomeThread.start();", questo permetterò di eseguire le istruzioni scritte nel run()
- Per bloccare un THREAD prima che finisca le istruzioni da eseguire bisogna scrivere "nomeThread.interrupt()"
- Per mettere in attesa il programma principale affinche il THREAD finisca le sue istruzioni bisogna scrivere "nomeThread.join()"
- Per interrompere un THREAD per un tempo determinato bisogna scrivere "TimeUnit.MILLISECONDS.sleep(tempo)"
## Numeri random
I numeri random possono essere creati in diversi modi. Il metodo che ho utilizzato per crearli è:
<br>
import java.util.Random;
<br>
Random random = new Random();
<br>
int j = numeroMinore;
<br>
int n = numeroMaggiore - j;
<br>
int k = random.nextInt(n) + j; 
<br>
Questo permette di creare dei numeri random compresi tra 2 numeri.
## Risultato finale
Il risultato che si può vedere dopo aver avviato il programma è: 
<br>
![](https://github.com/george-bostan-4bi-jcmaxwell/MultiThreading/blob/Esercizio-1/Immagine.png)
# Esercizio 2
## Con questo esercizio ho imparato:
- creare e utilizzare i monitor
- utilizzare il metodo Syncronized
## Monitor
I monitor (detti anche semafori) permettono di controllare l'interazione tra i vari THREADs gestendo le risorse condivise dove si possono verificare dei conflitti (utilizzando la parola syncronized).
## Syncronized
Questa parola permette di evitare i conflitti facendo in modo di non eseguire un metodo più volte contemporaneamente e permettendo dunque di utilizzare una sola risorsa condivisa tra più THREADs (se un thread sta utilizzando una risorsa essa viene bloccata evitando altri accessi).
## Risultato finale
Il risultato che si può vedere dopo aver avviato il programma è: 
<br>
![](https://github.com/george-bostan-4bi-jcmaxwell/MultiThreading/blob/esercizio-2/Cattura.PNG)
<br>
Se si toglie la parola syncronized i THREADs mentre cercano di accedere alle risorse vanno in conflitto generando quindi un risultato sbagliato nonostante le condizioni si avverano (TOE viene dopo TAC).
<br>
![](https://github.com/george-bostan-4bi-jcmaxwell/MultiThreading/blob/master/senza%20syncronized.PNG)
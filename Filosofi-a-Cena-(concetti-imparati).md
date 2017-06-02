# Filosofi a Cena
## Problema
L'esercizio dei filosofi a cena è un esempio che spiega un comune problema di controllo di sincronizzazione fra processi.
<br>
<br>
Ci sono cinque filosofi seduti ad una tavola rotonda dove ognuno ha un piatto di spaghetti davanti, una forchetta a destra e una forchetta a sinistra. La vita di un filosofo si alterna tra mangiare e pensare, dunque ognuno di loro ha bisogno di due forchette per mangiare, ma che le forchette vengono prese una per volta. Dopo aver preso due forchette il filosofo mangia e una volta finito lascia le forchette e ricomincia a pensare. 
![](https://github.com/george-bostan-4bi-jcmaxwell/MultiThreading/blob/Esercizio-3/filosofi%20a%20cena.png)
<br>
<br>
La situazione delle forchette è analoga al blocco di risorse limitate nella programmazione (concorrenza). Il fatto di bloccare una risorsa permette l'accesso da parte di un programma o di una sola porzione di programma alla volta. Se la risorsa richiesta da un programma è già stata bloccata, il programma aspetta fino a quando la risorsa si sblocca. Se il blocco coinvolge più di una risorsa, è possibile che in alcune circostanze si verifichi un deadlock (situazione, vista anche come un paradosso, in cui due o più processi si bloccano perché aspettano che uno esegua una certa azione che serve all'altro e viceversa che non può essere risolta, ma si può prevenire). 
## Con questo esercizio ho imparato:
- ad utilizzare WAIT
- ad utilizzare NOTIFY
- ad utilizzare NOTIFYALL
- ad utilizzare ENUM
## WAIT
Il metodo WAIT è un metodo bloccante che sospende il thread corrente e lo aggiunge alla coda d’attesa di thread. Un thread che chiama questo metodo viene sospeso finché un altro thread non chiama notify() o notifyAll() su quello stesso oggetto. Viene temporaneamente rilasciato così il blocco e altri thread possono entrare. Questo metodo solleva l’eccezione InterruptedException se interrotto.
<br>
Esempio:
<br>
public void wait() throws InterruptedException;
<br>
## NOTIFY e NOTIFYALL
Il metodo NOTIFY risveglia un thread scelto casualmente tra quelli sospesi sull'oggetto in attesa di notifica. Mentre il metodo NOTIFYALL risveglia tutti i thread sospesi sull'oggetto in attesa di notifica che competeranno per acquisire il lock. La differenza dunque è che NOTIFY risveglia soltanto un singolo thread (sempre casualmente), mentre NOTIFYALL risveglia tutti i thread.
Esempio:
<br>
public void notify();
<br>
public void notifyAll();
<br>
## ENUM

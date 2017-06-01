# Filosofi a Cena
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

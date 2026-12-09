# Area A – Prenotazioni, slot, concorrenza, bacheca pubblica

_Responsabile: A_ · _Stato: prima stesura generata con Claude, DA RIVEDERE_

Termini e stati: vedi [glossario.md](glossario.md).

## Requisiti funzionali (RF)

- **RF-PRE-01 – Bacheca pubblica.** Come visitatore voglio vedere, senza login, quando ogni campo è libero o occupato, così da sapere se posso giocare.
  > "tutti possono andare in questo sito web e [...] senza fare login possono già vedere le prenotazioni del campo quando è occupato e quando è libero"
- **RF-PRE-02 – Prenotazione da parte del socio.** Come socio voglio prenotare un campo libero, così da riservarne l'uso.
  > "per fare una prenotazione devi essere un utente registrato per essere un utente registrato devi essere un socio dell'associazione"
- **RF-PRE-03 – Scelta guidata: prima il campo, poi l'orario.** Come socio voglio scegliere prima il tipo di campo e poi vedere solo gli orari di inizio validi, così da non poter scegliere un orario impossibile.
  > "invece di mostrargli un orologio gliostra che ne so degli slot [...] e disabilitato quello slot lì perché semplicemente non si può prenotare"
  > _Nota: è un suggerimento di progettazione del docente, non una richiesta esplicita del committente._
- **RF-PRE-04 – Conferma immediata.** Come socio voglio che la prenotazione sia confermata subito, se rispetta le regole, senza approvazione manuale.
  > "non c'è bisogno di un'approvazione manuale"
- **RF-PRE-05 – Errore chiaro sullo slot già preso.** Come socio voglio ricevere un messaggio chiaro se qualcuno ha preso lo slot mentre prenotavo.
  > "una sola prenotazione riesce l'altra riceve un errore chiaro che quello slot è stato [...] prenotato"
- **RF-PRE-06 – Le mie prenotazioni.** Come socio voglio vedere le mie prenotazioni con stato (da pagare, pagata, no-show) e importo da pagare.
  > "fai vedere se hai prenotato"
- **RF-PRE-07 – Prenotazione per conto di un socio.** Come admin voglio prenotare al posto di un socio che si presenta al chiosco o al bar, così da servire chi non usa internet.
  > "può essere che arrivi uno di persona e io con il mio portatile mi metto lì e dico ok il Pieri vuole il campo da bocce"
- **RF-PRE-08 – Blocchi admin con causale.** Come admin voglio bloccare un campo per un periodo qualsiasi (anche un pomeriggio intero) con una causale (pulcini, manutenzione), così da riservarlo per le attività dell'associazione.
  > "può anche prenotare tutto il pomeriggio questo però lo può fare l'" / "c'ha la causale scrive manutenzione"
- **RF-PRE-09 – Cancellazione solo dall'admin.** Come admin voglio cancellare qualsiasi prenotazione, così da gestire le disdette telefoniche.
  > "le cancellazioni si fanno telefonando [...] il sistema permette all'ad di cancellare prenotazioni quando vuole"

## Regole di business (RB)

| ID | Regola |
|----|--------|
| RB-PRE-01 | Una prenotazione inizia solo su uno slot da 15 minuti (:00, :15, :30, :45). |
| RB-PRE-02 | Durata fissa: calcio 90 minuti; tennis, pallacanestro e bocce 60 minuti. |
| RB-PRE-03 | Nessuna prenotazione inizia prima delle 9:00. |
| RB-PRE-04 | Ogni prenotazione finisce entro le 23:00. Quindi l'ultimo inizio è alle 21:30 per il calcio e alle 22:00 per gli altri campi. |
| RB-PRE-05 | Tutti gli slot coperti dalla prenotazione devono essere liberi: nessuna sovrapposizione, nemmeno parziale. |
| RB-PRE-06 | Il socio può prenotare solo da oggi fino a 14 giorni nel futuro. Il valore è configurabile. |
| RB-PRE-07 | Un socio ha al massimo 3 prenotazioni attive (vedi DA-PRE-01). |
| RB-PRE-08 | La tessera del socio deve essere valida **nel giorno della prenotazione**, non solo oggi. |
| RB-PRE-09 | Un socio sospeso non può fare nuove prenotazioni (vedi area C). |
| RB-PRE-10 | Se due richieste arrivano insieme sullo stesso slot, ne riesce **una sola**: l'operazione è atomica. Non c'è una coda. |
| RB-PRE-11 | I 2 campi da tennis si prenotano in modo indipendente. Lo stesso socio può prenotarli entrambi, nel limite di 3. |
| RB-PRE-12 | Il socio **non** può cancellare le proprie prenotazioni. |
| RB-PRE-13 | I blocchi admin rispettano solo RB-PRE-01 (slot da 15 minuti). Non hanno limiti di durata, numero o finestra. |
| RB-PRE-14 | La bacheca pubblica mostra solo libero/occupato, non chi ha prenotato. |

## Casi limite

- Calcio alle 21:30 → ammesso (finisce alle 23:00). Calcio alle 21:45 o alle 22:00 → rifiutato.
- Tennis alle 22:00 → ammesso. Tennis alle 22:15 → rifiutato.
- Calcio alle 9:00 con un'altra prenotazione alle 10:15 → **rifiutato**: il calcio finirebbe alle 10:30 e si sovrappone dalle 10:15 alle 10:30 (RB-PRE-05).
- Tre calcio di fila (9:00, 10:30, 12:00) dello stesso socio → ammesso se sono liberi.
- Il socio ha 3 prenotazioni e la prima è appena iniziata: può farne una quarta? → DA-PRE-01.
- La tessera scade il 1° gennaio e il socio prenota il 25 dicembre per il 3 gennaio → rifiutato (RB-PRE-08).
- Due soci cliccano "prenota" sullo stesso slot nello stesso istante → uno riesce, l'altro riceve l'errore (RB-PRE-10).
- Un admin al bar e un altro al chiosco prenotano lo stesso slot → stessa regola: la piattaforma è unica e aggiornata in tempo reale.

## Domande aperte

- **DA-PRE-01 – Cosa conta come "prenotazione attiva"?** Una prenotazione già iniziata, ma non ancora finita, conta tra le 3?
  > "lì bisogna capire quando scade la registrazione cosa si intende per prenotazione valida, però lasciamo perdere questi casi limite"
  > _Proposta: conta solo fino all'orario di inizio. Dirlo al committente._
- **DA-PRE-02 – Ultimo slot del calcio: 21:30 o 22:30?** Nell'esempio dell'interfaccia il docente dice che per il calcio gli slot vanno "fino alle 22.30", ma la regola esplicita è "prenotazioni successive alle 21:30 per il campo da calcio non possono esistere".
  > _Probabilmente è un lapsus: vale 21:30. Confermare._
- **DA-PRE-03 – La causale dei blocchi è un requisito?** Subito dopo aver descritto la causale "manutenzione", il docente dice "Però non è un requisito".
  > "c'ha la causale scrive manutenzione e quindi [...] se magari uno va dentro a vedere perché occuparci'è scritto manutenzione tutto qua Però non è un requisito"
  > Domanda: la causale serve solo internamente o va mostrata anche in bacheca?
- **DA-PRE-04 – Quando l'admin prenota per conto di un socio, valgono le regole del socio?** Finestra di 14 giorni, limite di 3, tessera valida e sospensione: l'admin può superarle?
- **DA-PRE-05 – La bacheca pubblica che periodo mostra?** Solo i prossimi 14 giorni o anche il passato?
- **DA-PRE-06 – L'admin può spostare una prenotazione** o deve cancellarla e rifarla?
- **DA-PRE-07 – Blocco admin sopra una prenotazione esistente.** Se l'admin vuole bloccare un campo (es. pulcini dalle 14 alle 18) e in quella fascia c'è già la prenotazione di un socio, cosa succede? Il blocco viene rifiutato, o l'admin cancella la prenotazione e il socio va avvisato?
  > "le prenotazioni sono sacrosante perché c'è gente che paga ha preso lo slop e lì non si tocca"

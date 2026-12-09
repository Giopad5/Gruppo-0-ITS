# Documento dei requisiti
## Sistema di prenotazione dei campi – Associazione sportiva dilettantistica

| | |
|---|---|
| **Gruppo** | Gruppo 0 – ITS |
| **Versione** | 0.1 – bozza da validare con il committente |
| **Data** | 09/12/2026 |
| **Fonte** | Intervista al committente del 03/12/2026 ([trascrizione](trascrizione.txt)) |

> Le tabelle di questo documento sono composte dai file delle aree
> ([prenotazioni](area-prenotazioni.md), [soci](area-soci.md), [penalità](area-penalita.md)),
> dove ogni requisito ha la **citazione** dalla trascrizione che lo giustifica.
> Le voci segnate ⚠ dipendono da una domanda aperta (sezione 9).

---

## 1. Contesto e problema

L'associazione gestisce 5 campi sportivi. Oggi le prenotazioni si raccolgono **a mano in due punti diversi**: il chiosco del campo e un bar convenzionato. I due registri si allineano solo a fine giornata o per telefono, e questo ha causato **doppie prenotazioni** dello stesso campo alla stessa ora, oltre a blocchi quando l'addetto è assente.

**Obiettivo del sistema:** un'unica piattaforma web centralizzata, aggiornata in tempo reale, in cui **non possano mai esistere due prenotazioni sovrapposte sullo stesso campo**. Questo è il requisito fondamentale da cui nasce il progetto.

## 2. Ambito

**Nel sistema:** bacheca pubblica delle occupazioni; gestione di soci e tessere; attivazione degli account; prenotazioni con regole automatiche; registrazione di pagamenti, no-show e penalità.

**Fuori dal sistema** (sezione 8): pagamenti online, invio di email, app mobile.

## 3. Attori

| Attore | Descrizione | Cosa può fare |
|--------|-------------|---------------|
| **Visitatore** | Chiunque apra il sito, senza login | Vedere la bacheca pubblica |
| **Socio** | Persona con tessera dell'associazione e account attivo | Prenotare rispettando le regole; vedere le proprie prenotazioni, le penalità e il profilo storico. Non può cancellare |
| **Admin** | Addetto del chiosco o del bar. Possono essercene più d'uno | Creare soci e link di attivazione; rinnovare ed emettere tessere; prenotare per conto dei soci; fare blocchi con causale; cancellare prenotazioni; registrare pagamenti, no-show, saldi e giustificazioni |

## 4. Campi, orari e tariffe

| Campo | Quantità | Durata fissa | Prezzo a prenotazione | Ultimo inizio |
|-------|----------|--------------|-----------------------|---------------|
| Calcio | 1 | 90 min | 60 € | 21:30 |
| Tennis | 2 (indipendenti) | 60 min | 18 € | 22:00 |
| Pallacanestro | 1 | 60 min | ⚠ 25 € (DA-PEN-02) | 22:00 |
| Bocce | 1 | 60 min | 10 € | 22:00 |

- Apertura **9:00–23:00**. Ogni prenotazione deve finire entro le 23:00.
- Le prenotazioni iniziano solo su **slot da 15 minuti**.
- Il prezzo è per prenotazione, non per persona. Lo decide l'amministrazione dell'associazione.
- La tessera annuale costa **10 €** e si paga solo di persona.

## 5. Requisiti funzionali

### 5.1 Prenotazioni e bacheca (area A)

| ID | Titolo | Descrizione |
|----|--------|-------------|
| RF-PRE-01 | Bacheca pubblica | Come visitatore voglio vedere, senza login, quando ogni campo è libero o occupato, così da sapere se posso giocare. |
| RF-PRE-02 | Prenotazione da parte del socio | Come socio voglio prenotare un campo libero, così da riservarne l'uso. |
| RF-PRE-03 | Scelta guidata: prima il campo, poi l'orario | Come socio voglio scegliere prima il tipo di campo e poi vedere solo gli orari di inizio validi, così da non poter scegliere un orario impossibile. |
| RF-PRE-04 | Conferma immediata | Come socio voglio che la prenotazione sia confermata subito, se rispetta le regole, senza approvazione manuale. |
| RF-PRE-05 | Errore chiaro sullo slot già preso | Come socio voglio ricevere un messaggio chiaro se qualcuno ha preso lo slot mentre prenotavo. |
| RF-PRE-06 | Le mie prenotazioni | Come socio voglio vedere le mie prenotazioni con stato (da pagare, pagata, no-show) e importo da pagare. |
| RF-PRE-07 | Prenotazione per conto di un socio | Come admin voglio prenotare al posto di un socio che si presenta al chiosco o al bar, così da servire chi non usa internet. |
| RF-PRE-08 | Blocchi admin con causale | Come admin voglio bloccare un campo per un periodo qualsiasi (anche un pomeriggio intero) con una causale (pulcini, manutenzione), così da riservarlo per le attività dell'associazione. |
| RF-PRE-09 | Cancellazione solo dall'admin | Come admin voglio cancellare qualsiasi prenotazione, così da gestire le disdette telefoniche. |

### 5.2 Soci, tessere e account (area B)

| ID | Titolo | Descrizione |
|----|--------|-------------|
| RF-SOC-01 | Creazione del socio | Come admin voglio inserire un nuovo socio (nome, cognome, email), che riceve automaticamente il numero di tessera successivo, dopo che ha pagato i 10 € di persona. |
| RF-SOC-02 | Generazione del link di attivazione | Come admin voglio che il sistema generi un link monouso da copiare e inviare a mano via email, perché la piattaforma non invia email. |
| RF-SOC-03 | Attivazione dell'account | Come nuovo socio voglio aprire il link e scegliere username e password, inserendo la password due volte, così da avere un account personale. |
| RF-SOC-04 | Login | Come socio voglio accedere con username e password. |
| RF-SOC-05 | Avviso di scadenza | Come socio voglio un popup che mi avvisi che la tessera sta per scadere, così da rinnovarla in tempo. |
| RF-SOC-06 | Rinnovo | Come admin voglio un pulsante "Rinnova", disponibile solo nell'ultimo mese di validità, che estende la tessera di un anno. |
| RF-SOC-07 | Nuova tessera dopo la scadenza | Come admin voglio emettere una tessera nuova, con numero nuovo, a chi ha lasciato scadere la propria. |
| RF-SOC-08 | Registro del pagamento della tessera (facoltativo) | Come admin posso annotare il pagamento della tessera, ma il sistema non è fiscale. |

### 5.3 Pagamenti, penalità e funzioni admin (area C)

| ID | Titolo | Descrizione |
|----|--------|-------------|
| RF-PEN-01 | Registrare il pagamento | Come admin voglio segnare una prenotazione come pagata quando il socio paga di persona l'intero importo. |
| RF-PEN-02 | Registrare il no-show | Come admin voglio segnare che un socio non si è presentato (o non ha pagato), così che il sistema generi una penalità. |
| RF-PEN-03 | Avviso al socio | Come socio con una penalità voglio vedere un avviso che mi chiede di passare a pagare. |
| RF-PEN-04 | Saldare una penalità | Come admin voglio segnare come saldata una penalità quando il socio paga in ritardo, così che torni a poter prenotare. |
| RF-PEN-05 | Accettare una giustificazione | Come admin voglio annullare una penalità senza pagamento quando accetto una giustificazione. |
| RF-PEN-06 | Vedere i soci sospesi e le loro prenotazioni | Come admin voglio sapere quali soci sono sospesi e quali prenotazioni future hanno, così da decidere se cancellarle a mano. |
| RF-PEN-07 | Profilo storico | Come socio, anche se sospeso, voglio consultare il mio profilo storico: prenotazioni, pagamenti e penalità. |

### 5.4 Stati principali

**Prenotazione**
```
DA PAGARE ──(admin registra il pagamento intero)──► PAGATA
    │
    ├──(admin segna no-show)──► NO-SHOW ──► genera 1 penalità
    │
    └──(admin cancella)──► CANCELLATA
```

**Penalità:** `ATTIVA` → `SALDATA` (il socio paga dopo) oppure `GIUSTIFICATA` (l'admin accetta la giustificazione).

**Socio** (stato calcolato in tempo reale dalle penalità attive):

| Penalità attive | Stato | Può fare nuove prenotazioni? |
|---|---|---|
| 0 | Regolare | Sì |
| 1 | Avvisato | Sì, con un avviso di pagamento |
| ≥ 2 | Sospeso | No (⚠ durata: DA-PEN-01). Le prenotazioni già fatte restano |

**Tessera:** `VALIDA` → `IN SCADENZA` (ultimo mese: popup e rinnovo possibile) → `SCADUTA` (si emette una tessera nuova con numero nuovo).

**Account:** `IN ATTESA` (link generato) → `ATTIVO` (credenziali scelte dal socio).

Dettaglio completo in [glossario.md](glossario.md).

## 6. Regole di business

### 6.1 Prenotazioni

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

### 6.2 Soci e tessere

| ID | Regola |
|----|--------|
| RB-SOC-01 | Solo l'admin crea i soci. Non esiste registrazione autonoma online. |
| RB-SOC-02 | Il numero di tessera è progressivo, parte da 1 e non viene mai riassegnato. |
| RB-SOC-03 | Non si importano tessere esistenti: il sistema parte da zero. |
| RB-SOC-04 | Il link di attivazione si usa una sola volta. |
| RB-SOC-05 | Nessuno, admin compreso, può vedere le password. |
| RB-SOC-06 | Le password si salvano con Argon2, con sale e pepe. |
| RB-SOC-07 | La tessera vale un anno dalla data di iscrizione (es. 1° febbraio → 1° febbraio dell'anno dopo). |
| RB-SOC-08 | Il rinnovo è possibile solo nell'ultimo mese prima della scadenza. |
| RB-SOC-09 | La nuova scadenza si calcola dalla **vecchia scadenza**, non dal giorno del rinnovo: presentarsi prima non fa perdere giorni. |
| RB-SOC-10 | Una tessera scaduta non si rinnova: se ne emette una nuova con un nuovo numero. Non c'è periodo di grazia. |
| RB-SOC-11 | Un socio senza tessera valida non può prenotare (vedi RB-PRE-08). |
| RB-SOC-12 | Tessera e rinnovo si fanno e si pagano solo di persona (10 €). |

### 6.3 Pagamenti e penalità

| ID | Regola |
|----|--------|
| RB-PEN-01 | Prezzi per prenotazione, non per persona: calcio 60 € (90 min), tennis 18 €, pallacanestro ⚠ 25 € (DA-PEN-02), bocce 10 € (60 min). |
| RB-PEN-02 | I prezzi li decide l'amministrazione dell'associazione, non gli sviluppatori. |
| RB-PEN-03 | Il pagamento avviene solo di persona e solo per l'importo intero. Non esistono pagamenti parziali. |
| RB-PEN-04 | No-show e mancato pagamento sono la stessa cosa: chi si presenta paga, chi non paga non entra in campo. |
| RB-PEN-05 | Ogni no-show genera una penalità. |
| RB-PEN-06 | 1 penalità attiva → il socio vede un avviso, ma può ancora prenotare. |
| RB-PEN-07 | 2 o più penalità attive → il socio non può fare nuove prenotazioni. ⚠ Durata: DA-PEN-01 |
| RB-PEN-08 | La sospensione **non** cancella le prenotazioni già fatte. L'admin può cancellarle a mano. |
| RB-PEN-09 | Ogni penalità si salda o si giustifica singolarmente. Le penalità attive si contano in tempo reale. |
| RB-PEN-10 | Esempio: socio con 2 penalità che ne salda 1 → torna ad avere 1 penalità (avviso), quindi può di nuovo prenotare. |
| RB-PEN-11 | Solo l'admin registra pagamenti, no-show, saldi e giustificazioni. |
| RB-PEN-12 | Un cambio di prezzo non modifica gli importi delle prenotazioni già fatte. |

## 7. Requisiti non funzionali e vincoli

| ID | Categoria | Requisito |
|----|-----------|-----------|
| RNF-GEN-01 | Piattaforma | Applicazione web, utilizzabile da browser su Windows, macOS e Linux. |
| RNF-GEN-02 | Usabilità | Interfaccia responsive per desktop (da 1080p a 4K) e tablet. Lo smartphone non è richiesto. |
| RNF-GEN-03 | Usabilità | L'interfaccia guida l'utente: mostra solo campi, giorni e orari di inizio prenotabili, invece di segnalare l'errore dopo la conferma. |
| RNF-GEN-04 | Integrità | La creazione di una prenotazione è una **transazione atomica**: con richieste simultanee sullo stesso slot ne riesce una sola, anche se arrivano da admin diversi. |
| RNF-GEN-05 | Sicurezza | Password salvate con **Argon2**, con sale (diverso per ogni utente) e pepe (segreto dell'applicazione, fuori dal database e dal repository). |
| RNF-GEN-06 | Sicurezza | Nessuno, admin compreso, può leggere le password. Il link di attivazione è monouso e non indovinabile. |
| RNF-GEN-07 | Sicurezza | Le funzioni admin sono accessibili solo agli admin autenticati. |
| RNF-GEN-08 | Riservatezza | La bacheca pubblica non mostra chi ha prenotato. |
| RNF-GEN-09 | Manutenibilità | I parametri che possono cambiare (finestra di 14 giorni, massimo 3 prenotazioni, orari di apertura, durate, prezzi ⚠ DA-PEN-03) sono configurabili, non scritti nel codice. |
| RNF-GEN-10 | Tempo reale | Ogni prenotazione è visibile a tutti subito dopo la conferma. |

**Vincoli del committente**
- Nessuna integrazione con servizi di pagamento (Stripe, PayPal).
- Nessun invio di email (niente SMTP): il link di attivazione lo invia l'admin a mano.
- Nessuna importazione delle tessere esistenti: il sistema parte da zero.

## 8. Fuori ambito

| Funzione | Motivo |
|----------|--------|
| Pagamenti online | Vincolo del committente (complessità fiscale e burocratica) |
| Invio automatico di email | Vincolo del committente |
| Ottimizzazione per smartphone | Richiederebbe di riprogettare l'esperienza utente |
| Cancellazione delle prenotazioni da parte del socio | Si fa per telefono tramite l'admin |
| Iscrizione o rinnovo online | Si fanno solo di persona, perché richiedono il pagamento |
| Espulsione o blocco permanente di un socio | Possibile sviluppo futuro, da proporre a fine progetto |
| Ottimizzazione automatica degli slot liberi | Citata dal committente come complessa e non richiesta |

## 9. Domande aperte per il committente

### Priorità alta: cambiano il modello dei dati o le regole principali

| ID | Domanda | Area | Stato |
|----|---------|------|-------|
| DA-PEN-01 | La sospensione dura 30 giorni o finché il socio non salda? | C | aperta |
| DA-PRE-01 | Una prenotazione già iniziata conta tra le 3 attive? | A | aperta |
| DA-SOC-02 | Con una tessera nuova il socio mantiene account, storico e **penalità attive**? | B | aperta |
| DA-PEN-04 | Cosa succede a una prenotazione passata che l'admin non segna? | C | aperta |
| DA-PEN-02 | La pallacanestro costa 25 € o 5 €? | C | aperta |
| DA-SOC-01 | Quali dati del socio salviamo (indirizzo, telefono)? | B | aperta |

### Priorità media

| ID | Domanda | Area | Stato |
|----|---------|------|-------|
| DA-PRE-04 | Quando l'admin prenota per un socio valgono 14 giorni, limite di 3, tessera valida e sospensione? | A | aperta |
| DA-PRE-07 | Un blocco admin può sovrapporsi a una prenotazione già fatta da un socio? | A | aperta |
| DA-PEN-03 | I prezzi sono modificabili dall'admin nel sistema? | C | aperta |
| DA-PEN-05 | Una penalità ha un importo diverso dal prezzo della prenotazione? | C | aperta |
| DA-SOC-04 | Come si recupera una password dimenticata senza invio di email? | B | aperta |
| DA-SOC-03 | Il link di attivazione scade? Si può rigenerare? | B | aperta |
| DA-PEN-07 | Le penalità scadono dopo un certo tempo? | C | aperta |
| DA-SOC-08 | Gli admin sono anche soci? Come si crea il primo admin? | B | aperta |

### Priorità bassa: possiamo proporre noi una soluzione

| ID | Domanda | Area | Proposta del team |
|----|---------|------|-------------------|
| DA-PRE-02 | Ultimo inizio del calcio: 21:30 o 22:30? | A | 21:30 (regola esplicita) |
| DA-PRE-03 | La causale dei blocchi va mostrata in bacheca? | A | Solo agli admin |
| DA-PRE-05 | Che periodo mostra la bacheca pubblica? | A | Oggi + 14 giorni |
| DA-PRE-06 | L'admin può spostare una prenotazione? | A | No: cancella e rifà |
| DA-SOC-05 | Quando scade un'iscrizione del 29 febbraio? | B | 28 febbraio |
| DA-SOC-06 | Frequenza del popup di scadenza? | B | 30 giorni, poi settimanale, poi giornaliero |
| DA-SOC-07 | Login con username o email? | B | Username univoco |
| DA-PEN-06 | Come si mostra l'avviso di penalità? | C | Barra fissa in alto finché non si salda |
| DA-PEN-08 | Il socio va avvisato se l'admin gli cancella una prenotazione? | C | Sì, al login successivo |


## 10. Decisioni già prese

| ID | Data | Area | Decisione | Fonte | Confermata dal committente? |
| D-PEN-01 | 03/12/2026 | C | No-show e mancato pagamento sono la stessa cosa | Lezione: "pensare che il no show il no pagamento sono la stessa cosa" | Sì (a lezione) |
| D-PEN-02 | 03/12/2026 | C | Le penalità si saldano singolarmente e si contano in tempo reale | Lezione: "il numero di avvisi che viene calcolato in tempo reale" | Sì (a lezione) |
| D-PEN-03 | 03/12/2026 | C | Nessun pagamento parziale | Lezione: "non ci sono [...] pagamenti parziali" | Sì (a lezione) |
| D-SOC-01 | 03/12/2026 | B | Una tessera scaduta non si rinnova: tessera nuova con numero nuovo, senza periodo di grazia | Lezione: "la rifà nuova perché così evitiamo questa roba del periodo di grazia" | Sì (a lezione) |
| D-SOC-02 | 03/12/2026 | B | Il rinnovo anticipato parte dalla vecchia scadenza | Lezione: "vale dal 1 gennaio dell'anno dopo, quindi non perdi nessun giorno" | Sì (a lezione) |
| D-PRE-01 | 03/12/2026 | A | Nessuna approvazione manuale delle prenotazioni | Lezione: "non c'è bisogno di un'approvazione manuale" | Sì (a lezione) |
| D-GEN-01 | 09/12/2026 | Tutte | "voce" nella trascrizione significa bocce: i campi sono 1 calcio, 2 tennis, 1 pallacanestro, 1 bocce | Team, dal contesto ("Il campo la voce costa 10 € delle bocce") | No – confermare |
| D-GEN-02 | 09/12/2026 | Tutte | ID con prefisso di area (PRE, SOC, PEN, GEN) | Team | Non serve |

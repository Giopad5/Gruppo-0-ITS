# Area B – Soci, tessere, registrazione, account, sicurezza

_Responsabile: B_ · _Stato: prima stesura generata con Claude, DA RIVEDERE_

Termini e stati: vedi [glossario.md](glossario.md).

## Requisiti funzionali (RF)

- **RF-SOC-01 – Creazione del socio.** Come admin voglio inserire un nuovo socio (nome, cognome, email), che riceve automaticamente il numero di tessera successivo, dopo che ha pagato i 10 € di persona.
  > "come ti chiami Tony [...] tessera numero 7932 e questo non se inventa sarà un progressivo [...] mi dai l'indirizzo e-mail"
- **RF-SOC-02 – Generazione del link di attivazione.** Come admin voglio che il sistema generi un link monouso da copiare e inviare a mano via email, perché la piattaforma non invia email.
  > "la piattaforma genera un link [...] l'amministratore copia il link e lo manda a mano via mail"
- **RF-SOC-03 – Attivazione dell'account.** Come nuovo socio voglio aprire il link e scegliere username e password, inserendo la password due volte, così da avere un account personale.
  > "quando apre questo link che una sola volta lui può scegliersi [...] La mette due volte dentro come due siti normali per non sbagliarsi"
- **RF-SOC-04 – Login.** Come socio voglio accedere con username e password.
  > "entra nell'account user name e password che si è scelto lui"
- **RF-SOC-05 – Avviso di scadenza.** Come socio voglio un popup che mi avvisi che la tessera sta per scadere, così da rinnovarla in tempo.
  > "Il sistema avvisa un utente mediante popup [...] guarda che ti scade la tessera"
- **RF-SOC-06 – Rinnovo.** Come admin voglio un pulsante "Rinnova", disponibile solo nell'ultimo mese di validità, che estende la tessera di un anno.
  > "un mese prima della scadenza ha un pulsante rinnova che permette di aggiornare, cioè di un altro anno solare la tessera"
- **RF-SOC-07 – Nuova tessera dopo la scadenza.** Come admin voglio emettere una tessera nuova, con numero nuovo, a chi ha lasciato scadere la propria.
  > "ti è scaduta la devi rifare nuova [...] gli verrà dato un ID nuovo successivo"
- **RF-SOC-08 – Registro del pagamento della tessera (facoltativo).** Come admin posso annotare il pagamento della tessera, ma il sistema non è fiscale.
  > "registra il pagamento se vuole ma anche no perché non è una piattaforma fiscale"

## Regole di business (RB)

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

## Requisiti non funzionali (RNF)

| ID | Requisito |
|----|-----------|
| RNF-GEN-01 | Piattaforma web, funzionante su Windows, macOS e Linux con un browser. |
| RNF-GEN-02 | Interfaccia responsive per desktop (da 1080p a 4K) e tablet. Lo smartphone non è richiesto. |
| RNF-GEN-03 | Nessuna integrazione con pagamenti (Stripe, PayPal) né con server di posta (SMTP). |
| RNF-GEN-04 | Password con Argon2, sale e pepe. Il pepe non sta nel database né nel repository. |

## Casi limite

- Iscrizione il 29 febbraio di un anno bisestile → quando scade? Il docente scherza ("ti metti un giorno in più gratis"), ma va deciso (DA-SOC-05).
- Il socio si presenta 2 mesi prima della scadenza → rinnovo rifiutato, deve tornare nell'ultimo mese.
- Il socio rinnova il 15 dicembre con scadenza al 1° gennaio 2027 → la nuova scadenza è il 1° gennaio 2028.
- Il socio si presenta il 15 gennaio con la tessera scaduta il 1° gennaio → nuova tessera con nuovo numero.
- Il socio apre il link di attivazione una seconda volta → il link non è più valido.
- Il socio non usa mai il link → l'account resta in attesa (DA-SOC-03).

## Fuori ambito (da proporre a fine progetto)

- Espulsione o blocco permanente di un socio (es. ha rovinato le attrezzature). Il docente consiglia di tenerlo da parte e proporlo alla fine.
  > "questi requisiti che solleticano l'appetito del cliente metteteli parte [...] me lo vendi alla fine del progetto"

## Domande aperte

- **DA-SOC-01 – Quali dati del socio salviamo?** Il committente cita nome, cognome, numero di tessera ed email, ma accenna anche a sapere "dove abiti".
  > "io so dalla tessera posso risalire il fatto che tu hai quel numero lì abiti lì"
  > Servono indirizzo e telefono? (Il telefono serve per le disdette e per contattare chi fa no-show.)
- **DA-SOC-02 – Con una tessera nuova il socio mantiene lo stesso account?** Stesso username e password, o deve riattivarsi con un nuovo link? Lo storico delle prenotazioni e delle penalità resta?
- **DA-SOC-03 – Il link di attivazione scade dopo un certo tempo?** L'admin può rigenerarlo?
- **DA-SOC-04 – Password dimenticata.** Senza invio di email, come si recupera? Proposta: l'admin genera un nuovo link di reimpostazione e lo invia a mano.
- **DA-SOC-05 – Scadenza delle iscrizioni del 29 febbraio.** Scade il 28 febbraio o il 1° marzo?
- **DA-SOC-06 – Frequenza del popup di scadenza.** Il docente dice che la specifica la proponiamo noi.
  > "il messaggio viene mostrato prima a un mese poi [...] ogni settimana [...] e nell'ultima settimana te lo mostro ogni giorno"
  > Proposta: a 30 giorni, poi una volta a settimana, poi ogni giorno negli ultimi 7, una volta per login.
- **DA-SOC-07 – Login con username o con email?** Il committente dice "user name". L'username deve essere univoco e diverso dall'email?
- **DA-SOC-08 – Gli admin sono anche soci?** Come si crea il primo admin?

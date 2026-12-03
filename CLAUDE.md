# Progetto: Sistema prenotazioni associazione sportiva

## Fase attuale
REQUISITI. Non scrivere codice. Il prodotto di questa fase è docs/requisiti.md.

## Fonti di verità (in ordine)
1. docs/decisioni.md – decisioni confermate dal committente o dal team
2. docs/trascrizione.txt – parole del committente
3. Mai inventare regole di business. Se qualcosa non è coperto,
   aggiungilo a docs/domande-aperte.md invece di decidere.

## Vincoli già noti
- Piattaforma web responsive (desktop/tablet). Mobile fuori ambito.
- Nessun pagamento online, nessun invio email (link copiato a mano dall'admin).
- Password con Argon2 (sale + pepe). Nessuno vede le password.
- Due prenotazioni sullo stesso slot non devono mai coesistere (transazione atomica).
- Apertura 9:00–23:00, slot da 15 min. Calcio 90 min, altri campi 60 min.
- Finestra di prenotazione 14 giorni, massimo 3 prenotazioni attive per socio.

## Convenzioni dei documenti
- Requisiti funzionali: RF-XX, user story "Come <ruolo> voglio <azione> così che <scopo>"
- Regole di business: RB-XX, una regola verificabile per riga
- Requisiti non funzionali: RNF-XX
- Domande aperte: DA-XX con area, domanda e citazione dalla trascrizione

## Divisione del team
- A: prenotazioni, slot, concorrenza, bacheca pubblica
- B: soci, tessere, registrazione, account, sicurezza
- C: pagamenti, penalità, sospensioni, funzioni admin

## Comportamento richiesto
- Spiega sempre le scelte tecniche: dobbiamo saperle giustificare all'esame.
- Quando trovi una contraddizione nella trascrizione, segnalala, non risolverla.

# Progetto: Sistema prenotazioni associazione sportiva

## Fase attuale
REQUISITI. Non scrivere codice. Il prodotto di questa fase è docs/requisiti.md.

## Fonti di verità (in ordine)
1. docs/decisioni.md – decisioni confermate dal committente o dal team
2. docs/glossario.md – attori, stati e cicli di vita concordati dal team
3. docs/trascrizione.txt – parole del committente
4. Mai inventare regole di business. Se qualcosa non è coperto,
   aggiungilo come domanda aperta nel file della tua area invece di decidere.

## Attenzione: la trascrizione è un riconoscimento vocale
Contiene molti errori di trascrizione. Quelli noti:
- "voce", "la voce", "a voce" = **bocce** (campo da bocce). NON esiste un campo da volley.
- "Beppi", "Peppi", "Bepo", "Becco", "Bello", "Deppy", "Bi" = sempre l'addetto/admin del chiosco.
- "macheca" = bacheca; "l'A", "l'ad", "l'ing", "l'armi" = l'admin.
- "cloud", "clode", "Claude" = Claude (l'assistente AI).
- "argon 2" / "Argo 2" = Argon2; "SMTp" = SMTP.
- "lo show", "uno show" = no-show (mancata presentazione).
- "Tony Alchiorre / Elchiorre / Melchiorre" = stesso esempio di nuovo socio.
- "palle girate" = nome inventato di località (scherzo).
Il docente alterna il ruolo di committente e di professore: i consigli
"da professore" (es. inverti l'ordine campo → orario) non sono requisiti
del committente, ma suggerimenti di progettazione.

## Vincoli già noti
- Piattaforma web responsive (desktop/tablet). Mobile fuori ambito.
- Nessun pagamento online, nessun invio email (link copiato a mano dall'admin).
- Password con Argon2 (sale + pepe). Nessuno vede le password.
- Due prenotazioni sullo stesso slot non devono mai coesistere (transazione atomica).
- Apertura 9:00–23:00, slot da 15 min. Calcio 90 min, altri campi 60 min.
- Finestra di prenotazione 14 giorni, massimo 3 prenotazioni attive per socio.

## Convenzioni dei documenti
Ogni ID ha il prefisso dell'area, per evitare collisioni quando si uniscono i file:
- Area A prenotazioni → `PRE`, area B soci → `SOC`, area C penalità/admin → `PEN`, trasversale → `GEN`
- Requisiti funzionali: `RF-PRE-01`, user story "Come <ruolo> voglio <azione> così che <scopo>"
- Regole di business: `RB-PRE-01`, una regola verificabile per riga
- Requisiti non funzionali: `RNF-GEN-01`
- Domande aperte: `DA-PRE-01` con domanda e citazione esatta dalla trascrizione
- Decisioni: `D-PRE-01`
Le domande aperte si scrivono nel file della propria area. Solo l'integratore
le riporta in docs/domande-aperte.md e docs/decisioni.md.

## File delle aree
- Area A: docs/area-prenotazioni.md – prenotazioni, slot, concorrenza, bacheca pubblica
- Area B: docs/area-soci.md – soci, tessere, registrazione, account, sicurezza
- Area C: docs/area-penalita.md – pagamenti, penalità, sospensioni, funzioni admin

## Ruoli
- Fase requisiti: una persona per area (A, B, C) + un integratore (non lo sviluppatore).
- Fase sviluppo: sviluppatore (unico che scrive codice), tester, analista/referente.

## Comportamento richiesto
- Spiega sempre le scelte tecniche: dobbiamo saperle giustificare all'esame.
- Quando trovi una contraddizione nella trascrizione, segnalala, non risolverla.

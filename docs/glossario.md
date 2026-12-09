# Glossario e basi comuni

> Questo file fissa termini, attori e stati **condivisi da tutte e tre le aree**.
> Le aree li usano e non li ridefiniscono. Ogni modifica passa da una PR rivista da tutti.
> Le voci segnate ⚠ dipendono da una domanda aperta.

## 1. Termini

| Termine | Significato |
|---------|-------------|
| Associazione | Piccola associazione sportiva dilettantistica, proprietaria degli impianti. |
| Campo | Impianto prenotabile. Sono 5: 1 calcio, 2 tennis (prenotabili ognuno in modo indipendente), 1 pallacanestro, 1 bocce. Non ne sono previsti di nuovi. |
| Socio | Persona con tessera dell'associazione. Solo i soci possono prenotare. |
| Tessera | Iscrizione con numero progressivo che non viene mai riassegnato. Vale un anno solare dalla data di iscrizione. Costa 10 € e si paga solo di persona. |
| Admin | Gestore del chiosco o del bar convenzionato. Possono essercene uno o più. |
| Visitatore | Chiunque apra il sito senza login. |
| Slot | Intervallo di 15 minuti. Una prenotazione può iniziare solo all'inizio di uno slot (9:00, 9:15, 9:30…). |
| Durata fissa | Calcio 90 minuti; tennis, pallacanestro e bocce 60 minuti. Il socio non sceglie la durata. |
| Orario di apertura | 9:00–23:00. Una prenotazione deve **finire** entro le 23:00. |
| Finestra di prenotazione | Si può prenotare fino a 14 giorni nel futuro. Il valore deve essere configurabile. |
| Prenotazione attiva | ⚠ Per ora: prenotazione futura non cancellata (vedi DA-PRE-01). Massimo 3 per socio. |
| Prenotazione admin (blocco) | Prenotazione fatta dall'admin con una causale (pulcini, manutenzione, squadra). Non ha i vincoli del socio, tranne gli slot da 15 minuti. |
| Link di attivazione | Link monouso generato dal sistema. L'admin lo invia a mano via email al nuovo socio, che lo usa per scegliere username e password. |
| No-show | Mancata presentazione. Per decisione del committente **equivale al mancato pagamento**. |
| Penalità | Generata da un no-show. Si risolve quando il socio paga o quando l'admin accetta una giustificazione. |
| Bacheca pubblica | Vista delle occupazioni dei campi (libero/occupato), consultabile senza login. Non mostra chi ha prenotato. |

## 2. Attori

| Attore | Cosa può fare |
|--------|---------------|
| **Visitatore** | Vedere la bacheca pubblica. |
| **Socio** | Accedere, prenotare (rispettando le regole), vedere le proprie prenotazioni, le penalità e il profilo storico. **Non** può cancellare le prenotazioni. |
| **Admin** | Creare soci e generare il link di attivazione; rinnovare tessere; prenotare per conto di un socio o fare blocchi con causale; cancellare qualsiasi prenotazione; registrare pagamenti e no-show; accettare giustificazioni. |

## 3. Ciclo di vita della prenotazione

```
                 (socio o admin prenota; nessuna approvazione manuale)
                                 │
                                 ▼
                       ┌──────────────────┐
     admin cancella ◄──│  DA PAGARE        │
   (es. su telefonata) │  (confermata)     │
          │            └──────────────────┘
          ▼               │            │
    ┌───────────┐  admin registra   admin segna
    │ CANCELLATA│  pagamento intero  no-show
    └───────────┘         │            │
                          ▼            ▼
                    ┌─────────┐   ┌──────────────────┐
                    │ PAGATA  │   │ NO-SHOW           │──► genera 1 PENALITÀ
                    └─────────┘   └──────────────────┘
```
- Il pagamento è **solo intero**: non esistono pagamenti parziali.
- I blocchi admin non hanno pagamento né penalità.
- ⚠ Cosa succede a una prenotazione passata che l'admin non segna né pagata né no-show? (DA-PEN-04)

## 4. Ciclo di vita della penalità

```
  ATTIVA ──(il socio paga in seguito)──────────► SALDATA
     │
     └───(l'admin accetta la giustificazione)──► GIUSTIFICATA
```
Ogni penalità si risolve **singolarmente**. Il numero di penalità attive si calcola in tempo reale.

## 5. Stato del socio (calcolato, non salvato)

| Penalità attive | Stato | Effetto |
|---|---|---|
| 0 | **Regolare** | Può prenotare |
| 1 | **Avvisato** | Vede un avviso di pagamento, ma può ancora prenotare |
| ≥ 2 | **Sospeso** | Non può fare **nuove** prenotazioni; quelle già fatte restano. ⚠ Durata: vedi DA-PEN-01 |

Inoltre il socio **non può prenotare** per una data in cui la sua tessera non è valida.

## 6. Ciclo di vita della tessera

```
 VALIDA ──(manca ≤ 1 mese)──► IN SCADENZA ──(data di scadenza)──► SCADUTA
                                  │                                  │
                     rinnovo dall'admin:                  non si rinnova: tessera NUOVA
                     +1 anno dalla vecchia scadenza       con numero nuovo, il vecchio
                     (non dal giorno del rinnovo)         numero è perso per sempre
```
- In stato IN SCADENZA: popup di avviso al socio e pulsante "Rinnova" per l'admin.
- ⚠ Con una tessera nuova il socio mantiene lo stesso account? (DA-SOC-02)

## 7. Account

```
 CREATO DALL'ADMIN ──(il socio apre il link monouso e sceglie le credenziali)──► ATTIVO
 (link generato, in attesa)
```

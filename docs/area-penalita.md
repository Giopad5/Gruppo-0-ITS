# Area C – Pagamenti, penalità, sospensioni, funzioni admin

_Responsabile: C_ · _Stato: prima stesura generata con Claude, DA RIVEDERE_

Termini e stati: vedi [glossario.md](glossario.md).

## Requisiti funzionali (RF)

- **RF-PEN-01 – Registrare il pagamento.** Come admin voglio segnare una prenotazione come pagata quando il socio paga di persona l'intero importo.
  > "qua devono arrivare 60 € se non arrivano i 60 € tutto viene segnato come non pagato"
- **RF-PEN-02 – Registrare il no-show.** Come admin voglio segnare che un socio non si è presentato (o non ha pagato), così che il sistema generi una penalità.
  > "L'amministratore segna la mancata presentazione no che genera una penalità"
- **RF-PEN-03 – Avviso al socio.** Come socio con una penalità voglio vedere un avviso che mi chiede di passare a pagare.
  > "viene generata una penalità che verrà notificata" / "si avvisa all'utente come è tutto da decidere no con una barra con un pop-up"
- **RF-PEN-04 – Saldare una penalità.** Come admin voglio segnare come saldata una penalità quando il socio paga in ritardo, così che torni a poter prenotare.
  > "è andato a pagare dopo [...] tieni qua i quei 60 € basta lo blocca"
- **RF-PEN-05 – Accettare una giustificazione.** Come admin voglio annullare una penalità senza pagamento quando accetto una giustificazione.
  > "ti registro una cosa amici come prima è successo un'eccezione"
- **RF-PEN-06 – Vedere i soci sospesi e le loro prenotazioni.** Come admin voglio sapere quali soci sono sospesi e quali prenotazioni future hanno, così da decidere se cancellarle a mano.
  > "viene segnalato l'amministratore [...] Aspetta che tolgo le altre due e le toglie a mano"
- **RF-PEN-07 – Profilo storico.** Come socio, anche se sospeso, voglio consultare il mio profilo storico: prenotazioni, pagamenti e penalità.
  > "l'utente è sospeso cosa può fare no vede il profilo storico"

## Regole di business (RB)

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

## Casi limite

- Socio con 3 prenotazioni: no-show alla prima → 1 penalità, le altre 2 restano e può prenotarne un'altra.
- No-show anche alla seconda → 2 penalità, sospeso. La terza prenotazione resta; l'admin decide se cancellarla.
- Il gruppo paga 50 € su 60 € → per il sistema non è pagata. Si registra il no-show o si attende il saldo intero.
- Penalità giustificata (ricovero in ospedale) → la penalità sparisce senza pagamento.
- Il socio paga in anticipo e poi non si presenta → per il sistema conta solo che abbia pagato: nessuna penalità.
  > "l'importante è che hai pagato la prenotazione"

## Domande aperte

- **DA-PEN-01 – Durata della sospensione.** 30 giorni o finché il socio non salda?
  > "Questo avevo scritto e per 30 giorni però in realtà fin quando non ha pagato" / "Semplicemente la sospensione di 30 giorni"
  > Il punto è importante: con RB-PEN-09 la regola «finché non salda» viene da sola; con 30 giorni serve sapere da quando si contano e se pagare la accorcia.
- **DA-PEN-02 – Prezzo della pallacanestro: 25 € o 5 €?**
  > "Il campo da pal canestro costa 25 e dura sempre un'ora" / "pallacanestro 5 euro un'ora"
- **DA-PEN-03 – I prezzi devono essere modificabili dall'admin nel sistema** o sono fissi nel codice?
  > "a parte che il prezzo nuovo sono indicazioni"
- **DA-PEN-04 – Prenotazione passata non segnata.** Se l'admin non segna né pagamento né no-show, cosa succede? Resta "da pagare" per sempre? Diventa no-show in automatico dopo un certo tempo?
- **DA-PEN-05 – Una penalità ha un importo?** Il socio deve pagare il prezzo della prenotazione mancata o c'è una cifra diversa?
- **DA-PEN-06 – Come si mostra l'avviso di penalità?** Il docente lascia a noi la specifica ("con una barra con un pop-up con [...] un suono molesto").
- **DA-PEN-07 – Le penalità scadono?** Un no-show di un anno fa conta ancora?
- **DA-PEN-08 – Se l'admin cancella una prenotazione, il socio va avvisato nel sistema?**

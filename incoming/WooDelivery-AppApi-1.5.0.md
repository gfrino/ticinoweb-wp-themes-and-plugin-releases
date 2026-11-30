### Added
- **Condizioni sui codici sconto**, nella scheda del codice (WooCommerce → Marketing → Codici promozionali):
  - *Generale → Consegna e ritiro gratuiti*: con il codice ogni consegna e ogni ritiro costano 0, anche le tariffe fisse (la casella «Spedizione gratuita» di WooCommerce sblocca solo i metodi «Spedizione gratuita» che richiedono un codice).
  - *Restrizioni d'uso → Solo con ritiro presso*: il codice vale solo se il cliente sceglie uno dei punti di ritiro CodeRockz selezionati (es. le scuole di una promo studenti).
  - *Restrizioni d'uso → Solo in questi giorni* e *Fascia oraria*: il codice vale solo se il giorno e l'orario di consegna o ritiro scelti stanno nei giorni e nella fascia indicati (es. pausa pranzo, lun–ven 11:45–13:30). Senza orario scelto conta l'ora attuale.
- Le condizioni si controllano quando il cliente conferma l'ordine sul sito, con un messaggio che dice cosa scegliere; quando il codice viene accettato il messaggio ricorda le condizioni.
- Gli ordini creati dall'app (REST API) non vengono controllati: l'app non manda il punto di ritiro scelto.


### Added
- **Orari dell'app uguali a quelli del sito**, da accendere sito per sito (`wp option update wdaapi_follow_site_slots yes --url=<sito>`; spento non cambia nulla per le altre app). Prima l'app conosceva solo i giorni della settimana e le fasce già passate; ora `get-delivery-time` e `get-pickup-time` rispettano anche: giorni chiusi e aperture speciali del calendario CodeRockz, orario di chiusura, tempo di preparazione, fascia in corso, numero massimo di ordini per fascia e per giorno, fasce aperte o chiuse in certe date, nascoste per oggi o domani o dopo la loro ora di chiusura.
  - La lista resta in memoria 15 secondi (invece di 3 minuti); con `fresh=1` si ricalcola subito, per il controllo prima del pagamento.
  - Se CodeRockz non risponde la risposta è un errore 503, non più una lista vuota che sembrava «chiuso».
  - Non coperte, perché l'app non manda il dato: regole legate a prodotto o categoria, metodo o zona di spedizione, punto di ritiro.
- **Prenotazione dei codici sconto a uso limitato** mentre il cliente dell'app paga: `POST wc-wdapi/v1/coupon-hold` e `coupon-release` (chiave API WooCommerce con scrittura). Usa la prenotazione di WooCommerce, quindi il codice risulta occupato anche nella cassa del sito, e scade da sola dopo 15 minuti.
- `coupon-hold` controlla anche le condizioni del codice (giorni, fascia oraria; un codice legato al punto di ritiro vale solo sul sito).


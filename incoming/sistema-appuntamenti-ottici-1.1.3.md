
### Fixed
- **I clienti non riuscivano più a prenotare**: la pagina con il calendario resta nella cache delle pagine (LiteSpeed la tiene fino a 7 giorni) con dentro il codice di sicurezza (nonce) che scade dopo 12-24 ore. Da quel momento ogni giorno scelto mostrava «Nessun orario disponibile» e l'invio dava «Errore di rete». Ora il calendario chiede al server codice, orari e chiusure aggiornati appena si apre, e se il codice è scaduto lo rinnova e riprova da solo.
- Il calendario pubblico mostrava gli orari e le chiusure della copia in cache, non quelli salvati: ora usa sempre quelli attuali.
- Salvando Orari e Chiusure la cache delle pagine viene svuotata, così anche lo stato «Attive / Disattivate» cambia subito sul sito.


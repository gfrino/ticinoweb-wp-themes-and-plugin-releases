### Changed
- L'inglese diventa la lingua principale del sito (tw-translate-plus `default_lang` = `en`, l'italiano passa a `/it/`). Quasi tutto il blog e' scritto in inglese: prima l'italiano era la lingua principale ma mostrava contenuti inglesi.
- Tutti i testi del tema passati da `casa_dei_ponti_t()` / `casa_dei_ponti_e()` sono ora scritti in inglese (presi dalle traduzioni inglesi gia' approvate sul sito, con qualche ritocco: «min read», «Back to the Casa Dei Ponti Home»...). Le frasi italiane originali sono state caricate in tw-translate-plus come traduzione italiana bloccata; le traduzioni tedesche e francesi esistenti sono state ricollegate ai nuovi testi inglesi.
- `assets/js/main.js`: etichette di ripiego del pulsante menu in inglese.

### Added
- Redirect 301 da `/en/...` allo stesso indirizzo senza prefisso, attivo solo quando la lingua principale di tw-translate-plus e' l'inglese.


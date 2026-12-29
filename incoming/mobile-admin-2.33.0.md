### Added
- **Gestione App → Chiusure sedi** (sul sito principale dei marchi con più sedi): chiude una sola sede, sul sito e nell'app insieme, con data e ora di chiusura e di riapertura e un messaggio per i clienti. Le altre sedi continuano a prendere ordini e la sede riapre da sola. Per ogni sede si vede lo stato di adesso e la prossima chiusura. Chi ha una sede sola non vede differenze.
- La chiusura è quella di «Gestione Woo» del sito della sede: una sola, non due da tenere uguali. La leggono il server dell'app prima di accettare un ordine (`GET wpadr/v1/closure`) e l'app per l'elenco delle sedi (`GET wpadr/v1/closures`). Il rifiuto degli ordini dell'app richiede il server aggiornato: Little Inka 1.4.0, Mr Joe City 1.6.0.
- Marchi con più sedi: alla cassa del sito non si può più ordinare in anticipo per un giorno o un orario in cui la sede sarà chiusa.
- Gestione Woo avvisa che il salvataggio vale per tutti i siti collegati e chiede conferma se sostituisce la chiusura di una singola sede.

### Fixed
- Alla fine di una chiusura il sito azzerava le date anche sui siti collegati: una sede con una chiusura sua, più lunga, riapriva in anticipo. Ora ogni sito azzera solo le proprie.


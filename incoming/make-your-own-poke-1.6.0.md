
### Added
- **Inclusi per misura**: in WooCommerce → Make your own Pokè una tabella nuova, una riga per gruppo e una colonna
  per misura, dove si scrive quanti ingredienti sono inclusi in una misura sola (es. Poké Kids e Poké M con 1 base
  inclusa, L e XL con 2). Vuoto = vale la regola del gruppo, mostrata in grigio; accanto si legge il risultato
  («1 inclusa») mentre si scrive. Vale nella pagina, nel carrello e nell'ordine: la seconda base sulla M si paga
  anche se il modulo arriva senza lo script.
- La descrizione del gruppo si adatta alla misura: con il gruppo globale «Minimo 1, dopo 2 si paga un extra»
  la Poké M mostra «dopo 1», insieme a «1 inclusa, poi + CHF 0.50» e al contatore «0 di 1 inclusa».
- Regole per l'app: `GET /wp-json/brtw/v1/regole` restituisce le misure con, per ogni gruppo, inclusi, prezzo
  dell'extra, minimo, massimo e porzioni, così l'app fa gli stessi conti del sito senza numeri fissi nel codice.

### Fixed
- La pagina delle impostazioni restava vuota per il gestore del negozio, che la vedeva nel menu: ora la apre.


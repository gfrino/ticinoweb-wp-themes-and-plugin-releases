### Added
- Lettore del libro: modello di pagina «Book reader» (`template-book.php`). Ogni capitolo e' un titolo H2 con ancora; indice laterale fisso che evidenzia il capitolo che si sta leggendo, barra di avanzamento in cima, pulsante per tornare su; su telefono l'indice sta in alto, chiuso, e si richiude dopo la scelta.
- Pagina «Books» (`page-books.php`, slug `books`): la biblioteca, un riquadro per ogni libro. Prima `/books/` non esisteva e rimandava alla home.
- Sezione del libro in home interattiva (`template-parts/book-spotlight.php`, usata anche in «Books»): la copertina e' un link al lettore e al passaggio del mouse si apre sulla prima pagina; al posto delle quattro schede fisse c'e' una linea del tempo per epoche (1837-1958) che mostra i capitoli di ciascuna, ognuno con il link diretto al capitolo; numero di capitoli e di foto contati dal libro.

### Fixed
- «Explore the Books Section» portava alla categoria Helvetic.LA; ora porta alla pagina «Books». Anche «Books» nel menu.

 - 2026-12-14
### Fixed
- Barra laterale: le categorie madri (es. «Also CaliSwiss») mostravano 0 perche' i loro articoli stanno nelle sottocategorie; ora contano anche quelli (`pad_counts`).
- Titoli delle schede: un hashtag lunghissimo usciva dalla scheda; ora va a capo.


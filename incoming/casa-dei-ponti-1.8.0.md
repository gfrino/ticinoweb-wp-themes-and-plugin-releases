### Added
- Pagina «Articles» (`page-articles.php`, pagina con slug `articles`): tutti gli articoli pubblicati, 12 per pagina, con una barra laterale a sinistra: collezioni (Tutti, Helvetic.LA, EMRPG Foundation) e argomenti (le altre categorie con almeno un articolo), ognuno col suo numero. Su telefono la barra sta sopra la griglia e gli argomenti partono chiusi.
- Gli archivi di categoria usano lo stesso schema (`template-parts/articles-browser.php`), con la categoria attiva evidenziata; 12 articoli per pagina.
- Home: sotto gli articoli il pulsante «Show all articles», che segue il filtro scelto (tutti → pagina Articles, Helvetic.LA o EMRPG → la loro categoria).

### Changed
- Home: il feed mostra solo i 6 articoli piu' recenti del filtro scelto, non piu' 27 schede.
- Menu: «Projects» al clic porta alla pagina Articles (la tendina con le due collezioni resta); anche «Article Archive», il pulsante della hero, il footer e la ricerca senza risultati puntano li'.
- Tutti i numeri (pulsanti della home, tendina, hero, footer, card del progetto) sono contati dal sito: prima erano scritti a mano (260+, 196, 11) e non tornavano. 260+ contava anche le bozze; gli articoli pubblicati sono 207.
- Scheda articolo in un solo file (`template-parts/article-card.php`) per home, pagina Articles e categorie.


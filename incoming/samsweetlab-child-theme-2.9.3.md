
- **Lo scorrimento morbido parte subito**: appena aperta la pagina i primi colpi di rotella restavano secchi, e la dolcezza arrivava dopo. Il file di Lenis veniva chiesto solo dopo che site.js (in fondo alla pagina) era partito, e finiva in coda a foto e caratteri: sul sito vero arrivava a 1265 ms dall'apertura. Ora la pagina ne chiede il download in testa, con priorità alta, e solo dove verrà usato: con il mouse e con le animazioni ammesse. Sul telefono non viene scaricato, come prima. L'indirizzo del file sta in un posto solo (`sweet_lenis_src()`), usato dal preload e da site.js.


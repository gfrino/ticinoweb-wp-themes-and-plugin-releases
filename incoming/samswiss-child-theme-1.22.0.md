# Nota di rilascio — samswiss

Cose che vanno fatte **sul server di produzione**, o decise dal cliente. Nessuna
è risolvibile dal tema.

## 1. Permalink prodotto — bloccante

In produzione le pagine prodotto rispondono **403**. La causa è la stessa trovata
in locale: l'opzione WooCommerce `product_base` contiene `/%product-category%`,
che non è un tag valido (quello valido è `%product_cat%`).

In locale è impostato a `/prodotto/%product_cat%` — con il prefisso `prodotto`,
**non** solo `/%product_cat%`: senza prefisso le rotte prodotto scavalcano quelle
delle pagine e ogni pagina finisce sul gateway INTRO. Backup del valore
precedente nell'opzione `samswiss_permalinks_backup`.

Da fare in produzione: impostare `product_base` a `/prodotto/%product_cat%`,
poi svuotare i permalink (Impostazioni → Permalink → Salva). Verificare subito
dopo che una pagina normale (es. `/chi-siamo/`) risponda ancora 200.

## 2. SMTP / SendGrid — bloccante per i form

`wp_mail()` restituisce sempre false: non c'è né sendmail né un trasporto
configurato, e `ticinoweb_email_method` non è impostato. Di conseguenza **né il
form contatti né la notifica newsletter partono**.

I dati non vengono perduti — le richieste finiscono in
`samswiss_contact_enquiries` e gli iscritti in `samswiss_newsletter_subscribers`,
entrambi esportabili in CSV — ma nessuno viene avvisato, e il visitatore legge
"Non è stato possibile inviare il messaggio. Scrivici direttamente all'indirizzo
email qui accanto."

Da fare: configurare SMTP o SendGrid nel ticinoCMS. Dopo la configurazione,
inviare un messaggio di prova e verificare che l'esito diventi
`?samswiss_contact=ok`.

## 3. Email `@localhost` nel contenuto — contenuto

La pagina Contatti mostra `vassalli@localhost`, `sales@localhost`,
`amministrazione@localhost`, `verkauf@localhost`, `logistica@localhost`. Sono nel
**contenuto** della pagina, non nel tema: vanno corretti nell'editor con gli
indirizzi `@sam-sa.ch` reali. Da fare per tutte le lingue in cui la pagina è
tradotta.

## 3b. Conteggi macchine — due correzioni al tema, due da fare nei contenuti

**Corretto nel tema.** I riquadri settore leggevano `$term->count`, che conta ogni
tipo di contenuto assegnato alla categoria: siccome queste categorie ospitano anche
`articolo-seo`, i numeri erano gonfiati da 0 a 9 unità per settore (Second Hand
mostrava 2 con una sola macchina; Carne & Pesce 29 con 20). Ora si usa
`samswiss_machine_count()`, che conta solo il tipo `post`.

Il totale della striscia usa `samswiss_machine_total()`: le macchine **distinte**
sotto PACKAGING LINES e figlie, **55**, non la somma dei riquadri (146). 29 delle 55
servono più settori — dodici ne servono sei, sono le termosigillatrici generaliste
(VG 500, FG 40, Ypsilon, Gamma, Magic 2.0, Lari) — quindi sommare i riquadri
conterebbe la stessa macchina fino a sei volte. Il totale è contato nella lingua di
default, perché il numero di macchine che SAM costruisce non cambia con la lingua.

**Da fare nei contenuti:**

1. **La categoria "Pesatura ed etichettatura" non è tradotta in WPML.** Esiste solo
   il termine italiano (#2019), quindi nelle altre sette lingue il riquadro
   contava zero. Il tema ora esclude i riquadri vuoti — in tedesco la pagina mostra
   6 settori invece di 7 — ma la soluzione vera è tradurre la categoria: fatto
   quello il riquadro ricompare da sé.
2. **Una scheda esiste solo in tedesco:** #10703 "Mehrkopfwaagen / Wägen", senza
   traduzione italiana. È la ragione per cui i settori tedeschi mostrano una
   macchina in più. Trattandosi di una pesatrice, è anche classificata nel settore
   sbagliato (pane e pasticceria) proprio perché il settore pesatura non è
   tradotto. Da riconciliare con la scheda italiana corrispondente.

## 3c. Cinque post fantasma della migrazione — contenuto

Cinque articoli pubblicati il 31/10/2025 contengono **lo stesso testo** (l'articolo
sul packaging nell'industria alimentare) in cinque lingue diverse, ma WPML li
registra tutti come **originali italiani**, ognuno con un `trid` proprio e quindi
slegato dagli altri. Nessuno ha titolo né immagine in evidenza; categoria
"Non categorizzato".

| ID | Lingua del testo | WPML |
|---|---|---|
| 23203 | romeno | `it`, originale |
| 23204 | ungherese | `it`, originale |
| 23205 | tedesco | `it`, originale |
| 23206 | francese | `it`, originale |
| 23268 | slovacco | `it`, originale |

Conseguenza: comparivano negli **archivi italiani** (InfoNews pagina 2 e 3) con
l'intestazione vuota e un estratto in romeno, mentre il pubblico che potrebbe
leggerli non li vede, perché nella sua lingua non esistono. Non esiste una
versione italiana o inglese di quel testo: sono traduzioni orfane.

**Difesa già nel tema:** `samswiss_hide_untitled_posts()` esclude dagli elenchi i
post senza titolo — una card con l'intestazione vuota non può mai essere corretta.
Restano pubblicati, raggiungibili per URL e **visibili in wp-admin**. Articoli
elencabili in italiano: da 60 a 55, esattamente i cinque.

**Da decidere sui contenuti.** Per renderli utili servono tre interventi per
ciascuno: assegnare la lingua corretta, scrivere il titolo in quella lingua,
aggiungere un'immagine. Per un articolo generico di cui il sito ha già otto
versioni italiane, la strada consigliata è **cestinarli** (il cestino è
reversibile). In tutto il sito ci sono comunque **13** articoli pubblicati senza
immagine in evidenza, questi cinque compresi.

## 3d. InfoNews elenca macchine, non articoli — da decidere

`template-parts/pages/infonews.php` interroga `post_type=post`. Su questo sito le
macchine *sono* post, e gli articoli editoriali stanno nel tipo `articolo-seo`.
Risultato misurato:

- articoli elencati da InfoNews: **55**
- di cui macchine: **55**
- articoli `articolo-seo` esistenti: **65**, e **non compaiono mai**

Quindi la pagina "InfoNews" mostra il catalogo macchine e nasconde i 65 articoli
veri. Non è stato cambiato: cosa deve elencare quella pagina è una decisione
editoriale. La correzione sarebbe interrogare `articolo-seo` invece di `post`,
lasciando le macchine agli archivi per settore.

## 4. Heading di Chi Siamo — contenuto

`/chi-siamo/` ha un salto `h1 → h3`: il titolo "S.A.M. SA Sistemi Automatici
Macchine" nel contenuto è un H3. Cambiarlo in H2 dall'editor.

## 5. Purge LiteSpeed — procedura

`wp litespeed-purge` da CLI falla con "cURL error 7". Durante lo sviluppo la
cache ha servito HTML vecchio più di una volta, falsando le verifiche. Serve una
procedura affidabile: svuotare dalla dashboard LiteSpeed, oppure verificare
sempre con una query string di cache-busting. L'ottimizzazione CSS/JS di
LiteSpeed è **off** e va lasciata off finché non è verificata: combina file che
il tema si aspetta separati.

## 6. URL morti: 301 alla home — scelta confermata

Il tema padre reindirizza ogni 404 alla home con un **301 permanente**, incluso
`/shop/page/99/` (chi sfoglia oltre l'ultima pagina viene espulso dallo shop).

È stato **deciso di lasciarlo così** per coerenza con gli altri siti. Conseguenze
accettate, da riesaminare se la SEO peggiora:

- Google riceve un 301, non un 404: gli URL morti restano indicizzati e possono
  contare come soft-404.
- Chi digita male non riceve alcun segnale dell'errore.

Se in futuro si vuole invertire: rimuovere l'azione dal child con
`remove_action( 'template_redirect', 'ticinoweb_redirect_404_to_home' )` agganciato
a `after_setup_theme` (il `functions.php` del child gira **prima** di quello del
padre, quindi la rimozione va differita) e aggiungere un `404.php`.

## 7. Master PNG in libreria — occasione non sfruttata

Restano circa 200 MB di master PNG opachi (immagini prodotto e articoli, es.
`SAPA.png` 14 MB) che in JPEG scenderebbero a circa 27 MB. Non fatto: cambierebbe
la consegna del catalogo su superfici che le verifiche di questo intervento non
coprono. Vedi `cutover-and-rollback.md` per il metodo già collaudato sui tre file
convertiti.

## 8. Scala tipografica — risolto

`DESIGN.md` era stato derivato dalla sola pagina Macchine e non documentava la
scala di shop, archivi, carrello, contatti e pagine editoriali: 17 `font-size`
vivevano fuori dal sistema pur essendo coerenti tra loro.

Scelta la strada di **documentare la scala reale** invece di riscrivere i valori:
11 step aggiunti al frontmatter (`page-display`, `page-display-narrow`,
`hero-display`, `hero-brand`, `section`, `section-band`, `section-panel`,
`article-section`, `item-title`, `small-body`, `nav-label`) più la prosa che ne
spiega il ruolo. Due valori sono stati unificati su step che il sistema già aveva,
perché erano doppioni: `page-content h3` da 1.8 a 1.7rem (riusa `subhead`) e
`promo-title` da 1.35 a 1.25rem (riusa `item-title`). Delta sotto i 2 px.

Rilievi del detector: **17 → 0**.

Unica eccezione registrata: `1.45rem` del gateway INTRO, in
`.impeccable/config.json`, perché il gateway è una superficie a sé che `DESIGN.md`
dichiara fuori da questo mondo. Reversibile da `/impeccable hooks status`.

## 9. Drift in DESIGN.md — risolto

Il "Don't" che vietava i token svizzeri su shop, archivi, contatti, header e
footer contraddiceva l'espansione approvata nel luglio 2026. Riscritto: l'unica
superficie fuori dal mondo è ora il gateway INTRO, correttamente. Aggiunto anche
un "Don't" nuovo che registra la trappola scoperta durante l'audit — mai scrivere
`.samswiss-swiss-world .woocommerce …` da solo, perché `woocommerce` sta sul
`<body>`.

## 10. main.css: dichiarazioni morte — pulizia futura

Il detector segnala 27 rilievi in `assets/css/main.css` (11 raggi, 9 font-size,
7 colori): la palette pre-svizzera (`#DB3334`, `#8f1f20`, `#0e2733`), i pill
`999px` e i raggi 10/8/6/3/2px, e la vecchia scala tipografica.

**Sono dichiarazioni morte, verificato nel reso**, non un difetto visibile: su
cinque superfici i valori calcolati danno `border-radius: 0px` su tutti gli
elementi interessati, il pill INTRO rende `rgb(17,17,17)` (ink svizzero, non il
rosso legacy) e i font risolvono agli step nuovi. `main.css` è la base che il
mondo svizzero scavalca interamente.

Non sono state registrate eccezioni: è debito reale, che vale una pulizia a sé
come quella già preparata per `woocommerce.css`. Silenziarlo nasconderebbe anche
i rilievi futuri su quel file.

## 11. CSS inline del kit Elementor: `!important` sul carrello — al cutover

`wp_head` stampa ancora un `<style>` del kit Elementor che dichiara, sulle celle
della tabella carrello:

```
.woocommerce-cart table.cart th,
.woocommerce-cart table.cart td { border: none !important; background: none !important; }
.woocommerce-cart table.cart   { background: rgba(247,247,247,.06); box-shadow: 4px 4px 4px rgba(0,0,0,.08); }
```

Effetto misurato: **nessuna regola d'autore riesce a disegnare un filo su quelle
celle** — un bordo magenta da 6px sul selettore del tema non ha dipinto nulla.
Per questo i fili della tabella carrello, e il `display` della colonna miniatura
nel layout impilato, portano `!important` in `site-swiss.css`. Sono gli unici del
mondo svizzero.

Alla disattivazione di Elementor quel blocco inline scompare: i due `!important`
vanno rimossi in quel momento (cercare "Elementor kit" in `site-swiss.css`).
Da verificare anche che l'ombra e il fondo grigio della tabella non tornino, e
che il carrello resti su due colonne.

## 12. Foto della sede su Chi Siamo — sostituzione a runtime, da rendere definitiva

La pagina Chi Siamo mostrava `Foto-Esterno-di-SAM-scaled.jpg`: stessa ripresa aerea
della sede, ma con l'**insegna vecchia** (`www.samswiss.com`, "VENDITA DIRETTA").
L'INTRO usa ora la foto aggiornata (`sede-sam-aerea-1672.jpg`, insegna "SOLUZIONI
INDUSTRIALI"), e su richiesta del cliente Chi Siamo mostra la stessa.

**Come è fatto oggi.** `samswiss_lighten_hero_in_content()` sostituisce l'URL a
*render time*, non nel database. Il nome del file è scritto nel corpo della pagina
una volta in italiano e **quattro volte in ciascuna delle sette traduzioni**:
riscrivere otto post per cambiare una fotografia non è lavoro da tema. Verificato su
it, en, fr, de, sk: zero occorrenze della vecchia, la nuova servita in tutte.

Il filtro aggiunge anche un `alt` descrittivo, perché il contenuto marcava la foto
come decorativa (`alt=""`) mentre è la sede dell'azienda.

**Da fare nei contenuti:** sostituire l'immagine nell'editor in tutte e otto le
lingue. Fatto quello, il filtro smette semplicemente di trovare corrispondenze e si
può rimuovere. Fino ad allora, chi apre la pagina in wp-admin vede ancora la vecchia
foto: il front-end e l'editor non concordano, ed è la ragione per cui questa non è la
soluzione definitiva.

**Nota traduzioni:** il testo dell'`alt` passa da gettext, quindi oggi rende in
italiano in tutte le lingue. Va registrato in WPML String Translation come le altre
stringhe del tema.

---

## 13. Le due pagine categoria: causa reale e correzione definitiva

**Sintomo.** `https://samswiss.com/product-category/imballaggi-e-monouso-categoria/`
e `.../ingredienti-gelaterie-e-pasticcerie-categoria/` rispondevano 301 verso la home.
In locale le stesse URL funzionavano. Il redirect non era la causa: era il
redirect 404→home del tema padre, cioè il *sintomo* di un 404 a monte.

**Tre cause distinte, sovrapposte.** Le prime due sono state corrette prima, la
terza è ciò che restava:

1. `woocommerce_permalinks['product_base']` conteneva `%product-category%`, un tag di
   riscrittura che non esiste (quello vero è `%product_cat%`). WooCommerce non poteva
   costruire le regole. Corretto da `samswiss_guard_product_permalinks()`.
2. La riparazione svuotava le regole **nella stessa richiesta** in cui correggeva
   l'opzione, quando WooCommerce aveva già registrato le proprie rotte dal valore
   rotto: la rigenerazione utile non avveniva mai. È la ragione per cui i primi
   redeploy "non cambiavano niente". Ora la rigenerazione è differita e
   `samswiss_ensure_rewrite_rules()` **verifica l'esito** invece di fidarsi.
3. Anche con l'opzione corretta, sul live le regole non ricomparivano. Invece di
   continuare a inseguire il flush, `samswiss_resolve_category_request()`
   (`parse_request`, priorità 20) risolve la richiesta da sé: riconosce il prefisso
   configurato, trova il termine per slug e imposta le variabili di query. Non
   dipende da nessuna regola di riscrittura.

**Il difetto che rendeva inefficace anche quel fallback.** Impostare `product_cat`
non bastava. Strumentando la richiesta si è misurato che a `parse_request` WordPress
aveva già lasciato i propri tentativi nelle variabili di query — `name` e soprattutto
`category_name = "product-category"`. La query chiedeva quindi *insieme* una categoria
del blog chiamata "product-category" e una categoria prodotto: nessun risultato, 404,
malgrado `product_cat` fosse giusto. La correzione **ricostruisce** le variabili di
query invece di rattopparle, conservando solo quelle che sopravvivono legittimamente a
una richiesta di tassonomia (`lang`, `orderby`, `order`, `post_type`, `preview`).

**Verifica.** Con le cinque regole `product-category/` cancellate a mano dal database
— cioè lo stato esatto del live — l'HTML servito è **identico byte per byte** a quello
del percorso nativo, a parte il timestamp di LiteSpeed: stesso titolo, stessi 12
prodotti, stessa paginazione, stesso ordinamento. Testate anche
`/product-category/monouso/` e `/page/2/`.

**Quarta causa, indipendente dal codice: la cache.** La risposta del live portava
`x-litespeed-tag: HTTP.404`. LiteSpeed aveva memorizzato il 404, e un 404 in cache
sopravvive alla correzione che lo risolve. Perciò `samswiss_purge_page_cache()` invoca
`litespeed_purge_all` — l'azione pubblica del plugin — nella richiesta in cui la
struttura viene corretta e in quella in cui le regole vengono rigenerate. Se il plugin
non c'è, non fa nulla.

**Se dopo il caricamento del tema le due pagine dovessero ancora non aprirsi:**
visitare `?samswiss-diag=links` da amministratore. Il rapporto mostra
`woocommerce_permalinks`, la struttura dei permalink, le regole presenti e lo stato
HTTP reale delle due URL, e dice quale dei quattro strati sta cedendo.

---

## 14. Immagini prodotto rotte e schede giganti (solo da loggati)

**Sintomo.** Sulle pagine categoria le schede prodotto occupavano tutta la larghezza
invece delle tre colonne, e le immagini erano rotte. Da visitatore anonimo la stessa
pagina era perfetta — ed è per questo che il difetto non compariva in nessuna verifica
fatta con richieste anonime.

**Causa reale.** Il plugin **Multisite Enhancements** disegna nella barra di
amministrazione la favicon di *ogni* sito della rete e, per farlo, esegue
`switch_to_blog()` su tutti i blog durante `wp_head`. La barra esiste solo per gli
utenti autenticati: ecco il confine esatto fra "rotto" e "sano".

`samswiss_fix_upload_host()` è agganciata a `wp_get_attachment_url`, quindi girava
anche dentro quelle commutazioni, e memorizzava la base degli upload in una
`static $base` non consapevole del blog. Misurato sulla richiesta reale: alla prima
chiamata il blog corrente era **4** (`wtcatering`), quindi la base restava congelata su
`/uploads/sites/4` per tutto il resto della richiesta, e ogni immagine prodotto veniva
riscritta lì. Quei file non esistono: 404.

Correzione: la cache è ora **per blog** (`$bases[ get_current_blog_id() ]`). Le favicon
degli altri siti nella barra admin continuano a puntare correttamente ai loro blog,
perché durante la commutazione la base giusta è davvero quella.

**Perché le schede diventavano giganti.** Conseguenza diretta, non difetto separato.
La griglia usava `repeat(3, 1fr)`, e `1fr` significa `minmax(auto, 1fr)`: la traccia
non può scendere sotto la larghezza minima del contenuto. Con l'immagine mancante il
browser impagina il testo alternativo — qui nomi come "BOX MENU CON COPERCHIO
INCERNIERATO, 2 SCOMPARTI / BAGASSA / 241 X 163 X 65 MM" — la traccia sfondava il
contenitore e le tre colonne collassavano in una sola scheda a tutta larghezza.
Ora `repeat(3, minmax(0, 1fr))` (e `repeat(2, …)` sul breakpoint intermedio) più
`min-width: 0` sulla scheda: qualunque cosa contenga una cella, la griglia regge.

**Verifica.** Tutti e 73 gli URL immagine delle tre pagine (src e srcset) rispondono
200, nessuno fuori da `sites/17` tranne le favicon degli altri blog, che sono corrette.
Le due pagine categoria rendono a tre colonne identiche al riferimento approvato.

**Da sapere — non è un difetto del tema.** In "Ingredienti gelaterie e pasticcerie"
297 prodotti su 297 sono in stato **privato** tranne uno: il pubblico vede **1 solo
prodotto**. In "Imballaggi e Monouso" 36 su 166 sono privati. Da amministratore si
vedono tutti, con il prefisso "Privato:" nel titolo, che è l'etichetta standard di
WordPress. Se quei prodotti devono essere in vendita, vanno pubblicati: è contenuto,
fuori dal perimetro del tema.

---

## 15. Il carrello live senza grafica: il contenuto della pagina non è il carrello

**Sintomo.** Sul live la pagina Carrello appariva completamente senza stile: tabella
nuda, quantità come campo numerico grezzo, ✕ nero, totali sotto invece che a lato.
In locale la stessa pagina è impaginata correttamente.

**Cosa NON era.** Nessun foglio di stile mancava. I cinque CSS del child sul live sono
**identici byte per byte** a quelli locali e rispondono tutti 200; le classi del `<body>`
sono le stesse; il marker di versione è lo stesso. Non era nemmeno una questione di
specificità.

**Causa reale.** Il contenuto della pagina Carrello (#903) sul live **non contiene
`[woocommerce_cart]`**. Contiene una copia incollata e ripulita delle classi di un
carrello:

* `<table cellspacing="0">` senza nessuna classe, dove WooCommerce genera
  `<table class="shop_table shop_table_responsive cart woocommerce-cart-form__contents">`;
* `<form action="…">` senza `class="woocommerce-cart-form"`;
* `<th>Rimuovi articolo</th>` invece di `<th class="product-remove">` — ed è per questo
  che sullo schermo si leggevano etichette che dovrebbero essere solo per i lettori di
  schermo;
* commenti HTML `<!--open container-->`, `<!--open column-1-->`, `<!--open cart-totals-->`
  dove stavano i `<div>`;
* `_wp_http_referer` con valore `/wp-admin/admin-ajax.php`, cioè il punto da cui quel
  frammento è stato catturato.

La prova aritmetica: l'intestazione mostrava il carrello **vuoto** mentre la pagina
elencava **due articoli**. Quei due articoli sono testo. La grafica poggia sulle classi
reali di WooCommerce, e un frammento senza classi non offre niente da stilare — nessun
CSS aggiuntivo può ripararlo, e non deve provarci: quella pagina non poteva nemmeno
aggiornare le quantità o portare al pagamento.

**Correzione.** `inc/commerce-pages.php`: una pagina carrello rende il carrello, una
pagina checkout rende il checkout. Se il corpo già lo fa — shortcode o blocco — non
viene toccato, ed è il caso del locale. Altrimenti il tema rende l'output autentico al
suo posto. Il contenuto **non viene mai riscritto**: la riparazione avviene al momento
del render, quindi sistemare il contenuto in WordPress fa semplicemente sì che questo
codice non trovi più nulla da fare. Filtro a priorità 20, dopo `wpautop`: lo stesso
`wpautop` che aveva trasformato il frammento incollato in `<p><!--open container--><br />`
non ha modo di rifarlo sul markup vero.

**Verifica.** Sostituendo in locale il contenuto della pagina con quello reale del live,
il tema rende `woocommerce-cart-form`, `shop_table`, `product-remove`, zero commenti
incollati, e la pagina è visivamente identica al riferimento approvato: due colonne,
stepper quantità, ✕ rosso, pannello totali. Con il contenuto sano ripristinato l'output
torna identico a prima della modifica (verificato riga per riga: cambia solo il numero
di versione). Il checkout locale continua a funzionare.

**Operazione manuale consigliata (non obbligatoria).** Rimettere `[woocommerce_cart]`
come unico contenuto della pagina Carrello sul live, e controllare allo stesso modo la
pagina Checkout: è lo stato pulito. Finché non viene fatto, il tema copre la pagina.

### 15b. Il checkout: stesso difetto, con dati personali dentro

Misurato sul live (versione 1.5.1, prima del caricamento di 1.6.0) aprendo il checkout
con un carrello reale. La pagina Checkout (#911) ha la stessa natura della pagina
Carrello: il corpo è un frammento incollato e privato delle classi.

* `<form name="checkout" method="post" …>` senza `class="checkout woocommerce-checkout"`;
* dodici commenti `<!--open container-->`, `<!--open column-2-->`, `<!--open order_review-->`,
  `<!--close wc_order_review-->` al posto dei contenitori;
* `<p id="billing_first_name_field">` invece di
  `<p class="form-row form-row-first" id="billing_first_name_field">`;
* zero occorrenze di `woocommerce-billing-fields`,
  `woocommerce-checkout-review-order-table`, `wc_payment_methods`: i ganci su cui
  poggiano i passi numerati, il pannello ordine e i gateway.

**In più, e va sistemato nei contenuti quanto prima:** nel frammento sono **cablati i
dati di una persona reale** — nome, cognome e nome dell'azienda scritti dentro gli
attributi `value=""` dei campi di fatturazione. Ogni visitatore che apriva il checkout
li vedeva precompilati. Non è un difetto del tema e nessun foglio di stile lo nasconde:
sta nel testo della pagina.

**Copertura.** Nessuna riga di codice in più: `samswiss_ensure_commerce_page_content()`
tratta il checkout esattamente come il carrello, quindi 1.6.0 lo ripara già.

**Verifica.** Sostituendo in locale il contenuto della pagina #911 con quello reale del
live, il tema rende `class="checkout woocommerce-checkout"`,
`woocommerce-billing-fields`, `woocommerce-checkout-review-order-table`,
`wc_payment_methods`, il proprio `samswiss-order-panel`, **zero** commenti incollati e
**zero** occorrenze dei dati personali. Visivamente: passi 01/02/03, pannello nero "IL
TUO ORDINE", gateway con le icone, spunta dei termini — la forma approvata. Con il
contenuto sano ripristinato la pagina torna identica a prima.

**Operazione manuale nei contenuti (questa sì, consigliata subito).** Sostituire il
corpo della pagina Checkout con il solo `[woocommerce_checkout]`, e lo stesso per il
Carrello. Elimina i dati personali dal database e dall'editor, dove il tema non può
arrivare: la riparazione avviene al momento del render e non riscrive mai il contenuto.

---

## 16. Immagini rotte sul live: la sostituzione JPEG dava per scontati file che là non c'erano

**Sintomo.** Sul live, sulla landing macchine (`/sam-sa-packaging-lines/`) tre fotografie
non si vedevano — CASEARIO, CARNE & PESCE, PESATURA ED ETICHETTATURA — e su InfoNews
la scheda TMS MOD. In locale le stesse pagine erano perfette.

**Causa reale, ed è codice di questo tema.** `samswiss_prefer_jpeg_photos()` riscrive
`.png` in `.jpg` per servire i gemelli JPEG più leggeri delle fotografie pesanti. Lo
faceva **alla cieca**, senza verificare che il gemello esistesse. I gemelli erano stati
generati in `wp-content/uploads/`, che **non viaggia con il tema**: sul server non sono
mai arrivati. Misurato sul live: i PNG originali rispondono tutti 200, e i 16 URL `.jpg`
prodotti dalla riscrittura rispondono tutti 404.

```
sites/89/2023/10/carne-pesce-600x369.png                       200
sites/89/2023/10/carne-pesce-600x369.jpg                       404
sites/89/2023/10/12001200p402EDNmainlatticini1-1024x653.png    200
sites/89/2023/10/12001200p402EDNmainlatticini1-1024x653.jpg    404
sites/89/2026/03/WBOX-768x768.png                              200
sites/89/2026/03/WBOX-768x768.jpg                              404
```

**Correzione.** La sostituzione ora è **autolimitante**: `samswiss_jpeg_twin_exists()`
verifica il file su disco — una `stat()` per file distinto per richiesta, memorizzata, e
memorizzata **per blog**, come insegna l'incidente delle favicon nella barra di
amministrazione. Dove il gemello c'è si serve il JPEG, dove non c'è resta il PNG, su
qualunque installazione e in entrambe le direzioni, senza passaggi da ricordare al
momento del deploy.

**Verifica.** Togliendo un gemello dal disco, la pagina passa da
`WBOX-1024x1024.jpg` a `WBOX-1024x1024.png`; rimettendolo, torna al `.jpg`. Su cinque
pagine locali, 161 immagini controllate, zero rotte.

**Facoltativo, per il peso.** Caricando i gemelli in `wp-content/uploads/sites/89/`
(`2023/10/carne-pesce*.jpg`, `2023/10/12001200p402EDNmainlatticini1*.jpg`,
`2026/03/WBOX*.jpg`, presenti in locale sotto `sites/17/`) il tema torna a servirli da
solo: sono ~1,7 MB contro i PNG originali molto più pesanti. Non è necessario perché la
correzione basta a far vedere le immagini.

### Nota: `/macchine-confezionatrici/` non è la landing

Sul live esiste anche una **categoria del blog** con lo stesso titolo, servita da
`category.php` e senza articoli, che risponde "Nessun contenuto disponibile in questa
categoria". La landing vera è `/sam-sa-packaging-lines/`, ed è dove il menu punta
correttamente. Il doppione è un residuo, innocuo ma capace di far perdere tempo a chi
diagnostica.

---

## 17. "Ordine ricevuto": il cliente che aveva appena pagato vedeva un altro checkout

**Sintomo.** Dopo il pagamento, la pagina ORDINE RICEVUTO mostrava di nuovo il modulo di
checkout — precompilato con nome, cognome e azienda di un'altra persona — seguito dal
testo di esempio di WordPress ("Hi there! I'm a bike messenger by day…"). Nessun
ringraziamento, nessuna conferma, nessuna via d'uscita.

**Causa reale, ed è un errore nella correzione precedente.** "Ordine ricevuto" non è una
pagina a sé: è un **endpoint della pagina Checkout**, e chi lo riconosce è
`[woocommerce_checkout]` — `WC_Shortcode_Checkout::output()` rende `thankyou.php` su
`order-received` e `form-pay.php` su `order-pay`. Al punto 15 avevo escluso proprio quei
due endpoint da `samswiss_ensure_commerce_page_content()`, ragionando che "si rendono da
soli": vero **solo su una pagina che contiene lo shortcode**. Questa non lo contiene — vi
è incollato il frammento descritto al punto 15b — quindi nessuno riconosceva l'endpoint e
veniva stampato il frammento, dati personali compresi.

Corretto: l'endpoint viene consegnato allo shortcode, che è ciò che produce la conferma.

**E poi la conferma è stata scritta come si deve.** WooCommerce apre con "Grazie. Il tuo
ordine è stato ricevuto." in corpo testo e una striscia di cifre: corretto e
completamente muto proprio sulla pagina in cui il cliente ha appena speso dei soldi.
Ora: etichetta ORDINE CONFERMATO, "GRAZIE." in display, la frase con numero d'ordine e
indirizzo e-mail, le cifre in banda inversa — lo stesso dispositivo del pannello "IL TUO
ORDINE" — la ricevuta con le righe sottili del carrello, e un'azione rossa **TORNA ALLO
SHOP**. La ricevuta resta: "solo un grazie" significherebbe che chi chiude la scheda non
ha più traccia di cosa ha comprato.

Lo stato `failed` non è toccato nella sostanza: cambia l'etichetta (rossa) e resta il
messaggio di WooCommerce con il link per ripagare. È l'unico avviso che **non** viene
nascosto.

**Due difetti trovati misurando, non guardando.**

1. `… .woocommerce-order h2` è (0,4,2) e il selettore del titolo (0,4,1): la regola dei
   titoli di sezione vinceva e "GRAZIE." usciva in corpo caption. Risolto con
   `:not(.samswiss-thankyou-title)`.
2. La banda delle cifre risultava allineata a destra dentro un contenitore a piena
   larghezza. Strumentando la pagina: **quattro** tracce da 141px per **tre** cifre, con
   la prima cella occupata dallo `::before` che WooCommerce stampa per il vecchio layout
   a float e che su un contenitore grid diventa un **elemento della griglia**. È
   esattamente la trappola già documentata per `ul.products`. Neutralizzato con
   `content: none`. Le righe della banda vengono ora dal `gap`, non da bordi per cella,
   così reggono anche quando le cifre vanno a capo (WooCommerce ne stampa da tre a cinque
   a seconda dell'ordine).

**Verifica.** Con un ordine di prova creato in locale e il contenuto rotto del live sulla
pagina checkout: nessun modulo di checkout, nessun dato altrui, nessun testo di esempio;
titolo, banda e azione presenti; identico risultato con il contenuto sano. Ordine di
prova eliminato, contenuti ripristinati, regressione su carrello, checkout, shop,
categoria, landing macchine e home: nessuna.

---

## 18. Scorrimento orizzontale a tutta larghezza tablet

**Come è emerso.** Cercando dei "testi tagliati" segnalati dal cliente. La pagina
fotografata era lo stato precedente al deploy — il live serve ora il checkout vero — ma
la sensazione era fondata: c'era davvero qualcosa che veniva tagliato, altrove.

**Misura.** Con una viewport da 753px il documento è largo **781px**: 28px di
scorrimento laterale, su **ogni** pagina del sito. La barra in alto è una riga flex che
non va mai a capo, e le otto bandiere del selettore di lingua escono dal contenitore
(`ul.samswiss-lang-list` termina a 781px). Una pagina che scorre di lato si legge come
"tagliata", perché il bordo destro di ogni blocco a larghezza fissa lo è davvero.

**Correzione.** `flex-wrap` sulla riga della barra, sui due gruppi e sull'elenco delle
bandiere, più `min-width: 0` sugli elementi flex — senza il quale un elemento flex si
rifiuta di scendere sotto la propria larghezza minima. Sul desktop non cambia nulla: la
riga ci sta già su una sola linea.

**Verifica.** Checkout, carrello e shop a 1440, 1024 e 768px: nessuno scorrimento
orizzontale. A 768px la barra rende su una riga con tutte e otto le bandiere.

### 18b. La banda della conferma tagliava l'indirizzo e-mail

Segnalato con uno scatto: nella conferma d'ordine l'e-mail usciva troncata a metà parola
e il totale toccava il bordo. Due difetti nella banda scritta al punto 17, entrambi
visibili solo con **cinque** cifre — cioè quando l'ordine ha anche e-mail e metodo di
pagamento.

1. **Il valore usciva dalla cella.** Un indirizzo e-mail non offre al browser nessun
   punto di rottura, quindi tracimava e l'inchiostro della cella accanto ci passava
   sopra: da fuori si legge come un taglio netto. I valori qui sono dati, non prosa, e
   ora possono andare a capo dove capita (`overflow-wrap: anywhere`), con `min-width: 0`
   sulle celle — senza il quale un elemento flex non scende mai sotto il proprio
   contenuto.
2. **L'ultima riga restava mezza vuota.** Con la griglia le cifre avanzate mantenevano
   la larghezza della traccia e accanto restavano i buchi. Passata a flex con base
   condivisa: gli elementi dell'ultima riga si allargano a riempirla, quindi la banda
   resta sempre un blocco pieno, con tre, quattro o cinque cifre.

**Verifica.** Ordine di prova con cinque cifre e un indirizzo iniettato di 47 caratteri,
a 1440 e 768px: **zero** celle troncate, nessuno sbordamento del documento, celle da
189/283px che vanno a capo dentro il proprio riquadro. Il modulo di checkout vero,
misurato elemento per elemento, non ha testi troncati: gli unici elementi ritagliati
sono `.skip-link` e `.screen-reader-text`, che devono esserlo.

**Nota sulla scala tipografica (1.7.3).** Il controllo di sistema ha segnalato due
valori fuori scala nel blocco appena scritto, ed erano fondati. "GRAZIE." usava una
scala Display propria (fino a 4.4rem): ma il campo rosso sopra porta già il Display
della pagina, e due scale display sulla stessa pagina si contendono la voce. Riportato
al gradino **Headline** documentato (`clamp(1.5rem, 2.8vw, 2.6rem)`). Il valore delle
cifre in banda è passato al gradino **Title** (`clamp(0.92rem, 1.15vw, 1.15rem)`), che è
anche la misura giusta per celle da 190px. Rimossa inoltre una dichiarazione morta:
`font-size` sulla cella, sovrascritto due regole più sotto dal formato etichetta.

---

## 19. Il prodotto con slug numerico rimandava alla home

**Sintomo riferito.** Dal telefono, entrando in "Ingredienti", compariva un solo
articolo — "CATALOGO INGREDIENTI" — e cliccandolo si finiva sull'intro. Dal desktop non
succedeva, nemmeno in modalità responsive di Chrome.

**Il telefono non c'entra: c'entra l'accesso.** Sul telefono si naviga da anonimi, sul
desktop da amministratori. Nella categoria Ingredienti c'è **un solo prodotto
pubblicato**; gli altri 296 sono in stato privato e li vede solo chi è autenticato. La
modalità responsive di Chrome cambia la finestra, non la sessione: per questo non ha mai
riprodotto nulla. La pagina "con un articolo" è quindi il catalogo pubblico reale, non un
difetto — vedi la nota al punto 14.

**Il difetto vero, e vale su ogni installazione.** Lo slug di quel prodotto è
**puramente numerico**: `25682`. La regola di riscrittura dei prodotti termina con un
gruppo numerico opzionale, che serve alla paginazione di `<!--nextpage-->`:

    prodotto/(.+?)/([^/]+)(?:/([0-9]+))?/?$

Letta sulla tabella delle regole, per `/prodotto/<cat>/dolciario-babbi/25682/` produce:

    product_cat = ingredienti-gelaterie-e-pasticcerie-categoria
    product     = dolciario-babbi      ← è una categoria, non un prodotto
    page        = 25682

Nessun prodotto con quel nome, quindi 404, quindi il redirect alla home del tema padre.
Il permalink che WordPress stesso stampa in ogni elenco non è rileggibile. Accadeva
identico in locale. WordPress evita da sé gli slug solo-numerici proprio per questo
(`wp_unique_post_slug()` aggiunge un suffisso); questi due sono arrivati con la
migrazione.

**Correzione.** `samswiss_resolve_numeric_product_slug()` (`parse_request`, priorità 20):
quando il motore riporta un prodotto che non esiste e un numero di pagina che invece
esiste come slug di prodotto, crede al numero. Un prodotto con slug regolare non arriva
mai alla ricerca.

Servivano **due** aggiustamenti, non uno. Sistemato solo `product`, la pagina rimbalzava
ancora: `wc_product_canonical_redirect()` di WooCommerce confronta il percorso di
categoria richiesto con quello atteso del prodotto, e la regola mal interpretata aveva
troncato `product_cat` (aveva perso `dolciario-babbi`, mangiato come nome prodotto).
Trovandoli diversi reindirizzava al permalink — cioè all'indirizzo già richiesto:
**301 su sé stesso, in ciclo**, misurato strumentando `wp_redirect`. Ora il valore
atteso viene chiesto a WooCommerce stessa, così i due restano d'accordo qualunque filtro
il sito abbia sui link prodotto.

**Verifica.** I due soli prodotti con slug numerico dell'installazione:

| | prima | dopo |
|---|---|---|
| #25682 `25682` — CATALOGO INGREDIENTI (pubblicato) | 301 → home | **200**, scheda completa |
| #20756 `1162002` — BASE GRANITA AMARENA (privato) | 301 → home | **200** da amministratore |

Regressione su 13 indirizzi (prodotti con slug regolare, `/prodotto/<slug>/` breve,
shop, `shop/page/2/`, entrambe le categorie, `page/2/` di categoria, carrello, checkout,
Chi Siamo, landing macchine, home): nessuna.

**Operazione manuale consigliata.** Dare a quei due prodotti uno slug che non sia un
numero (un campo per prodotto, nell'editor). Fatto quello, questo codice smette di
trovare qualcosa da fare. E resta aperta la decisione di contenuto già segnalata: se i
296 prodotti privati di Ingredienti devono essere in vendita, vanno pubblicati.

---

## 20. Riordino della griglia settori

**Richiesta.** Ortofrutta e Pesatura ed etichettatura in apertura, Pane pasticceria e
gelateria in chiusura.

**Perché non era solo uno spostamento.** Il modificatore di taglia è uno **span** su una
griglia a dodici colonne — `md` 4, `lg` 3, `wide` 8, l'offerta `sm` 4 — quindi ordine e
taglie sono una sola decisione: riordinare senza ricomporre lascia righe spaiate. La
nuova composizione, tre righe che fanno dodici:

    ortofrutta 4  + pesatura 8                                = 12
    gastronomia 3 + carne 3 + quarta gamma 3 + caseario 3     = 12
    pane 8        + offerta second-hand 4                     = 12

Pane chiude con lo slot grande: con 29 macchine resta il settore più fornito, quindi la
gerarchia visiva continua a dire il vero.

**Due difetti latenti trovati riordinando, entrambi corretti.**

1. **Le altezze foto erano legate allo span** — 250px per `xl` e `lg`, 210px per `wide`,
   168px per il resto — e le righe si allineavano solo perché *per caso* ogni riga
   conteneva una sola classe di taglia. Bastato riordinare e la prima riga aveva due
   didascalie su linee di base diverse. Ora c'è **una sola altezza** per ogni fotografia
   della griglia: l'allineamento è una proprietà della griglia, non una fortuna. Lo span
   decide il taglio, non l'altezza. `.swiss-frame` vive solo su questa landing, quindi la
   regola non tocca nient'altro.
2. **La messa a fuoco della fotografia stava sullo span.** `object-position: center 58%`
   era scritto su `.swiss-frame--wide` ma descrive *una* fotografia — la pesatrice, uno
   scatto quadrato su fondo neutro. Qualunque altro settore promosso a `wide` ne
   ereditava il taglio. Spostata su `.swiss-frame--sector-pesatura-ed-etichettatura`, con
   la classe di settore ora emessa nel markup.

**Anche i breakpoint erano incastrati sull'ordine precedente.** A 1024px `wide` valeva
dodici colonne e le altre sei: una scheda a metà davanti a una a piena larghezza lasciava
un buco. Ora a 1024px sono tutte metà, a 600px tutte piena larghezza — coppie e pile non
possono lasciare buchi, qualunque sia l'ordine.

**Verifica.** A 1440, 1000 e 700px ogni riga misura la larghezza piena della griglia
(1424/1425, 984/985, 684/685), nessun buco e nessuno sbordamento del documento. Le
didascalie partono dalla stessa linea in ogni riga.

---

## 21. Colonne dell'hero a metà e metà, e il video che tornava a bande nere

**Richiesta.** Ortofrutta e Pesatura, essendo entrambe in apertura di griglia, anche
uguali fra loro (non 4+8); e le due colonne dell'hero (testo rosso / video) a metà e
metà, con il video sempre a schermo pieno anche in ridimensionamento — non più a bande
nere sopra e sotto.

**Griglia settori.** Ortofrutta e Pesatura sono passate da 4+8 a 6+6: stessa riga da
dodici, peso visivo pari fra le due.

**Colonne dell'hero.** `grid-template-columns: 1fr 1fr` misurava colonne diseguali —
863px contro 721px — per la stessa ragione già vista altrove in questo documento: `1fr`
è `minmax(auto, 1fr)`, e la colonna di testo contiene il titolo display, la cui larghezza
minima di contenuto supera la metà della riga. Corretto a
`minmax(0, 1fr) minmax(0, 1fr)`. Verificato uguale a 2000, 1600 e 1200px.

**Il video in "contain", non in "cover".** Il film restava alto quanto il **rapporto**
16:9 imponeva, non quanto la colonna era alta: quando la riga (decisa dal testo accanto)
è più alta di quella misura, l'eccedenza resta nera sopra e sotto. Un `<iframe>` non ha
`object-fit`, quindi il ritaglio va costruito a mano.

Tre tentativi non sono bastati, e il terzo è quello su cui mi sono sbagliato:

1. `min-width/min-height: 100%` — misurato: il film si limitava a **riempire** il
   riquadro abbandonando il rapporto, cioè si deformava, non copriva.
2. Unità di query-container (`cqw`/`cqh`) su un container `size` — le unità risolvevano a
   **zero**, perché un container `size` pretende un'altezza definita e quella colonna
   prende l'altezza dal proprio contenuto.
3. Altezza che guida la larghezza (`height: 100%`, `width: auto`, `aspect-ratio: 16/9`,
   `max-width: none`) — la forma giusta, che però **continuava a non funzionare**, e
   l'avevo dichiarata risolta guardando due valori booleani (`copre in altezza`, `copre in
   larghezza`) invece del rapporto. Erano entrambi veri per il motivo sbagliato: il film
   misurava esattamente il riquadro, 992×600, rapporto 1.653 invece di 1.778. Cioè era
   ancora deformato. **Un test che non guarda la grandezza che descrive il difetto non è
   un test.**

**Causa reale: una cascata persa, non un calcolo sbagliato.** `.swiss-hero__media iframe`
e `.swiss-page iframe { max-width: 100% }` hanno **la stessa specificità**, (0,1,1)
entrambe, e a pari specificità vince quella scritta più in basso nel file — la seconda. Il
`max-width: none` non ha mai avuto effetto: la larghezza calcolata per la copertura veniva
ricacciata alla larghezza del riquadro dalla regola generale anti-sbordamento, tre volte
di seguito, sotto tre implementazioni diverse. Il selettore porta ora `.swiss-page`
davanti — **per specificità, non per ambito**: (0,2,1) batte (0,1,1) e il risultato non
dipende più dall'ordine delle righe.

**Verifica (questa volta sulla grandezza giusta).** A 2000, 1600, 1400, 1200 e 1050px il
film misura sempre 16:9 esatto, copre il riquadro in entrambe le direzioni, non lascia
bande, e l'eccedenza (da 75 a 336px) viene ritagliata dal riquadro senza far sbordare il
documento. Sotto i 1024px il video resta nascosto, per scelta già presente nel tema.

### 21b. Il titolo dell'hero spezzato a metà parola — regressione del 50/50

Trovata nello screenshot di verifica, non segnalata: il titolo rendeva **"CONFEZIONATRI /
CI"**. È una conseguenza diretta del 50/50 e l'ho introdotta io. Il titolo era dimensionato
in `5.2vw`, cioè sul **viewport**, mentre la colonna è ora metà viewport: chiedeva un corpo
quasi doppio dello spazio in cui comporlo. Con l'hero a `5fr 7fr` le due misure erano
abbastanza vicine da scambiarsi impunemente; a metà e metà non più.

**Correzione.** Il corpo si misura ora dalla **colonna**: `container-type: inline-size` su
`.swiss-hero__thesis` e `clamp(1.95rem, 8.6cqw, 5.2rem)` sul titolo. `inline-size` e mai
`size`: un container inline richiede solo una larghezza definita, che una colonna di
griglia ha sempre — la trappola del tentativo 2 qui non si presenta. Il tetto è
**misurato**: la parola più lunga smette di entrare oltre 9.07–9.66cqw fra 1035 e 2000px,
quindi 8.6cqw tiene circa il 6% di margine. La riga `4.3vw` che precede è lo stesso valore
per i browser senza query di container (8.6% di una colonna da mezzo viewport è 4.3vw).

Aggiunto `hyphens: auto` come rete per le traduzioni: i composti tedeschi
("VERPACKUNGSMASCHINEN") eccedono qualunque corpo che si legga ancora come display, e una
rottura col trattino in un punto sillabico legale è una scelta tipografica, mentre il
taglio secco prodotto da `overflow-wrap: break-word` è solo un danno.

**Verifica.** A 2000, 1600, 1400, 1200, 1050, 900, 600 e 380px — comprese le larghezze in
cui l'hero passa a colonna singola — la parola più lunga entra sempre, con margine fra il
6% e il 24%.

### Aperto, misurato ma non corretto: scorrimento orizzontale sotto i ~1200px

Verificando il video ho misurato che il documento sborda di **127px a 1185px** e **243px a
1035px**, su questa pagina e per una causa che non è il video: è
`aside.samswiss-mobile-drawer`, il pannello del menu mobile, 300px parcheggiati **fuori
dallo schermo a destra** senza che nessun antenato li ritagli. Il video ora eccede di più
(fino a 336px) ma è contenuto da `overflow: hidden` e non contribuisce.

Non corretto in questo intervento: il rimedio tocca il modo in cui un componente di
navigazione funzionante viene nascosto (ritaglio dell'antenato, oppure `visibility`/
`display` a pannello chiuso invece del solo spostamento), e va deciso e verificato
sull'apertura/chiusura del menu, non di sfuggita. Vale la pena farlo: uno scorrimento
laterale su ogni pagina si legge esattamente come i "testi tagliati" già segnalati al
punto 18.

---

## 22. Ultima riga della griglia settori a metà e metà

**Richiesta.** Pane, Pasticceria & Gelateria (chiusura della griglia, span 8) e il
riquadro Second Hand (span 4) alla pari, non più 2:1.

**Correzione.** Nessuno dei due modificatori di taglia è riusato altrove su questa
griglia — `wide` serve solo a Pane, Pasticceria & Gelateria e `sm` solo all'offerta
Second Hand — quindi impostarli entrambi a `grid-column: span 6` è la stessa decisione
che scriverla una volta sola per quella coppia: peso pari per la riga che chiude
l'array, non più una gerarchia di taglia. L'altezza della fotografia non dipende dallo
span da quando è stata unificata (punto 20), quindi non serviva toccarla.

**Verifica.** A 1425, 985 e 685px le due schede misurano larghezze identiche, stessa
riga, nessuno sbordamento del documento. Sotto i 600px si impilano a piena larghezza,
ciascuna identica alla sorella, come già previsto dal breakpoint del punto 20.

**Nota separata, trovata mentre si indagava il video (punto 21):** il file sorgente nel
repo si era disallineato dalla copia effettivamente pubblicata in kDrive — la seconda,
verificata più recente (1.8.5 contro 1.8.0 nel repo), è quella su cui il cliente aveva
già verificato i punti 20 e 21. Riallineato copiando i quattro file divergenti dalla
copia pubblicata nel repo prima di procedere con questo punto, così il repo torna a
essere l'origine di verità che poi si sincronizza in avanti.

---

## 23. Indirizzo e-mail del sito: `info@samswiss.com`

**Richiesta.** L'indirizzo da usare sul sito è `info@samswiss.com`, da sostituire ovunque.

**Fatto nel tema (viaggia col tema, nessuna operazione in produzione).** Un solo punto:
il ripiego in `samswiss_get_contact()` (`inc/helpers.php`) passa da `info@sam-sa.ch` a
`info@samswiss.com`. Da lì dipendono header, footer, blocco contatti della pagina
Contatti, **destinatario del form contatti** e **destinatario della notifica newsletter**:
cambiarlo lì li copre tutti insieme, e un indirizzo salvato nel ticinoCMS continua a
vincere sul ripiego, come prima.

**Fatto nel contenuto — sostituzione 1:1, non un accorpamento.** `info@localhost` →
`info@samswiss.com` su **16 pagine**: le otto Contatti e le otto Condizioni generali, in
tutte e otto le lingue. Due occorrenze per pagina, zero rimaste. Trattato anche il
`%20info@localhost` di tre pagine, dove uno spazio codificato nell'URL era finito dentro
l'indirizzo del `mailto:`. Il contenuto originale di ogni pagina è salvato nel meta
`_samswiss_email_backup`, quindi la modifica è reversibile pagina per pagina.

**Fatto nelle impostazioni locali (NON viaggiano: da rifare in produzione).**

| Opzione | Prima | Dopo |
|---|---|---|
| `woocommerce_email_from_address` | `gio@ticinoweb.net` | `info@samswiss.com` |
| `woocommerce_pos_store_email` | `gio@ticinoweb.net` | `info@samswiss.com` |
| `woocommerce_stock_email_recipient` | `info@localhost` | `info@samswiss.com` |

Valori precedenti nell'opzione `samswiss_email_backup_20260811`.

**Deliberatamente NON toccato, e va deciso.**

1. **`admin_email` e `new_admin_email` restano `gio@ticinoweb.net`.** Non è l'indirizzo
   pubblico del sito: è dove WordPress manda gli avvisi di amministrazione e i reset
   password, ed è l'indirizzo dell'agenzia. Cambiarlo è una scelta di gestione, non di
   contenuto. Da confermare separatamente.
2. **Gli indirizzi dei reparti restano rotti su `@localhost`:** `vassalli@`, `sales@`,
   `amministrazione@`, `verkauf@`, `logistica@`, più le varianti `logistics@`,
   `logistika@` e il refuso `vasalli@`. Sono **caselle diverse**, non copie della stessa:
   sostituirle tutte con `info@samswiss.com` farebbe confluire vendite, amministrazione e
   logistica in un'unica casella, perdendo l'informazione su chi riceve cosa. Servono i
   loro indirizzi reali, uno per uno; fino ad allora la pagina Contatti mostra ancora
   quei `@localhost` (tre occorrenze ciascuno, in tutte le lingue).
3. **Circa sessanta template `elementor_library`** contengono anch'essi `info@localhost`.
   Non toccati: sono i template dell'header/footer Elementor, destinati a sparire al
   cutover, e non rendono nulla ora che l'header è quello del tema.
4. **Contact Form 7 #9 "Contact form 1"** ha `wordpress@localhost` e `gio@ticinoweb.net`.
   Non toccato: è il modulo di esempio di CF7, **non è usato da nessuna pagina** (zero
   shortcode `contact-form-7` in tutto il sito) — il form contatti del sito è quello del
   tema.

**Verifica.** Pagine Contatti e Condizioni generali, in italiano e in tedesco, più la
landing macchine: `info@samswiss.com` renderizzato, `info@localhost` sparito ovunque. Il
destinatario del form, letto dal helper a runtime, risponde `info@samswiss.com`.

---

## 24. INTRO: la vetrina mostra le macchine, a rotazione

**Richiesta.** Al posto della fotografia fissa della sede, le foto delle macchine, mostrate
a rotazione con una dissolvenza fra l'una e l'altra.

**Da dove vengono le foto.** Non da una raccolta a parte: `samswiss_gate_machine_slides()`
legge le immagini in evidenza delle schede macchina, con la stessa interrogazione usata dai
conteggi — l'albero `packaging-lines` con `include_children` — così "macchina" significa
qui esattamente quello che significa nel resto del sito. Qualificano solo le schede che
un'immagine ce l'hanno davvero (`_thumbnail_id EXISTS`, filtrato in SQL). Sei fotogrammi.
Se nessuna macchina avesse una foto, il gateway torna da solo alla veduta aerea di prima:
la pagina d'ingresso non può restare vuota.

**Ordine per data, non casuale, ed è una scelta.** LiteSpeed mette in cache l'HTML di questa
pagina: un ordine casuale verrebbe estratto una volta sola e poi congelato nella copia in
cache — l'apparenza della varietà senza la varietà. Un ordine stabile è almeno onesto.

**Perché le foto si vedono intere e non a tutta cella.** Sono scatti da studio in cui il
soggetto riempie l'inquadratura, con proporzioni da 0.71 (verticale) a 1.82 (orizzontale),
mentre la cella è circa 0.86. Ritagliare in `cover` uno scatto 1.82 qui butterebbe via il
53% della larghezza, dritto attraverso la macchina. Una macchina tagliata a metà non è la
fotografia di una macchina: cede la cornice, non il soggetto. Quindi `contain` sul bianco
carta contro cui gli scatti sono stati illuminati.

**La dissolvenza.** Solo `opacity`, che è composita e non ridisegna il layout. Il ciclo
(fotogrammi × 5s) è passato dal template come variabile CSS e ogni fotogramma porta il
proprio ritardo: cambiando il numero di foto la temporizzazione resta corretta senza un
secondo valore da tenere allineato a mano. Con `prefers-reduced-motion` la rotazione si
ferma sulla prima macchina — la pagina continua a dire cosa fa SAM, senza un'immagine che
si muove all'infinito.

**Corretto anche l'impilamento su telefono.** Da stese, la cella diventa una fascia larga e
bassa e una foto mostrata intera è limitata dall'**altezza**: misurata a 768px, rendeva
234px dentro una fascia di 768 — un oggetto piccolo alla deriva nel bianco. La fascia ha
guadagnato altezza e la cornice ha rinunciato quasi tutto il margine: da 234 a 280px.

**Testo alternativo.** I fotogrammi sono `aria-hidden` dentro un'unica cella `role="img"`
che porta la descrizione, quindi un lettore di schermo annuncia una figura e non sei. Il
modulo SEO del tema padre riempie ogni `alt` vuoto col titolo dell'allegato: giusto quasi
ovunque, sbagliato qui, dove quei titoli sono nomi di file ("TMSML", "image", "SPM+QI").
`samswiss_keep_gate_slides_decorative()` ripristina l'`alt` vuoto **solo** per questi
fotogrammi, a priorità 20, lasciando in vigore la regola del padre per ogni altra immagine.

**Verifica.** Opacità campionata lungo l'intero ciclo: a 5.5s i due fotogrammi misurano
0.29 e 0.72 (somma 1.01) — si incrociano davvero, non scattano; la somma resta 1.00 in ogni
istante, quindi mai due immagini piene né un vuoto. Anche la chiusura del giro, che è dove
queste rotazioni di solito si rompono, è pulita: a 30.4s il sesto è a 0.44 e il primo a
0.58. Sei URL immagine, tutti 200. Nessuno sbordamento a 1440, 1024, 768 e 500px.

**Da decidere sui contenuti, non toccato.**

1. **Le immagini in evidenza non corrispondono alle schede.** La macchina intitolata "TMS"
   porta `TMSML.png`, "TMS MOD" porta `WBOX.png`, "TMS ML" porta `TMSMOD.png`: la serie
   sembra sfasata di uno. È la ragione per cui la rotazione non etichetta i fotogrammi col
   nome della macchina — sarebbe una didascalia falsa. Da riconciliare nell'editor.
2. **Fra le sei c'è una schermata software** ("SW CUSTOM LABEL"), che è l'immagine in
   evidenza di quella scheda ma non è la fotografia di una macchina. Se la vetrina deve
   mostrare solo macchine, serve una selezione curata invece delle sei più recenti.

---

## 25. Errore fatale di WPML nel backend

**Sintomo.** Entrando in wp-admin: *"Uncaught Error: The script tried to call a method on an
incomplete object … class definition WPML\Notices\SiteKey\Notice"*, con schermata di errore
critico.

**Non è il tema.** L'intera traccia sta dentro `sitepress-multilingual-cms`.

**Causa reale.** WPML conserva gli avvisi dell'amministrazione come **oggetti serializzati**
nell'opzione `wpml_notices`. Dentro quei 39 KB c'erano 38 oggetti, e uno solo di classe
`WPML\Notices\SiteKey\Notice`. Quella classe **non esiste** in WPML 4.6.11, la versione
installata qui: l'oggetto è stato serializzato da una versione diversa ed è arrivato con la
migrazione. Alla lettura PHP costruisce un `__PHP_Incomplete_Class`, e `is_callable()` su
quello è l'errore fatale.

Il dettaglio che chiarisce tutto: letta da WP-CLI l'opzione sembrava sana, perché il guasto
non dipende dal dato ma da *quando* viene deserializzato.

**Correzione.** Rimossa l'opzione `wpml_notices`. Gli avvisi sono messaggi effimeri e WPML
li ricostruisce da sé; **non può ricreare quello rotto**, perché questa versione non ha
quella classe. È quindi una correzione definitiva per questa installazione, non un cerotto.
Contenuto precedente salvato sia nell'opzione `samswiss_wpml_notices_backup_20260811` sia in
`docs/`-fuori-repo (`wpml_notices_backup.txt`, 39309 byte). Il backup è una **stringa**, mai
deserializzata in oggetto, quindi non può riprodurre l'errore.

**Da sapere per la produzione.** Se l'errore compare anche sul server live, è lo stesso dato
e si risolve allo stesso modo: cancellare l'opzione `wpml_notices` di quel sito. La causa a
monte è il disallineamento fra la versione di WPML che ha scritto il dato e quella
installata — allinearle evita che si ripresenti.

---

## 26. Contatti — Marketing e Vendite: nuova referente

**Richiesta.** Togliere Sarah e mettere Rafaela Mehmeti, `verkauf@samswiss.com`,
076 594 25 82.

**Fatto su tutte e otto le lingue** (#569, #10086, #10093, #10110, #10115, #10127, #10144,
#10159). Tre modifiche per pagina:

1. Nome sostituito. Sulla pagina russa il nome era traslitterato — "Сара Мана" — e non
   sarebbe stato trovato cercando "Sarah": è la ragione per cui la modifica è partita da un
   censimento invece che da una sostituzione alla cieca.
2. `verkauf@localhost` → `verkauf@samswiss.com`, sia nel `mailto:` sia nel testo visibile.
3. Numero di telefono aggiunto in fondo alla voce.

**Come è stato agganciato l'inserimento.** La pagina contiene cinque blocchi di struttura
quasi identica (General manager, Amministrazione, Marketing e Vendite, Vendita Svizzera,
Logistica e Acquisti): un inserimento posizionale sarebbe finito nel blocco sbagliato al
primo cambio di contenuto. Il punto di innesto è quindi la voce e-mail stessa, che è unica
in pagina, e l'inserimento è limitato a una sola occorrenza.

Il numero è reso come `<a href="tel:+41765942582">076 594 25 82</a>`: si legge come l'ha
scritto il cliente e si compone da telefono. È lo stesso criterio che il tema già usa per il
centralino — cifra internazionale nel collegamento, forma locale a schermo.

Contenuto precedente salvato in `_samswiss_contact_backup_20260811` su ogni pagina, distinto
dal backup del punto 23, quindi entrambe le modifiche restano reversibili separatamente.

**Verifica.** Reso della pagina in italiano, tedesco e russo: "Rafaela Mehmeti",
`verkauf@samswiss.com` e 076 594 25 82 presenti nel blocco Marketing e Vendite; zero
occorrenze di "Sarah", "Сара" e `verkauf@localhost`.

**Gli altri reparti restano su `@localhost` — deciso dal cliente.** Confermato
`verkauf@samswiss.com`, era ragionevole supporre che `vassalli@`, `amministrazione@`,
`sales@` e `logistica@` seguissero lo stesso schema. Chiesto se applicarlo, **il cliente ha
risposto di non toccarli** (11.08.2026). Non è quindi una svista né un lavoro rimasto a
metà: quei quattro indirizzi restano deliberatamente `@localhost` finché non arriva
l'indirizzo vero di ciascuno. Fino ad allora la pagina Contatti mostra quattro `mailto:`
che non recapitano — vedi anche il punto 3.

---

## 27. Chi Siamo — nuovo testo e foto a misura della colonna

**Testo.** Sostituito il corpo della pagina italiana (#229) con quello fornito dal cliente:
i 35 anni, l'approccio, la gamma, il post-vendita, l'obiettivo, le fasi di progetto e le due
righe di chiusura ("Dalla singola macchina alla linea completa. E oltre." / "Dalla pesatura
al pallet, una soluzione completa."), rese come righe in evidenza. Non sono state promosse a
titolo: sono affermazioni, non intestazioni di sezione, e marcarle come titoli inventerebbe
una gerarchia che il testo non ha.

**Il blocco immagine è stato riusato alla lettera, non ricostruito.**
`samswiss_lighten_hero_in_content()` riconosce quel preciso nome di file per sostituire a
runtime la veduta aerea aggiornata (punto 12): riscrivere il blocco a mano avrebbe rotto la
corrispondenza e rimesso in pagina, in silenzio, la foto con l'insegna vecchia. Lo script si
interrompeva senza scrivere nulla se il blocco non fosse stato trovato.

**Corretto anche il salto di livello del punto 4.** Il titolo "S.A.M. SA Sistemi Automatici
Macchine" era un `h3` sotto l'`h1` della pagina, con l'`h2` mai usato. Riscrivendo comunque
quel contenuto, è diventato `h2`: era già registrato come da fare, e farlo ora evita un
secondo passaggio sullo stesso blocco.

**Foto larga quanto il testo.** La regola delle immagini nel contenuto dava `width: 100%`
senza limite, mentre la prosa è limitata a `72ch`: misurato a 1440px, la foto era 1333px
contro 713px di testo — si leggeva come una fascia che interrompe la lettura, non come parte
di essa. Ora il blocco immagine porta la stessa misura.

Il `font-size` della prosa è ripetuto sulla figura **di proposito**: `ch` si misura sul
carattere dell'elemento, quindi senza quella riga `72ch` qui e `72ch` là darebbero due
larghezze diverse e i bordi non combacerebbero. `margin-inline: 0` tiene il bordo sinistro su
quello del testo invece di centrare il blocco più stretto.

**Verifica.** A 1440, 1024, 768 e 485px la differenza fra larghezza foto e larghezza testo è
**0px**, con i bordi sinistri allineati. Nessuna regressione su landing macchine (7 riquadri
settore), condizioni generali, contatti e shop.

**Le sette traduzioni sono state fatte subito dopo — vedi punto 28.**

**Correzione a quanto scritto qui sopra in prima battuta.** Avevo annotato che la foto a
misura della colonna, essendo una regola di stile, valeva già su tutte e otto le lingue. Era
falso: la regola aggancia `figure.wp-block-image`, e le traduzioni non avevano quel
contenitore — portavano un `<img>` nudo ereditato dalla migrazione. Su quelle pagine la foto
è rimasta a piena larghezza finché non sono state ricostruite al punto 28.

---

## 28. Chi Siamo — le sette traduzioni

**Fatto.** Tradotto il nuovo testo in tedesco, inglese, francese, ungherese, rumeno, russo e
slovacco, e riscritte le sette pagine: #10161 (de), #10168 (en), #10089 (fr), #10106 (hu),
#10120 (ro), #10135 (ru), #10148 (sk). Traduzione redazionale, non automatica, mantenendo il
registro commerciale dell'originale e i due slogan come frasi brevi invece che come calchi
letterali.

**I legami WPML non sono stati toccati.** Le pagine tradotte esistevano già e sono state
aggiornate nel contenuto: il `trid` resta 229 e le otto lingue restano collegate. Verificato
dopo la modifica interrogando `wpml_get_element_translations`.

**Le traduzioni non avevano la stessa struttura dell'italiana, ed è la scoperta che conta.**
Non erano blocchi Gutenberg ma HTML classico ereditato dalla migrazione, con un `<img>` nudo
al posto di `figure.wp-block-image` e un `<h2>` iniziale ("Über uns", "About Us", …) che
ripeteva il titolo già stampato dal template come `h1`.

Due conseguenze:

1. **La correzione della larghezza foto del punto 27 non le riguardava.** La regola aggancia
   `figure.wp-block-image`; senza quel contenitore, su sette pagine su otto la foto è rimasta
   a piena larghezza. Ricostruendo il corpo con la stessa struttura dell'italiana la regola
   ora vale ovunque — misurato a 1440px su de, ru e sk: differenza foto/testo **0px**.
2. **Il titolo doppio è stato eliminato.** Resta `h1` (titolo pagina) → `h2` (nome azienda),
   la stessa gerarchia dell'italiana, senza il livello ripetuto.

Il nome dell'azienda nell'intestazione è stato conservato come lo portava ciascuna pagina:
l'inglese aveva "S.A.M. SA Automatic Systems Machines", le altre la forma italiana. Non è
stato uniformato — è una scelta redazionale già presa, non un refuso.

Il blocco immagine è quello italiano riusato alla lettera, quindi la sostituzione a runtime
della veduta aerea aggiornata (punto 12) funziona anche qui: verificato, tutte e sette
rendono `sede-sam-aerea.jpg`.

Contenuto precedente di ogni pagina in `_samswiss_chisiamo_backup_20260811`.

**Verifica.** Tutte e sette rese in pagina con il testo nuovo nella propria lingua, la foto
al posto giusto e la gerarchia `h1` → `h2`; nove paragrafi ciascuna, come l'italiana.

---

## 29. Richieste dalla mail del cliente (agosto 2026)

### Fatto in questo giro

**Homepage — la frase.** Aggiunta sotto il marchio: "Soluzioni complete per
confezionamento, pesatura, imballaggio e pallettizzazione". Impostata come frase da
leggere (tondo, corpo di lettura, misura 34ch) e non come seconda etichetta maiuscola: il
kicker sopra è già una etichetta, e due nello stesso trattamento si contendono la voce.
La sostituzione del capannone con le foto macchina era già stata fatta al punto 24 — è
proprio il "cartellone da agenzia immobiliare" che il cliente non voleva più.

**Shop — prezzi nascosti.** Filtro su `woocommerce_get_price_html`: un solo punto, perché
lì passano archivi, scheda prodotto, correlati, ricerca del tema e ricerca istantanea. Va
via anche il suffisso "IVA Inclusa", che è parte della stessa stringa.

**E i prezzi erano anche altrove, dove il cliente non può vederli.** A prezzo tolto dalla
pagina, la scheda prodotto pubblicava ancora `"price":"10.60","priceCurrency":"CHF"` nei
dati strutturati schema.org — la copia che leggono i motori di ricerca e che possono
stampare accanto al risultato. Rimossi anche quelli
(`woocommerce_structured_data_product`), conservando l'offerta e la disponibilità. Nascosto
a schermo e lasciato lì sarebbe stato un nascondere solo apparente.

**InfoNews — la sezione che il cliente può aggiornare da sé.** Era il punto 3d, lasciato
aperto come decisione editoriale; la mail lo decide. La pagina interrogava `post`, e su
questa installazione **tutti i 342 post sono macchine** (misurato: zero post non-macchina),
quindi InfoNews mostrava il catalogo. Gli articoli veri — "SAM a Macfrut 2026", le
installazioni, gli approfondimenti tecnici — sono i 65 `articolo-seo`, che non comparivano
mai. Ora la pagina elenca quelli, e sono creabili e modificabili da wp-admin senza toccare
il catalogo. Verificato che le schede si aprano: 200 e contenuto completo.

**Partner.** Aggiunto Sorma Group (logo già in libreria) e corretto l'indirizzo di RGD Mape
in `https://rgdmape.com/home-it/`. Fabbri resta senza collegamento (già fatto al punto
precedente).

La riga partner è passata da griglia fissa a quattro colonne a **flex con base condivisa**.
Con cinque marchi la griglia lasciava una cella spaiata e mezza riga vuota, e su questa
superficie non è neutro: le fughe *sono* il disegno, quindi una cella vuota si legge come un
buco. Misurato dopo: 1440px → 5 celle in una riga da 284 ciascuna; 1024px → 5 da 201; 685px
→ 4 + 1 che occupa tutta la larghezza; 485px → impilate. Nessun vuoto a nessuna larghezza.

### La trappola dei file `.l10n.php` — vale per ogni stringa futura

La frase della homepage, aggiunta alla tabella di `inc/wpml-translations.php`, **usciva in
italiano in tutte le lingue** pur essendo registrata in WPML con tutte e sette le traduzioni
complete (verificato riga per riga in `icl_strings` e `icl_string_translations`). Il kicker
accanto, registrato mesi fa, traduceva regolarmente.

Causa: WPML compila le traduzioni in `wp-content/languages/wpml/17/samswiss-child-*.mo`, e
quei file erano stati rigenerati correttamente con la stringa nuova dentro. Ma nella stessa
cartella c'erano anche dei **`.l10n.php` fermi al 28 luglio**, e WordPress 6.5+ dà la
precedenza al formato PHP: leggeva i vecchi e ignorava i `.mo` aggiornati. Provato in modo
diretto — il `.l10n.php` conteneva il kicker e non la frase nuova, il `.mo` conteneva
entrambe.

Rimossi i sette `.l10n.php` obsoleti (artefatti rigenerabili, copia in `/tmp/l10n_backup`
nel container). Subito dopo, tutte e otto le lingue rendono la frase tradotta, e le stringhe
già esistenti continuano a tradurre.

**Da ricordare:** ogni volta che si aggiunge una stringa a `wpml-translations.php`, se non
compare tradotta la ragione è quasi certamente questa. È anche un punto da verificare in
produzione, dove quei file esistono con date proprie.

### Ancora da fare — serve materiale o una decisione del cliente

1. **Chi Siamo, foto/video di una linea completa in funzione.** Il cliente vuole togliere il
   capannone e mostrare una linea che lavora, dal confezionamento al fine linea. Non c'è in
   libreria: serve il file. Nel frattempo la foto del capannone è rimasta ma **ridotta alla
   larghezza del testo** (punto 27), che è l'alternativa che il cliente stesso indicava.
2. ~~Tre loghi partner mancanti: GB Bernucci, Bulltec, RS Bilance.~~ **Arrivati e messi a
   sito — vedi punto 30.**
3. **BRAS Milano non è nell'elenco della mail** ma è a sito. Non rimosso: togliere un
   partner è una decisione commerciale, non una pulizia.
4. **Gruppo Fabbri occupa due celle** (marchio Caveco e logo di gruppo). La mail dice "solo
   il logo", al singolare. Da confermare se tenerne una sola.
5. **Social sul sito.** Non fatto: `inc/social.php` gestisce solo i collegamenti ai profili.
   Portare i post pubblicati dentro il sito richiede l'API di Instagram/Facebook — un'app
   Meta, un token con rinnovo periodico — oppure un plugin dedicato. Da decidere quale
   piattaforma e con quali credenziali.
6. **Shop: i prezzi sono nascosti, ma si può ancora comprare.** Carrello, checkout ed e-mail
   d'ordine mostrano ancora le cifre, perché un ordine senza totale sarebbe peggio di un
   prezzo vecchio. Il risultato è che si acquista **proprio ai prezzi che il cliente
   considera sbagliati**, scoprendoli solo al carrello. Se l'intenzione è non vendere finché
   il listino non è rivisto, va disattivato l'acquisto (modalità catalogo): è una riga, ma è
   una decisione commerciale.

---

## 30. I loghi partner mancanti

**Spediti CON IL TEMA** (`assets/img/partners/`) e collegati alla riga partner con gli
indirizzi indicati dal cliente. Sono anche in libreria (blog 17,
`uploads/sites/17/2026/08/`), ma non è da lì che vengono serviti — vedi il paragrafo
sull'errore, sotto:

| Marchio | Allegato | Indirizzo |
|---|---|---|
| GB Bernucci | #26329 `gb-bernucci-logo.png` | `https://gbbernucci.com/` |
| Bulltec | #26321 `bulltec-logo.png` | `https://bulltec.it/` |
| RGD Mape | #26337 `rgd-mape-logo.png` | `https://rgdmape.com/home-it/` |
| RS Bilance | #26345 `rs-bilance-logo.png` | `https://rsbilance.com/` |

La riga passa così a otto celle. Misurate: a 1440px stanno tutte su una riga da 177px
ciascuna; a 1024px si dispongono 5 + 3 e **entrambe le righe riempiono la larghezza**, senza
il buco che la vecchia griglia fissa avrebbe lasciato (punto 29).

**Due dei quattro file erano la versione BIANCA del marchio.** `Bulltec-logo-bianco-2.png` e
`RSB-LOGO-B-scaled.png`: misurata la luminosità media dei pixel opachi, 255 su 255 — bianco
pieno. Le celle partner hanno fondo bianco, quindi a sito non si sarebbero visti affatto:
non "poco leggibili", proprio invisibili. Il nome del primo file lo dice apertamente; sono
le varianti che i partner pubblicano per fondi scuri.

Ricostruita la variante scura di entrambi: il canale alfa resta identico — quindi la sagoma
del marchio è esattamente quella originale, nulla è stato ridisegnato — e i pixel opachi
sono portati sull'inchiostro del sistema (#111). Non è un ritocco creativo: è la controparte
scura dello stesso file. RS Bilance è stato anche ridotto da 2560 a 1200px di larghezza, per
una cella che ne usa 177.

Questa scelta è coerente con come la striscia rende i marchi: **sono in scala di grigi a
riposo** e recuperano il colore solo al passaggio del mouse. Un marchio bianco sarebbe
rimasto invisibile in entrambi gli stati.

**Da migliorare quando possibile:** il file di GB Bernucci è 90×70 px e viene reso a
133×101, cioè ingrandito di una volta e mezza — a video regge, ma su schermi ad alta densità
apparirà morbido. Un file più grande lo risolve, e non richiede modifiche al codice.

**Resta da decidere** (invariato dal punto 29): se RS Bilance e Bulltec debbano mostrare i
propri colori, servono le versioni a colori o per fondo chiaro; BRAS Milano è ancora a sito
pur non essendo nell'elenco della mail; Gruppo Fabbri occupa due celle.

### 30b. Gli stessi loghi, rotti sul live: uploads non viaggia col tema

**Sintomo.** Sul live la riga partner mostrava quattro immagini rotte con il testo
alternativo a vista — "GB Bernucci", "Bulltec", "RGD Mape", "RS Bilance" — mentre Sorma,
i due Fabbri e BRAS si vedevano benissimo. In locale erano perfette.

**Causa reale, ed è un errore mio.** Avevo caricato i quattro marchi nella **libreria media
locale**. `wp-content/uploads` **non viaggia con il tema**: un file aggiunto alla libreria
su questa macchina esiste solo su questa macchina. Il server live ha la propria libreria, il
proprio blog id, e di quei file non sa nulla. Gli altri quattro marchi funzionavano proprio
perché erano già nella libreria di entrambe le installazioni, arrivati con la migrazione.

È la stessa trappola del punto 16 — i gemelli JPEG generati in locale e mai arrivati sul
server — e la stessa ragione per cui la fotografia del gateway era già stata spostata dentro
`assets/img/`. L'avevo documentata e ci sono ricascato.

**Correzione.** I quattro marchi ora sono **nel tema**, in `assets/img/partners/`: 104 KB in
tutto, quindi il costo è nullo e sparisce un passaggio di deploy che è già stato dimenticato
una volta. `samswiss_partner_image()` serve il file del tema quando c'è e ripiega sulla
libreria altrimenti, così i marchi arrivati con la migrazione continuano a essere serviti
esattamente come prima, senza toccarli.

**Verifica.** Sulla pagina, i quattro nuovi hanno un `src` sotto `/themes/…/assets/img/partners/`
e gli altri quattro restano sotto `/uploads/…`; i quattro file rispondono 200. Essendo dentro
il tema, arrivano sul live con il caricamento del tema, senza operazioni manuali.

---

## 31. ORTOFRUTTA → SORMA GROUP (pagina nuova)

**Creata** la pagina `/sorma-group/` (#26425, italiano, `trid` WPML assegnato) e registrata
in `samswiss_landing_map()`: il corpo resta vuoto e il disegno vive in
`template-parts/pages/sorma-group.php`, esattamente come le altre landing. La pagina
"Pesatura ed etichettatura" e le sue 15 macchine **non sono state toccate**.

Quattro macro-sezioni con navigazione interna ad ancore: PESATRICI, RETINATRICI, FINE LINEA
& PALLETTIZZAZIONE, LINEE COMPLETE. La barra è `sticky` da 900px in su e statica sotto,
dove le quattro voci andrebbero a capo e una barra alta due righe coprirebbe l'inizio della
sezione a cui porta.

**Nessun design nuovo.** Tutto è costruito sul mondo svizzero già in uso: stessi token,
stesse fughe da 1px, stesso link rigato, stessa azione rossa. `home-swiss.css` — che
contiene il mondo `.swiss-page`, non solo la landing macchine — viene ora caricato su
entrambe le superfici che lo usano.

**Le nove fotografie**, tutte dalla mappa del cliente e nessuna ripetuta: la pesatrice in
apertura di PESATRICI, agrumi/ortaggi/grappolo sulle tre schede, i limoni in rete come
apertura di RETINATRICI (il risultato, non una macchina), le tre retinatrici sulle schede,
la linea completa in LINEE COMPLETE.

**Percorsi con il mese, non solo il nome file.** `image001.png` e `image007.png` esistono
anche dal maggio 2020: sono due immagini da 121×108 di **piatti monouso** del catalogo
Imballaggi. Una ricerca per solo nome file finisce lì. I percorsi nel template portano
quindi `2026/08/`, e le vecchie non sono state toccate.

**Codici modello.** Pubblicati solo AT5S-S120 e RO1-120, gli unici nominati nel materiale
del cliente. W14, WD4, LCP e RB2 restano fuori dal testo pubblico: vengono dalla mappa
immagini e non sono verificabili su nulla di presente in questo sito. I codici sono stampati
**sotto** il titolo e non sopra: solo due schede su tre ne hanno uno, e usarlo come
occhiello lasciava il titolo della terza partire più in alto delle altre.

**Due difetti trovati misurando, entrambi di cascata.**

1. **Il titolo dell'hero usciva spezzato a una lettera per riga.** Avevo messo la misura
   (`26ch`) sul contenitore, dove `ch` si misura sul carattere del *corpo* — circa 208px —
   mentre il titolo dentro è display da 75px. La misura appartiene al titolo, nel proprio
   carattere: `16ch` lì sono sedici caratteri della faccia che si sta effettivamente
   componendo. È la stessa lezione del punto 21b.
2. **La barra di navigazione non si impilava sul telefono.** La regola base è
   `.swiss-page .sorma-nav__item` (0,2,0) e quella nel breakpoint era
   `.sorma-nav__item` (0,1,0): a specificità minore perdeva, e la barra restava due-per-riga
   (misurato 2+2 a 485px). Stessa trappola del punto 21.

**Scala tipografica.** I corpi sono stati riportati sui gradini documentati in `DESIGN.md`
(`hero-display`, `article-section`, `item-title`, `figure-fact`, `lede`, `title`,
`nav-label`, `action-label`, `small-body`) dopo che il controllo di sistema ne aveva
segnalati quattro fuori scala. Nessun gradino nuovo inventato.

**Verifica.** A 1440, 1024, 768, 500 e 390px: nessuno sbordamento orizzontale, nove immagini
su nove caricate, le quattro ancore corrispondono ai quattro id, le CTA puntano a Contatti.
Nessuna regressione: la landing macchine rende ancora i suoi 7 riquadri settore e i fogli di
stile si caricano solo dove servono.

### Rimasto fuori, e perché

1. **FINE LINEA & PALLETTIZZAZIONE non ha né elenco né fotografia.** La specifica chiede
   "elenco delle soluzioni disponibili" ma quell'elenco non è stato fornito, e nessuna delle
   nove immagini è assegnata a questa sezione. C'è il titolo, una frase costruita sul testo
   già approvato di Chi Siamo, e la CTA. Servono i contenuti.
2. **La CTA "Guarda video" non è stata messa:** non esiste un URL. L'unico video del sito è
   quello delle termosigillatrici da banco, che non è una linea Sorma.
3. **BULLTEC e RGD sotto ORTOFRUTTA** non sono stati creati, come da istruzione: manca il
   materiale.
4. **La pagina esiste solo in italiano.** Le altre sette lingue non hanno traduzione: il
   testo è stato fornito solo in italiano e tradurre una presentazione commerciale non è un
   lavoro da fare d'ufficio. Va deciso se tradurla.

---

## 32. `sync.py` copiava in una cartella che nessuno legge più

**Scoperto costruendo il punto 31**, e spiega perché la pagina nuova non compariva.

Il 12 agosto 2026 l'intero ambiente WordPress è stato spostato **fuori da kDrive**, in
`~/DockerData/wp-multisite/`, perché kDrive sospendeva attivamente i processi che leggevano
quella cartella — `virtiofsd` compreso, che serve i bind mount a Docker, con il demone che
moriva. È documentato in `~/DockerData/wp-multisite/LEGGIMI.md`.

`sync.py` però puntava ancora alla vecchia copia dentro kDrive. Il risultato era il peggiore
possibile: **i file venivano scritti, la sincronizzazione diceva "completata", e il sito non
cambiava**, perché quella copia non la legge più nessuno. Misurato: `style.css` servito da
Docker era alla 1.9.7 del 12 agosto, quello in kDrive alla 1.10.0 — due file distinti, due
inode diversi.

Corretto `TARGET_DIR` sul percorso che Docker serve davvero, verificato con
`docker inspect kyleai-wordpress-1`. Il commento nel file dice di rifare quella verifica
prima di cambiarlo di nuovo: il mount si è già spostato una volta.

**Conseguenza da tenere presente:** la copia del tema dentro kDrive è ora ferma al 12 agosto
e non è più il deploy. Se serve ancora come copia di consegna, va sincronizzata a parte; il
`LEGGIMI` consiglia anzi di eliminare quella `wp-content` e di escluderla da kDrive.

---

## 33. SORMA GROUP — rifatta sulla mail originale del cliente

Ricevuta la mail integrale del 13 agosto (Rafaela), che contiene i testi completi, i
link ai video e la direzione grafica. Tre rilievi del cliente, tutti fondati.

**1. "Si dovrebbe vedere nell'header".** La pagina non era raggiungibile dal menu.
Aggiunta la voce **ORTOFRUTTA** (che punta al settore già esistente) con **SORMA GROUP**
come sottovoce: è la struttura che il cliente descrive e regge quando arriveranno
BULLTEC e RGD.

**2. "Molte immagini sono tagliate".** Vero, ed era una scelta sbagliata mia. Le nove
fotografie sono **PNG scontornati su trasparenza**, verificato sul canale alfa: riempire
una fascia con `object-fit: cover` tagliava la macchina a metà, che è esattamente ciò che
una foto di macchina non deve fare. Ora `contain` su carta bianca — la macchina si vede
intera e "galleggia" sulla pagina come nel catalogo Sorma, e la trasparenza fa sì che non
resti nemmeno il bordo del rettangolo.

**3. "Dove sono finiti i pulsanti Guarda video?"** Non c'erano perché nella specifica
precedente non c'erano gli URL. Ora ci sono: **sette pulsanti GUARDA VIDEO** con i link
della mail (pesatrici, agrumi, ortaggi, grappolo, retinatrice automatica, RO1-120, fine
linea), affiancati a RICHIEDI INFORMAZIONI. Il video è il secondario della coppia — stesso
corpo, contorno invece di campo pieno — così i due non competono.

**Testi.** Sostituiti con quelli integrali della mail: schede tecniche complete delle
retinatrici, i cinque agrumi come etichette, l'elenco delle soluzioni di fine linea (che
prima mancava del tutto) e le liste di integrazione delle linee complete. Sette righe
foto/testo in **alternanza**, come chiede la direzione grafica; l'alternanza è fatta con
`order`, non con un secondo ordine nel markup, così su telefono e per un lettore di schermo
la fotografia viene sempre prima — "su mobile le fotografie devono rimanere protagoniste".

**Due difetti introdotti da me e corretti misurando.**

1. **L'header sbordava di 65px** appena aggiunta l'ottava voce di menu: misurato,
   `.samswiss-header-actions` finiva a 1490 in una finestra da 1425. Due cause, entrambe
   corrette invece di rinunciare alla voce che il cliente ha chiesto: `.samswiss-primary-nav`
   non aveva `min-width: 0` (un elemento flex non scende sotto la larghezza del proprio
   contenuto senza), e le spaziature del menu erano dimensionate per sette voci. In più il
   menu a panino subentra ora a 1300px invece che a 1024: fra quelle due larghezze otto voci
   non ci stanno comunque, e stringerle ancora sarebbe stato disonesto.
2. **L'etichetta "IDEALE PER" era attaccata al paragrafo sopra**: `.swiss-page .sw-label`
   azzera il margine a (0,2,0) e la mia regola a (0,1,0) perdeva. Terza volta che questa
   trappola si presenta in questo file.

**Corretto anche un difetto preesistente, segnalato due volte e mai risolto.** Il pannello
del menu mobile era parcheggiato con `right: -320px`, cioè 320px oltre il bordo, e quella
posizione **conta nella larghezza scorribile del documento**: ogni pagina del sito poteva
essere trascinata di lato nel vuoto. Ora è ancorato al bordo e spostato con `transform`,
che non muove la casella riservata dal layout — ed è anche l'animazione più economica,
composita invece che di layout. Aggiunto `visibility: hidden` da chiuso, così non è
raggiungibile da tastiera.

**Verifica.** A 1920, 1440, 1320, 1280, 1100, 900, 700, 500 e 390px: **zero sbordamento**,
nove immagini su nove caricate, **zero immagini ritagliate** (`object-fit` misurato
`contain` su tutte), sette pulsanti video, righe a due colonne sopra i 900px e a una sotto.
Nessuna regressione su landing macchine, Chi Siamo, shop, contatti e InfoNews.

### Ancora aperto

1. **Nessuna fotografia per FINE LINEA & PALLETTIZZAZIONE.** La sezione ora ha i testi
   completi e l'elenco delle soluzioni, ma nessuna delle nove immagini le è assegnata.
2. **"Scarica catalogo"** è citato nella direzione grafica ma non esiste un file: non messo.
3. **BULLTEC e RGD** sotto ORTOFRUTTA restano da fare, manca il materiale.
4. **La pagina è solo in italiano.**
5. I quattro video di reggiatura/pallettizzazione della mail puntano tutti alla stessa
   pagina RM8/RM4 con `videoPopup` diversi; ne è stato usato uno. Se servono tutti come
   pulsanti distinti, servono le etichette da dare a ciascuno.

---

## 34. Perché lo zip caricato sul live non mostrava le modifiche

Due cause, indipendenti fra loro, e la seconda vale per ogni consegna futura.

### Causa 1 — lo zip veniva fatto da una cartella ferma

Dopo la correzione del punto 32, `sync.py` deposita in `~/DockerData/`. La copia dentro
kDrive ha smesso di aggiornarsi ed è rimasta alla **1.10.0**, mentre repo e sito locale
erano alla 1.10.3. Uno zip fatto da lì conteneva la versione vecchia della pagina Sorma —
senza i pulsanti video e con le immagini ancora ritagliate.

**Lo zip va costruito dal repo**, che è la fonte di verità. Escludendo sempre `.git`,
`.DS_Store`, `sync.py`, `.impeccable` e soprattutto gli **`.htaccess`**, che impediscono a
WordPress di sovrascrivere la cartella durante l'aggiornamento del tema.

### Causa 2 — metà del lavoro non sta nel tema

Un tema porta con sé **codice**. Non porta il **database** né `wp-content/uploads`. Di
tutto ciò che è stato fatto in questi giorni:

**Viaggia con lo zip:** il layout della pagina Sorma, i prezzi nascosti nello shop, InfoNews
che ora elenca gli articoli, la riparazione di carrello e checkout, la rotazione delle foto
macchina in home, la frase della home e le sue traduzioni, la foto di Chi Siamo a misura del
testo, i loghi partner e — da ora — **le nove fotografie Sorma**.

**NON viaggia, va rifatto sul live:**

| Cosa | Dove sta | Come si rifà |
|---|---|---|
| Pagina "Sorma Group" | database | Creare una pagina con slug **esattamente** `sorma-group`, corpo **vuoto**, pubblicata |
| Voce di menu ORTOFRUTTA → SORMA GROUP | database | Aspetto → Menu |
| Testo nuovo di Chi Siamo (8 lingue) | database | Copia/incolla dall'editor |
| Contatti: indirizzi e Rafaela Mehmeti | database | Editor |
| `woocommerce_email_from_address` e affini | opzioni | Impostazioni WooCommerce |
| File `.l10n.php` obsoleti | filesystem | Cancellare `wp-content/languages/wpml/<blog>/samswiss-child-*.l10n.php` |
| Opzione `wpml_notices` rotta | database | Cancellarla se ricompare l'errore fatale |

Lo slug della pagina è la parte che si sbaglia più facilmente: il tema instrada il layout
**per slug**, quindi una pagina intitolata "Sorma Group" ma con slug `sorma-group-2` esce
come pagina vuota, senza errori e senza indizi.

### Correzione strutturale: le fotografie ora viaggiano col tema

Le nove immagini Sorma sono state spostate in `assets/img/sorma/` e il template le prende da
lì, con la libreria come ripiego. Ri-salvate a 1400px massimo: **da 12,7 a 3,9 MB**, con la
trasparenza intatta. È la terza volta che `uploads` non arriva sul live (punti 16 e 30b): il
rimedio non è ricordarsi di caricarle, è non doverlo fare.

`samswiss_partner_image()` è stata generalizzata in **`samswiss_shipped_image()`**, che serve
il file del tema quando c'è e ripiega sulla libreria altrimenti. I marchi partner usano ora
la stessa funzione.

**Zip pronto:** `samswiss-child-theme-1.11.0.zip` nella cartella di consegna — 4,8 MB, 80
file, zero `.htaccess`, con dentro le nove foto e i cinque loghi.

---

## 35. Il sottomenu ORTOFRUTTA non compariva al passaggio del mouse

**Cosa era giusto già.** Verificato scaricando il live: il markup è corretto
(`li.menu-item-has-children` con dentro `ul.samswiss-sub-menu`), il tema è aggiornato
(1.10.3) e `main.css` contiene la regola
`.samswiss-primary-menu > li:hover > .samswiss-sub-menu { opacity: 1; visibility: visible }`.
Nessun foglio di terze parti la sovrascrive. Quindi la tendina non era "assente".

**Causa reale: la soglia del menu a panino, spostata da me al punto 33.** Per far entrare
l'ottava voce avevo fatto subentrare il panino a 1300px. Ma **1280px è la larghezza di
moltissimi portatili**: a quella misura il menu orizzontale spariva e con esso l'hover.
Misurato forzando il menu desktop a 1265px, la riga sbordava di **5px** — un errore di
arrotondamento, non un layout che non ci sta.

Corretto: un giro di spaziature più strette sotto i 1400px e soglia del panino abbassata a
**1200px**. Verificato a 1600, 1440, 1366, 1280, 1240, 1200, 1100 e 900px: il menu
orizzontale regge fino a 1225px, il panino subentra sotto, e lo sbordamento è **zero** a
ogni larghezza.

**Secondo difetto, trovato per strada: la tendina era invisibile.** Fondo bianco, nessuna
ombra (il sistema non ne usa) e come unico bordo un filo nero al **16% di opacità**. Un
pannello bianco sotto un header bianco. Ora porta il filo nero pieno che il sito usa per
tutte le sue cornici, su quattro lati.

**Nota di metodo, per non ripetere l'errore.** Le misure in headless con
`--virtual-time-budget` **non fanno avanzare le transizioni CSS**: leggendo lo stile
calcolato subito dopo aver forzato `visibility`, il valore restava quello di partenza anche
con `!important` inline. Per un attimo è sembrato che qualcosa scavalcasse la cascata,
mentre era lo strumento. Per verificare stati `:hover` serve un browser vero (Playwright),
non `--dump-dom`.

---

## 36. LinkedIn nel footer, letto dal ticinoCMS

**Richiesto:** aggiungere il collegamento LinkedIn nel footer, preso dal ticinoCMS.

**Il meccanismo per leggerlo dal ticinoCMS esisteva già** in `samswiss_get_contact()`,
identico a quello di Facebook e Instagram: legge `ticinoweb_contact_linkedin`, e se il
pannello CMS del padre (`ticinoweb_get_contact_info()`) ne ha uno più recente lo usa quello.
**Mancava un pezzo, ed è la ragione per cui non compariva mai**: la tabella dei marchi in
`inc/social.php` non aveva una voce `linkedin`, quindi anche con l'URL impostato nel
pannello l'icona non veniva mai disegnata — mancava semplicemente il disegno.

**Corretto.** Aggiunta la voce con il segno ufficiale di LinkedIn (il quadrato con "in":
a differenza degli altri marchi qui disegnati come sola lettera, LinkedIn non ha una forma
"solo lettere" riconoscibile, quindi porta anche lo sfondo). Nessun'altra modifica: la
funzione che legge dal CMS non è stata toccata, perché era già corretta.

**Verificato end-to-end**, non solo a lettura di codice: impostato temporaneamente un URL
di prova nell'opzione `ticinoweb_contact_linkedin`, l'icona LinkedIn è comparsa nella
topbar dell'header e nel footer con l'indirizzo giusto; rimossa subito dopo l'opzione di
prova, l'icona è sparita. Il ciclo CMS → footer funziona.

**Sull'installazione locale il campo è vuoto**, quindi in questo momento l'icona non
compare da nessuna parte — comportamento corretto e già voluto (`samswiss_social_links()`
non stampa mai un'icona senza URL configurato). Il campo si trova in **wp-admin →
Aspetto → Impostazioni sito → Contatti → "LinkedIn URL"**: compilandolo lì, sul live o in
locale, l'icona appare da sola, senza toccare il tema.

**Nota:** è un campo di configurazione per-installazione, come l'indirizzo email discusso
al punto 23 — non viaggia con lo zip del tema.

---

## 37. Sfondi neri → bianchi, in ogni sezione del sito

**Richiesto.** Il footer (e ogni altra sezione a sfondo nero) doveva diventare bianco,
col testo di conseguenza nero.

**Non un solo colore da cambiare: `--sw-ink` non poteva essere toccato.** L'inchiostro
nero (`#111111`) è anche il colore del TESTO su sfondo bianco in tutto il resto del sito
— cambiarlo avrebbe reso illeggibile ogni pagina. Ogni sezione a sfondo nero è stata quindi
individuata e corretta singolarmente, invertendo sfondo e testo insieme.

**Corrette, verificate col colore calcolato dal browser, non a occhio:**

1. **La topbar** (telefono/email a sinistra, social/carrello/lingue a destra) — presente
   su **ogni pagina del sito**. Sfondo nero → bianco, testo e icone → nero, con un filo
   grigio chiaro al posto del nero che prima la separava dall'header sottostante.
2. **Il footer** (la sezione della foto) — sfondo nero → bianco su tutta la fascia
   superiore, titoli e testi → neri, la fuga fra le tre colonne invertita da bianca a
   grigia (altrimenti sarebbe sparita, bianco su bianco).
3. **La fascia di chiusura della pagina Sorma Group** ("Un unico interlocutore in
   Svizzera") — stesso trattamento. Il pulsante "Contattaci" usava la variante
   `--invert` (bianco su campo colorato): su una fascia ora bianca sarebbe stato
   invisibile, sostituito col pulsante pieno normale (verde).
4. **Le due fasce nere della pagina Shop** (i numeri di catalogo e la fascia di chiusura
   "Richiedi un'offerta") — stesso trattamento, comprese le fughe interne fra le celle e
   la cornice che le separava dal footer (anche quella era stata scritta apposta bianca
   perché prima confinava con un altro nero: ora torna alla cornice normale del sito).

**Lasciate nere di proposito, perché non sono "sfondi di sezione":**

- Il **gutter da 1px** della griglia sulla pagina INTRO (gateway) e sull'hero delle
  macchine — non è uno sfondo, è la linea sottile fra le celle; sostituirla renderebbe
  quella linea invisibile contro la foto bianca a fianco.
- L'**overlay scuro sopra la foto** nelle pagine categoria (`samswiss-arch-hero`) — non
  è una scelta estetica, è la sfumatura che rende leggibile il testo bianco sopra una
  fotografia: tecnica diversa da un colore di sfondo, va lasciata.
- I **pulsanti neri** (INTRO, invio newsletter, filtro mobile) e gli **stati al passaggio
  del mouse** (voci di menu, link) che diventano neri: è la convenzione di interazione
  già documentata più volte in questo file ("lo stato cambia, non si solleva"), non uno
  sfondo di pagina.
- La **finestra di ricerca a schermo intero**: ha un fondo scuro semi-trasparente
  (94%) sopra il resto della pagina, un velo modale, non una sezione — lasciata
  volutamente fuori da questo intervento.

**Due difetti trovati e corretti mentre si verificava, non previsti dalla richiesta:**

1. **Le icone social del footer erano invisibili** dopo il primo giro di modifiche: avevo
   scurito solo il bordo, non il colore. La causa era una regola di `main.css`
   (`.samswiss-footer a { color: rgba(255,255,255,.82) }`) che punta **direttamente**
   all'elemento `<a>`: una regola che colpisce l'elemento vince sempre su un colore
   ereditato dal contenitore, qualunque sia la specificità di quest'ultimo — il mio primo
   tentativo cambiava solo il contenitore. Corretto scrivendo il colore anche lì.
2. **Il modulo Contatti aveva già questo stesso difetto, indipendente da questa richiesta.**
   Il pannello del form era già stato reso bianco in un intervento precedente, ma i campi
   di testo erano rimasti bianchi — invisibili finché non ci si scriveva dentro alla
   cieca. Corretto nello stesso passaggio, perché è esattamente lo stesso guasto.

**Verifica.** Colore calcolato via browser (non letto dal CSS) su Chi Siamo, Sorma Group,
Shop e Contatti: sfondi a `rgb(255,255,255)`, testi a `rgb(17,17,17)` ovunque previsto.
Riscontro visivo su topbar e footer: tutte e cinque le icone social leggibili, LinkedIn
compreso.

---

## 38. Pulsanti e icone: via il nero, dentro un verde più scuro

**Richiesto.** I pulsanti e le icone non dovevano più diventare neri (come uscito dal
punto 37): un verde un po' più scuro del verde principale.

**Nuovo token, non un colore sparso a mano.** Aggiunto `--sw-green-dark: #7fa348`
accanto a `--sw-red` (il verde principale), riusando lo stesso valore già scelto in
precedenza per un caso analogo isolato — coerenza, non coincidenza.

**Cosa è cambiato: solo pulsanti e icone, non il testo.** L'inchiostro nero (`--sw-ink`)
resta il colore di titoli e paragrafi in tutto il sito — non è stato toccato. Sono stati
individuati, uno per uno, solo i punti dove il nero era usato come **sfondo di un
pulsante** o come **colore di un'icona**: la pill INTRO nell'header, i pulsanti di
WooCommerce (aggiungi al carrello al passaggio del mouse, pagina, checkout, notifiche
d'errore, form di accesso, incrementa/decrementa quantità), i pulsanti della pagina
Sorma Group (compreso lo stato al passaggio del mouse di "Guarda video" e "Richiedi
informazioni"), il pulsante "Contattaci ora" della fascia CTA (che era nero **a
riposo**, non solo al passaggio del mouse), le icone social della topbar e del footer.

**Lasciati neri di proposito, perché non sono pulsanti né icone:**
- I **gutter** delle griglie (0.5-1px fra le celle di prodotti, articoli, hero delle
  landing) — sono linee divisorie, non superfici cliccabili.
- Le **Caption Tag** — l'etichetta sul video delle macchine, il codice articolo sulle
  schede prodotto, la barra delle bandiere sulla pagina INTRO — un blocco nero con
  etichetta bianca è un dispositivo grafico documentato a parte, non un pulsante.
- La **fascia "IL TUO ORDINE"** e la **banda dei dati d'ordine** sul checkout — sono
  intestazioni ed etichette, non azioni.
- Le **notifiche di successo** della newsletter — messaggi di stato, non pulsanti.

**Un difetto trovato mentre verificavo, non nella richiesta.** Le icone social della
topbar restavano nere nonostante la modifica: due mie regole con **identica
specificità** si contendevano il colore, e vinceva quella scritta più in basso nel
file — non quella scritta per le icone. Non era un problema di specificità debole,
ma di un pareggio deciso dall'ordine delle righe. Corretto rendendo la regola delle
icone strutturalmente più specifica (`.samswiss-topbar .topbar-social a` invece di
`.topbar-social a`), così il risultato non dipende più da quale riga viene per prima.

**Verifica.** Colore calcolato dal browser: icone topbar e footer entrambe
`rgb(127, 163, 72)` (`#7fa348`, il nuovo verde scuro). Pulsante "Contattaci ora" e pill
INTRO allo stesso colore a riposo. Il pulsante della pagina Sorma nell'hero resta
bianco a riposo (è la variante invertita sul campo colorato, corretta) e passa al verde
scuro al passaggio del mouse, coerente col resto del sito.

---

## 39. Le iconcine del footer, e l'hover blu dei pulsanti

**Due correzioni sullo stesso tema del punto 38.**

**Le iconcine di Contatto** (busta, telefono, indirizzo, nella colonna destra del
footer) erano rimaste **blu navy** — non erano nella lista del punto precedente perché
quel blu non veniva dal vecchio nero: era stato scelto apposta in un intervento
precedente, campionato dal blu del logo stesso. Il cliente ha chiesto di portare
anche queste allo stesso verde scuro dei pulsanti, e così è stato fatto — la scelta
precedente (colore campionato dal logo) è stata sostituita su richiesta esplicita.

**L'hover dei pulsanti era blu navy, non quello previsto.** Nell'introdurre il verde
scuro al punto 38 non mi ero accorto che **lo stato al passaggio del mouse** di alcuni
pulsanti era già impostato su `--sw-navy` (il blu del logo), non sul nero che avevo
cercato: `.samswiss-btn`/`.samswiss-btn--red`, il pulsante del form Contatti, il
pulsante "Contattaci ora" della fascia CTA, e le icone social del footer al passaggio
del mouse. Portati tutti al verde principale (`--sw-red`, ora `#a7c957`): a riposo
verde scuro, al passaggio del mouse verde acceso — lo stesso schema già corretto per
le icone della topbar.

**Verifica.** Colore calcolato dal browser: icone di Contatto e icone social del
footer entrambe `rgb(127, 163, 72)` (`#7fa348`).

---

## 40. I riquadri rossi de "Il mio account" — non era il tema

**Richiesto.** Le sette caselle di navigazione della pagina *Il mio account*
(BACHECA, ORDINI, DOWNLOAD, INDIRIZZI, METODI DI PAGAMENTO, DETTAGLI ACCOUNT, ESCI)
erano rosso pieno: portarle al verde come tutto il resto.

**Non venivano dal tema.** Cercato in ogni file CSS del tema (child e padre), nelle
opzioni del sito, nel contenuto di ogni pagina, nel CSS personalizzato di WordPress e
nei metadati Elementor della pagina Account: nessuna traccia del colore. La causa era
altrove — un blocco `<style>` iniettato in `wp_head` dal plugin **Code Snippets**,
dentro uno snippet chiamato "Cart Page CSS" (attivo, ambito front-end), che nella
sua tabella dedicata (`wp_17_snippets`, non nel tema né negli articoli) porta ancora
il vecchio rosso `#d20001` scritto a mano prima di questo intervento.

**Perché conta saperlo.** Questo blocco non viaggia con lo zip del tema: vive nel
database del plugin, sito per sito. Se lo stesso snippet è installato anche sul sito
in produzione, andrà cercato e corretto separatamente lì con lo stesso procedimento
(tabella `wp_<blog_id>_snippets`, riga "Cart Page CSS").

**Corretto, stesso schema già in uso per pulsanti e icone** (riposo verde scuro,
attivo/passaggio del mouse verde acceso), applicato a tutte le occorrenze del vecchio
rosso trovate nello stesso snippet — non solo alle sette caselle:
- Le caselle di navigazione: `#d20001` → `#7fa348` (riposo).
- La casella "Ordini" quando è la pagina corrente: era blu navy `#001c38` → `#a7c957`
  (verde acceso, stato attivo).
- I pulsanti generici di WooCommerce (aggiungi al carrello, procedi al pagamento) e il
  bordo del pulsante "leggi tutto" negli archivi: stesso schema riposo/passaggio del
  mouse.

**Verificato sul contenuto realmente servito**, non sul codice sorgente presunto:
letto lo snippet dal database, sostituito con un controllo di riuscita per ognuna
delle sette sostituzioni, poi riletto l'HTML della pagina dal vivo — zero occorrenze
residue di `d20001` o `001c38`, casella e pulsante `.button.alt` confermati al nuovo
verde (`#7fa348`).

---

## 41. Il riquadro rosso dell'hero "Macchine confezionatrici" — testo dal volantino

**Richiesto.** Sostituire il testo del campo colorato a sinistra dell'hero (pagina
*Macchine confezionatrici*) con quello del volantino stampato fornito dal cliente:
titolo "Soluzioni per il confezionamento industriale", il paragrafo su misura del
prodotto/processo, il secondo paragrafo su pesatura/confezionamento/movimentazione/fine
linea, pulsante "Contattaci per il tuo progetto".

**Cambiato**, in `template-parts/pages/macchine-confezionatrici.php`:
- Titolo: da "Macchine confezionatrici" al testo del volantino.
- Corpo: dal richiamo al 1989 (spostato altrove, resta nella pagina Chi Siamo) ai due
  paragrafi del volantino.
- Il link sottolineato "Mostra di più →" è diventato il pulsante pieno "Contattaci
  per il tuo progetto", verso la pagina Contatti — stesso componente (`swiss-cta__btn`)
  già usato in fondo a questa stessa pagina, non uno nuovo.
- Tolta la sopra-titolo "Scopri le packaging lines di": non compare nel volantino, e il
  riquadro ora comincia direttamente dal titolo come nella foto di riferimento.

**Un difetto evitato, non corretto**: il pulsante riusato (`swiss-cta__btn`) vive di
solito dentro un contenitore che lo tiene già allineato a sinistra; qui il contenitore
padre (il campo colorato dell'hero) non lo fa, e per default un figlio flex si
allarga a tutta larghezza della colonna. Aggiunta una riga mirata in `home-swiss.css`
(`align-self: flex-start`) prima di sincronizzare, così il pulsante resta compatto
come nel resto del sito invece di allargarsi.

**Ripulito lo scarto**: rimossa da `home-swiss.css` anche la regola CSS della
sopra-titolo tolta, perché non la usa più nessun'altra pagina del tema — codice morto,
non un pezzo da tenere "per dopo".

**Verifica.** HTML della pagina dal vivo (non solo il file sorgente) confermato con il
nuovo titolo, i due paragrafi e il nuovo pulsante; pagina 200 OK, nessun errore PHP nel
log. **Non verificato con uno screenshot**: il modulo Playwright non è installato in
questo momento nell'ambiente da cui gira `screenshot.js` — va detto esplicitamente
invece di darlo per buono.

---

## 42. Il pulsante verde sparisce al passaggio del mouse

**Segnalato.** "L'hover dei pulsanti è troppo simile al verde di sfondo."

**Causa reale.** Un solo componente, `.swiss-cta__btn` (`home-swiss.css`), usato in
esattamente due punti — il nuovo pulsante dell'hero del punto 41 e il pulsante
"Contattaci ora" della fascia CTA in fondo alla stessa pagina. A riposo è verde scuro
(`--sw-green-dark`); al passaggio del mouse diventava `--sw-red`, cioè il verde
**acceso**. Il problema è che ENTRAMBI i contenitori in cui questo pulsante vive
(`.swiss-hero__thesis` e `.swiss-cta`) hanno **lo stesso verde acceso come sfondo**:
il pulsante non "sparisce per un difetto di contrasto generico", spariva perché al
passaggio del mouse diventava esattamente dello stesso colore del campo su cui sta
appoggiato — un caso limite specifico, non un problema di contrasto in generale.
Cercato in tutto il tema (ogni file CSS, ogni uso della classe nei template): è
l'unico pulsante realmente rotto in questo modo; tutti gli altri pulsanti del sito
vivono su sfondi bianchi, dove lo stesso schema riposo-scuro/hover-acceso funziona
correttamente (ed è stato lasciato invariato).

**Corretto invertendo, non scurendo verso il nero**: il cliente aveva già escluso il
nero dai pulsanti (punto 38), quindi al passaggio del mouse il pulsante ora si
riempie di bianco con testo verde scuro, invece di riempirsi di verde acceso — resta
in famiglia con la palette del sito, e si stacca nettamente dal campo verde sotto in
entrambi i punti in cui appare. Anche l'anello di messa a fuoco da tastiera è stato
adeguato allo stesso verde scuro, perché un anello bianco su un riempimento ormai
bianco sarebbe stato di nuovo invisibile.

**Verifica.** Foglio di stile riletto dal server dopo la sincronizzazione (non solo il
file sorgente): la regola `:hover`/`:focus-visible` risulta effettivamente servita con
`background: var(--sw-paper); color: var(--sw-green-dark)`.

---

## 43. La striscia dati dell'hero: il testo del volantino, e una foto al posto di Balerna

**Richiesto.** Nella striscia a quattro celle sotto l'hero di "Macchine
confezionatrici" (1989, macchine in catalogo, settori serviti, Balerna): sostituire i
testi con quelli del volantino stampato, e al posto della cella "Balerna" mettere la
foto dello stabilimento già usata come sfondo della pagina INTRO.

**Cambiate le prime tre celle** in `template-parts/pages/macchine-confezionatrici.php`,
copia presa parola per parola dal volantino:
- "1989" ora ha due righe di didascalia — "Anno di fondazione" e "35+ anni di
  esperienza" — non solo la prima.
- "Macchine in catalogo" (un conteggio live, 55) è diventato "Svizzera / Presenza e
  assistenza sul territorio" — testo fisso, non più un numero dal database.
- "Settori serviti" (anch'esso un conteggio live, 7) è diventato "Soluzioni complete /
  Dalla macchina singola alla linea completa".

**La quarta cella non è più testo, è una foto.** Non una nuova immagine: è esattamente
il file `assets/img/sede-sam-aerea.jpg` già spedito col tema e già usato in
`front-page.php` come sfondo della pagina INTRO (tramite l'helper esistente
`samswiss_hero_bg_url()`, non toccato) — stessa foto, stesso file, un secondo punto in
cui compare. Aggiunta una sola regola CSS (`.swiss-facts__item--photo`) perché quella
cella non aveva mai ospitato un'immagine: toglie il padding e fa riempire lo spazio
alla foto (`object-fit: cover`), senza intaccare la griglia a quattro colonne delle
altre celle.

**Cosa NON è stato toccato**: il calcolo di `$total_units` (la somma dei conteggi live
per settore) resta nel file — non veniva usato da nient'altro nella pagina, ma è
prodotto dallo stesso ciclo che costruisce l'elenco `$sectors` usato più sotto per la
griglia dei settori; separarlo avrebbe richiesto toccare quel ciclo per un guadagno
minimo, quindi resta calcolato e semplicemente non stampato più qui.

**Verifica.** HTML della pagina dal vivo (non il file sorgente): le tre celle di testo
risultano coi valori nuovi, la quarta contiene il tag `<img>` con il percorso della
foto reale, e quel percorso risponde `200`.

---

## 44. La striscia dati era diventata più alta di prima

**Segnalato** in due passaggi: prima "tienili pure piccoli i riquadri, la foto va bene
piccolina" (un chiarimento, non un difetto — l'avevo letto come conferma), poi "no
rimettili della dimensione di prima, e facci stare dentro la foto in piccolo" — la
vera richiesta: i riquadri erano davvero cresciuti rispetto a prima, e vanno
ricompattati, con la foto piccola e intera dentro, non ritagliata a riempire la cella.

**Causa reale.** Il testo del punto 43 è più lungo delle vecchie etichette (una riga
sola: "Anno di fondazione", "Macchine in catalogo"...): "Presenza e assistenza sul
territorio" e soprattutto "Dalla macchina singola alla linea completa" vanno a capo su
due righe alle larghezze di queste celle. Le celle non avevano un'altezza propria,
solo quella richiesta dal contenuto — e siccome sono su una griglia, tutte e quattro
si allungano per stare dietro alla più alta, foto compresa.

**Corretto in `home-swiss.css`**:
- Altezza fissata (non più libera) su tutte e quattro le celle, con `overflow: hidden`
  come rete di sicurezza — controllata a mano ai tre punti di rottura del sito
  (telefono, tablet, desktop) sia con il testo più lungo sia con il padding al suo
  valore più grande, cioè il caso peggiore in ciascuno.
- L'etichetta sotto il numero (`swiss-facts__key`) è più piccola di prima
  (da 0.7rem general a 0.62rem, solo qui) — è quello che permette a due righe di
  stare dentro la stessa altezza di quando la riga era una sola.
- La foto ora sta **dentro** la cella in piccolo, intera (`object-fit: contain`),
  non più a riempire il riquadro tagliandola (`cover`) — l'esatto opposto della
  versione precedente.
- Tolta una regola residua che alle dimensioni tablet imponeva un'altezza minima
  diversa (126px) e avrebbe vanificato il blocco appena fissato.

**Verifica.** Foglio di stile riletto dal server dopo la sincronizzazione (non il file
sorgente): l'altezza fissa, l'`overflow: hidden`, il carattere più piccolo
dell'etichetta e `object-fit: contain` sulla foto risultano tutti effettivamente
serviti.

**Corretto un dettaglio subito dopo, segnalato dal controllo automatico di design**:
per far stare due righe nella cella compatta avevo rimpicciolito l'etichetta a
0.62rem, una misura non prevista dal sistema tipografico — `DESIGN.md` documenta già
0.7rem come misura ufficiale per le "fact keys". Corretto lasciando l'etichetta alla
sua misura di sistema e allargando invece leggermente il riquadro (96-128px invece di
90-122px) perché due righe a 0.7rem ci stiano comunque dentro — stesso risultato
compatto, senza inventare una misura fuori sistema.

---

## 45. La striscia dati: icone sopra i titoli, e stavolta ingrandita apposta

**Richiesto.** "Più grande l'immagine, poi metti delle icone sopra ogni titolo così
puoi ingrandire le celle" — l'opposto delle due richieste precedenti (punti 43-44),
ma non una contraddizione: prima non c'era una ragione per far crescere i riquadri
(solo testo più lungo), ora sì (un'icona sopra ogni valore, come nel volantino
originale con le sue icone di calendario/spilla/ingranaggio), quindi stavolta
ingrandire è la richiesta esplicita, non un effetto collaterale da correggere.

**Aggiunta un'icona sopra il valore in ciascuna delle tre celle di testo**
(Font Awesome 6, già caricato nel tema): calendario per "1989", spilla di posizione
per "Svizzera", ingranaggio per "Soluzioni complete" — stesso colore verde scuro già
usato per le altre icone del sito (`--sw-green-dark`), non un colore nuovo.

**Riquadri ingranditi** da 96-128px a 150-210px di altezza (stesso meccanismo ad
altezza fissa dei punti 43-44, solo con un intervallo più ampio — controllato di
nuovo alle due estremità di padding/testo perché nulla vada in overflow). La foto
nella quarta cella, che riempie lo spazio per intero restando **contenuta** (non
ritagliata), risulta di conseguenza più grande semplicemente perché il riquadro che
la contiene è più grande — nessuna modifica separata serviva per "ingrandire la
foto".

**Verifica.** HTML e CSS riletti dal server dopo la sincronizzazione: le tre icone
compaiono nel markup con le classi Font Awesome corrette, e il foglio di stile
serve `height: clamp(150px, 15vw, 210px)` sulle celle.

---

## 46. "Scegli il tuo settore" diventa "Le nostre soluzioni": cinque card

**Richiesto.** Sostituire l'intera griglia "Scegli il tuo settore" (foto+conteggio
macchine per settore alimentare) con delle card in stile icona+titolo+foto+testo,
secondo un layout di riferimento fornito dal cliente — con Fine Linea e
Pallettizzazione unite in un'unica card, non separate come nel riferimento.

**Cinque card, testo preso parola per parola dal riferimento del cliente**:
Confezionamento, Pesatura ed Etichettatura (il nome allineato al settore reale
esistente, per una nota scritta a mano sul riferimento), Movimentazione e
Automazione, Fine Linea e Pallettizzazione (unica card), Linee Complete. Icona sopra
il titolo per ciascuna (Font Awesome, già caricato nel tema), stesso verde scuro
delle altre icone del sito.

**Due delle cinque card non hanno una foto reale**, e non è stata forzata una foto
generica al loro posto: cercato in tutta la libreria media (oltre 1100 allegati) e
in tutto il tema, nessuna foto esistente rappresenta "Movimentazione e Automazione"
o "Fine Linea e Pallettizzazione" — nemmeno la pagina Sorma Group, che pure ha una
sezione dedicata a quest'ultima, ha una foto lì (solo testo). Confermato con il
cliente prima di procedere: **placeholder dichiarato** ("Foto in arrivo", non una
foto finta) per queste due, foto reale per le altre tre:
- Confezionamento → foto reale di una confezionatrice SAM VR4 già in libreria.
- Pesatura ed Etichettatura → la stessa foto della pesatrice WBOX già usata altrove
  sul sito per il settore omonimo.
- Linee Complete → foto reale già spedita col tema (`assets/img/sorma/image001.png`,
  la stessa "linea completa" usata sulla pagina Sorma Group).

**I collegamenti**, dove esiste un contenuto reale a cui puntare: Confezionamento e
Pesatura ed Etichettatura vanno alle rispettive categorie prodotto reali; Fine Linea
e Pallettizzazione e Linee Complete vanno alle sezioni dedicate della pagina Sorma
Group (`#fine-linea`, `#linee` — esistono già, con quel contenuto); Movimentazione e
Automazione, che non ha ancora un contenuto dedicato da nessuna parte, va alla
pagina Contatti.

**L'offerta "Second Hand"** (macchine usate) faceva parte della stessa griglia ma è
un'altra cosa — un'offerta permanente, non un settore — quindi non è stata infilata
tra le nuove card: resta, invariata, come fascia a sé subito sotto.

**Pulizia del codice reso morto dalla sostituzione**: rimosso l'intero calcolo dei
sette settori (interrogava il database a ogni caricamento pagina per un risultato
che ora non viene più mostrato da nessuna parte), i modificatori di ampiezza della
vecchia griglia (`xl/lg/md/wide/sm`, usati solo lì), una regola di ritaglio-foto
specifica per il settore "Pesatura ed etichettatura" che non esiste più, e due righe
della sequenza di animazione all'ingresso (`main.js`) che puntavano a elementi non
più presenti nella pagina (la sopra-titolo dell'hero tolta al punto 41, e il titolo
della vecchia griglia) — quest'ultime erano innocue ma già "morte" da un intervento
precedente, sistemate ora che il file era comunque aperto.

**Verifica.** HTML dal vivo: le cinque card compaiono con le icone giuste, le tre
foto reali si caricano (percorsi verificati), le due card senza foto mostrano
l'icona grande e "Foto in arrivo" al posto dell'immagine, e i link puntano alle
destinazioni reali indicate sopra. CSS riletto dal server: la nuova griglia e i
suoi stati di hover risultano serviti; pagina 200 OK, nessun errore PHP.

---

## 47. Le card "Le nostre soluzioni": più alte, foto quadrate, icona più grande e centrata

**Richiesto.** Schede più alte, immagini quadrate anziché rettangolari, icona sopra
il titolo più grande e centrata (invece che allineata a sinistra come il resto).

**Corretto in `home-swiss.css`**:
- Foto (e il segnaposto delle due card senza foto) passate da un'altezza fissa di
  150px a un rapporto **1:1** vero — quadrate a qualunque larghezza di colonna, non
  solo quella per cui 150px capitava a essere quadrato. Questo da solo rende le
  schede più alte, perché un riquadro quadrato a un quinto della riga è già più
  alto di 150px.
- Icona ingrandita (da 1.2-1.5rem a 1.9-3rem — stesso valore già documentato in
  `DESIGN.md` per il numero grande delle vecchie schede settore, riusato qui per
  un'icona invece che una cifra, non una misura nuova) e centrata orizzontalmente
  nella scheda, mentre titolo e testo restano allineati a sinistra come nel resto
  del sito.
- Spaziatura interna delle schede leggermente aumentata perché l'icona più grande
  e la foto più alta avessero un po' più di respiro attorno.

**Verifica.** Foglio di stile riletto dal server dopo la sincronizzazione: le
regole `aspect-ratio: 1 / 1` sulla foto e sul segnaposto, e `font-size: clamp(1.9rem,
3.4vw, 3rem)` più `justify-content: center` sull'icona, risultano tutte
effettivamente servite.

---

## 48. Second Hand spostata sotto Link Partners, e nuova sezione News & Approfondimenti

**Richiesto.** Spostare la fascia "Second Hand" sotto "Link Partners", e trasformarla
in una sezione a due colonne come da riferimento del cliente: a sinistra "Macchine
d'occasione", a destra "News & Approfondimenti" con anteprima degli ultimi 3
articoli.

**Colonna sinistra** ("Macchine d'occasione"): titolo, testo "Soluzioni selezionate,
disponibili in pronta consegna.", pulsante "Scopri le disponibilità" (stesso
componente pulsante già usato altrove sulla pagina, non uno nuovo), e la stessa foto
già usata per questa offerta. **Il conteggio macchine che c'era prima non c'è più**:
il riferimento del cliente non lo mostra su questo lato, quindi è stato tolto insieme
al resto della vecchia scheda invece di tenerlo come numero isolato.

**Colonna destra** ("News & Approfondimenti"): titolo, testo introduttivo,
pulsante "Scopri tutti gli articoli" verso la pagina InfoNews esistente, e
**un'anteprima live degli ultimi 3 articoli realmente pubblicati** (non finti): stesso
post type `articolo-seo` che la pagina InfoNews già elenca per intero — foto,
data, titolo e link "Leggi l'articolo" letti dal database a ogni caricamento, non
scritti a mano. Verificato che i tre articoli mostrati sul sito dal vivo corrispondono
esattamente ai tre più recenti nel database (21 luglio, 18 giugno, 4 giugno 2026).

**Una scelta di battitura diversa dal resto della pagina, voluta**: i titoli degli
articoli sono in maiuscolo/minuscolo naturale, non tutto maiuscolo come gli altri
titoli di scheda sulla pagina — sono frasi vere e proprie ("Come ridurre lo scarto...")
non etichette brevi, e il riferimento del cliente li mostra così. La *dimensione* del
carattere resta comunque quella già documentata in `DESIGN.md` per questo ruolo,
cambia solo maiuscolo/minuscolo.

**Verifica.** HTML dal vivo: la sezione compare nell'ordine corretto (dopo Link
Partners, prima della fascia di contatto), i tre articoli mostrati coincidono con
gli ultimi tre pubblicati nel database, foto reali caricate correttamente. CSS
riletto dal server dopo la sincronizzazione: il layout a due colonne e la griglia
delle tre anteprime risultano serviti; pagina 200 OK, nessun errore PHP.

---

## 49. Un solo marchio Gruppo Fabbri, e stavolta con il link

**Richiesto.** Togliere il marchio combinato "FABBRIGROUP CAVECO" dalla riga
partner, e mettere il link `https://www.gruppofabbri.com/` sull'altro marchio
Gruppo Fabbri rimasto.

**Contesto**: la migrazione aveva portato due marchi Fabbri (il combinato con
Caveco, e il logo del solo gruppo); in un intervento precedente entrambi erano
stati lasciati senza link perché non era chiaro quale dei due dovesse portarlo —
deciso ora dal cliente: si tiene solo il logo del gruppo, e quello porta il link.

**Corretto**: rimossa la cella col marchio combinato; l'altra cella (il logo del
solo Gruppo Fabbri) ora è un link cliccabile come tutti gli altri partner, verso
`https://www.gruppofabbri.com/`. Tolto anche il caso speciale nel codice che
disegnava le celle "Gruppo Fabbri" come testo statico invece che come link — non
serve più, ora che è rimasta una sola cella e si comporta come le altre.

**Verifica.** HTML dal vivo: zero occorrenze del file del marchio combinato
(`fabbri-caveco-partners.jpg`), e la cella del logo rimasto è un `<a href="https://
www.gruppofabbri.com/">`.

---

## 50. Il video dell'hero diventa una rotazione di foto macchine reali

**Richiesto.** Togliere il video in autoplay dall'hero e mettere al suo posto delle
foto di macchine che scorrono automaticamente — niente etichette, niente altro,
solo macchine.

**Non inventato da zero**: la pagina INTRO (`front-page.php`) fa già esattamente
questa cosa — una rotazione a dissolvenza di foto macchina, senza alt né didascalie,
tramite l'helper `samswiss_gate_machine_slides()` (foto vere, prese dalle schede
prodotto che hanno un'immagine in evidenza nella categoria macchine). Riusato qui lo
stesso helper e la stessa tecnica CSS (dissolvenza a `opacity`, un'animazione con
tanti fotogrammi quante sono le foto), ma con nomi di classe propri di questa pagina
invece di prendere in prestito quelli della pagina INTRO.

**Tolto insieme al video**: lo scudo trasparente che impediva i clic sull'iframe
(serviva solo per quello), la didascalia "SAM · Termosigillatrici da banco" (l'utente
ha chiesto esplicitamente "niente etichette"), e tutta la logica JavaScript che
forzava muto+autoplay del video YouTube tramite la sua API — non serve più a nulla,
tolta invece di lasciarla a vuoto.

**Un effetto collaterale corretto, non solo il video**: su tablet il video veniva
nascosto del tutto, perché la sua tipografia incorporata entrava in conflitto con il
pannello colorato accanto. Una foto vera non ha questo problema — quindi ora resta
visibile anche su tablet, impilata sotto il pannello invece di sparire.

**Verifica.** HTML dal vivo: zero occorrenze dell'iframe YouTube, sei foto macchina
reali nel markup con `animation-delay` scaglionato (0s, 5s, 10s... coerente col
numero di foto), CSS confermato dal server per la dissolvenza e per lo stop
dell'animazione quando l'utente ha richiesto "riduci animazioni" nel sistema.

---

## 51. I titoli delle card "soluzioni" centrati con le immagini

**Richiesto.** Nelle card di "Le nostre soluzioni" (punto 46-47), il titolo era
allineato a sinistra mentre l'icona sopra è centrata e la foto sotto è a piena
larghezza — centrare anche il titolo.

**Corretto**: aggiunto `text-align: center` al titolo della card, l'unico elemento
rimasto disallineato rispetto a icona e foto. Il testo descrittivo sotto resta
allineato a sinistra, come nel riferimento del cliente.

**Verifica.** CSS riletto dal server dopo la sincronizzazione: la regola `text-align:
center` sul titolo risulta servita.

---

## 52. Le foto della rotazione hero: via il padding, a piena cella

**Segnalato.** "Non ci sta con lo sfondo bianco, non voglio padding, mettile cover."
Il punto 50 aveva mostrato le foto intere (`object-fit: contain`) con un margine
interno, lasciando visibile lo sfondo bianco della cella intorno a ogni foto — un
bordo che leggeva come uno spazio non voluto, non come una cornice.

**Corretto**: tolto il padding, `object-fit` passato da `contain` a `cover` — ogni
foto riempie ora la cella per intero, a bordo a bordo, ritagliata quanto serve
invece di lasciare margini.

**Verifica.** Foglio di stile riletto dal server dopo la sincronizzazione: né
padding né `contain` risultano più nella regola, `object-fit: cover` confermato.

---

## 53. Pilota: via lo stile "linee nere", dentro card arrotondate e liquid glass

**Richiesto.** "Non voglio più lo stile intero del sito a linee nere, preferisco
usare cards magari un pelo arrotondate stile Apple, e che usi anche di più effetti
di liquid glass." Data la portata (tutto il sito, non solo questa pagina), concordato
con il cliente di procedere prima con un **pilota** su questa pagina
("Macchine confezionatrici") — si guarda, si approva, poi si estende al resto.

**Cosa cambia.** L'intero sistema visivo di questa pagina (`assets/css/
home-swiss.css`, riscritto per intero) passa da griglia a filo nero/campo rosso
pieno a un sistema di card fluttuanti in vetro smerigliato:
- **Sfondo**: non più bianco piatto, ma una trama di sfumature morbide verdi (il
  verde del brand) su un grigio chiaro alla Apple (`#f5f5f7`) — serve perché il
  vetro sfocato abbia qualcosa da rifrangere dietro di sé, altrimenti "vetro su
  bianco" non si vede.
- **Ogni sezione è una card** con angoli arrotondati (14-32px a seconda della
  card), sfondo semitrasparente, `backdrop-filter: blur + saturate`, bordo
  chiaro sottile ed ombra morbida multilivello — non più celle a contatto
  separate da una riga di 1px.
- **Tipografia**: passata dal font Archivo (grottesco, tutto maiuscolo,
  trackato) allo stack di sistema Apple (`-apple-system`), titoli in
  maiuscolo/minuscolo naturale invece che tutto maiuscolo.
- **Pulsanti**: non più rettangoli spigolosi, ma pillole (`border-radius: 999px`)
  con sfumatura verde e un filo di luce interna, sollevamento all'hover invece
  del cambio colore netto di prima.
- **Tolto**: l'effetto "foto in bianco e nero finché non ci passi sopra" (era
  specifico del sistema Swiss), i moltiplicatori di ampiezza e le regole del
  vecchio grid a righe nere ormai senza markup a cui applicarsi.

**L'effetto sul titolo dell'header**, richiesto a parte durante la stessa
lavorazione (un contorno che si disegna e poi si riempie, con un componente di
riferimento in React/GSAP fornito dal cliente): riportato in CSS puro senza alcuna
libreria — due copie reali dello stesso testo tradotto sovrapposte (un contorno
`-webkit-text-stroke` che si rivela da sinistra a destra, un riempimento pieno che
si rivela allo stesso modo con un ritardo), invece della singola copia divisa in
lettere che il componente originale prevedeva. **Una semplificazione dichiarata,
non silenziosa**: dividere il titolo in lettere via JavaScript avrebbe rotto
`hyphens: auto`, la correzione già fatta in precedenza apposta perché i titoli
tedeschi e russi lunghi vadano a capo bene — un'animazione unica per tutto il
titolo (non lettera per lettera) è il prezzo per non riaprire quel problema su 8
lingue. I colori dell'esempio (bianco su bianco sporco) sono stati mantenuti quasi
identici perché il pannello dell'hero, in questo nuovo stile, è comunque un campo
verde scuro — il contesto coincide.

**Cosa NON è ancora successo**: `DESIGN.md` descrive ancora il vecchio sistema
Swiss — non è stato riscritto, di proposito: si riscrive a fine pilota, dal sistema
davvero costruito, solo se il cliente approva l'estensione a tutto il sito (un
manuale scritto prima di sapere se il pilota piace difenderebbe un'intenzione,
non descriverebbe la realtà). Il controllo automatico di design ha segnalato colori
e un raggio d'angolo fuori da `DESIGN.md`: previsto e corretto, sono esattamente i
valori del nuovo sistema — non sono stati silenziati uno per uno perché l'intero
documento va comunque riscritto insieme, non a pezzi.

**Non verificato con uno screenshot**: Playwright resta non disponibile in
quest'ambiente (stesso limite già segnalato al punto 41) — verificato invece
rileggendo l'HTML e il CSS effettivamente serviti dal server dopo la
sincronizzazione, e controllando che la pagina risponda 200 senza errori PHP.

**Verifica.** HTML dal vivo: le tre nuove classi del titolo (contorno,
riempimento, testo per lettori di schermo) presenti col testo tradotto corretto;
CSS riletto dal server: `backdrop-filter`, `border-radius: var(--sw-radius-*)`,
lo sfondo a sfumature radiali e lo stack di font di sistema risultano tutti
effettivamente serviti.

---

## 54. Il pilota liquid glass: angoli troppo arrotondati

**Segnalato.** "Forse è troppo rotondo" — la prima versione del pilota (punto 53)
usava raggi da 14/22/32px sulle card e pulsanti a pillola intera (999px): troppo,
rispetto alla richiesta originale di "un pelo arrotondate stile Apple".

**Corretto**: raggi ridotti a 8/12/18px (stessa gerarchia piccola/media/grande,
solo più contenuta), e i pulsanti non sono più pillole intere ma rettangoli
leggermente smussati (10px) — coerente col resto delle card invece di essere
l'elemento più arrotondato della pagina.

**Verifica.** CSS riletto dal server dopo la sincronizzazione: i nuovi valori
8px/12px/18px/10px risultano effettivamente serviti.

---

## 55. Niente più angoli arrotondati: card quadrate

**Richiesto.** "Non mi piace arrotondato, tieni le schede quadrate" — dopo il primo
ammorbidimento (punto 54), il cliente ha chiarito che non vuole rotondità affatto,
non solo "meno".

**Corretto**: i quattro raggi del sistema (piccolo/medio/grande/pulsante) portati a
`0` — card, foto, pulsanti tutti a spigolo vivo. Tolto anche il distintivo
circolare dell'icona nella fascia di contatto (`border-radius: 50%`), l'unico
elemento rimasto rotondo per forma propria e non per il sistema di raggi — un
cerchio isolato in mezzo a card quadrate avrebbe stonato. Sistemata anche una
regola (`calc(var(--sw-radius-sm) - 6px)` sulle foto degli articoli) che con un
raggio a zero sarebbe diventata un valore negativo non valido in CSS.

**Cosa resta**: il resto del sistema Apple Liquid Glass (vetro smerigliato,
sfondo a sfumature, font di sistema, il titolo con l'effetto contorno+riempimento)
non è stato toccato — solo la squadratura degli angoli.

**Verifica.** CSS riletto dal server dopo la sincronizzazione: i quattro raggi
risultano serviti a `0`, nessun `border-radius: 50%` residuo nel file.

---

## 56. Via il bordino chiaro dai pulsanti

**Segnalato**, con screenshot: il pulsante "Contattaci ora" aveva un filo di bordo
bianco semitrasparente (parte del "vetro" del pulsante) che il cliente non vuole.

**Corretto**: tolto `border: 1px solid rgba(255,255,255,0.4)` dal componente
pulsante riusato in tutta la pagina (hero, second hand/news, fascia di contatto) —
un solo punto da correggere, perché è lo stesso pulsante ovunque. L'anello di
messa a fuoco da tastiera resta invariato (è un'ombra interna separata, non il
bordo tolto).

**Verifica.** CSS riletto dal server dopo la sincronizzazione: `border: 0`
confermato sulla regola del pulsante.

---

## 57. Il pulsante non era davvero "vetro"

**Segnalato.** "Ma lo vedo ancora, io voglio un pulsante in stile liquid glass" —
dopo il punto 56 il bordino era davvero sparito (verificato), ma il pulsante
restava un riempimento verde **pieno e opaco**: un gradiente a tinta unita, non
vetro smerigliato. Il cliente voleva l'effetto vetro sul pulsante stesso, non
solo sulle card intorno.

**Corretto**: il pulsante ora è davvero traslucido —
`background: linear-gradient(..., rgba verde 55%, rgba verde chiaro 40%)` invece
di colori pieni, più `backdrop-filter: blur(16px) saturate(180%)`. Rimasto
**verde** (non trasparente/bianco) di proposito: il pulsante si trova sia sui
pannelli verdi (hero, fascia di contatto) sia sulla card chiara di
Second Hand/News — una tinta verde traslucida resta leggibile con il testo
bianco in entrambi i casi, mentre un vetro trasparente/bianco sarebbe sparito
sulla card chiara.

**Verifica.** CSS riletto dal server dopo la sincronizzazione:
`backdrop-filter: blur(16px) saturate(180%)` e i colori `rgba` col canale alfa
confermati sulla regola del pulsante.

---

## 58. Ritirato il pilota "liquid glass": la pagina segue il mockup del cliente

**Richiesto.** Il cliente ha fornito la **fotografia di un mockup stampato
dell'intera pagina** e ha chiesto: "ispirati a sta foto, non voglio schede
ovunque, visualmente deve essere simile a questo (con i nostri colori
ovviamente)". Questo **ritira** il pilota Apple Liquid Glass dei punti 53-57:
non era la direzione giusta, e va sostituito, non ritoccato.

**Il nuovo impianto: fasce piene, non schede.** La pagina torna bianca e piatta;
il ritmo lo danno **bande a tutta larghezza**, non riquadri che fluttuano:
- Hero: campo verde (45%) a filo con la fotorotazione a tutta pagina (55%).
- Striscia dati: bianca, quattro colonne **centrate**, separate da filetti
  verticali sottili — non più quattro schede.
- "Le nostre soluzioni": **l'unico punto della pagina dove restano le schede**,
  perché è l'unico punto in cui il mockup le usa. Titolo di sezione centrato
  sopra un trattino verde, come nel riferimento.
- Partner: **banda scura a tutta larghezza** (verde-nero `#1e2418`) con i loghi
  su tessere bianche — nel mockup è la sezione che "stacca" a metà pagina.
- Macchine d'occasione + News: due colonne piatte, senza cornici.
- Fascia contatto finale: verde piena, come prima.

**Colori tradotti, non copiati.** Il mockup è in rosso (il vecchio colore del
marchio): tutto è stato riportato al verde attuale. Il pulsante scuro del mockup
è diventato un **verde profondo** (`#46602a`) invece che nero, perché il nero
sui pulsanti era già stato escluso dal cliente al punto 38 — stesso ruolo
visivo, dentro la famiglia di colori del sito. Su fondo bianco i pulsanti usano
invece il verde del marchio (convenzione del punto 38, invariata), e la seconda
azione più discreta è un pulsante a solo contorno.

**Novità di contenuto prese dal mockup**: la sezione partner cambia titolo da
"Link Partners" a "Tecnologie dei migliori partner" e acquista la frase di
introduzione del mockup; la scheda "Linee Complete" diventa quella scura in fondo
alla fila (impostata da un'etichetta nei dati, non da una regola CSS
"l'ultima" — così riordinare le schede non sposta per sbaglio l'evidenza).

**Una cosa del mockup NON costruita, di proposito**: il pulsante "Scopri tutti i
partner". Ho verificato: sull'installazione non esiste nessuna pagina "Partner" a
cui puntare, e un pulsante che non porta da nessuna parte è peggio di nessun
pulsante. Va creata la pagina prima di aggiungerlo.

**Cosa resta dei punti precedenti**: l'effetto contorno+riempimento sul titolo
dell'hero (punto 53) e la rotazione automatica delle foto macchina (punto 50)
sono stati mantenuti — non facevano parte di ciò che il cliente ha rifiutato.

**Verifica.** HTML dal vivo: due intestazioni di sezione centrate, la scheda
scura presente una sola volta, le tre varianti di pulsante (pieno su colore, verde
su bianco, contorno) tutte servite, i nuovi testi partner presenti. CSS riletto
dal server: **zero** `backdrop-filter` e **zero** sfumature di sfondo (il vetro è
davvero sparito, non solo nascosto); gli unici `border-radius` e `box-shadow`
rimasti sono `0` e l'anello di messa a fuoco da tastiera. Pagina 200, nessun
errore PHP.

**Non verificato con uno screenshot**: Playwright resta non installato in questo
ambiente (limite già segnalato ai punti 41 e 53), quindi la conferma è
sull'HTML/CSS realmente serviti, non su un riscontro visivo — vale la pena che il
cliente guardi la pagina.

---

## 59. La frase sotto "Tecnologie dei migliori partner" era illeggibile

**Segnalato.** "Si vede male sta scritta" — il testo introduttivo della banda
partner (punto 58) risultava a malapena visibile sullo sfondo scuro.

**Causa reale.** Non un colore dimenticato: era stato scritto apposta un colore
chiaro per quel testo (`rgba(255,255,255,.78)`), ma una regola più generica
del componente "titolo di sezione" condivisibile (`.sw-sectionhead > p`, usata
anche altrove per testi su sfondo bianco) aveva **una specificità leggermente
più alta** e vinceva lei, imponendo il grigio scuro pensato per lo sfondo bianco
(`--sw-ink-soft`) — grigio scuro su verde-nero quasi nero, illeggibile. Lo stesso
tipo di guasto già incontrato altre volte su questo sito: un pareggio di
specificità deciso da un dettaglio (qui, un selettore di tipo `p` in più), non
un colore sbagliato di per sé.

**Corretto** rendendo la regola del testo partner strutturalmente più specifica
(`.swiss-partners__head .swiss-partners__lede` invece della sola classe), così
il risultato non dipende più da quale regola è scritta più in basso nel file.

**Verifica.** CSS riletto dal server dopo la sincronizzazione: la nuova regola,
con la specificità più alta, risulta servita.

---

## 60. La foto di "Macchine d'occasione" ora è l'ultima macchina aggiunta

**Richiesto.** "Metti la foto dell'ultima macchina in occasione sempre come
copertina di quella scheda" — segue dalla domanda precedente su come aggiungere
una nuova macchina usata: chi la aggiunge deve vederne subito l'effetto qui,
senza bisogno di un intervento sul tema.

**Corretto**: la foto fissa (uno scatto generico da libreria) è stata sostituita
con una query reale sull'ultima macchina pubblicata nella categoria
"SECOND HAND" (per data, la più recente prima), presa dalla sua immagine in
evidenza — la stessa che si carica nella scheda dell'articolo. **Automatico da
qui in avanti**: aggiungere una nuova macchina usata in Articoli → Aggiungi
nuovo, categoria "SECOND HAND", con una foto in evidenza, la rende
immediatamente la copertina qui — nessuna modifica al tema necessaria, come
descritto nella risposta precedente.

**Non lasciato senza rete**: se in futuro l'ultima macchina aggiunta non avesse
ancora una foto in evidenza, la sezione torna alla vecchia foto fissa invece di
restare vuota — verificato che questo scenario è già gestito, non solo quello
"felice".

**Verifica.** HTML dal vivo: la foto mostrata ora è quella reale della macchina
"Alba" (l'unica machina Second Hand pubblicata con foto sul sito al momento),
non più lo scatto generico fisso; pagina 200 OK, nessun errore PHP.

---

## 61. La foto di "Macchine d'occasione" tagliava male la macchina

**Segnalato**, con screenshot: la foto della macchina "Alba" (mostrata dal punto
60) risultava tagliata in modo brutto.

**Verificato prima di correggere, non dato per scontato.** Playwright resta
inutilizzabile, ma **Chrome è risultato disponibile in locale** per screenshot
reali (`/Applications/Google Chrome.app/.../Google Chrome --headless=new
--screenshot`) — usato per la prima volta in questo progetto per una verifica
visiva vera, non solo su HTML/CSS serviti. Prima di correggere alla cieca, ho
misurato **a livello di pixel** (con Python/Pillow, cercando il contorno di
debug che avevo aggiunto temporaneamente) che il riquadro della foto era già
esattamente della dimensione prevista (~451×249px a 1400px di larghezza
finestra) — non era un problema di misura o di CSS che non si applicava.

**Causa reale.** La foto della macchina Alba (uno scatto da catalogo, con la
macchina piccola e non centrata dentro molto sfondo bianco) veniva forzata con
`object-fit: cover` dentro un riquadro largo e basso: per riempirlo tutto,
il taglio toglieva una fetta sopra e sotto la foto, tagliando dentro la
macchina invece che nello sfondo bianco intorno.

**Corretto**: passato da `cover` a `contain` — stessa scelta già fatta altrove
sul sito per le foto prodotto (vedi la nota sulle foto Sorma, mesi fa): la
macchina resta sempre intera, e lo sfondo bianco della foto si fonde con
quello della pagina invece di lasciare un taglio visibile.

**Verifica.** Screenshot reale (non solo HTML/CSS) ritagliato e ricontrollato:
la macchina Alba appare per intero, senza tagli.

---

## 62. Un vuoto enorme sopra la foto di "Macchine d'occasione"

**Segnalato**, con screenshot: sotto il pulsante "Scopri le disponibilità" c'era
un grande spazio bianco vuoto prima che iniziasse la foto della macchina.

**Causa reale.** La colonna "Macchine d'occasione" ha meno contenuto (titolo,
testo, pulsante) della colonna "News & Approfondimenti" accanto (che ha anche
tre anteprime articolo): essendo nella stessa riga della griglia, le due
colonne vengono allungate alla stessa altezza — quella più alta. La foto aveva
`margin-top: auto`, che la spingeva in fondo a riempire tutto lo spazio
avanzato, invece di seguire semplicemente il pulsante.

**Corretto**: tolto `margin-top: auto` — la foto ora segue il pulsante subito
dopo, e lo spazio che avanza (se c'è) resta sotto la foto invece che sopra,
che è la lettura naturale.

**Verifica.** Misurato a livello di pixel sullo screenshot reale: il vuoto tra
la fine del pulsante e l'inizio della macchina nella foto è sceso a circa 60px
(in gran parte il margine bianco della foto stessa, non un problema di
impaginazione), contro il vuoto molto più ampio di prima.

---

## 63. L'ultima scheda "Le nostre soluzioni": da "Linee Complete" a "Imballaggi e Consumabili"

**Richiesto.** "Cambia LINEE COMPLETE e metti imballaggi e consumabili" — questo
corrisponde all'annotazione scritta a mano sulla foto di riferimento del punto
58 ("IMBALLAGGI E ↑ CONSUMABILI", con una freccia proprio verso quella scheda
scura): non era una nota generica, era la richiesta di contenuto per quella
scheda specifica, letta solo ora.

**Cambiato** nella scheda scura di chiusura della fila (che resta scura, resta
l'ultima — cambia solo cosa rappresenta):
- Titolo: "Linee Complete" → "Imballaggi e Consumabili".
- Icona: da un pezzo di puzzle (integrazione linee) a una scatola aperta,
  diversa sia da quella di "Confezionamento" (scatola chiusa) sia da quella di
  "Fine Linea e Pallettizzazione" (cubi impilati) — nessuna icona duplicata
  nella fila.
- Testo: dalla frase su "linee complete pronte all'uso" a una sul vero
  contenuto di questa categoria — imballaggi alimentari, monouso, materiali di
  consumo.
- **Foto reale**, non presa a caso: la categoria prodotto "Imballaggi e
  Monouso" esiste davvero sul sito (130 prodotti) ma non aveva un'immagine di
  copertina propria; presa la foto di un prodotto reale della categoria
  (contenitore quadrato) invece di lasciare un segnaposto o inventare
  un'immagine.
- **Link reale**: non più verso la pagina Sorma Group (che riguardava le linee
  complete), ma verso l'archivio vero della categoria "Imballaggi e Monouso" —
  usando lo stesso meccanismo (slug prima, ID di riserva poi) già usato altrove
  nel tema per restare valido anche su un'altra installazione.

**Verifica.** HTML dal vivo: titolo, icona, foto e URL della scheda risultano
tutti quelli nuovi; pagina 200 OK, nessun errore PHP.

---

## 64. Tre schede "Le nostre soluzioni" collegate al posto sbagliato (o a niente)

**Segnalato.** "Confezionamento, Movimentazione e Automazione e Fine Linea e
Pallettizzazione non sono collegate a pagine, si dovrebbero vedere le macchine
giuste" — con un avviso onesto da parte del cliente stesso: "non so se però
troverai la categoria giusta".

**"Confezionamento" era davvero rotto — trovato, non presunto.** Il link
puntava alla categoria "macchine confezionatrici", che ho controllato
direttamente: contiene **solo articoli del blog** (`articolo-seo`), **zero
macchine vere**. Chi cliccava non vedeva mai una macchina. Corretto verso
"PACKAGING LINES" — la vera categoria del catalogo con 55 macchine pubblicate
(termosigillatrici, confezionatrici sottovuoto, avvolgitrici) — verificata
aprendo l'archivio e controllando che risponda 200.

**"Movimentazione e Automazione" e "Fine Linea e Pallettizzazione": cercato a
fondo, non solo nei titoli.** Il catalogo SAM è organizzato per settore
alimentare (Ortofrutta, Caseario, Carne&Pesce...), non per fase del processo:
nessuna categoria "movimentazione" o "pallettizzazione" esiste. Cercato anche
nel **testo** di tutti i 342 articoli macchina, non solo nei titoli:
- "Pallettizzazione": **zero risultati**, in titoli o descrizioni. L'unico
  posto sul sito che ne parla è la sezione dedicata della pagina Sorma Group —
  ma è solo testo, senza nemmeno una foto (verificato al punto 46).
- "Movimentazione"/"nastro": **6 macchine reali** la nominano nella
  descrizione (MX AS2 DYNAMIC, GWX 270V PLUS, GWX AS2 PLUS, SAP L/A/PX2 PLUS)
  come componente (un nastro trasportatore), non come categoria propria.

**Deciso col cliente**, presentando questi risultati invece di indovinare:
- **Movimentazione e Automazione** → collegata alla pagina di ricerca del sito
  filtrata su "movimentazione" (`/?s=movimentazione`), che mostra davvero
  quelle 6 macchine reali — verificato che la pagina le elenca tutte e sei.
  Aggiunta anche una foto reale (una di quelle macchine, prima assente).
- **Fine Linea e Pallettizzazione** → resta collegata alla pagina Sorma Group
  (`#fine-linea`), perché **resta l'unico posto sul sito che ne parla
  davvero**, anche senza foto — decisione esplicita del cliente, non lasciata
  così per pigrizia.

**Verifica.** HTML dal vivo: le tre schede puntano ora rispettivamente a
`/category/packaging-lines/` (200 OK), `/?s=movimentazione` (con le sei
macchine reali confermate nel markup della pagina), e resta
`/sorma-group/#fine-linea` per l'ultima. Pagina 200 OK, nessun errore PHP.

---

## 65. La foto del capannone nella striscia dati, più grande

**Richiesto.** Ingrandire la foto aerea della sede SAM (la quarta cella della
striscia dati "1989 / Svizzera / Soluzioni complete / [foto]") — nel nuovo
impianto a fasce piatte (punto 58) era limitata a soli 96px di altezza
massima, molto più piccola di prima.

**Corretto**: l'altezza massima è passata da un valore fisso di 96px a
`clamp(100px, 10vw, 150px)` — cresce con la larghezza della pagina fino a
150px, restando comunque contenuta su schermi piccoli.

**Verifica.** CSS riletto dal server dopo la sincronizzazione: il nuovo valore
risulta servito.

---

## 66. Il titolo delle schede soluzioni andava a capo tagliando la parola

**Richiesto.** "Fai in modo che non vada a capo il titolo tagliando la
parola" — i titoli più lunghi delle schede "Le nostre soluzioni"
("Movimentazione e Automazione", "Fine Linea e Pallettizzazione", "Imballaggi
e Consumabili", tutti aggiunti/rinominati di recente ai punti 63-64) non
stanno su una riga sola in un quinto della fila, e andavano a capo tagliando
la parola invece di interrompersi in un punto leggibile.

**Corretto**: titolo bloccato su una riga sola (`white-space: nowrap`), con
`text-overflow: ellipsis` per tagliare in modo pulito (con "…") quello che non
entra, invece di andare a capo a metà parola. Serviva anche rendere lo `span`
del titolo un blocco con larghezza propria (`display:block; width:100%`),
perché altrimenti è uno span in linea senza un bordo su cui calcolare il
taglio.

**Non verificato con uno screenshot**: la sessione ha esaurito il limite di
immagini visualizzabili (anche un ritaglio molto piccolo viene rifiutato) —
verificato invece che la regola CSS sia effettivamente servita dal server; la
tecnica stessa (`white-space:nowrap` + `text-overflow:ellipsis`) è standard e
affidabile, ma vale la pena un tuo controllo visivo diretto.

**Verifica.** CSS riletto dal server dopo la sincronizzazione: `white-space:
nowrap`, `overflow: hidden` e `text-overflow: ellipsis` risultano tutti
effettivamente serviti sulla regola del titolo.

---

## 67. La pagina Sorma Group, dopo il nuovo impianto della home

**Segnalato.** "La pagina sorma-group/#fine-linea ora è davvero br[utta],
guarda il design basandoti sulla home."

**Causa reale, trovata nel codice** (senza poter verificare con uno
screenshot — la sessione ha esaurito il limite di immagini visualizzabili).
La pagina Sorma Group condivide gli stessi **token CSS** (`--sw-red`,
`--sw-ink`, `--sw-font`...) e la stessa **classe di titolo condivisa**
(`.sw-display`) della pagina principale — quindi quando al punto 58 ho tolto
il maiuscolo da `.sw-display` per la nuova impaginazione a fasce, **anche i
titoli di Sorma Group sono diventati minuscoli di riflesso**, senza che
nessuno lo decidesse per questa pagina: le didascalie sopra ogni titolo
(01 · Pesatrici, 02 · Retinatrici...) sono rimaste maiuscole perché usano
un'altra classe (`.sw-label`), creando un contrasto stonato fra didascalia e
titolo.

**Corretto**: ridato ai tre titoli di questa pagina (hero, sezioni, chiusura)
il loro maiuscolo e la loro spaziatura propri, indipendenti dalla classe
condivisa — così la voce dichiarativa di questa pagina non si sposta più
insieme a modifiche pensate per un'altra pagina.

**Una domanda più grande, non risolta qui.** Il resto dell'impianto di questa
pagina (banda rossa/verde piena per l'hero, menu interno con divisori a filo
sottile, sezioni separate da rettangolo di 1px) resta quello **vecchio**
sistema Swiss — diverso dal nuovo impianto a fasce piatte della pagina
principale (punto 58). Colori e font ora coincidono per via dei token
condivisi, ma la struttura no. Portare anche questa pagina all'impianto nuovo
sarebbe un lavoro di riprogettazione vero e proprio (paragonabile a quanto
fatto per la home), non una correzione — da confermare separatamente prima di
farlo, non presunto qui.

**Verifica.** CSS riletto dal server dopo la sincronizzazione: il maiuscolo
risulta ripristinato sui tre titoli; pagina 200 OK, nessun errore PHP. **Non
verificato con uno screenshot** per il limite di immagini di questa sessione —
vale la pena un tuo controllo visivo diretto.

---

## 68. Sorma Group riportata all'impianto della home — e un vero bug trovato leggendo il codice

**Richiesto.** "Sì, voglio che lo fai" — confermato di portare tutta la pagina
Sorma Group all'impianto a fasce piatte della pagina principale (punto 58),
non solo i titoli sistemati al punto 67.

**Trovato leggendo il codice, non solo "vecchio stile": era davvero rotto.**
Questa pagina usava ancora due variabili di colore/spaziatura,
`var(--sw-rule)` e `var(--sw-gap)`, che **non esistono più** da quando ho
riscritto l'impianto della home al punto 58 — sostituite lì da `--sw-line` e
da spaziature dirette. Una variabile CSS non definita rende la proprietà che
la usa **non valida**, non "usa il vecchio valore": questo significa che il
divisorio a filo sottile fra le righe foto/testo e lo spazio fra le due metà
si erano già ridotti silenziosamente a **zero**, indipendentemente da
qualunque discorso di coerenza estetica con la home.

**Riscritto tutto il foglio di stile** (`sorma-swiss.css`), stessa logica del
punto 58:
- Via la tecnica "sfondo colorato come filo di divisione fra le celle di una
  griglia" (rotta, come sopra) — sostituita con spazio vero fra foto e testo,
  e un filo sottile (`--sw-line`, lo stesso token della home) solo dove serve
  davvero un confine tra un capitolo e l'altro.
- Il menu interno di navigazione (Pesatrici / Retinatrici / Fine linea /
  Linee complete): da barra con celle a riquadro pieno a semplice riga di
  link piatti, coerente con lo stile della home.
- **I pulsanti**: non più un sistema a parte (`.sorma-btn`) ma lo **stesso
  identico componente** della home (`.swiss-cta__btn` + varianti
  `--onpaper`/`--ghost`) — aggiornato sia il CSS che il markup della pagina,
  così le due pagine garantiscono lo stesso pulsante pixel per pixel invece di
  due sistemi solo somiglianti.
- **La banda di chiusura** (Consulenza, Progettazione, Fornitura...): passata
  da carta bianca a **banda scura piena** (`--sw-band`), lo stesso trattamento
  della banda Partner della home — la pagina ora chiude con la stessa "ancora"
  visiva forte.
- **Lasciato intenzionalmente invariato**: la foto sempre `contain` (mai
  `cover`) su ogni macchina — è la regola più importante di questa pagina,
  scritta apposta perché una versione precedente aveva tagliato le macchine a
  metà, ed è rimasta intoccata in questa riscrittura.

**Verifica.** HTML dal vivo: zero classi `sorma-btn` residue, tutti i pulsanti
ora `swiss-cta__btn` con le varianti giuste (7 "ghost" per i video, 10
"onpaper" per le richieste info, 1 semplice per l'hero, 1 "big" per la
chiusura); CSS riletto dal server: nessun uso reale di `var(--sw-rule)` o
`var(--sw-gap)` rimasto (solo nei commenti che spiegano il bug, non nel
codice funzionante); pagina 200 OK, nessun errore PHP. **Non verificato con
uno screenshot** per lo stesso limite di immagini di questa sessione — vale
particolarmente la pena un tuo controllo visivo diretto qui, dato che è una
riprogettazione intera.

---

## 69. L'archivio di categoria (es. Ortofrutta): via il pannello nero rimasto

**Segnalato.** "In .../category/packaging-lines/ortofrutta/ c'è ancora lo
sfondo nero che avevamo detto di togliere."

**Non era la sfumatura sulla foto** (quella, documentata al punto 37, resta
apposta: è la tecnica che rende leggibile il testo bianco sopra una fotografia,
non uno sfondo di sezione). Era un **secondo strato**, sopra quella sfumatura:
un pannello quasi del tutto opaco (`rgba(17,17,17,0.9)`, il 90%) dietro il
testo introduttivo ("SAM SA Automatic Machine Systems..."), tanto scuro che la
fotografia sotto non si vedeva comunque mai — di fatto un secondo sfondo nero,
non previsto dal punto 37 perché non era stato notato separatamente allora.

**Corretto**: il pannello passa da nero quasi pieno a **bianco** (`rgba(255,
255, 255, 0.94)`), come ogni altra sezione già convertita al punto 37. Il
testo dentro (il titolo "SAM SA Automatic Machine Systems" e il paragrafo)
passa da bianco a inchiostro scuro — **trovato e corretto prima che diventasse
invisibile**, verificando ogni regola con un colore diretto su quell'elemento,
non solo il pannello: esattamente il tipo di guasto già capitato altre volte
su questo sito (un colore scritto direttamente su un elemento non segue il
contenitore che cambia intorno).

**Verifica.** CSS riletto dal server dopo la sincronizzazione: pannello
bianco, titolo e paragrafo in inchiostro scuro, tutti confermati; pagina 200
OK, nessun errore PHP.

---

## 70. Archivio di categoria: riga nera tra i due pannelli dell'hero + titolo che spezza l'ultima lettera

**Segnalato.** Screenshot: una sottile riga nera verticale tra il pannello
verde e quello chiaro dell'hero ("sta linea nera non mi piace"); su un'altra
categoria, il titolo "ORTOFRUTTA" andava a capo tagliando la parola, con la
sola "A" isolata su una seconda riga ("non fare andare a capo la A").

**Riga nera — causa reale.** `.samswiss-arch-hero__grid` aveva `gap:
var(--sw-rule)` e `background: var(--sw-ink)` sul contenitore. In questo
foglio (`site-swiss.css`, mondo `body.samswiss-swiss-world`, diverso da
`home-swiss.css`) `--sw-rule` è definita ed è **1px** — non è il bug delle
variabili sparite del punto 68, qui la variabile esiste davvero. Quell'1px di
gap lasciava intravedere lo sfondo scuro del contenitore sotto: esattamente la
riga nera segnalata. Corretto con `gap: 0` e rimosso lo sfondo scuro ora
inutile sul contenitore.

**Titolo che spezza la parola — causa reale.** `.samswiss-arch-hero__title`
aveva `max-width: 10ch` insieme a `overflow-wrap: break-word`: per un titolo
di esattamente 10 lettere come "ORTOFRUTTA", la larghezza calcolata risultava
appena insufficiente e la regola di spezzatura forzata dell'ultima lettera su
una riga a sé. Corretto allargando a `14ch` e disattivando la spezzatura
dentro-parola (`overflow-wrap: normal; word-break: keep-all`): ora il titolo
può andare a capo tra parole diverse, ma mai a metà di una singola parola.

**Verifica.** CSS riletto dal server dopo la sincronizzazione: `gap: 0` senza
sfondo residuo sulla griglia, `max-width: 14ch` con `word-break: keep-all`
confermati; pagina categoria 200 OK, nessun errore PHP. **Non verificato con
screenshot** per il limite di immagini di questa sessione — utile un tuo
controllo visivo diretto.

---

## 71. Chi Siamo: contenuto tutto spostato a sinistra, con vuoto enorme a destra

**Segnalato.** Screenshot della pagina Chi Siamo: titolo e foto quasi
centrati, ma i paragrafi di testo incollati al bordo sinistro con un grande
spazio vuoto a destra ("centra i contenuti in mezzo alla pagina per il chi
siamo").

**Causa.** La regola condivisa per tutte le pagine editoriali generiche
(`page.php`, usata anche da Termini e Condizioni) limita deliberatamente
paragrafi, liste, citazioni e la foto a una larghezza di lettura di 72
caratteri (`max-width: 72ch`) — scelta corretta per non far diventare le righe
troppo lunghe da leggere — ma **senza centrare** quel blocco più stretto
dentro il contenitore da 1440px: restava ancorato al bordo sinistro. Su una
pagina con solo testo e un'immagine, senza nulla a bilanciare a destra, il
risultato visivo è un grosso vuoto.

**Corretto solo per Chi Siamo** (`body.page-id-229`), non sulla regola
condivisa: aggiunto `margin-inline: auto` a paragrafi/liste/citazioni/foto
solo su questa pagina, così il blocco di testo resta stretto per la
leggibilità ma centrato nella pagina invece che ancorato a sinistra. Termini e
Condizioni e ogni altra pagina editoriale mantengono il comportamento
precedente, non toccato.

**Verifica.** CSS riletto dal server dopo la sincronizzazione: la regola
`body.page-id-229...{ margin-inline: auto }` presente e scoped correttamente;
pagina 200 OK, nessun errore PHP. **Non verificato con screenshot** per il
limite di immagini di questa sessione.

---

## 72. Chi Siamo: anche il titolo era rimasto a sinistra, e testo troppo stretto

**Segnalato.** "Non hai centrato il titolo però S.A.M. SA Sistemi Automatici
Macchine" — il punto 71 aveva centrato solo il corpo del testo, non il titolo
in cima, che condivide la stessa regola di ancoraggio a sinistra (`text-align:
left`, nessun margine automatico) di tutte le pagine editoriali. Poi: "rendi
più wide il testo di quella pagina."

**Corretto**, sempre scoped a `body.page-id-229` (non sulla regola condivisa):
- Il titolo `.samswiss-page-title` ora ha `margin-inline: auto` e `text-align:
  center`, quindi centrato in pagina come il resto del contenuto.
- La larghezza di lettura di paragrafi/liste/citazioni/foto è passata da 72 a
  **100 caratteri** (`max-width: 100ch`), su richiesta esplicita di un testo
  più largo.

**Verifica.** CSS riletto dal server dopo la sincronizzazione: titolo centrato
e `max-width: 100ch` confermati; pagina 200 OK, nessun errore PHP. **Non
verificato con screenshot** per il limite di immagini di questa sessione —
utile un tuo controllo visivo diretto qui.

---

## 73. Chi Siamo: il titolo giusto da centrare era un altro

**Segnalato.** Screenshot: "vedi il titolo non è ancora al centro" — il punto
72 aveva centrato l'H1 verde in cima ("Chi Siamo"), ma il titolo di cui
parlava l'utente è un elemento diverso: l'**H2 dentro il contenuto**, "S.A.M.
SA Sistemi Automatici Macchine", che non ha un `max-width` (riempie tutta la
larghezza del contenitore) e il suo testo restava comunque allineato a
sinistra dentro quel riquadro pieno.

**Corretto**, sempre scoped a `body.page-id-229`: aggiunto `text-align:
center` a `.samswiss-page-content h2` solo su questa pagina.

**Verifica.** Stavolta con screenshot reale (Chrome headless, funzionante di
nuovo in questa sessione): titolo H2 confermato centrato in pagina, foto e
paragrafo sotto restano centrati come al punto 71-72.

---

## 74. Scheda "Fine Linea e Pallettizzazione": foto vera al posto del placeholder

**Richiesto.** L'utente ha condiviso una foto di una linea di smistamento con
cassette blu e pomodori, chiedendo di usarla per la scheda "Fine Linea e
Pallettizzazione" nella sezione "Le nostre soluzioni" (finora l'unica delle
cinque schede senza foto reale, con placeholder "Foto in arrivo").

**Non potendo salvare il file incollato in chat** (arriva come immagine
visibile, non come file su disco raggiungibile), ho cercato prima nella
libreria media del sito, poi tra le foto già spedite col tema in
`assets/img/sorma/`: **`image013.png`** è esattamente la stessa foto — già in
uso sulla pagina Sorma Group per la sezione "pomodori a grappolo". Riusata da
lì invece di richiederla di nuovo.

**Corretto** in `macchine-confezionatrici.php`: aggiunta `'theme' =>
'assets/img/sorma/image013.png'` alla scheda, con testo alternativo dedicato.
Aggiornato anche un commento superiore ormai vecchio, che parlava ancora di
"due schede senza foto reale" da prima del punto 64 (quando Movimentazione e
Automazione aveva già ricevuto la sua).

**Intoppo trovato e risolto durante la verifica**: la prima sincronizzazione
non aveva effettivamente copiato il file modificato in Docker (mai capito il
motivo esatto — possibile race sulla mtime), e il sito continuava a mostrare
il placeholder. Scoperto confrontando i timestamp tra sorgente e cartella
servita da Docker, non assumendo che "sync completato" volesse dire "file
aggiornato". Rieseguito `sync.py --once`: timestamp e dimensione ora
identici, foto confermata nell'HTML e con uno screenshot reale.

---

## 75. Titolo hero "Soluzioni per il confezionamento industriale": andava a capo tagliando la parola, poi troppe righe

**Segnalato.** "Soluzioni per il confezionamento industriale è ancora a capo
confe-zionamento, io voglio che stia tutto su due righe senza mandare a capo
una parola."

**Causa.** Il titolo hero della pagina Macchine Confezionatrici usava
deliberatamente `hyphens: auto` (documentato nel codice) per evitare che un
font molto grande tagliasse "CONFEZIONAMENTO" a metà senza alcun segno —
in cambio, il browser lo spezzava CON un trattino a una sillaba valida
("confe-zionamento"), esattamente ciò che il cliente non vuole: nessuna
parola divisa, con o senza trattino.

**Corretto**: tolto `hyphens: auto` (ora `hyphens: none`), e sovrascritto
`overflow-wrap: break-word` (ereditato da `.sw-display`) con `normal` sullo
stesso elemento, così una parola intera va sempre e solo per intero a capo.
Per far sì che il risultato fosse comunque **due righe** come richiesto (non
tre, come il primo tentativo con un font leggermente più piccolo aveva
prodotto), il font del titolo è stato ridotto ulteriormente: da `clamp(1.7rem,
4vw/8cqw, 3.4rem)` a `clamp(1.3rem, 2.9vw/5.8cqw, 2.5rem)`.

**Compromesso da tenere presente**: la ragione originale di `hyphens: auto`
era anche coprire parole composte lunghe in tedesco/russo che potrebbero non
starci nemmeno spezzate a capo. Non toccato/verificato in questa sessione
perché non segnalato — da tenere d'occhio se un domani si nota un titolo
straripante in un'altra lingua.

**Verifica.** Screenshot reale: "SOLUZIONI PER IL" / "CONFEZIONAMENTO
INDUSTRIALE", esattamente due righe, nessuna parola tagliata o spezzata da
trattino.

---

## 84. Traduzioni sparite dalla home: due problemi distinti, entrambi risolti

**Segnalato.** "Controlla perché le traduzioni non vanno più nella home",
seguito da "stranamente nelle altre lingue spariscono le cose sotto
soluzioni nel header anche in responsive, in realtà c'è tutto il vecchio
menu header." Due bug reali e distinti, non uno solo.

### A. Il menu, in ogni lingua tranne l'italiano, mostrava ancora la vecchia struttura

**Causa.** WPML non filtra le voci di un menu condiviso in base a chi ha una
traduzione — tiene proprio un **menu separato per lingua** (verificato: il
menu italiano è il termine 33, l'inglese è il termine 1256, il francese 1257,
e così per le altre 5), ciascuno con il proprio piccolo elenco di voci. Ogni
voce aggiunta con wp-cli in questa sessione (Soluzioni, Ortofrutta nella sua
forma attuale con Sorma Group, Macchine d'Occasione) era finita solo nel menu
italiano — invisibile in ogni altra lingua, da cui "sparisce tutto sotto
Soluzioni, c'è il vecchio menu".

**Corretto** con un meccanismo nel tema (`inc/menu-i18n-fix.php`) che, per
ogni lingua diversa dall'italiano, aggiunge le voci mancanti — già create
come voci di menu reali con titolo tradotto, semplicemente non raggiungibili
dal meccanismo di WPML — rimettendole nell'ordine giusto.

**Un incidente durante la correzione, individuato e risolto subito**: un
tentativo intermedio di assegnare quelle voci al "menu" della lingua giusta
ha invece finito per legarle tutte al menu italiano, che per qualche minuto
ha mostrato un miscuglio di titoli in tutte le lingue insieme (Lösungen,
Megoldások, Solutions, SOLUZIONI...). Notato subito verificando il sito in
italiano (non solo nelle altre lingue), corretto rimuovendo quel legame
sbagliato, e ri-verificato che l'italiano fosse tornato esattamente com'era.

**Due voci non sono state aggiunte nelle altre lingue**, di proposito: "Sorma
Group" e "Fine Linea e Pallettizzazione". La pagina Sorma Group non è mai
stata tradotta in nessuna lingua (verificato, non assunto), e visitarla in
un'altra lingua oggi non mostra nemmeno l'italiano come ripiego: rimanda alla
home. Serve prima una traduzione vera di quella pagina.

### B. Il testo della pagina non cambiava lingua

**Causa.** Il titolo, le schede "Le nostre soluzioni" e il resto del testo di
questa pagina sono stati riscritti da zero in questa sessione (la nuova
impaginazione a fasce, punto 58 in poi). Nessuna di quelle nuove frasi era
mai stata registrata nelle traduzioni WPML — il file `inc/wpml-translations.php`
conteneva ancora le frasi *vecchie*, di prima della riprogettazione, quindi
cambiando lingua il testo restava in italiano.

**Corretto**: aggiunte a `inc/wpml-translations.php` le 39 frasi mancanti,
tradotte in tutte e 7 le lingue (EN, FR, DE, HU, RO, RU, SK) — riutilizzando
dove il concetto si ripete le stesse traduzioni già scritte per le voci di
menu (punto 79/83), così la stessa idea si legge identica nel menu e nella
scheda. Il meccanismo che registra queste traduzioni in WPML (`inc/wpml-seed.php`)
si attiva da solo al primo caricamento pagina dopo la modifica — non serve
alcun intervento manuale oltre a scrivere le frasi nel file.

**Verifica.** Tutte e 7 le lingue controllate sul sito dal vivo: titolo,
schede soluzioni, dati aziendali, sezione partner, macchine d'occasione,
news e CTA finale — tutti confermati nella lingua giusta. L'unico "mancante"
nei controlli era solo la codifica HTML dell'apostrofo (es. "l'emballage"
salvato come "l&#8217;emballage" nel sorgente pagina), non un problema reale.

---

## 76. Via la pagina Intro: si entra direttamente su Macchine Confezionatrici

**Richiesto.** "Non voglio più la pagina intro, quando entri sul sito entri
direttamente su .../sam-sa-packaging-lines/ (che tra l'altro rinomina home)."
Confermato via domanda di chiarimento: sì, rinominare anche la voce di menu
in "Home".

**Cosa c'era prima.** Il sito aveva una pagina "Intro" separata (pagina 13,
`front-page.php`, chiamata nel codice "INTRO gateway"), impostata come home
page di WordPress, con un pulsante pillola "INTRO" nel menu che ci riportava.
"Macchine confezionatrici" (pagina 203) era una voce di menu distinta.

**Perché non un semplice cambio di "pagina iniziale" in WordPress.**
L'approccio ovvio — impostare `page_on_front` sulla pagina 203 — avrebbe
prodotto l'opposto di quanto chiesto: WordPress reindirizza automaticamente
l'URL proprio di una pagina impostata come home verso la radice del sito (per
evitare contenuto duplicato), quindi visitare `/sam-sa-packaging-lines/`
sarebbe finito rimbalzato su `/samswiss/`, non il contrario. Invece: lasciata
`page_on_front` invariata (pagina 13), e aggiunto un redirect 301 che
intercetta qualunque richiesta alla pagina iniziale e la manda su Macchine
Confezionatrici. Così ogni punto del sito che già rimbalzava genericamente
"alla home" (pagine 404, ricerche senza risultati, il redirect legacy della
categoria — tutti riferimenti a `home_url('/')` già esistenti nel codice)
ora finisce coerentemente sulla stessa pagina, senza dover toccare ciascuno
di questi punti uno per uno.

**Fatto**:
- Nuovo file `inc/front-page-redirect.php`: un redirect 301 su
  `template_redirect` che, quando la richiesta è per la pagina iniziale,
  manda al permalink (consapevole WPML) della pagina 203.
- Tolto il pulsante "INTRO" dal menu desktop in `header.php` (nessuna
  destinazione separata a cui puntare, ora che la pagina Intro non è più un
  punto d'ingresso).
- Rinominata la voce di menu "Macchine confezionatrici" in **"Home"**
  (modifica di contenuto via `wp-cli` sul database del sito, non sul tema —
  il titolo della pagina resta "Macchine confezionatrici" internamente, come
  richiesto).

**Verifica.** `curl -I` sulla root: `301` con `Location:
.../sam-sa-packaging-lines/`; stesso redirect anche accedendo alla vecchia
pagina Intro direttamente per ID; la pagina di destinazione resta `200`.
Screenshot reale: nessuna pillola "INTRO", voce di menu "HOME" evidenziata
come attiva, contenuto di Macchine Confezionatrici mostrato subito
sull'indirizzo del sito.

---

## 77. Anche l'indirizzo deve diventare solo /samswiss/, non lo slug lungo

**Segnalato.** "Anche lo slug deve cambiare, dovrebbe essere solo
/samswiss/" — il punto 76 faceva entrare direttamente sulla pagina giusta, ma
l'indirizzo nella barra restava quello lungo (`.../sam-sa-packaging-lines/`).
Il cliente vuole che compaia solo `/samswiss/`.

**Questo capovolge la scelta tecnica del punto 76.** Lì avevo scartato
l'opzione ovvia — impostare questa pagina come home page nativa di WordPress
— perché produce esattamente il comportamento opposto (l'indirizzo proprio
della pagina rimbalza verso la radice, non il contrario). Ma è proprio quel
comportamento che serve ora: il cliente vuole vedere `/samswiss/` in barra,
non il percorso lungo. Tolto quindi il redirect su misura del punto 76
(`inc/front-page-redirect.php`, cancellato insieme al suo riferimento in
`functions.php`) e impostata `page_on_front` su questa pagina via wp-cli —
il meccanismo nativo di WordPress, non più aggirato.

**Intoppo trovato e risolto.** Impostare `page_on_front` da solo non bastava:
il tema padre `ticinoweb-ai-theme` ha un proprio `front-page.php`, e
WordPress lo individua per nome file — controllato nel tema figlio, poi nel
padre — PRIMA di considerare `page.php`, qualunque sia la pagina assegnata
come iniziale. Cancellare il `front-page.php` del figlio (fatto per rimuovere
il vecchio Intro) aveva quindi silenziosamente scoperto quello del padre,
mostrando il suo markup generico invece del contenuto di Macchine
Confezionatrici — scoperto con un marcatore di debug temporaneo nell'HTML,
non assunto. **Il tema padre non è stato toccato** (vincolo del progetto):
creato invece un `front-page.php` minimo nel tema figlio che si limita a
richiamare lo stesso `page.php` usato da ogni altra pagina normale, così la
pagina iniziale ottiene esattamente lo stesso contenuto (e la stessa
individuazione della landing "macchine-confezionatrici") della sua pagina
gemella raggiunta per URL diretto.

**Nota tecnica**: `sync.py` copia solo file nuovi o modificati, non cancella
sul lato servito i file rimossi dal repository — i vecchi `front-page.php` e
`inc/front-page-redirect.php` sono stati quindi rimossi anche a mano dalla
cartella Docker, altrimenti il `front-page.php` del punto 76 sarebbe rimasto
attivo lì nonostante la cancellazione nel repository.

**Verifica.** `curl -I` sulla root: `200` diretto (nessun redirect);
`curl -I` sul vecchio slug lungo: ora `301` verso la radice (verso
`/samswiss/`, l'opposto del punto 76); contenuto confermato identico
(classe body `page-id-203`); screenshot reale della home invariato nel
contenuto. Controllate anche Chi Siamo, Sorma Group, Shop, Contatti,
InfoNews: tutte ancora `200`, nessuna regressione dalla rimozione del
vecchio `front-page.php`.

---

## 78. "Shop" nascosto dal menu — ma recuperabile per il prossimo sito

**Richiesto.** "Anche lo shop in header è da nascondere, preciso, nascondere
perché poi io dovrò fare una copia di questo sito che avrà lo shop, quindi
durante la creazione del nuovo sito dovrò poter ripescare lo shop." Quindi:
via dal menu ORA, ma senza perdere nulla per quando servirà di nuovo.

**Fatto nel modo più reversibile possibile**: rimossa solo la **voce di
menu** "Shop" (era `db_id 12485`, puntava alla pagina 887) dal menu
"Primary Menu", via wp-cli — non toccato nient'altro: la pagina Shop stessa
resta pubblicata, raggiungibile al suo indirizzo, con tutto WooCommerce
(catalogo, carrello, checkout) intatto e funzionante. Non è stato toccato
alcun file del tema: è una modifica di contenuto sul sito, non sul codice
versionato.

**Come "ripescarlo"** (su questo sito o su quello nuovo, una volta creato
il menu lì): in Aspetto → Menu, cercare la pagina "Shop" nel pannello
Pagine a sinistra e trascinarla di nuovo nel menu — 10 secondi, nessun dato
perso. In alternativa da riga di comando:
`wp menu item add-post "Primary Menu" 887 --title="Shop"` (sostituendo l'ID
pagina se sul nuovo sito la pagina Shop ha un ID diverso).

**Verifica.** Home ricaricata: "Shop" non compare più nel menu (screenshot
reale, resto del menu invariato); `/samswiss/shop/` resta `200` visitando
l'indirizzo diretto.

---

## 79. Aggiunte al menu: "SOLUZIONI" (con dropdown) e "MACCHINE D'OCCASIONE"

**Richiesto**, dopo un chiarimento (la richiesta iniziale — "sistema i link
dell'header perché lo shop non c'è più" — non indicava nulla di
concretamente rotto, verificato prima di agire): aggiungere "SOLUZIONI" come
voce di menu con un dropdown verso le pagine delle 5 schede della sezione
"Le nostre soluzioni", più "MACCHINE D'OCCASIONE" come voce diretta.

**Fatto** (modifica di contenuto sul sito, via wp-cli — non sul codice del
tema, tranne un piccolo aggancio):
- Aggiunto `id="soluzioni"` alla sezione "Le nostre soluzioni" in
  `macchine-confezionatrici.php`, così la voce di menu "SOLUZIONI" ha una
  vera destinazione cliccabile (l'ancora sulla home), oltre al dropdown,
  esattamente come "ORTOFRUTTA" ha sia un link proprio sia un sottomenu.
- Nuova voce di menu **SOLUZIONI** con 5 figli, stessi identici indirizzi
  delle 5 schede sulla home (Confezionamento, Pesatura ed Etichettatura,
  Movimentazione e Automazione, Fine Linea e Pallettizzazione, Imballaggi e
  Consumabili) — letti direttamente dall'HTML della home, non ricostruiti a
  mano, per essere certi che combacino.
- Nuova voce di menu **MACCHINE D'OCCASIONE**, collegata alla pagina Second
  Hand (id 5886).
- Riordinato il menu: Home, Soluzioni, Ortofrutta, Imballaggi e Monouso,
  Ingredienti, Macchine d'Occasione, InfoNews, Chi Siamo, Contatti.

**Verifica.** Screenshot reale dell'header: le due nuove voci compaiono
nell'ordine giusto, con la freccetta di dropdown su "Soluzioni"; tutti e 6
gli indirizzi (i 5 figli + Macchine d'Occasione) restituiscono `200`. Il
dropdown stesso è un puro `:hover` CSS (stesso meccanismo già in uso da mesi
per "Ortofrutta" → "Sorma Group"), non catturabile in uno screenshot statico
senza simulare l'hover — non testato visivamente aperto, ma la stessa
tecnica è già in produzione e funzionante altrove sul sito.

---

## 80. Imballaggi/Ingredienti presentati come esempi, non più come catalogo acquistabile

**Richiesto dal cliente.** "Presentare imballaggi e consumabili come esempi,
invitando il cliente a richiedere misure, disponibilità e consulenza. Non
pubblicare cataloghi completi né prezzi dei consumabili." Con un vincolo
esplicito dell'utente: **nulla va perso nel backend** — servirà tutto intatto
quando si creerà il prossimo sito con lo shop attivo.

**Chiarito con due domande mirate** (la richiesta iniziale non specificava
l'ampiezza): sì, anche le singole schede prodotto (non solo l'elenco
categoria); sì, anche "Ingredienti gelaterie e pasticcerie" (1301), non solo
"Imballaggi e Monouso" (1270).

**Scoperta utile prima di agire**: i prezzi erano **già** nascosti
sitewide da una richiesta precedente di agosto 2026 (`inc/woocommerce.php`,
`samswiss_hide_catalogue_prices`), con acquisto ancora possibile
deliberatamente. Il catalogo intero coincide esattamente con questi due
alberi (1270 + 1301, verificato elencando tutti i termini `product_cat`, non
assunto) — non esistono altre categorie prodotto con prezzi reali.

**Fatto** (solo `inc/woocommerce.php` e un rigo in `woocommerce/archive-product.php`
— **zero modifiche al catalogo stesso**, nessun prodotto, prezzo, categoria o
dato toccato in WooCommerce):
- Al posto del pulsante "Acquista"/aggiungi al carrello (sia sulla scheda in
  elenco sia sulla pagina di dettaglio), un pulsante **"Richiedi info"** /
  **"Richiedi misure, disponibilità e consulenza"** che porta a Contatti.
- Una breve nota sopra l'elenco categoria ("Una selezione della nostra gamma,
  presentata a titolo di esempio...") — scritta in codice, non nelle 130
  descrizioni di categoria una per una, così vale automaticamente per ogni
  sottocategoria presente e futura.
- Applicato a: le due categorie radice, tutte le loro sottocategorie (a
  qualunque profondità, verificato con `term_is_ancestor_of`), le singole
  schede prodotto al loro interno, e anche `/shop/` (che con soli questi due
  alberi elenca comunque sempre gli stessi articoli).
- **Nulla è disattivato lato WooCommerce**: un prodotto resta acquistabile,
  con il suo prezzo reale in magazzino, esattamente come prima — un
  link diretto "aggiungi al carrello" o un carrello già in corso
  continuerebbero a funzionare. Cambiano solo i pulsanti che invitano a
  iniziarlo, per queste due categorie. Reversibile rimuovendo un singolo
  aggancio (`samswiss_swap_examples_purchase_ui`).

**Verifica.** Categoria Imballaggi e Monouso: zero "Acquista" in pagina, nota
di esempio presente, 12 pulsanti "Richiedi info" (una per scheda), prezzo
ancora vuoto come da prima; una scheda prodotto reale aperta direttamente:
nessun modulo aggiungi-al-carrello, pulsante "Richiedi misure, disponibilità
e consulenza" presente, prezzo vuoto in pagina. **Confermato nel backend**
che il prezzo reale del prodotto (es. 10.60) resta intatto — controllato via
`wc_get_product()->get_regular_price()`, non assunto. **Non verificato con
screenshot** per il limite immagini tornato in questa sessione; verifica
fatta leggendo HTML e dati reali.

---

## 81. Filtro categorie (la barra sotto l'hero): solo 6 settori alimentari

**Richiesto.** "In questi filtri ci deve essere solo queste: Ortofrutta,
Gastronomia, Panetteria, Quarta Gamma/GDO, Carne & Pesce, Caseario"
(l'immagine allegata non si è potuta vedere per il limite di immagini di
questa sessione, ma la lista testuale era completa e chiara).

**Contesto.** È il menu "Category menu" (la barra rossa di filtro mostrata
in cima alle pagine categoria come Ortofrutta), 8 voci: le 6 richieste più
"Second Hand" e "Pesatura ed Etichettatura" — entrambe ormai ridondanti qui,
dato che "Second Hand" ha già una voce propria in testata ("MACCHINE
D'OCCASIONE", punto 79) e "Pesatura ed Etichettatura" è già una delle
schede/voci di "Soluzioni".

**Fatto** (contenuto del sito via wp-cli, non file del tema): rimosse le
voci "Second Hand" e "Pesatura ed Etichettatura" da questo menu; riordinate
le 6 restanti nell'ordine indicato: Ortofrutta, Gastronomia e Ristorazione,
Pane Pasticceria e Gelateria, Quarta Gamma/GDO, Carne & Pesce, Caseario.
Le pagine categoria di Second Hand e Pesatura restano comunque raggiungibili
dai loro punti d'accesso dedicati, solo tolte da questa barra specifica.

**Verifica.** HTML della barra su una pagina categoria (Ortofrutta): tutte e
6 le voci richieste presenti, "Second Hand" e "Pesatura" assenti.

---

## 82. Selettore di lingua più visibile in testata

**Richiesto.** "Puoi rendere il selettore di lingue più visibile?"

**Trovato un bug reale mentre si sistemava questo**: la lingua attualmente
attiva doveva evidenziarsi con un contorno bianco (`outline: 2px solid
rgba(255,255,255,0.85)`, in `main.css`) — ma la barra in alto su questo sito
è bianca (`var(--sw-paper)`), non blu scuro come nel design originale da cui
quella regola viene: un contorno bianco all'85% su sfondo bianco è di fatto
invisibile. Non solo poco visibile: proprio non visibile.

**Corretto**, scoped solo alla testata di questo sito
(`.samswiss-swiss-world .topbar-langs`, non la regola condivisa in
`main.css` che potrebbe servire altrove):
- Bandierine ingrandite da 18×12 a 24×16px, con più spazio tra loro (da 6 a
  10px).
- Bordo attorno a ogni bandiera rinforzato (da un quasi invisibile 8% nero a
  un 22%, ancora sottile ma percepibile) contro lo sfondo bianco.
- Effetto al passaggio del mouse (leggero sollevamento + bordo più marcato),
  per far percepire che sono cliccabili.
- Il contorno "lingua attiva" invisibile sostituito con un anello nel rosso
  del brand, lo stesso colore già usato altrove sul sito per segnalare lo
  stato attivo.

**Verifica.** CSS riletto dal server dopo la sincronizzazione: tutte le
regole (dimensioni, ombreggiatura, hover, contorno attivo) confermate come
scritte. **Non verificato con screenshot** — il limite immagini di questa
sessione è tornato attivo anche per gli screenshot, non solo per le foto
allegate dall'utente.

---

## 83. Menu hamburger: i dropdown ("Soluzioni", "Ortofrutta") non funzionavano

**Richiesto.** "In responsive nel menu hamburger metti i dropdown."

**Causa.** Il cassetto mobile aveva già, da prima di questa sessione, uno
script che intercetta il tap su una voce con figli e mostra/nasconde il
sottomenu (`main.js`, aggiunge/toglie la classe `is-expanded`) — ma **non
esisteva alcuna regola CSS** che collegasse quella classe a un reale
mostra/nascondi: il sottomenu (`<ul class="sub-menu">`, generato da
WordPress con il walker di default, diverso da quello desktop) restava
semplicemente lì, sempre aperto, senza stile, senza freccetta che indicasse
che si potesse aprire o chiudere. Con l'aggiunta di "Soluzioni" (punto 79,
5 voci figlie) il problema si notava molto di più che con la sola
"Ortofrutta" (1 voce figlia, "Sorma Group").

**Corretto**: il sottomenu ora parte chiuso (altezza zero) e si apre con
un'animazione quando il genitore viene toccato; una freccetta (`⌄`) accanto
alla voce con figli che si capovolge quando aperta; le voci del sottomenu
leggermente rientrate e con un fondo distinto per separarle visivamente
dalle voci principali.

**Verifica.** HTML del cassetto mobile riletto dal vivo: struttura
`menu-item-has-children` / `sub-menu` esattamente come previsto dal CSS
scritto; CSS riletto dal server dopo la sincronizzazione, regole confermate.
**Non verificato con screenshot** per lo stesso limite di immagini di questa
sessione — utile un tuo controllo diretto sul telefono o restringendo la
finestra del browser.

---

## 85. Reintrodotta "Scegli il tuo settore" sulla home (3 card)

**Richiesto.** La cliente ha inviato due immagini di riferimento (layout, non
foto definitive) per come dovrebbero essere impostati i "settori": una hero +
sezione "Cosa devi confezionare? Scegli il tuo settore" con 3 card
(Ortofrutta / Gastronomia, Panetteria e IV Gamma / Carne, Pesce e Caseario),
e una seconda con 10 card di tecnologie specifiche.

**Contesto.** La seconda immagine (10 card: confezionamento in rete,
flow-pack, peso combinato, pesatura, confezionamento stretch, sigillatura,
MAP, skin, etichettatura, fine linea e pallettizzazione) è lo stesso layout
di riferimento originale già alla base di "Le nostre soluzioni" — al punto
46/58 quelle 10 voci erano già state consolidate in 5 card su richiesta
esplicita della cliente ("Fine Linea e Pallettizzazione" unica, non due).
Nessuna azione necessaria lì: è già fatto, e corrisponde a una scelta già
approvata, non a una nuova richiesta.

La prima immagine invece è un concetto diverso — un "selettore di settore"
che manda al catalogo filtrato per categoria — non presente sul sito da
quando la vecchia sezione "sector-frame" era stata tolta al punto 46.
Confermato con l'utente: va reintrodotta, sopra "Le nostre soluzioni".

**Fatto.** Nuova sezione `.swiss-sectors` (`template-parts/pages/
macchine-confezionatrici.php`) tra "Dati SAM SA" e "Le nostre soluzioni",
stessa card `.swiss-solution` già in uso, griglia a 3 colonne. Tre card,
ciascuna verso la categoria del blog corrispondente (`samswiss_category_url()`,
già WPML-aware):

- **Ortofrutta** → categoria `ortofrutta`
- **Gastronomia, Panetteria e IV Gamma** → categoria `gastronomia-e-ristorazione`
  (raggruppa concettualmente anche Pane Pasticceria e Gelateria e Quarta
  Gamma/GDO — la barra rossa di categorie già presente su ogni pagina
  categoria, punto 81, lascia comunque raggiungere le altre due da lì)
- **Carne, Pesce e Caseario** → categoria `carne-pesce` (raggruppa anche Caseario)

Le foto delle card sono le vere fotografie di macchine già caricate sul sito
(non le immagini generiche della cliente, che erano solo di riferimento per
il layout): l'articolo più recente con immagine in evidenza nelle categorie
del gruppo, stesso meccanismo già usato per la copertina "Second Hand" più in
basso nella stessa pagina. Escluse le foto già usate da una card precedente,
perché una stessa macchina (es. "Alba / Confezionatrice Orizzontale") può
comparire in più settori e senza esclusione due card mostravano la stessa
foto.

Titolo delle card più lungo del normale ("Gastronomia, Panetteria e IV
Gamma"): la regola a una riga con ellissi già scritta per "Le nostre
soluzioni" (punto 66) qui avrebbe tagliato il testo — sostituita, solo per
questa griglia, con un wrap a due righe (`-webkit-line-clamp: 2`).

Testi tradotti nelle 8 lingue via il seed WPML esistente (`inc/wpml-
translations.php`); "Ortofrutta" e "Carne & Pesce" erano già registrati,
aggiunti i due titoli combinati e le tre descrizioni.

**Verifica.** HTML riletto dal vivo in italiano e in inglese (`?lang=en`):
sezione presente con le 3 card nell'ordine corretto, prima di "Le nostre
soluzioni"; tre foto distinte (non più duplicate); titoli e testi tradotti
correttamente in inglese; link verso le categorie tradotte
(`packaging-lines-en/ortofrutta-en`, ecc.). Nessun errore PHP nella pagina.
**Non verificato con screenshot** — l'ambiente Playwright per gli screenshot
non risulta installato in questa sessione; utile un tuo controllo visivo
diretto sulla home.

---

## 86. Tolto "BRAS Milano" dai loghi partner

**Richiesto.** "Togli sponsor brass."

**Fatto.** Rimossa la voce "BRAS Milano" dall'array `$partners` in
`template-parts/pages/macchine-confezionatrici.php` (sezione "Link Partners"
della home). Resta l'ultimo della lista "Gruppo Fabbri". Il file immagine
(`Bras.png`) non è stato toccato — resta nella libreria media, solo non più
mostrato.

**Verifica.** HTML della home riletto dal vivo: nessuna occorrenza di "BRAS",
"Gruppo Fabbri" ancora presente e corretto.

---

## 87. Nascosta "Le nostre soluzioni"

**Richiesto.** "Nascondi la sezione 'le nostre soluzioni' — tieni eh ma
nascondi sul sito": tenere il contenuto, non farlo vedere.

**Fatto.** Aggiunta una sola regola `display: none;` su `.swiss-solutions`
in `assets/css/home-swiss.css`. Il markup PHP, l'array `$solutions` con le 5
card (foto, testi, link) e il codice del template restano tutti come prima
— per far ricomparire la sezione basta togliere questa riga, non ricostruire
niente.

**Verifica.** CSS riletto dal server dopo la sincronizzazione: la regola è
presente. HTML della home riletto dal vivo: il markup della sezione c'è
ancora (una sola occorrenza di `swiss-solutions__grid`, invariato), quindi è
nascosta solo via CSS, non rimossa.

---

## 88. Tolte le descrizioni dalle card "Scegli il tuo settore"

**Richiesto.** Le tre frasi sotto Ortofrutta / Gastronomia, Panetteria e IV
Gamma / Carne, Pesce e Caseario ("Frutta e verdura fresca...", "Piatti
pronti...", "Carne, pesce..."): "togli queste desc".

**Fatto.** Tolto solo lo `<span class="swiss-solution__text">` dal ciclo
delle 3 card settore in `macchine-confezionatrici.php`. Il testo resta
nell'array `$sectors` (usato solo per costruire la card, non più stampato),
per poterlo rimettere in futuro senza dover riscrivere le frasi. Le 5 card di
"Le nostre soluzioni" — stessa classe CSS, sezione diversa — non sono state
toccate: mantengono le loro descrizioni (anche se quella sezione resta
nascosta dal punto 87).

**Verifica.** HTML della home riletto dal vivo: nella sezione settori zero
occorrenze di `swiss-solution__text`, titoli delle 3 card ancora presenti e
corretti; nella sezione (nascosta) "Le nostre soluzioni" le 5 descrizioni
sono ancora tutte presenti, invariate.

---

## 89. Dieci pagine "Tecnologia" (contenuto segnaposto, sul brief del cliente)

**Richiesto.** Dal brief del cliente: ogni card della griglia "Cerchi una
tecnologia specifica?" deve portare a una **pagina separata vera** (mai un
popup/modale/accordion), con foto segnaposto di qualità coerenti col
settore, un'area video chiaramente segnaposto, e contenuti generici (intro,
come funziona, vantaggi, applicazioni, galleria) senza inventare dati
tecnici, prestazioni o certificazioni specifiche di SAM. Stesso design
system del resto del sito.

**Fatto.**

- Nuovo instradamento `/tecnologie/{slug}/` (`inc/tecnologie.php`): una
  regola di rewrite + query var, senza creare 10 Pagine WordPress separate —
  un'unica funzione `samswiss_tech_catalog()` contiene i dati delle 10
  tecnologie e un solo template le serve tutte
  (`template-parts/pages/tecnologia-single.php`), così restano
  automaticamente coerenti tra loro. Slug esatti come richiesti:
  `confezionamento-in-rete`, `flow-pack`, `peso-combinato`, `pesatura`,
  `confezionamento-stretch`, `sigillatura`, `map`, `skin`, `etichettatura`,
  `fine-linea-pallettizzazione`.
- Le regole di rewrite vengono generate da sole al primo caricamento dopo
  questo aggiornamento — il tema ha già un meccanismo che lo fa a ogni
  cambio di versione (`samswiss_flush_rules_on_version_change()`), niente di
  nuovo da ricordare al deploy.
- **Foto di copertina reali**, non stock generiche: per ogni tecnologia,
  la foto di una macchina SAM effettivamente in catalogo e coerente con
  quella tecnologia (es. "VG 500 / Termosigillatrice" per Sigillatura,
  "Dream 700 / Confezionatrice Verticale" per Confezionamento in Rete) —
  stesso criterio già usato per le card "Scegli il tuo settore" (punto 85).
  Due tecnologie (Pesatura, Fine Linea e Pallettizzazione) riusano foto già
  spedite col tema per le card esistenti.
- Ogni pagina: hero con foto e testo introduttivo, area **video segnaposto**
  esplicitamente etichettata "Video dimostrativo in arrivo" (nessun video
  vero), sezione "Come funziona" (passi numerati) e "Vantaggi" (elenco),
  "Applicazioni" (gli stessi 6 settori alimentari già usati altrove sul
  sito, non inventati), galleria con altre foto reali dove disponibili,
  chiusura con lo stesso banner di contatto già usato sulla home.
- Testi generici sulla tecnologia in sé (es. "il confezionamento flow-pack
  avvolge il prodotto in un film continuo…"), **mai** una prestazione,
  velocità, capacità o certificazione specifica non confermata dal cliente.
- Rimessa visibile una sezione sulla home, "Cerchi una tecnologia
  specifica?" (le 10 card, testi presi dal riferimento del cliente), che
  collega a queste pagine — riusa il componente card già esistente
  (`.swiss-solution`), non lo duplica. "Le nostre soluzioni" (punto 87)
  resta nascosta.
- Titolo pagina (`<title>`) corretto per ognuna delle 10 pagine, e lo stato
  "pagina inesistente" per uno slug non in catalogo resta un vero 404, non
  una pagina vuota.

**Non fatto, deliberatamente.** Il contenuto di queste 10 pagine (titoli
brevi delle card a parte) **non è stato tradotto nelle altre 7 lingue** — è
segnaposto dichiaratamente da sostituire, tradurlo ora avrebbe significato
tradurre due volte. Le pagine mostrano il testo italiano in ogni lingua per
il momento; da riprendere quando arrivano i contenuti reali.

**Verifica.** Tutte e 10 le pagine: HTTP 200, zero errori PHP (log del
container controllato), `<title>` corretto per ognuna, foto di copertina e
galleria presenti con URL reali (non rotte). Uno slug inventato
(`/tecnologie/non-esiste/`) risponde correttamente 404. La home mostra le 10
card nell'ordine e con gli URL esatti richiesti, "Le nostre soluzioni" resta
nascosta. **Non verificato con screenshot** — Playwright non risulta ancora
installato in questa sessione; utile un tuo controllo visivo diretto,
desktop e mobile.

---

## 90. "Soluzioni" evidenziato per errore nel menu quando si è sulla Home

**Richiesto.** "Quando sei sulla home non si dovrebbe evidenziare
'Soluzioni' nel menu."

**Causa.** "Soluzioni" è un link personalizzato verso `home_url() .
'#soluzioni'` — un'ancora dentro la home, non una destinazione diversa.
WordPress, per decidere quale voce di menu evidenziare, confronta l'indirizzo
di ogni voce con la pagina corrente ignorando la parte dopo `#`: sulla home
questo fa risultare "corrente" sia "Home" che "Soluzioni" insieme, evidenziati
entrambi nello stesso momento.

**Un primo tentativo di correzione non ha funzionato dappertutto.** Il primo
filtro scritto (`nav_menu_css_class`) ha sistemato il cassetto mobile ma non
la barra desktop — che usa un walker di menu personalizzato
(`Samswiss_Walker_Nav_Menu`) che legge le classi direttamente dall'oggetto
voce di menu, senza mai passare da quel filtro. Corretto agendo prima,
sull'oggetto stesso (`wp_nav_menu_objects`, che entrambi i walker leggono),
invece che sull'output di un solo walker. Tolta anche la proprietà interna
che genera `aria-current="page"`, non solo la classe visiva.

La correzione è generica (qualsiasi voce di menu di tipo "link personalizzato"
con un'ancora `#` nell'indirizzo), non specifica a "Soluzioni", così una
futura voce con lo stesso schema non ripete lo stesso problema.

**Verifica.** HTML riletto dal vivo su Home (solo "Home" evidenziato,
"Soluzioni" più — desktop e cassetto mobile), su un'altra pagina come "Chi
Siamo" (solo quella evidenziata, nessuna regressione), e in inglese (stesso
comportamento corretto).

---

## 91. Pagina dedicata "Flow-Pack" con testi definitivi del cliente e video player interattivo

**Richiesto.** Integrazione dei testi forniti dal cliente per la tecnologia Flow-Pack e collegamento di tutti i video dimostrativi allegati (12 video reali per diverse tipologie di confezionamento: mele, hamburger, pomodori, insalata e prezzemolo, asparagi, peperoni e vaschette, insalata, trayless okra, VR4 Elektra, VR-6 Genio, avocado, mais).

**Fatto.**
1. **Dati e testi (`inc/tecnologie.php`):**
   - Inserito il testo completo per Flow-Pack: sottotitolo, testo introduttivo, sezione "Flessibilità e semplicità di utilizzo" (7 caratteristiche con icone check), sezione "Dalla macchina singola alla linea automatizzata".
   - Inserita la sezione video "Guarda le Flow-Pack in funzione" con 12 schede video configurate per ciascuna applicazione alimentare (titolo, descrizione e tag).
   - Inserito il box di consulenza a metà pagina ("Raccontaci cosa vuoi confezionare. Studiamo insieme la configurazione più adatta al tuo prodotto e alla tua produzione").
   - Inserita la sezione "Perché scegliere il confezionamento Flow-Pack?" con 8 card vantaggi dettagliate (Versatilità, Protezione, Ottima presentazione, Elevata produttività, Riduzione sprechi, Ampia scelta materiali, Facile integrazione, Grande flessibilità).
   - Inserito il quote di chiusura: *"Una tecnologia flessibile che si adatta al prodotto, non il contrario."*
   - Aggiunto l'helper `samswiss_tech_media_url()` che risolve in modo sicuro percorsi `uploads:`, `theme:` o URL diretti.
2. **Template (`template-parts/pages/tecnologia-single.php`):**
   - Reso dinamico e scalabile: visualizza le sezioni arricchite (caratteristiche, automazione, video showcase, vantaggi in griglia, quote) quando definite, mantenendo la compatibilità con il fallback standard per le altre tecnologie non ancora aggiornate.
   - Creato il Video Showcase interattivo: player HTML5 principale con controlli completi, abbinato a un selettore di playlist con pillole cliccabili/accessibili che permettono di passare istantaneamente da un video all'altro.
3. **Stili e Interattività (`assets/css/tecnologie.css`, `assets/js/main.js`):**
   - Progettato layout coordinato con i token del brand SAM SWISS (verde `--sw-red`, scuro `--sw-band`, contrasti accessibili).
   - Gestito il cambio dinamico del video in JavaScript al click su qualsiasi pillola della playlist, aggiornando player, titolo e descrizione.
4. **Media locali:**
   - I 12 video sono stati sincronizzati nella directory multimediale di Docker (`uploads/sites/17/tecnologie/flow-pack/`) per la verifica immediata.

**Verifica.** Pagina `/tecnologie/flow-pack/` verificata via HTTP (200 OK), HTML renderizzato correttamente con tutte le sezioni, il player video, la playlist delle 12 applicazioni, le 8 card dei vantaggi e la frase di chiusura.

---

## 92. Pagina dedicata "Peso Combinato" con testi definitivi Bulltec e 12 video interattivi

**Richiesto.** Integrazione dei testi forniti dal cliente per la tecnologia Peso Combinato (Bulltec) e collegamento di tutti i video dimostrativi in funzione per diverse tipologie di ortaggi (zucchine, peperoni, finocchi, zucca, pomodoro a grappolo giallo, impianti Masterfruit, Ortomi, Palumbo, Naturaiblea, scarico peperoni, panoramica).

**Fatto.**
1. **Dati e testi (`inc/tecnologie.php`):**
   - Inserito il testo completo: claim *"Più precisione. Meno prodotto regalato. Più produttività."*, testo introduttivo sul software Bulltec e la riduzione del sovrappeso.
   - Inserita la sezione "Dal prodotto sfuso alla confezione finale" con focus sulla cadenza produttiva (fino a 45 conf/min).
   - Inserito l'elenco dei prodotti ortofrutticoli ideali (zucchine, pomodori, melanzane, peperoni, finocchi, patate, cipolle, uva da tavola).
   - Inserita la sezione video interattiva con 12 video reali Bulltec/SAM.
   - Inserito il box consulenza *"Hai un prodotto da pesare o confezionare?"*.
   - Inserite le 6 card dei vantaggi (Riduzione prodotto in eccesso, Maggiore produttività, Peso preciso e costante, Movimentazione delicata, Flessibilità di pezzatura, Impianti personalizzabili).
   - Inserito il quote *"Più precisione. Meno prodotto regalato. Più produttività."*.
2. **Media locali:**
   - I video MP4 sono stati sincronizzati nella directory di Docker (`uploads/sites/17/tecnologie/peso-combinato/`).

**Verifica.** Pagina `/tecnologie/peso-combinato/` verificata via HTTP (200 OK), HTML completo di tutte le sezioni, player video attivo con la selezione delle 12 applicazioni ortofrutticole, vantaggi e CTA.

---

## 93. Pagina dedicata "Confezionamento in Atmosfera Modificata – MAP" con testi completi e video dimostrativi

**Richiesto.** Integrazione dei testi forniti dal cliente per la tecnologia MAP (Atmosfera Modificata) e collegamento dei video dimostrativi allegati (confezionamento in vaschetta, ciclo iniezione gas, preservazione alimenti freschi).

**Fatto.**
1. **Dati e testi (`inc/tecnologie.php`):**
   - Inserito il testo completo: claim *"Più freschezza. Più protezione. Più shelf life."*, introduzione sul packaging con miscele di gas controllate per rallentare il deterioramento.
   - Inserita la sezione "Come funziona il confezionamento MAP" che spiega il ruolo dei gas (Azoto N₂, Anidride carbonica CO₂, Ossigeno O₂).
   - Inserita la sezione "Non solo una macchina, ma una soluzione completa" con la catena di processo (Pesatura e dosaggio → Riempimento → Confezionamento MAP → Controllo → Etichettatura → Fine linea e pallettizzazione).
   - Inseriti i 3 video dimostrativi per il ciclo MAP.
   - Inserite le 6 card vantaggi dettagliate (Prolungamento shelf life, Conservazione freschezza, Aspetto e presentazione, Riduzione ossidazione, Distribuzione a lungo raggio, Riduzione sprechi).
   - Inseriti gli 8 settori alimentari specifici (Frutta e verdura, IV Gamma, Carne e pollame, Pesce, Gastronomia e piatti pronti, Salumi e affettati, Formaggi e latticini, Panetteria).
   - Inserito il quote *"Più freschezza. Più protezione. Più shelf life."* e il box di consulenza dedicato.
2. **Media locali:**
   - I 3 video MP4 sono stati sincronizzati nella directory di Docker (`uploads/sites/17/tecnologie/map/`).

**Verifica.** Pagina `/tecnologie/map/` verificata via HTTP (200 OK), HTML completo con spiegazione dei gas alimentari, linea di processo, video showcase interattivo, settori e card vantaggi.

---

## 94. Pagina dedicata "Confezionamento Skin" con testi definitivi e video dimostrativi sottovuoto

**Richiesto.** Integrazione dei testi forniti dal cliente per la tecnologia Confezionamento Skin (sottovuoto a seconda pelle, soluzioni Extra-Skin per prodotti sporgenti) e collegamento dei video dimostrativi allegati.

**Fatto.**
1. **Dati e testi (`inc/tecnologie.php`):**
   - Inserito il testo completo: claim *"Protezione, durata e massima valorizzazione del prodotto"*, introduzione sul film ad alta aderenza e trasparenza per la GDO e negozi specializzati.
   - Inserita la sezione "Skin ed Extra-Skin" focalizzata su prodotti sporgenti dal bordo, immobilizzazione di liquidi/essudati e supporti ecologici.
   - Inserita la sezione "Dal prodotto alla linea completa" con integrazione SAM SA (Alimentazione → Confezionamento → Controllo peso → Etichettatura → Marcatura → Fine linea).
   - Inseriti i 2 video dimostrativi per il ciclo Skin & Extra-Skin.
   - Inserite le 6 card dei vantaggi (Presentazione premium, Massima visibilità, Maggiore stabilità, Protezione del prodotto, Ottimizzazione dell’esposizione, Ampia flessibilità di formato).
   - Inseriti i 6 settori alimentari chiave (Carne fresca e lavorata, Pesce, Formaggi e latticini, Gastronomia e piatti pronti, Porzionati, Alimenti ad alto valore aggiunto).
   - Inserito il quote *"Protezione, durata e massima valorizzazione del prodotto."* e il box di consulenza.
2. **Media locali:**
   - I video MP4 sono stati sincronizzati nella directory di Docker (`uploads/sites/17/tecnologie/skin/`).

**Verifica.** Pagina `/tecnologie/skin/` verificata via HTTP (200 OK), HTML completo di tutte le sezioni, player video con switch Skin/Extra-Skin, settori e vantaggi.

---

## 95. Unificazione sezioni "Pesatura" ed "Etichettatura" in "Pesatura ed Etichettatura" (9 tecnologie totali)

**Richiesto.** Unire le due sezioni separate "Pesatura" ed "Etichettatura" in una singola sezione integrata "Pesatura ed Etichettatura" (RS Bilance / peso-prezzatura, controllo peso dinamico ed etichettatura automatica in linea).

**Fatto.**
1. **Unificazione catalogo e routing (`inc/tecnologie.php`):**
   - Unificate le due voci in `pesatura-ed-etichettatura` (il catalogo tecnologie passa da 10 a 9 card sia in home page sia nel routing).
   - Aggiunto redirect HTTP 301 automatico dai vecchi indirizzi `/tecnologie/pesatura/` e `/tecnologie/etichettatura/` al nuovo URL `/tecnologie/pesatura-ed-etichettatura/`.
   - Inseriti i testi completi: claim *"Precisione, controllo e tracciabilità direttamente in linea"*, sezioni Peso-Prezzatura, Controllo Peso, Etichettatura Automatica e Soluzioni Integrate.
   - Inseriti i 3 video dimostrativi (Peso-Prezzatura in linea, Controllo peso dinamico, Applicazione etichette ad alta velocità).
   - Inserite le 6 card vantaggi dettagliate (Pesare ed etichettare in un unico processo, Tracciabilità e conformità totale, Controllo automatico, Continuità e riduzione errori, Flessibilità applicazione, Massima integrabilità).
   - Galleria collegata alle schede prodotto RS Bilance reali (SPM Station Plus, GWX AS2 Plus, GWX 270V Plus, SAP A Plus, SAP PX2 Plus).
2. **Media locali:**
   - I 3 video MP4 sono stati sincronizzati nella directory di Docker (`uploads/sites/17/tecnologie/pesatura-ed-etichettatura/`).

**Verifica.**
- Pagina `/tecnologie/pesatura-ed-etichettatura/`: HTTP 200 OK con tutti i contenuti e il video showcase attivo.
- Reindirizzamenti `/tecnologie/pesatura/` e `/tecnologie/etichettatura/`: rispondono con redirect 301 verso la nuova pagina unificata.
- Home page: griglia "Cerchi una tecnologia specifica?" aggiornata con le 9 schede corrette.

---

## 96. Pagina dedicata "Confezionamento Stretch" e pubblicazione Macchina D'Occasione

**Richiesto.** Integrazione dei testi per il Confezionamento Stretch con film estensibile (soluzione revisionata e pronta all'uso, vantaggi e settori applicativi) e pubblicazione della macchina d'occasione.

**Fatto.**
1. **Dati e testi (`inc/tecnologie.php`):**
   - Inserito il testo completo per `/tecnologie/confezionamento-stretch/`: titolo *Confezionamento Stretch*, claim *«Soluzione professionale per il confezionamento automatico con film estensibile»*, introduzione sulle macchine pronte all'uso e revisionate.
   - Inserita la sezione "Revisionata e pronta all'uso" (controllo tecnico, disponibilità immediata, cambio formato).
   - Inserita la sezione "Dalla macchina singola alla linea completa" con il flusso integrato.
   - Inserite le 6 card vantaggi dettagliate (Confezionamento automatico e uniforme, Riduzione tempi e costi, Semplicità d'uso, Ottima presentazione, Pronta all'uso, Assistenza tecnica SAM).
   - Inseriti i 6 settori alimentari chiave (Frutta e verdura, Carne e pollame, Formaggi e latticini, Gastronomia, Freschi in vaschetta, Supermercati e laboratori).
   - Galleria collegata alle avvolgitrici automatiche del catalogo (Automac 75, Automac 55Più, Elixa 24, Elixa 35).
2. **Pubblicazione annuncio Macchine D'Occasione (`/second-hand/`):**
   - Creato il post #26981 in categoria `second-hand` con testo formattato e immagine di copertina (Automac 75).

**Verifica.**
- Pagina `/tecnologie/confezionamento-stretch/`: HTTP 200 OK con tutti i testi e galleria attiva.
- Pagina `/second-hand/`: mostra la nuova confezionatrice d'occasione nella griglia.

---

## 97. Pubblicazione seconda Macchina D'Occasione revisionata e pronta all'uso

**Richiesto.** Pubblicazione del testo e della scheda per la macchina confezionatrice d'occasione revisionata e pronta all'uso nella sezione Second Hand.

**Fatto.**
1. **Creazione post (#26982):**
   - Inserito il post con titolo *"Macchina confezionatrice d’occasione – revisionata e pronta all’uso"*, elenco caratteristiche tecniche (sistema automatico, nastro alimentazione, robustezza industriale, gestione film, protezioni di sicurezza, pronta consegna), box investimento ridotto e call-to-action per richiedere video/informazioni.
   - Assegnato a categoria `second-hand` e thumbnail associata (VR-6 Genio / Confezionatrice).

**Verifica.** Pagina `/second-hand/` verificata via HTTP (200 OK), entrambe le macchine d'occasione sono visibili nella griglia con link alle rispettive schede complete.

---

## 98. Caricamento foto reale per la Macchina Confezionatrice D'Occasione

**Richiesto.** Collegamento della foto reale fornita dal cliente per la macchina d'occasione (`WhatsApp Image 2026-08-27 at 08.23.07.jpeg` da `MACCHINE D'OCCASIONE`).

**Fatto.**
1. **Import media (#26983):**
   - Importata l'immagine reale nella libreria media di WordPress per il subsite SAM SWISS (`uploads/sites/17/2026/09/confezionatrice-doccasione-sam.jpeg`).
   - Impostata come `featured_image` (immagine in evidenza) del post #26982 e inserita all'inizio dell'articolo.

**Verifica.** Pagina `/second-hand/` e singolo post verificati via HTTP (200 OK): la card d'occasione e l'articolo mostrano la foto reale della macchina.

---

## 99. Caricamento foto reale per la Confezionatrice Automatica Stretch D'Occasione

**Richiesto.** Collegamento della foto reale per l'avvolgitrice stretch d'occasione (`stretch.jpeg` da `02-Confezionatrice-Automatica-Stretch`).

**Fatto.**
1. **Import media (#26992):**
   - Importata l'immagine reale nella libreria media di WordPress per il subsite SAM SWISS (`uploads/sites/17/2026/09/confezionatrice-stretch-doccasione.jpeg`).
   - Impostata come `featured_image` (immagine in evidenza) del post #26981 ed inserita nel corpo dell'articolo.
   - Aggiornata la cover della tecnologia `/tecnologie/confezionamento-stretch/` con la foto reale.

**Verifica.** Pagina `/second-hand/`, `/tecnologie/confezionamento-stretch/` e singolo articolo verificati via HTTP (200 OK).

---

## 100. Eliminazione immagine duplicata negli articoli Macchine D'Occasione

**Richiesto.** Nelle schede di dettaglio delle macchine d'occasione l'immagine risultava duplicata (veniva renderizzata sia come thumbnail nativa del template `single.php` sia all'interno del blocco `the_content()`).

**Fatto.**
1. **Pulizia contenuto post (#26981, #26982):**
   - Rimosso il blocco immagine ridondante dal corpo del testo, lasciando la visualizzazione gestita unicamente dall'immagine in evidenza (`the_post_thumbnail('large')`) di `single.php`.

**Verifica.** Verificate le schede di dettaglio delle macchine d'occasione via HTTP (200 OK): l'immagine è ora visualizzata una sola volta in testata articolo, seguita dal testo pulito e formattato.

---

## 101. Pubblicazione annuncio "Confezionatrice termosaldatrice da banco SAM – In offerta"

**Richiesto.** Pubblicazione della scheda prodotto e annuncio per la termosaldatrice manuale da banco in acciaio inox revisionata e in offerta.

**Fatto.**
1. **Creazione post (#27011):**
   - Inserito il post con titolo *"Confezionatrice termosaldatrice da banco SAM – In offerta"*, testo completo con caratteristiche tecniche (struttura inox, leva manuale, regolazione elettronica temperatura, portabobina integrato, cambio formato facile), box macchina revisionata e pronta all'uso.
   - Assegnato a categoria `second-hand` (#422) e `packaging-lines` (#117).
   - Collegata l'immagine in evidenza (#27003).
2. **Organizzazione cartelle disco:**
   - Creata la cartella `04-Confezionatrice-Termosaldatrice-Da-Banco/` in `MACCHINE D'OCCASIONE` e archiviata l'immagine relativa.

**Verifica.** Pagina `/second-hand/` e scheda `/packaging-lines/confezionatrice-termosaldatrice-da-banco-sam-in-offerta/` verificate via HTTP (200 OK): scheda attiva con thumbnail e form di richiesta informazioni.

---

## 102. Pubblicazione annuncio "Offerta Esclusiva – Pesatrice revisionata e garantita"

**Richiesto.** Pubblicazione della scheda e dell'annuncio d'occasione per la pesatrice industriale ortofrutticola revisionata, testata e garantita.

**Fatto.**
1. **Creazione post (#27020):**
   - Inserito il post con titolo *"Offerta Esclusiva – Pesatrice revisionata e garantita"*, testo completo incentrato su precisione, delicatezza e riduzione del giveaway per ortofrutta (pomodori, kiwi, pere, ciliegie, aglio), collaudo tecnici SAM e pronta consegna.
   - Assegnato a categoria `second-hand` (#422) e `packaging-lines` (#117).
   - Collegata l'immagine reale (#27012).
2. **Organizzazione cartelle disco:**
   - Creata la cartella `05-Pesatrice-Industriale-Revisionata/` in `MACCHINE D'OCCASIONE` e archiviata l'immagine `PESATRICE.jpg`.

**Verifica.** Pagina `/second-hand/` e scheda `/packaging-lines/pesatrice-industriale-doccasione-revisionata-garantita/` verificate via HTTP (200 OK): articolo pubblicato con foto e form di contatto.

---

## 103. Pubblicazione annuncio "DREAM 700 – Macchina d’occasione revisionata e garantita"

**Richiesto.** Pubblicazione della confezionatrice verticale automatica DREAM 700 d'occasione con foto reale, testo caratteristiche tecniche e garanzia SAM Swiss SA.

**Fatto.**
1. **Creazione post (#27029):**
   - Inserito il post con titolo *"DREAM 700 – Macchina d’occasione revisionata e garantita"*, testo completo con caratteristiche tecniche (struttura inox, touch screen, sistema formatura/riempimento/saldatura sacchetto, pronta consegna, garanzia SAM).
   - Assegnato a categoria `second-hand` (#422) e `packaging-lines` (#117).
   - Collegata l'immagine reale (#27021).
2. **Organizzazione cartelle disco:**
   - Creata la cartella `06-Dream-700-Confezionatrice-Verticale/` in `MACCHINE D'OCCASIONE` e archiviata l'immagine `dream-700-doccasione.jpeg`.

**Verifica.** Pagina `/second-hand/` e scheda `/packaging-lines/dream-700-macchina-doccasione-revisionata-garantita/` verificate via HTTP (200 OK).

---

## 104. Pubblicazione annuncio "VG 500 – Termosigillatrice semiautomatica d’occasione"

**Richiesto.** Pubblicazione della termosigillatrice semiautomatica VG 500 d'occasione con gestione sigillatura, vuoto e atmosfera protettiva (MAP).

**Fatto.**
1. **Creazione post (#27038):**
   - Inserito il post con titolo *"VG 500 – Termosigillatrice semiautomatica d’occasione"*, testo completo con caratteristiche tecniche (struttura inox AISI 304, iniezione gas inerte, recupero sfrido automatico, cambio stampo rapido sotto al minuto, specifiche elettriche e dimensionali).
   - Assegnato a categoria `second-hand` (#422) e `packaging-lines` (#117).
   - Collegata l'immagine reale (#27030).
2. **Organizzazione cartelle disco:**
   - Creata la cartella `07-VG-500-Termosigillatrice-Semiautomatica/` in `MACCHINE D'OCCASIONE` e archiviata l'immagine `vg-500-termosigillatrice.jpeg`.

**Verifica.** Pagina `/second-hand/` e scheda `/packaging-lines/vg-500-termosigillatrice-semiautomatica-doccasione/` verificate via HTTP (200 OK).

---

## 105. Rimozione fondo nero sui blocchi vuoti delle griglie Second Hand / Archivi

**Richiesto.** Nelle pagine delle macchine d'occasione (`/second-hand/`) e negli archivi con numero di card non multiplo di 3, le colonne vuote dell'ultima riga mostravano un blocco nero pieno.

**Fatto.**
1. **Aggiornamento CSS (`assets/css/site-swiss.css`):**
   - Rimosso `background: var(--sw-ink)` dai contenitori `.samswiss-arch-grid` e `.samswiss-promos-grid`, impostando `background: transparent`.
   - Assegnato il filetto continuo di 1px (`outline: var(--sw-rule) solid var(--sw-ink)`) e `background: #fff` direttamente alle singole card (`.samswiss-card`, `.samswiss-promo-card`).
   - Gli slot vuoti dell'ultima riga restano ora completamente puliti e trasparenti, senza bande nere.

**Verifica.** Pagina `/second-hand/` verificata via browser / HTTP: le 7 macchine d'occasione sono disposte perfettamente nella griglia 3 colonne con l'ultima riga che non mostra alcuno sfondo scuro.

---

## 106. Personalizzazione pagina tecnologia "Confezionamento con Sigillatura"

**Richiesto.** Personalizzazione completa della pagina di tecnologia `/tecnologie/sigillatura/` con testi commerciali, 4 video interattivi, griglia vantaggi, sezioni scalabili (manuali, semiautomatici, automatici) e applicazioni per vaschette e materiali.

**Fatto.**
1. **Aggiornamento catalogo (`inc/tecnologie.php`):**
   - Inseriti i testi dedicati alla termosaldatura e chiusura ermetica vaschette.
   - Configurata la playlist con 4 video: Termosigillatura e saldatura film (`sigillatura.mp4`), Termosigillatrice semiautomatica VG 500 (`vg-500.mp4`), Termosigillatrice manuale SSM 400 (`ssm-400.mp4`) e Chiusura ermetica / Top Seal (`sigillatura-top.mp4`).
   - Create 6 card vantaggi: Tenuta e sicurezza, Protezione del prodotto, Visibilità e presentazione, Massima versatilità, Resistenza e robustezza, Materiali e sostenibilità.
   - Aggiornata la galleria prodotti correlati con SSM 200, SSM 400, VG 500.

**Verifica.** Pagina `/tecnologie/sigillatura/` verificata via HTTP (200 OK): hero, sezioni, switcher video e griglie card caricate e funzionanti.

---

## 107. Personalizzazione pagina tecnologia "Fine Linea e Pallettizzazione"

**Richiesto.** Personalizzazione completa della pagina `/tecnologie/fine-linea-pallettizzazione/` con testi commerciali dedicati, 6 video applicativi Sorma Group, fasi del fine linea (impilatori/deimpilatori, alimentazione pallet, pallettizzatori, navicelle, reggiatrici) e referente unico SAM Swiss.

**Fatto.**
1. **Aggiornamento catalogo (`inc/tecnologie.php`):**
   - Inseriti i testi dedicati all'automazione del fine linea e pallettizzazione per il mercato svizzero.
   - Playlist con 6 video interattivi: Linea completa (`fine-linea-completo.mp4`), Pallettizzatori automatici (`pallettizzatori.mp4`), Pallettizzazione e reggiatura (`pallettizzazione-reggiatura.mp4`), Deimpilatore cassette (`deimpilatore-impilatore.mp4`), Navicella sposta-pedane (`navicella-sposta-pedana.mp4`), Reggiatrici angolari (`reggiatrici-angolari.mp4`).
   - 6 card vantaggi: Automazione continua, Impilaggio geometrico perfetto, Sicurezza e conformità, Massima flessibilità di layout, Stabilità per il trasporto, Referente unico in Svizzera.
   - Corretto il preservamento delle applicazioni per-tecnologia nel ciclo catalogo (`$tech['applicazioni'] ?? $applicazioni`).

**Verifica.** Pagina `/tecnologie/fine-linea-pallettizzazione/` verificata via HTTP (200 OK).

---

## 108. Aggiornamento foto copertina per le 9 sezioni "Cerchi una tecnologia specifica?"

**Richiesto.** Caricamento e collegamento delle 9 immagini di copertina dedicate per ciascuna tecnologia da `FOTO IMMAGINI - CERCHI UNA TECNOLOGIA SPECIFICA`:
1. Confezionamento in rete (`confezionamento-in-rete.webp`)
2. Flow-Pack (`flow-pack.jpeg`)
3. Peso combinato (`peso-combinato.jpeg`)
4. Pesatura ed etichettatura (`pesatura-ed-etichettatura.jpeg`)
5. Confezionamento stretch (`confezionamento-stretch.jpeg`)
6. Termosigillatura (`sigillatura.jpeg`)
7. Confezionamento MAP (`map.jpeg`)
8. Confezionamento Skin (`skin.jpeg`)
9. Fine linea e pallettizzazione (`fine-linea-pallettizzazione.jpeg`)

**Fatto.**
1. **Asset del tema (`assets/img/tecnologie/`):**
   - Importate e standardizzate le 9 immagini nel child theme per garantire portabilità assoluta (senza dipendenza da attachment ID database).
   - Ottimizzata l'immagine da 11MB per pesatura ed etichettatura in un file JPEG nitido da ~370KB.
2. **Aggiornamento catalogo (`inc/tecnologie.php`):**
   - Configurato `cover => 'theme:assets/img/tecnologie/<file>'` per tutte e 9 le tecnologie.
   - Visibili sia nella griglia homepage *"Cerchi una tecnologia specifica?"* sia nella testata hero di ciascuna singola pagina `/tecnologie/<slug>/`.

**Verifica.** Home page e tutte le 9 pagine tecnologia verificate via HTTP (200 OK): tutte le 9 card mostrano la relativa copertina reale.

---

## 109. Hero section — Rotazione macchine con le foto fornite dal cliente

**Richiesto.** Sostituire le immagini generiche del carosello hero in alto a destra con le sole foto fornite nella cartella `FOTO CHE GIRANO IN ALTO A DESTRA`.

**Fatto.**
1. **Asset del tema (`assets/img/hero-slides/`):**
   - Importate le 15 foto/cutout uniche di macchine RGD Mape e Sorma Group (`vr6-sprinter.png`, `vr6-genio.png`, `vr7-box.png`, `vr5.png`, `vr4-elektra.png`, `sorma-ro1-120.webp`, `sorma-rb3-120.webp`, `sorma-bts-120.webp`, `sorma-p14-126.webp`, `sorma-g09-126.webp`, `sorma-cp812.webp`, `sorma-cp810-vw5.webp`, `sorma-w12-elevatore.webp`, `sorma-w12-weigher.webp`, `sorma-wd4.webp`).
2. **Template (`template-parts/pages/macchine-confezionatrici.php`):**
   - Configurato l'array di slide con percorso statico `assets/img/hero-slides/...` e calcolo automatico del ciclo (15 frame x 4s = 60s totali).
3. **CSS (`assets/css/home-swiss.css`):**
   - Aggiornati i keyframe `@keyframes samswiss-hero-fade` sul ciclo a 60s e impostato `object-fit: contain; padding: clamp(...)` per visualizzare ogni macchina nella sua interezza senza ritagli.

**Verifica.** Home page verificata via HTTP (200 OK): le 15 slide ruotano in dissolvenza continua nel riquadro hero.

---

## 110. Carosello Hero — Aggiornamento a 21 macchine complete (inclusi Fabbri Group)

**Richiesto.** Inclusione di tutte le nuove immagini aggiunte nella cartella `FOTO CHE GIRANO IN ALTO A DESTRA`.

**Fatto.**
1. **Asset del tema (`assets/img/hero-slides/`):**
   - Aggiunte le 6 nuove macchine Fabbri Group (`fabbri-elixa-35.webp`, `fabbri-elixa-14.jpg`, `fabbri-toplid-plus.jpg`, `fabbri-lari.jpg`, `fabbri-slideshow.jpg`, `fabbri-ypsilon.jpg`).
   - Totale 21 macchine uniche operative nel tema.
2. **Template e CSS:**
   - Aggiornato l'array delle 21 slide in `macchine-confezionatrici.php`.
   - Ricalcolato il ciclo di dissolvenza (73.5s) e i keyframe percentuali in `home-swiss.css`.

**Verifica.** Home page verificata via HTTP (200 OK): tutte le 21 slide caricate e funzionanti in sequenza continua.

---

## 111. Carosello Hero — Sfondo bianco, full cover e transizione continua senza buchi

**Richiesto.** Risolvere il problema delle slide che mostravano solo lo sfondo a tratti, impostare lo sfondo bianco e applicare `object-fit: cover` a schermo intero.

**Causa del problema.** Con 21 immagini animate tramite `animation-delay` e `@keyframes` fissi, c'erano intervalli temporali in cui la slide precedente era già a opacità 0 prima che la successiva raggiungesse l'opacità 1, facendo intravedere il canvas di sfondo vuoto.

**Fatto.**
1. **Transizione continua deterministica (`assets/js/main.js`):**
   - Implementato un ticker JavaScript fluido (`setInterval` a 3.5s) con gestione classi `.is-active`.
   - La nuova immagine entra in dissolvenza a livello superiore (`z-index: 2`) mentre la precedente resta visibile a livello inferiore (`z-index: 1`) fino al completo fade-in: **zero buchi o salti di sfondo**.
2. **Sfondo e resa (`assets/css/home-swiss.css`):**
   - Impostato `.swiss-hero__media { background: #ffffff; }`.
   - Impostato `.swiss-page .swiss-hero__slide { object-fit: cover; width: 100%; height: 100%; padding: 0; }`.
   - Inizializzata la prima slide con `is-active` direttamente nell'HTML per caricamento istantaneo.

**Verifica.** Home page verificata via browser / HTTP: carosello con sfondo bianco, foto che coprono l'intero box hero e transizione fluida e continua tra tutte le 21 macchine.

---

## 112. Pubblicazione nuovo articolo News — "SAM a Fruit Attraction 2026!"

**Richiesto.** Creazione di un nuovo articolo editoriale per la fiera Fruit Attraction con la foto fornita in `SAM SUISSE/NEWS/WhatsApp Image 2026-08-27 at 10.28.43.jpeg` e testo commerciale dedicato all'incontro con Rafaela Mehmeti a Madrid (6–8 ottobre 2026).

**Fatto.**
1. **Importazione immagine:**
   - Immagine importata nel catalogo media WordPress (attachment ID #27039) e salvata in `assets/img/news/fruit-attraction-sam-sa.jpeg`.
2. **Creazione Articolo (`post_type: articolo-seo`, ID #27047, slug `/sam-a-fruit-attraction-2026/`):**
   - Titolo: *"SAM a Fruit Attraction 2026!"*.
   - Testo editoriale con blocchi Gutenberg: invito ufficiale alla fiera di Madrid (6–8 ottobre 2026), presentazione soluzioni per confezionamento, pesatura ed etichettatura ortofrutta, recapito diretto di Rafaela (`+41 76 594 25 82`) con bottone CTA di contatto immediato.
   - Collegata l'immagine in evidenza (featured image #27039).
   - Inserito in lingua italiana su WPML e date allineate per pubblicazione immediata.

**Verifica.** Verificata la presenza in prima posizione su `/infonews/`, nel teaser *"News & Approfondimenti"* della Home Page e visitabile direttamente all'URL `/articolo-seo/sam-a-fruit-attraction-2026/` (200 OK).

---

## 113. Pubblicazione articolo News — "SAM a Macfrut 2026: innovazione, partnership e nuove opportunità nel mondo del packaging"

**Richiesto.** Pubblicazione e formattazione dell'articolo Macfrut con il testo commerciale completo e la foto da `SAM SUISSE/NEWS/WhatsApp Image 2026-04-27 at 09.22.46.jpeg`.

**Fatto.**
1. **Importazione immagine:**
   - Immagine salvata in `assets/img/news/sam-a-macfrut-2026.jpeg` e collegata come immagine in evidenza (featured image) al post.
2. **Formattazione Articolo (`post_type: articolo-seo`, ID #26249):**
   - Titolo: *"SAM a Macfrut 2026: innovazione, partnership e nuove opportunità nel mondo del packaging"*.
   - Testo editoriale strutturato con blocchi Gutenberg, elenco dettagliato delle soluzioni Sorma Group per ortofrutta (confezionatrici per reti/flowpack/carta, retinatrici, linee compostabili mono-materiale, etichette e sistemi custom), e bottone CTA per informazioni.
   - Posizionato cronologicamente in prima pagina subito dopo Fruit Attraction.

**Verifica.** Articolo attivo e verificato su `/articolo-seo/sam-a-macfrut-2026-innovazione-partnership-e-nuove-opportunita-nel-mondo-del-packaging/`, visibile in seconda posizione su `/infonews/` e nel teaser della Home page (200 OK).

---

## 114. Pubblicazione articolo News — "SAM: Partner Ufficiale di Sorma Group in Svizzera"

**Richiesto.** Pubblicazione e formattazione dell'articolo di partnership Sorma Group con testo commerciale completo e foto da `SAM SUISSE/NEWS/WhatsApp Image 2026-08-27 at 10.48.07.jpeg`.

**Fatto.**
1. **Importazione immagine:**
   - Immagine salvata in `assets/img/news/sam-sorma-partner-ufficiale.jpeg`, importata nel catalogo media WordPress (#27048) e associata come immagine in evidenza (featured image).
2. **Formattazione Articolo (`post_type: articolo-seo`, ID #25975):**
   - Titolo: *"SAM: Partner Ufficiale di Sorma Group in Svizzera – Soluzioni di macchine e assistenza tecnica su tutto il territorio"*.
   - Testo editoriale strutturato con blocchi Gutenberg, titoli di sezione H3, punti elenco sulle linee "chiavi in mano", assistenza tecnica su tutto il territorio svizzero e bottone CTA per richiedere una consulenza SAM.
   - Posizionato cronologicamente al 3° posto nella top news.

**Verifica.** Verificato su `/articolo-seo/sam-partner-ufficiale-di-sorma-group-in-svizzera-soluzioni-di-macchine-e-assistenza-tecnica-su-tutto-il-territorio/`, su `/infonews/` e nel carosello/griglia news della Home Page (200 OK).

---

## 115. Pubblicazione articolo News con Video — "Prima installazione del peso combinato Bulltec in Svizzera"

**Richiesto.** Pubblicazione dell'articolo di case history per l'installazione del peso combinato Bulltec a Salmsach con la foto (`WhatsApp Image 2026-08-27 at 11.20.41.jpeg`) e il video sul campo inviato dal cliente (`jonas video.mp4`) situati in `SAM SUISSE/NEWS/1`.

**Fatto.**
1. **Importazione Media:**
   - Foto copertina salvata in `assets/img/news/bulltec-salmsach-installazione.jpeg` e registrata nel catalogo media WordPress (attachment ID #27056).
   - Video reale salvato in `assets/video/news/bulltec-jonas-salmsach.mp4` e registrato nel catalogo media (attachment ID #27064).
2. **Creazione Articolo (`post_type: articolo-seo`, ID #27072, slug `/prima-installazione-peso-combinato-bulltec-svizzera/`):**
   - Titolo: *"Prima installazione del peso combinato Bulltec in Svizzera"*.
   - Testo editoriale strutturato con blocchi Gutenberg, elenco vantaggi (precisione, riduzione giveaway/scarti, continuità produttiva), sezione di ringraziamento e blocco `<video>` nativo con controlli HTML5, poster e didascalia dedicata al video di Jonas.
   - Bottone CTA per richiesta consulenza pesatura personalizzata.

**Verifica.** Articolo verificato su `/articolo-seo/prima-installazione-peso-combinato-bulltec-svizzera/`, con player video funzionante ed elenco attivo su `/infonews/` (200 OK).

---

## 116. Link Footer "Area Riservata" — Aggiornamento a `tw-login`

**Richiesto.** Modificare il link dell'Area Riservata nel footer indirizzandolo a `tw-login` anziché a `wp-admin`.

**Fatto.**
- In `footer.php`, aggiornato il valore di `$reserved` da `admin_url()` a `home_url( '/tw-login/' )`.

**Verifica.** Verificato tramite curl l'output del footer della Home page e delle pagine interne: `<a class="footer-reserved" href="http://localhost:8000/samswiss/tw-login/">` (200 OK).

---

## 117. Registrazione completa di tutti i Media e Video nel Backend WordPress

**Richiesto.** Registrare tutti i media, video e copertine nella libreria multimediale di WordPress (`wp-admin → Media`) in vista del deploy definitivo da locale al server live.

**Fatto.**
- Eseguito script di indicizzazione e registrazione massiva:
  - Registrati **408 nuovi elementi** multimediali in `wp_posts` con post_type `attachment`.
  - Inclusi tutti i 47 video MP4 delle 9 schede tecnologie (Flow-Pack, Peso combinato, Termosigillatura, Fine Linea Sorma, MAP, Skin, ecc.).
  - Incluse tutte le 21 macchine dello slider Hero e le 9 copertine tecnologia.
  - Generati automaticamente tutti i metadati e i formati miniatura (`_wp_attachment_metadata`) tramite API nativa WordPress.
- Il totale dei media registrati nel database per il sito SAM Swiss è passato da 1.167 a **1.576 elementi**.

**Verifica.** Verificato il conteggio finale da WP-CLI (`1576 attachment`) e la navigabilità delle pagine / player video senza anomalie (200 OK).

---

## 118. Risoluzione Percorsi Video per Server Live e Pacchetto Video Dedicato

**Problema riscontrato.** Sul server live, esportando solo il tema o il database, i video delle tecnologie risultavano mancanti. Questo avveniva per due motivi:
1. **Dimensione dei video:** I 47 video MP4 pesano **2.3 GB**, pertanto non possono essere inclusi nello zip del tema (`samswiss-child-theme.zip`, ~10 MB) che viene caricato da WordPress via interfaccia web.
2. **Differenza di percorsi:** In locale l'ambiente è WordPress Multisite (`wp-content/uploads/sites/17/tecnologie/`), mentre in produzione il server potrebbe essere sia un sito singolo (`wp-content/uploads/tecnologie/`) sia un subsite.

**Fatto.**
1. **Risolutore URL Intelligente Multi-Percorso (`inc/tecnologie.php`):**
   - Aggiornata la funzione `samswiss_tech_media_url()`: ora controlla automaticamente nell'ordine:
     - Cartella upload standard corrente (`wp_upload_dir()['basedir'] . '/tecnologie/...'`)
     - Cartella root per installazioni singole (`wp-content/uploads/tecnologie/...`)
     - Sottocartella multisite legacy (`wp-content/uploads/sites/17/tecnologie/...`)
   - In questo modo, su qualsiasi server (singolo o multisite), appena la cartella `tecnologie` viene caricata in `uploads`, **tutti i video funzionano all'istante senza modificare una sola riga di codice o di database**.
2. **Generazione Archivio `uploads-tecnologie.zip` (2.3 GB):**
   - Creato l'archivio completo in:
     - `/Users/frino/kDrive/Common documents/Div.4 Delivery/SAM SUISSE/uploads-tecnologie.zip`
     - `/Users/frino/kDrive/Common documents/Div.4 Delivery/Kyle AI Dev/uploads-tecnologie.zip`
   - Pronto per essere estratto direttamente nella cartella `wp-content/uploads/` del server live tramite cPanel File Manager, SSH (`unzip`) o caricato via FTP/FileZilla.

**Verifica.** Verificata la corretta risoluzione locale con fallback automatico sia su multisite che su single-site (200 OK).

---

## 110. Media personalizzati per la sezione "Scegli il tuo settore" (Homepage)

**Richiesto.** Sostituire le immagini automatiche delle macchine nella griglia a 3 colonne "SCEGLI IL TUO SETTORE" con le immagini fornite dall'utente per i tre comparti alimentari (Ortofrutta, Gastronomia/4ª Gamma, Carne/Pesce/Caseario).

**Fatto.**
1. **Archiviazione asset nel tema (`assets/img/settori/`):**
   - Inseriti i 3 file ad alta risoluzione (1672×941) all'interno del tema child:
     - `ortofrutta.jpeg` per **Ortofrutta**
     - `gastronomia-4-gamma.jpeg` per **Gastronomia, Panetteria e IV Gamma**
     - `carne-pesce-caseario.jpeg` per **Carne, Pesce e Caseario**
   - Seguendo la regola architetturale del tema (punto 9 di AGENTS.md), le immagini viaggiano dentro lo zip del tema e non dipendono dalla cartella uploads o dal database.
2. **Aggiornamento template (`template-parts/pages/macchine-confezionatrici.php`):**
   - Aggiornato l'array `$sectors` per associare ciascuna card al proprio asset locale tramite `samswiss_shipped_image()`.
   - Mantenuto il fallback dinamico su post macchine qualora l'asset non fosse presente.
3. **Sincronizzazione e pacchettizzazione:**
   - Versione tema portata a `1.18.32`.
   - Sincronizzato con Docker e cartelle kDrive.
   - Rigenerato lo zip `samswiss-child-theme.zip`.

---

## 111. Allineamento perfetto e proporzioni uniformi per le card delle Tecnologie

**Richiesto.** "trova una soluzione per fare in modo che le immagini siano più allineate e della stessa misura" nella griglia delle tecnologie ("Cerchi una tecnologia specifica?").

**Problema riscontrato.**
1. **Disallineamento verticale:** I titoli avevano lunghezze differenti (da 1 a 3 righe), spostando verso il basso o verso l'alto il riquadro dell'immagine a ogni card con un salto fino a 45px. Anche i testi descrittivi avevano lunghezze variabili, disallineando le frecce verdi sul fondo.
2. **Disparità visiva delle immagini:** Alcuni file erano quadrati (1:1) o verticali (3:4, 4:5) o avevano ampi margini vuoti trasparenti (es. `confezionamento-in-rete.webp` con i limoni che occupavano solo il ~37% dell'area rispetto all'85% delle altre confezioni).

**Fatto.**
1. **Normalizzazione immagini (1200×900, 4:3 esatto):**
   - Tutte le 9 immagini della cartella `assets/img/tecnologie/` sono state normalizzate e ritagliate a un rapporto esatto di 4:3 con scala del soggetto bilanciata (75-85% del canvas).
   - `confezionamento-in-rete.webp`: eliminati i margini vuoti, limoni centrati e ingranditi per pareggiare la grandezza di mele, salmone e fragole.
   - `peso-combinato.jpeg`, `fine-linea-pallettizzazione.jpeg`, `pesatura-ed-etichettatura.jpeg`: inquadrature centrate e proporzionate a 4:3.
2. **Allineamento geometrico CSS (`assets/css/home-swiss.css`):**
   - `.swiss-solution`: `height: 100%` con flex stretch per pareggiare tutte le colonne di ogni riga.
   - `.swiss-solution__title`: altezza fissa `2.8em` con flexbox centrato, garantendo che ogni riquadro immagine inizi allo **stesso identico pixel orizzontale**.
   - `.swiss-solution__media`: box con `aspect-ratio: 4 / 3` e background bianco puro.
   - `.swiss-solution__photo`: `object-fit: cover; aspect-ratio: 4 / 3` per una riempitura perfetta.
   - `.swiss-solution__text`: `min-height: 4.2em` per allineare l'area di testo.
   - `.swiss-solution__arrow`: `margin-top: auto` per ancorare le frecce esattamente alla stessa linea di base.
3. **Sincronizzazione e packaging:**
   - Tema portato a `1.18.33`.
   - Sincronizzato con Docker e kDrive.
   - Ricostruito `samswiss-child-theme.zip`.

**Verifica.** Sezione verificata via browser locale: tutti i 9 box immagine risultano perfettamente allineati sulla stessa riga orizzontale e i soggetti hanno proporzioni coerenti.

---

## 112. Scheda completa "Confezionamento in Rete" con testi ufficiali e 8 video dimostrativi

**Richiesto.** Integrazione del materiale da `SAM SUISSE/transfer-01a066b8` e del testo fornito per la pagina dedicata `/tecnologie/confezionamento-in-rete/`.

**Fatto.**
1. **Contenuto strutturato (`inc/tecnologie.php`):**
   - **Hero:** Titolo "Confezionamento in Rete", sottotitolo "Visibilità, traspirabilità e valorizzazione del prodotto" ed introduzione completa con partnership tecnologica Sorma Group in Svizzera.
   - **Caratteristiche e opzioni:** Rete tessuta/estrusa, bande personalizzabili, manico, etichettatura, stampa su confezione, differenti formati e materiali sostenibili.
   - **Automazione e integrazione:** Soluzioni da macchina stand-alone a linee complete (pesatura, alimentazione, trasporto, etichettatura e fine linea).
   - **Video Showcase (8 video interattivi):**
     - Confezionamento Arance in Rete (`ARANCE.RETE.mp4`)
     - Linea Confezionamento Arance (`ARANCE.mp4`)
     - Confezionamento Carote (`CAROTE.mp4`)
     - Frutti in Linea in Rete (`FRUTTI_INLINEA_RETE.mp4`)
     - Confezionamento Lime (`LIME_RETE.mp4`)
     - Confezionamento Limoni in Rete (`LIMONI.RETE.mp4`)
     - Confezionamento Mele (`MELE_RETE.mp4`)
     - Confezionatrice in Rete Automatica (`RETE.mp4`)
   - **Callout di consulenza:** "Una soluzione completa per la tua produzione" (dalla pesatura alla pallettizzazione).
   - **Materiali e packaging Sorma:** Dettaglio per Sormapaper, Sormacompostabile, Sormapeel, Mono Polimero, fornitura materiali di consumo e personalizzazione punto vendita.
   - **Citazione / Philosophy:** "La soluzione giusta parte dal prodotto: non esiste una rete adatta a tutto...".
   - **Settori e applicazioni:** Ortofrutta, agrumi, patate/cipolle, mele, pomodori/zucchine, IV gamma e packaging sostenibile.
2. **Organizzazione media e video:**
   - I video sono stati copiati nei percorsi di upload Docker (`uploads/sites/17/tecnologie/confezionamento-in-rete/` e fallback `uploads/tecnologie/confezionamento-in-rete/`).
   - Copiati anche in kDrive `SAM SUISSE/tecnologie/confezionamento-in-rete/` e creato `confezionamento-in-rete.zip` per facilitare il caricamento rapido sul server di produzione.
3. **Sincronizzazione e packaging:**
   - Versione tema aggiornata a `1.18.34`.
   - Sincronizzato con Docker e kDrive.
   - Ricreato lo zip del tema `samswiss-child-theme.zip`.

---

## 113. Risoluzione video per ambienti Live senza accesso FTP (Fallback Libreria Media)

**Problema riscontrato.** Sul server di produzione i video dimostrativi MP4 non si vedono (il player resta vuoto o in errore 404). I file video non possono essere inclusi nello zip del tema (pesano centinaia di MB) e senza credenziali FTP l'utente non ha un canale diretto per caricare cartelle su disco del server.

**Soluzione architetturale integrata (`inc/tecnologie.php`):**
- Aggiornata la funzione `samswiss_tech_media_url()`: se un video non è presente su disco nella cartella `uploads/tecnologie/`, ora esegue una ricerca automatica nella **Libreria Media di WordPress** (`wp_posts` / `wp_postmeta`) per nome file (`ARANCE.RETE.mp4`, `LIMONI.RETE.mp4`, ecc.), con cache a livello di richiesta.
- **Vantaggio operativo:** L'utente o il cliente può caricare i singoli video MP4 direttamente da `wp-admin → Media → Aggiungi nuovo file dei media` (ciascun video pesa 14–27 MB, ampiamente sotto il limite standard di caricamento di WordPress). Non appena caricati, il player della pagina tecnologia li aggancia e li riproduce all'istante, senza richiedere FTP, plugin esterni o modifiche al database.
- È sempre supportato anche il metodo tramite caricamento cartella/ZIP (`wp-content/uploads/tecnologie/`) via plugin "WP File Manager" o cPanel File Manager.

---

## 114. Supporto per la sanitizzazione dei nomi file con doppio punto (`sanitize_file_name`)

**Problema riscontrato.** Sul server live, caricando i video nella Libreria Media, la maggior parte dei video funzionava ma due risultavano non collegati: `ARANCE.RETE.mp4` e `LIMONI.RETE.mp4`.
WordPress applica `sanitize_file_name()` sui file con estensione multipla o punti intermedi, rinominandoli automaticamente in `ARANCE.RETE_.mp4` e `LIMONI.RETE_.mp4`. La query di ricerca precedente cercava solo il nome esatto con il punto, non trovando la versione con l'underscore aggiunta da WordPress.

**Fatto.**
- Aggiornata la funzione `samswiss_tech_media_url()` in `inc/tecnologie.php`:
  1. Ora verifica sia su filesystem che nella Libreria Media sia il nome originale (`ARANCE.RETE.mp4`), sia il nome sanitizzato da WordPress (`sanitize_file_name()` -> `ARANCE.RETE_.mp4`), sia la radice del nome file (`ARANCE.RETE`).
  2. Aggiunto il fallback anche su disco locale e multisite per entrambe le nomenclature.
- Versione tema portata a `1.18.36`.
- Sincronizzato con Docker e kDrive.
- Ricreato lo zip del tema `samswiss-child-theme.zip`.

---

## 115. Scheda completa "Confezionamento Stretch" con testi ufficiali e 4 video dimostrativi

**Richiesto.** Integrazione del materiale da `SAM SUISSE/stretch` e dei testi forniti per la pagina `/tecnologie/confezionamento-stretch/`, garantendo la visualizzazione dei video sia in locale che sul server live.

**Fatto.**
1. **Contenuto strutturato (`inc/tecnologie.php`):**
   - **Hero:** Titolo "Confezionamento Stretch", sottotitolo "Semplice, versatile e pensato per valorizzare il prodotto fresco" e introduzione completa sul confezionamento in vaschetta con film estensibile.
   - **Caratteristiche e prodotti idonei:** Carne rossa/bianca, pollame, pesce, formaggi, frutta e verdura, gastronomia, pane e prodotti freschissimi.
   - **Automazione:** Riquadro per soluzioni da macchina singola automatica a linee complete con pesatura, prezzatura ed etichettatura integrata.
   - **Video Showcase (4 video dimostrativi):**
     1. Confezionamento Stretch Automatico (`stretch_packaging.mp4`)
     2. Stretch Packaging per Frutta (`stretch_packaging_fruit.mp4`)
     3. Carne, Frutta e Verdura in Stretch (`stretch_packaging_meat_fruit_veg.mp4`)
     4. Avvolgimento Stretch ad Alta Velocità (`stretch_wrapping.mp4`)
   - **Callout di consulenza:** "Dalla macchina al confezionamento finito" (analisi prodotto, vaschetta, film, formato e capacità produttiva con ricambi e assistenza in tutta la Svizzera).
   - **Punti di forza e materiali (Griglia Vantaggi):**
     - Protezione del prodotto da contaminazioni esterne
     - Presentazione ottimale (trasparenza, brillantezza e aderenza)
     - Grande flessibilità su differenti formati
     - Processo semplice e veloce senza preriscaldamento saldatura
     - Ottimizzazione dei materiali ed elevata estensibilità
     - Film e vaschette: gamma completa (neutri, stampati, PE, compostabili, riciclabili, vaschette cartone, cellulosa, PET)
   - **Citazione / Philosophy:** "Contattaci e raccontaci cosa vuoi confezionare: studiamo insieme la soluzione Stretch più adatta alla tua produzione."
   - **Settori e applicazioni:** Carni, pollame, pesce, formaggi, ortofrutta, gastronomia, forni e GDO.
2. **Organizzazione media e video per il Live:**
   - I 4 video sono stati copiati nei percorsi di upload Docker (`uploads/sites/17/tecnologie/confezionamento-stretch/` e fallback `uploads/tecnologie/confezionamento-stretch/`).
   - Copiati nella cartella kDrive `SAM SUISSE/tecnologie/confezionamento-stretch/`.
   - Creato l'archivio ZIP pronto per l'estrazione: `SAM SUISSE/tecnologie/confezionamento-stretch.zip` (41 MB).
   - Grazie al resolver con fallback automatico sulla Libreria Media, i video possono essere caricati sul server live sia trascinandoli in **Media → Aggiungi nuovo**, sia estraendo lo ZIP con WP File Manager.
3. **Sincronizzazione e packaging:**
   - Versione tema aggiornata a `1.18.37`.
   - Sincronizzato con Docker e kDrive.
   - Ricreato lo zip del tema `samswiss-child-theme.zip`.

---

## 116. Content Auto-Seeder Unificato per il Live (News e Macchine d'Occasione)

**Richiesto.** I nuovi articoli creati in locale non erano visibili sul sito live. Fare in modo che caricando il pacchetto ZIP del child theme (`samswiss-child-theme.zip`) sul sito live, il tema importi e crei automaticamente tutti i nuovi articoli (News e Occasioni) completi di immagini in evidenza e video.

**Causa del problema.**
1. I 4 nuovi articoli editoriali (*Fruit Attraction 2026*, *Macfrut 2026*, *Sorma Group Partner Ufficiale*, *Prima installazione Bulltec Salmsach*) di tipo `articolo-seo` erano stati salvati unicamente nel database locale Docker: non esisteva alcuna routine nel tema per crearli sul database live all'attivazione o aggiornamento.
2. In `inc/second-hand-seed.php` era presente un controllo prematuro su `vg-500` con interruzione anticipata: se quel singolo post risultava già presente sul live da una migrazione precedente, lo script abortiva senza importare le restanti 5 macchine.
3. Il markup dell'articolo Bulltec conteneva URL statici a `localhost:8000/samswiss/` per video, poster e pagina contatti.

**Fatto.**
1. **Dati Contenuto Unificati (`inc/content-data.php`):**
   - Centralizzato l'elenco dei 10 articoli con titoli, slug, date, tassonomie, contenuti Gutenberg e riferimenti agli asset:
     - **4 Articoli News (`articolo-seo`):**
       - `sam-a-fruit-attraction-2026`: invito fiera Madrid, recapito Rafaela Mehmeti, featured image `fruit-attraction-sam-sa.jpeg`.
       - `sam-a-macfrut-2026-innovazione-partnership-e-nuove-opportunita-nel-mondo-del-packaging`: panoramica fiera, soluzioni Sorma, CTA contatti dinamica, featured image `sam-a-macfrut-2026.jpeg`.
       - `sam-partner-ufficiale-di-sorma-group-in-svizzera-soluzioni-di-macchine-e-assistenza-tecnica-su-tutto-il-territorio`: partnership ufficiale Sorma, tag `sorma-group`, CTA contatti dinamica, featured image `sam-sorma-partner-ufficiale.jpeg`.
       - `prima-installazione-peso-combinato-bulltec-svizzera`: case history Salmsach, featured image `bulltec-salmsach-installazione.jpeg`, video sul campo incorporato `bulltec-jonas-salmsach.mp4` e CTA dinamica.
     - **6 Macchine d'Occasione (`post`):**
       - `confezionatrice-automatica-stretch-doccasione`
       - `macchina-confezionatrice-doccasione-revisionata-pronta-uso`
       - `confezionatrice-termosaldatrice-da-banco-sam-in-offerta`
       - `pesatrice-industriale-doccasione-revisionata-garantita`
       - `dream-700-macchina-doccasione-revisionata-garantita`
       - `vg-500-termosigillatrice-semiautomatica-doccasione`
       - Categorie assegnate: `packaging-lines` e `second-hand`.
2. **Motore Auto-Seeder Intelligente e Idempotente (`inc/content-seed.php`):**
   - Esecuzione su hook `init` (priorità 25) con versione `samswiss_content_seeded_v1_18_38`.
   - Controllo puntuale per ciascun articolo (nessun early-return globale).
   - Se l'articolo esiste già: verifica che la thumbnail sia valida e presente su disco; in caso contrario la ripristina attingendo dagli asset del tema (`samswiss_seed_ensure_attachment`).
   - Se l'articolo manca:
     - Sostituisce i placeholder `{{SITE_URL}}` con `home_url()` dinamico.
     - Copia automaticamente l'immagine dal tema alla cartella `wp_upload_dir()`, crea il post attachment, genera i metadati e imposta la featured image.
     - Per l'articolo con video (Bulltec), copia il file MP4 negli upload del sito e aggiorna l'URL nel blocco `<video>` Gutenberg.
     - Crea le categorie e i tag se non ancora esistenti.
     - Imposta la lingua italiana su WPML (`wpml_set_element_language_details`) per garantire la corretta visualizzazione nella versione IT del sito.
   - Possibilità di forzare la riesecuzione per amministratori tramite query param `?samswiss_reseed=1`.
3. **Integrazione e Aggiornamento Versione:**
   - Inserito `inc/content-seed.php` nel caricatore principale in `functions.php`.
   - Mantenuto `inc/second-hand-seed.php` come wrapper compatibile.
   - Versione tema portata a `1.18.38` in `style.css`.
   - Sincronizzato con DockerData e kDrive, e ricreato `samswiss-child-theme.zip`.

**Verifica.**
- Verificata l'esecuzione del seeder con WP-CLI su ambiente Docker: tutti i 10 post risultano esistenti, pubblicati, con miniature collegate e funzionanti.
- Sul sito live: basterà caricare `samswiss-child-theme.zip` (v1.18.38); alla prima richiesta HTTP tutti gli articoli e le immagini mancanti verranno creati automaticamente in database.

---

## 117. Esclusione Front-End Linea Quark e Mantecatori Easy (Preservati per Nuovo Sito Gelateria)

**Richiesto.** La linea Quark e i Mantecatori Easy devono essere tolti dal sito SAM Swiss poiché confluiranno nel nuovo sito dedicato alla gelateria. I contenuti, le immagini, le brochure e i dati devono però rimanere preservati nel database e in bacheca WordPress per permetterne l'esportazione completa verso il nuovo sito.

**Fatto.**
1. **Filtro Front-End Trasparente (`inc/gelateria-filter.php`):**
   - Identificazione dinamica di tutti i post correlati (51 post totali, compresi Quark 1, 2, 3, Mantecatori Easy 3, 4, 5, bozze editoriali e tutte le rispettive traduzioni multilingua WPML).
   - Hook `pre_get_posts`: esclude automaticamente tutti i post della gelateria da qualsiasi query front-end (catalogo `/category/packaging-lines/pane-pasticceria-gelateria/`, ricerche, archivi, feed e widget).
   - Hook `template_redirect`: protegge l'accesso diretto agli URL singoli, reindirizzando i visitatori anonimi alla categoria principale, ma lasciando libero accesso e anteprima ad amministratori ed editori (`current_user_can('edit_posts')`).
   - Zero modifiche distruttive: in `wp-admin` e negli strumenti di esportazione di WordPress (`Tools → Export`) tutti i contenuti rimangono visibili, modificabili ed esportabili al 100%.
2. **Pacchetto di Esportazione per il Nuovo Sito Gelateria (`EXPORT GELATERIA/`):**
   - Creato il pacchetto pronto per il rilascio in `kDrive/Common documents/Div.4 Delivery/SAM SUISSE/EXPORT GELATERIA/`:
     - **`samsa-gelateria-export.xml`** (376 KB): file standard WordPress WXR pronto per essere importato su qualsiasi nuova installazione WordPress con tutti i 51 post, traduzioni WPML, categorie e metadati.
     - **`MEDIA/`**: cartella con tutte le 12 immagini originali in alta risoluzione (Quark 1, 2, 3, Mantecatori Easy) e le brochure tecniche ufficiali in formato PDF.
     - **`LEGGIMI.md`**: guida passo-passo per l'importazione nel nuovo sito.
3. **Aggiornamento Tema e Packaging:**
   - Inserito `inc/gelateria-filter.php` in `functions.php`.
   - Versione tema aggiornata a **1.18.39** in `style.css`.
   - Sincronizzato su Docker e kDrive.
   - Rigenerato il file `samswiss-child-theme.zip` (v1.18.39).

**Verifica.**
- Categoria `/category/packaging-lines/pane-pasticceria-gelateria/`: i post visibili scendono da 29 a 23, con rimozione totale di Quark e Mantecatori dal catalogo.
- Ricerca front-end per "quark" o "mantecatore": zero macchine gelateria restituite al pubblico.
- Database e pannello admin: tutti i 51 record rimangono presenti e intatti.

---

## 118. Sincronizzazione Rigorosa delle Date di Pubblicazione degli Articoli

**Richiesto.** Le date di pubblicazione degli articoli sul sito live risultavano differenti rispetto a quelle stabilite in ambiente locale.

**Causa del problema.**
Quando gli articoli erano già stati creati sul database live o inseriti tramite precedenti migrazioni/importazioni, il seeder non aggiornava il campo `post_date` sui record preesistenti. Inoltre, `wp_insert_post` senza aggiornamento SQL diretto può subire slittamenti di fuso orario (`post_date_gmt`).

**Fatto.**
1. **Aggiornamento Seeder (`inc/content-seed.php`):**
   - Implementato l'allineamento deterministico di `post_date` e `post_date_gmt` direttamente sul database (`$wpdb->posts`) per tutti i 10 articoli definiti (News e Occasioni).
   - Aggiunto un dizionario di sincronizzazione delle date per tutti gli articoli editoriali del 2026 (*Fruit Attraction*, *Macfrut*, *Sorma Partner Ufficiale*, *Bulltec Salmsach*, *Frutta e Verdura*, *Packaging e Presentazione*, ecc.):
     - *SAM a Fruit Attraction 2026!* -> `2026-09-01 12:00:00`
     - *SAM a Macfrut 2026* -> `2026-08-28 10:00:00`
     - *SAM: Partner Ufficiale di Sorma Group* -> `2026-08-25 10:00:00`
     - *Prima installazione Bulltec Salmsach* -> `2026-08-20 10:00:00`
     - E tutte le date precedenti preservate esattamente come in locale.
   - Svuotamento della cache del post (`clean_post_cache`) a ogni aggiornamento.
   - Versione seeder incrementata a `1.18.40` per forzare l'esecuzione automatica al caricamento del tema sul live.
2. **Aggiornamento Tema e Packaging:**
   - Versione tema portata a **1.18.40** in `style.css`.
   - Sincronizzato con DockerData e kDrive.
   - Ricreato `samswiss-child-theme.zip` (v1.18.40).

**Verifica.**
- Eseguito il test di allineamento su Docker: tutte le date di `post_date` e `post_date_gmt` risultano sincronizzate al secondo.

---

## 119. Gestione Macchina d'Occasione in Evidenza sulla Home Page e 1ª Posizione nel Catalogo Usato

**Richiesto.** Permettere all'utente di cambiare da WordPress quale macchina d'occasione mostrare in evidenza sulla Home Page (nel box "MACCHINE D'OCCASIONE"), e fare in modo che la macchina scelta si posizioni automaticamente al 1° posto tra tutte quelle pubblicate nel catalogo (/second-hand/).

**Fatto.**
1. **Nuovo Modulo (`inc/featured-secondhand.php`):**
   - **Pannello di Gestione Dedicato:** Aggiunta voce di sottomenu in **Articoli → ⭐ Macchina in Evidenza** (`edit.php?page=samswiss-featured-machine`).
     - Mostra l'anteprima della macchina attualmente in evidenza (foto, titolo, data, link di modifica e link frontend).
     - Elenca tutte le macchine d'occasione della categoria `second-hand` con foto, titolo, data e stato attuale.
     - Permette di impostare qualsiasi macchina come evidenza con un semplice click sul pulsante "⭐ Metti in Evidenza".
     - Fornisce un pulsante per ripristinare la modalità automatica (macchina più recente con foto).
   - **Meta Box nel Post Editor:** Box laterale in `post.php` con checkbox *"Mostra in evidenza sulla Home Page"* per impostare/rimuovere lo stato di evidenza direttamente dalla modifica dell'articolo.
   - **Colonna Elenco Articoli:** Colonna *"⭐ Evidenza Home"* nella tabella `edit.php` con badge per identificare la macchina in evidenza.
   - **Ordinamento Automatico Frontend (`posts_clauses`):**
     - Clausola SQL dinamica: `CASE WHEN {$wpdb->posts}.ID = {$featured_id} THEN 0 ELSE 1 END ASC, {$wpdb->posts}.post_date DESC`
     - Assicura che la macchina selezionata compaia sempre al **1° posto (prima posizione)** sia nel catalogo `/second-hand/` sia negli archivi di categoria, mentre tutte le altre macchine continuano a seguire in ordine cronologico decrescente.
     - Nessuna duplicazione in caso di paginazione.
   - **Home Page (`template-parts/pages/macchine-confezionatrici.php`):**
     - Collegato a `samswiss_get_featured_secondhand_post()`, con fallback automatico alla macchina più recente se nessuna scelta manuale è stata definita.
2. **Aggiornamento Tema e Versioning:**
   - Registrato `inc/featured-secondhand.php` in `functions.php`.
   - Versione tema portata a **1.18.41** in `style.css`.
   - Sincronizzato con DockerData e kDrive.
   - Ricreato `samswiss-child-theme.zip` (v1.18.41).

**Verifica.**
- Testata l'impostazione della macchina da admin e via script.
- Verificato che la foto sulla Home Page si aggiorni istantaneamente.
- Verificato che nella pagina `/second-hand/` la macchina in evidenza sia posizionata in 1ª posizione assoluta nella griglia.

## 120. Home Page: Card Contatto WhatsApp al posto del buco nella sezione Tecnologie (v1.18.43)

**Richiesta utente:**
Nella Home Page (`/macchine-confezionatrici/`), nella griglia delle tecnologie, invece del buco/spazio vuoto accanto a "FINE LINEA E PALLETTIZZAZIONE", inserire la card di contatto WhatsApp con la foto di Rafaela Mehmeti (`contatta-whatsapp.jpg`) e il numero di telefono `0764678523` (`tel:0764678523`), secondo il mockup fornito.

**Cosa è stato fatto:**
1. **Integrazione Asset Portabile:**
   - Copiata l'immagine `contatta-whatsapp.jpg` all'interno del tema in `assets/img/contatta-whatsapp.jpg` per garantire portabilità totale senza dipendenze da uploads o database.
2. **Preservazione Integrale di Tutte le Tecnologie:**
   - Mantenute tutte e 9 le tecnologie dal catalogo (`confezionamento-in-rete`, `flow-pack`, `peso-combinato`, `pesatura-ed-etichettatura`, `confezionamento-stretch`, `sigillatura`, `map`, `skin`, `fine-linea-pallettizzazione`).
   - La card WhatsApp di Rafaela è stata aggiunta come 10ª card:
     - Riga 1: Confezionamento in Rete, Flow-Pack, Peso Combinato, Pesatura ed Etichettatura, Confezionamento Stretch.
     - Riga 2: Sigillatura, MAP, Confezionamento Skin, Fine Linea e Pallettizzazione, **Contattami su WhatsApp**.
     - Occupa esattamente il 5° slot della seconda riga, posizionandosi a fianco di "Fine Linea e Pallettizzazione", eliminando il buco.
3. **Card Contatto WhatsApp:**
   - Icona WhatsApp brand (`fab fa-whatsapp`) verde `#25d366`.
   - Titolo: `CONTATTAMI SU WHATSAPP`.
   - Foto di Rafaela (`contatta-whatsapp.jpg`) in formato 4:3 centrata.
   - Testo: `Hai bisogno di informazioni, un preventivo o assistenza? Scrivimi direttamente su WhatsApp.`
   - Freccia di azione `→`.
   - Link click-to-chat diretto: `https://wa.me/41764678523` con target `_blank` e `aria-label`/`title`.
4. **Stili CSS & Responsive (`assets/css/home-swiss.css`):**
   - Desktop: griglia 5 colonne (2 righe da 5, 10 card totali, zero buchi).
   - Tablet (`<= 1024px`): griglia 2 colonne (5 righe da 2, perfettamente bilanciata).
   - Mobile (`<= 600px`): colonna singola (`1fr`).
   - Hover dedicato su `.swiss-solution--whatsapp` con accenti WhatsApp green.
5. **Versioning e Deploy:**
   - Versione tema aggiornata a **1.18.43** in `style.css`.
   - Sincronizzato con DockerData (`/Users/frino/DockerData/wp-multisite/wp-content/themes/samswiss-child-theme/`) e kDrive (`Kyle AI Dev`).
   - Ricreato archivio `.zip` del tema.

**Verifica:**
- 10 card totali: tutte le 9 categorie presenti + card WhatsApp al 10° posto.
- Nessun buco visivo su desktop, tablet o mobile.
- Link funzionante verso `wa.me/41764678523`.

## 121. Pulizia Front-End Gelateria/Bar, Nuova Landing Page "Imballaggi e Consumabili" (GB Bernucci) e Aggiornamento 3 Settori Industriali (v1.18.44)

**Richiesta utente & brief cliente:**
1. Ripulire completamente il front-end dai prodotti e riferimenti di gelateria, bar e ingredienti (Quark, creme fredde, ginseng, granite, sorbetti, mantecatori) e rimuovere dal menu principale le vecchie voci obsolete ("Imballaggi e Monouso", "Ingredienti"), **preservando al 100% tutti i dati nel database** per la futura clonazione del sito dedicato alla gelateria.
2. Creare la nuova landing page dedicata `/imballaggi-e-consumabili/` con i materiali tecnici di consumo e la gamma completa **GB Bernucci** (SlimFresh, PaperSeal, PaperSeal Cook, PaperSeal Skin, Paper2Skin, vaschette PET/PP/cellulosa, ecc.).
3. Aggiornare le 3 pagine archivio di settore (Ortofrutta, Gastronomia/Panetteria/IV Gamma, Carne/Pesce/Caseario) con i nuovi testi commerciali, fasce prodotti, sottoblocchi tematici e card cliccabili verso le singole tecnologie.
4. Collegare la voce di menu "Imballaggi e Consumabili" e il logo GB Bernucci della Home Page alla nuova landing page.

**Cosa è stato fatto:**
1. **Filtro Front-End Gelateria ([`inc/gelateria-filter.php`](file:///Users/frino/Local-Github-Repos/wp-themes/child-themes/samswiss-child-theme/inc/gelateria-filter.php)):**
   - Estesa la funzione `samswiss_get_gelateria_excluded_post_ids()` per intercettare ed escludere automaticamente via `pre_get_posts` tutte le macchine da bar/gelateria (Quark 1-2-3, Easy 3-4-5, B-Express Ginseng/Orzo, Frozen 6.2, B-Cube 1-2-3) e i relativi post multilingua (68 articoli esclusi dalle query pubbliche).
   - Impostato reindirizzamento permanente 301 verso `/macchine-confezionatrici/` per visitatori non loggati che tentassero di accedere a singoli URL di tali macchine.
   - I dati nel database rimangono intatti e pronti per l'esportazione / duplicazione.
2. **Pulizia Menu Principale:**
   - Eliminate dal menu primario le vecchie voci di primo livello *"Imballaggi e Monouso"* e *"Ingredienti"*.
   - Aggiornata la voce *"Imballaggi e Consumabili"* (sotto SOLUZIONI) per puntare a `http://localhost:8000/samswiss/imballaggi-e-consumabili/`.
3. **Nuova Landing Page Imballaggi e Consumabili ([`template-parts/pages/imballaggi-e-consumabili.php`](file:///Users/frino/Local-Github-Repos/wp-themes/child-themes/samswiss-child-theme/template-parts/pages/imballaggi-e-consumabili.php)):**
   - Creata pagina WordPress ID 30738 (`imballaggi-e-consumabili`) e registrata in `samswiss_landing_map()`.
   - Implementato template con:
     - Hero con titolo, payoff, lede e intro commerciale.
     - Fascia badge orizzontale (film, reti, vaschette, buste sottovuoto, etichette, soluzioni carta/cellulosa).
     - Sezione GB Bernucci con logo ufficiale, badge partnership, payoff e 5 card di soluzioni innovative: **SlimFresh**, **PaperSeal**, **PaperSeal Cook**, **PaperSeal Skin**, **Paper2Skin**.
     - Box "Completano la gamma" (vaschette PET, PP, CPET, cellulosa, top film, buste sottovuoto).
     - Chiusura commerciale e bottoni di contatto preventivo e WhatsApp.
   - Creato foglio di stile dedicato [`assets/css/imballaggi-consumabili.css`](file:///Users/frino/Local-Github-Repos/wp-themes/child-themes/samswiss-child-theme/assets/css/imballaggi-consumabili.css).
   - Collegato il logo partner GB Bernucci della Home Page a `/imballaggi-e-consumabili/`.
4. **Presentazione Commerciale 3 Settori Industriali ([`inc/settori-data.php`](file:///Users/frino/Local-Github-Repos/wp-themes/child-themes/samswiss-child-theme/inc/settori-data.php) & [`category.php`](file:///Users/frino/Local-Github-Repos/wp-themes/child-themes/samswiss-child-theme/category.php)):**
   - **Ortofrutta:** titolo industriale, foto ortofrutta, testo SAM, fascia prodotti (Mele, Agrumi, Patate, ecc.) e 7 card tecnologie cliccabili verso le singole tecnologie (`/tecnologie/confezionamento-in-rete/`, `/tecnologie/flow-pack/`, ecc.).
   - **Gastronomia, Panetteria e IV Gamma:** titolo e intro flessibile, 3 blocchi visivi tematici (Gastronomia, Panetteria, IV Gamma) con elenco tecnologie predominanti cliccabili, e banner materiali di consumo con link a `/imballaggi-e-consumabili/`.
   - **Carne, Pesce e Caseario:** titolo e intro, 3 blocchi con icone (Carne, Pesce, Caseario), 6 tecnologie cliccabili nell'ordine richiesto (Skin, MAP, Stretch, Sigillatura, Pesatura/Etichettatura, Fine Linea) e box Assistenza in Svizzera.
   - Creato foglio di stile dedicato [`assets/css/settori-swiss.css`](file:///Users/frino/Local-Github-Repos/wp-themes/child-themes/samswiss-child-theme/assets/css/settori-swiss.css).
5. **Versioning e Deploy:**
   - Bump versione a **1.18.44** in `style.css`.
   - Sincronizzazione file con DockerData e kDrive.
   - Ricostruito archivio `.zip` del tema.

**Verifica:**
- `/category/packaging-lines/gastronomia-e-ristorazione/` mostra solo le 15 macchine da packaging industriale e nessuna macchina da bar/gelateria.
- Menu privo di "Ingredienti" e "Imballaggi e Monouso", con "Imballaggi e Consumabili" collegato alla nuova landing page.
- Nuova landing page `/imballaggi-e-consumabili/` attiva e responsive.

---

## 122. Separazione Totale Frontend Gelateria/Ingredienti & Salvaguardia Database per Duplicazione (v1.18.45)

**Obiettivo:**
Garantire che il sito SAM SUISSE presenti esclusivamente macchinari industriali, tecnologie di confezionamento e materiali di consumo professionali, ripulendo completamente il front-end da qualsiasi riferimento a gelateria, bar, granite, sorbetti e ingredienti, **senza eliminare nulla dal database** in vista della futura duplicazione per il sito dedicato a gelateria e ingredienti.

**Interventi:**
1. **Estensione Filtro Esclusioni Frontend ([`inc/gelateria-filter.php`](file:///Users/frino/Local-Github-Repos/wp-themes/child-themes/samswiss-child-theme/inc/gelateria-filter.php)):**
   - Aggiunto pattern matching su articoli, prodotti e tassonomie per gelateria, ingredienti, coppette, palette, granite e sorbetti (`%gelat%`, `%ingredient%`, `%coppetta%`, `%paletta%`, `%granit%`, ecc.).
   - Tutti i record (oltre 3600 prodotti, articoli di approfondimento, categorie e tag) rimangono intatti e visibili nel pannello di amministrazione (`wp-admin`), ma sono completamente invisibili e inaccessibili da visitatori non autenticati nel front-end.
2. **Redirect 301 Vecchia Landing Page Monouso & Ingredienti:**
   - La vecchia pagina `/sam-sa-ingredients-packaging/` (ID 215) e le relative versioni multilingua WPML vengono reindirizzate automaticamente con codice 301 alla nuova pagina commerciale `/imballaggi-e-consumabili/`.
   - Accessi diretti a vecchi articoli/prodotti di gelateria o ingredienti vengono reindirizzati con codice 301 a `/imballaggi-e-consumabili/` o `/macchine-confezionatrici/`.
3. **Pulizia Motore di Ricerca ([`search.php`](file:///Users/frino/Local-Github-Repos/wp-themes/child-themes/samswiss-child-theme/search.php) & [`inc/live-search.php`](file:///Users/frino/Local-Github-Repos/wp-themes/child-themes/samswiss-child-theme/inc/live-search.php)):**
   - Aggiornati i suggerimenti di navigazione rapida in `search.php`: rimosso "Ingredienti gelateria e pasticceria", inseriti "Imballaggi e consumabili" e "Macchine d'occasione".
   - Aggiornati i testi guida e placeholder del motore live search da *"Macchine, imballaggi, ingredienti…"* a *"Macchine, imballaggi, consumabili…"*.
4. **Versioning e Sincronizzazione:**
   - Bump versione a **1.18.45** in `style.css`.
   - Sincronizzazione `rsync` verso DockerData e kDrive, rigenerazione degli archivi zip.

---

## 123. Automazione Totale Deploy su Live, Sanitizzazione Dinamica Menu & Fix Contrasto Hover Pillole (v1.18.46)

**Obiettivo:**
1. Eliminare il bug di contrasto sulle caselle/pillole tecnologiche nei sotto-settori (es. Panetteria/Gastronomia), dove all'hover il testo spariva perché la regola globale `a:hover` forzava il testo dello stesso verde lime del background.
2. Rendere il tema completamente autonomo per il rilascio su produzione (LIVE) senza dipendere da migrazioni del database o da modifiche manuali ai menu in `wp-admin`:
   - Rimuovere automaticamente da qualsiasi menu (primario, mobile, categorie, footer) qualsiasi residuo di "Imballaggi e Monouso", "Ingredienti" e le vecchie categorie dismesse ("Pane pasticceria gelateria", "Quarta gamma", "Caseario").
   - Imporre nel `category-menu` (barra rossa degli archivi) la sola presenza dei 3 macro-settori industriali ufficiali: *Ortofrutta*, *Gastronomia, Panetteria e IV Gamma*, *Carne, Pesce e Settore Caseario*.
   - Auto-iniettare "Imballaggi e Consumabili" sotto "Soluzioni" se non presente nel database del server di produzione.
   - Creare automaticamente la pagina `/imballaggi-e-consumabili/` (`wp_insert_post`) e fornire routing virtuale per garantire che restituisca sempre HTTP 200 senza richiedere passaggi manuali.
   - Reindirizzare via 301 i vecchi slug di categoria dismessi (`pane-pasticceria-gelateria`, `quarta-gamma-gdo`, `caseario`) verso i nuovi macro-settori unificati.

**Interventi:**
1. **Fix Contrasto Hover Pillole ([`assets/css/settori-swiss.css`](file:///Users/frino/Local-Github-Repos/wp-themes/child-themes/samswiss-child-theme/assets/css/settori-swiss.css)):**
   - Assegnato al selettore `.samswiss-child-theme a.samswiss-tech-pill:hover` uno sfondo scuro ad alto contrasto (`#1e293b !important`) e testo bianco candido (`#ffffff !important`).
   - Il testo rimane perfettamente leggibile e nitido al 100% durante l'hover o il focus.
2. **Modulo Bootstrap e Sanitizzatore Menu ([`inc/consumabili-bootstrap.php`](file:///Users/frino/Local-Github-Repos/wp-themes/child-themes/samswiss-child-theme/inc/consumabili-bootstrap.php)):**
   - Implementato `samswiss_clean_unwanted_nav_menu_items` su `wp_nav_menu_objects` (priority 25).
   - Implementato `samswiss_get_official_sectors_nav_items` per generare i 3 settori nel `category-menu`.
   - Implementato `samswiss_redirect_merged_sectors` per 301 automatici da vecchie categorie.
   - Implementato `samswiss_ensure_consumabili_page_exists` (idempotente su `init`) e `samswiss_virtual_consumabili_route` (su `template_include`).
3. **Resilienza Barra Settori ([`category.php`](file:///Users/frino/Local-Github-Repos/wp-themes/child-themes/samswiss-child-theme/category.php)):**
   - La barra categorie ora renderizza sempre i 3 settori industriali con evidenziazione del settore attivo, anche nel caso in cui sul live non fosse ancora associato alcun menu alla posizione `category-menu`.
4. **Versioning e Deploy:**
   - Bump versione a **1.18.46** in `style.css`.
   - Rsync su DockerData e kDrive, ricompilati tutti i file `.zip`.





































## 124. Pagina Imballaggi e Consumabili: pillole materiali su una riga sola (v1.18.47)

**Obiettivo:** su desktop la settima pillola ("Soluzioni a base carta e cellulosa") andava a capo da sola sotto le altre sei. Gio ha chiesto che stiano tutte su una riga.

**Interventi ([`assets/css/imballaggi-consumabili.css`](assets/css/imballaggi-consumabili.css), sezione "2. Pills Bar"):**
- Contenitore della barra allargato a 1400px (solo per la barra pillole).
- `flex-wrap: nowrap` + `overflow-x: auto` con scrollbar nascosta: la riga non va mai a capo; sotto ~1250px scorre in orizzontale.
- Centratura tramite `margin-left/right: auto` su primo/ultimo `li` (evita il taglio del lato sinistro in caso di overflow).
- Font ridotto a `clamp(0.68rem, 0.2rem + 0.6vw, 0.78rem)`, padding 6px 13px, gap 8px. Sotto 960px font fisso 0.8rem.
- Bump versione **1.18.47**. Modifica applicata direttamente sul live (ticinoweb04) il 2026-09-14: va riportata nel repo prima del prossimo `sync.py`.

**Pillole cliccabili (stessa sessione):** su richiesta di Gio le pillole sono diventate link (`$material_pills` nel template). Destinazioni: Film estensibili/Buste sottovuoto → `#gamma` (box "Completano la gamma"), Vaschette/Soluzioni a base carta → `#bernucci`, Reti → pagina Sorma `#retinatrici`, Etichette e tracciabilità → categoria Pesatura ed Etichettatura, Soluzioni personalizzate → `#consulenza` (box finale preventivo/WhatsApp). Aggiunti gli id `gamma` e `consulenza` e `scroll-margin-top: 72px` sulle ancore. Hover/focus scuro (#1e293b) come le tech-pill dei settori, verde per la pillola eco.

## 125. Pagina Contatti: il form compare in tutte le lingue (v1.18.48)

**Problema:** il form «Scrivici» spariva in tutte le lingue tranne l'italiano. Il file `page-contatti.php` viene scelto da WordPress per slug (`contatti`); le traduzioni hanno altri slug (`kontakt`, `contact`, `kapcsolatok`, `contacte`, `kontakty`, quello russo) e ricadevano su `page.php`, che mostra solo il testo della pagina.

**Intervento ([`inc/contact-form.php`](inc/contact-form.php)):** filtro `template_include` (`samswiss_contact_page_template`) che per ogni traduzione della pagina Contatti (originale ID 569, riconosciuto anche per slug) carica `page-contatti.php`.

**Riportate dal live:** le modifiche della v1.18.47 (pillole di Imballaggi e Consumabili su una riga e cliccabili), che erano state fatte direttamente sul server e mancavano nel repo.

## 126. Gastronomia e Carne/Pesce/Caseario: macchine per tecnologia, testi nuovi, TOPLID PLUS (v1.22.0, ticket HT00568)

**Richiesta (Rafaela Sam, email del 01.12.2026):** completare le due pagine di settore: elenco macchine nell'ordine indicato, testi nuovi, foto e video senza marchio Fabbri, schede nuove (TOPLID PLUS, VR8 ADVANCE, CX DYNAMIC), TOPLID e DEDRA fuori catalogo, tutte le macchine nella stessa pagina divise per tecnologia senza paginazione, testo conclusivo con e-mail verkauf@samswiss.com.

**Tema (`inc/settori-data.php`, `category.php`, `assets/css/settori-swiss.css`):**
- `samswiss_sector_groups()`: gruppi per tecnologia e ordine delle macchine dei due settori; `samswiss_sector_machines()` le trova con il meta `_samswiss_machine_key` (una sola query, filtrata da WPML per lingua).
- `category.php`: i due settori mostrano un elenco unico a gruppi (Termosigillatrici, Flow-Pack, Pesatura/etichettatura/controllo, Stretch, Sottovuoto e manuali), con indice a pillole in cima e senza paginazione. Gastronomia ha in fondo il testo conclusivo con «Hai un progetto? Parliamone.» e mailto verkauf@samswiss.com. Le altre categorie e le lingue senza layout settore restano come prima.

**Contenuti (via wp-cli, `tools/samswiss-ht544/apply.php`, backup `~/backups/samswiss-ht544-20261204.sql.gz` su tw04):** 26 schede aggiornate con i testi della cliente (sottotitolo, descrizione, caratteristiche, applicazioni; dati tecnici esistenti mantenuti), foto nuove, 15 video mp4 caricati, loghi Fabbri/Caveco e «(Caveco)» tolti dai titoli (anche nelle traduzioni), categorie associate a entrambi i settori. Nuove schede: TOPLID PLUS, VR-8 Advance, CX DYNAMIC (queste due con immagine provvisoria). TOPLID e DEDRA (tutte le lingue) passati in bozza, non cancellati. Contenuti precedenti in `tools/samswiss-ht544/before/`.

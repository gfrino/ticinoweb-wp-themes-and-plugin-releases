
### Fixed
- **Avviso «printer disconnected» affidabile.** Il controllo ogni 30 minuti guarda ora quando la stampante ha contattato il sito l'ultima volta e avvisa solo dopo 5 minuti di silenzio. Prima poteva mandare un falso allarme (file di stato letto mentre veniva riscritto) e non avvisava se la stampante era davvero spenta. L'email riporta l'ora dell'ultimo contatto.
- **File di stato della stampante sempre completi.** Si sostituiscono in un colpo solo: chi li legge (avvisi, pagina impostazioni, stampa degli ordini) non li trova più vuoti per un istante.


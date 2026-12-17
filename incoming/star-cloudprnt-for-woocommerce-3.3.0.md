
### Added
- **Riga di comando per ticinoWEB (facoltativa, Windows).** Dopo il consenso all'assistenza remota, una seconda domanda chiede se ticinoWEB può usare anche la riga di comando del computer (Invio = sì), per controlli e riparazioni senza prendere lo schermo, anche con un assistente AI di ticinoWEB. Sì: si installa il server SSH di Windows, in ascolto solo sul computer stesso, che accetta solo le chiavi dei tecnici ticinoWEB e mai una password, e il computer tiene aperto un tunnel verso remote.ticinoweb.online. No: solo l'accesso allo schermo, come prima.
- Disinstallando «TW Assistenza remota» si chiude anche il tunnel, tornano le impostazioni SSH di prima e si toglie il server SSH se l'aveva aggiunto il programma.


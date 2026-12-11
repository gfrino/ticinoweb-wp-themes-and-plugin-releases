### Added
- `screenshot.png` 1200x900: copertina del tema con il logo del cliente (targa in ferro battuto, senza alterazioni) sui colori del tema.

### Fixed
- Footer: il link «Bacheca Redazione» puntava a `/wp-admin/`, che sul sito e' nascosto e ai visitatori dava 404. Ora e' «Area privata» e porta alla pagina di accesso reale (`wp_login_url()`, oggi `/tw-login/`). Il testo passa da `casa_dei_ponti_e()` (contesto `casa-dei-ponti:footer`): tw-translate-plus lo traduce alla prima visita di ogni lingua.


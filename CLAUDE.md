# FestaLive
- Tutta l'app sta in `index.html`. A ogni versione aggiornare il numero ovunque compare, le Novità nel codice, `CHANGELOG.md` e `README.md`.

## Grafica
- Per icone, disegni e interfaccia usare gli strumenti `gpverse-graphics` (collegati da `.mcp.json`). Le icone sono gratuite; per i disegni controllare prima `quota_status` e dire il costo in neuroni.
- Colori: fondo #1c0b16 e #2a1222, corallo #ff5a5f, oro #ffd23f, turchese #3fd2c7, testo #fbeff4.
- Icone: `generate_icon`, stile `semirealistico`, `colore` #ffd23f, `colore_linea` #fbeff4 (nella pagina diventa `currentColor`). Originali in `grafica/icone`.
- Il simbolo dell'app (palla da discoteca e microfono) resta quello attuale: `grafica/icona.svg`, misure pronte in `icons`.
- Sul computer serve `gpverse-engine` nella cartella personale (o la variabile `GPVERSE_ENGINE`) e la chiave salvata con `client/salva_chiave.py`. La chiave non va mai scritta nel progetto.

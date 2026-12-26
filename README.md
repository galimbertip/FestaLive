# FestaLive

**Una app GPverse per animare le feste.** Funziona interamente nel browser: niente installazioni e niente server, e i file audio restano sul tuo dispositivo.

Versione attuale: **V.1.3.1** (vedi [CHANGELOG.md](CHANGELOG.md))

## Modalità DJ
- **Doppio disco (deck A e B)**: play, cue, tempo ±10% e blocco della tonalità su ogni deck.
- **Mixer digitale**: per ogni canale gain, EQ a 3 bande con kill di bassi e alti, filtro passa-basso/passa-alto, pan, fader e VU meter. Master con VU stereo.
- **Crossfader** con tre curve (morbida, lineare, taglio netto), pulsante **Mix** (tasto M) e **Automix** dalla scaletta.
- **Scaletta della serata**: fasi (Aperitivo, Cena, Pista, Lenti, Gran finale), energia da 1 a 5, curva dell'energia e orari calcolati dall'inizio della serata. Ci sono anche brani "solo titolo" e il tasto "Copia scaletta".

## Modalità Karaoke
- Base musicale con la funzione **Togli la voce**.
- Testi sincronizzati (formato LRC) o a scorrimento manuale (barra spaziatrice), anche a schermo intero.
- Coda dei cantanti, voto della giuria da 1 a 10 e classifica della serata.

## Su PC
Su uno schermo 16:9 (da 1500 px di larghezza e almeno 880 px di altezza utile, oppure da 1280 × 1040 px) la console sta tutta in una schermata: deck A, mixer e deck B in alto e la scaletta in basso. Su schermi più bassi la pagina scorre, mentre su tablet e telefono i pannelli si impilano.

## Roadmap
- **Karaoke automatico**: carichi una canzone qualsiasi, l'app separa la base dalla voce, suona solo la base e ricava da sola il testo sincronizzato su cui cantare.

## Come si usa
Apri `index.html` in un browser moderno (Chrome, Edge, Safari o Firefox). Per usarla da più dispositivi puoi attivare GitHub Pages su questo repository (Settings → Pages → branch `main`).

## Versioni
Le versioni seguono lo schema `V.major.minor.patch`. Ogni rilascio è descritto in [CHANGELOG.md](CHANGELOG.md) e nella finestra "Novità" dell'app.

---
Prodotto da **GPverse**.

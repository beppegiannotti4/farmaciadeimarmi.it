# farmaciadeimarmi.it

Sito vetrina della Farmacia dei Marmi (Massa). Pagine HTML statiche con un solo `style.css`, pubblicate con GitHub Pages sul dominio `farmaciadeimarmi.it` (file `CNAME`).

## File

- `index.html`: home con servizi, orari e turni, promozioni in farmacia, chi siamo, contatti
- `privacy.html`: informativa privacy e cookie (il sito non usa cookie)
- `404.html`: pagina "non trovata"
- `style.css`: tutti gli stili; colori del logo in cima al file
- `img/`: logo completo, marchio (croce), scritta, immagine di anteprima per i social
- `favicon.svg`, `favicon.ico`, `apple-touch-icon.png`, `robots.txt`, `sitemap.xml`, `CNAME`

## Da completare

Tutto ciò che manca è evidenziato in giallo sul sito e scritto tra parentesi quadre, per esempio `[ORARIO]`:

- orari di apertura (settimana e riassunto in alto)
- link al calendario dei turni
- numero WhatsApp
- breve storia, numero di farmacisti, anno di apertura
- foto della farmacia, del team e dell'ingresso

## Aggiornare le promozioni

In `index.html`, sezione `id="promozioni"`: ogni promozione è un blocco `<article class="promo">`. Dentro la sezione c'è un modello da copiare. Le promozioni scadute vanno cancellate.

## Turni

`turni.js` contiene i turni del Comune di Massa (dal calendario ufficiale fino al 13/01/2028; manca il 07/11/2027 nel PDF) e mostra in automatico i turni di oggi e i prossimi della farmacia. `turni-farmacie-massa.pdf` è il calendario completo. Con un nuovo calendario vanno rigenerati i dati.

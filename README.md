# Il pannello dei server

Progetto didattico React + Vite in JavaScript, realizzato seguendo l'esercizio allegato.

## Avvio

```bash
npm install
npm run dev
```

Apri nel browser l'indirizzo locale mostrato da Vite.

## Build di produzione

```bash
npm run build
npm run preview
```

## Struttura

- `src/dati.js`: dati iniziali dell'esercizio (non modificare).
- `src/dati-blackout.js`: variante per la sfida del blackout (non modificare).
- `src/calcoli.js`: funzioni JavaScript pure per gli stati, i conteggi, la media, il più lento e la ricerca.
- `src/`: gli otto componenti richiesti, senza stato React.
- `src/App.css`: foglio di stile fornito nell'esercizio.
- `risposte.md`: traccia per le tre risposte conclusive.

## Provare la sfida del blackout

In `src/App.jsx`, cambia temporaneamente l'import dei dati da:

```js
from "./dati";
```

a:

```js
from "./dati-blackout";
```

Non modificare altro. Verifica che il pannello mostri tutti i server offline, media e server più lento non disponibili e zero avvisi. Poi ripristina `./dati`.

La griglia contiene intenzionalmente sei schede scritte esplicitamente, senza `map()`, come richiesto dall'esercizio.

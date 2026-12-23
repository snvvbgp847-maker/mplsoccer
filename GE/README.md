# GE Football Analysis

## Mappe con mplsoccer 1.8.2

Da Python usa `session(events, side=-1, category=-1)`. Passa gli eventi del backup GE. Per ciascuno servono side, p, x e y. La mappa usa 105 × 68 con origine in alto a sinistra. `side` e `category` accettano -1 per includere tutti i valori. Il risultato contiene il numero di eventi selezionati, quanti hanno coordinate valide e il PNG in base64. Senza posizioni il PNG è assente. `plot` accetta anche traiettorie di passaggio.

Il modulo è incluso nel [progetto centrale](https://github.com/snvvbgp847-maker/GE-Football-Analysis/tree/main/GE) insieme ai test. Si può usare anche separatamente con Python 3.12 importandolo dalla cartella GE.

Tasti rapidi
L'uso del tag "", che potresti riconoscere come tag HTML standard per descrivere le scorciatoie da tastiera, è disponibile anche per Github Markdown. Metti semplicemente un testo semplice che descriva la tua scorciatoia tra due elementi "" e Github lo renderà correttamente.

### Keyboard shortcut

<kbd>Cmd + C</kbd>

<kbd>ESC</kbd>
Dettagli e sintesi

Rimaniamo un po' più a lungo con i tag HTML noti e diamo un'occhiata ai dettagli e all'elemento di riepilogo. Come in HTML, un elemento dei dettagli è comprimibile e nasconde le informazioni (il riepilogo dei dettagli) finché un utente non apre la vista dei dettagli. Lo stesso è disponibile anche in Markdown di Github.

### Summary and details

<details>
  <summary>A summary title</summary>
  And that's a summary content.
</details>

Colori

Quando crei una nuova richiesta pull, puoi inserire una definizione di colore esadecimale nei backtick e Github la renderà in Markdown come tag di colore speciale. L'elemento non solo contiene il colore nella variante di testo, ma mostra anche un punto che rappresenta il colore definito per vedere rapidamente come appare.

### Colors

For your PR's pleasure:

`#3285A8`

Barrato

L'uso di due simboli tilde ciascuno all'inizio e alla fine della selezione del testo che si desidera barrare, applicherà un barrato. Nota che i simboli della tilde devono essere aggiunti direttamente al primo e all'ultimo carattere senza uno spazio vuoto in mezzo.

### Strikethrough

This a sentence. ~~This was a sentence.~~ 

Definizione del codice specifico
Puoi definire un blocco di codice tramite tre backtick all'inizio e alla fine del codice Markdown. Aggiungendo il linguaggio di programmazione direttamente ai primi tre backtick, Github Markdown può dedurre l'evidenziazione della sintassi corretta e migliorare la leggibilità per le revisioni del codice.

### Specified code language

```typescript
function add(a: number, b: number){
  return a + b;
}

### Media

Github supporta anche la visualizzazione di immagini e ora anche di video in linea nel Markdown. Bello da sapere: puoi aggiungere contenuti multimediali facendo clic sul pulsante correlato nell'editor Markdown o semplicemente trascinando e rilasciando.

## Fine di un articolo veloce

Se stai leggendo questo articolo, molto probabilmente hai familiarità con la maggior parte degli elementi disponibili di Github Markdown. I pochi che ho elencato sopra sono elementi di cui non avevo mai sentito parlare prima, quindi ho pensato che avesse senso condividerli con te. Forse li hai visti anche per la prima volta e oggi hai imparato qualcosa di nuovo.

# write-html

"Make Your Form" è una pagina web fatta all'università nel 2019: costruisce un form HTML un pezzo alla volta,
lo mostra mentre cresce e alla fine ne dà il codice completo. Una seconda parte crea al volo una piccola pagina
con campi di input e di output e uno script JavaScript che li collega. Tutto sta in un file, `index.html`, in
HTML e JavaScript, con jQuery 1.3.2 preso dal CDN di Google.

## Come si apre

- **Nel browser**: basta aprire `index.html`, senza server né installazioni. La connessione a internet serve
  solo a scaricare jQuery, usato dalla parte INPUT OUTPUT.
- **Con GitHub Pages**: `index.html` è nella radice, quindi basta pubblicare il branch `main`, cartella `/`, da
  Settings → Pages. La pagina però carica jQuery da `http://ajax.googleapis.com/...` e GitHub Pages la serve in
  https: il browser blocca uno script in http dentro una pagina https, quindi lì la parte INPUT OUTPUT non
  funziona finché quell'indirizzo non diventa `https://`. MAKE YOUR FORM non usa jQuery e funziona comunque.

## Make Your Form

La colonna a sinistra della pagina iniziale prepara il tag `<form>`:

| Campo | Valore iniziale | Diventa |
|---|---|---|
| TITLE | vuoto | il `<title>` della pagina |
| NAME | `mioForm` | l'attributo `name` del form |
| ACTION | uno spazio | `action` |
| METHOD | `get` | `method` |
| ONSUBMIT | uno spazio | `onSubmit` |

**Start!** sostituisce la pagina con l'editor e, sotto, l'anteprima del form, che all'inizio è solo il tag
`<form ...>`. L'editor ha due riquadri:

- **[BODY] - ADD ELEMENTS**: il codice HTML da aggiungere al form, per esempio `<input type="text" name="nome">`;
- **[HEAD] - INSERT SCRIPTS**: gli script da mettere nell'`<head>`. Parte con un `<script>` aperto, che va
  chiuso con `</script>`: finché manca, i pulsanti (tranne show) rispondono "close the script.".

| Pulsante | Cosa fa |
|---|---|
| write | aggiunge al form il contenuto del riquadro BODY e aggiorna l'anteprima |
| undo | toglie l'ultima aggiunta; il tag `<form>` iniziale resta |
| redo | rimette l'aggiunta tolta |
| show | mostra in un avviso il codice fatto finora |
| save | compone la pagina completa (titolo, script, form chiuso): la mostra in un avviso, la scrive nella riga di testo in fondo e, andata a capo dopo ogni tag, nel riquadro BODY |
| load | ricostruisce la pagina con lo script attuale del riquadro HEAD |

Lo script del riquadro HEAD viene eseguito nella pagina insieme all'anteprima, quindi il form si può provare
davvero. Il riquadro BODY non si svuota da solo: dopo write il suo contenuto va sostituito con l'elemento
successivo, e dopo save contiene la pagina intera. Niente viene salvato su disco: un clic sulla riga di testo
in fondo seleziona tutto il codice, da copiare. Ricaricando la pagina si perde il lavoro.

## Input Output

La colonna a destra crea una pagina per provare uno script con degli input e degli output. Si scelgono il
numero di input (N# INPUT, 2 all'inizio) e di output (N# OUTPUT, 1) e si preme **Start to Code!**. La nuova
pagina ha:

- a sinistra una riga per ogni input: un campo di testo, il tipo (Int, String o Float; all'inizio String) e il
  pulsante **Get**, che salva il valore in `In[i]` convertito nel tipo scelto (per Int e Float controlla che
  sia un numero);
- al centro il riquadro dello script, con già un esempio:

  ```html
  <script>
  $("#exe").click(function(){
     Out(0,In[0]+In[1]);
  });
  ```

  `In[i]` è l'input numero `i`, `Out(pos, val)` scrive `val` nell'output numero `pos`;
- a destra i pulsanti **load** (esegue lo script: anche qui serve il `</script>` finale, che nell'esempio
  manca), **show** (mostra gli script caricati) ed **exe**, e sotto i campi di output.

Per provare l'esempio: Start to Code! con i valori iniziali, scrivere 2 e 3 nei due campi, scegliere Int e
premere Get su ciascuno, aggiungere `</script>` in fondo allo script, premere load e poi exe: nell'output
compare 5. Con il tipo String si ottiene 23. Per tornare alla pagina iniziale si ricarica la pagina.

## Come è fatto

- Un solo file, `index.html`, senza server.
- La pagina si ricostruisce con `document.write()` a ogni passo. I pezzi del form stanno in un array
  (`retBody`) con un indice: undo e redo spostano l'indice.
- jQuery 1.3.2, dal CDN di Google, serve solo alla parte INPUT OUTPUT.
- `.github/workflows/segreti.yml` è un controllo automatico (gitleaks) che nel repository non finiscano segreti.

## Autore e licenza

Andrea Barbato. Licenza MIT: vedi `LICENSE`.

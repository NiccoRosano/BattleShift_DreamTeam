# DreamTeam - BattleShip
 
Interfaccia web statica per una partita di **Battaglia Navale** (BattleShip), realizzata con HTML e CSS. Il progetto mostra lo stato di una partita in corso: la flotta dell'utente, la griglia dell'avversario (ospite) con i colpi già sparati e la legenda dei simboli.
 
## Anteprima
 
La pagina è composta da:
 
- **Header**: titolo del gioco, indicatore del turno (es. "Tocca a te") con l'esito dell'ultimo colpo (es. "Ultimo colpo E5: colpito!") e pulsante **Menu**.
- **Scheda UTENTE**: la flotta del giocatore con le 5 navi posizionate sulla griglia e il contatore delle navi rimaste.
- **Scheda OSPITE**: la griglia dell'avversario, evidenziata con bordo giallo e badge "Spara qui", con i colpi già effettuati (acqua, colpito, affondato).
- **Footer / Legenda**: spiegazione delle icone (Acqua, Colpito, Affondato).
 
## Flotta
 
| Nave | Dimensione | ID nel DOM |
|------|-----------|------------|
| Nave da 2 | 2 posizioni | `#nave2` |
| Nave da 3 | 3 posizioni | `#nave3` |
| Nave da 3 (seconda) | 3 posizioni | `#nave3-1` |
| Nave da 4 | 4 posizioni | `#nave4` |
| Nave da 5 | 5 posizioni | `#nave5` |
 
## Simboli dei colpi
 
| Simbolo | Significato | File |
|---------|-------------|------|
| Acqua | Bersaglio mancato | `mancato.svg` |
| Colpito | Nave colpita ma non affondata | `colpito.svg` |
| Affondato | Nave completamente affondata | `Affondato.svg` / `2affondata.svg` |
 
## Tecnologie
 
- **HTML5** semantico (`header`, `main`, `footer`)
- **CSS3**: Flexbox, `clamp()` per la tipografia/spaziatura responsive, posizionamento assoluto per navi e segnalini sulla griglia
- **Google Fonts**: Jaini, Roboto, Inter (e altri caricati nel `<head>`)
- **SVG** per tutte le grafiche
 
## Palette colori
 
| Colore | Hex | Utilizzo |
|--------|-----|----------|
| Blu notte | `#131d39` | Sfondo pagina |
| Blu scheda | `#162242` | Sfondo delle schede |
| Blu bordo | `#2b4270` | Bordo scheda utente |
| Azzurro | `#5F82AB` | Bordo pulsante Menu |
| Giallo | `#f7bc29` | Turno, bordo scheda ospite, badge "Spara qui" |
| Grigio chiaro | `#cbd5e1` | Testi secondari |
 
## Come eseguirlo
 
1. Clona o scarica il progetto.
2. Assicurati che la cartella `img/` contenga tutti gli SVG elencati sopra.
3. Apri `index.html` in un browser (nessun server o build necessari).
 
## Note di sviluppo
 
- Navi e segnalini (colpito, mancato, affondato) sono posizionati in modo **assoluto** con valori in percentuale (`top` / `left`) rispetto alla scheda; modificando le dimensioni della griglia vanno ricalibrati.
- La pagina è al momento **statica**: lo stato della partita (navi rimaste, ultimo colpo, turno) è scritto direttamente nell'HTML.
- Nel CSS, `#mancatoicon` e `#mancatoicon4` hanno le stesse coordinate (`top: 63.2%`, `left: 61.1%`), quindi si sovrappongono: probabile duplicato da correggere.
- Il font `Roboto` nel selettore `*` è dichiarato come `'sans-serif'` tra apici: va scritto senza apici (`sans-serif`) per funzionare come fallback.
 
## Possibili sviluppi
 
- Aggiungere JavaScript per rendere la griglia cliccabile e gestire i turni.
- Generare dinamicamente navi e colpi invece di posizionarli a mano.
- Implementare l'IA dell'avversario e il posizionamento casuale delle navi.
- Rendere il layout completamente responsive (griglie in colonna su mobile).
- Implementare la funzionalità del pulsante **Menu** (nuova partita, impostazioni, regole).
 
## Autori
 
Progetto **DreamTeam**.

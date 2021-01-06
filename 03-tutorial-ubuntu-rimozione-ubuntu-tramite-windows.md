# Rimozione di Ubuntu da dual-boot tramite Windows
Qualcosa non va con Ubuntu? Vuoi tornare ad avere Windows come unica partizione? Nessun problema.. Una buona guida non dovrebbe solo aiutarti a raggiungere uno scopo ma anche a tornare indietro.

- Clicca con il tasto destro su `start` e seleziona "Gestione disco". Il software "Gestione disco" mostra tutte le partizioni presenti su disco.
- Tra le partizioni troverai sicuramente `(C:)` ovvero la partizione principale Windows e altre partizioni che potranno essere identificate con il nome `(Disco 0 partizione 0)`, `(Disco 0 partizione 4)` e così via.. Tra queste partizioni dovresti cercare una partizione che abbia una dimensione considerevole o, per essere più precisi, quella che hai impostato per ubuntu in fase di installazione dual-boot. Se ad esempio hai riservato `100Gb` per ubuntu in fase di installazione, sarà la partizione da `100Gb` ad dover essere eliminata. Non toccare le partizioni da qualche centinaia di `Mb` o pochi `Gb`, potrebbero essere riservate al sistema Windows.<br>
  
**Nota**: Nella scheda centrale di "Gestione disco" trovate una descrizione dettagliata delle partizioni. Dovresti essere in grado di individuare facilmente la `Partizione Primaria` che non rappresenta `(C:)`

Una volta individuata clicca con il tasto destro sulla partizione e seleziona `Elimina Volume..`
A questo punto non ti resta che estendere il volume `(C:)` (l'unica partizione valida) comprendendo la partizione non più allocata e ti ritroverai nella condizione esatta prima dell'installazione in dual boot di Ubunutu. Per far ciò clicca con il tasto destro  sulla partizione `(C:)` e seleziona la voce `Estendi Volume..`

![](./images/remove-ubuntu-partition.gif)
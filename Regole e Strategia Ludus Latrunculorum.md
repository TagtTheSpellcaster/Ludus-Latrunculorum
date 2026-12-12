# Ludus Latrunculorum: regole e strategia

Documento di accompagnamento al gioco `ludus-latrunculorum.html` (v1.0).

## 1. Che cosa si sa e che cosa no

Nessun regolamento antico del ludus latrunculorum è arrivato fino a noi. Le regole si ricostruiscono da citazioni letterarie e da ritrovamenti archeologici:

- **Varrone**, *De lingua Latina* X 22: la tavola come reticolo di linee.
- **Ovidio**, *Ars amatoria* III 358 e *Tristia* II 477-480: la pedina chiusa tra due avversarie ("nemico gemello").
- **Marziale** XIV 17; **Seneca**, *Epistulae* 117, 30 (una pedina catturata può essere liberata); *Laus Pisonis* (I sec. d.C., soldatini di vetro); **Isidoro**, *Etymologiae* XVIII 67 (vagi, ordinarii, incitus/alligatus); **Macrobio** (ultima menzione romana).
- Tavole di 7×8, 8×8, 9×10 case e altre (Vindolanda, Stanway, Künzing). Non esisteva una misura standard.

Le fonti **non concordano** su misura della tavola, numero di pedine, movimento e fine della partita. Le tre varianti del programma sono **interpretazioni mie** delle ricostruzioni moderne (Schädler per Seneca e Pisone; Bell e Kowalski, liberamente, per Dux). Non sono regole antiche. Le citazioni delle fonti antiche sono di seconda mano (Wikipedia, Locus Ludi, Imperium Romanum): non ho riletto i testi originali.

## 2. Regole comuni

- Tavola di **8×8 case**, colonne a-h, traverse 1-8. Due parti: **Bianchi** (muovono per primi) e **Neri**.
- Si **blocca** o si **cattura** chiudendo una pedina nemica, **con la propria mossa**, tra due pedine proprie su lati opposti, in orizzontale o in verticale. Non in diagonale. Il bordo non conta come nemico.
- **Entrare di propria iniziativa tra due nemici è sicuro**: si blocca solo muovendo.
- Una posizione ripetuta **tre volte** è patta.
- **Limite di 60 mezze mosse** senza blocchi né catture: la partita termina. Vince chi ha più pedine in gioco non bloccate; a parità decide il numero di catture; se è ancora pari, patta. (Ispirato ai 30 mosse della ricostruzione di Schädler; è una scelta mia.)

## 3. Variante Seneca: blocco e rimozione

**Piazzamento.** La tavola parte vuota. A turno, i Bianchi per primi, ognuno piazza 16 pedine su case libere (le fonti indicano da 16 a 24; Locus Ludi usa 20). Durante il piazzamento non si cattura.

**Movimento.** Una casa in orizzontale o in verticale su una casa libera. In alternativa, **salto** di una o più pedine **proprie** su case libere, anche a catena. Non si saltano pedine nemiche. Non si torna subito sulla casa appena lasciata.

**Blocco (incitus).** La pedina chiusa tra due pedine avversarie diventa *incitus*: si rovescia sul lato piatto, non si muove più e non aiuta a catturare.

**Rimozione.** Chi ha bloccato la pedina la toglie all'inizio del **proprio turno successivo**, purché le due pedine che la chiudono siano ancora al loro posto e non bloccate a loro volta. Altrimenti la pedina **torna libera**. Se più pedine sono rimovibili, sceglie chi muove.

**Angoli.** Una pedina d'angolo ha due sole case vicine ed è bloccata se un avversario occupa entrambe.

**Fine.** La partita termina quando una parte resta con **una sola pedina** o chi è di turno **non ha mosse legali**. Vince chi ha catturato più pedine; a parità, patta. Valgono anche il limite di 60 mezze mosse e la ripetizione.

## 4. Variante Pisone: cattura immediata

Come Seneca, ma la pedina chiusa tra due nemici viene **tolta subito**, senza passare dallo stato di incitus. Non esistono quindi pedine bloccate né liberate. È la lettura più semplice del poema di Pisone.

## 5. Variante Dux: movimento libero

Ricostruzione libera, ispirata a Bell e a Kowalski.

- **Nessun piazzamento.** Ogni parte ha 15 soldati e un **dux**, su due file. Il dux bianco è in d1, quello nero in e8.
- Tutte le pedine si muovono come la **torre degli scacchi**: in linea retta quante case si vogliono, senza saltare.
- La cattura è **immediata** (come in Pisone). Non esistono angoli speciali.
- Il **dux non si cattura**, ma conta come pedina propria quando serve a chiudere un nemico.
- **Vittoria**: si vince **immobilizzando il dux avversario**, cioè quando ogni casa vicina a lui è occupata da un nemico o è fuori dalla tavola, con **almeno due nemici adiacenti**. Con il proprio dux immobilizzato si perde.
- Perde anche la parte rimasta con una sola pedina o senza mosse legali.
- Nelle mie prove di auto-gioco i **Bianchi, che muovono per primi, sono avvantaggiati**.

## 6. Strategia

Le fonti antiche **non contengono consigli strategici** e nessun trattato di strategia di questo gioco è sopravvissuto. Quanto segue sono **osservazioni mie**, ricavate dalle regole e dalle partite del computer. Non sono "strategie romane" e non sono state verificate con giocatori esperti.

### Principi generali

1. **Ogni blocco richiede due pedine su lati opposti.** Prima di muovere, controlla quali tue pedine hanno una casa vicina occupata dal nemico e la casa opposta raggiungibile da un nemico. Fai lo stesso per le pedine avversarie.
2. **Una pedina isolata si chiude più facilmente.** Gruppi compatti, in cui le pedine si coprono a vicenda, sono più sicuri.
3. **Il bordo non è un nemico.** Una pedina sul bordo si chiude solo lungo il bordo: ha un asse in meno da difendere, ma anche meno vie di fuga. Fanno eccezione gli angoli di Seneca e Pisone, dove bastano due nemici.
4. **Muovere tra due nemici è sicuro.** Puoi infilarti tra due avversarie per spezzare una loro formazione o per occupare una casa decisiva.
5. **Non c'è ritorno immediato.** Una pedina in difficoltà non può sempre indietreggiare: conta le vie di fuga prima di avanzare.

### Piazzamento (Seneca e Pisone)

- Nel piazzamento non si cattura, ma si decide la struttura della partita.
- Preferisci pedine vicine tra loro e vicine al centro, dove hanno più vie di movimento.
- Un contatto con il nemico prepara i blocchi futuri, ma una pedina a contatto senza appoggi è la prima a essere chiusa.
- Lascia case libere dietro le tue pedine avanzate: servono per saltare e per ritirarsi.
- Evita gli angoli, a meno che il nemico non abbia pedine vicine.

### Movimento e salto

- Il **salto** copre due case in una mossa: permette di attaccare da lontano e di raggiungere la casa opposta a una pedina nemica prima che si sposti. Le catene di salti arrivano ancora più lontano.
- Una fila di tue pedine può far passare una pedina oltre di sé: tienila compatta se vuoi mobilità.
- Le pedine nemiche non si saltano: possono chiudere la strada ai tuoi salti.

### Seneca: proteggere il blocco

- Un blocco non vale una pedina finché la rimozione non è avvenuta, cioè fino al **tuo turno successivo**.
- L'avversario può **liberare** la pedina in tre modi: bloccando uno dei due flanchi (che da quel momento non conta più), catturando un flanco, o semplicemente se un flanco si è spostato.
- Prima di giocare un blocco, controlla se un flanco è esposto: un blocco con un flanco vulnerabile può ritorcerti contro.
- Un blocco doppio (due pedine bloccate con una sola mossa) è raro ma decisivo.

### Pisone: velocità

- Poiché la cattura è immediata, il vantaggio è di chi ha la **minaccia più avanzata**. Controlla ogni risposta dell'avversario.
- Un cambio di pedine (cattura contro cattura) è favorevole a chi ha già un vantaggio di pedine e al giocatore che ha più catture alla fine.

### Dux

- Tieni il **tuo dux** lontano da bordi e angoli e circondato da pedine proprie: ogni nemico adiacente avvicina la sconfitta. Un dux con una sola casa libera è già in pericolo.
- Una pedina propria accanto al dux nemico è una **minaccia**: porta più pedine intorno al dux avversario, fino a occupare tutte le sue case libere con almeno due nemici.
- Il dux è un pezzo mobile (muove come la torre): usalo anche come **flanco** per bloccare pedine nemiche, ma senza esporlo.
- Un dux vicino all'angolo si immobilizza con due sole pedine (si veda la lezione "Immobilizzare il dux" nel gioco).
- Il vantaggio dei Bianchi emerso nelle prove è un'osservazione su poche partite, non una misura: non ho verificato quali contromisure funzionino ai Neri.

### Finale

- Con poche pedine ogni blocco conta: un singolo errore può decidere.
- Ricorda il **limite di 60 mezze mosse**: se sei in vantaggio di pedine, evita blocchi inutili e mantieni il vantaggio; se sei in svantaggio, devi creare un blocco prima della scadenza.
- In parità di pedine decidono le catture: tienile in conto.

## 7. Come ragiona il computer

- Ricerca ad albero (negamax con potatura alfa-beta, approfondimento iterativo) con una **valutazione scritta da me**: pedine rimaste, pedine bloccate, minacce di blocco, vicinanza tra le proprie pedine, contatti con il nemico e, nella variante Dux, pressione sul dux.
- **Facile**: una mossa avanti con un po' di rumore. **Medio**: tre. **Difficile**: cinque, con limite di 1,5 secondi per mossa.
- Nel piazzamento la ricerca è più corta, perché non si cattura e la valutazione è strutturale.
- **Limiti.** La valutazione non è stata confrontata con giocatori esperti né con altri programmi. Le prove sono poche partite computer contro computer: campioni troppo piccoli per stimare la forza reale. Nelle prove, partite tra livelli simili finivano spesso con il limite di mosse o in patta.

## 8. Verifiche eseguite

- Il motore ha una serie di prove automatiche: piazzamento, passo, salto, blocco, rimozione, pedina liberata, angolo, ingresso tra due nemici, Pisone, dux.
- Le 15 scene delle regole illustrate e le 5 lezioni sono verificate dal motore: ogni mossa mostrata è legale e produce l'effetto descritto.
- Il gioco è stato provato in Chromium (desktop e 390 px di larghezza), senza errori in console, con partite giocate via interfaccia nelle tre varianti.

## 9. Fonti

- Wikipedia, [Ludus latrunculorum](https://en.wikipedia.org/wiki/Ludus_latrunculorum).
- Locus Ludi, [Ludus latrunculorum – rules](https://locusludi.ch/wp-content/uploads/2022/08/LUDUS-LATRUNCULORUM_rules_GB.pdf) (ricostruzione di Ulrich Schädler, varianti Seneca e Pisone).
- Imperium Romanum, "Ludus latrunculorum – Roman game of rogues".
- Fonti antiche citate da queste opere: Varrone, Ovidio, Marziale, Seneca, *Laus Pisonis*, Isidoro, Macrobio.
- La musica della storia è un'ipotesi: non esistono registrazioni né notazioni complete di musica romana.

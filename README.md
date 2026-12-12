# Ludus Latrunculorum

![Version](https://img.shields.io/badge/version-1.0-blue)
![License](https://img.shields.io/badge/license-GPL--3.0-green)
![Language](https://img.shields.io/badge/language-HTML%20%2F%20CSS%20%2F%20JavaScript-orange)
![Platform](https://img.shields.io/badge/platform-Web-lightgrey)
![Languages](https://img.shields.io/badge/interface-Italiano%20%7C%20English-purple)

**Ludus Latrunculorum** è una ricostruzione interattiva del gioco strategico romano dei *latrunculi*, conosciuto anche come *gioco dei briganti*.

Il progetto permette di giocare contro il computer oppure contro un altro giocatore, sperimentando tre differenti interpretazioni delle regole storiche. Include inoltre un percorso didattico, un regolamento illustrato e una presentazione dedicata alla storia del gioco.

[Puoi giocarci qui](https://tagtthespellcaster.github.io/Ludus-Latrunculorum/)

## Caratteristiche

- Tavola di gioco da 8 × 8 caselle.
- Due eserciti di pedine, Bianchi e Neri.
- Tre varianti regolamentari.
- Avversario controllato dal computer con tre livelli di difficoltà.
- Modalità per due giocatori.
- Suggerimenti sulle mosse disponibili.
- Annullamento delle mosse.
- Sistema di proposta della patta.
- Cronaca completa della partita.
- Tutorial interattivo con partita dimostrativa e lezioni.
- Regolamento illustrato con esempi animati.
- Presentazione storica con narrazione e colonna sonora generativa.
- Interfaccia bilingue italiano e inglese.
- Tema chiaro e scuro, con rilevamento automatico delle preferenze del sistema.
- Layout responsive per computer, tablet e smartphone.

## Le tre varianti

Il programma propone tre ricostruzioni differenti delle regole.

### 1. Seneca: blocco e rimozione

La variante principale si ispira alla ricostruzione di Ulrich Schädler.

- Ogni giocatore dispone di 16 pedine.
- Le pedine vengono posizionate alternativamente sulla tavola.
- Il movimento avviene di una casella in orizzontale o verticale.
- È possibile saltare una o più pedine proprie, anche in successione.
- Una pedina nemica chiusa tra due pedine avversarie diventa *incitus*: viene bloccata e rovesciata.
- La pedina bloccata viene rimossa all'inizio del turno successivo del giocatore che ha effettuato il blocco, purché le due pedine bloccanti siano ancora attive e nelle rispettive posizioni.

### 2. Pisone: cattura immediata

Questa variante riprende una possibile interpretazione del poema *Laus Pisonis*.

Le regole di movimento e posizionamento sono quelle della variante Seneca, ma la cattura è immediata: quando una pedina viene chiusa tra due pedine nemiche, viene rimossa direttamente dalla tavola, senza passare attraverso lo stato di *incitus*.

### 3. Dux: movimento libero

È una ricostruzione libera ispirata ai lavori di Bell e Kowalski.

- Ogni giocatore dispone di 15 soldati e un comandante (*dux*).
- Le pedine sono schierate inizialmente su due file.
- Tutte le pedine si muovono come la torre degli scacchi, in orizzontale e verticale, per un numero qualsiasi di caselle libere.
- Non è consentito saltare altre pedine.
- La cattura avviene chiudendo una pedina nemica tra due proprie.
- Il comandante non può essere catturato: deve essere immobilizzato circondandolo.

## Intelligenza artificiale

Il computer utilizza un algoritmo di ricerca ad albero basato su:

- Negamax.
- Potatura alfa-beta.
- Approfondimento iterativo.
- Funzione euristica di valutazione delle posizioni.

La valutazione considera diversi parametri:

- Numero di pedine rimaste.
- Pedine bloccate.
- Minacce di cattura.
- Disposizione e vicinanza delle pedine alleate.
- Contatto con le pedine avversarie.
- Pressione esercitata sul comandante nella variante Dux.

Sono disponibili tre livelli:

| Livello | Profondità di ricerca |
|---|---:|
| Facile | 1 mossa |
| Medio | 3 mosse |
| Difficile | 5 mosse |

Il livello Facile introduce inoltre una componente casuale nella scelta delle mosse. Il livello Difficile dispone di un limite temporale di 1,5 secondi per mossa.

La forza effettiva del computer non è stata certificata attraverso confronti sistematici con giocatori esperti o altri motori.

## Regole e condizioni di vittoria

Nelle varianti Seneca e Pisone la partita termina quando un giocatore rimane con una sola pedina oppure non dispone di mosse legali. Vince chi ha effettuato più catture; in caso di parità la partita termina in pareggio.

Nella variante Dux perde il giocatore il cui comandante viene immobilizzato, oppure chi rimane con una sola pedina o senza mosse legali.

Sono inoltre previste:

- Patta per ripetizione della stessa posizione tre volte.
- Termine della partita dopo 60 mezze mosse senza blocchi o catture. Il risultato viene determinato dal numero di pedine attive, con le catture come criterio secondario.

## Interfaccia e accessibilità

L'interfaccia comprende:

- Coordinate alfanumeriche della tavola.
- Evidenziazione delle destinazioni disponibili.
- Indicazione delle pedine selezionabili.
- Animazioni per movimenti, blocchi e catture.
- Indicatori dello stato della partita.
- Pannelli riepilogativi delle pedine e delle catture.
- Supporto alla navigazione tramite tastiera.
- Rispetto delle preferenze di sistema per la riduzione delle animazioni.

La lingua può essere selezionata tra italiano e inglese. La preferenza viene memorizzata localmente nel browser.

## Installazione e utilizzo

Il progetto è realizzato come applicazione web autonoma, senza necessità di installare software aggiuntivo o configurare un server applicativo.

Per eseguirlo:

1. Scaricare il file `ludus-latrunculorum.html`.
2. Aprirlo con un browser moderno.
3. Selezionare la variante desiderata.
4. Scegliere l'avversario e il livello del computer.
5. Avviare una nuova partita.

È possibile pubblicare direttamente il file su GitHub Pages o su qualsiasi altro servizio di hosting statico.

Alcuni elementi grafici e tipografici utilizzano Google Fonts e richiedono una connessione Internet per il caricamento dei caratteri esterni.

## Tecnologie utilizzate

- **HTML5** – struttura dell'applicazione.
- **CSS3** – impaginazione, animazioni, temi e interfaccia responsive.
- **JavaScript** – motore di gioco, intelligenza artificiale, gestione delle partite e interazioni.
- **SVG** – rappresentazione grafica della tavola e delle pedine.
- **Canvas** – effetti visivi della presentazione storica.
- **Web Audio API** – effetti sonori e generazione della colonna sonora.

Non sono necessari framework JavaScript, database o dipendenze applicative esterne.

## Ricostruzione storica

Non è sopravvissuto alcun regolamento antico completo del *ludus latrunculorum*.

Le ricostruzioni moderne si basano su testimonianze letterarie, riferimenti degli autori latini e reperti archeologici. Le fonti non concordano su dimensioni della tavola, numero di pedine, modalità di movimento e condizioni di vittoria.

Le tre varianti implementate sono pertanto interpretazioni dell'autore e non devono essere considerate regolamenti storicamente accertati.

### Riferimenti bibliografici e documentali

- [Ludus latrunculorum – Wikipedia](https://en.wikipedia.org/wiki/Ludus_latrunculorum)
- [Locus Ludi – Ludus latrunculorum: rules](https://locusludi.ch/wp-content/uploads/2022/08/LUDUS-LATRUNCULORUM_rules_GB.pdf), ricostruzione di Ulrich Schädler.
- Imperium Romanum – *Ludus latrunculorum: Roman game of rogues*.

Tra le testimonianze antiche citate nella bibliografia di riferimento figurano Varrone, Ovidio, Marziale, Seneca, il *Laus Pisonis*, Isidoro di Siviglia e Macrobio.

### La colonna sonora

La musica della presentazione storica è una ricostruzione ipotetica, non una riproduzione di brani romani documentati.

Utilizza sonorità ispirate a strumenti attestati nell'antichità, tra cui tibia, lira, timpano, cembali, sistro e hydraulis, su una struttura melodica originale.

## Verifiche

Il motore comprende prove automatiche dedicate alle principali meccaniche di gioco:

- Posizionamento delle pedine.
- Movimento ordinario.
- Salto delle pedine alleate.
- Blocco e rimozione.
- Liberazione delle pedine bloccate.
- Cattura negli angoli.
- Ingresso volontario tra due pedine nemiche.
- Cattura immediata nella variante Pisone.
- Immobilizzazione del comandante nella variante Dux.

Le posizioni e le mosse utilizzate nel regolamento illustrato e nelle lezioni sono verificate attraverso il motore di gioco.

## Licenza

Questo progetto è distribuito secondo i termini della **GNU General Public License v3.0**.

Consulta il file [LICENSE](LICENSE) per il testo completo della licenza.

---

Officina degli Enigmi

Copyright © 2026 by Alessandro Valli

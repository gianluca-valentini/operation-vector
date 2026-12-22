# Operation Vector — Rientro sulla Terra

🎮 **Gioco didattico interattivo sui vettori** per la scuola superiore, in stile avventura grafica pixel art anni '90.

🌐 **Gioco online:** <https://gianluca-valentini.github.io/operation-vector/>

## Trama

Sei un astronauta di ritorno verso la Terra dopo una missione tra le stelle. All'improvviso scatta l'**AVARIA**: navigazione e propulsione vanno in tilt. Dovrai esplorare 3 ambientazioni della navicella (vista dall'alto), raccogliere oggetti e concetti nello **zaino**, risolvere enigmi sempre più complessi sui **vettori** e infine sbloccare la **Console di Comando** per il rientro.

## Contenuti didattici

- **Scalari vs vettori** e esempi di grandezze fisiche (Ponte: pannello di smistamento)
- **Modulo, direzione, verso** (Badge Freccia Orientata)
- **Spazio percorso e spostamento**: differenza tra scalare (cammino) e vettore (partenza→arrivo)
- **Somma grafica**: metodo punta-coda e regola del parallelogramma (Terminale del Drone)
- **Componenti cartesiane**: $v_x=v\cos\theta$, $v_y=v\sin\theta$ (Laboratorio: terminali x e y)
- **Modulo dalle componenti**: $v=\sqrt{v_x^2+v_y^2}$ (Cassetto di sicurezza)
- **Versori** $\hat i, \hat j$ e notazione $\vec v=v_x\hat i+v_y\hat j$ (Hangar: assemblatore dei versori)
- **Somma per componenti**: $\vec R=\vec A+\vec B$ (calibrazione rotta)
- **Composizione di più spostamenti/vettori**: punta-coda e parallelogramma a più step, e composizione per componenti
- **Prodotto scalare** ($\vec A\cdot\vec B = A_xB_x+A_yB_y$, segno e angolo)
- **Prodotto vettoriale** ($\vec A\times\vec B$: componenti, modulo, regola della mano destra)
- **Console finale** in prima persona: imposta $R_x$, $R_y$ e $|R|$ e avvia il rientro!

### Come sono organizzate le 3 stanze (difficoltà crescente)

> ⚠️ **Regola**: per aprire la porta verso la stanza successiva devi risolvere **tutti e 6** i quesiti della stanza (non basta risolverne uno). La Console Finale si sblocca dopo aver risolto tutti i quesiti delle tre stanze. Anche il terminale **Percorso e spostamento** cambia a ogni apertura (4 configurazioni, mai la stessa due volte di seguito). Il **Terminale delle equipollenze** cambia a ogni apertura: vettore base, posizioni, orientamenti e numeri dei vettori sono generati casualmente (e i vettori da selezionare non sono sempre gli stessi).

**Stanza 1 · Ponte — basi e metodi grafici**
1. Pannello smistamento energia (12 grandezze, ordine casuale: scalari vs vettori, incl. potenza, pressione, quantità di moto, campo elettrico)
2. Vettori equipollenti (clicca i vettori equipollenti ad A)
3. **Percorso e spostamento** (spazio percorso = scalare vs spostamento = vettore; 4 percorsi diversi estratti a caso a ogni apertura, mai lo stesso di fila: arrivi (3;4), (4;3), (0;6), (5;0))
4. Moltiplicatore scalare ($k\vec v$ sulla griglia, origine $(0;0)$)
5. Terminale del Drone (somma punta-coda a 2 vettori, origine $(0;0)$)
6. **Composizione di spostamenti** (somma di 3 vettori a più step: punta-coda + parallelogramma)

**Stanza 2 · Laboratorio — componenti cartesiane**
1. Terminale orizzontale: scegli il valore di $v_x$ tra opzioni numeriche (senza suggerire la funzione; la tangente è un distrattore)
2. Terminale verticale: scegli il valore di $v_y$ tra opzioni numeriche (con distrattore tangente)
3. Pitagora spaziale (3 moduli a raffica)
4. Bussola del quadrante (modulo + segno delle componenti)
5. Cassetto di sicurezza ($|v|=\sqrt{v_x^2+v_y^2}$ + crafting $v_x+v_y$)
6. Sottrazione vettoriale ($\vec D=\vec A-\vec B$ sulla griglia)

**Stanza 3 · Hangar — algebra vettoriale**
1. Assemblatore dei versori ($\vec v=v_x\hat i+v_y\hat j$)
2. Composizione per componenti (3 vettori, a più step, poi modulo)
3. Calibrazione rotta (somma per componenti → codice console)
4. Prodotto scalare ($\vec A\cdot\vec B$ e tipo di angolo)
5. Prodotto vettoriale ($\vec A\times\vec B$ in componenti + modulo)
6. Trim di equilibrio ($\vec A+\vec B+\vec C=\vec 0$)

**Finale — Console di Comando** in prima persona: imposta $R_x$, $R_y$ e $|R|$ e avvia il rientro!

## Curiosità sparse nelle stanze
Avvicinandoti a 15 piccoli «datapad» viola (già letti = ✓) si aprono schede di cultura scientifica:
- grandezze fondamentali e derivate (con la **densità**), unità di misura SI, ordine di grandezza e notazione scientifica;
- errore massimo / semidispersione, incertezza relativa e percentuale, cifre significative e arrotondamento;
- **Galileo Galilei**, *Il Saggiatore* (1623), *Dialogo sopra i due massimi sistemi del mondo* (1632), la caduta dei gravi;
- «Lo sapevi?»: perché il cielo è blu, Newton nacque due volte (calendario giuliano/gregoriano), calendario gregoriano, quanto è piccolo un atomo.

## Caratteristiche

- Single file `index.html` (HTML5 + CSS3 + JavaScript vanilla + Canvas 2D), nessun backend
- Grafica pixel art disegnata su canvas, con particelle, esplosione e atterraggio animati
- Controlli **PC** (frecce/WASD + E/Spazio, click per camminare) e **mobile** (D-pad + pulsante azione, touch)
- **Zaino** con oggetti da esaminare e **crafting** (combina le componenti!)
- **Libro di teoria** con formule in LaTeX (MathJax)
- **Prof al telefono**: suggerimenti contestuali su 2 livelli, con ritratto SVG
- **Audio retro** sintetizzato (Web Audio API) con mute: motori, boato, allarme, atterraggio, fanfara, fuochi
- **Salvataggio automatico** (`localStorage`), **codice di salvataggio** Base64 (esporta/importa), azzeramento
- **Report missione PDF** (jsPDF) con punteggio, errori, aiuti e oggetti
- Responsive, fruibile da desktop e smartphone

## Struttura del repository

| File | Ruolo |
| --- | --- |
| `index.html` | l'intero gioco |
| `.github/workflows/pages.yml` | deploy automatico su GitHub Pages ad ogni push su `main` |

## Licenza

MIT

# Operation Vector — Rientro sulla Terra

🎮 **Gioco didattico interattivo sui vettori** per la scuola superiore, in stile avventura grafica pixel art anni '90.

🌐 **Gioco online:** <https://gianluca-valentini.github.io/operation-vector/>

## Trama

Sei un astronauta di ritorno verso la Terra dopo una missione tra le stelle. All'improvviso scatta l'**AVARIA**: navigazione e propulsione vanno in tilt. Dovrai esplorare 3 ambientazioni della navicella (vista dall'alto), raccogliere oggetti e concetti nello **zaino**, risolvere enigmi sempre più complessi sui **vettori** e infine sbloccare la **Console di Comando** per il rientro.

## Contenuti didattici

- **Scalari vs vettori** e esempi di grandezze fisiche (Ponte: pannello di smistamento)
- **Modulo, direzione, verso** (Badge Freccia Orientata)
- **Somma grafica**: metodo punta-coda e regola del parallelogramma (Terminale del Drone)
- **Componenti cartesiane**: $v_x=v\cos\theta$, $v_y=v\sin\theta$ (Laboratorio: terminali x e y)
- **Modulo dalle componenti**: $v=\sqrt{v_x^2+v_y^2}$ (Cassetto di sicurezza)
- **Versori** $\hat i, \hat j$ e notazione $\vec v=v_x\hat i+v_y\hat j$ (Hangar: assemblatore dei versori)
- **Somma per componenti**: $\vec R=\vec A+\vec B$ (calibrazione rotta)
- **Console finale** in prima persona: imposta $R_x$, $R_y$ e $|R|$ e avvia il rientro!

### Enigmi bonus (6 prove extra)
- **Vettori equipollenti**: riconosci modulo/direzione/verso uguali su punti diversi
- **Moltiplicatore scalare**: posiziona $k\vec v$ sulla griglia ($k=3$)
- **Bussola del quadrante**: modulo con Pitagora e quadrante dal segno delle componenti
- **Sottrazione vettoriale**: posiziona $\vec D=\vec A-\vec B$ sulla griglia
- **Pitagora spaziale**: raffica di 3 moduli da calcolare
- **Trim di equilibrio**: trova $\vec C$ con $\vec A+\vec B+\vec C=\vec 0$

## Caratteristiche

- Single file `index.html` (HTML5 + CSS3 + JavaScript vanilla + Canvas 2D), nessun backend
- Grafica pixel art disegnata su canvas, con particelle, esplosione e atterraggio animati
- Controlli **PC** (frecce/WASD + E/Spazio, click per camminare) e **mobile** (D-pad + pulsante azione, touch)
- **Zaino** con oggetti da esaminare e **crafting** (combina le componenti!)
- **Libro di teoria** con formule in LaTeX (MathJax)
- **Prof al telefono**: suggerimenti contestuali su 2 livelli, con ritratto SVG
- **Audio retro** sintetizzato (Web Audio API) con mute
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

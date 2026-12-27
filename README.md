# Microduck Run

Gioco HTML5 in stile *T-Rex runner* ambientato su uno schermo a **cristalli liquidi monocromatico** (non a colori), con protagonista **Microduck** che salta schede grafiche stilizzate e si abbassa per evitare i satelliti Starlink.

## Gioca ora

**[Apri Microduck Run su GitHub Pages](https://vroby65.github.io/microduck-run/)**

## Caratteristiche

- **Grafica LCD monocromatica dot-matrix (`300×100`)** con pixel fantasma, leggera ombra sotto il vetro e modalità positiva/negativa (inversione automatica ogni 700 punti o manuale con **Contrasto**).
- **Microduck** animato con corsa, salto ad altezza variabile, caduta rapida e posa accovacciata.
- **Ostacoli a tema tech**:
  - Schede grafiche stilizzate (1, 2 e 3 ventole rotanti + GPU verticale) con bracket I/O e pettine PCIe.
  - Satelliti **Starlink** con pannello solare a griglia e beacon lampeggiante, su tre quote (alta, media da evitare abbassandosi, bassa da saltare).
- **Audio piezo retro** via Web Audio API (nessun file esterno), attivabile/disattivabile.
- **Record locale** salvato automaticamente in `localStorage`.
- **Single-file offline**: tutto contenuto in `index.html`, nessuna dipendenza esterna.

## Comandi

| Tasto / Azione | Effetto |
| --- | --- |
| `Spazio` / `↑` / `W` / tap | Salta (o avvia / ricomincia) |
| `↓` / `S` / pulsante `ABBASSA` | Abbassa Microduck (in aria attiva la caduta rapida) |
| `P` / `Esc` | Pausa / riprendi |
| `M` | Audio ON/OFF |
| `I` / `C` | Inverti contrasto LCD |
| `R` | Riavvia |

Su smartphone e tablet sono disponibili i pulsanti tattili **Abbassa** e **Salta** sotto lo schermo, oltre allo swipe verso il basso.

## Crediti e licenza

Personaggio ispirato a [Microduck](https://github.com/pollen-robotics/microduck_rl) di **Pollen Robotics** (sprite pixel-art originali disegnati appositamente per questo progetto).
Codice distribuito sotto licenza [MIT](LICENSE).

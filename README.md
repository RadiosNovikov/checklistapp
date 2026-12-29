# checklistapp

App web per a Game Masters de **Radios Novikov** amb dos mòduls integrats i preparats per a **GitHub Pages**:

## Fitxers de producció (pujar a l'arrel de `main`)

- **`index.html` + `tasks.json` — Reset i manteniment**
  Checklists de preparació entre sessions, reset ràpid, escena 9, obertura, tancament i manteniment setmanal/anual. Mostra també l'accés directe al **Guió de partida** amb indicador en viu si hi ha una partida activa (`localStorage: radios-novikov.2`).
- **`guio.html` + `guio.json` — Guió de partida + Controls de sala**
  Versió mòbil-first amb **CSS propi integrat** (100 % offline, sense Tailwind CDN), que combina:
  - Tot el guió real de les 10 escenes (`CA` / `ES` / `EN`, `[NOM]`, freqüència SFT automàtica, pistes auto-col·lapsables, Fitxa GM, historial i CSV).
  - Barra superior minimalista (sense dock inferior) amb selector d'escenes, rellotge/ritme i botó `🎛️ Sala` (`Portes`, `Sessió`, `Mòduls`).
  - Controls de sala/Max protegits amb **swipe esquerra natiu** (`SOLVE` / `ACTIVAR` / `Desfer`) i **interruptors estil iOS**, amb hook preparat (`window.RN_MAX_BRIDGE`) per connectar Max/MSP via WebSocket local més endavant.
- **`README.md`** — Documentació del repositori.

> Nota: els fitxers d'esborrany `radios_novikov_control_v3.html` i `radios_novikov_control_v4.html` no cal pujar-los a GitHub.

## Editar continguts

- **Tasques de reset/manteniment:** edita `tasks.json`. Si canvia el contingut, la checklist es reinicia automàticament.
- **Guió, diàlegs, pistes, temps o freqüències FM:** edita `guio.json`.

## Executar en local o desplegar

```bash
python3 -m http.server 8000
```

Obre `http://localhost:8000` o puja els 5 fitxers de producció a **GitHub Pages** (`main` / `/ (root)`).

# Shot Timer

PWA per Android (Chrome): timer da tiro con rilevamento dei colpi dal microfono.

- Beep di start dopo un ritardo casuale configurabile
- Rilevamento colpi via AudioWorklet, tempi misurati sul clock audio
- Split, primo colpo, par time (il beep del par è escluso dal rilevamento)
- Sensibilità, tempo morto anti-eco, tono beep, stop automatico
- Calibrazione della latenza audio (round trip altoparlante → microfono)
- Eliminazione dei falsi colpi, storico delle ultime 50 sessioni (locale)
- Funziona offline (service worker), installabile in home

## Uso

Servire la cartella via HTTPS (GitHub Pages, Vercel o simili): il microfono richiede un contesto sicuro.
Aprire in Chrome su Android, "Aggiungi a schermata Home". Prima dell'uso eseguire "Calibra latenza" in silenzio.

## Limiti

Non distingue i propri colpi da quelli delle postazioni vicine: regolare la sensibilità.

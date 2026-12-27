# Riallinea

[English](README.md) · **Italiano**

Usa più schede audio insieme su Linux, allineate fra loro.

Riallinea crea un'uscita virtuale che tutti i programmi vedono come quella di sistema, poi manda il segnale alle schede vere compensando la latenza di ognuna.

![Finestra principale](immagini/finestra.png)

## Funzioni

- Delay per ogni uscita, calcolato con un microfono o regolato a orecchio, in millisecondi, metri e piedi
- Matrice L, R, M/C per ogni canale fisico
- Equalizzatore parametrico a 8 bande per ogni uscita, con low cut e high cut a 12 o 24 dB/ottava
- Volume vero di ogni scheda, guadagno, muto e inversione di polarità
- Suoni di prova per allineare sub e monitor
- Continua a lavorare a finestra chiusa e si adatta quando una scheda viene collegata o staccata

![Equalizzatore](immagini/equalizzatore.png)

## Requisiti

Ubuntu 24.04 o successivo su PC a 64 bit (amd64).

## Installazione

1. Scarica [riallinea.deb](https://github.com/lorpeppe98-ship-it/riallinea-download/raw/main/riallinea.deb).
2. Apri un terminale nella cartella dove l'hai scaricato e scrivi:

   ```sh
   sudo apt install ./riallinea.deb
   ```

3. Apri Riallinea dal menu delle applicazioni, dal tuo utente e non da root.

Per aggiornare ripeti gli stessi passi: le regolazioni restano. Per riavviare finestra e motore: `riallinea --riavvia`.

## Limiti

- L'interfaccia è solo in italiano.
- La misura di un subwoofer in una stanza con riflessioni può sbagliare di qualche millisecondo: conviene rifinire a orecchio.
- Il Bluetooth può cambiare latenza a ogni collegamento: in quel caso la misura va ripetuta.

## Licenza

Copyright © 2026 Broadcast System di Lorusso Giuseppe. Riallinea si può scaricare e usare gratuitamente, anche per lavoro. Non si può modificare, decompilare, ridistribuire o vendere senza autorizzazione scritta. Il testo completo è in [LICENSE](LICENSE).

Segnalazioni e suggerimenti sono benvenuti nella sezione Issues.

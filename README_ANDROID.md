# Guida alla Pubblicazione su Android Store

Per pubblicare questo gioco sul Google Play Store, segui questi passaggi:

## 1. Requisiti
- Un account **Google Play Developer** (costo una tantum di $25).
- Node.js installato sul tuo PC.

## 2. Metodo Consigliato: Bubblewrap (TWA)
Il modo più veloce per trasformare una PWA in un'App Android è usare **Bubblewrap**.

### Passaggi:
1. Apri il terminale e installa lo strumento:
   `npm install -g @bubblewrap/cli`
2. Inizializza il progetto Android nella cartella dei tuoi file:
   `bubblewrap init --manifest=manifest.json`
3. Segui le istruzioni a schermo (nome app, colori, ecc.).
4. Genera il pacchetto firmato:
   `bubblewrap build`
5. Otterrai un file `.aab`. Questo è il file da caricare sulla Google Play Console.

## 3. Metodo Alternativo: Capacitor
Se vuoi aggiungere funzioni native (vibrazione, notifiche spinte, ecc.):
1. Inizializza npm: `npm init -y`
2. Installa Capacitor: `npm install @capacitor/core @capacitor/cli`
3. Aggiungi la piattaforma Android: `npx cap add android`
4. Copia i tuoi file nella cartella `www`.
5. Apri in Android Studio: `npx cap open android`

## 4. Note Importanti
- Assicurati che le icone (`icon-192.png` e `icon-512.png`) siano presenti prima di iniziare.
- Il gioco deve essere caricato su un dominio HTTPS pubblico per funzionare correttamente come Trusted Web Activity.

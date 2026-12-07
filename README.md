# Moto Tracker

Web app (PWA) per registrare il percorso in moto: velocità, distanza, tempo e audio della registrazione, con riproduzione sincronizzata e export video.

## Uso

Un unico file: `index.html`. Va ospitato su HTTPS, perché GPS e microfono su iPhone funzionano solo in contesto sicuro.

### GitHub Pages
1. Settings → Pages → Source: "Deploy from a branch", branch `main`, cartella `/ (root)`.
2. Apri l'indirizzo che compare in Pages su Safari dell'iPhone.
3. Condividi → "Aggiungi a Home".

## Funzioni
- Start / Stop: percorso, velocità (GPS), distanza, tempo, velocità massima, grafico.
- Audio: il microfono viene registrato insieme al percorso.
- Riproduzione: play, cursore, trascinamento sulla mappa o sul grafico, velocità 1×–8× (audio silenziato sopra 2×).
- Export video: 1280×720, mappa animata e audio sincronizzato (se la riproduzione è ≤ 2×). Dura quanto il percorso.
- Percorsi salvati nel browser (IndexedDB).

## Limiti
- Su iOS, quando lo schermo si spegne o l'app va in background, GPS e microfono si fermano.
- I dati restano nel browser del telefono: non sono sincronizzati né copiati altrove.

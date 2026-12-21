# TVITA · Nuvio Custom Channel Catalog

Addon Nuvio basato sul protocollo Stremio.

## Installazione

Manifest: https://tvita-nuvio-addon.vercel.app/manifest.json

In Nuvio apri **Impostazioni → Content & Discovery → Addons → Add addon** e incolla il manifest URL.

## Cosa contiene

- Catalogo visuale di 57 canali.
- Cover, background e logo personalizzati per ogni canale.
- Metadati statici per aprire la scheda del canale.
- Nessun endpoint stream, playlist, MPD, DRM o chiave.

## Artwork

Gli asset sono serviti dalla cartella `channel-list/<slug>/` di questa repository:
- `cover.png`
- `background.png`
- `logo.png`
- `focus.gif` (usata solo nella preview web: il protocollo addon standard non espone un campo per animazioni focus personalizzate).

Per aggiornare un'immagine basta sostituire il file mantenendo lo stesso nome e percorso. Vercel pubblica automaticamente i nuovi JSON a ogni push su `main`.

## Hosting

I JSON del catalogo sono statici e serviti da Vercel. Le risposte hanno CORS aperto per consentire a Nuvio di leggerle. Il progetto non interroga server IPTV o server del creatore.

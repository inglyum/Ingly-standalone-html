# Changelog import — Progetti 3D xTool (bozza)

## Import iniziale
- **Sorgenti**: pacchetto schede/metadati (`catalog.json`, 21 record) + pacchetto
  originali MakerWorld (20 cartelle con foto `.webp` + file `.3mf`).
- **Esito dry-run**: 21 record, id/slug unici, 0 collisioni con i 128 prodotti
  esistenti (SICILY/HOME/EVENT/B2B), immagini render 1050×1050 1:1, 0 file 3D
  originali nel pacchetto schede.
- **Prodotto**: `catalog-3d.json` (schema bozza nativo) + `render/` (CAD INGLY) +
  `images/` (20 set foto originali, git-ignored) + `models/` (20 × 3MF, git-ignored).
- **Mappatura**: 20/21 con foto+3MF originali; `REF-MW-3494649` (SrGrinch) presente
  nel CSV ma **senza cartella** nel pacchetto originali → resta col solo render CAD.
- **Prezzi bozza**: assegnati a 21/21 (`price_eur_draft`), riferimento interno, non attivi.
- **Diritti**: 18 Standard Digital File License, 3 Exclusive License (flaggati).
- **Gating**: tutti `publish=false`, `checkout_enabled=false`, `indexable=false`,
  `visibility=draft`, `rights=verification_required`.

## File toccati (repo)
- `+ data/progetti-3d-drafts/catalog-3d.json`
- `+ data/progetti-3d-drafts/render/*.jpg` (21 render CAD INGLY)
- `+ data/progetti-3d-drafts/README.md`, `CHANGELOG-import.md`, `.gitignore`
- `images/` e `models/` creati in locale ma **esclusi da git** (binari di terzi).
- **Nessuna modifica** a `data/catalog-seed.json` né ai prodotti esistenti.
- **Nessun deploy pubblico.**

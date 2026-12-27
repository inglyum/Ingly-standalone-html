# Progetti 3D xTool — dataset BOZZA (interno, non pubblico)

21 progetti di riferimento (dime / jig / organizer / supporti per macchine xTool),
importati come **bozze private** per revisione nel gestionale INGLY OS.

> ⚠️ **Non pubblicati, non vendibili, non indicizzabili.** Ogni record ha
> `publish=false`, `checkout_enabled=false`, `indexable=false`, `visibility=draft`,
> `rights.status=verification_required`. I prezzi sono **riferimenti interni**,
> non attivi sul sito.

## Cosa c'è
- `catalog-3d.json` — sorgente dati canonica (21 record, schema nativo bozza).
- `render/` — render CAD di presentazione (grafica INGLY, versionabili).
- `images/` — **foto originali degli autori** (MakerWorld). *Git-ignored.*
- `models/` — **file 3MF originali degli autori**. *Git-ignored.*

`images/` e `models/` restano **solo in locale** (vedi `.gitignore`): sono
contenuti di terzi e non vanno ridistribuiti (nemmeno in repo privata) finché i
diritti non sono verificati.

## Diritti e licenze (fonte: file dei progetti)
Tutti i modelli sono di **autori terzi** (lufree.cz, SrGrinch, bento3d, Troiano27,
Batmanfan67, Jchavis8063, AM3D, Laser3DCNC…). La grafica INGLY identifica il
catalogo, **non** la paternità del modello.

- **18 progetti** — *Standard Digital File License*: per vendita fisica,
  ridistribuzione dei file o uso delle immagini dell'autore serve **autorizzazione
  specifica**.
- **3 progetti** — *MakerWorld Exclusive License* (`rights.exclusive_license=true`):
  uso commerciale e ridistribuzione tipicamente **vietati**. NON pubblicare/vendere
  senza permesso esplicito. Sono: `3281331` (Dual Build Plate, Troiano27),
  `3755980` (X1 Module Swap Stand, bento3d), `3661055` (X1 Sliding Cross, Batmanfan67).

Nessun prototipo è stato stampato/collaudato: misure e compatibilità sono
dichiarazioni del progetto originale, da verificare su pezzi e macchine reali.

## Prezzi bozza
`production.price_eur_draft` è un **riferimento interno** basato sulla banda di
mercato osservata per dime laser stampate 3D ($14–26 ≈ €13–24), arrotondato a ,90.
Coaster/portachiavi in fascia bassa, kit e supporti strutturali in alto.
**Non** è un prezzo di vendita attivo.

## Prima di promuovere a prodotto pubblico (checklist)
1. Autorizzazione commerciale documentata dell'autore (vendita fisica e/o uso immagini).
2. Per i 3 a licenza esclusiva: permesso esplicito o esclusione.
3. Prototipo stampato, controllo dimensionale, test compatibilità macchina
   (riser/supporti: anche portata/stabilità).
4. Prezzo e disponibilità reali; immagini autorizzate.
5. Solo allora: `publish=true`, dati strutturati Product/Offer, sitemap/feed.

## Idempotenza
Chiave stabile = `id` (`REF-MW-<MakerWorld id>`). Ri-eseguire l'import rigenera lo
stesso dataset senza duplicati.

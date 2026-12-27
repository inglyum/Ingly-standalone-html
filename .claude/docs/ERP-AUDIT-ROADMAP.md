# INGLY OS — Audit & Roadmap "completalo per usarlo"

> Analisi del monolite `INGLY-OS-v68-COMPLETE-QA.html` (112.188 righe, ~130 moduli).
> Obiettivo del founder: pilotare tutto da un posto — magazzino, ordini, appuntamenti
> clienti — e integrare sito inglydesign.it + social. Priorità: **gratis / open source / GitHub**.
> Nota: inglydesign.it non è raggiungibile da questa sessione (proxy), stato sito da confermare.

## 1. Stato attuale in una riga
Non manca software, ne avanza: ~130 moduli. Manca una **sola verità dei dati** e **3 ponti
verso l'esterno** (sito, social, cloud). L'ossatura giusta (`AppStore` + IndexedDB) c'è già
ma molti moduli la scavalcano.

## 2. Cosa MANCA (in ordine di importanza)

### M1 — Una sola verità dei dati *(blocca tutto il resto)*
Stessa entità in archivi paralleli che non si parlano:
- Ordini: `ingly_orders` **+** `ingly_orders_pro_v1`
- Clienti: `ingly_clients` **+** `ingly_crm_v1`
- Magazzino: `ingly_magazzino_v34` **+** `ingly_warehouse_v1`
- Prodotti: `ingly_products` **+** `ingly_listino_v1` **+** `ingly_listini`

Serve: scegliere 1 store canonico per entità su `AppStore`/IndexedDB + migratori che travasano
i doppioni + moduli operativi che leggono/scrivono solo lì. **Costo: 0 (è codice).**

### M2 — Cruscotto operativo unico
Oggi non c'è una home che mostri insieme: appuntamenti di oggi, ordini aperti/in produzione,
stock sotto soglia, cassa. **Costo: 0.**

### M3 — Catene operative collegate
Magazzino↔ordini↔preventivi non si muovono insieme: un ordine non scala lo stock, lo stock
basso non genera riordino, il preventivo non diventa ordine con un clic. **Costo: 0.**

### M4 — Appuntamenti clienti veri
Esiste solo `ingly_calendario_` isolato, non agganciato al CRM né al cruscotto. **Costo: 0.**

### M5 — Integrazione sito inglydesign.it *(oggi inesistente)*
Niente sync catalogo/ordini. Richiede un backend (un file `file://` non può tenere chiavi né
ricevere ordini). **Costo: dipende dalla piattaforma del sito — vedi §4.**

### M6 — Social automatici
Oggi solo deep-link manuali (Centro di Comando). La pubblicazione automatica richiede backend.
**Costo: 0 self-host (serve però dove farlo girare).**

### M7 — Cloud sync / multi-dispositivo / backup automatico
`CloudSync`+Supabase già abbozzati ma non finiti. Serve per vedere gli stessi dati da telefono
e PC e non perdere nulla se si chiude il browser. **Costo: 0 (piano free Supabase).**

## 3. Cosa c'è GIÀ ed è GIÀ gratis
- **Hosting ERP**: GitHub Pages → `inglyum.github.io/ingly-os` (già live, 0€).
- **E-fattura SDI / XML**: modulo presente.
- **Backup/Export JSON** (`exportJSON`, `downloadBackup`, `importBackup`): portabilità dati, 0€.
- **Scanner/barcode in-browser**, preventivatori, 130 moduli: tutto client-side, 0€.
- **Scaffold Supabase** (`createClient`, chiavi): base pronta per §M5/M7.

## 4. Lo stack GRATIS / OPEN SOURCE che copre i buchi

| Buco | Soluzione gratis / OSS | Costo reale | Note |
|---|---|---|---|
| Hosting ERP + sito vetrina | **GitHub Pages** | 0€ | già in uso |
| Backend + DB + Auth + API | **Supabase** (free tier, OSS) | 0€ fino a 500MB DB / 50k utenti mese | già abbozzato nel file |
| Automazioni/cron (sync, backup, post programmati) | **GitHub Actions** | 0€ (2000 min/mese) | nessun server da tenere acceso |
| Social automatici | **Postiz** (OSS, self-host) | 0€ software | serve dove girarlo |
| Dove girare Postiz/backend H24 | **Oracle Cloud Always Free** VPS | 0€ (tier gratuito permanente) | alternativa al VPS a pagamento |
| Sito e-commerce | **WooCommerce/WordPress** (OSS) o statico+Supabase | 0€ software | dipende da cosa c'è ora |
| Sito e-commerce (se è Shopify) | API Shopify | richiede piano Shopify a pagamento | fork importante |
| Email transazionali | **Brevo/Resend** free tier | 0€ fino a ~300/giorno | conferme ordine |
| Immagini prodotto/AI | connettori già in questa sessione | — | non nel runtime del file |

**Il percorso 100% gratis più solido:** GitHub Pages (ERP+vetrina) + Supabase free (dati/sync/ordini)
+ GitHub Actions (automazioni) + Oracle Always Free (se e quando servono i social automatici).
Nessun canone mensile.

## 5. Avvertenze oneste
- I piani "free" hanno tetti (Supabase 500MB, Actions 2000 min): per Ingly oggi bastano e avanzano.
- **Social API** (Instagram/Facebook/TikTok): gratis ma richiedono un processo di approvazione
  app Meta/TikTok e un dominio pubblico. Finché non è pronto, il deep-link manuale già in uso funziona.
- **Sicurezza**: le chiavi (Supabase service key, API social) NON vanno mai dentro l'HTML
  distribuibile. Vivono in Supabase/GitHub Secrets. (Regola security-rules.md del progetto.)
- Se il sito è su **Shopify**, l'integrazione non è gratis al 100% (serve il piano Shopify).

## 6. Piano a fasi
- **Fase 0 — Unificazione dati (M1):** 1 store per entità + migratori. *Prerequisito.* Gratis.
- **Fase 1 — Cruscotto unico (M2) + appuntamenti (M4).** Gratis.
- **Fase 2 — Catene operative (M3):** ordine→stock→riordino→preventivo. Gratis.
- **Fase 3 — Cloud sync Supabase (M7):** finire CloudSync, multi-dispositivo + backup auto. Gratis.
- **Fase 4 — Sito (M5) + social (M6):** dipende da §4, qui entra Oracle Always Free + Postiz.

Punto di partenza consigliato: **Fase 0 sugli ORDINI** (i più duplicati), poi risalire.

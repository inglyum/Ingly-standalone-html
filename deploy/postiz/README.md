# 🚀 Postiz self-host per Ingly Design

Motore di **auto-pubblicazione social** (Instagram, Facebook, Pinterest, X, TikTok,
LinkedIn, YouTube, Threads, Google Business). Il **Centro di Comando** di INGLY OS
resta il *cervello* dove pianifichi; **Postiz** è il *motore* che pubblica da solo.

> ⚠️ **Non copre Etsy** (serve l'API Etsy a parte) né il sito.
> ⚠️ **Instagram** richiede un account **Business/Creator** collegato a una **Pagina Facebook**.

Costo: **software gratis** (AGPL-3.0). Paghi solo il VPS (~€4–6/mese).

---

## Cosa ti serve (una volta)

1. **Un VPS** Linux: **2 vCPU · 4 GB RAM · 20 GB disco**, Ubuntu 22.04+.
   Economici e adatti: Hetzner CX22, Contabo, DigitalOcean, OVH.
2. **Un (sotto)dominio**, es. `postiz.tuodominio.it`, con un record DNS **A**
   che punta all'**IP del VPS**. (Se non hai un dominio, ne basta uno da pochi €/anno.)
3. 20 minuti.

---

## Installazione (passo-passo)

### 1) Prepara il VPS
Collegati via SSH e installa Docker:
```bash
curl -fsSL https://get.docker.com | sh
```

### 2) Copia questa cartella sul VPS
Metti i file `docker-compose.yml`, `Caddyfile`, `.env.example` in una cartella, es. `~/postiz/`.

### 3) Configura i segreti
```bash
cd ~/postiz
cp .env.example .env
nano .env
```
Compila:
- `POSTIZ_DOMAIN` → il tuo sottodominio (es. `postiz.ingly.it`)
- `JWT_SECRET` → genera con `openssl rand -hex 32` e incolla
- `POSTGRES_PASSWORD` → una password robusta a tua scelta

### 4) Apri le porte e avvia
Assicurati che le porte **80** e **443** siano aperte sul firewall del VPS, poi:
```bash
docker compose up -d
```
Caddy prende da solo il certificato HTTPS. Dopo ~1 minuto apri:
**https://postiz.tuodominio.it**

### 5) Crea il tuo account
Registrati nella schermata di Postiz. Poi, per sicurezza, imposta
`DISABLE_REGISTRATION: "true"` nel `docker-compose.yml` e rilancia
`docker compose up -d` (così nessun altro può registrarsi).

---

## 6) Collegare i canali social

Postiz pubblica tramite le **tue** app sviluppatore su ogni piattaforma.
Per ciascun canale che vuoi usare:

1. Registra un'app sul portale sviluppatori della piattaforma
   (Meta for Developers per IG/FB, Pinterest Developers, X Developer Portal…).
2. Come **redirect/callback URL** usa: `https://postiz.tuodominio.it/api/integrations/social/<rete>`
   (Postiz mostra l'URL esatto quando colleghi il canale).
3. Copia `App ID` / `App Secret` (o Client ID/Secret) nel file `.env`,
   **decommenta** le righe corrispondenti nel `docker-compose.yml`, poi `docker compose up -d`.
4. In Postiz → *Settings/Channels* → collega il canale (fa l'OAuth).

📄 Elenco aggiornato dei provider e delle variabili esatte:
**https://docs.postiz.com/providers**

> ⏳ **Meta (Instagram/Facebook), TikTok, YouTube** richiedono la *review* dell'app:
> può volerci **qualche settimana**. Inizia da qui se IG/FB sono prioritari.
> Pinterest e X sono in genere più rapidi.

---

## 7) Collegare al Centro di Comando (INGLY OS)

In INGLY OS → **🎛️ Centro di Comando → ⚙️ Impostazioni** → campo
**"Istanza Postiz"**: incolla `https://postiz.tuodominio.it`.
Comparirà il pulsante **"Apri calendario Postiz"** per saltare dal piano al motore.

---

## Comandi utili

```bash
docker compose logs -f postiz     # vedere i log
docker compose pull && docker compose up -d   # aggiornare Postiz
docker compose down               # fermare (i dati restano nei volumi)
```

## Backup (consigliato)
I dati stanno nei volumi Docker `postgres-volume` e `postiz-uploads`.
Backup del database:
```bash
docker exec postiz-postgres pg_dump -U postiz-user postiz-db-local > backup_$(date +%F).sql
```

---

### Riferimenti
- Docs ufficiali: https://docs.postiz.com
- Repo: https://github.com/gitroomhq/postiz-app
- Provider/chiavi: https://docs.postiz.com/providers

*Verifica sempre la compose e le variabili sui docs ufficiali: Postiz evolve e i
nomi possono cambiare tra le versioni.*

# Google Search Console: guida passo passo (schermate in inglese)

Ci vogliono circa 10 minuti, da computer. Ogni pulsante è scritto **in grassetto inglese**, così lo trovi uguale sullo schermo.

> Io non posso entrare nel tuo account Google: servirebbero la tua password e il codice di verifica, e non devi mai darli a nessuno, nemmeno a me. Quello che posso fare da qui lo faccio io (punto 3).

---

## 1. Entra e controlla se il sito è già collegato

1. Apri **https://search.google.com/search-console** e accedi con l'account Google che userai per il sito (per esempio mrgiuse.inglima@gmail.com).
2. In alto a sinistra c'è un menu a tendina con il nome del sito.
   - Se vedi già **inglydesign.it** o **https://inglydesign.it/**, il sito è collegato: passa al punto 4.
   - Se compare **Welcome to Google Search Console**, o il sito non c'è nell'elenco, continua con il punto 2.

## 2. Aggiungi il sito (si fa una volta sola)

1. Nel menu in alto a sinistra clicca **+ Add property**.
2. Compaiono due riquadri. Usa quello a destra, **URL prefix**.
3. Scrivi `https://inglydesign.it/` e clicca **Continue**.
4. Google ti chiede di dimostrare che il sito è tuo. Apri la voce **HTML tag**: compare una riga che inizia con
   `<meta name="google-site-verification" content="…">`
5. Clicca **Copy** e incollami quella riga qui in chat. Non è una password, ed è normale che stia in chiaro nel codice del sito.
6. **Non chiudere quella finestra.** Io metto la riga nel sito e ti mando la PR da pubblicare. Quando ti dico «è online», torna lì e clicca **Verify**. Deve comparire **Ownership verified**.

> Se invece Google ti propone solo **Domain** con un record **TXT**: quel metodo passa da Cloudflare. Scegli comunque **URL prefix**, che è più semplice.

## 3. Mandagli la mappa del sito (una volta sola)

1. Nel menu a sinistra clicca **Sitemaps**.
2. In **Add a new sitemap** scrivi `sitemap.xml` (la prima parte dell'indirizzo è già scritta) e clicca **Submit**.
3. Deve comparire **Sitemap submitted successfully**. Dopo qualche ora o qualche giorno lo stato diventa **Success**, con 119 pagine trovate.

## 4. Chiedi a Google di leggere subito la guida O1 Omni

1. In alto c'è la barra **Inspect any URL in "https://inglydesign.it/"**.
2. Incolla `https://inglydesign.it/xtool-o1-omni/` e premi Invio.
3. Aspetta qualche secondo. Compare una di queste due scritte:
   - **URL is not on Google**: clicca **Request indexing**, aspetta circa un minuto e deve comparire **Indexing requested**;
   - **URL is on Google**: la pagina è già su Google e non devi fare nulla.
4. Fai lo stesso con queste pagine (al massimo una decina al giorno):
   - `https://inglydesign.it/xtool/`
   - `https://inglydesign.it/macchine/o1-uv`
   - `https://inglydesign.it/`

## 5. Controlla i risultati dopo 1–2 settimane

- Nel menu a sinistra **Performance**, poi **Search results**:
  - **Total clicks** sono le persone arrivate al sito da Google;
  - più in basso, la scheda **Queries** mostra le parole cercate (per esempio «xtool o1 omni»);
  - la scheda **Pages** mostra quali pagine portano più visite.
- Se vuoi, posso leggere questi numeri al posto tuo e farti un riassunto in italiano: basta collegare Search Console tramite Windsor.ai (ti mando il link). Così posso solo **leggere** i dati, non cambiare niente.

---

### Cosa ho già fatto io in automatico

- **Mappa del sito** (`sitemap.xml`) con tutte le 119 pagine, aggiornata a ogni pubblicazione.
- **Avviso automatico a Bing** (IndexNow) a ogni pubblicazione. Bing serve anche le ricerche di ChatGPT e Copilot.
- **File `llms.txt`** per gli assistenti AI, con i fatti chiave della guida.
- **Dati strutturati** (articolo, domande frequenti, procedura) che Google legge per i risultati arricchiti.

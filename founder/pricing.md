# Pricing — Linea premium pietra lavica dell'Etna (Ingly Design)

> Fonti: curva Van Westendorp da 20 compratori **simulati** (`pricing-curve.md`, seed 417190)
> + regola di margine KB Ingly. **Non** ancora incrociato con prezzi competitor reali
> (proxy ha bloccato le ricerche live) né con il costo unitario verificato (`/founder-cfo`
> non ancora eseguito). Valori in **EUR** (il tool stampa `$` ma legge gli euro del panel).

## 1. Cosa dicono i compratori (curva)

| punto | prezzo | significato |
| --- | ---: | --- |
| PMC | €30,27 | sotto: "troppo economico per essere buono" |
| OPP | €30,62 | minima resistenza (ma ancorato al riflesso "souvenir") |
| **IPP** | **€55,47** | tanti "affare" quanti "caro" → il punto naturale dell'hero |
| **PME** | **€135,56** | sopra: troppi non comprano → **tetto duro** |

**Fascia accettabile: €30–135.** Mediane: troppo-economico €20 · affare €45 · caro €120 · troppo-caro €190.

## 2. Il verdetto sui tre tier attuali

| tier attuale | prezzo | lettura sulla curva | azione |
| --- | ---: | --- | --- |
| Entry | €50,90 | appena **sotto** l'IPP (€55,47) → zona "affare" | **tieni**, c'è anche piccolo spazio a €54,90 |
| Standard | €99,90 | **dentro** la fascia, sotto il PME | **tieni come hero** |
| Premium | €154,90 | **~€19 SOPRA il tetto PME (€135,56)** | **abbassa a €129,90** o giustifica con materiale superiore reale |

Il dato più azionabile: **il premium a €154,90 è fuori mercato per questo panel.** Più di un
compratore lo marca "troppo caro" già a 130–200. O lo porti sotto il tetto (€129,90), o la
differenza col tier standard deve essere **materiale e lavorazione** visibili (es. pietra +
ottone MOPA, formato grande), non solo il prezzo — altrimenti è rumore.

## 3. Il pavimento di margine (regola KB)

Formula Ingly: `(Materiale + Macchina + Lavoro + Design) × markup`, arrotondato a ,90.
Markup **B2C ×3 (min 65%)**, **B2B ×2,3 (min 55%)**. Lavoro €18/h.

Stima di costo variabile per il pezzo standard (**da verificare con `/founder-cfo`**, qui
derivata dalla formula, non misurata): blank pietra+imballo ~€13 · tempo laser ~€5 ·
lavoro 0,5h ×€18 = €9 · design ammortizzato ~€3 → **~€30 costo variabile**.
A €99,90 → margine lordo ~70% ✓ sopra il minimo 65%. A €54,90 entry → margine ~45%: **sotto
il minimo B2C** → l'entry regge solo se il costo variabile scende sotto ~€19 (formato piccolo,
meno pietra/tempo). **Da confermare prima di fissarlo.**

## 4. Prezzo raccomandato + scala (good / better / best)

- **Hero: €99,90** (standard). Dentro la fascia, margine KB-conforme, è il prezzo da spingere.
- **Scala:**
  - *Good — €54,90:* formato piccolo, personalizzazione L1 (nome). Zona "affare" sulla curva.
    ⚠️ ridisegna il costo per rispettare il minimo di margine.
  - *Better — €99,90:* formato medio, L2 (nome+data+città), numerazione + certificato. **Il cuore.**
  - *Best — €129,90* (non 154,90): formato grande o pietra+ottone, L3 (logo/brand). **Sotto il tetto.**
- Motivo per salire di gradino: non il prezzo ma **materiale e lavorazione** (MDF→betulla→
  betulla+UV→+ottone), coerente con la regola "la differenza tra i tier è la lavorazione".

## 5. Offerta di lancio (senza educare allo sconto)

**"Prima serie numerata — edizione fondatori"**: i primi N pezzi escono con numeri di serie bassi
(1/200, 2/200…) + incisione del certificato inclusa, a prezzo pieno, **con data di chiusura**.
Scarsità reale invece di sconto. **Niente** finto "prezzo era €X": vietato dalla regola KB.

## 6. Cosa testare con compratori veri (2 prezzi nella fascia)

- Due landing / due inserzioni Etsy sullo **standard a €89,90 vs €99,90** → quale converte.
- Pre-sale sull'**entry €49,90 vs €54,90** per trovare il pavimento che il margine regge.
- Il test decisivo non è il prezzo ma la **prova**: la stessa pagina con/senza foto reali +
  recensioni converte in modo molto diverso (vedi obiezioni sotto).

## 7. Obiezioni prezzo verbatim (per il marketing)

1. *"€99 per un oggetto souvenir è troppo"* — ancora mentale "bancarella": va rotta con
   materia (pietra vera dell'Etna) e numerazione, non con lo sconto.
2. *"Posso trovare qualcosa di simile che costa meno"* — rispondi con l'autenticità certificata
   e la serie limitata, non col ribasso.
3. *"La numerazione limitata è reale o una trovata?"* — dichiara la tiratura massima stampata
   sul pezzo (es. 1/200): è ciò che P020 ha detto sbloccherebbe l'acquisto.

## Lacune da chiudere

- **Competitor reali:** non recuperati live (proxy). Esegui `/founder-competitors` per i prezzi
  dei sostituti (souvenir premium siciliani, pietra lavica incisa, regalistica di ricorrenza).
- **Costo unitario:** la stima §3 va misurata con `/founder-cfo` (`numbers.json`) prima di
  fissare l'entry.

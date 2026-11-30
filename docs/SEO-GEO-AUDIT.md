# Audit SEO / GEO — Marchesi di Grésy

Data: 2026-11-30 · Sito: https://www.marchesidigresy.com (Astro statico, IT/EN, live dal 29/09/2026)
Metodo: ispezione sorgente (`src/`, `content/`, `public/`) + dati reali Google Search Console (proprietà `https://www.marchesidigresy.com/`, ~11 giorni dal 17/11) + framework GEO.

> Questo è un documento di lavoro per decidere **cosa** implementare. Nessuna modifica al sito è stata fatta.

---

## 1. Executive summary

Il sito è **tecnicamente sano**: sitemap, robots, canonical self-referencing, hreflang IT/EN/x-default, HTTPS, redirect 301 legacy, GA4 + GSC collegati. 51 pagine indicizzate. Le basi del porting sono solide.

I margini di crescita veri non sono tecnici di base, ma di **messa a fuoco**:

1. **Title e meta description deboli** → si perdono clic su impressioni **già presenti**. Pagine come `/wine-resort` (625 impressioni, CTR **0,8%**) e `/letenute` (581 impr., **0,9%**) hanno titoli nudi ("Ospitalità", "Le Tenute") che non invogliano il clic. È il quick win a ROI più alto: migliora i clic senza creare nuovi contenuti.
2. **19 schede vino scarne e orfane** → Google ne ha **19 "Rilevata, ma non indicizzata"** (coincidono: sono esattamente le 19 schede IT). Non sono linkate da nessuna pagina (solo in sitemap) e contengono solo nome + foto + PDF. Collegarle e arricchirle le sblocca per l'indicizzazione.
3. **Zero dati strutturati (JSON-LD)** → il sito è invisibile al Knowledge Graph di Google e agli assistenti AI come entità. Per una cantina con NAP, social e prodotti già disponibili nei dati, è la leva più forte sia per la SEO sia per la GEO.
4. **Zero asset GEO** → niente `llms.txt`, niente blocchi-risposta/FAQ, niente Open Graph. Contenuti non "estraibili" né citabili da ChatGPT/Perplexity/AI Overviews.

**La scoperta non-brand è a zero** (tutte le query top sono brand: "marchesi di gresy", "martinenga barbaresco"…). Normale per una proprietà di 11 giorni, ma anche conseguenza diretta dei punti 1–3.

---

## 2. Dati reali — Google Search Console (dal 17/11, ~11 giorni)

| Metrica | Valore |
|---|---|
| Clic totali | 234 |
| Impressioni | 2.180 |
| CTR media | 10,8% |
| Posizione media | 4,5 |

**Query (92 totali) — tutte brand/navigazionali:**
`marchesi di gresy` 61 clic/261 impr · `martinenga barbaresco` 11/35 · `tenute cisa asinari…` 10/64 · `marchesi di gresy barbaresco` 7/53 · `martinenga` 4/34 · `gresy` 3/39. Nessuna query generica di prodotto/territorio ("barbaresco docg", "moscato d'asti", "cantine langhe").

**Pagine ad alte impressioni e CTR basso → opportunità title/description immediata:**

| Pagina | Impr. | Clic | CTR | Nota |
|---|---:|---:|---:|---|
| `/wine-resort` | 625 | 5 | **0,8%** | titolo "Ospitalità" |
| `/letenute` | 581 | 5 | **0,9%** | titolo "Le Tenute" |
| `/i-vini` | 692 | 18 | 2,6% | titolo "I Vini" |
| `/contatti` | 470 | 7 | 1,5% | titolo "Contatti" |
| `/martinenga` | 681 | 32 | 4,7% | migliore (semi-brand) |
| `/` (home) | 1.322 | 143 | 10,8% | brand |

**Indicizzazione:** 51 indicizzate · 29 no, di cui:
- **19 "Rilevata, ma attualmente non indicizzata"** ← le schede vino orfane/scarne
- 5 "Pagina con reindirizzamento" (redirect legacy — atteso)
- 3 "Duplicata senza canonico" · 1 "Alternativa con canonical" · 1 "404" (il redirect press-area — atteso)

---

## 3. Findings — Tecnico / On-page

### 3.1 Title tag nudi, senza brand né keyword — IMPATTO ALTO
- **Evidenza:** `content/*.md` → `title: "La Serra"`, `"Ospitalità"`, `"Le Tenute"`, `"I Vini"`, `"Contatti"`. Le schede vino passano `title={w.name}` (solo il nome). La home è solo il nome dell'azienda, senza "Barbaresco/Langhe/cantina".
- **Impatto:** CTR bassissimo su pagine che ricevono già impressioni (vedi §2); nessun termine di territorio/prodotto nei titoli.
- **Fix:** title unici, 50-60 caratteri, con brand + keyword. Es.: `Martinenga | Tenuta nel cuore del Barbaresco – Marchesi di Grésy`, `Wine Resort in Langa – Dai Grésy | Marchesi di Grésy`, `I nostri vini: Barbaresco, Langhe e Moscato | Marchesi di Grésy`. Implementazione: campo frontmatter opzionale `seoTitle` + default in `Base.astro` che appende il brand quando manca.
- **Priorità:** 1

### 3.2 Meta description assenti o generiche — IMPATTO ALTO
- **Evidenza:** `Base.astro` emette la description solo se passata. Le pagine passano `page.intro` (prosa lunga, spesso >160 caratteri, a volte con HTML inline su EstateDetail). **Le schede vino non passano alcuna description.**
- **Impatto:** snippet SERP troncati o auto-generati da Google; 19 schede vino senza description.
- **Fix:** campo `seoDescription` (150-160 car.) per pagina; per le schede vino generarla dai dati del vino.
- **Priorità:** 1

### 3.3 Nessun Open Graph / Twitter Card — IMPATTO MEDIO-ALTO
- **Evidenza:** `grep "og:|twitter:"` in `src/` → vuoto.
- **Impatto:** condivisioni social e anteprime (WhatsApp, Facebook, iMessage, LinkedIn) senza immagine/titolo/descrizione; segnale in meno per alcuni AI.
- **Fix:** in `Base.astro` aggiungere `og:title/description/type/url/image/locale` + `og:locale:alternate` e `twitter:card=summary_large_image`. Immagine default: hero/crest; per i vini la bottiglia.
- **Priorità:** 1

### 3.4 Home senza `<h1>` — IMPATTO MEDIO
- **Evidenza:** `index.astro` passa `Hero` senza `title` → `Hero.astro` emette l'`<h1>` solo con `title`. La home non ha quindi un H1; la gerarchia parte dai titoli di sezione.
- **Impatto:** la pagina più importante non dichiara il suo tema con l'elemento semantico principale.
- **Fix:** aggiungere un `<h1>` in home. Per non toccare il layout fedele alla produzione, può essere `sr-only` (visivamente nascosto, letto da Google/AI), es. "Tenute Cisa Asinari dei Marchesi di Grésy — Barbaresco e grandi vini di Langa".
- **Priorità:** 2

### 3.5 Sitemap senza alternate hreflang i18n — IMPATTO MEDIO
- **Evidenza:** `astro.config.mjs` usa `sitemap()` senza config i18n → la sitemap non contiene i `<xhtml:link>` alternate. L'hreflang nel `<head>` c'è ed è corretto, quindi non è un blocco, ma manca il doppio segnale.
- **Fix:** configurare `@astrojs/sitemap` con `i18n` (defaultLocale `it`, locales `it`/`en`).
- **Priorità:** 3

### 3.6 robots.txt — OK
- `Allow: /` per tutti → i crawler AI (GPTBot, PerplexityBot, ClaudeBot, Google-Extended) **sono ammessi**. Nessuna azione necessaria. (Opzionale: righe `Allow` esplicite per chiarezza.)

---

## 4. Findings — Contenuto e link interni

### 4.1 Schede vino orfane — IMPATTO ALTO
- **Evidenza:** 0 link interni a `/vini/<slug>` (`grep` su `src/` e `content/`). Il catalogo `WineCatalog.astro` mostra le bottiglie come `<div>`, non come `<a>`. Le 19 schede (38 con EN) sono raggiungibili solo via sitemap.
- **Impatto:** nessun flusso di PageRank interno → Google le percepisce come poco importanti → **19 non indicizzate**.
- **Fix:** rendere ogni bottiglia del catalogo un link alla scheda `/vini/<slug>`. Richiede di allineare i nomi del catalogo (`content/i-vini.md`) agli slug (`src/data/wines.js`).
- **Priorità:** 2

### 4.2 Schede vino "thin" — IMPATTO ALTO (SEO + GEO)
- **Evidenza:** `src/data/wines.js` → ogni vino ha solo `name`, `category`, `bottle`, `tech` (PDF), `hires`, `vintages`. Nessuna descrizione, vitigno, denominazione estesa, nota degustativa, abbinamento.
- **Impatto:** pagine troppo scarne per rankare o per essere citate da un AI. Classico "thin product page".
- **Fix:** arricchire ogni scheda (vitigno, denominazione, tenuta di origine, breve nota degustativa, abbinamenti) IT/EN. Materiale già disponibile nelle schede tecniche PDF. Abilita anche lo schema `Product`.
- **Priorità:** 2

---

## 5. Findings — GEO (Generative Engine Optimization)

Obiettivo: essere **citati/sorgente** da ChatGPT, Perplexity, Google AI Overviews, Claude per query come "produttori di Barbaresco", "cosa è la Martinenga MGA", "cantine delle Langhe da visitare".

### 5.1 Nessun dato strutturato / entità — IMPATTO ALTO
- Niente JSON-LD → l'azienda non è un'entità riconoscibile. Fix: schema (vedi §6).

### 5.2 Nessun `llms.txt` — IMPATTO MEDIO, costo basso
- **Fix:** creare `/public/llms.txt`: cos'è l'azienda, dove si trova, cosa produce, link alle pagine chiave (tenute, vini, wine resort, contatti). Vero in modo verificabile, conciso.
- **Priorità:** 1

### 5.3 Contenuti non "estraibili" / niente blocchi-risposta — IMPATTO MEDIO
- Gli AI estraggono **passaggi**, non pagine. Mancano blocchi-risposta autosufficienti e FAQ.
- **Fix:** aggiungere brevi blocchi che rispondono a domande naturali (40-60 parole): "Cos'è la Martinenga?", "Cos'è il Barbaresco DOCG?", "Si può visitare la cantina?", "Dove si trova?". Fatto bene serve sia le persone sia gli AI (no contenuti separati "per l'AI"). Abilita lo schema `FAQPage`.
- **Priorità:** 2

### 5.4 Materia prima citabile già presente — da valorizzare
- Fatti forti e specifici già nei contenuti: **monopolio di vinificazione dal 1797**, Martinenga come MGA di Barbaresco, quattro tenute, selezione in vigna. Sono fatti datati e verificabili (ottimi per citazioni Aui). Vanno resi strutturati e messi in evidenza, non sepolti nella prosa.

### 5.5 Presenza di terze parti (off-site) — IMPATTO ALTO, lungo termine
- Gli AI citano Wikipedia, portali di settore, recensioni più del sito stesso. Verificare/curare una scheda Wikipedia/Wikidata dell'azienda e la presenza su portali enologici rafforza entità e citazioni. Fuori dal perimetro del codice.

---

## 6. Piano dati strutturati (JSON-LD) — da implementare con la skill `schema`

Tutti i dati necessari sono già nel repo (`content/site.md`, `content/contatti.md`, `src/data/wines.js`).

| Schema | Dove | Dati sorgente |
|---|---|---|
| `Winery` / `Organization` | globale (`Base.astro`) | ragione sociale, logo/crest, indirizzo, tel, P.IVA, `sameAs` → Facebook/Instagram/Twitter |
| `LocalBusiness` (Winery) + `geo` | home + `/contatti` | indirizzo Barbaresco (CN), telefono, link Google Maps |
| `Product` (vino) | ogni `/vini/<slug>` | nome, immagine bottiglia, brand=Marchesi di Grésy, categoria, denominazione |
| `BreadcrumbList` | schede vino e tenute | Home › I Vini › `<vino>` |
| `FAQPage` | pagine con blocchi FAQ (§5.3) | le domande/risposte aggiunte |

> Nota: i vini **non** si vendono online → nessun `Offer`/prezzo (corretto non inventarlo).

---

## 7. Roadmap a priorità

### P1 — Quick win (alto ROI, rischio basso, nessun cambiamento visibile al cliente)
1. **Title + meta description** unici e keyword-oriented su tutte le pagine (frontmatter `seoTitle`/`seoDescription` + default in `Base.astro`). → agisce sul CTR di impressioni già presenti.
2. **JSON-LD `Organization`/`Winery`** globale + **`LocalBusiness`** su home/contatti. → entità per Google + AI.
3. **Open Graph + Twitter Card** in `Base.astro`. → anteprime social + segnale AI.
4. **`llms.txt`** alla root.
5. **`<h1>` (sr-only) in home.**

### P2 — Alto impatto (richiede un po' di contenuti)
6. **Collegare il catalogo alle schede vino** (`WineCatalog` → `/vini/<slug>`). → risolve le 19 pagine orfane, sblocca i 19 "non indicizzati".
7. **Arricchire le schede vino** (vitigno, denominazione, tenuta, nota degustativa) IT/EN + `Product` schema.
8. **Blocchi-risposta + FAQ** (`FAQPage`) sulle pagine chiave (tenute, wine resort, vini).
9. **`BreadcrumbList`** su schede vino e tenute.

### P3 — Struttura / lungo termine
10. **Sitemap con alternate i18n** (`@astrojs/sitemap` i18n).
11. **Contenuti topic-cluster** per query non-brand ("visitare cantine Langhe", "produttori Barbaresco") su wine-resort/tenute.
12. **Entità off-site** (Wikipedia/Wikidata, portali di settore) per authority e citazioni AI.
13. **Monitoraggio AI visibility** mensile: query brand+prodotto su ChatGPT/Perplexity/AI Overviews; CTR GSC sulle pagine toccate.

---

## 8. Gate (da AGENTS.md)
- Modifiche ai contenuti/head/schema → su `main`, build e verifica locale.
- **Deploy in produzione** (branch `deploy` → RunCloud), DNS, nginx → restano **gate**: nulla di live senza ok esplicito dell'utente.
- `public/assets/` e mappe vigne → non si toccano (byte-identici alla produzione).

# HANDOFF — Marchesi di Grésy

Aggiornato: 2026-11-30

## 1. Obiettivo
Sito della tenuta Marchesi di Grésy portato da Webflow a **Astro statico** self-hosted su RunCloud, per eliminare il canone Webflow. Bilingue IT/EN, Claude come CMS via Markdown. **Live in produzione dal 29/09/2026.**

## 2. Stack e architettura
- Stack: Astro ^5 (statico), contenuti Markdown (`content/`, `content/en/`), token via `scripts/build-tokens.mjs`, font Adobe Typekit `iug5ckz`.
- Servizi: RunCloud (VPS `45.141.22.157`, web app `mdg`, PHP 8.3), DNS su Aruba, posta Google Workspace, form via SendGrid. Il sito live gira dal branch `deploy`.
- Struttura: `content/` (CMS Markdown), `src/` (pagine/componenti/stili), `public/` (asset + `contact.php`), `deploy/` + `docs/` (config e runbook).

## 3. Avvio
```
npm install
npm run dev
npm run build
```
Nessun test. Variabili d'ambiente per il build: **nessuna**. La API key SendGrid sta solo sul server (nginx `fastcgi_param SENDGRID_API_KEY`), non nel repo.

## 4. Stato attuale
- **Funziona (verificato 29/09):** `https://www.marchesidigresy.com` live su RunCloud, cert Let's Encrypt valido (→ 28/12), apex → 301 → www. DNS propagato su tutti i resolver. **Modulo contatti attivo**: POST → `{"ok":true}`, mail consegnata in inbox (test a info@simoneattana.com).
- **Live (verificato 18/11):** GA4 consent-gated sulla **proprietà propria `G-YYBYJVM4J1`**, sitemap (`/sitemap-index.xml`, 60 URL) e `robots.txt` **in produzione** su `www.marchesidigresy.com` (HTTP 200).
- **Live (verificato 26/11):** redirect 301 dei vecchi URL Webflow mappati alle **pagine nuove corrispondenti** (standalone nginx RunCloud), verificati live.
- **Live (verificato 30/11):** quick win SEO/GEO **P1** — title+description keyword-oriented IT/EN, JSON-LD `Winery`+`WebSite` su tutte le pagine, Open Graph/Twitter, `public/llms.txt`, H1 sr-only — **in produzione** (home/pagine/schede vino IT+EN + `llms.txt` → HTTP 200, title/OG/JSON-LD nuovi live). Audit completo in `docs/SEO-GEO-AUDIT.md`.
- **Live (verificato 30/11, P2 invisibile):** Product + BreadcrumbList JSON-LD su schede vino (**19**×2) e tenute + sitemap con alternate i18n — in produzione (deploy `d66ea5a`), **zero impatto visivo** (body renderizzato identico, verificato). ⚠ `main` indietro di commit non pushati.
- **Da fare a mano (utente):** vedi Prossimi passi.

## 5. Ultima sessione (2026-11-30) — SEO/GEO P1
- **Audit SEO/GEO completo** (`docs/SEO-GEO-AUDIT.md`) con dati reali GSC (~11 gg dal 17/11: 234 clic, 2,18K impr., CTR 10,8%, pos. 4,5; query quasi solo brand; **51 pagine indicizzate / 29 no, di cui 19 "Rilevata ma non indicizzata"** = schede vino orfane e scarne).
- **Implementati i quick win P1** (gate piano→codice ok dall'utente), build verde (60 pagine), verificati nell'output HTML IT+EN:
  - **Title + meta description** keyword-oriented su tutte le pagine (nuovi `seoTitle`/`seoDescription` nei frontmatter + default brand " — Marchesi di Grésy" in `Base.astro`).
  - **JSON-LD** `@graph` (`Winery` con NAP/`sameAs`/P.IVA/`foundingDate` 1797 + `WebSite`) su **tutte** le pagine, da nuovo blocco `org` in `content/site.md`.
  - **Open Graph + Twitter Card** in `Base.astro`; **`public/llms.txt`**; **`<h1>` sr-only** sulle home IT/EN (+ utility `.sr-only`).
- File toccati: `src/layouts/{Base,Page,EstateDetail,Contatti,CookiePolicy,WineDetail}.astro`; `src/pages/{index,i-vini,letenute}.astro` + gemelli `en/`; `content/*.md` + `content/en/*.md` (20 file) + `content/site.md`; `src/styles/global.css`; `public/llms.txt`; `docs/SEO-GEO-AUDIT.md`; `CHANGELOG.md`.
- **P1 live e pushato:** `main` `8e32dd1`+`c7e9ac0` (su origin), deploy `d664b79` → live.
- **P2 invisibile fatto e live (30/11):** Product + BreadcrumbList JSON-LD su schede vino (**19**×2) e tenute, sitemap con alternate i18n. Deploy `d66ea5a`, verificato live (schema+sitemap+200). `main` `42f9996` (+ nota HANDOFF) **non ancora pushato**. Zero impatto frontend (body renderizzato identico, verificato).
- **P2 restante (tocca il frontend → richiede ok):** collegare catalogo→schede vino (⚠ link **rimossi di proposito** per fedeltà, vedi CHANGELOG "Removed"; prima verificare com'era in produzione Webflow), testi/FAQ visibili sulle schede. Opzione **invisibile**: estrarre vitigno/note dai PDF (`public/assets/wines/*/scheda-tecnica.pdf`) per arricchire il `Product` schema.

### Sessione precedente (26/11)
- **Alert Google Search Console "Nuovi motivi impediscono l'indicizzazione".** Analizzato il report *Indicizzazione pagine*: **nessun difetto reale** — i motivi (reindirizzamento, duplicata senza canonico, 404, alternativa con canonical) sono il normale strascico della migrazione. 49 pagine indicizzate, 60/60 URL sitemap a 200, canonical self + hreflang IT/EN corretti (verificato live).
- **Link rotti legacy → pagine nuove (301).** Ricostruita la struttura URL della vecchia produzione Webflow (snapshot `../marchesidigresy-webflow-snapshot` + grafo link interni + GSC); ogni vecchio URL rotto o mandato genericamente in home ora reindirizza alla pagina corrispondente: `/about`→`/letenute`, `/agriturismo`→`/wine-resort`, `/diary`→`/`, `/vini/chardonnay`(+`-copy`,`-copy-2`)→`/vini/chardonnay-langhe-doc`, `/news`+`/news/*`+`/press`+`/press-area/*`→`/i-vini`.
- **Deploy:** regole aggiunte alla standalone nginx `mdg.location.main-before.www-to-non-www.conf` dal pannello RunCloud (`nginx -t` ok + reload); handler `/contact.php` (chiave SendGrid) **lasciato intatto**. Verificato live: vecchi URL → 301 al target giusto, target → 200, pagine IT/EN e URL puliti → 200. Repo: `deploy/nginx-runcloud.conf` allineato.
- **Push + convalida GSC (26/11).** `main` pushato su GitHub (origin allineato, commit `7d1d285`). In Search Console avviata **"Convalida correzione"** sui 2 motivi legati ai redirect: *Pagina con reindirizzamento* (5 vecchi URL: /about, /agriturismo, /diary, /news/nebbiolo-prima-2015, /press) e *Non trovata (404)* (1 URL: `/press-area/wineok-com-agosto-2016`, ora 301→`/i-vini`). Attesa esito Google (giorni/settimane). Nota: il motivo "reindirizzamento" resterà classificato come redirect — è lo stato corretto, un eventuale esito "non riuscita" è normale.

### Sessione precedente (18/11) — Analytics/SEO
- **Verifica connessioni Analytics/Search Console.** Scoperto che il GA4 del sito Webflow (`G-XYWY12QBCB`, su tutte le pagine) era stato **perso nel porting**: assente in sorgente e sul live. GSC risulta ancora verificato via TXT DNS (`google-site-verification=UoeIKdKUCv8…`, su apex+www), ma il sito non aveva sitemap né robots (404).
- **Fatto:** riagganciato GA4 **dietro consenso** del banner (nuovo `src/components/Analytics.astro`; `CookieBanner.astro` emette `mdg:consent`, GA parte senza reload); aggiunta **sitemap** (`@astrojs/sitemap` → `/sitemap-index.xml`, URL puliti) e **`public/robots.txt`**. Build verde (60 pagine); comportamento consent-gating verificato nel browser (niente GA prima del consenso, GA attivo dopo "Accetta" e su visita di ritorno).
- File toccati (repo): `src/components/Analytics.astro` (nuovo), `src/layouts/Base.astro`, `src/components/CookieBanner.astro`, `astro.config.mjs`, `public/robots.txt`, `package.json` + `package-lock.json`. Commit `e5c438b` su `main`; build **deployata** sul branch `deploy` (`782877a`) e **verificata live** (GA su 60/60 pagine, sitemap/robots 200).
- **Analytics — proprietà corretta.** Leggendo GA (browser) si è scoperto che `G-XYWY12QBCB` **non è in un account GA dell'utente** (l'unica proprietà "Gresy" accessibile è *Dai Gresy in Langa* → `daigresy.com` / `G-2NV38G7TPD`, un altro sito). Creata una **nuova proprietà dell'utente** (nuovo account GA "Marchesidigresy.com" → stream `www.marchesidigresy.com` → **`G-YYBYJVM4J1`**) e **sostituito l'ID** in `Analytics.astro`: commit `main` 227a1bc, deploy `bc3ca9d`, live (nuovo ID su 60/60 pagine, vecchio sparito). ToS del nuovo account accettati dall'utente.
- Precedente (29/09): go-live DNS, SSL, modulo contatti SendGrid attivo (vedi `docs/FORM-EMAIL.md`).

## 6. Decisioni
| Decisione | Motivo | Alternative scartate |
|---|---|---|
| Key SendGrid via nginx `fastcgi_param` | Stack RunCloud "Custom" non ha UI env; `$_SERVER` evita open_basedir | env pool FPM (no UI, si rigenera); file fuori webroot (rischio basedir) |
| `www` = CNAME → apex; solo apex è A record | Se cambia l'IP del server, si aggiorna un record solo | doppio A record apex+www |
| Deploy chirurgico (solo file cambiati) sul branch `deploy` | Non toccare il resto del sito live | rsync `--delete` completo |
| GA4 su **nuovo account** proprio (`G-YYBYJVM4J1`) | L'utente non è admin sull'account "Marchesi di Gresy" (non può creare proprietà lì); `G-XYWY12QBCB` del Webflow è su una proprietà altrui | proprietà sotto l'account esistente (UI bloccata); tenere `G-XYWY12QBCB` (dati non accessibili) |

## 7. Prossimi passi (a mano, utente)
1. **Disdire Webflow**: il DNS è tutto su RunCloud e il sito è verificato.
2. **Redirect HTTP→HTTPS** su RunCloud (SSL/TLS → "Server Side HTTPS Redirection"): ora è "No Redirection".
3. **SendGrid → Sender Authentication**: confermare che il dominio risulti "Verified" (già in inbox; garanzia a lungo termine).
4. ✅ **Fatto (26/11): Push `main` su GitHub** — origin allineato (commit `7d1d285`). Convalida errori GSC richiesta (vedi §5).
5. ✅ **Fatto (18/11):** GA4 + sitemap + robots deployati in produzione e verificati live.
6. ✅ **Search Console (18/11):** creata proprietà propria **URL-prefix `https://www.marchesidigresy.com/`**, verificata (File HTML → `public/googleae919649c59bc061.html`); **sitemap `sitemap-index.xml` inviata** (stato iniziale "Impossibile recuperare" = normale appena dopo l'invio, si risolve quando Google la scarica). Nota: la vecchia GSC verificata via DNS è di qualcun altro (storico ricerca non accessibile).
7. ✅ **Analytics di proprietà (18/11):** creata proprietà GA4 propria `G-YYBYJVM4J1`, attiva sul sito. Lo **storico vecchio** (`G-XYWY12QBCB`) è su una proprietà altrui, **non accessibile/perso**; la nuova parte da zero. Se serve lo storico, farsi dare l'accesso a `G-XYWY12QBCB` dal cliente/vecchia agenzia.
8. **Cleanup Webflow**: alla disdetta, rimuovere da Aruba il TXT residuo `proxy-ssl.webflow.com` (apex+www).
9. ✅ **Fatto (30/11): Deploy P1 SEO/GEO** (branch `deploy`, commit `d664b79`) + verificato live (title/description/OG/JSON-LD/`llms.txt` → 200). ⚠ Resta da **pushare `main`** su GitHub (ok utente). Consigliato: validare il JSON-LD col Rich Results Test di Google.
10. ✅ **SEO/GEO P2 invisibile — FATTO e live (30/11):** `Product` + `BreadcrumbList` JSON-LD (schede vino + tenute), sitemap i18n. **Restano** (toccano il frontend, con ok): link catalogo→schede, testi/FAQ visibili. Opzione invisibile: dati vino dai PDF schede tecniche nello schema.

## 8. Trappole note
- Stack RunCloud "Native NGINX + Custom config" **non esegue i `.php`** di default: serve l'handler nginx (in `mdg.location.main-before.www-to-non-www.conf`, socket `/run/mdg.sock`).
- URL puliti: `location ~ ^/[^.]*$`, non `location /`. SSL: l'emissione Let's Encrypt si impunta col redirect forzato attivo (usare "No Redirection" fino a cert emesso).
- Immagini e mappe vigne: byte-identiche alla produzione, punti calibrati a 1180px. **Non rigenerare.**
- 2 video (Lavanda, 2° video la-serra) morti anche in produzione: non recuperabili, nessuna azione richiesta.
- `public/googleae919649c59bc061.html` è il file di verifica di Google Search Console: **non rimuoverlo** (si perderebbe la verifica della proprietà `https://www.marchesidigresy.com/`).
- **Redirect 301 legacy** (vecchi URL Webflow → pagine nuove) nella stessa standalone nginx `mdg.location.main-before.www-to-non-www.conf` (righe `location = /…` e `location ^~ /…`), con replica documentale in `deploy/nginx-runcloud.conf`. Precedenza nginx: `=` e `^~` battono la regex degli URL puliti, quindi non toccano le pagine esistenti. ⚠️ **La config live contiene la chiave SendGrid in chiaro** (handler `/contact.php`): è sensibile, non condividerla e non sovrascrivere quella riga.

## 9. File da leggere per primi
- `AGENTS.md` — regole, comandi, deploy.
- `docs/FORM-EMAIL.md` — setup completo modulo contatti (nginx, socket, key, SendGrid).
- `docs/GO-LIVE.md` — runbook DNS/SSL.
- `deploy/` — config nginx e note deploy.

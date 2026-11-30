# Changelog

Tutte le modifiche rilevanti a questo progetto sono documentate qui.
Formato: [Keep a Changelog](https://keepachangelog.com/it/1.1.0/); versioni [SemVer](https://semver.org/lang/it/).

## [Unreleased]

### Added
- **SEO/GEO — quick win P1** (audit completo in `docs/SEO-GEO-AUDIT.md`):
  - **Title + meta description** unici e keyword-oriented su tutte le pagine IT/EN: nuovi campi frontmatter `seoTitle`/`seoDescription` (letti dai layout) + default brand " — Marchesi di Grésy" in `Base.astro`. Migliora il CTR di pagine già a impressioni (es. `/wine-resort`, `/letenute`, `/i-vini`).
  - **Dati strutturati JSON-LD** (`@graph` `Winery` + `WebSite`) su **tutte** le pagine, generati in `Base.astro` dal nuovo blocco `org` in `content/site.md` (NAP, P.IVA, `foundingDate` 1797, `sameAs` social, indirizzo, mappa). Schede vino: `description` templata + bottiglia come immagine social.
  - **Open Graph + Twitter Card** in `Base.astro` (anteprime social con titolo/descrizione/immagine).
  - **`public/llms.txt`**: file di contesto per i motori generativi (ChatGPT/Perplexity/AI Overviews).
  - **`<h1>` (sr-only)** sulla home IT/EN + utility `.sr-only` in `global.css` (nessun cambiamento visibile).
- **SEO/GEO — P2 invisibile** (nessun cambiamento al frontend, solo `<head>`/sitemap):
  - **Product JSON-LD** su ogni scheda vino (`/vini/<slug>`): nome, immagine, brand, categoria, `manufacturer` → `#winery`.
  - **BreadcrumbList JSON-LD** su schede vino (Home › I Vini › vino) e pagine tenute (Home › Le Tenute › tenuta).
  - **Sitemap con alternate hreflang i18n** (`@astrojs/sitemap` i18n: IT `it-IT` default + EN `en-US` sotto `/en`).
  - Verificato: JSON-LD valido su 20/20 schede vino; body renderizzato **identico** al P1 (zero impatto visivo).
- **Google Analytics 4** caricato **solo dopo consenso** del banner (nuovo `src/components/Analytics.astro`; `CookieBanner.astro` emette l'evento `mdg:consent`; niente tracciamento prima del consenso né su "Rifiuta"). Proprietà **`G-YYBYJVM4J1`** — account/proprietà GA **di proprietà dell'utente** (la `G-XYWY12QBCB` del Webflow non era accessibile all'utente).
- **Sitemap XML + robots.txt** per Google Search Console: integrazione `@astrojs/sitemap` (`/sitemap-index.xml` + `/sitemap-0.xml`, URL senza slash finale) e `public/robots.txt` che indica la sitemap.
- **File di verifica Google Search Console** (`public/googleae919649c59bc061.html`): proprietà GSC URL-prefix `https://www.marchesidigresy.com/` verificata (metodo File HTML); sitemap inviata in GSC.
- **Modulo contatti attivo in produzione** via SendGrid: handler nginx per `/contact.php` (socket PHP-FPM `/run/mdg.sock`), API key passata via `fastcgi_param`, `endpoint` del form collegato.
- Record DNS SendGrid su Aruba: CNAME DKIM `em5967`/`s1._domainkey`/`s2._domainkey` + TXT `_dmarc`.
- Runbook go-live (`docs/GO-LIVE.md`) e documentazione modulo email (`docs/FORM-EMAIL.md`).
- Documenti di continuità: `AGENTS.md`, `CLAUDE.md`, `HANDOFF.md`, `CHANGELOG.md`.

### Changed
- **Redirect 301 legacy mappati alle pagine nuove corrispondenti** (non più genericamente in home): `/about`→`/letenute`, `/agriturismo`→`/wine-resort`, `/diary`→`/`, `/vini/chardonnay`+`-copy`+`-copy-2`→`/vini/chardonnay-langhe-doc`, `/news`+`/news/*`+`/press`+`/press-area/*`→`/i-vini`. Applicato nella standalone nginx RunCloud (`mdg.location.main-before.www-to-non-www.conf`) + replica in `deploy/nginx-runcloud.conf`. Verificato live (301 → target corretto, target 200).
- **GO-LIVE (29/09/2026):** dominio `marchesidigresy.com` spostato da Webflow a RunCloud (`45.141.22.157`); `www` = CNAME → apex; apex → 301 → www; SSL Let's Encrypt ri-emesso sul dominio reale.
- `contact.php`: destinatario `hello@marchesidigresy.com`, lettura key da `$_SERVER`/env/file.
- Pagina `/i-vini`: colori titoli categoria e a capo dei nomi vino allineati alla produzione.
- Menu: icona burger a 3 righe + header verde che compare su scroll verso l'alto.
- Mappe vigne: punti allineati alla produzione a 1180px; mappa Martinenga corretta (era la variante mobile).

### Fixed
- Sovrapposizioni del testo dei nomi vino in `/i-vini`.

### Removed
- Link dei vini alle pagine interne in `/i-vini`.

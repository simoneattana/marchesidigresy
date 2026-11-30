---
# Dati condivisi da TUTTE le pagine: menu overlay + footer.
lang: "it"
# Dati entità strutturati (JSON-LD Winery/Organization) — usati da Base.astro per lo schema.
org:
  name: "Tenute Cisa Asinari dei Marchesi di Grésy"
  legalName: "Tenute Cisa Asinari dei Marchesi di Grésy S.S.A."
  alternateName: "Marchesi di Grésy"
  description: "Storica azienda vitivinicola di Barbaresco, nelle Langhe, attiva dalla fine del XVIII secolo. Monopolio di vinificazione della tenuta Martinenga dal 1797."
  logo: "/assets/img/crest.png"
  email: "hello@marchesidigresy.com"
  tel: "+390173635221"
  fax: "+390173635187"
  vatID: "03462620042"
  foundingYear: "1797"
  street: "Strada della Stazione, 21"
  postalCode: "12050"
  city: "Barbaresco"
  province: "CN"
  country: "IT"
  priceRange: "€€–€€€"
  map: "https://goo.gl/maps/5jJb6J7fQHPa9Hd89"
  sameAs:
    - "https://www.facebook.com/marchesidigresy/"
    - "https://www.instagram.com/marchesidigresy/"
    - "https://twitter.com/marchesidigresy"
# menu overlay (popup)
menu:
  - { label: "Le Tenute", href: "/letenute" }
  - { label: "Vini", href: "/i-vini" }
  - { label: "Sostenibilità", href: "/sostenibilita" }
  - { label: "Prenota la tua degustazione", href: "https://marchesidigresy.winearound.com/it/5c06647bd283825c34a2d86c?lang=it" }
  - { label: "Wine Resort", href: "/wine-resort" }
  - { label: "Contatti", href: "/contatti" }
footer:
  nav_columns:
    - groups:
        - { title: "Home", href: "/" }
        - { title: "Wine Resort", href: "/wine-resort" }
        - { title: "Sostenibilità", href: "/sostenibilita" }
    - groups:
        - title: "Le Tenute"
          href: "/letenute"
          items:
            - { label: "Martinenga", href: "/letenute#martinenga" }
            - { label: "Monte Aribaldo", href: "/letenute#aribaldo" }
            - { label: "La Serra", href: "/letenute#serra" }
            - { label: "Monte Colombo", href: "/letenute#monte-colombo" }
    - groups:
        - title: "I Vini"
          href: "/i-vini"
          items:
            - { label: "Bianchi", href: "/i-vini#bianchi" }
            - { label: "Rossi Quotidiani", href: "/i-vini#quotidiani" }
            - { label: "Rossi Strutturati", href: "/i-vini#strutturati" }
            - { label: "Barbaresco", href: "/i-vini#barbaresco" }
            - { label: "Da Dessert", href: "/i-vini#dessert" }
            - { label: "Grappe", href: "/i-vini#grappe" }
            - { label: "Vini Importati", href: "/i-vini#importati" }
    - groups:
        - { title: "Contatti", href: "/contatti" }
        - { title: "Prenota la tua degustazione", href: "https://marchesidigresy.winearound.com/it/5c06647bd283825c34a2d86c?lang=it" }
  ragione: "Tenute Cisa Asinari dei Marchesi di Grésy S.S.A."
  indirizzo: "Azienda Agricola Martinenga Strada della Stazione, 21 12050 Barbaresco (Cn)"
  tel: "+39 0173 63 52 21"
  fax: "+39 0173 63 51 87"
  piva: "P.IVA 03462620042"
  campaign: "Campaign financed according to EC regulation N. 1308/13"
  crediti: "Photo by Alessandro di Grésy e Francesco Rocco"
  credits_href: "http://francescorocco.com/"
  illustrazioni: "Illustrations by Pier Luigi Bellincioni"
  social:
    - { label: "Facebook", href: "https://www.facebook.com/marchesidigresy/", icon: "/assets/img/facebook.svg" }
    - { label: "Twitter", href: "https://twitter.com/marchesidigresy", icon: "/assets/img/twitter.svg" }
    - { label: "Instagram", href: "https://www.instagram.com/marchesidigresy/", icon: "/assets/img/instagram.svg" }
  loghi:
    - "/assets/img/frame2.png"   # Ministero dell'Agricoltura
    - "/assets/img/frame3.png"   # PSR
    - "/assets/img/frame4.png"   # Regione Piemonte
    - "/assets/img/frame6.png"   # Unione Europea
    - "/assets/img/frame5.png"   # LEADER
    - "/assets/img/frame1.png"   # GAL Langhe Roero Leader
  feasr: "FEASR Fondo europeo agricolo per lo sviluppo rurale: l'Europa investe nelle zone rurali"
---

Dati condivisi del sito: **menu** (popup) e **footer**. Usati da tutte le pagine
tramite `src/lib/content.js`. Modifica qui e cambi menu/footer ovunque.

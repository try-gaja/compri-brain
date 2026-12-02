---
status: emergent
scope: company
description: "Compri voice evidence from 41 public sources"
last-reviewed: 2026-11-26
tags: [research, onboarding]
related: []
---

# Compri, voice from public sources

Fetched 2026-11-26, 41 sources. Starting point read from disk, not re-fetched: [[05-projects/complete-your-brain/01-research/2026-11-26-compri-company.md]] and [[05-projects/complete-your-brain/01-research/2026-11-26-compri-narrative.md]] (the ads' copy, the newsletter and podcast inventory, the founders' posts already quoted). compri.ai pages and the stylesheet were read by `curl -sL` of the raw HTML, LinkedIn and Substack by Exa search, the branding format by Firecrawl once. Checklist built from the headings of brand-guidelines.md (Logo, Colours, Typefaces, Do and do not, Voice principles, Checklist before publishing), taglines.md (main tagline, public phrase, website headlines), pillars.md (one section per pillar, Founder viewpoints), subtopics.md (three per pillar) and funnel.md (funnel stages, weekly schedule, giveaways). Post counts below cover 2026-08-26 to 2026-11-26 as far as the search reaches: Exa returns an unordered sample, so a count is a floor, not a census.

## 02-wiki/01-product-marketing/01-context/03-brand/brand-guidelines.md

### Logo
- Header and footer wordmark, dark background: `<img alt="Compri logo light" width="120" height="28" ... src="https://compri.cdn.prismic.io/compri/agSuUqYofJOwHOX2_logoSVGdarkbg.svg"/>` · observed · https://www.compri.ai/it
- Second copy of the dark-background logo served from the site: `/images/logo/compri-horizontal-dark.svg`, alt "Compri", 180x41 · observed · https://www.compri.ai/it
- Files downloaded (SVG, 1106x253 viewBox): `compri-horizontal-dark.svg` and the Prismic `agSuUqYofJOwHOX2_logoSVGdarkbg.svg` hold six paths filled `white` (the lowercase wordmark) and one filled `#51C210` (a single green mark); `https://www.compri.ai/images/logo/compri-horizontal-light.svg` holds six paths `#111928` and the same `#51C210` · observed · https://www.compri.ai/images/logo/compri-horizontal-light.svg
- Favicon: `https://www.compri.ai/images/favicon/favicon.svg` (SVG, one path `#51C210`), plus `favicon.ico`, `favicon-96x96.png`, `apple-touch-icon.png`, `web-app-manifest-192x192.png` and `-512x512.png` · observed · https://www.compri.ai/images/favicon/site.webmanifest
- Share image: PNG 1200x630, `https://images.prismic.io/compri/ahhn6LK9tuLqEO2X_metaogimage.png`, alt "Compri Website Preview with logo" · observed · https://www.compri.ai/en
- Firecrawl branding returns the logo `https://compri.cdn.prismic.io/compri/agSuUqYofJOwHOX2_logoSVGdarkbg.svg`, logoAlt "Logo of Compri with white text" · observed · https://www.compri.ai/en
- The brand writes its name two ways: "Compri" capitalised on the site, the press release and the podcast, and lowercase "compri" in the logo files, on LinkedIn posts by the founders ("welcome compri 💚", "Let's put compri to work ⚡") and in the ads ("Compri.ai", "Prova compri") · observed · https://www.compri.ai/en , https://www.linkedin.com/posts/edoardoarbizzi_dear-procurement-teams-bad-days-are-over-activity-7310590178291597312-7HpF

### Colours
Stylesheet read: `https://www.compri.ai/_next/static/chunks/0065xuccbsio..css` (37,190 characters), hex values counted by frequency, tokens in `:root` read as written · observed · https://www.compri.ai/_next/static/chunks/0065xuccbsio..css

| Hex | Count in CSS | Token as written | Where it is used |
|---|---|---|---|
| `#389e0d` | 8 | `--accent`, `--color-brand`, `--focus`; `theme_color` of the web manifest | the brand green: focus ring `0 0 0 2px #f9fbf9, 0 0 0 4px #389e0d`, `.text-brand`, `border-[#389E0D]` utilities; 18 inline uses in the home HTML |
| `#f9fbf9` | 7 | `--bg`, `--fg-inverse`, `--color-paper` | page background and text on dark sections; button text |
| `#0f130f` | 6 | `--fg`, `--action`, `--color-ink` | body text, primary button, text selection background |
| `#fff` | 3 | `--color-white` | white on dark |
| `#f4f2e9` | 2 | `--bg-warm`, `--color-cream` | warm cream section background |
| `#f3f6f3` | 2 | `--bg-elev`, `--color-paper-2` | raised surface |
| `#cfd2cf` | 2 | `--border`, `--color-hairline` | hairline borders |
| `#b5b8b5` | 2 | `--border-strong` | strong border |
| `#6f726f` | 2 | `--fg-faint`, `--color-ink-3` | faint text |
| `#353935` | 2 | `--fg-muted`, `--color-ink-2` | muted body text |
| `#0b0e0b` | 2 | `--bg-inverse`, `--color-bg-deep` | dark sections |
| `#2a7a09` | 1 | `--accent-text` | green for text on light backgrounds (9 inline uses in the home HTML) |
| `#237804` | 1 | `--color-brand-deep` | darker brand state |
| `#93c88c` | 1 | `--color-brand-soft` | soft brand green |
| `#ece8dd`, `#e8ece8`, `#c2c5c2`, `#9c9f9c`, `#8c908c` | 1 each | `--color-cream-2`, `--color-paper-3`, `--color-ink-5`, `--color-ink-4`, `--color-hairline-3` | neutral steps |
| `#c5372f`, `#cf630d` | 1 each | `--color-danger`, `--color-warn` | state colours |

- Inline styles in the home HTML, not in the stylesheet: `#A8C8AA` (7 uses, the header navigation links on the dark header), `#EDF4EE` with text `#0C1210` (10 and 5 uses, the header "Fissa una demo" button), `#111827` (8 uses) · observed · https://www.compri.ai/it
- Logo green `#51C210` (logo and favicon files) is not in the stylesheet or the home HTML; the site's green is `#389E0D` · observed · https://www.compri.ai/images/favicon/favicon.svg
- Web manifest: `background_color` "#FAFAF7", `theme_color` "#389E0D" · observed · https://www.compri.ai/images/favicon/site.webmanifest
- Body background is `#f9fbf9` with a dotted layer, `radial-gradient(#0f130f05 1px,#0000 1px)` at 3px · observed · stylesheet above
- Firecrawl branding, kept as returned (`colorScheme` light): primary `#A8C8AA`, secondary `#111827`, accent `#389E0D`, background `#F9FBF9`, textPrimary `#353935`, link `#A8C8AA`; buttonPrimary background `#EDF4EE` text `#0C1210`, border radius 0px; buttonSecondary `#F9FBF9`, text `#353935`, border `#CFD2CF`, radius 4px; spacing base unit 4, borderRadius 8px; framework "tailwind", personality tone "professional", energy "low" · observed · https://www.compri.ai/en

### Typefaces
- `--font-family-sans: "Switzer", -apple-system, BlinkMacSystemFont, "Helvetica Neue", sans-serif`, loaded from `https://api.fontshare.com/v2/css?f[]=switzer@200,300,400,500,600,700&display=swap` (weights 200 to 700) · observed · https://www.compri.ai/it
- `--font-serif: "Instrument Serif", "Instrument Serif Fallback"`, `@font-face` weight 400, normal and italic, self-hosted woff2 · observed · stylesheet above
- `--font-mono: "JetBrains Mono", "JetBrains Mono Fallback"`, weights 400 and 500, self-hosted woff2 · observed · stylesheet above
- Firecrawl roles: Switzer body, Instrument Serif heading, JetBrains Mono monospace; sizes h1 72px, h2 60px, body 19px · observed · https://www.compri.ai/en
- Stylesheet font weights by count: 400 (18), 500 (11), 600 (2) · observed · stylesheet above

### Design system
- Tailwind CSS (utilities such as `.text-brand`, `.font-serif`; colour values emitted twice, hex and `lab()`), with a custom token set (`--color-brand`, `--color-ink`, `--color-paper`, `--color-cream`, `--color-hairline`, `--bg`, `--fg`, `--action`, `--accent`). No shadcn or other public UI kit token block was found in the stylesheet · observed · https://www.compri.ai/_next/static/chunks/0065xuccbsio..css

### Press kit and brand page
- None found. `/press`, `/it/press`, `/brand` and `/it/stampa` return 404; the sitemap lists no brand or press route; the footer links are About us, Careers, Referral program, Contacts, Net Zero Lombardy, News, Blog, Podcast, Learning, Glossary, Privacy & Compliance · observed · https://www.compri.ai/sitemap.xml , https://www.compri.ai/it
- The About page carries a strip "Compri è stata pubblicata su" / "Compri has been featured on press" (logos of publications), which is coverage, not a kit · observed · https://www.compri.ai/it/about
- Downloads made: 5 files (4 logo and favicon SVGs, the web manifest), in the scratchpad, none run.

### Voice principles
Surfaces quoted: home (IT, EN), About, FAQ, demo page, ads, newsletter #1 and #48, founders' posts.

1. Person. The site speaks to "you" and "your team" and names the product's agents "colleagues". Home: "Agenti AI per la gestione dei fornitori e del procurement end-to-end, attivi 24/7. Nuovi colleghi per il tuo team." and "AI Agents that source, negotiate and manage suppliers in the background, 24/7. Your new team colleagues." The About page switches to "we": "Siamo stati ispirati dalla concretezza e dalla tenacia delle aziende manifatturiere." / "We were inspired by the grit and genuineness of manufacturing companies." · said · https://www.compri.ai/it , https://www.compri.ai/en , https://www.compri.ai/en/about
2. Register: plain, concrete, built on a refusal followed by a claim. "La soluzione non è un'altra piattaforma. È una AI workforce." / "The answer isn't another platform. It's a workforce." LinkedIn: "No portals. No configuration, no learning curve. No manual heavy lifting." and "Procurement teams don't need more software. They actually need digital colleagues that do the low-value work." Gava: "Everyone says they want AI in procurement. Almost no one wants another tool." · said · https://www.compri.ai/en , https://linkedin.com/company/compri-ai , https://www.linkedin.com/posts/edoardogava_everyone-says-they-want-ai-in-procurement-activity-7482724352317263872-TtqL
3. Sentence length. The site and the ads run on short sentences and fragments: "Evoluzione, non rivoluzione." "Più margine. Meno sprechi. Subito." "Il profitto non si inventa. Si recupera dai dati." The newsletter body is long and sourced (one paragraph of #48 on Suez holds the Drewry tracker, three index values and a conclusion), then closes on a one-line "In sintesi" · said · https://www.compri.ai/it/blog/48-navi-di-nuovo-a-suez-inflazione-al-5-4-e-l-eudr-a-fine-anno (ad copy from the narrative file)
4. Humour and warmth, stronger on LinkedIn and in the newsletter's early issues than on the site. Newsletter #1 (2024-09-26): "Se pensavi che il procurement fosse noioso... beh, preparati a cambiare idea! ... (senza Excel giganti e senza sbadigli)" and "Allacciati le cinture (o legati al tuo ERP), si parte!" Event post: "Procurement e spritz 🍹". Arbizzi: "Dear Procurement Teams, BAD DAYS ARE OVER - welcome compri 💚", "Santa arrived early this year 🎅". Emoji are routine in section labels of the newsletter (🌎 Sguardo globale, 💻 Procurement & Tech, 📊 ProcureStat, ⚖️ Focus Compliance, 🤔 In sintesi) · said · https://www.compri.ai/it/blog/compri-bene-reveal , https://www.compri.ai/it/blog/48-navi-di-nuovo-a-suez-inflazione-al-5-4-e-l-eudr-a-fine-anno , https://it.linkedin.com/posts/compri-ai_aperitivo-compri-bene-activity-7524055457041264641-Gazk
5. The newsletter's voice changed between 2024 and 2026. #1: jokes and "pizzico di leggerezza". #48 (2026-11-09): "Oggi vediamo insieme..." then dated, sourced items ("Secondo il Red Sea Diversion Tracker di Drewry"), a section "Possibili spunti per il Procurement" with advice ("confronta tariffe fisse e clausole agganciate a un indice pubblico"), the author's reading marked "Nella nostra lettura", and a sign-off "Il team Compri Bene" with "Scrivici 📨 a compribene@compri.ai" · said · https://www.compri.ai/it/blog/compri-bene-reveal , https://www.compri.ai/it/blog/48-navi-di-nuovo-a-suez-inflazione-al-5-4-e-l-eudr-a-fine-anno
6. Italian and English. Every compri.ai page exists in both; the IT home is the home market. Founders post English for launches, funding, awards and product claims ("We did it again!", "Today we launched our new website") and Italian for events and origin stories ("Perchè, fra tutte le idee, proprio fare una startup nel Procurement?"). The company page and the ads write Italian. Italian carries loan words untranslated: "AI workforce", "layer", "buyer", "pilot", "audit-ready", "RFQ", "PO" · observed · https://www.compri.ai/it , https://it.linkedin.com/posts/edoardoarbizzi_procurementunderdogs-activity-7250067578985889792-6w_c
7. Words it uses: "workforce", "agenti"/"Agents", "colleghi digitali"/"digital colleagues", "24/7", "end-to-end", "audit-ready", "low-value"/"a basso valore aggiunto", "superpoteri"/"superpowers" ("per dare i superpoteri, quelli veri, agli uffici acquisti"), "no fluff" ("values: no fluff, the power of compounding, and total industrial transformation"), agent first names (Edo, Paola, Marco, Sandra, Lucia). Words it sets itself against: "platform"/"piattaforma" ("another platform"), "tool", "software", "portals" ("We're killing supplier portals", "the anti-supplier portal"), "Excel", "ERP rigidi", "email" as the buyer's daily burden · said · https://www.compri.ai/en , https://www.linkedin.com/posts/edoardogava_were-killing-supplier-portals-for-years-activity-7391809163225350144-PHRl , https://www.linkedin.com/posts/edoardoarbizzi_when-we-started-everyone-told-us-that-supply-activity-7475497957484625920-sI78

### Do and do not, Checklist before publishing
- No brand guide, do/don't list or publishing checklist published by the company (no brand site, press kit or manifesto, see above) · observed · https://www.compri.ai/sitemap.xml

## 02-wiki/01-product-marketing/01-context/01-messaging/taglines.md

### Main tagline
- IT home hero: "La AI Workforce per la Supply Chain" with the line "Agenti AI per la gestione dei fornitori e del procurement end-to-end, attivi 24/7. Nuovi colleghi per il tuo team ." · said · https://www.compri.ai/it
- EN home hero: "The AI workforce for Supply Chains" with "AI Agents that source, negotiate and manage suppliers in the background, 24/7. Your new team colleagues." · said · https://www.compri.ai/en
- Page titles: "Compri | La AI Workforce per la Supply Chain" and "Compri | The AI Workforce for Supply Chains" · said · https://www.compri.ai/it , https://www.compri.ai/en
- Meta description IT: "Agenti AI che automatizzano sourcing, gestione fornitori e procurement per le aziende manifatturiere. I tuoi nuovi colleghi digitali." EN: "AI Agents that automate sourcing, supplier management and procurement operations for manufacturing companies. Your new team colleagues." · said · https://www.compri.ai/it , https://www.compri.ai/en
- Web manifest: "The AI workforce for Manufacturing Supply Chain" · said · https://www.compri.ai/images/favicon/site.webmanifest
- Footer line: "La AI Workforce per la Supply Chain" (IT), "The AI Workforce for Supply Chain" (EN About footer) · said · https://www.compri.ai/it/about , https://www.compri.ai/en/about

### Public phrase
- LinkedIn company page, About: "Procurement teams don't need more software. They actually need digital colleagues that do the low-value work. The boring, repetitive tasks that currently chain your human colleagues." then "Compri is an AI workforce for manufacturing companies: specialized agents that handle sourcing, supplier management, order tracking, compliance, and more. 24/7, alongside your team." and "No portals. No configuration, no learning curve. No manual heavy lifting." · said · https://linkedin.com/company/compri-ai (read through Exa, 2026-11-26)
- LinkedIn banner image: not read. The aggregated headline of the company page reads "Compri is an AI workforce for supply chains that provides AI agents that source, negotiate, and manage suppliers in the background 24/7" · reported · https://linkedin.com/company/compri-ai
- Founder headlines: Arbizzi "Co-Founder @ compri | AI Workforce for Supply Chains | Bain&Co, Ferrari, London Business School"; Gava "Co-founder at compri | Industrial engineer | MBA | Ex VC and consultant" · said · https://linkedin.com/in/edoardoarbizzi , https://linkedin.com/in/edoardogava
- Earlier wording, 2025-11-25 LinkedIn: "il primo 'AI Procurement Team 24/7': un team digitale che affianca i buyer e trasforma i dati in decisioni strategiche" · said · https://it.linkedin.com/posts/compri-ai_%F0%9D%97%94%F0%9D%97%AF%F0%9D%97%AF%F0%9D%97%B6%F0%9D%97%AE%F0%9D%97%BA%F0%9D%97%BC-%F0%9D%97%BD%F0%9D%97%AE%F0%9D%97%BF%F0%9D%98%81%F0%9D%97%BC-activity-7399016582645100546-7jbh
- Newsletter and podcast: newsletter #1 "compri bene reveal 🍿"; podcast line "Compri Bene is the podcast that gives superpowers to Procurement teams, featuring the latest in sourcing, from regulatory changes to industry best practices." and the page strap "Conversations on supply chains, sourcing, and the state of manufacturing procurement." Blog strap: "Compri Bene, our procurement newsletter: news, playbooks, and lessons from the field of AI-driven procurement." · said · https://www.compri.ai/en/podcast , https://www.compri.ai/en/blog
- Compri Bene feedback invitation: "💬 La tua opinione conta! ... Siamo qui per ascoltarti e rendere Compri Bene sempre più utile e interessante." · said · https://www.compri.ai/it/blog/48-navi-di-nuovo-a-suez-inflazione-al-5-4-e-l-eudr-a-fine-anno

### Website headlines
Home, each section header with the line under it, IT then EN, as published:

| Section | IT | EN |
|---|---|---|
| Hero | "La AI Workforce per la Supply Chain" | "The AI workforce for Supply Chains" |
| Problem | "Sempre più complessità, sempre meno risorse." Line: "Chi lavora nel Procurement si lamenta di perdere gran parte del suo tempo:" 1+ mese / anno ad analizzare dati manualmente; 50% del tempo a rincorrere i fornitori; 1 giorno / settimana solo a gestire la compliance | "More complexity. Same headcount." Line: "Everyday we hear the same things from Supply Chain and Procurement professionals" 1+ month / year spent on manual data analysis; 50% of time chasing suppliers; 1 day / week of compliance overhead |
| Answer | "La soluzione non è un'altra piattaforma. È una AI workforce." "Un extra team di Agenti AI che affiancano il tuo team di Procurement, per gestire il lavoro a basso valore aggiunto." (label "Il futuro è qui") | "The answer isn't another platform. It's a workforce." "Agents that work alongside Procurement teams to handle sourcing, suppliers management and operational workflows." (label "A new way to operate") |
| Teams | "Cinque team di agenti. Un layer di intelligence alla base." (label "Moltiplica il tuo team") | "Five teams of agents. One core layer." (label "Multiply your team") |
| Results | "I risultati generati da Compri": "fino al 10% di risparmio annuo sullo speso totale, sui nostri clienti", "80% task automatizzate", "100% Audit-ready" | "Compri generates results": "up to 10% Annual savings", "80% Tasks fully automated", "100% Audit-ready" |
| Close of results | "La forza lavoro sempre attiva. Su scala. Al fianco dei produttori che tengono in movimento il mondo." | not captured in the EN extract |
| Industries | "Compri è pensata per i leader dell'industria manifatturiera" (label "I settori dei nostri clienti") | "Built for leading manufacturers" |
| Integrations | "Agenti che si integrano con il tuo ecosistema" (label "Costruito per il tuo business") | "Agents that sit in your ecosystem" |
| Security | "Sicurezza enterprise. Senza compromessi." (label "Solidità e protezione dei dati") | "Enterprise-grade security" (label "Safety at core") |
| Final call | "Lancia i tuoi primi agenti in pochi giorni." "Aumenta la capacità operativa, senza aumentare l'organico. Pilot funzionante in pochi giorni." | "Hire your first Agent this quarter." |
| FAQ | "Le domande che ci fanno" | "Things buyers ask first" |

· said · https://www.compri.ai/it , https://www.compri.ai/en

Other pages, headline and line:
- About, IT: "Stiamo costruendo l'AI workforce per le Supply Chain" / "Agenti AI che automatizzano il lavoro ripetitivo, così il tuo team si concentra su ciò che conta davvero." EN: "We build the AI workforce for Supply Chains" / "AI Agents that automate the repetitive work, so your team focuses on what matters." Story heading: "La storia di Compri nasce nel cuore del mondo manifatturiero reale" / "At Compri, our story begins in the heart of the real manufacturing world" · said · https://www.compri.ai/it/about , https://www.compri.ai/en/about
- Demo, EN: "Book a demo" / "See how Compri's AI Agents can automate procurement and supplier management for your team." IT: "Prenota una Demo" / "Scopri come gli Agenti AI di Compri possono automatizzare il procurement e la gestione dei fornitori per il tuo team." Under the form: "We get back to you within 1 business day" / "Ti richiamiamo entro un giorno lavorativo" · said · https://www.compri.ai/en/demo , https://www.compri.ai/it/demo
- Resources, EN: "Everything we publish" / "Blog, podcast, learning guides, glossary terms, events, and company news, all in one place." IT: "Tutto quello che pubblichiamo" · said · https://www.compri.ai/en/resources , https://www.compri.ai/it/resources
- Learning: "Procurement education" / "Guides and explainers for teams building up their procurement practice." · said · https://www.compri.ai/en/learning
- Blog: "Insights for Procurement teams" · said · https://www.compri.ai/en/blog
- Event: "Aperitivo Compri Bene", "Una serata intima e ristretta a Milano per i leader Procurement delle aziende italiane. Registrati subito" · said · https://www.compri.ai/it/events/aperitivo-procurement-milano-2026
- Release post 2026-10-28: "AI Workforce, Routines & AI Dashboard: your team just got bigger" / "Meet the AI agents working alongside your team, schedule the work you repeat every week with Routines, and build shared dashboards with just a prompt." · said · https://www.compri.ai/en/blog/product-update-ai-workforce-routines-ai-dashboard

Ad headlines and hooks, copied from the ad-library reads already on disk, not re-fetched (Meta, run 2025-11-12 to 2025-12-17 and 2026-09; LinkedIn, ID 1620992243 active 2026-11-17 to 2026-11-23): "Dì addio a email e Excel", "Semplifica il tuo lavoro.", "L'AI che si adatta al tuo ERP", "L'AI che trasforma i costi in vantaggi concreti", "Scopri i profitti nascosti nel tuo procurement", "Richiedi info sulla suite di agenti AI che migliora il tuo Procurement", "Ufficio Acquisti + AI: guarda gli agenti al lavoro in una demo", "Chiedi all'AI cosa manca per chiudere i tuoi ordini", "Prezzi cambiati in conferma d'ordine? Te lo segnala l'AI", "Email, Excel, ERP: un'unica vista per il tuo Ufficio Acquisti". Hook lines: "Il procurement non è un gioco di memoria." "Evoluzione, non rivoluzione." "Nel manifatturiero, un errore d'acquisto non sta mai da solo. Si moltiplica." · said · https://www.compri.ai (Meta and LinkedIn ad libraries, see the narrative file)

Newsletter and LinkedIn lead lines, latest: newsletter #48 (2026-11-09) "Navi di nuovo a Suez, inflazione al 5,4% e l'EUDR a fine anno" (EN "Shorter routes, pricier energy and 2027 just around the corner"); LinkedIn company post 2026-11-12 "They say you can't do it from Italy. Keep believing in it - by the time it's obvious, it'll be too late 💚 🇮🇹 Meet agentic routines for our manufacturing friends in supply chain !!" · said · https://www.compri.ai/en/blog , https://www.linkedin.com/posts/compri-ai_activity-7526688108784975873-S8Ta (as listed on Arbizzi's profile, 2026-11-12)

## 02-wiki/02-demand-generation/01-context/04-content/pillars.md

Posts counted from 2026-08-26 to 2026-11-26 in the sample the search returned. P1 = the problem the buyer lives with, P2 = the product, the customers and the proof, P3 = the people building the company. An item is "own" when the person or the page wrote it, "repost" when it is a reshare or repost with no or short added text. Classification is from the text of the post as returned, and from the title where only the title was returned.

| Voice | Items in sample | Own | Repost | P1 | P2 | P3 |
|---|---|---|---|---|---|---|
| Edoardo Arbizzi (LinkedIn) | 8 dated items: 09-09, 10-09, 10-22, 10-28, 11-04, 11-05, 11-12, 11-21 | 4 (09-09, 10-09, 11-12, 11-21) | 3 (10-22, 10-28, 11-04) plus 1 comment (11-05) | 1 (09-09, title only) | 6 | 0 |
| Edoardo Arbizzi (Substack "Consultant to Founder") | 1 in window: #18 on 2026-10-11 | 1 | 0 | 0 | 0 | 1 |
| Edoardo Gava (LinkedIn) | 6 dated items: 10-05, 10-09, 10-19, 10-22 (liked only), 10-29, 11-04 | 2 (10-05, 10-29) | 3 (10-09, 10-19, 11-04) | 1 (10-05) | 3 (10-09, 10-29, 11-04) | 1 (10-19 hiring reshare) |
| Compri company page (LinkedIn) | 12: 09-08, 09-10, 09-18, 10-12, 10-19, 10-22, 10-28, 10-29, 11-04, 11-05, 11-11, 11-12 | 11 | 1 (10-19) | 0 | 11 | 1 |

· observed · https://linkedin.com/in/edoardoarbizzi , https://linkedin.com/in/edoardogava , https://linkedin.com/company/compri-ai , https://consultanttofounder.substack.com/p/dont-half-a-it . P2 includes the event posts (the Aperitivo on 10-28, 11-05 and 11-11, the Bologna Business School webinar on 09-08), because they promote the company's data and agents; a second reading would give events their own count. No P1 post by the company page in the sample; P1 appears in the founders' posts and in the company page before the window (2026-07-14 "Procurement. Ti ci rivedi? 👇", 2026-08-19 "Sono le tre aree in cui l'ufficio acquisti perde tempo").

Cadence in the sample: Arbizzi 4 own LinkedIn posts in 90 days (about one every three weeks), against 4 reposts and a comment; Gava 2 own posts in 90 days (2026-10-05, 2026-10-29), 3 reposts; the company page about 12 in 90 days (about one a week), clustered 2026-10-28 to 2026-11-12 around the Aperitivo and the release. Arbizzi's personal Substack: #6 on 2025-06-29, #14 on 2026-04-12, #18 on 2026-10-11, so about one a month. The newsletter runs fortnightly, with a longer gap to three or four weeks since 2026-08: #36 2026-03-18, #37 04-01, #38 04-15, #39 04-30, #40 06-18, #41 07-02, #42 07-16, #43 07-30, #44 08-25, #45 09-16, #46 10-07, #48 11-09. The search misses posts: a count here is a floor · observed · https://www.compri.ai/en/blog , https://consultanttofounder.substack.com/p/dont-half-a-it

### Subjects that recur, with dates
- The Aperitivo Compri Bene event, 2026-11-19, Milan: company 2026-10-28 "È tutto pronto per il primo Aperitivo Compri Bene", 2026-11-05 "Il primo Aperitivo Compri Bene si avvicina", 2026-11-11 "Last chance: il primo Aperitivo Compri Bene è quasi sold out ... Ultimi 2 posti"; Arbizzi reshared 2026-10-28 with "Tanti ci chiedono ma 'le altre aziende come fanno questa cosa usando l'AI?' ... drinks on us! 💚" · said · https://it.linkedin.com/posts/compri-ai_%C3%A8-tutto-pronto-per-il-primo-aperitivo-compri-activity-7521201875816214528-oewh
- Customer proof and case studies: 2026-09-10 IPI | OLP case study ("Ti ricordi l'annuncio della settimana scorsa?"), 2026-09-18 Movinter "-90% di tempo sulle conferme d'ordine", 2026-10-09 ADACI award with ATLA ("Best Procurement Digital Transformation project award, second year in a row"), 2026-10-12 ADACI CPO Lounge talk with ATLA, 2026-11-04 Pagani Automobili welcome ("Welcome on board", 200 reactions), 2026-11-21 Arbizzi ">2 MILLION € saved through our insights agent" · said · https://it.linkedin.com/posts/compri-ai_procurement-case-study-ipi-compri-activity-7503792073171562496-9xCp , https://it.linkedin.com/posts/compri-ai_compri-agentiai-procurement-activity-7506642139121061888-dnp3 , https://www.linkedin.com/posts/edoardoarbizzi_a-client-didnt-believe-in-compri-insights-activity-7529973615476404227-LJVe
- Product releases: 2026-10-22 company post announcing a product newsletter ("Ogni giorno rilasciamo nuove feature, e da oggi cominciamo a raccontarvele anche su LinkedIn ... iscriverti alla newsletter di prodotto"), 2026-10-28 blog "AI Workforce, Routines & AI Dashboard", 2026-10-29 company "Nuovi colleghi per il tuo team ⚡ AI Workforce è qui" and Gava "Il più grande rilascio di compri di sempre (per ora 👀)", 2026-11-12 "Meet agentic routines" · said · https://it.linkedin.com/posts/edoardogava_nuovi-colleghi-ai-per-il-tuo-team-activity-7521503607754735616-zK8u
- AI adoption in procurement, pilots and roles: 2026-09-08 webinar "Agenti AI a supporto del Procurement" with Bologna Business School on 2026-09-24 ("Le funzioni Procurement usano meno del 20% dei dati che hanno già a disposizione"), 2026-09-09 Arbizzi "Learnings from conversations with prospects - 'Your AI is too much for us'", newsletter #45 (2026-09-16) "gli agenti AI bloccati nei pilot", #48 (2026-11-09) "Il 63% dei responsabili acquisti punta sull'AI, solo il 25% ha riorganizzato ruoli e mansioni" · said · https://it.linkedin.com/posts/compri-ai_le-funzioni-procurement-usano-meno-del-20-activity-7503037003467227136-55R_ , https://www.compri.ai/it/blog/48-navi-di-nuovo-a-suez-inflazione-al-5-4-e-l-eudr-a-fine-anno
- Market and regulation (newsletter, every issue): Suez and Red Sea freight, tariffs, CBAM, EUDR (2026-12-30 application date in #48), energy and inflation, rare earths, chips · said · https://www.compri.ai/en/blog
- The founder's own company-building: Substack #18 2026-10-11 "Don't half-a** it!" on hiring A-players, holding price ("This month a prospect told us: 'You're too expensive...'") and building ahead of clients; #14 2026-04-12 "What to look for in a Partner"; Gava 2026-10-19 repost of the GTM Engineer opening; 2026-08-04 Gava "Looking for a Founder's Associate intern" (just outside the window) · said · https://consultanttofounder.substack.com/p/dont-half-a-it , https://www.linkedin.com/posts/edoardogava_looking-for-a-founders-associate-intern-activity-7490345889950126080-HtGK
- Industry capacity and the supply chain behind it, 2026-10-05, Gava: "Everyone is talking about building industrial capacity. Almost nobody is talking about the supply chain that has to feed it." · said · https://www.linkedin.com/posts/edoardogava_everyone-is-talking-about-building-industrial-activity-7512855631826079744-OVUj

### Founder viewpoints (observable half: who publishes, and as what)
- Arbizzi speaks as the company on LinkedIn (his posts quote company numbers, "Compri handles >€10b" in his profile, launches and customer wins) and as himself on Substack ("Consultant to Founder"), where he writes in the first person on partners, de-risking and hiring. He hosts the podcast and bylines the newsletter, the Learning guides and every episode page. Subject that is his alone: the founder-journey and company-building essays, the podcast conversations with procurement heads, and the data shared at the Aperitivo · observed · https://consultanttofounder.substack.com/p/what-to-look-for-in-a-partner , https://www.compri.ai/en/podcast
- Gava speaks as co-founder and former investor: product claims with the three numbers, the supplier-portal argument ("We're killing supplier portals"), market-map and ranking posts ("Mandatory market map post. Done:)"), hiring, and the investor round ("Procurement. Supply chains. Still reading? Good, because we just raised additional €3.2M to fix them."). He credits the team by first name in a closing line · observed · https://www.linkedin.com/posts/edoardogava_procurement-supply-chains-still-reading-activity-7475511798910050305-EXkP
- Luca Fornaroli (CTO per his LinkedIn headline and the IT About page, Chief Product Officer on the company page): one site-launch post found, 2026-06-09, "Great products don't just solve problems: they change how people work." No post found in the window · observed · https://www.linkedin.com/posts/lucafornaroli_great-products-dont-just-solve-problems-activity-7470052076799098880-kRIQ
- Other named people who speak: Andrea Donati, AI Research Engineer, speaks at the Aperitivo on agentic AI; Alessandro Bettuzzi, People & Culture Lead, and Alessandro Tonietto, Founding Product Designer, appear in the company's key executives list · reported · https://linkedin.com/company/compri-ai
- The company page writes its own posts (11 of 12 in the sample) and reshares rarely; the founders repost its posts on the same day or within days (Gava 2026-10-29, 2026-11-04; Arbizzi 2026-10-28, 2026-11-04) · observed · https://linkedin.com/in/edoardogava
- Pattern: the posts put the link in the first comment, not in the text ("link nei commenti", "Book a demo from the link in the comments") · observed · https://it.linkedin.com/posts/compri-ai_compri-agentiai-procurement-activity-7506642139121061888-dnp3

## 02-wiki/02-demand-generation/01-context/04-content/subtopics.md

Recurring angles inside the subjects above, as the company words them (dated above):
- Problem, time lost: "1+ month / year", "50% of time", "1 day / week" on the site; "The average buyer loses at least 1 month each year analysing data by hand, half their time chasing suppliers by email, and a full day a week on compliance." (Arbizzi 2026-07-14, outside the window) · said · https://www.linkedin.com/posts/edoardoarbizzi_procurement-has-a-huge-time-problem-procurement-activity-7482731869558546434-ivIx
- Problem, the tool trap: "Another tool won't fix that. It just adds a screen, complex to learn, with old-school by design." (Arbizzi 2026-07-14); Gava 2026-07-14 "A tool is something you operate: you still do the work, just with a nicer screen." · said · same URLs as above
- Problem, procurement overlooked: "Per anni il Procurement è stato di classe B" (2024-10-10), "Il procurement è rotto end-to-end" (2025-05-06), "You manage millions with Excel - until today." (2025-11-05) · said · https://it.linkedin.com/posts/edoardoarbizzi_il-procurement-%C3%A8-rotto-end-to-end-spulciando-activity-7325421612961296384-ZSof
- Product, agents that act on the systems the buyer has: "Compri reads the doc, extracts every change, notifies the buyer for review and updates the ERP. When we say that our Agents are working for you - that's what we mean." (Arbizzi 2026-05-05); ads "Evoluzione, non rivoluzione" · said · https://www.linkedin.com/posts/edoardoarbizzi_a-supplier-sends-an-email-with-a-scanned-activity-7457391330395222016-Smiy
- Product, control and approval: FAQ "Ogni agente opera entro le soglie di approvazione che definisci tu ... Ogni decisione è registrata e riproducibile." / "Compri sostituisce i buyer? No." · said · https://www.compri.ai/it
- Customers, a named result per customer: Movinter "-90% di tempo sulle conferme d'ordine", ATLA award, Pagani, the >€2 million insights result · said · see Pillars above
- People, building and hiring: "facts speak 1,000x louder than words" (Gava 2024-11-19), "Looking for ... someone who can be a founder in 3-4 years from now" (2026-08-04), About: "Un team eterogeneo al lavoro sul futuro del Procurement", "40+ nel team", "Andiamo veloci, e siamo solo all'inizio." · said · https://www.compri.ai/it/about
- People, the founders' origin: "Fondata nel 2024", "Dopo qualche anno tra finanza, consulenza e grandi aziende, ci siamo messi a ragionare su possibili idee di startup, e continuavamo a tornare sempre sullo stesso tema: il Procurement." · said · https://www.compri.ai/it/about

## 02-wiki/02-demand-generation/01-context/04-content/funnel.md

### Funnel stages, what is asked at the end of each thing
- Home, About, demo pages: "Fissa una demo →" (IT), "Book a demo →" (EN), repeated in header, hero and final call; secondary "Contattaci" / "Contacts"; hero second link "Guardala in azione" / "See it in action" (the video page) · said · https://www.compri.ai/it , https://www.compri.ai/en
- Demo page: form, "I tuoi dati servono solo per contattarti riguardo alla demo.", "Ti richiamiamo entro un giorno lavorativo"; the closing promise on the home: "Pilot funzionante in pochi giorni." · said · https://www.compri.ai/it/demo
- Ads (Meta, LinkedIn): the buttons are "Learn More", "Contact Us", "Visit Instagram Profile"; the asks in the text are "Richiedi una demo", "Richiedi info", "Prova compri" · observed · Meta and LinkedIn ad libraries (narrative file)
- Founder and company posts: "Book a demo from the link in the comments to see it in action" (Gava 2026-07-14); "commenta qui sotto o prenota una demo dal link nei commenti" (company 2026-07-14); "Il case study completo è sul nostro sito. Link nei commenti 👇" (company 2026-09-18); "Vuoi esserci? ⚡ link nei commenti" (company 2026-11-05) · said · https://it.linkedin.com/posts/compri-ai_procurement-ti-ci-rivedi-%F0%9D%97%A6%F0%9D%97%BC%F0%9D%98%83%F0%9D%97%BF%F0%9D%97%AE%F0%9D%97%B0%F0%9D%97%B0%F0%9D%97%AE%F0%9D%97%BF%F0%9D%97%B6%F0%9D%97%B0%F0%9D%97%BC-activity-7482731901309521920-Xb5r
- Newsletter issues: "Scrivici 📨 a compribene@compri.ai e facci sapere cosa ne pensi!"; the issue's own call is to read and reply, with no product ask in #48 · said · https://www.compri.ai/it/blog/48-navi-di-nuovo-a-suez-inflazione-al-5-4-e-l-eudr-a-fine-anno
- Instagram promo (Meta ad 2026-09-24): "La storia completa è nell'ultimo numero della newsletter Compri Bene, il link in bio." · said · Meta Ad Library ID 1114801044410246 (narrative file)
- The same action is asked under several verbs: "Fissa una demo" (site), "Prenota una Demo" (demo page title), "Richiedi una demo" and "Richiedi info" (ads), "Prova compri" (LinkedIn ad), "Book a demo" (EN) · observed · https://www.compri.ai/it/demo , narrative file

### Weekly schedule
- Newsletter issues: #36, #37 and #38 on Wednesdays (2026-03-18, 2026-04-01, 2026-04-15), #48 on a Monday (2026-11-09), so no fixed weekday on the later issues. Podcast episodes: the three Live episodes on Fridays (2026-04-10, 04-17, 04-24), #21 on a Thursday (2026-05-14), #22 on a Tuesday (2026-07-28). No weekly posting schedule is published · observed · https://www.compri.ai/it/resources

### Giveaways, what the company gives away
- Compri Bene newsletter, free, Substack @compribene, 48 issues from 2024-09-26 to 2026-11-09; sections "Sguardo globale", "Procurement & Tech", "ProcureStat", "Focus Compliance", "In sintesi", with sources listed per issue · said · https://www.compri.ai/en/blog
- Compri Bene video podcast, free on YouTube @compri-bene, #1 2024-10-30 (Davide Seletti, Dallara Compositi) to #22 2026-07-28 on the EN site, three Live episodes recorded at the IKN Italy Procurement Forum in Milan (2026-04-10, 04-17, 04-24); the IT resources list also shows "#23 - Rosanna Serpe, Purchasing & Supply Chain Director Henry Schein Italia" on 2026-11-25 · said · https://www.compri.ai/en/podcast , https://www.compri.ai/it/resources
- Learning guides, five, plain on the site: "Cos'è il CBAM?" (2024-11-13), "Cos'è l'EUDR?" (2024-11-26), "Cos'è la CSRD?" (2024-12-18), EUFLR (2025-03-20), "Il procurement oltre lo status quo 🚀" (2025-07-15), and a glossary of four terms · said · https://www.compri.ai/en/learning , https://www.compri.ai/en/glossary
- A downloadable report and a guide are named on LinkedIn: 2026-04-28 "Procurement Trend Report 2026" with "Le 3 forze ... Il principio 'integrare, non sostituire' ... La Procurement Maturity Scorecard, uno strumento pronto all'uso per valutare la tua organizzazione ... 👇 Accedi subito al report"; 2026-08-19 "Nella guida cosa succede a ognuna delle tre voci quando la parte operativa passa a un team di Agenti AI. Scarica la guida." The landing page, its form and any gate were not read; neither appears in the site's resources hub · said · https://it.linkedin.com/posts/compri-ai_compri-the-ai-workforce-for-supply-chains-activity-7454907210259869696-XTv6 , https://it.linkedin.com/posts/compri-ai_compri-la-ai-workforce-per-la-supply-chain-activity-7495894838039461888-u4XA
- Events: Aperitivo Compri Bene (2026-11-19, free on request, restricted, "La partecipazione è gratuita e solo su richiesta"); webinar "Agenti AI a supporto del Procurement" with Bologna Business School (2026-09-24, 18:00, "Partecipazione gratuita, previa registrazione"); the company on stage at the ADACI CPO Lounge, Stresa ("giovedì" in the post of 2026-10-12, so Thursday 2026-10-08), IKN Italy Procurement Forum, Richmond Italia, Rimini (post 2025-11-25) · said · https://www.compri.ai/it/events/aperitivo-procurement-milano-2026 , https://it.linkedin.com/posts/compri-ai_le-funzioni-procurement-usano-meno-del-20-activity-7503037003467227136-55R_
- Customer case studies, three on the site (ATLA, Movinter, IPI), each pushed by a LinkedIn post · said · https://www.compri.ai/it/customers
- Product newsletter, announced 2026-10-22: "Ogni giorno rilasciamo nuove feature ... Ma se vuoi restare al passo devi assolutamente iscriverti alla newsletter di prodotto"; its signup page was not read · said · https://www.linkedin.com/posts/compri-ai_ogni-giorno-rilasciamo-nuove-feature-e-da-activity-7518967574907240451-ScKX
- Demo, "Ti richiamiamo entro un giorno lavorativo"; pilot "in pochi giorni" · said · https://www.compri.ai/it/demo
- Referral programme: €5,000 per signed contract for a warm introduction (an offer to introducers, not to buyers) · said · https://www.compri.ai/en/referral (narrative file)
- Video page "Guardala in azione": the product video, no gate seen · observed · https://www.compri.ai/it/video

### Other giveaways
- Arbizzi's personal Substack "Consultant to Founder" (#18 on 2026-10-11): a founder-journey newsletter, free, not on compri.ai · said · https://consultanttofounder.substack.com/p/dont-half-a-it
- Instagram @compri.official (employer brand and newsletter teasers) and Facebook facebook.com/compri.official: profiles not read, only the Meta ad library entries · observed · https://www.compri.ai/en/about

Not found: LinkedIn banner image text; a press kit, brand page or brand guideline; a published do and do-not list or publishing checklist; Instagram and Facebook post counts; any post by Luca Fornaroli in the window; the landing page, form and gate of the Procurement Trend Report 2026 and of the guide of 2026-08-19; the signup page of the product newsletter; the closing line under "Hire your first Agent this quarter." in the EN home extract (the IT home reads "Aumenta la capacità operativa, senza aumentare l'organico. Pilot funzionante in pochi giorni."); the date and reach of Arbizzi's 2026-09-09 post body (title and date only); an exhaustive count of LinkedIn posts, because the search returns a sample.

## Conflicts
- Luca Fornaroli's title: "Luca Fornaroli CTO" (https://www.compri.ai/it/about) against "Luca Fornaroli CPO" (https://www.compri.ai/en/about), and "Chief Product Officer" on the company page (https://linkedin.com/company/compri-ai) against "CTO at Compri" in his own headline (https://www.linkedin.com/posts/lucafornaroli_great-products-dont-just-solve-problems-activity-7470052076799098880-kRIQ)
- Closing promise on the home: "Lancia i tuoi primi agenti in pochi giorni." and "Pilot funzionante in pochi giorni." (https://www.compri.ai/it) against "Hire your first Agent this quarter." (https://www.compri.ai/en)
- The problem section, IT against EN: "Chi lavora nel Procurement si lamenta di perdere gran parte del suo tempo:" (https://www.compri.ai/it) against "Everyday we hear the same things from Supply Chain and Procurement professionals" (https://www.compri.ai/en)
- Green: logo and favicon files use `#51C210` (https://www.compri.ai/images/favicon/favicon.svg) against the stylesheet's `--accent: #389e0d` and the manifest `theme_color` "#389E0D" (https://www.compri.ai/images/favicon/site.webmanifest). Neither is a published palette
- Colours the Firecrawl branding returned (`#A8C8AA`, `#EDF4EE`, `#111827`) are not in the stylesheet but are in the home HTML as inline styles (navigation links, header button, 7, 10 and 8 uses), so the derived read and the files do not contradict; the stylesheet's most-used colour is `#389e0d`, and Firecrawl lists `#A8C8AA` as "primary" (https://www.compri.ai/en against https://www.compri.ai/_next/static/chunks/0065xuccbsio..css)
- Latest podcast episode: "#22 - Gianluigi Pianta ... Jul 28, 2026" as the featured episode of https://www.compri.ai/en/podcast against "#23 - Rosanna Serpe ... 25 nov 2026" on https://www.compri.ai/it/resources
- Product name in the company's words: "AI Procurement Team 24/7" (LinkedIn 2025-11-25), "AI Workforce" (site, 2026), "suite di agenti AI" and "sistema operativo AI" (LinkedIn ads) , "Compri/compri" capitalisation (site against logo and founder posts) (https://it.linkedin.com/posts/compri-ai_%F0%9D%97%94%F0%9D%97%AF%F0%9D%97%AF%F0%9D%97%B6%F0%9D%97%AE%F0%9D%97%BA%F0%9D%97%BC-%F0%9D%97%BD%F0%9D%97%AE%F0%9D%97%BF%F0%9D%98%81%F0%9D%97%BC-activity-7399016582645100546-7jbh against https://www.compri.ai/it)
- Savings claim: "fino al 10%" / "up to 10%" on the home against ">10%" in the seed-round text and "10% of spend recovered" on Arbizzi's profile (https://www.compri.ai/en , https://www.compri.ai/en/news/compri-seed-round , https://linkedin.com/in/edoardoarbizzi), already recorded in the narrative file

## Outside the checklist
- Home product detail: five agent teams (Intelligence Backbone 7 agents, Intake Orchestration 5, Smart Sourcing 6, Compliance Co-Pilot 4, Supply Chain Automation 9, "30+ agenti attivi su 5 team") with agent first names, and a "Live activity" panel (247 AI actions, 165 docs expiring) · said · https://www.compri.ai/it · company, narrative
- Customer quote on home and demo: "Abbiamo attivato gli agenti AI di Compri per automatizzare le attività ripetitive e a basso valore aggiunto ..." Alberto Cabrio, Procurement Manager, AROL S.p.A. · said · https://www.compri.ai/it · narrative
- Security and compliance badges: ISO 27001, NIS 2, GDPR, EU AI Act; AWS EU, tenant isolation · said · https://www.compri.ai/it · narrative
- Integrations: SAP, Oracle, Dynamics 365, NetSuite, Outlook, Gmail, Google Sheets, SharePoint, Dun & Bradstreet, EcoVadis, Achilles, Market News, S&P, LME · said · https://www.compri.ai/it · company
- Industries: Industrial Machinery, Aerospace & Defense, Pharma & Life Sciences, Automotive, Construction Materials, Food & Beverage, Packaging, Transportation, Energy · said · https://www.compri.ai/en · audience
- FAQ answers: "Compri sostituisce i buyer? No ... Il lavoro cambia. Il bisogno di persone no.", "Compri sostituisce gli ERP? No.", go-live "in un paio di settimane" · said · https://www.compri.ai/it · narrative
- Funding and headcount: seed €3.2M led by Picus Capital (2026-06-24), pre-seed €1.6M (2025-03-26); LinkedIn lists 46 employees; origin story from the investor: first customer paid €20,000 against a Figma file, Compri born July 2024 · reported · https://italianfoundersfund.substack.com/p/why-we-invested-in-compri · company
- Rankings and awards: Oliver Wyman and Prequel Ventures Supply Chain Tech Report 2026 (post 2026-02-12), Italy Talent Density Top 50, The Vertical 50 2026, Sifted 14 Italian startups, ADACI award 2025 and 2026 · said · https://www.linkedin.com/posts/edoardogava_oliver-wyman-and-prequel-ventures-just-released-activity-7427739467836198912-mmyY · narrative
- Hiring: open GTM Engineer, Founder's Associate intern, careers on compriai.teamtailor.com and compri.notion.site/future-hires; About "Remote-friendly", "40+ nel team" · said · https://www.compri.ai/it/about · company
- New customer on LinkedIn, 2026-11-04: Pagani Automobili (200 reactions, 13 comments), the highest-reacted company post in the sample · observed · https://linkedin.com/company/compri-ai · audience
- Sold-out status of the Aperitivo, 2026-11-11 "Ultimi 2 posti": a demand signal for the event format · said · https://www.linkedin.com/posts/compri-ai_aperitivo-compri-bene-compri-activity-7526275144479092736-P22Q · funnel
- Podcast guests are procurement heads, one per episode, each page carries a one-line takeaway ("on convincing decision makers to change with numbers, not conviction") · said · https://www.compri.ai/en/podcast · audience
- Newsletter data sources named per issue: Drewry, Gartner, Eurostat, Achilles, CIPS; Compri's own survey "la ricerca sul procurement in Italia" (#47 special) · said · https://www.compri.ai/it/blog/48-navi-di-nuovo-a-suez-inflazione-al-5-4-e-l-eudr-a-fine-anno · narrative

## Sources
| URL | Tool | Characters | Rendered |
|---|---|---|---|
| https://www.compri.ai/it | curl -sL | 309,635 | yes |
| https://www.compri.ai/en | curl -sL, Firecrawl branding, Exa search | 308,143 | yes |
| https://www.compri.ai/_next/static/chunks/0065xuccbsio..css | curl -sL | 37,190 | yes |
| https://www.compri.ai/it/about | curl -sL | 114,484 | yes |
| https://www.compri.ai/en/about | curl -sL | not counted | yes |
| https://www.compri.ai/it/events , /it/referral , /it/video , /it/compliance , /it/customers | curl -sL | 62,174 to 138,804 | yes |
| https://www.compri.ai/it/blog/compri-bene-reveal | curl -sL | 943,405 | yes |
| https://www.compri.ai/it/blog/48-navi-di-nuovo-a-suez-inflazione-al-5-4-e-l-eudr-a-fine-anno | curl -sL | 993,599 | yes |
| https://www.compri.ai/it/blog/44-steel-tariffs-hit-50-and-the-alarming-data-on-ai-in-procurement | curl -sL | 990,049 | read only for size, not quoted |
| https://www.compri.ai/en/podcast , /en/learning , /en/resources , /en/blog , /en/demo | curl -sL | not counted | yes |
| https://www.compri.ai/sitemap.xml | curl -sL | not counted | yes |
| https://www.compri.ai/press , /it/press , /brand , /it/stampa | curl -sL | 404 | no |
| https://compri.cdn.prismic.io/compri/agSuUqYofJOwHOX2_logoSVGdarkbg.svg , /images/logo/compri-horizontal-dark.svg , /images/logo/compri-horizontal-light.svg , /images/favicon/favicon.svg , /images/favicon/site.webmanifest | curl -sL download | 798 to 6,035 | yes |
| LinkedIn posts of Arbizzi, Gava, the company page and Fornaroli, profiles and company page | Exa search (6 queries) | not counted | yes |
| https://consultanttofounder.substack.com and https://www.youtube.com/@compri-bene | Exa search | not counted | partial, YouTube text not returned |
| https://italianfoundersfund.substack.com/p/why-we-invested-in-compri | Exa search | not counted | yes |
| Meta and LinkedIn ad libraries | read from the narrative file, not re-fetched | n/a | n/a |

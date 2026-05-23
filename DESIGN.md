---
name: giorgioraccone.it
description: Sito personale di Giorgio Raccone — aggiornamento light e pop del vecchio sito.
colors:
  bg: "#f7f4ef"
  paper: "#ffffff"
  ink: "#161616"
  charcoal: "#3a3a3a"
  ash: "#6b6b66"
  mist: "#e8e3d9"
  rule: "#cfc8b9"
  accent: "#5b41d5"
  accent-hover: "#4830b8"
  highlight: "#b6ff9b"
  mint: "#5be2d1"
  coral: "#ff5f3c"
typography:
  display:
    fontFamily: "Playfair Display, Georgia, serif"
    fontSize: "clamp(3rem, 11vw, 9.5rem)"
    fontWeight: 400
    lineHeight: 0.95
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Playfair Display, Georgia, serif"
    fontSize: "clamp(2rem, 5vw, 3rem)"
    fontWeight: 400
    lineHeight: 1.02
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Playfair Display, Georgia, serif"
    fontSize: "2rem"
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: "-0.015em"
  body:
    fontFamily: "Instrument Sans Variable, system-ui, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: "normal"
  label:
    fontFamily: "Instrument Sans Variable, system-ui, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "normal"
  eyebrow:
    fontFamily: "Instrument Sans Variable, system-ui, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "normal"
rounded:
  sm: "0.375rem"
  md: "0.75rem"
  lg: "1rem"
  card: "1.25rem"
spacing:
  xs: "0.25rem"
  sm: "0.5rem"
  md: "1rem"
  lg: "2rem"
  xl: "4rem"
  hero: "clamp(4rem, 10vw, 8rem)"
components:
  link-text:
    textColor: "{colors.ink}"
  link-text-hover:
    textColor: "{colors.accent}"
  link-accent:
    textColor: "{colors.accent}"
  tag-stack:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "0.25rem 0.625rem"
  tag-stack-hover:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.accent}"
  card-section:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "2rem 2.25rem"
  card-section-hover:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
---

# Design System: giorgioraccone.it

## 1. Overview

**Creative North Star: "L'aggiornamento personale"**

Questo sito è la versione 2026 di [giorgioraccone.it](https://giorgioraccone.it/),
fatto nel 2020. Tutto è cambiato (stack, layout, tipografia) tranne la
voce: in prima persona, calda, italiana, con un colore acceso che porta
identità. Il vecchio sito aveva theme-switcher con palette pop (verde
lime, viola, mint, coral); il nuovo eredita quella tavolozza ma la usa
con disciplina di product designer, non di studente entusiasta.

Il fondo è **light, davvero light**: crema caldo `#f7f4ef`, mai bianco
clinico, mai dark per "stare al sicuro". Il testo è quasi-nero `#161616`,
la stessa scelta del vecchio theme "white" che chiudeva il ciclo del
sito originale.

L'accento principale è **viola elettrico** `#5b41d5`: una modernizzazione
del `#6e6ec9` del vecchio theme finale. Citazioni puntuali di **mint**
`#5be2d1`, **lime** `#b6ff9b` (come marker tipo evidenziatore) e
**coral** `#ff5f3c` riportano i temi del vecchio sito senza tradirlo.

Il sistema rifiuta:
- ogni accento di "Editorial-typographic AI" (Fraunces italic + mono
  labels tracked + nero o cream-su-nero)
- il template-portfolio dev (Vercel/Linear-clone, Inter + grigio + card)
- l'agenzia creativa italiana cool (Helvetica enorme, vuoto bianco,
  cursori custom)
- ogni residuo "vintage Olivetti" (numeri giganti color ruggine,
  vocabolario "stanza/indice/archivio")

**Key Characteristics:**

- Fondo crema caldo, non bianco puro, non nero.
- Tipografia: serif display (Playfair Display) + sans body (Instrument Sans).
- Un viola pop carico identità; mint/lime/coral come dettagli rari.
- Layout su grid 12-col con `max-w-[88rem]`, sezioni respirate.
- Header sticky con nav esplicita: niente metafora "stanze".
- Voce in prima persona ("Sono Giorgio, costruisco interfacce.").

## 2. Colors

Palette light a tre strati: due fondi (crema + paper bianco), una scala
neutra calda (ink → charcoal → ash → mist → rule), e quattro accenti
pop, di cui uno solo costantemente acceso (viola).

### Primary

- **Viola elettrico** (`#5b41d5`): l'accento principale. Punti fermi dei
  titoli, link, hover, focus ring, eyebrow numerati ("01 — Sezione").
  È il "Giorgio color". Modernizzazione del `#6e6ec9` del vecchio sito.

### Secondary (citazioni cromatiche del vecchio sito)

- **Lime** (`#b6ff9b`): solo come marker evidenziatore (utility
  `.marker`, gradient orizzontale dietro una parola). Mai testo, mai
  bordo. Una citazione, non un colore di sistema.
- **Mint** (`#5be2d1`): per una sola disciplina in `/movimento`
  (Calisthenics). Un quarto colore di repertorio, non di routine.
- **Coral** (`#ff5f3c`): per una sola disciplina in `/movimento`
  (Motocross). Non sostituisce mai il viola come accent primario.

### Neutral

- **bg / crema** (`#f7f4ef`): fondo della pagina. Caldo, mai bianco
  clinico. Mai `#fff`, mai `#fafafa` come fondo principale.
- **paper / bianco** (`#ffffff`): superfici sovrapposte (card, footer,
  stack tags). Solo dove il contrasto col fondo crema serve.
- **ink** (`#161616`): testo. Citazione diretta del vecchio sito.
- **charcoal** (`#3a3a3a`): paragrafi narrativi.
- **ash** (`#6b6b66`): muted (date, dettagli, copyright).
- **mist** (`#e8e3d9`): border quasi invisibili.
- **rule** (`#cfc8b9`): divider visibili tra sezioni.

### Named Rules

**La Regola del Viola.** Il viola `#5b41d5` è l'unico accento di sistema.
Compare nei punti-titolo, nei link, negli eyebrow numerati, nel focus
ring, nei bordi hover. Tutti gli altri colori pop (mint, lime, coral)
sono **citazioni** del vecchio sito: ognuno compare al massimo in un
contesto per pagina, mai due insieme nella stessa sezione.

**La Regola della Crema.** Il fondo è `#f7f4ef`, non `#ffffff`. Il
bianco puro è riservato alle superfici sovrapposte (card, tag, footer).
Se in un componente ti senti tentato di usare bianco come fondo
generale, è un errore: il calore della crema è parte del marchio.

## 3. Typography

**Display Font:** Playfair Display (Georgia, serif)
**Body Font:** Instrument Sans Variable (system-ui, sans-serif)
**Mono Font:** non distinto — numeri tabulari via `font-feature-settings:
"tnum"` su Instrument Sans.

**Character:** Playfair Display è una citazione diretta del vecchio
sito: porta personalità italiana, momenti di corsivo per stacchi
("Sono Giorgio, *costruisco* interfacce"). Instrument Sans accanto è
neutra, contemporanea, leggibilissima — la stessa scelta che fa
impeccable.style. Insieme: serif display per il momento espressivo,
sans per il contenuto serio.

### Hierarchy

- **Display** (Playfair, 400, `clamp(3rem, 11vw, 9.5rem)`, line-height 0.95, letter-spacing −0.025em): solo per il titolo home e per gli H1 nelle stanze. Max un'occorrenza per pagina.
- **Headline** (Playfair, 400, `clamp(2rem, 5vw, 3rem)`, line-height 1.02): nomi azienda nelle esperienze, nomi sezione in home.
- **Title** (Playfair, 400, 2rem, line-height 1.15): titoli di sezione minori.
- **Body** (Instrument Sans, 400, 1.125rem, line-height 1.65): paragrafi narrativi. Larghezza max 50–62ch.
- **Label** (Instrument Sans, 500, 0.875rem): stack tags, dettagli numerici.
- **Eyebrow** (Instrument Sans, 500, 0.875rem, color accent, numerali): marca numerata "01 — Sezione" che apre ogni sezione importante. Non in maiuscoletto tracked-spaced (anti-AI-scaffolding).

### Named Rules

**La Regola del Display Unico.** Playfair compare al massimo per il
titolo della pagina e per gli H2 delle voci di lista. Mai sui paragrafi,
mai sui label.

**La Regola dei 60 Caratteri.** I paragrafi di testo non superano mai
`max-width: 62ch`.

**Italic come stacco, non come voce.** Il corsivo di Playfair è usato
una volta per stacco espressivo (es. "*costruisco*", "*uso*"), non
come grammatica del sito.

## 4. Elevation

Sistema quasi-piatto. Le card di sezione hanno un'**ombra appena
percepibile** solo on-hover, di colore viola sfumato — un eco del
"Giorgio color" che si attiva al passaggio. Niente shadow di default.

### Shadow Vocabulary

- **card-lift-hover** (`box-shadow: 0 18px 48px -32px rgba(91,65,213,0.5)`):
  ombra viola attenuata che compare on-hover sulle card sezioni (home)
  insieme a `translate-y-[-2px]`. È l'unica ombra del sistema.

### Named Rules

**La Regola del Piatto.** Nessun box-shadow di default. L'unica ombra è
on-hover delle card sezione, ed è viola — non grigia. La profondità è
un'interazione, non uno stato.

## 5. Components

### Header (sticky)

- Sticky top con `backdrop-blur-md bg-bg/85` + `border-b border-mist`.
- Logo: nome completo "Giorgio Raccone." in Playfair `text-[1.75rem]`
  con punto viola. Hover: testo passa a viola.
- Nav: 3 voci (Lavoro, Movimento, Contatti). Voce attiva color viola
  con barra `h-[2px] bg-accent` sotto. Hover: viola.

### Page Header

- Eyebrow numerato (es. "01 — Percorso") in Instrument Sans `font-medium`
  color viola, `mb-5`.
- H1 Playfair Display `clamp(2.75rem, 8vw, 6rem)`, `max-w-[40ch]`,
  punto viola finale.
- Subtitle opzionale `text-lg md:text-xl text-charcoal max-w-[62ch]`.

### Card sezione (home)

- Background `paper` bianco, border `mist`, `rounded-2xl`, padding
  `p-7 md:p-9`.
- Titolo Playfair `text-5xl md:text-6xl` con punto viola finale.
- Hover: border passa a viola, `translate-y-[-0.5]` + ombra viola
  sfumata, freccia → trasla `translate-x-1`.

### Stack tag (skill chip)

- Background `paper`, border `mist`, `rounded-md`, padding
  `0.25rem 0.625rem`, testo `text-sm text-ink`.
- Hover: border + testo passano a viola. Statici non cliccabili.

### Card disciplina (/movimento)

- Background `paper`, border `mist`, `rounded-2xl`, padding `p-8 md:p-10`.
- In testa: numero progressivo "01" muted a sinistra + frequenza
  in label color uppercase tracked-light a destra (color = quella della
  disciplina: viola / coral / mint).
- Titolo Playfair `text-4xl md:text-5xl` con punto colorato della
  disciplina.
- Footer: dettaglio in `border-t border-mist` muted.

### List row (/lavoro)

- Riga grid 12-col, padding `py-14 md:py-20`, divisa da `border-rule`.
- Col 1–3: numero progressivo viola piccolo + periodo (ink) + luogo (ash).
- Col 4–12: titolo azienda Playfair + ruolo viola + summary in charcoal
  + lista note con bullet `bg-accent/35` + stack tags.

### Footer (#contatti)

- Background `paper` bianco, `border-t border-mist`.
- Titolo "Scrivimi, se serve." Playfair `text-4xl md:text-6xl` con
  virgola+punto viola.
- Paragrafo introduttivo charcoal.
- 4 link sottolineati (Email, GitHub, LinkedIn, CV) — link esterni con
  freccia ↗ piccola.
- A destra: coordinate (Sarezzano · Milano · IT), copyright, link al
  codice del sito.

## 6. Do's and Don'ts

### Do:

- **Do** usare crema `#f7f4ef` come fondo principale. Mai `#fff` puro
  come fondo pagina.
- **Do** usare viola `#5b41d5` come unico accento di sistema. Mint,
  lime, coral sono citazioni del vecchio sito, non colori da sistema.
- **Do** parlare in prima persona ("Sono Giorgio, costruisco interfacce").
- **Do** mantenere `max-w-[62ch]` per i paragrafi di lettura.
- **Do** aprire ogni sezione importante con un eyebrow numerato "01 —
  Nome" in Instrument Sans viola, non in MAIUSCOLO TRACKED.
- **Do** usare il corsivo di Playfair raramente, come momento espressivo
  ("*costruisco*", "*uso*").
- **Do** rispettare `prefers-reduced-motion`. Le transizioni sono un
  servizio.
- **Do** mantenere la nav esplicita in alto (Lavoro / Movimento /
  Contatti). Niente "indice", niente "stanze".

### Don't:

- **Don't** tornare al dark mode. Né nero, né bruno-notte, né "developer
  cool". Il sito è light, è una scelta.
- **Don't** usare Fraunces, Cormorant, Inter, IBM Plex (reflex-reject di
  impeccable e training-data default). Playfair è l'eccezione perché è
  citazione del vecchio sito.
- **Don't** usare la metafora "stanza/indice/archivio". Era un riflesso
  Olivetti-vintage, fuori direzione.
- **Don't** mettere numeri progressivi giganti color secondary
  (ruggine/coral/mint). I numeri sono piccoli, marca tipografica, color
  viola solo per gli eyebrow.
- **Don't** usare gradienti di sfondo o di testo (`background-clip:
  text`). Una tinta sola.
- **Don't** usare em-dash (`—`) come stacco. Solo virgole, due punti,
  parentesi.
- **Don't** usare card identiche in griglia con icona + heading +
  testo. Le card delle discipline in /movimento sono accettabili perché
  sono **tre**, finite, ognuna con colore diverso, e con contenuto
  asimmetrico.
- **Don't** scrivere "About me", "Let's connect", "Get in touch", "We
  craft experiences". Anti-references confermate da PRODUCT.md.
- **Don't** usare cursori custom, scroll cinematici, glitch, scan lines.
- **Don't** mescolare due accenti pop nello stesso fold (es. coral +
  mint nella stessa sezione). Uno per volta, e il viola può sempre
  esserci.
- **Don't** dimenticare la continuità col vecchio sito: stessi colori
  citazione, stesso font display (Playfair), stesso ragazzo. È un
  aggiornamento, non un reboot.

---
name: giorgioraccone.it
description: Sito personale di Giorgio Raccone — design industriale italiano applicato al web.
colors:
  bruno-notte: "#14110d"
  bruno-profondo: "#1c1813"
  avorio-caldo: "#ece6dc"
  caolino: "#8a8276"
  ambra-tenue: "#d4a574"
  ruggine: "#c5421f"
  bordo-sottile: "#ece6dc14"
  riga-divisoria: "#ece6dc2e"
typography:
  display:
    fontFamily: "Bricolage Grotesque Variable, Geist Variable, system-ui, sans-serif"
    fontSize: "clamp(3rem, 8vw, 6.5rem)"
    fontWeight: 300
    lineHeight: 0.95
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Bricolage Grotesque Variable, Geist Variable, system-ui, sans-serif"
    fontSize: "clamp(2rem, 5vw, 3rem)"
    fontWeight: 300
    lineHeight: 0.95
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Bricolage Grotesque Variable, Geist Variable, system-ui, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 300
    lineHeight: 1.15
    letterSpacing: "-0.015em"
  body:
    fontFamily: "Geist Variable, system-ui, -apple-system, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: "normal"
  label:
    fontFamily: "Geist Variable, system-ui, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: "normal"
rounded:
  none: "0"
  hairline: "1px"
  sm: "2px"
spacing:
  hairline: "1px"
  xs: "0.25rem"
  sm: "0.5rem"
  md: "1rem"
  lg: "2rem"
  xl: "4rem"
  hero: "clamp(4rem, 10vw, 8rem)"
components:
  link-text:
    textColor: "{colors.avorio-caldo}"
  link-text-hover:
    textColor: "{colors.ambra-tenue}"
  link-underlined:
    textColor: "{colors.avorio-caldo}"
  link-underlined-hover:
    textColor: "{colors.ambra-tenue}"
  tag-stack:
    backgroundColor: "transparent"
    textColor: "{colors.avorio-caldo}"
    rounded: "{rounded.sm}"
    padding: "0.25rem 0.625rem"
  list-row:
    backgroundColor: "transparent"
    textColor: "{colors.avorio-caldo}"
    padding: "3rem 0"
---

# Design System: giorgioraccone.it

## 1. Overview

**Creative North Star: "L'Oggetto Italiano"**

Il sito si comporta come un oggetto di design italiano contemporaneo: una
lampada FLOS, una sedia Kartell, una caffettiera ALESSI. Non è un archivio
nostalgico né un catalogo museale; è un oggetto industriale del 2026,
costruito con la disciplina di un brand di product design italiano e la
chiarezza espositiva di Apple. Il riferimento è il **modernismo italiano
contemporaneo** — FLOS, Kartell, Magis, B&B Italia, Cassina — applicato
all'interfaccia web.

Da questa famiglia eredita tre cose: (a) la **proporzione** come strumento
primario di linguaggio, (b) la **materialità calda** del fondo (mai bianco
clinico, mai nero assoluto), (c) la **chirurgia del colore** — un solo
accento decisivo, usato dove conta.

Da Apple eredita la **chiarezza gerarchica**: il visitatore non deve mai
chiedersi cosa stia guardando. Titoli grandi e leggibili, paragrafi
respirati, navigazione esplicita, nessun ornamento che competa col contenuto.

Il sistema rifiuta esplicitamente:
- il template-portfolio dev (Vercel/Linear-clone), nero+grigio+Inter+griglia card
- l'editorial-magazine AI-default (Fraunces italic + mono labels tracked-spaced)
- l'agenzia creativa italiana cool (Helvetica enorme, "we craft experiences", cursori custom)
- ogni effetto "vintage anni '60" che lo farebbe sembrare un'imitazione di Pintori, non un erede

**Key Characteristics:**

- Fondo bruno tinto caldo, non nero. Tinta più che valore.
- Tipografia: una display geometrica (Bricolage) + una sans neutra (Geist). Due famiglie, due ruoli.
- Un solo "segno" caldo: il punto fermo `.` color ruggine alla fine dei titoli importanti. Mai più di uno per pagina.
- Composizione su griglia 12-col, ma le asimmetrie sono **calme**, mai gridate.
- Spazio bianco generoso. Densità misurata, non densità urlante.
- Nessuna animazione che chieda attenzione. Le transizioni servono solo la lettura.

## 2. Colors

Palette stretta e calda. Cinque colori che fanno tutto il lavoro: due fondi,
due testi, un accento, un segno. Nessun grigio puro, nessun bianco puro,
nessun nero puro. Ogni neutro è leggermente virato verso il caldo dell'ambra.

### Primary

- **Ambra tenue** (`#d4a574`): l'unico accento di colore. Usato per link
  in hover, per piccoli stati attivi, per i sottotitoli di ruolo nelle
  esperienze. Mai per ornamento.

### Secondary

- **Ruggine** (`#c5421f`): non è un accento, è un *segno*. Compare in due
  contesti soltanto: (1) il punto fermo dei titoli principali, (2) la
  selezione del testo (`::selection`). Mai più di un'occorrenza visibile
  per fold.

### Neutral

- **Bruno notte** (`#14110d`): il fondo. Bruno tinto caldo, mai `#000`.
  Lascia respirare la tipografia senza il rigore clinico di un nero puro.
- **Bruno profondo** (`#1c1813`): fondo secondario per surface, per
  superfici sovrapposte rarissime.
- **Avorio caldo** (`#ece6dc`): il colore del testo. Letto contro il bruno
  notte dà un contrasto da carta tipografica, non da schermo retina.
- **Caolino** (`#8a8276`): i testi muted (date, dettagli, metadati). Né
  grigio né beige: una via di mezzo che resta caldo.
- **Bordo sottile** (`rgba(236, 222, 192, 0.08)`): contorni quasi invisibili.
- **Riga divisoria** (`rgba(236, 222, 192, 0.18)`): righe orizzontali tra
  sezioni e voci di lista.

### Named Rules

**La Regola del Segno Unico.** Il colore *ruggine* (`#c5421f`) è un segno,
non un accento. Compare al massimo due volte per pagina (punto-titolo,
selezione). Mai sui numeri di lista, mai sui metadati, mai per
decorazione, mai per dare vita a un blocco che non ne aveva di suo. Se
si nota un secondo elemento ruggine sullo schermo oltre al punto-titolo,
è un errore di composizione.

**La Regola del Bruno.** Il fondo è bruno tinto, non nero. Se si trova
`#000` o `#0a0a0a` nel codice, è un errore. Il fondo deve avere un'anima
calda anche quando non si nota.

## 3. Typography

**Display Font:** Bricolage Grotesque Variable (con fallback Geist
Variable, system-ui, sans-serif)
**Body Font:** Geist Variable (con fallback system-ui, -apple-system,
sans-serif)
**Label/Mono Font:** non distinto — i numeri usano `font-feature-settings:
"tnum"` e la utility `.numerals` invece di un mono dedicato.

**Character:** Bricolage Grotesque ha un'anima geometrica con variazioni
opticali fluide; suggerisce un sans-serif disegnato per essere oggetto, non
solo testo. Geist al suo fianco fa il lavoro neutro, leggibilissimo, da
manuale d'istruzioni di un oggetto FLOS.

### Hierarchy

- **Display** (Bricolage, 300, `clamp(3rem, 8vw, 6.5rem)`, line-height 0.92–0.95, letter-spacing −0.025em): solo per il nome nella home e per i titoli H1 nelle stanze. Massimo un'occorrenza per pagina.
- **Headline** (Bricolage, 300, `clamp(2rem, 5vw, 3rem)`, line-height 0.95, letter-spacing −0.02em): nomi azienda nelle esperienze, nomi discipline in movimento.
- **Title** (Bricolage, 300, 1.5rem, line-height 1.15, letter-spacing −0.015em): titoli di sezione minori (es. "Strumenti").
- **Body** (Geist, 400, 1rem, line-height 1.65, normal): paragrafi narrativi. Larghezza massima 50–62ch.
- **Label** (Geist, 400, 0.75rem, line-height 1.2): tag dello stack tecnologico, dettagli numerici (date, frequenze).

### Named Rules

**La Regola del Display Unico.** `font-display` (Bricolage) compare al
massimo per il titolo della pagina + i titoli H2 delle voci di lista. Non
sui paragrafi, non sui label, non sui metadati. La sua rarità è il punto.

**La Regola dei 60 Caratteri.** I paragrafi di testo non superano mai
`max-width: 62ch`. Una colonna di lettura è una colonna di lettura, non un
muro di testo a tutta larghezza.

**Mai italic come voce.** L'italico è proibito come scelta espressiva
("Fraunces italic"-mode). Può essere usato solo se citato per ragione
semantica (es. titoli di opere).

## 4. Elevation

Il sistema è **piatto per scelta**. Nessun box-shadow, nessuna profondità
simulata. La gerarchia è espressa attraverso scala tipografica, peso,
colore e spazio bianco — mai attraverso ombre.

L'unico effetto "di superficie" è il bordo sottile (`#ece6dc14`) che
separa le voci di lista, e la riga divisoria (`#ece6dc2e`) che separa
sezioni maggiori. Sono linee, non ombre.

### Named Rules

**La Regola del Piatto.** Nessun `box-shadow`. Nessun `backdrop-filter`.
Nessuna "elevazione". Se serve separare due elementi, una linea da 1px
fa il lavoro. Se non basta una linea, il problema è di gerarchia, non di
profondità.

## 5. Components

### Buttons

Il sito **non ha bottoni**. È un sito-archivio: la sua unica azione è
*aprire un link*. Se in futuro servirà un bottone (form di contatto,
download CV), si comporterà come un link sottolineato con padding
generoso. Mai pillole, mai gradients, mai ombre, mai uppercase.

### Link (text)

- **Default:** colore `avorio-caldo`, nessuna sottolineatura.
- **Hover:** colore `ambra-tenue`, transizione 500ms ease.
- **Focus-visible:** outline 2px solid `ambra-tenue`, offset 4px, raggio 1px.

### Link (underlined, footer)

- **Default:** testo `avorio-caldo`, sottolineatura `riga-divisoria` 1px, offset 6px.
- **Hover:** testo + sottolineatura passano a `ambra-tenue`.

### Stack tags (tecnologie)

Pillole quasi invisibili, raggio quasi nullo. Servono a essere scansionate
dall'occhio del recruiter, non a urlare.

- **Style:** sfondo trasparente, testo `avorio-caldo` 80%, bordo
  `bordo-sottile`, raggio 2px (`sm`), padding `0.25rem 0.625rem`, font
  0.75rem.
- **Stato:** statico, nessun hover. Le tag non sono cliccabili.

### List row (esperienze, discipline)

La forma ricorrente del sito. Una riga di griglia a 12 colonne, separata
dalla precedente da una riga divisoria sottile.

- **Layout:** col 1–3 = "01" piccolo in muted + trattino sottile +
  metadati (data, luogo / frequenza, dettaglio); col 4–12 = contenuto
  (titolo Headline + ruolo in ambra + paragrafo body + stack tags).
- **Numero progressivo:** `text-sm`, `numerals`, color `caolino`. È una
  marca tipografica, non un segno grafico.
- **Padding:** `3.5rem 0` mobile, `5rem 0` desktop.
- **Separator:** `border-top` 1px `riga-divisoria`.

### Index nav (voci stanza in home)

- **Layout:** griglia 12-col. Numero stanza (col 1) piccolo in muted +
  nome stanza (col 2–4 Bricolage 4rem–6rem light) + nota (col 5–10 body
  muted) + freccia (col 11).
- **Hover:** il numero passa da `caolino` a `avorio-caldo`, il nome a
  `ambra-tenue`, la freccia trasla `+2px` a destra. Transizione 500ms.
  Nessun ruggine in hover (il ruggine è un segno, non un'interazione).

### Page header

- Top row: link "← indice" piccolo in alto a sinistra (testo muted,
  hover ambra) + marca "Stanza NN / 02" piccola in alto a destra
  (`numerals`, muted, `text-sm`).
- Titolo H1 Bricolage 300 in `clamp(3rem, 9vw, 7.5rem)`, larghezza
  contenuta a `max-w-[28ch]` per garantire respiro a destra. Punto
  fermo ruggine come unico segno dominante.
- Subtitle: paragrafo body in `text/85`, larghezza max 58ch, distanza
  `mt-8 md:mt-10` dal titolo.
- Niente numero stanza gigante: era un riflesso Pintori-vintage, non
  compatibile con la chiarezza Apple della direzione attuale.

### Footer

- Invito breve in display Bricolage 2xl/3xl light: "Scrivimi, se serve."
  Asciutto, non "Get in touch", non "Let's connect".
- 4 link sottolineati: Email, GitHub, LinkedIn, CV.
- A destra: città (Sarezzano · Milano) + copyright in muted.

## 6. Do's and Don'ts

### Do:

- **Do** trattare il sito come un oggetto industriale italiano: ogni
  proporzione, ogni rapporto, ogni spazio deve essere pensato. Niente
  "abbastanza vicino".
- **Do** usare il bruno notte `#14110d` come fondo. Mai `#000`, mai
  `#0a0a0a`.
- **Do** lasciare respirare. Spazio bianco (bruno?) generoso tra sezioni.
  `hero` spacing `clamp(4rem, 10vw, 8rem)` tra blocchi maggiori.
- **Do** preferire una griglia 12-col esplicita anche quando un flex
  basterebbe. La proporzione si vede.
- **Do** mantenere paragrafi di lettura ≤ 62ch.
- **Do** allineare i numerali con `font-feature-settings: "tnum"` ogni
  volta che compaiono in colonna.
- **Do** rispettare `prefers-reduced-motion`. Le transizioni sono un
  servizio, non un'identità.
- **Do** usare nomi descrittivi per i colori (`ambra-tenue`,
  `bruno-notte`), mai `accent`, `primary`, `gray-700`.

### Don't:

- **Don't** usare ombre. Mai. Né `box-shadow`, né `backdrop-filter`, né
  glow. Il sistema è piatto.
- **Don't** usare gradienti. Né su sfondi, né su testi
  (`background-clip: text` è proibito per regola di impeccable). Una
  tinta sola.
- **Don't** usare il colore *ruggine* come accento decorativo. È un
  segno: punto-titolo, numeri di stanza, selezione. Mai oltre.
- **Don't** scrivere label in `MAIUSCOLO TRACKED-SPACED` ("ARCHIVIO ·
  MMXXVI", "STANZA 01"). È AI scaffolding, non voce.
- **Don't** usare italic come espediente espressivo (Fraunces-italic mode).
  Anti-reference confermata da PRODUCT.md.
- **Don't** usare em-dash (`—`) o doppio trattino (`--`). Solo virgole,
  due punti, parentesi.
- **Don't** usare side-stripe border (`border-left: 4px solid…`). Proibito.
- **Don't** usare card identiche in griglia con icona + titolo + testo.
  È il template AI per eccellenza.
- **Don't** scrivere "About me", "Let's connect", "Get in touch", "We
  craft experiences". Anti-references confermate da PRODUCT.md.
- **Don't** usare cursori custom, scroll cinematici, glitch, scan lines,
  monospace ovunque. Niente HUD, niente "cool agenzia italiana".
- **Don't** confondere il riferimento Pintori/Olivetti con un'imitazione
  vintage: il sito guarda al modernismo italiano *contemporaneo* (FLOS,
  Kartell, Apple-clarity), non al 1962.
- **Don't** centrare tutto. Una composizione asimmetrica calma comunica
  più cura di uno stack centrato.

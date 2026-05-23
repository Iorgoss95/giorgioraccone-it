# Sessione — giorgioraccone.it

> Recap per riprendere il lavoro. Stato al 2026-05-23.

## TL;DR

Sito personale in Astro 5 + Tailwind 4. Direzione finale (dopo 3 pivot):
**light theme cream, accent viola elettrico pop, citazione mint+lime dal
vecchio sito, font Playfair Display + Instrument Sans, nav esplicita, no
metafora "stanze"**. Voto utente sull'ultima versione: **85% — buona
strada**, da rifinire.

Repo pubblico GitHub da creare/pushare in chiusura di questa sessione.

## 1. Stack & struttura

- **Framework:** Astro 6, Tailwind 4 (vite plugin), MDX
- **Font:** `@fontsource-variable/instrument-sans`, `@fontsource/playfair-display`, `@fontsource-variable/geist` (fallback opzionale)
- **Path:** `~/GIORGIO/giorgioraccone-it`
- **Vecchio sito:** https://giorgioraccone.it/ (in produzione, da sostituire)

```
src/
  styles/global.css          → palette light + font + utility marker/numerals
  layouts/BaseLayout.astro   → Header + main + Footer, lang=it
  components/
    Header.astro             → sticky, logo + nav (Lavoro/Movimento/Contatti)
    PageHeader.astro         → eyebrow numerato (es. "01 — Percorso") + h1
    Footer.astro             → "Scrivimi, se serve." + id=#contatti
  pages/
    index.astro              → hero + skills raggruppati + 2 card sezioni
    lavoro.astro             → 4 esperienze con summary + note + stack tags
    movimento.astro          → 3 card colorate (viola/coral/mint)
```

## 2. Palette in vigore

```css
--color-bg:        #f7f4ef  /* crema caldo */
--color-paper:     #ffffff  /* surface card */
--color-ink:       #161616  /* testo (citazione vecchio sito) */
--color-charcoal:  #3a3a3a  /* paragrafo */
--color-ash:       #6b6b66  /* muted */
--color-mist:      #e8e3d9  /* border sottile */
--color-rule:      #cfc8b9  /* divider */
--color-accent:    #5b41d5  /* viola elettrico — "Giorgio color" */
--color-highlight: #b6ff9b  /* lime verde — utility .marker */
--color-mint:      #5be2d1  /* citazione vecchio theme white */
--color-coral:     #ff5f3c  /* per piccoli stati caldi */
```

## 3. Storia dei pivot (perché siamo arrivati qui)

1. **Draft 1 — "cinematic minimal"** (Fraunces + Geist + champagne su nero).
   Feedback: troppo minimal, troppo nero, manca "perché".
2. **Draft 2 — "Olivetti/Pintori archive"** (Bricolage + Geist, bruno-notte
   + ambra + ruggine, numeri stanza giganti, vocabolario "Stanza 01/02").
   Skill impeccable applicata, PRODUCT.md + DESIGN.md generati.
   Feedback: ancora troppo scuro/vintage, no colori pop, metafora stanze
   non funziona, va in continuità col vecchio sito.
3. **Draft 3 — direzione corrente** (Playfair + Instrument Sans, crema +
   viola elettrico + accenti pop). Voto: 85%. Da rifinire.

## 4. Riferimenti nominati

- **Vecchio sito** giorgioraccone.it: theme "white" finale aveva
  `#ffffff` + `#161616` + viola `#6e6ec9` + mint `#5be2d1`. Playfair
  Display + Fredoka One.
- **impeccable.style** come reference UX/UI: light cream `oklch(96% .005 350)`,
  display serif (Cormorant Garamond), body sans (Instrument Sans),
  accent magenta vivace, sezioni numerate "01 — Nome".
- **FLOS / Kartell / Apple-clarity:** modernismo italiano contemporaneo,
  chiarezza gerarchica.

## 5. Da rifinire (il 15% mancante)

Sospetti, in ordine di probabilità — da rivedere insieme:

1. **Tipografia hero** — Playfair "costruisco" in corsivo è il momento
   espressivo: valutare se funziona, se è la frase giusta, se Playfair è
   il font giusto (è in reflex-reject di impeccable). Alternative:
   Cormorant Garamond, Fraunces, custom Klim-like.
2. **Card discipline /movimento** — tre card colorate (viola/coral/mint)
   funzionano o sono troppo "rainbow"? Forse meglio una sola tinta.
3. **Stack tags raggruppati in home** — c'è il rischio "skill cloud
   anni 2010". Da rivedere visivamente.
4. **Densità home** — è abbastanza? Manca una foto profilo (che c'era nel
   vecchio sito)? Va aggiunta? Dove?
5. **CV PDF** — link in footer punta a `/cv.pdf` ma il file non esiste
   ancora. Da generare e copiare in `public/cv.pdf`.
6. **Favicon e OG image** — favicon attuale è `favicon.svg` di default
   Astro. Da disegnare uno coerente (punto viola? G stylized?).
7. **Sezione Contatti** — è il footer con `id=#contatti`. Va bene così o
   merita una sezione dedicata?
8. **A11y** — verifica contrast ratio dei coral/mint sul cream (calc o
   tool); test screen reader sulle card cliccabili.

## 6. File impeccable (stato e debito tecnico)

- `PRODUCT.md` aggiornato a riflettere la nuova direzione (commit di
  questa sessione)
- `DESIGN.md` aggiornato a riflettere palette light + Playfair/Instrument
  Sans + components attuali
- `.impeccable/design.json` (sidecar): **stale**. I component HTML/CSS
  inside riferiscono ancora alla palette bruno-notte / Bricolage. Da
  rigenerare con `/impeccable document` (modalità scan) la prossima volta.
- `.agents/skills/impeccable/` — skill installata, scripts pronti.

## 7. Ripresa rapida (la prossima volta)

```bash
cd ~/GIORGIO/giorgioraccone-it
pnpm install      # se necessario
pnpm dev          # http://localhost:4321

# Ricaricare contesto impeccable
node .agents/skills/impeccable/scripts/load-context.mjs

# Rigenerare sidecar (debito tecnico)
# (poi seguire il flusso di /impeccable document scan mode)
```

## 8. Pubblicazione

- Repo GitHub: **da pushare in chiusura di questa sessione** (richiesta
  esplicita utente). Account: `Iorgoss95`. Nome repo: `giorgioraccone-it`.
  Visibility: **pubblico**.
- Deploy: non ancora configurato. Opzioni naturali: Vercel (zero config su
  Astro), Netlify, Cloudflare Pages. Da decidere prossima sessione.
- Dominio: il vecchio sito è su `giorgioraccone.it` — quando questa
  versione sarà pronta, redirezione del dominio sul nuovo deploy.

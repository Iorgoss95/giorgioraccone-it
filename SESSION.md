# Sessione — giorgioraccone.it

## 1. Punto di partenza

Progetto esistente: `~/GIORGIO/Giorgio-React-site` — esperimento React 18 (CRA) con
griglia di card glassmorphism. Decisione: archiviare e ricostruire da zero.

## 2. Analisi del piano iniziale (ChatGPT)

Piano "Industrial Sci-Fi Portfolio" su Next.js. Critiche emerse:

- contraddizione interna: dichiarava "cinematic minimal" ma proponeva HUD,
  telemetria, scan lines, monospace ovunque (cliché cyberpunk)
- 26 sezioni di piano = troppo "come", troppo poco "cosa"
- la `Selected Work` data per scontata, ma senza progetti showcaseable reali
- mancanza di un "perché" del sito (a chi serve?)

## 3. Decisioni di partenza

| Asse | Scelta iniziale | Note |
|---|---|---|
| Obiettivo | Personal brand / vetrina creativa | Non hiring, non freelance |
| Forma | **Multi-page archivio** | No scroll cinematico |
| Lingua | Italiano | |
| Stack | **Astro 5 + Tailwind 4 + MDX** | Niente Next.js, niente shadcn |
| Repo | Nuova cartella + nuovo repo GitHub | Vecchio progetto come backup |

## 4. Primo draft (poi superato)

- Mood: cinematic minimal puro
- Font: Geist Sans + Fraunces + Geist Mono
- Palette: nero + champagne (`#0a0a0a` + `#c8b18a`)
- 4 pagine: index, lavoro, scrittura, movimento

## 5. Feedback al primo draft

- 🔴 troppo minimal → arricchire contenuti con keyword recruiter
- 🔴 stanze WIP non vanno bene → niente "in costruzione"
- 🔴 `/scrittura` va eliminata (non sarà mai sviluppata)
- 🔴 troppo nero → introdurre un po' di colore

## 6. Riposizionamento via impeccable (2026-05-23)

Applicata la skill `impeccable` (pbakaus). Setup + `teach` flow:

- Generato `PRODUCT.md` con register=brand, utenti, anti-references, principi.
- Diagnosi: il primo draft cadeva nella lane reflex-reject di impeccable:
  **Editorial-typographic** (Fraunces italic + Geist Mono labels tracked +
  righe orizzontali + champagne). Klim-influenced, "AI made that" a vista.
  Inoltre Fraunces è in font-ban list.
- Riferimento nominato (impeccable richiede una reference reale prima della
  palette): **Archivio tipografico Olivetti / Pintori — modernismo italiano
  '60-70.** Geometrico, grafico, colore deciso, composizione asimmetrica,
  numeri come elemento grafico. Ingegneria del segno.

### Cambiamenti effettivi

| Asse | Prima | Dopo |
|---|---|---|
| Display | Fraunces Variable | **Bricolage Grotesque Variable** |
| Mono | Geist Mono Variable | rimosso (numeri tabulari via `font-feature-settings`) |
| Sans | Geist Variable | Geist Variable (mantenuto) |
| Sfondo | `#0a0a0a` (nero puro) | `#14110d` (bruno notte tinto) |
| Testo | `#e8e8e3` (off-white) | `#ece6dc` (avorio caldo) |
| Accent | `#c8b18a` (champagne) | `#d4a574` (ambra Pintori) |
| Mark | — | `#c5421f` (ruggine Olivetti, segno) |
| Pagine | 4 (index + 3 stanze) | **3** (index + 2 stanze) |

### Composizione

- Numeri grandi come elemento grafico (PageHeader, liste): numero della
  stanza in ruggine Olivetti, `clamp(5rem, 16vw, 11rem)`, come segno.
- Niente più label `MAIUSCOLO TRACKED-SPACED` come scaffolding ("Archivio ·
  MMXXVI", "Stanza 01"). Era AI scaffolding.
- Griglia 12-col esplicita per asimmetrie controllate (homepage: nome a
  sinistra, paragrafo a destra; stanze: numero + meta + contenuto).
- Footer rifatto: invito breve + link a underline, niente più micro-mono
  lowercase.

## 7. Stato attuale

Path: `~/GIORGIO/giorgioraccone-it`
GitHub: **da pushare (pubblico)**

### Struttura

```
PRODUCT.md                   → contesto strategico impeccable
SESSION.md                   → questo file
src/
  styles/global.css          → palette Pintori + Geist + Bricolage
  layouts/BaseLayout.astro   → ClientRouter + Footer, lang=it
  components/
    Footer.astro             → invito + link + coordinate
    PageHeader.astro         → numero stanza grande + titolo
  pages/
    index.astro              → 2 stanze, paragrafo con stack inline
    lavoro.astro             → 4 esperienze + stack tags + sezione strumenti
    movimento.astro          → 3 discipline con frequenza e dettaglio
```

### Build verificato

- 3 pagine statiche (697ms total build time)
- Classi custom `text-mark`, `text-rule`, `border-rule` generate
- Dev server: `npm run dev` → http://localhost:4321

## 8. Prossime azioni

1. Verifica visiva su browser (dev server)
2. Push su GitHub (repo pubblico)
3. Eventuale `impeccable document` per generare DESIGN.md da codice
4. CV PDF in `/public/cv.pdf`
5. Favicon e OG image coerenti col nuovo registro
6. Possibili rifiniture: tipografia su mobile, micro-interazioni focus

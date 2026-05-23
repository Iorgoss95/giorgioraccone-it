# Product

## Register

brand

## Users

Recruiter, lead frontend, founder, agenzie e persone in target che incontrano
Giorgio Raccone online — di solito da LinkedIn, dal CV o da una conversazione.
Vogliono capire in tre minuti chi è, cosa ha costruito, e se vale la pena
parlargli. Non sono qui per leggere un blog: stanno valutando.

Contesto secondario: persone non tecniche (amici, contatti professionali
diversi) che vogliono vedere "il sito di Giorgio".

## Product Purpose

Sito personale come **aggiornamento del vecchio giorgioraccone.it**. Il
vecchio sito era una single page con theme-switcher e tono playful; questo
ne è la versione 2026 — stesso spirito personale e caldo, espresso con la
maturità di un frontend engineer con qualche anno di mestiere in più.

Funziona come biglietto da visita esteso: home + due voci (Lavoro,
Movimento) + contatti. Il "perché" è personal brand, non hiring: emergere
senza vendere. Le scelte (cosa è incluso, cosa no, come è composto) sono
il messaggio.

Successo = un visitatore lo ricorda dopo aver chiuso la tab. Fallimento =
un altro portfolio dev "Vercel/Linear-clone" tra mille.

## Brand Personality

Tre parole concrete:

- **Personale** — voce in prima persona ("Sono Giorgio, costruisco
  interfacce"), non terza persona impersonale. Continuità col vecchio
  sito che diceva "I'm 27... passionate about web development".
- **Pulito** — non solo visivamente: anche letteralmente. Light theme,
  spazi ampi, gerarchia chiara.
- **Pop italiano** — un accento di colore vivace e moderno (viola
  elettrico, citazioni mint/lime dal vecchio sito), non sfumature
  sobrie da "AI editorial".

Voce: prima persona, frasi brevi, italiano corretto. Niente "About me",
niente "Let's connect", niente "We craft experiences".

## Anti-references

Cose che il sito NON deve assolutamente sembrare:

- **Agenzia creativa italiana cool** — Helvetica enorme, tanto bianco
  vuoto, cursori custom, scroll cinematici, "we craft experiences".
- **Template portfolio dev** — Inter + nero/grigio + griglia card +
  GitHub stats + "Selected Work". Vercel/Linear-clone.
- **Editorial-magazine AI-default sobrio** — Fraunces italic + mono
  labels tracked + champagne su nero. Una lane in cui un draft precedente
  era caduto, ed era troppo "AI made that".
- **Dark dashboard portfolio** — nero o bruno-notte ovunque, accenti
  ambra/oro, vibe "developer cool". Il sito è light, è una scelta.
- **HUD / cyberpunk / telemetria** — scan lines, monospace ovunque,
  glitch, terminale finto.
- **Cliché vintage Olivetti '60** — numeri stanza giganti, ruggine
  ovunque, vocabolario "stanza", "indice", "archivio". Un draft
  precedente ci era andato troppo vicino.

## Aesthetic lane (nominata)

**"Aggiornamento personale moderno italiano".** Light theme con un
accento pop deciso. Riferimenti operativi:

- **Vecchio sito giorgioraccone.it** (theme "white" finale): bianco +
  nero `#161616` + viola `#6e6ec9` + mint `#5be2d1` + Playfair Display.
  Il punto di partenza, da modernizzare.
- **impeccable.style**: light cream, display serif (Cormorant /
  Playfair), body Instrument Sans, accent saturato (magenta nel loro
  caso, viola nel nostro), sezioni numerate "01 — Nome".
- **FLOS / Kartell / Apple-clarity**: chiarezza gerarchica, spazi
  ampi, proporzioni studiate, materialità calda (mai bianco clinico).

Il sito è la versione 2026 dello stesso ragazzo che nel 2020 ha fatto
giorgioraccone.it con Fredoka One e theme-switcher: ne eredita il calore
e il colore, lascia perdere il playful esagerato.

## Design Principles

1. **Light, e davvero light.** Il fondo è crema caldo, non nero, non
   bruno-notte. La pulizia è anche letterale, non solo visiva.
2. **Un accento pop, deciso.** Il viola `#5b41d5` porta voce. Citazioni
   mint/lime/coral del vecchio sito appaiono di rado per dare colore.
3. **Voce in prima persona.** "Sono Giorgio", non "Giorgio Raccone è
   un frontend engineer". Il sito parla con la sua voce, non con la
   biografia.
4. **Aggiornamento, non rottura.** Tutto può evolvere ma il filo col
   vecchio sito deve essere visibile: stessi colori-citazione, stesso
   font display (Playfair), stessa città, stesso ragazzo.
5. **Densità misurata.** Lo stack tecnologico è in chiaro (keyword
   recruiter), il lavoro è raccontato, ma con respiro generoso.

## Accessibility & Inclusion

- WCAG AA come baseline. Contrasto testo (ink) su fondo (bg) ≥ 4.5:1;
  testo accent (viola) su fondo ≥ 4.5:1; testo bianco su accent (viola)
  ≥ 4.5:1. Coral/mint usati solo come decorazione o testo grande, non
  come unico veicolo informativo.
- `prefers-reduced-motion` rispettato: transizioni neutralizzate a 0.01ms.
- Navigazione tastiera completa, focus visibile (outline viola 2px,
  offset 4px).
- Italiano lingua principale (`lang="it"`).
- Niente testo come immagine, niente font che bloccano il rendering.

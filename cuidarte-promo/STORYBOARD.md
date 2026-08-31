---
format: 1920x1080
duration: 20s
message: "Todo el cuidado de tus adultos mayores, en un panel en tiempo real"
arc: Feature-Benefit Cascade (compressed) — hook → panorama → proof → brand
audience: "Organizaciones que gestionan el cuidado de personas mayores (obras sociales, prestadores, municipios)"
mode: autonomous
music: warm hopeful understated corporate-tech underscore, soft piano and pad, no percussion spikes
---

## Video direction

Narrated (Spanish VO, calm warm delivery) over a soft music bed. Each on-screen
piece reveals **on its spoken cue** — never all at t=0, never front-loaded then
frozen. Every frame ends on a still hold.

- **palette system** (from `frame.md`): ground is `bg` pale-cyan `#e9f4f6` on
  every frame. `primary` teal `#006572` carries all accent — eyebrows, key
  numerals, the count-up digits, the wordmark, the F1 accent rule. `text`
  near-black `#003f44` is every headline; `text-muted` `#5a6b6e` is secondary
  labels and the closing URL. Content cards are solid white (`card-bg #ffffff`)
  with the product's soft shadow + 10px radius. `brand-green` mint `#a1e298` is
  rationed to exactly two places — the F2 positive delta chip and the F4 closing
  underline — never a headline, never a card fill. Alert-severity chips use the
  product's own colors (`#ff6c6c` crítica / `#f3973c` alta / `#f2e495` media) and
  appear nowhere else.
- **typography**: display and body are both Gantari. Headlines Gantari 700,
  tracking −0.02em, near-black. Eyebrows Gantari 600, uppercase, 0.08em, teal.
  Numerals teal 700. Labels / URL Gantari 400 muted. Reference by role only.
- **motion grammar + reveal model**: long-tail decel, `power3` default — smooth
  over bouncy. No `back.out` / `bounce.out` / `elastic.out`; the only spring is
  one deliberate long-tail spring-pop on the F4 wordmark. At each frame's t=0
  only what the VO is saying then is on screen; every further line / card / row
  reveals as the VO names it, weighted across the shot. Within-frame line and
  card swaps are velocity-matched, not hard slideshow cuts. During a hold: at
  most a low-amplitude jitter on the hero — no breathing, no camera drift, no
  back-half pan/push.
- **rhythm / held-frame allocation**: F1 and F4 are the punchy bookends. F2 is
  the fullest frame (cards cascading + count-up, one reveal per VO item). F3
  lands its payoff line then holds. Every frame closes held; F4 holds dead-still
  to the render end.
- **negative list**: no nav bars, footers, scrollbars, real cursors, or browser
  chrome; no floating bokeh or purple-blue "AI" gradients; no shadow-heavy
  multi-color dashboard clutter; no bouncy overshoot (save the one F4 spring);
  no lazy breathing or back-half pan/push (slideshow + screensaver both
  forbidden); mint green never on a headline or as a fill; keep the bottom ~17%
  clear (caption band reserved even though captions are off).

## Frame 1 — Gancho

- scene: Tipografía cinética sobre fondo celeste — "Miles de adultos mayores." salta beat a beat y resuelve en "Un solo panel."
- voiceover: "Miles de adultos mayores. Un solo panel para cuidarlos a todos."
- duration: 5.43s
- transition_in: cut
- status: animated
- src: compositions/frames/01-gancho.html
- type: hook
- persuasion: Rule of three + Negative contrast (dispersión → unidad)
- beat: tensión → claridad
- blueprint: kinetic-type-beats (Adapt)
- asset_candidates:
- focal: — (type + CSS only)
- roles: —
- sfx: none

Adapt: keep the beat-slam signature (short phrases on a shared percussive grid resolving on a locked finale); two beats, cued to the two VO clauses.
Scene 1 (0.0–2.6s): pale-cyan field with a faint teal 3×3 dot grid midground; as the VO says "Miles de adultos mayores." line 1 enters centered, upper-third, via **per-word staggered reveal** (`dynamic-content-sequencing`) on a smooth long-tail settle (`power3`) — near-black Gantari h2, Centered ~60% width. Holds through the VO's pause.
Scene 2 (2.6–4.4s): on "Un solo panel para cuidarlos a todos." line 1 lifts a little and dims to muted; line 2 "Un solo panel." enters beneath it as a **discrete line swap** (`dynamic-content-sequencing`) — teal Gantari h1 700, now the dominant element (≈1.5:1 size + color contrast). Centered stack.
Scene 3 (4.4–5.43s): a 60×4 teal accent rule **wipes in** left-to-right under line 2 (`dynamic-content-sequencing`); the two-line lockup holds still — a low-amplitude jitter at most. No drift.

narrativeRole: Abre en frío con la promesa. El contraste "miles / uno" crea la tensión que todo lo demás resuelve.
keyMessage: Una población entera de adultos mayores, gestionada desde un solo lugar.

## Frame 2 — Panorama en vivo

- scene: Sobre fondo celeste, tres tarjetas blancas (sombra suave, radio 10px) se ensamblan en cascada — "Adultos mayores activos 3.273" con chip verde "▲ 12%", "Edad promedio 71", y un donut de rango etáreo (65-74 / 75-84 / +85). Eyebrow teal "MI POBLACIÓN · EN TIEMPO REAL". El 3.273 hace count-up.
- voiceover: "Tu población en vivo: quién está activo, su edad, cómo se distribuye."
- duration: 5.59s
- transition_in: zoom-through
- status: animated
- src: compositions/frames/02-panorama.html
- type: feature_showcase
- persuasion: Show-don't-tell proof + Statistical proof
- beat: confianza + control
- blueprint: dataviz-countup (Adapt)
- asset_candidates:
- focal: — (UI vignette rebuilt in HTML/CSS from MiPoblacion.jsx: white metric cards + recharts-style donut)
- roles: —
- sfx: none

Adapt: keep the count-up-hero signature (one metric counts up as the shot's spine); drop the camera push-through — a locked stage where white cards self-assemble around the counting stat, one card per spoken item (grid-card-assemble cascade borrowed for the card reveal).
Scene 1 (0.0–1.6s): pale-cyan ground, faint dot grid; on "Tu población en vivo:" the teal eyebrow "MI POBLACIÓN · EN TIEMPO REAL" reveals upper-left (`dynamic-content-sequencing`) and the primary white card "Adultos mayores activos" seats left-of-centre (~40% width) with its number field still empty — **Asymmetric 60/40**, card is the foreground layer, soft shadow the third depth layer.
Scene 2 (1.6–3.0s): on "quién está activo" the primary card's value **counts 0→3.273** (`counting-dynamic-scale`, teal Gantari 700) on a heavy long-tail ease; as it settles, the mint-green "▲ 12%" delta chip **spring-pops** beside it (`spring-pop-entrance`, smooth settle).
Scene 3 (3.0–4.2s): on "su edad" the secondary white card "Edad promedio 71" (teal numeral) reveals to the right, **expanding outward from the cluster centre** (`center-outward-expansion`).
Scene 4 (4.2–5.59s): on "cómo se distribuye" the compact **donut** card "Rango etáreo" reveals below it — three arcs draw in (deep-teal `#003f44` / teal `#006572` / mint `#a1e298`; labels 65-74 · 75-84 · +85). All three cards resolved in a 60/40 cluster; **hold the read**, still.

narrativeRole: Muestra el producto trabajando: quién está activo, la edad de la población, cómo se distribuye. Reconstruido en HTML desde el design system real.
keyMessage: El estado de toda la población, de un vistazo y al día.

## Frame 3 — Alertas que exigen acción

- scene: Tres filas de alerta entran deslizándose desde la izquierda, cada una con su chip de severidad — "Caída reportada" (chip rojo Crítica), "Internación reciente" (chip naranja Alta), "Sin seguimiento" (chip amarillo Media). Overline teal "ALERTAS"; abajo aterriza la línea "Actuá antes de que escale."
- voiceover: "Una caída, una internación, un seguimiento pendiente. El panel te avisa antes de que escale."
- duration: 7.03s
- transition_in: push-slide LEFT
- status: animated
- src: compositions/frames/03-alertas.html
- type: benefit_highlight
- persuasion: Pain agitation + Risk reversal (ves el riesgo antes de que sea urgencia)
- beat: urgencia → tranquilidad
- blueprint: grid-card-assemble (Reproduce)
- asset_candidates:
- focal: — (UI vignette rebuilt from Alertas.jsx severity chips)
- roles: —
- sfx: none

Reproduce: N rows self-assemble in a staggered cascade into a vertical list, one row per spoken item; the payoff line lands on the final clause.
Scene 1 (0.0–1.9s): pale-cyan ground, dot grid; teal eyebrow "ALERTAS" reveals upper-left; on "Una caída," row 1 "Caída reportada" **slides in from the left** (`viewport-change`-style lateral row entry, `power3`) with its red "Crítica" chip (`#ff6c6c`, white text) **spring-popping** at the right edge — **Full-width strip** list, rows in the foreground.
Scene 2 (1.9–3.2s): on "una internación," row 2 "Internación reciente" slides in with its orange "Alta" chip (`#f3973c`, white text); chip spring-pops as the row settles.
Scene 3 (3.2–4.5s): on "un seguimiento pendiente." row 3 "Sin seguimiento" slides in with its yellow "Media" chip (`#f2e495`, teal text).
Scene 4 (4.5–7.03s): on "El panel te avisa antes de que escale." the payoff line "Actuá antes de que escale." reveals centred below the list via **per-word staggered reveal** (`dynamic-content-sequencing`), near-black Gantari h2 with the verb "Actuá" set teal 700; frame holds still — low-amplitude jitter only.

narrativeRole: El valor emocional — el panel no solo informa, avisa a tiempo. Reconstruido desde Alertas.jsx.
keyMessage: Las señales críticas llegan antes de que se conviertan en emergencia.

## Frame 4 — Marca

- scene: El wordmark "CuidarteIA" en teal entra con spring desde el centro sobre fondo celeste; una línea verde menta se traza debajo; luego aparece "cuidarte-dashboard.netlify.app" en gris bajo el nombre.
- voiceover: "CuidarteIA."
- duration: 3.2s
- transition_in: zoom-through
- status: animated
- src: compositions/frames/04-marca.html
- type: branding
- persuasion: Authority / recall (lockup limpio, sin ruido)
- beat: inevitabilidad
- blueprint: logo-assemble-lockup (Adapt)
- asset_candidates:
- focal: — (type + CSS rule only)
- roles: —
- sfx: none

Adapt: keep the "mark comes to exist → resolves into a centred lockup extended to a URL" signature; the wordmark is type (no SVG file), spring-blooming whole from zero on a cleared stage as the VO says the name. (Frame held at 3.2s — past the 1.38s VO — so the URL reads and the music resolves.)
Scene 1 (0.0–1.0s): pale-cyan field clears; on "CuidarteIA." the wordmark **spring-pops from scale-0** dead-centre (`spring-pop-entrance` — the one deliberate spring, still a long-tail settle), teal Gantari 800 — Centered, ~55% width, single hero.
Scene 2 (1.0–1.7s): a mint-green rule **draws itself** left-to-right under the wordmark (`svg-path-draw`, `brand-green`).
Scene 3 (1.7–3.2s): "cuidarte-dashboard.netlify.app" **fades up** in muted `#5a6b6e` beneath the rule on a simple opacity settle (`power3`); the lockup then holds dead-still to the render end (final frame — its exit is the cut). Low-amplitude jitter at most.

narrativeRole: Cierre. Fija el nombre y a dónde ir.
keyMessage: CuidarteIA — cuidarte-dashboard.netlify.app

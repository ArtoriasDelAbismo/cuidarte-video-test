# Asset inventory

**No assets were captured from the live URL.** The headless-browser capture path is
unavailable in this environment (no zip archiver for `chrome-headless-shell`; the
pre-installed Chromium cannot launch — missing `libnspr4.so` / `libnss3.so` /
`libasound.so.2`; no `sudo`). `capture/BLOCKED.md` was removed because the blocker
is the sandbox, not the site.

The product's real source lives in this repository
(`src/components/{MiPoblacion,Estado,Servicios,Prestadores,Alertas}.jsx` + co-located
CSS), so brand tokens, copy and layout in `tokens.json` / `visible-text.txt` are
authoritative, not invented.

## Assets to build (no external files)

This is a **"sell it" promo**, not a site tour — screens are supporting material.
The video will render its own on-brand UI vignettes in HTML from the real design
system rather than compositing screenshots:

- `ui-poblacion` — "Mi población" stat cluster: *Adultos mayores activos 3.273
  (+12%)*, *Nuevos ingresos 1.427 (+5%)*, *Edad promedio 71*, donut de rango etáreo.
  Rebuilt from `MiPoblacion.jsx` (recharts donut + metric cards).
- `ui-alertas` — "Alertas" list: cuatro tarjetas con chips de severidad
  (Crítica #ff6c6c / Alta #f3973c / Media #f2e495). From `Alertas.jsx`.
- `ui-estado` — "Estado" cards: Estables 2.872 · Con alertas 1.004 · Seguimiento
  intensivo 532 · Sin contacto 125. From `Estado.jsx`.
- `logo-cuidarte` — "CuidarteIA" wordmark, teal `#006572`, Gantari 800. Text-based
  sting for the close (no SVG file available).

## Palette (from source)

teal `#006572` · deep teal `#003f44` · mint `#a1e298` · pale cyan `#c6feff` ·
canvas `#e9f4f6` · white `#fff` · gray `#6c6c6c` · yellow `#f2e495` ·
orange `#f3973c` · red `#ff6c6c`. Display + body font: **Gantari**.

# Can my installer self-certify? — CPS Checker

A self-assessment tool for users wondering whether their installer can certify their own work under a **Competent Person Scheme (CPS)** — or whether they still need to involve Building Control.

🌐 **Live:** https://cowballwong.github.io/uk-cps-checker/

## What it does

Walks the user through a short decision tree:

1. **Work category** — one of 8 (Windows / Gas / Electrical / Microgeneration / Air-Con / Solid Fuel / Oil / Plumbing)
2. **Building type** — Dwelling / Office / Mixed / HRB / Listed
3. **Follow-up questions** specific to the category (e.g. like-for-like vs new install for gas; PV / HP / Biomass + size threshold for MCS)
4. **Verdict** — Green (CPS self-cert sufficient), Amber (CPS + Building Control both needed), or Red (Building Control only); plus the relevant scheme name + URL, documentation to keep, regulatory citations, and HRB / Listed / F-Gas caveats.

## Tech

- Single `index.html` — vanilla HTML + CSS + JS, no framework, no CDN
- LocalStorage to persist the in-progress check
- Print-friendly result page
- Mobile-first, accessible, no tracking

## Source references

- Building Act 1984 — Sch 1 ¶ 4A (CPS-enabling power)
- Building Regulations 2010 — Regs 20, 20A; Schedule 3 (current schemes)
- BSA 2022 + Building (Higher-Risk Buildings) (England) Regs 2023
- Approved Documents A, B, G, H, J, L, M, P, Q, S
- Scheme references: FENSA, CERTASS, Gas Safe, NICEIC / NAPIT / ELECSA / BESCA / Stroma, HETAS, OFTEC, MCS, APHC / CIPHE, REFCOM

## Licence

MIT — see [LICENSE](LICENSE).

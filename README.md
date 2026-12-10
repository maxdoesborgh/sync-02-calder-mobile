# Level 03 — SYNC // 02 The Calder Mobile

**Project:** Night of the Nerds 2027 — *Level 03: SYNC* (Fontys HBO-ICT S4)  
**Ontwerper & Architect:** Max Doesborgh  
**Live Demo (HTTPS):** [https://maxdoesborgh.github.io/sync-02-calder-mobile/](https://maxdoesborgh.github.io/sync-02-calder-mobile/)

## Overzicht
Digitale kinetische balans-sculptuur (Alexander Calder / Dieter Rams) gekoppeld aan een 128 BPM Hypnotic Deep Techno engine (sub-pulse, stereo-gepande houten kliks, F-mineur drieklanken en een zuivere 43.65 Hz resonantietoon).

## Besturing & Co-op Regel ("Niemand kan alleen verder")
- **Speler 1 (Impulse):** `W, A, S, D` of PlayStation D-pad (`Pad 0`) voor veer-impulsen
- **Speler 2 (Equilibrium & Damping):** `I, J, K, L` + `Pijltjestoetsen` of analoge thumbsticks (`Pad 1` / Split-Pad) voor fulcrum en demping

Zodra beide spelers samenwerken en `state.syncFactor >= 0.80` bereikt wordt, activeert de functionele cyaan-lock (`#00F0FF`) en verschijnt `LEVEL 04 UNLOCKED // KEY: 8492`.

## Technische Architectuur
- **100% Web-Native & Zero-Install:** Single-file HTML/CSS/JS voor Google Chrome
- **Audio Engine:** Web Audio API via Tone.js `14.8.49`
- **Design System:** Zwitsers minimalisme (`#08090A`, `1px solid #1E222B`, `#F4F4F5`, `#71717A`, `#00F0FF`)

# Physiology demos

Single-file interactive demos for teaching veterinary physiology (Rowan University Shreiber School of Veterinary Medicine). Each demo is one self-contained HTML file: open it in a browser, or serve the repo with GitHub Pages.

| Demo | File | Lecture |
| --- | --- | --- |
| Same air, less pressure: altitude, P_B, P_IO2, P_AO2 | `altitude.html` | Pulmonary 01, Overview |
| The first part of every breath is wasted: V_E, V_A, V_D/V_T, PaCO2 | `deadspace.html` | Pulmonary 01, Overview |
| Restrictive shrinks the lung, obstructive traps air: lung volumes and capacities | `lungvolumes.html` | Pulmonary 01, Overview |
| Without surfactant, small alveoli empty into big ones | `surfactant.html` | Pulmonary 02, Pressure–volume |
| Air flows in because the chest pulls: Ppl, PA, PL | `pressures.html` | Pulmonary 02, Pressure–volume |
| Halve the radius, multiply resistance by 16 | `resistance.html` | Pulmonary 02, Pressure–volume |
| FRC is the oxygen tank between breaths | `apnea.html` | Pulmonary 01, Overview |
| Ride a boat through the nephron (game) | `nephron/` | Renal |
| Red Cell Run (game) | `red-cell/` | Pulmonary |
| Dust Runner (game) | `dust-runner/` | Pulmonary |
| Mind the Gap (game) | `mind-the-gap/` | Pulmonary |
| Wasted Breath (game) | `wasted-breath/` | Pulmonary |
| Acid Test (game) | `acid-test/` | Acid-base |
| Gut Check (game) | `gut-check/` | GI epithelial transport |
| Worth Its Salt (game) | `worth-its-salt/` | Renal tubular transport |
| Run the Rumen (game) | `rumen/` | GI |

## Hosting

Settings → Pages → Deploy from branch → `main` / root. Demos then live at `https://<user>.github.io/physiology-demos/<file>.html`.

## Sources

- Barometric pressure: West JB. Prediction of barometric pressures at high altitudes with the use of model atmospheres. J Appl Physiol 1996;81:1850–4.
- Water vapor pressure: Antoine equation for water.
- Dead space fractions (dog ~33%, cattle/horses 50–75%): Cunningham's Textbook of Veterinary Physiology, 6th ed., Ch. 45.

## License and contact

- Code: MIT License, see `LICENSE`.
- Teaching content (cases, wording, diagrams, artwork): CC BY 4.0, see `LICENSE-CONTENT.md`. Use it in your own course, adapt it, and give credit.
- Parts made by other people keep their own licenses: see `CREDITS.md`.

Jonathan M. Berman, PhD. Reach me at bermanj@rowan.edu.

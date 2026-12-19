# LED Wall Calculator

Free, no-login LED wall calculator for AV and live-event professionals, built and maintained by **Sayyed Mozzam** (Video Operator / LED Wall Operator, Dubai).

**Live app:** https://led-wall-calculator-by-sayyedmozzam.base44.app

## Why this exists

On site, an LED operator has minutes to answer: how big is the wall, what resolution do I feed it, how much power does it draw, how heavy is it, and how many data ports and cables do I need? Getting any of those wrong costs show time. This calculator answers all of them from the panel spec and wall size, in one screen, with no account and no install.

## What it calculates

- Screen size (width × height, metres) and total area
- Resolution in pixels, from pixel pitch and panel size
- Panel / cabinet count
- Maximum and average power (kW)
- Current draw for single-phase and three-phase supply (amps)
- Total weight (kg)
- Data ports and cable counts

Common pixel pitches such as P2.6 are supported, with editable panel size, power and weight values so the same tool works for other cabinets.

## Worked example

P2.6 wall, 10 × 6 panels of 500 × 500 mm, 160 W max / 55 W average per panel, 7.5 kg per panel, 220 V:

| Result | Value |
|---|---|
| Screen size | 5.00 × 3.00 m |
| Resolution | 1920 × 1152 px |
| Panels | 60 |
| Max power | 9.60 kW |
| Current, three-phase | 25.2 A |
| Current, single-phase | 43.6 A |
| Average power | 3.30 kW |
| Weight | 450 kg |
| Data ports | 4 |

## Use it

- **Online:** open the live app above. It opens straight into the calculator, no login.
- **Offline / from source:** open `index.html` in any browser. No build step, no dependencies.

## Maintainer

Sayyed Mozzam — Video Operator / LED Wall Operator working in live events in Dubai, UAE (Resolume Arena/Wire, Dataton WATCHOUT, Millumin). This tool comes from real show work: the calculations are the ones needed before rigging and powering a wall.

## Contributing

Issues and pull requests are welcome, especially:

- Panel presets for other cabinets and pixel pitches
- Corrections to power, weight or data-port assumptions, with the source spec
- Translations and usability fixes for on-site use

Please include the panel model and spec sheet values when proposing a preset, so numbers stay verifiable.

## Roadmap

- More cabinet presets
- Saved project configurations
- Printable / shareable calculation summary for clients and crew

## License

MIT — see [LICENSE](LICENSE).

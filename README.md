# GeoGround Pro

**An open geotechnical engineering workspace for soil mechanics and rock mechanics.**

GeoGround Pro brings common preliminary soil and rock mechanics workflows into one interface. The current prototype is a single-page HTML application with 12 calculation modules and a print-ready combined report.

> **Project status: prototype / validation required.**
> The presence of a calculation in this application does not mean that it has been independently verified for design use. Do not use outputs as the sole basis for construction, foundation design, slope design, support selection, or other safety-critical decisions.

## Live site

Try the current build in your browser: <https://bashir1991.github.io/GeoGround-Pro/>

The live site is published with GitHub Pages from `index.html` on `main` (see [`.github/workflows/pages.yml`](.github/workflows/pages.yml)). The prototype copy in `prototype/` is kept identical to `index.html`.

## Current prototype

The original v3 HTML prototype is preserved in [`prototype/GeoGround-Pro-v3.html`](prototype/GeoGround-Pro-v3.html).

The prototype includes:
- USCS and AASHTO soil classification
- Soil phase relationships
- Compaction control
- Effective stress
- Bearing capacity
- Seepage and permeability
- RQD assessment
- RMR classification
- Q-System
- GSI / Hoek–Brown
- Point Load Index
- Rock slope screening
- Combined printable report

## Project goals

1. Make useful preliminary geotechnical calculations accessible.
2. Explain inputs, equations, assumptions, units, and limitations.
3. Build a transparent, testable calculation library.
4. Invite review and contributions from geotechnical engineers, rock mechanics specialists, educators, and developers.

## Important engineering notice

GeoGround Pro is an educational and preliminary calculation aid. It is not a substitute for site investigation, engineering judgement, applicable standards, independent checking, or approval by a qualified professional.

Before relying on any module:
- Confirm the selected method and standard edition.
- Check every input, unit, assumption, and boundary condition.
- Compare results with published worked examples or independently verified calculations.
- Obtain review by a qualified engineer.
- Follow local laws, codes, and project requirements.

Some modules are screening tools. In particular, rock slope screening must not be interpreted as a complete kinematic or numerical stability analysis.

## Roadmap

See [`ROADMAP.md`](ROADMAP.md) for the proposed development sequence and [`VALIDATION_MATRIX.md`](VALIDATION_MATRIX.md) for the engineering verification plan.

## How to run the prototype

1. Download or clone this repository.
2. Open `prototype/GeoGround-Pro-v3.html` in a modern web browser.
3. No build step is required for this prototype.

The prototype loads Google Fonts from an external service when an internet connection is available. The project should remove or document external runtime dependencies before a stable release.

## How to contribute

Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) before submitting code, calculations, documentation, or translations.

For calculation changes, include:
- the method and reference;
- units and sign conventions;
- assumptions and valid input ranges;
- at least one independently checked test case;
- boundary and invalid-input tests.

## Support the project

GeoGround Pro is intended to remain free to use. If you find it useful, you may support future development through an optional donation link when an official payment method is available.

Donations are voluntary. Core calculation access must not depend on a donation.

## License

The project is planned for release under the Apache License 2.0. See [`LICENSE`](LICENSE).

Before publishing, the project owner must confirm that they own or have permission to publish all included code, text, graphics, and other assets. Third-party dependencies retain their own licenses.

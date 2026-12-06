# KFE-120: Neutron Source-Term and Spectrum Characterization of the Hyperion Breeder as an Isotope Driver

- **Paper:** [10.5281/zenodo.24613594](https://doi.org/10.5281/zenodo.24613594)
- **Author:** P. I. Ford, Kronos Fusion Energy ([ORCID 0000-0003-0395-1752](https://orcid.org/0000-0003-0395-1752))
- **Published:** 3 December 2026
- **Collection:** Kronos Fusion Energy, Dec 2026 Edition ([10.5281/zenodo.24852053](https://doi.org/10.5281/zenodo.24852053))
- **Code:** [kronos-ml](https://github.com/KronosFE/kronos-ml), the KODEX code family
- **Licenses:** code Apache-2.0; data, figures and text CC-BY-4.0

## Abstract

> A neutron source is defined as much by the energy of its neutrons as by their number. This original record characterizes the Hyperion breeder, a compact spherical tokamak, as a 14.1 MeV DT neutron source for isotope production, on established public physics. At the public canon design point it runs a fusion power of 85.04 MW at a gain of 3.076 and a plasma current of 9.66 MA; deuterium to tritium fusion releases 17.59 MeV as a 3.5 MeV alpha and a 14.1 MeV neutron, so about 0.800 of the fusion power (67.79 MW) leaves as fast neutrons, a source term of order 3e19 neutrons per second that follows directly from the public fusion power. The birth line at 14.1 MeV is Doppler-broadened by the ion thermal motion to a full width at half maximum of about 177 times the square root of the ion temperature in keV (Brysk 1973). In the vessel that single birth line becomes a full spectrum: a sharp 14 MeV peak on an inelastic and elastic shoulder, a one over E slowing-down tail, and a position-dependent thermal component. That spectrum is what lets the source drive isotope-production reactions a reactor cannot: the high-threshold (n,2n) and (n,3n) channels, with thresholds of about 8 to 15 MeV, open only on the DT line, while moderated positions recover the thermal field that radiative capture wants, so the irradiation position tailors the available spectrum. Thresholds and cross sections are cited to ENDF/B-VIII.0, the IRDFF-II dosimetry library and the FENDL fusion library. The in-vessel spectra, birth-line widths and position trend are representative shapes from public transport physics, clearly labelled as such, not measured Kronos flux. The breeder (Hyperion) has a fuel mission and makes no net-electricity claim; it is treated strictly as a neutron source. Public baseline only: no financial, supply-chain, or intellectual-property content.

## What is in this repository

| Path | Contents |
|---|---|
| [`neutron-source-term-and-spectrum-characterization-of-the.pdf`](neutron-source-term-and-spectrum-characterization-of-the.pdf) | The paper, print-clean PDF |
| [`neutron-source-term-and-spectrum-characterization-of-the.html`](neutron-source-term-and-spectrum-characterization-of-the.html) | The paper as a self-contained web page ([read it online](https://kronosfe.github.io/Publications/KFE-120%20%E2%80%94%20neutron-source-term-and-spectrum-characterization/neutron-source-term-and-spectrum-characterization-of-the.html)) |
| [`KFE-120_package/`](KFE-120_package) | The data and code package: `data/`, `inputs/`, `scripts/`, `figures/`, a README, reproduction notes, provenance, data dictionary and SHA-256 checksums |
| `KFE-120_share.png` | Share image |
| `CITATION.cff` | Citation metadata (GitHub: Cite this repository) |
| `LICENSE` | Apache License 2.0 for the code; data, figures and text are CC-BY-4.0 ([`KFE-120_LICENSE-DATA`](KFE-120_package/KFE-120_LICENSE-DATA)) |

## Reproduce

```bash
cd KFE-120_package
sh KFE-120_verify.sh       # check every file against its SHA-256 checksum
sh KFE-120_reproduce.sh    # regenerate the figures from data/ and re-run the public-canon check
```

Environment, dependencies and expected outputs: [`KFE-120_REPRODUCE.md`](KFE-120_package/KFE-120_REPRODUCE.md).
Provenance and validation: [`KFE-120_PROVENANCE.md`](KFE-120_package/KFE-120_PROVENANCE.md).
Field definitions: [`KFE-120_DATA_DICTIONARY.md`](KFE-120_package/KFE-120_DATA_DICTIONARY.md).

## Cite

Ford, P. I. (2026). *Neutron Source-Term and Spectrum Characterization of the Hyperion Breeder as an Isotope Driver*. Kronos Fusion Energy, Dec 2026 Edition. https://doi.org/10.5281/zenodo.24613594

## More from the edition

The other papers are in [KronosFE/Publications](https://github.com/KronosFE/Publications) and at
[kronosfusionenergy.com/publications](https://www.kronosfusionenergy.com/publications).
Kronos Fusion Energy is a family-owned American company; public enquiries go through
[kronosfusionenergy.com/contact](https://www.kronosfusionenergy.com/contact).

# A temperate sub-Neptune candidate at the inner edge of the habitable zone of a red dwarf in a wide pair

**Ori Shabtay**, independent researcher. Version 1.1.

Archived on Zenodo: [doi.org/10.5281/zenodo.25833510](https://doi.org/10.5281/zenodo.25833510), which always leads to the newest version.

**Names:** TIC 233744552 is the star. TIC 233744552.01 is the candidate that orbits it. The ending .01 is our own label, not an official number.

Result of an independent search of public TESS images. **TIC 233744552.01 is a candidate. It is not a confirmed or validated planet, because no mass has been measured and no second telescope has seen the dip.** This record has not been peer reviewed.

![28 transits laid on each other](figures/fig1-transit.png)

| | TIC 233744552.01 |
|---|---|
| Period | 33.52276 ± 0.00017 days |
| Mid-transit (BJD, TDB) | 2459679.6810 ± 0.0036 |
| Length of a transit | 3.42 ± 0.12 hours |
| Radius | 2.55 ± 0.13 Earth |
| Distance from the star | 0.151 ± 0.002 au |
| Light received | 1.00 ± 0.11 of the Earth's |
| Equilibrium temperature | 278 ± 8 K (no reflection) |
| Data | 28 transits in 38 TESS sectors, 2019 to 2024 |

The star, TIC 233744552, is a red dwarf 118 parsecs away. A smaller red dwarf (TIC 233744553), 8.1 arcseconds away on the sky, has the same distance and motion, so the two form a wide pair at least 950 au apart.

## What it may be

Its orbit, size and light resemble those of K2-18 b. A size of 2.5 Earth radii fits a world rich in water, and it fits a small Neptune with a thick layer of gas. Without a mass the two cannot be told apart. A liquid ocean at the surface is thought possible up to about this size ([Madhusudhan et al. 2021](https://arxiv.org/abs/2108.10888)), but at this light it may be too warm for one: a [later study](https://arxiv.org/abs/2504.12030) argues this for K2-18 b. The candidate lies in the optimistic habitable zone, and right at the inner edge of the conservative one.

## What was tested

- The signal comes back with separate programs, in light curves of another team (QLP), in each half and in each season of the data, and without its strongest transit.
- 48 of 48 artificial planets of this size planted in the star's data were found.
- Noise: we cut the signal out and searched 2,000 noise versions of the star's own data. None gave a signal as strong as this one with more than 8 transits (this one has 28). In 1,000 runs with shuffled half-day blocks the strongest was 7.8, against 10.4 for the signal. In 1,000 runs with sectors turned in time it was 7.1, against 9.8 on that scale. So the chance per search is below about 0.3 % in each test. This does not count how many stars were searched.
- The companion star: in the TESS images it is excluded narrowly by our rule (9.6, with the limit at 9), and none of 120 dips planted on it looks like the real one. But a separate fit at its position gives a loss of 5 ± 1 %, about what it would need, so TESS alone is not a safe proof. ZTF sees no loss of its light at the predicted times (-1.3 ± 1.5 %, where 4.9 % would be needed), but most of that rests on one night. ATLAS, read by a rule fixed before the data arrived ([atlas-test-rule.md](atlas-test-rule.md)), gives no verdict: only 2 of its 3,533 usable images fall in a transit, and the loss of 5.6 ± 8.8 % fits both zero and the 4.9 % needed.
- Sharp images from Subaru and CFHT show no other star bright enough outside the glare of the star.
- Chance of a false planet (TRICERATOPS): 0.4 % on average, 0.03 to 1.1 % in six runs, assuming that the dip is real.

## Main doubts

- **Only TESS has seen the dip.** A telescope on the ground with sharp images could show in one night which of the two stars dims.
- A very faint star closer than about 3.5 arcseconds is not excluded.
- **Two tests pass by the rule we fixed before running the noise searches, but not by our earlier, general wording**, which had no limit on the number of transits.
  - Light curve upside down: a pair of events 690 days apart is stronger (16.0) than the signal. The program does not call it a planet. By the earlier wording this is a fail, and a fail there would rule out the word "candidate".
  - Noise: signals with only a few transits reach the same strength in 11 of 1,000 shuffled runs and 20 of 1,000 turned runs (1.1 and 2.0 %). By the earlier wording this is undecided. The program accepted one of them as a planet candidate: 3 transits, 412 days apart, strength 10.9. The fixed rule allowed one. For the turned runs only the strength was recorded, not the program's verdict.
- The depth agrees only moderately from sector to sector (chance 7 %).
- The mass is unknown. Gaia only says that it is below about 78 Jupiters.

## What is new

To our knowledge this is the first report of this signal. We found none in the lists of NASA and ExoFOP, in 40 tables of Gaia DR4, on arXiv, or in the public lists of other independent searches. A search of Zenodo for the star's number, made by hand on 31 December 2026, found no record; it may not read inside attached files. The last search was made on 31 December 2026.

## Next transits (UTC, about ± 15 minutes)

17 January 2027 08:44 · 19 February 21:17 · 25 March 09:49 · 27 April 22:22 · 31 May 10:54

## Files

All files of this list are in this branch. Other candidates: [front page](../../tree/main).

| File | Content |
|---|---|
| `candidate.csv` | All values with their errors |
| `light-curves/TIC233744552-30min.csv` | The TESS light curve used in the fit, in 30-minute steps |
| `light-curves/TIC233744552-10min.csv` | The same star in 10-minute steps, from sector 40 on |
| `tests/TESTS.md` | Every test with its result, also the failed and undecided ones |
| `tests/*.csv` | The 28 single transits, the 2,000 noise searches, the 48 planted planets and the 13 neighbouring stars |
| `tests/atlas-result.md` | The ATLAS test of the companion and its result |
| `fits/fit-TIC233744552.json` | Result of the transit fit. Three numbers are the 16th, 50th and 84th percentile |
| `figures/` | The figure above |
| `id-card-TIC233744552.png` | One-page summary. The planet picture is an illustration of one possibility, a hycean world: an ocean under hydrogen air. Nothing of this has been measured |
| `planet-illustration.png`, `planet-illustration-with-data.png` | A larger illustration with both red dwarfs, without and with the main values. The planet's look, the spots, the sky and the relative sizes are imagined |
| `date-stamp/` | Dated statement of 31 December 2026 with its OpenTimestamps proof. It holds fingerprints of the result files in this record and of our working report and code, which are not included |
| `atlas-test-rule.md` | The rule for the ATLAS test, written before the data |

## Changes in version 1.1

- New: tables of all tests, `TESTS.md`, and the light curve in 10-minute steps.
- The text now says more clearly that TESS alone does not prove which of the two stars dims.
- No measured value has changed.
- A new illustration.
- New: the result of the ATLAS test of the companion. It is too weak for a verdict.
- The OpenTimestamps proof of the dated statement is now complete. It is anchored in the Bitcoin blocks 982445, 982446 and 982456. In version 1.0 it was still waiting for them.

Related record: [two earlier candidates by the same author](https://doi.org/10.5281/zenodo.25792629).

## Use of AI tools

AI tools (Claude, Anthropic) were used to write and run the analysis programs, to search archives and literature, to help interpret the results, and to draft the text and figures of this first version. All measurements come from public observations.

The author directed the study and set its aims and rules. The author also looked at the light curve, the images and the test results, took part in interpreting them, raised questions that led to further checks, ordered the ATLAS data, and searched Zenodo by hand. The author decided what is reported and takes responsibility for the content.

## Data sources and licence

TESS data come from the Mikulski Archive for Space Telescopes, Gaia data from the European Space Agency (Gaia DR4), ATLAS data from the ATLAS forced photometry server, ZTF data and the images of CFHT, Subaru and Pan-STARRS (from the Euclid DR1 release) from the NASA/IPAC Infrared Science Archive, and one spectrum from the Sloan Digital Sky Survey.

The text, tables and figures here are offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may use them, also commercially, if you credit Ori Shabtay, link to the licence and say what you changed.

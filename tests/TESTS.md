# Tests of TIC 233744552.01

31 December 2026. Star: TIC 233744552. Companion star, 8.05 arcseconds away: TIC 233744553. The object is a candidate, not a confirmed planet. Limits were written down before each group of tests was run. All results are listed, also the bad ones.

## Is the dip real?

| Test | Result | By its rule |
|---|---|---|
| All 28 transits equally deep | 3,323 ± 315 ppm, chi-square 29.2 for 27, chance 0.35 | passed |
| Without the strongest transit | 94 % of the strength stays | passed |
| Two halves of the data, at the known period | 5.8 and 9.0 times the error | passed |
| 1,000 wrong transit times | strongest 3.3 (real: 10.5) | passed |
| Odd and even transits | differ by 1.3 times the error | passed |
| Second eclipse half a turn later | −0.01 ± 0.02 % | passed |
| Away from gaps in the data | 95 % of the strength stays | passed |
| Without transits with changing sky light | strength 8.5 | passed |
| Shuffled half days, 1,000 searches | 1 false candidate as strong (412 d, 3 dips); none with more than 8 dips | passed (limit 1) |
| Turned sectors, 1,000 searches | none as strong with more than 8 dips | passed |
| The same two tests, any number of dips | 11 and 20 of 1,000 as strong | **undecided** by the first, general rule (pass 1 %, fail 5 %) |
| Curve upside down | strongest reversed signal: 690 d, 2 dips, strength 16.0 to 16.3, not called a planet; none with more than 8 dips | **passed** by the noise rule, **failed** by the first, general rule |
| Equal depth from sector to sector | chance 0.07 | passed, weak |
| 48 planted planets of the same size | 48 found at the right period, median strength 9.9 (8.0 to 12.1), median depth 3,097 ppm of 3,323 | no limit set |

The first, general rule compared every reversed or shuffled signal with ours, also those with two or three dips. The noise rule, written later but before any shuffled search was run, compares signals with more than 8 dips. By the strict wording of the first rule, the failed test alone would not allow the word "candidate". Both readings are given so that readers can judge.

## Is it on this star?

- 13 neighbours were tested in the TESS pixels. All are excluded by the rule (`neighbours.csv`).
- The companion is excluded only narrowly: 9.6, with the limit at 9. Of 120 dips planted on the companion, none looked like the real one. In a separate fit at its position the pixels give a loss of 5 ± 1 %, about what the companion would need, so TESS alone is not a safe proof.
- ZTF measured the companion at the predicted times: change of light −1.25 ± 1.45 %, where a loss of 4.9 % is needed. Almost all the weight comes from one night.
- Four aperture sizes give depths of 0.37, 0.31, 0.29 and 0.36 %.
- A star too close to be seen, within about 3.5 to 5 arcseconds depending on the colour, is not excluded.

## Not available

No mass and no high-resolution image of the star. ATLAS was tried for the companion and is too weak: 5.6 ± 8.8 %, no verdict (`atlas-result.md`).

## Files

`transits.csv`, `noise-tests.csv`, `planted-planets.csv`, `neighbours.csv`. In `noise-tests.csv` the strength of the real signal is 10.41 for the shuffled and 9.75 for the turned test. The value 0 means that no signal with more than 8 dips was among the strongest twelve.
